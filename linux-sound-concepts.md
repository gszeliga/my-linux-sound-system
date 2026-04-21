# Linux Sound System — Concepts Reference

*Derived from debugging the Slimbook Executive Standard (ALC256, Intel Alder Lake, kernel 7.0-rc4)*

---

## The Linux sound stack

```
Applications (Firefox, Spotify…)
        ↕
PipeWire / PulseAudio        ← userspace sound server
        ↕
ALSA (kernel API)            ← exposes /dev/snd, PCM devices
        ↕
Kernel drivers               ← where all the complexity lives
        ↕
Hardware (codec chip, DSP, controller)
```

PipeWire and applications don't talk to hardware directly — they talk to ALSA, which talks to the kernel drivers. When no real audio device is detected by the kernel, ALSA exposes nothing, PipeWire falls back to a virtual `auto_null` sink, and the system shows "Dummy Output".

---

## What PCI is

PCI (Peripheral Component Interconnect) is the bus that connects chips inside the computer to the CPU — the internal highway for the GPU, audio chip, network card, etc. Every device on the bus gets an address (e.g. `0000:00:1f.3` — bus 0, slot 31, function 3). Each device also declares a vendor ID + device ID pair (e.g. `0x8086:0x51c8` — Intel, Alder Lake PCH-P audio). The kernel scans the bus at boot, matches those IDs against registered drivers, and assigns ownership.

---

## What a DSP is

A DSP (Digital Signal Processor) is a small, specialized CPU embedded inside the audio chip. It handles real-time math-heavy operations — filtering, mixing, sample rate conversion, noise cancellation — without burdening the main CPU.

On Alder Lake, Intel embedded a DSP inside the same PCI device as the HDA controller:

```
PCI device 0x51c8
  ├── HDA controller   (enumerates codecs, manages the codec bus)
  └── Intel DSP        (runs SOF firmware, processes audio streams)
```

When the legacy `snd_hda_intel` driver is used, the DSP is completely ignored. When SOF is used, the kernel boots the DSP (loads firmware onto it), and all audio processing goes through it. The DSP then mediates access to the codecs rather than the kernel talking to them directly. The driver choice determines whether the DSP is even turned on.

---

## The hardware on this machine

```
Intel HDA Controller (PCI 0x51c8)
  ├── Realtek ALC256   (slot 0, HDA bus) → speakers + headphone jack
  └── Intel iDisp      (slot 2, HDA bus) → HDMI audio

Intel DSP (embedded in same PCI device)
```

The ALC256 is a standard HDA codec. It is only accessible through the DSP (SOF mode) — the legacy driver only sees the HDMI codec.

---

## How the right driver gets picked

This is a three-level decision:

### Level 1 — who owns the PCI device?

`snd_intel_dspcfg` runs first and decides which driver family gets PCI device `0000:00:1f.3`:

| `dsp_driver` value | Driver selected |
|---|---|
| 0 (auto) | kernel heuristic — picked legacy HDA on kernel 6.18 |
| 1 | `snd_hda_intel` (legacy, no DSP) |
| 3 | `sof-audio-pci-intel-tgl` (SOF) |
| 4 | `snd_soc_avs` (AVS) |

Legacy HDA ignores the DSP entirely. SOF and AVS both activate the DSP first, then enumerate codecs through it.

### Level 2 — which machine driver?

Once SOF owns the device, it scans for hardware and picks a *machine driver* — a kernel module that knows the board-specific wiring:

- `skl_hda_dsp_generic` — codecs are on the HDA bus
- `sof_sdw` — codecs are on SoundWire links

SOF decides by scanning what it finds:

```
hda codecs found, mask 5   → ALC256 (slot 0) + iDisp (slot 2) present
SoundWire links not enabled → no SoundWire scan
→ picks skl_hda_dsp_generic
```

The "mask" is a bitmask of codec slots that responded: bit 0 = slot 0 (ALC256), bit 2 = slot 2 (iDisp). If only iDisp is found, the mask is 4 instead of 5.

### Level 3 — which topology?

With `skl_hda_dsp_generic` selected, SOF picks a topology file based on the codec mask:

| mask | topology file |
|---|---|
| 4 (iDisp only) | `sof-hda-generic-idisp.tplg` |
| 5 (ALC256 + iDisp) | `sof-hda-generic.tplg` |

---

## What a topology is

The DSP is a programmable signal processor — it doesn't inherently know what to do with audio. The topology file (`.tplg`) is its **wiring diagram**: it tells the DSP firmware which PCM devices to expose, how audio flows between them (DAI links, pipelines, mixers), and what controls (volume, mute) exist.

Without a topology, the DSP firmware is running but has nothing configured — no PCM devices, no pipelines. When `aplay -l` shows `device 0: HDA Analog`, that device only exists because the topology declared it.

Topology files live in `/lib/firmware/intel/sof-tplg/` (IPC3) or `/lib/firmware/intel/sof-ipc4-tplg/` (IPC4).

---

## IPC3 vs IPC4

IPC (Inter-Processor Communication) is the protocol the kernel uses to send commands to the DSP firmware. IPC3 and IPC4 are two incompatible versions of this protocol — the topology file format changed between them, so an IPC3 topology binary is invalid under IPC4 and vice versa.

On Alder Lake, the kernel defaults to IPC4. However, the IPC4 ADL topology files only cover SoundWire codecs (`sof-adl-rt711-4ch.tplg` etc.). For the ALC256 (HDA codec), the right topology is `sof-hda-generic.tplg`, which lives in the IPC3 path. Forcing IPC3 via `options snd_sof ipc_type=3` ensures SOF picks the correct topology for this machine.

---

## The race condition in kernel 6.x

When SOF initializes and scans the HDA bus, it sends *codec verbs* — short commands — to each of the 15 possible codec slots to see if anything responds. A codec must be:

1. Powered up (out of D3 sleep state)
2. Ready to accept commands
3. Responding within the HDA spec timing window

The ALC256's problem on 6.18 was that it didn't always satisfy all three in time. The boot sequence is concurrent:

```
Thread A (SOF probe):         Thread B (power management / ACPI):
┌──────────────────────┐      ┌──────────────────────────────────┐
│ DSP firmware loads   │      │ ACPI/PM initializes              │
│ HDA links come up    │      │ Codec power domains set up       │
│ → scan codec bus  ←──┼──────┼── ALC256 may still be           │
│   (timing window)    │      │   transitioning D3 → D0          │
└──────────────────────┘      └──────────────────────────────────┘
```

If SOF scanned slot 0 *before* the ALC256 finished its D3→D0 power transition, it got no response — mask 4, HDMI-only topology, Dummy Output.

If timing happened to be favorable — codec powered up first, or firmware loading was slightly slower — it responded — mask 5, correct topology, audio works.

This is why it was intermittent rather than consistently broken: it depended on which CPU core ran first, how long firmware loading took, what else ACPI init was doing simultaneously — all variable across boots.

Kernel 7.0-rc4 resolved this, most likely through accumulated improvements to init ordering, power sequencing, or codec detection retry logic. A search of the kernel git log between v6.18 and v7.0-rc4 found no single definitive "fix" commit in the obvious audio driver files (`hda_controller.c`, `hda_intel.c`, `hda_codec.c`, `sof/intel/hda.c`), suggesting the improvement is either cumulative or located in ACPI/PM initialization code outside the sound subsystem.

---

## The fix applied to this machine

| Component | Setting |
|---|---|
| `dsp_driver` | 3 (SOF), forced via `/etc/modprobe.d/audio.conf` |
| `ipc_type` | 3 (IPC3), forced via `/etc/modprobe.d/audio.conf` |
| Machine driver | `skl_hda_dsp_generic` (auto-selected by SOF) |
| Topology | `sof-hda-generic.tplg` (auto-selected, IPC3 path) |
| PM rule | `/etc/udev/rules.d/99-audio-pm.rules` — forces `power/control=on` for PCI `0x51c8` to prevent ALC256 from failing to re-enumerate after suspend/resume |
| Kernel | `7.0.0-rc4-1-MANJARO` |

The PM rule matters for suspend/resume stability: without it, runtime power management can put the PCI device into a low-power state, and the ALC256 may not respond on the next codec scan after wake.
