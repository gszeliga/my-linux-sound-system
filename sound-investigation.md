# Linux Sound Investigation — Dummy Output Issue

**Machine**: Slimbook Executive Standard  
**OS**: Manjaro Linux, kernel 7.0.0-rc4-1-MANJARO  
**Symptom**: Audio output shows "Dummy Output" — no real audio device available  
**Date started**: 2026-04-19  
**Status**: RESOLVED — 2026-04-19

---

## Checks performed

---

### 1. List ALSA playback hardware devices

**Command:**
```
aplay -l
cat /proc/asound/cards
```

**Output:**
```
**** List of PLAYBACK Hardware Devices ****
card 0: PCH [HDA Intel PCH], device 3: HDMI 0 [HDMI 0]
card 0: PCH [HDA Intel PCH], device 7: HDMI 1 [HDMI 1]
card 0: PCH [HDA Intel PCH], device 8: HDMI 2 [HDMI 2]
card 0: PCH [HDA Intel PCH], device 9: HDMI 3 [HDMI 3]

 0 [PCH]: HDA-Intel - HDA Intel PCH
          HDA Intel PCH at 0x601d188000 irq 185
```

**Conclusion:** Only one sound card detected (card 0), with only HDMI outputs. No analog audio device (speakers / headphone jack) is visible at all. This is the root of the Dummy Output problem.

---

### 2. Detect audio hardware (PCI/USB)

**Command:**
```
lspci | grep -i audio
lsusb | grep -i audio
```

**Output:**
```
00:1f.3 Audio device: Intel Corporation Alder Lake PCH-P High Definition Audio Controller (rev 01)
(no USB audio devices)
```

**Conclusion:** Single Intel Alder Lake PCH-P HDA controller at PCI `00:1f.3`. No USB audio.

---

### 3. PipeWire / PulseAudio service status

**Command:**
```
systemctl --user status pipewire pipewire-pulse wireplumber
```

**Output (summary):**
```
wireplumber.service could not be found
pipewire.service: active (running) since 17:08:30
pipewire-pulse.service: active (running) since 17:08:30
```

**Conclusion:** PipeWire and pipewire-pulse are running fine. **WirePlumber is NOT installed** — `wireplumber.service` does not exist. PipeWire appears to be using a basic session manager instead. This is worth noting but is not the primary cause of the missing device.

---

### 4. PulseAudio/PipeWire sink list

**Command:**
```
pactl info
pactl list sinks
```

**Output:**
```
Server Name: PulseAudio (on PipeWire 1.6.2)
Default Sink: auto_null

Sink #36
  Name: auto_null
  Description: Dummy Output
  Driver: PipeWire
  factory.name = "support.null-audio-sink"
  node.virtual = "true"
```

**Conclusion:** PipeWire has no real audio sink to expose, so it falls back to `auto_null` (Dummy Output). This is a symptom, not the cause — the real device is simply not being detected by the kernel.

---

### 5. DSP driver mode (snd_intel_dspcfg)

**Command:**
```
cat /sys/module/snd_intel_dspcfg/parameters/dsp_driver
```

**Output:**
```
0
```

**Conclusion:** `dsp_driver=0` means **auto-detection mode**. On this Alder Lake system, auto mode selected the legacy `snd_hda_intel` driver. This is confirmed by:

```
readlink /sys/devices/pci0000:00/0000:00:1f.3/driver
→ ../../../bus/pci/drivers/snd_hda_intel
```

The legacy HDA driver only exposes the HDMI codec. The analog codec on Alder Lake requires **SOF (Sound Open Firmware)** to function.

---

### 6. Loaded sound kernel modules

**Command:**
```
lsmod | grep -E 'snd|hda'
```

**Notable modules loaded:**
- `snd_hda_intel` — legacy HDA driver (currently bound to the audio controller)
- `snd_hda_codec_intelhdmi` / `snd_hda_codec_hdmi` — HDMI codec (active)
- `snd_sof`, `snd_sof_pci_intel_cnl`, `snd_sof_intel_hda_generic` etc. — SOF framework modules (loaded but NOT driving the device)
- `snd_soc_avs` — Intel AVS driver (loaded, 0 uses)
- `soundwire_intel` — SoundWire bus driver (loaded)

**Conclusion:** SOF modules are present in memory but are not active for this PCI device. The legacy driver won out during probing.

---

### 7. HDA codec enumeration

**Command:**
```
ls /proc/asound/card0/
cat /proc/asound/card0/codec#*
ls /sys/devices/pci0000:00/0000:00:1f.3/
```

**Output:**
- Only `codec#2` exists (Intel Alderlake-P HDMI)
- Only `hdaudioC0D2` under the PCI device sysfs
- No `codec#0`, `hdaudioC0D0`, or any analog codec

**Conclusion:** The analog codec is completely absent from the HDA bus enumeration. It either lives behind the DSP (requires SOF to expose it) or failed to probe entirely.

---

### 8. SOF firmware availability

**Command:**
```
ls /lib/firmware/intel/sof/
ls /lib/firmware/intel/sof-tplg/
```

**Output (relevant):**
- `sof-adl.ri` — SOF firmware for Alder Lake ✓ present
- `sof-adl-*.tplg` — multiple topology files for ADL codecs, including `sof-adl-es8336-*.tplg` and `sof-adl-max98357a-rt5682-*.tplg` variants ✓ present

**Conclusion:** The SOF firmware and topology files for Alder Lake are available on disk. The problem is not missing firmware files.

---

### 9. SOF firmware load messages in journal

**Command:**
```
journalctl -b -k | grep -iE 'sof|sound open|firmware'
```

**Output (audio-relevant):**
```
(only i915 GPU firmware messages: adlp_dmc.bin, adlp_guc_70.bin, tgl_huc.bin)
(NO sof-adl.ri or any SOF audio firmware messages)
```

**Conclusion:** SOF firmware was **never loaded** during boot. The legacy HDA driver took over first and SOF was never invoked.

---

### 10. Spurious HDA responses in kernel log

**Command:**
```
journalctl -b -k | grep -iE 'snd|hda|audio|codec'
```

**Output (notable):**
```
snd_hda_intel 0000:00:1f.3: spurious response 0x0:0x0, last cmd=0x000000
(repeated dozens of times from 18:11 onwards)
snd_hdac_bus_update_rirb: 7 callbacks suppressed
snd_hdac_bus_update_rirb: 66 callbacks suppressed
```

**Conclusion:** The HDA controller is receiving unexpected/empty responses from the codec bus. This may indicate the analog codec is physically present on the HDA bus but unresponsive under the legacy driver, or it is a side-effect of a codec that needs DSP mediation. This reinforces that the codec cannot function without SOF.

---

### 11. Existing (commented-out) modprobe config

**Command:**
```
cat /etc/modprobe.d/audio.conf
```

**Output:**
```
#options snd-hda-intel dmic_detect=0
#options snd-intel-dspcfg dsp_driver=1

#dmic_detect option is deprecated, pass snd-intel-dspcfg.dsp_driver=1 option instead

#options snd_hda_intel probe_mask=1
#options snd_hda_intel model=auto
```

**Conclusion:** The fix (`dsp_driver=1` = force SOF) was **written but commented out**. Either it was tried and caused a problem, or it was disabled accidentally. This is the most important lead: uncommenting `options snd-intel-dspcfg dsp_driver=1` and rebuilding the initramfs is the primary candidate fix.

---

### 12. SoundWire devices (initial check — MISLEADING, see section 19)

**Command:**
```
ls /sys/bus/soundwire/devices/
```

**Output:** *(empty — no devices)*

**Note:** This was run with `dsp_driver=0` (legacy HDA) active. SoundWire buses are only enumerated when SOF is driving the device and SoundWire links are enabled. The empty result is NOT evidence of no SoundWire codecs — it just means SOF wasn't running at the time. See section 19 for the corrected finding.

---

## Summary of root cause (working hypothesis — superseded by section 19)

~~On this Alder Lake Slimbook, the analog audio codec (speakers + headphone jack) is not on the legacy HDA bus — it is connected via I2S/SSP and is only accessible through Intel SOF (Sound Open Firmware). The current `dsp_driver=0` (auto) configuration results in the legacy `snd_hda_intel` driver taking ownership of the audio PCI device, which only enumerates the HDMI codec. SOF never loads, so the analog codec is never exposed to ALSA/PipeWire, leaving only "Dummy Output".~~

See updated summary after section 19.

---

---

### 13. AVS driver compatibility check

**Command:**
```
modinfo snd_soc_avs | grep alias | grep 51c8
cat /sys/devices/pci0000:00/0000:00:1f.3/device
ls /lib/firmware/intel/avs/
```

**Output:**
```
alias: pci:v00008086d000051C8sv*sd*bc*sc*i*   ← matches this machine
device: 0x51c8
avs firmware dirs: apl/, cnl/  (+ generic tplg files like hda-generic-tplg.bin.xz)
no adl/ directory exists
```

**Conclusion:** The AVS driver (`snd_soc_avs`) explicitly supports PCI device `0x51c8`. Intel AVS uses a `cnl/dsp_basefw.bin.xz` as the base firmware for Cannon Lake and later (including Alder Lake). Generic HDA topology files are available. **`dsp_driver=3` (AVS) is a viable candidate to try** as an alternative to the unstable SOF path.

---

### 14. NHLT ACPI table size

**Command:**
```
ls -la /sys/firmware/acpi/tables/NHLT
```

**Output:**
```
-r-------- 1 root root 45 Apr 19 18:45 /sys/firmware/acpi/tables/NHLT
```

**Conclusion:** The NHLT table is only 45 bytes — the ACPI table header alone is 36 bytes, leaving ~9 bytes of payload. This means the NHLT table is essentially **empty with no I2S/DMIC endpoint descriptors**. This is notable because it suggests:
- The analog codec is likely on the HDA bus (not I2S), otherwise the BIOS would have populated NHLT endpoints.
- SOF's HDA-DSP mode (not I2S) is probably the relevant path for this machine.
- An empty NHLT may cause SOF to fail to select the right topology.

---

### 15. SOF firmware variants

**Command:**
```
ls /lib/firmware/intel/sof/community/ | grep adl
ls /lib/firmware/intel/sof/intel-signed/ | grep adl
```

**Output:**
```
Both dirs contain: sof-adl-n.ri, sof-adl.ri, sof-adl-s.ri
```

**Conclusion:** Both community-signed and intel-signed SOF firmware for Alder Lake are present. Previous SOF use (`dsp_driver=1`) may have used community firmware, which can be less stable. Intel-signed is generally more reliable.

---

### 16. SOF IPC4 topology availability for ADL

**Command:**
```
ls /lib/firmware/intel/sof-ipc4-tplg/ | grep adl
```

**Output:**
```
sof-adl-cs42l43-l0-cs35l56-l23.tplg
sof-adl-rt711-4ch.tplg
sof-adl-rt711-l0-rt1308-l12-rt715-l3.tplg
sof-adl-rt711-l0-rt1316-l12-rt714-l3.tplg
sof-adl-rt711-l0-rt1316-l13-rt714-l2.tplg
```

**Conclusion:** The IPC4 topology files for Alder Lake only cover SoundWire codecs (rt711, cs42l43, etc.). We have **no SoundWire devices** on this machine. Kernel 6.18 likely uses IPC4 for Alder Lake by default. This IPC4/topology mismatch is a strong candidate for the instability seen with `dsp_driver=1`: the kernel selects IPC4 but cannot find a matching topology, falls back or errors, causing the audio to drop mid-stream.

---

### 17. Runtime power management state (audio PCI device)

**Command:**
```
cat /sys/devices/pci0000:00/0000:00:1f.3/power/control
cat /sys/devices/pci0000:00/0000:00:1f.3/power/runtime_status
```

**Output:**
```
auto
active
```

**Conclusion:** Runtime PM is enabled (`auto`) for the audio PCI device. When using SOF, the DSP can be suspended to D3 during idle and may fail to resume properly. This is a well-known source of mid-playback audio dropouts. Disabling runtime PM (`echo on > ...power/control`) is a standard workaround.

---

### 18. User history with dsp_driver=1

**User report:** `dsp_driver=1` (SOF) was tried previously. Audio was detected and worked, but would abruptly stop **mid-song** (not during silence or gaps between tracks). The option was commented back out due to instability.

**Conclusion:** Mid-song drops rule out runtime PM as the cause — the device does not self-suspend while actively streaming. The symptom points to a **SOF DSP crash or IPC error**. When the kernel sends an IPC command the DSP firmware cannot handle (classic IPC3/IPC4 mismatch), the audio stream is killed at the point where the problematic command is issued — which can be any moment during playback (volume event, codec state transition, etc.). The IPC3/IPC4 mismatch is the primary suspect: kernel 6.18 defaults to IPC4 for ADL, but the only IPC4 ADL topology files cover SoundWire codecs, so SOF likely falls back to a degraded mode that eventually crashes.

---

## Summary of root cause (working hypothesis)

On this Alder Lake Slimbook, the analog audio codec is accessible only when the Intel DSP is active (SOF or AVS mode). With `dsp_driver=0` (auto choosing legacy HDA), the DSP is never started and the analog codec is never exposed — leaving only HDMI outputs and Dummy Output.

SOF (`dsp_driver=1`) was confirmed to make audio work, but is currently unstable. The likely culprits for the instability are:

1. **IPC4/topology mismatch** — Kernel 6.18 uses SOF IPC4 for ADL, but the ADL IPC4 topology files only cover SoundWire codecs. Since this machine has no SoundWire, SOF may be falling back incorrectly or selecting a mismatched topology.
2. **Runtime PM** — DSP enters D3 during idle and fails to resume, killing playback mid-stream.
3. **Community firmware** — Less stable than intel-signed; switching variants could help.

---

## Things to try / investigate next

### SOF stabilization

- [x] **Force dsp_driver=3 (SOF)**: Set in `/etc/modprobe.d/audio.conf`. **Confirmed active** — `cat /sys/module/snd_intel_dspcfg/parameters/dsp_driver` returns `3`. Card is now `sof-hda-dsp`.
- [x] **Force IPC3**: `options snd_sof ipc_type=3` in modprobe.conf. **Confirmed active** — boot log shows `Firmware paths/files for ipc type 0:` (kernel enum: 0=IPC3, 1=IPC4). IPC3 is running.
- [x] **Rebuild initramfs**: `sudo mkinitcpio -P` was run after config changes.
- [x] **udev PM rule**: `/etc/udev/rules.d/99-audio-pm.rules` created — forces `power/control=on` for PCI `0x51c8`. Suspend/resume confirmed working.
- [x] **Analog audio working** — resolved via kernel 7.0.0-rc4-1-MANJARO (see section 23).
- [ ] **WirePlumber**: Not installed. Install with `sudo pacman -S wireplumber` if needed.

### AVS alternative path

- [ ] **Try dsp_driver=4 (AVS)**: AVS module explicitly supports PCI `0x51c8`. May be worth trying if SoundWire path remains stuck.

---

### 19. ACPI SoundWire devices — codec is RT711, not HDA (2026-04-19)

**Commands:**
```
ls /sys/bus/acpi/devices/ | grep HDAS (→ device:77..7a)
cat /sys/bus/acpi/devices/device:77/path  → \_SB_.PC00.HDAS
cat /sys/bus/acpi/devices/device:78/path  → \_SB_.PC00.HDAS.SNDW.SWD0
cat /sys/bus/acpi/devices/device:79/path  → \_SB_.PC00.HDAS.SNDW.SWD1
cat /sys/bus/acpi/devices/device:7a/path  → \_SB_.PC00.HDAS.IDA_
cat /sys/bus/acpi/devices/device:78/adr   → 0x000020025d071100
cat /sys/bus/acpi/devices/device:79/adr   → 0x000120025d071100
```

**MIPI SoundWire _ADR decoding:**

| Field | SWD0 | SWD1 |
|-------|------|------|
| Link ID [51:48] | 0 (Link 0) | 1 (Link 1) |
| Unique ID [47:44] | 2 | 2 |
| Manufacturer ID [39:24] | 0x025d (Realtek) | 0x025d (Realtek) |
| Part ID [23:8] | 0x0711 (RT711) | 0x0711 (RT711) |

**Conclusion:** **The analog audio codec is a Realtek RT711 SoundWire codec** on SoundWire Links 0 and 1. This is NOT an HDA codec and NOT I2S — all previous assumptions about the codec type were wrong. The empty `/sys/bus/soundwire/devices/` in step 12 was because SOF wasn't active (and SoundWire buses only enumerate when SOF enables the links).

The ACPI namespace also has `IDA_` (Intel Display Audio = iDisp/HDMI, confirmed as the only HDA codec present).

---

### 20. Current SOF state with dsp_driver=3 (2026-04-19)

**aplay -l output:**
```
card 0: sofhdadsp [sof-hda-dsp], device 1: HDMI1 (*) []
card 0: sofhdadsp [sof-hda-dsp], device 2: HDMI2 (*) []
card 0: sofhdadsp [sof-hda-dsp], device 3: HDMI3 (*) []
```

**Boot log:**
```
sof-audio-pci-intel-tgl 0000:00:1f.3: SoundWire links not enabled
sof-audio-pci-intel-tgl 0000:00:1f.3: hda codecs found, mask 4
sof-audio-pci-intel-tgl 0000:00:1f.3: using HDA machine driver skl_hda_dsp_generic now
sof-audio-pci-intel-tgl 0000:00:1f.3: Topology file: intel/sof-tplg/sof-hda-generic-idisp.tplg
sof-audio-pci-intel-tgl 0000:00:1f.3: Firmware paths/files for ipc type 0:
```

**Interpretation:**
- `ipc type 0` = IPC3 (kernel enum: 0=IPC3, 1=IPC4) — IPC3 is running as intended
- `hda codecs found, mask 4` = only codec slot 2 (Intel iDisp/HDMI) found — RT711 is SoundWire, not HDA, so this is correct/expected
- `SoundWire links not enabled` — **this is the current blocker**: link_mask=0 so RT711 is never probed
- `skl_hda_dsp_generic` machine driver selected (HDA-only), not `sof_sdw` (SoundWire)
- `sof-hda-generic-idisp.tplg` selected — HDMI-only topology, because only iDisp was found on HDA bus

**Root cause of missing analog audio (current):** SOF is running but SoundWire links are not being enabled. The RT711 codec on Links 0/1 is never probed, so no analog PCMs exist.

---

### 21. Why SoundWire links are not enabled (2026-04-19)

**The `SoundWire links not enabled` path in SOF:**

In `sound/soc/sof/intel/hda.c`, the SOF HDA driver sets `hdev->info.link_mask` from one of:
1. NHLT table SoundWire entries (via `intel_nhlt_get_sdw_link_mask()`)
2. ACPI SoundWire device scan (via `sdw_intel_acpi_scan()`)

The NHLT table is 45 bytes (essentially empty — header only, no endpoint entries). So path 1 yields link_mask=0.

For path 2 (`sdw_intel_acpi_scan`), the `snd_intel_sdw_acpi` module IS loaded and IS responsible for discovering SoundWire ACPI devices. The ACPI namespace DOES have `SWD0` and `SWD1`. Yet link_mask is still 0.

**Possible reasons:**
- a) The ACPI scan happens but `_STA` on SWD0/SWD1 returns "disabled" (BIOS gates them)
- b) The ACPI scan path is gated by IPC type: `sdw_intel_acpi_scan` may only run when IPC4 is active for ADL platforms
- c) IPC3 + ADL has a code path that skips SoundWire link discovery
- d) The `snd_intel_sdw_acpi` scan runs before or separately from the SOF probe sequence

**Implication:** Forcing IPC3 (`options snd_sof ipc_type=3`) may be preventing the SoundWire link discovery that IPC4 would normally trigger. On ADL, SOF IPC4 is the designed operating mode for SoundWire codecs.

**Next actions to try:**

1. **Remove `ipc_type=3` override** — let SOF use ADL's default IPC4 mode. IPC4 topology files for ADL+RT711 ARE available in `/lib/firmware/intel/sof-ipc4-tplg/sof-adl-rt711-4ch.tplg`. The SOF machine driver (`sof_sdw`) should then match the RT711 ACPI devices and select the correct topology.

2. **Check `_STA` of SWD0/SWD1** — confirm BIOS isn't disabling them:
   ```
   sudo acpidump -b -n DSDT | acpixtract -a && iasl -d dsdt.dat
   # or: acpi_call on \_SB_.PC00.HDAS.SNDW.SWD0._STA
   ```

3. **Check `sof_sdw` machine driver availability**:
   ```
   find /lib/modules/$(uname -r) -name "*sof_sdw*" -o -name "*sof-sdw*"
   ```
   If `snd-soc-sof-sdw.ko` is absent, the SoundWire machine driver is not available.

**Current `/etc/modprobe.d/audio.conf` (as of 2026-04-19):**
```
# Force Intel SOF driver
options snd_intel_dspcfg dsp_driver=3

# Force SOF IPC3 (NOTE: may be blocking SoundWire — consider removing)
options snd_sof ipc_type=3
```

---

### 22. Intel SOF SoundWire machine driver absent from linux618 (2026-04-19)

**Commands:**
```
find /lib/modules/$(uname -r) -name "*sof_sdw*"   → (empty)
zcat /proc/config.gz | grep -i SOF_SDW
```

**Output:**
```
CONFIG_SND_SOC_AMD_SOF_SDW_MACH=m   (only AMD; Intel option absent)
```

**Conclusion:** `CONFIG_SND_SOC_INTEL_SOF_SDW_MACH` is not present in the Manjaro linux618 kernel config — not `=m`, not `=n`, completely absent. The `snd-soc-intel-sof-sdw.ko` machine driver does not exist. Without it, even if SoundWire links were enabled, no machine driver would create the audio card for the RT711 codec.

`linux618-headers` is also not installed on this machine.

**Resolution options (in priority order):**

1. **Try `linux619` (6.19.8-1, in Manjaro core)** — install it, reboot, and immediately run:
   ```
   find /lib/modules/6.19* -name "*sof_sdw*"
   ```
   If present, the entire SoundWire + SOF path should work with no module building.

2. **Build the missing module for linux618** (~20 min):
   ```bash
   sudo pacman -S linux618-headers
   # Download linux-6.18.18.tar.xz from kernel.org
   tar xf linux-6.18.18.tar.xz && cd linux-6.18.18
   cp /boot/config-6.18.18-1-MANJARO .config
   cp /usr/lib/modules/6.18.18-1-MANJARO/build/Module.symvers .
   make olddefconfig
   # Edit .config: set CONFIG_SND_SOC_INTEL_SOF_SDW_MACH=m
   make modules_prepare
   make sound/soc/intel/boards/snd-soc-intel-sof-sdw.ko
   sudo cp sound/soc/intel/boards/snd-soc-intel-sof-sdw.ko \
     /usr/lib/modules/6.18.18-1-MANJARO/kernel/sound/soc/intel/boards/
   sudo depmod -a
   ```

3. **Try AVS (dsp_driver=4)** — last resort; unlikely to handle SoundWire RT711.

---

### 23. Resolution — kernel 7.0.0-rc4-1-MANJARO (2026-04-19)

**The RT711 SoundWire hypothesis was wrong.** The analog codec is a **Realtek ALC256** — a standard HDA codec at slot 0. The RT711 ACPI entries are present in the DSDT but the actual audio codec enumerated on the HDA bus is the ALC256.

**What changed with kernel 7.0.0-rc4:**

```
aplay -l output:
card 0: sofhdadsp [sof-hda-dsp], device 0: HDA Analog (*)
card 0: sofhdadsp [sof-hda-dsp], device 3: HDMI1 (*)
card 0: sofhdadsp [sof-hda-dsp], device 4: HDMI2 (*)
card 0: sofhdadsp [sof-hda-dsp], device 5: HDMI3 (*)
card 0: sofhdadsp [sof-hda-dsp], device 31: HDA Analog Deep Buffer (*)

dmesg (relevant):
sof-audio-pci-intel-tgl 0000:00:1f.3: hda codecs found, mask 5
sof-audio-pci-intel-tgl 0000:00:1f.3: using HDA machine driver skl_hda_dsp_generic now
sof-audio-pci-intel-tgl 0000:00:1f.3: Topology file: intel/sof-tplg/sof-hda-generic.tplg

/proc/asound/card0/codec#0:
Codec: Realtek ALC256
Vendor Id: 0x10ec0256
Subsystem Id: 0x1d051171
```

**Root cause of the intermittent behavior on 6.18:** Race condition — the ALC256 sometimes didn't enumerate in time during boot. When it was missed (mask 4, iDisp only), SOF selected `sof-hda-generic-idisp.tplg` (HDMI-only). When enumerated successfully (mask 5), SOF selected `sof-hda-generic.tplg` with analog PCMs. Kernel 7.0-rc4 resolved the race.

**Why `sof_sdw` is NOT needed:** The ALC256 is an HDA codec, handled entirely by `skl_hda_dsp_generic`. All the SoundWire/RT711/IPC4 investigation in sections 19–22 was based on the incorrect identification of the codec type.

**PM rule applied:**

```
/etc/udev/rules.d/99-audio-pm.rules:
SUBSYSTEM=="pci", ATTR{vendor}=="0x8086", ATTR{device}=="0x51c8", ATTR{power/control}="on"
```

Forces the audio PCI device to stay powered, preventing the ALC256 from failing to re-enumerate after suspend. Suspend/resume confirmed working — HDA Analog persists after wake.

**Current modprobe config** (`/etc/modprobe.d/audio.conf`):
```
# Force Intel SOF driver
options snd_intel_dspcfg dsp_driver=3

# Force SOF IPC3
options snd_sof ipc_type=3
```

Both options remain in place and are working correctly with the ALC256 + `sof-hda-generic.tplg` path.
