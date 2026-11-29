# Rockchip RK3588 EVB10 V10

[Ken-u/UniXNU-evb10](https://github.com/Ken-u/UniXNU-evb10)

<div v-pre>

Rockchip RK3588 EVB10 V10 runs the iPadOS 17.7.11 userland on a source-built XNU, started from edk2-rk3588 firmware \(uefi-evb10\). Shared SoC support is in UniXNU-rk3588-common; this repository owns the memory layout, the eMMC root, the VOP2 display, touch, the Mali-G610 integration and the packaging. Every area in scope is device-verified on the board with a system built from these repositories \(docs/reproduce.md\): it boots to SpringBoard with the eMMC root and the Data volume mounted, the Mali composites the interface at about 50 frames per second while scrolling, and the panel and the touch screen were checked by hand and work normally. Wi-Fi works at 2.4 GHz and the audio path is implemented; the CPU clusters are under a frequency and voltage governor. Not done: GPU frequency control, interrupt-driven GPU completion, 5 GHz Wi-Fi, an audible check of the audio path, thermal limits and a measurement of the power the governor saves.

Source record: [porting.toml](https://github.com/Ken-u/UniXNU-evb10/blob/8ae5c74f52aff52adab778561c7e6dac9d31dc78/porting.toml), `8ae5c74f52aff52adab778561c7e6dac9d31dc78`.

This page is generated from the device record.

| Area | Status |
| --- | --- |
| [Configuration](#configuration) | `device-verified` |
| [Firmware and boot](#firmware) | `device-verified` |
| [CPU and interrupts](#cpu) | `device-verified` |
| [Memory and DMA](#memory) | `device-verified` |
| [Storage and root](#storage) | `device-verified` |
| [Display](#display) | `device-verified` |
| [Input](#input) | `device-verified` |
| [GPU](#gpu) | `device-verified` |
| [Network](#network) | `device-verified` |
| [Audio](#audio) | `implemented` |
| [Power](#power) | `device-verified` |
| [Image assembly](#packaging) | `device-verified` |
| [Diagnostics](#diagnostics) | `device-verified` |

## Configuration {#configuration}

`device-verified`

### Hardware and dependencies

- ARM64 profile, rk3588 SoC source pinned in feeds.toml, iPadOS 17.7.11 build 21H461 profile, evb10\_defconfig and evb10\_display\_defconfig, submodules package/Mali and package/Rk3588Emmc.

### Configuration

- board.soc\_source = rk3588; board.os\_profile = ipados-17.7.11-21H461; schema\_version = 2.
- kernel.config\_fragments = arch common, soc rk3588, os ipados; the defconfig applies last and switches off what the OS profile enables for other hardware \(NATIVE\_ADRENO, SOURCE\_MOCKFS\).
- kernel.patch\_series = arch, soc, os, device in that order.
- payload.kernel\_args carries the frame-rate group as defaults: zero-copy scanout with the GPU job as the fence \(evb10-vop-direct=1, evb10-vop-fence=1\), the GPU at 750 MHz \(mali-pll=1, mali-div=1\), the device's YCbCr filter \(mali-ycbcr-filter=device\), asynchronous surface flush \(mali-aflush=1\), cpumask=31, mali-epri=50 and sched-slowcpus=240; the comment above the list says what each one does.

### Procedure

- From the UniXNU checkout run ./unixnu defconfig evb10\_defconfig -D ../UniXNU-evb10, then ./unixnu fetch and ./unixnu status --json with the same -D.
- For a local SoC checkout copy local.toml.example to local.toml.
- Run scripts/build-evb10-kernel.sh for the two-pass kernel build.

### Development findings

- The \[adt.defaults.u32\] table of board.toml must carry sleep-disabled = 1 and vmm-present = 1; the OS profile only supplies kern.maxvnodes. vmm-present backs kern.hv\_vmm\_present: without it watchdogd traps with SIGTRAP three times and the kernel panics when the third instance exits \(seen in a rebuild from a clean tree, fixed in the clean-directory rerun\).
- Arrays replace inherited values, so board.toml lists every archive, fragment and trust-cache digest it needs.
- The display archive is made from the kernel of an earlier display-less pass, which is why two defconfigs exist and why the build script runs them in order.
- A device script named like a UniXNU script shadows it in the build tree; the board driver builder is therefore named build-evb10-drivers.py and does not replace build-arm-driver.py.
- A boot with the committed defaults and nothing else but the scripted swipes and the command-buffer timeline \(run v1\) held the GPU at 750 MHz, the Cortex-A76 cores at 2.23 GHz and 52.6 frames per second while the finger was down \(swipes 3 to 11\), and ended its 235 s capture without a panic or a stalled GPU group.
- The evidence/ directory holds one curated excerpt per verified checkpoint, named &lt;topic&gt;-&lt;date&gt;.txt. Excerpts of kernel runs name the run command and tag; the Wi-Fi identity excerpt \(evidence/wifi-sdio-id-20261030.txt\) comes from U-Boot with no kernel running, so it names the probe script and the uefi-evb10 revision that holds it.
- libEvb10Wifi.a \(package/Evb10Wifi, built by a board.toml step like the touch archive\) is linked by configs/evb10\_display\_defconfig only, because the display probe is its only caller; evb10-wifi=1 is a per-run argument, not part of the 884-byte defaults.
- board.toml runs scripts/build-wifi-firmware.py before build-evb10-drivers.py Evb10Wifi: it turns the AP6398S firmware and nvram of .cache/firmware \(scripts/extract-files.py --section "AP6398S Wi-Fi"\) into the git-ignored package/Evb10Wifi/wifi\_fw.inc; without the files the driver embeds nothing and level 2 of evb10-wifi stops after the bus switch.
- board.toml builds SoftwareAES and the Wi-Fi network side \(build-evb10-wifinet.py\), \[components\] include lists SoftwareAES, and configs/evb10\_display\_defconfig force-loads libEvb10WifiNet.a next to libEvb10Wifi.a; the SoC repository's rk3588.config keeps CONFIG\_XNU\_NATIVE\_AES=y \(the earlier comment claiming the RK3588 has no such device described the Qualcomm crypto engine, not this software implementation\).
- The audio codec driver is a step of board.toml \(build-evb10-drivers.py Evb10Audio\) and an archive of configs/evb10\_display\_defconfig, like the touch and Wi-Fi drivers; the display kernel with it built and booted \(docs/audio.md, evidence/audio-es8388-i2s0-20261101.txt\).
- board.toml carries evb10-audio=4 and evb10-audio-hal=1: the audio service and the audio server plug-in that the payload tool carries in the GPU addon \(uefi-evb10 merge-addons.py\); the command line is 930 of the 1000 bytes the loader keeps \(rk3588-dvfs=6 included\). usertest/build.sh in MaliMetal takes out/audio/Evb10Audio.driver/Evb10Audio into the owner trust bundle when it exists, so scripts/build-evb10-audio-hal.py runs before it \(docs/reproduce.md\).
- The frequency governors need no argument beyond the committed rk3588-dvfs=6: board.toml's comment for the cpu group now names what it starts \(the CPU and GPU governors and the over-temperature limit\) and what turns them off \(rk3588-dvfs=0 for everything, rk3588-gpu=0 for the GPU only\); the run v1 finding above predates them, the committed defaults now start the governors \(docs/power.md\).
- The local UniXNU checkout was updated from 066c8d8 to e2fdae4 \(2026-11-06\): the ArmCpu revision moved to 93a5030 \(the SoC repository rebased its four ArmCpu patches\) and AppleKeyStoreState needs the board to define native\_aks\_device\_id\(\) \(package/KeyStoreProbe.cpp\). Host build and payload are checked, the EVB10 did not run \(evidence/host-unixnu-update-20261106.txt\).

### Completion criteria

- Every source pin resolves, ./unixnu status lists the intended patch order, and both defconfigs materialise.

### Current limits

- The format 2 configuration has been materialised and checked with status and tree; a full kernel build with it is recorded under Image assembly.

### Next action

- Pin the Mali and Rk3588Emmc submodules to released commits when they change.

### Evidence

- `source`: [Implementation and configuration described in this section](https://github.com/Ken-u/UniXNU-evb10/blob/8ae5c74f52aff52adab778561c7e6dac9d31dc78/board.toml)
- `device`: [Boot with the committed default arguments \(run v1\): GPU 750 MHz by the cycle counter, Cortex-A76 cores at 2.23 GHz, 504 heavy command buffers took 14.9 ms \(median\) and 18.9 ms \(90th percentile\) from commit to completion, 52.6 frames per second with the finger down in the scripted swipes 3 to 11, no panic and no stalled GPU group in a 235 s capture](https://github.com/Ken-u/UniXNU-evb10/blob/8ae5c74f52aff52adab778561c7e6dac9d31dc78/evidence/boot-v1-20261030.txt)
  Command: <code>cd uefi-evb10 &amp;&amp; CAPTURE_SECS=235 EARLY_STOP=0 EXTRA_KERNEL_ARGS="evb10-touch-demo=120 mali-timeline=1" tools/xnu-probe/run-kernel.sh v1; python3 tools/xnu-probe/cb_table.py v1 --latency; python3 tools/xnu-probe/frame_phases.py v1</code>. Revision: `833f90fb52890090ad2bdd79285cc527b00d3ead`.
- `host`: [UniXNU 066c8d8 -&gt; e2fdae4: the evb10\_display kernel links \(55922688 bytes\), the payload and boot.img build, the ArmCpu patches of the SoC repository apply; nothing ran on the board](https://github.com/Ken-u/UniXNU-evb10/blob/8ae5c74f52aff52adab778561c7e6dac9d31dc78/evidence/host-unixnu-update-20261106.txt)
  Command: <code>source host/env.sh &amp;&amp; cd UniXNU-evb10 &amp;&amp; scripts/build-evb10-kernel.sh; cd ../uefi-evb10 &amp;&amp; PUSH=0 REBUILD=1 tools/board/make-payload-boot.sh</code>. Revision: `d73ee34a6f16202e38bfc39379f8b77a53335f8e`.

## Firmware and boot {#firmware}

`device-verified`

### Hardware and dependencies

- edk2-rk3588 firmware built by uefi-evb10 \(SPI NOR image\), TF-A at EL3 with PSCI over SMC, UEFI GOP frame buffer and the Mali CSF firmware listed in proprietary-files.txt.

### Configuration

- board.toml has no \[firmware\] section: the unixnu firmware step builds Mu-Silicium, and this board boots edk2-rk3588 built by uefi-evb10.
- payload.loader = firmware: DarwinBoot is inside the firmware volume.
- proprietary-files.txt pins mali\_csffw.bin by SHA-256; scripts/extract-files.py places it in .cache/firmware.

### Procedure

- Build the firmware in uefi-evb10 \(build.sh\) and flash or boot it as that repository describes.
- Run scripts/extract-files.py SOURCE, then the kernel step; scripts/build-mali-firmware.py writes package/Mali/mali\_csffw.inc.

### Development findings

- The firmware hands the kernel EL1 with the MMU off and PSCI on SMC; secondary cores started by CPU\_ON arrive at EL2 and the SoC patch drops them to EL1.
- The firmware leaves the eMMC in HS400 and UART2 at 1.5 Mbaud; the drivers rely on both.
- proprietary-files.txt also lists the AP6398S Wi-Fi firmware and nvram from the Rockchip Android vendor tree as optional entries \(fw\_bcm4359c0\_ag.bin for the BCM4359 C0, revision 9, read over SDIO\); no driver loads them yet. The fw\_bcm4359c51a2\_ag.bin of that directory is a 4362a2 build and does not fit this module.

### Completion criteria

- Firmware enters DarwinBoot, publishes the GOP frame buffer and keeps the memory reservations of the board.

### Current limits

- Firmware and its boot flow are documented in uefi-evb10; this repository only pins the inputs.

### Next action

- Record the firmware commit next to each image verification.

### Evidence

- `source`: [Firmware inputs and their digests](https://github.com/Ken-u/UniXNU-evb10/blob/8ae5c74f52aff52adab778561c7e6dac9d31dc78/proprietary-files.txt)
- `device`: [UEFI built from uefi-evb10 94ec4bd with the GPU rail at 0.75 V started from U-Boot's fastboot, the UniXNU menu booted the xnu entry, DarwinBoot published the 640x480 GOP frame buffer and kept the reserved regions of the device tree, boot services ended at 20.8 s and the kernel printed 'kprintf initialized' 0.4 s later \(run v1\)](https://github.com/Ken-u/UniXNU-evb10/blob/8ae5c74f52aff52adab778561c7e6dac9d31dc78/evidence/boot-v1-20261030.txt)
  Command: <code>cd uefi-evb10 &amp;&amp; CAPTURE_SECS=235 EARLY_STOP=0 EXTRA_KERNEL_ARGS="evb10-touch-demo=120 mali-timeline=1" tools/xnu-probe/run-kernel.sh v1</code>. Revision: `94ec4bd00d4d755623ce6cedd84172cbcd238dbd`.

## CPU and interrupts {#cpu}

`device-verified`

Components: `ArmCpu`, `ArmDTPlatform`.

### Hardware and dependencies

- Four Cortex-A55 and four Cortex-A76 at affinities 0x000 to 0x700, GICv3 at 0xfe600000 with redistributors at 0xfe680000 \(128 KiB stride\), 24 MHz architected timer, PSCI over SMC.

### Configuration

- The CPU, GIC and PSCI nodes come from the SoC dtsi \(rk3588-common dts/rk3588.dtsi\); the board DTS enables nothing extra.
- Kernel arguments sheng-smp=1, armcpu-self-ipi=1 and armcpu-mmio-sgi=0 select the secondary-core and IPI paths.
- cpumask=31 starts logical cores 0 to 4 only: the four Cortex-A76 cores, which the SoC device tree lists first, and the boot core, a Cortex-A55. sched-slowcpus=240 marks logical cores 4 to 7 \(the Cortex-A55 cores\) as slow for the scheduler.

### Procedure

- Compile dts/evb10.dts through ./unixnu tree and inspect /cpus, /psci and /arm-io/intc in the generated device tree.
- Boot and read the per-core entry lines on the serial console.

### Development findings

- Inline assembly in this target goes through the Darwin assembler, where ';' starts a comment: "dsb ishst; msr icc\_sgi1r\_el1, %0; isb" assembled to a lone dsb. Earlier conclusions that the GIC ignores ICC\_SGI1R, that the A55 CNTFRQ is zero and that counters differ per core all came from this mistake and were withdrawn. The SoC repository carries the ArmCpu fix; scripts/build-evb10-kernel.sh refuses new inline assembly with ';'.
- With the fix all eight cores run and inter-processor interrupts go through ICC\_SGI1R\_EL1.
- XNU takes the lowest-numbered idle core and the device tree order numbers the cores, so the SoC device tree lists the Cortex-A76 cores first \(logical 0 to 3\) and the boot core, the fifth node, is found by matching its MPIDR with reg. The render server's encoding thread replays a command buffer in 4 ms on a Cortex-A76 and 11 to 14 ms on a Cortex-A55; sched-slowcpus keeps user-interface threads off an idle slow core while a fast one is free or can be preempted \(rk3588-slow-cores.patch, SoC repository\).
- The firmware's regulator table for the Cortex-A76 clusters was compiled as zeros \(the DSC used a macro that exists only in C\), so the clusters were clocked up without more voltage and calibrated at 1.78 GHz. With the table fixed in uefi-evb10 the A76 cores calibrate at 2.23 GHz \(the A55 at 1.86 GHz\); a Cortex-A76 integer loop takes 20 % less time, the 4 ms replay stays the same because it waits for memory.

### Completion criteria

- Every enabled core reaches its entry checkpoint and receives timer and inter-processor interrupts.

### Current limits

- CPU frequency and voltage are managed by the governor of the power area \(docs/power.md\); with rk3588-dvfs=0 the cores run at the clock the firmware left \(Cortex-A76 2.23 GHz measured under the 2.4 GHz request, Cortex-A55 1.86 GHz: the PVTPLL clocks follow the rail voltage, which the firmware leaves at 1.0 V\). No cluster-type properties are set, so the scheduler sees one cluster type, and the slow-core mask is a boot argument. cpumask=31 leaves three Cortex-A55 cores off.

### Next action

- Decide whether to describe the A55 and A76 clusters to the scheduler.

### Evidence

- `source`: [Board device tree on top of the shared SoC description](https://github.com/Ken-u/UniXNU-evb10/blob/8ae5c74f52aff52adab778561c7e6dac9d31dc78/dts/evb10.dts)
- `device`: [The four Cortex-A76 cores reported running at 2230, 2230, 2223 and 2223 MHz with cpumask=31 and sched-slowcpus=240 on the command line; the render server's encoding thread ran on the Cortex-A55 core for 6 of the 504 heavy command buffers and on an A76 core for the other 498, with no panic in 235 s \(run v1\)](https://github.com/Ken-u/UniXNU-evb10/blob/8ae5c74f52aff52adab778561c7e6dac9d31dc78/evidence/boot-v1-20261030.txt)
  Command: <code>cd uefi-evb10 &amp;&amp; CAPTURE_SECS=235 EARLY_STOP=0 EXTRA_KERNEL_ARGS="evb10-touch-demo=120 mali-timeline=1" tools/xnu-probe/run-kernel.sh v1; python3 tools/xnu-probe/cb_table.py v1 --latency</code>. Revision: `833f90fb52890090ad2bdd79285cc527b00d3ead`.

## Memory and DMA {#memory}

`device-verified`

### Hardware and dependencies

- DRAM bank 0x1\_00000000 with size 0x1\_00000000 in the firmware memory map, 2 GiB owned window for the kernel, eMMC controller with 32-bit DMA.

### Configuration

- dts/evb10.dts declares the memory node; payload.dram\_size must equal it.
- payload.adt.owned\_memory\_size = 0x80000000: DarwinBoot allocates this contiguous window from the low bank.

### Procedure

- Compare the firmware memory map, dts/evb10.dts and the owned window reported by DarwinBoot.
- Check DMA buffers of the eMMC driver against the 4 GiB address limit.

### Development findings

- The 4 GiB bank above 4 GiB is the one large region without TF-A, OP-TEE, firmware or Rockchip carve-outs.
- A 256 MiB window left too little memory for the iPadOS userland; 2 GiB fits the firmware's low bank, 3 GiB was refused with Out of Resources. All pages sit below 4 GiB, where the eMMC DMA reaches.
- No IOMMU is used for the eMMC controller; the driver allocates a bounce window below 4 GiB.
- dts/evb10.dts also carries the wlan node that makes the userland start wifid \(a launchd job limited to devices with such a node in the Apple device tree\); it has no registers and no interrupts and is described in the network area.

### Completion criteria

- All handoff regions are accounted for and every DMA engine works inside its allocated range.

### Current limits

- Memory above the 2 GiB window is unused.

### Next action

- Test a larger window by placing the kernel window above 4 GiB.

### Evidence

- `source`: [Memory node and handoff window](https://github.com/Ken-u/UniXNU-evb10/blob/8ae5c74f52aff52adab778561c7e6dac9d31dc78/dts/evb10.dts)
- `device`: [The hand-off kept cma, drm-logo, vendor-storage and ramoops reserved and gave the kernel a window of 0x80000000 bytes; the eMMC reads \(111 block requests, 0 failures\), the VOP2 scanout behind its IOMMU \(paging on\) and the Mali jobs ran inside it for 235 s without a fault or a panic \(run v1\)](https://github.com/Ken-u/UniXNU-evb10/blob/8ae5c74f52aff52adab778561c7e6dac9d31dc78/evidence/boot-v1-20261030.txt)
  Command: <code>cd uefi-evb10 &amp;&amp; CAPTURE_SECS=235 EARLY_STOP=0 EXTRA_KERNEL_ARGS="evb10-touch-demo=120 mali-timeline=1" tools/xnu-probe/run-kernel.sh v1</code>. Revision: `833f90fb52890090ad2bdd79285cc527b00d3ead`.

## Storage and root {#storage}

`device-verified`

Components: `AppleKeyStoreState`.

### Hardware and dependencies

- DesignWare MSHC at 0xfe2e0000, 8-bit eMMC, GPT with userdata at LBA 8459264 to 122142655 \(512-byte blocks\), SHNGROOT manifest image written by unixnu build userdata.

### Configuration

- userdata.first\_lba, last\_lba and windows \(OS, SystemOS\) describe the root image.
- Kernel arguments: emmc=4, emmc-root-trust=1, emmc-systemos-union=1, emmc-data-mount=1, emmc-data-size=2048, emmc-data-persist=1.
- payload.adt.root\_match\_volume\_uuid names the OS volume; packed\_data\_ramdisk = false.

### Procedure

- Build with build-evb10-drivers.py Rk3588Emmc followed by bind-emmc-storage.py; regenerate scripts/data/evb10-storage-interface-audit.json with audit-evb10-storage.py when the kernelcache pin changes.
- scripts/peek-root-image.py reads the manifest of a userdata image without a board.

### Development findings

- The driver subclasses the original IOBlockStorageDevice, so its archive is made by binding the object to the original code at audited addresses.
- Only the last 2049 MiB of userdata, the Data window, is ever written: the first start formats it and the kernel copies /private/var once, after which restarts mount it. Writes showed zero failures in the observed runs.
- A 256 MiB Data volume ran out of space \(ENOSPC\) and stalled SpringBoard; 512 MiB was enough to reach the lock screen, 2048 MiB is the configured size. vnode jetsam killed daemons until /defaults/kern.maxvnodes was set to 66560, which the OS profile now provides.
- The tools directory is split by owner: the thread-sample include belongs to the diagnostics area, while the userland-mounts include keeps, next to the mounts, the periodic process table and the screenshot over the serial line.
- The Data window is a persistent volume: the kernel keeps the tree and preferences of earlier boots \(evb10: Data: persistent volume, seeded by an earlier boot\) and, because a run ends by resetting the board, mounts the container after an unclean unmount by reloading its newest checkpoint.
- The addon mount is generalised \(evb10\_ngpu\_mount\): a second bindfs union of /private/var/ngpu/audio over /System/Library/Audio/Plug-Ins/HAL \(boot argument evb10-audio-hal=1, after the Metal plug-in's mount\) and an mmap grant for /System/Library/Audio/Plug-Ins/HAL/Evb10Audio.driver/, the same as for the Metal bundle. Observed on the board: the mount reaches stage 5 \(the sealed BuiltinAudioPlugin.driver and Evb10Audio.driver/Info.plist both visible\) and the audio server loads the plug-in \(evidence/audio-ipados-20261101.txt\).

### Completion criteria

- The root volume mounts read-only from the OS window and the Data volume mounts read-write across restarts.

### Current limits

- Only eMMC is supported; PCIe NVMe is not used. Every run ends by resetting the board, so the Data container has always been mounted after an unclean unmount; a mount after an orderly shutdown was not exercised.

### Next action

- Repeat the persistence check after a clean unmount, which no run has exercised.

### Evidence

- `source`: [Binding of the eMMC block device to the original storage class](https://github.com/Ken-u/UniXNU-evb10/blob/8ae5c74f52aff52adab778561c7e6dac9d31dc78/scripts/bind-emmc-storage.py)
- `device`: [The SystemOS window is published read-only \(111 block requests, 0 failures\), the root volume of the OS window is accepted read-only, the 2 GiB Data window is published writable and /private/var mounts on it as a persistent volume. Across 56 boots of 2026-10-30, each run ending by a board reset, the transaction id of the Data container rose from 10018 to 16586 and 47 of the boots recovered it after an unclean unmount \(run v1 and the table in the log\)](https://github.com/Ken-u/UniXNU-evb10/blob/8ae5c74f52aff52adab778561c7e6dac9d31dc78/evidence/boot-v1-20261030.txt)
  Command: <code>cd uefi-evb10 &amp;&amp; CAPTURE_SECS=235 EARLY_STOP=0 EXTRA_KERNEL_ARGS="evb10-touch-demo=120 mali-timeline=1" tools/xnu-probe/run-kernel.sh v1</code>. Revision: `833f90fb52890090ad2bdd79285cc527b00d3ead`.

## Display {#display}

`device-verified`

Components: `GopFramebuffer`.

### Hardware and dependencies

- VOP2 with the Esmart3 window on the DSI panel, 1080x1920; UEFI GOP frame buffer; original IOMobileFramebufferLegacy bound to NativeLegacyDisplay.

### Configuration

- Kernel arguments evb10-vop=2, evb10-vop-es2=1, evb10-fb-w=1072, evb10-fb-h=1904, offline-legacy-\* and sheng-vsync=60.
- evb10\_display\_defconfig links the display archive and the link stubs.

### Procedure

- Build both passes with scripts/build-evb10-kernel.sh and boot with a monitor or panel attached.

### Development findings

- The firmware assigns Esmart3 to VP2; writing back the layer-mixer policy of U-Boot makes the window take effect.
- Underruns \(POST\_BUF\_EMPTY\) on the panel path came from the firmware's HDMI0 window \(Esmart2\) fetching at the same time; disabling it with evb10-vop-es2=1 gave zero underruns.
- A frame size of exactly 1080x1920 makes backboardd render the 1242x2208 geometry of other devices and ask for scaling, which the full-frame swap validation rejects; 1072x1904 avoids it.
- Tearing in scanout was removed by waiting for the GPU jobs of a frame before the page flip.
- The kernel prints the gaps of every moving window of frames \(evb10: display gaps\), on the clock of the Metal plug-in's command-buffer timeline, so the hitches of a swipe can be matched with the command buffers. A screenshot over the serial line \(evb10-shot-img\) reads the live frame buffer row by row for several seconds, so moving content tears in it; compare static frames only.
- The late probe of package/LegacyDisplayProbe.cpp also calls evb10\_wifi\_start \(package/Evb10Wifi\), next to the touch and Mali starts; it does nothing unless evb10-wifi=1.
- The display probe also starts package/Evb10Audio \(evb10-audio=N\), after the touch and Wi-Fi drivers; the display kernel's archive list gained libEvb10Audio.a and the display kernel booted with it \(docs/audio.md\).
- The display probe \(package/LegacyDisplayProbe.cpp\) is also where the board starts its late drivers, among them the SoC's frequency governor \(rk3588\_dvfs\_start, power area\); evb10\_display\_defconfig force-loads libRk3588Dvfs.a next to the touch, Wi-Fi, audio and Mali archives, and board.toml builds it before them.
- UniXNU e2fdae4 \(2026-11-06\): AppleKeyStoreState wraps keys in software and needs native\_aks\_device\_id\(\); package/KeyStoreProbe.cpp returns /chosen unique-chip-id + chip-id \(12 bytes\). The EVB10 kernel and payload build with the new UniXNU on the host; the same code ran on the Orange Pi 5, the EVB10 itself did not run \(evidence/host-unixnu-update-20261106.txt\).

### Completion criteria

- The panel shows the lock screen without flicker or tearing.

### Current limits

- Frame rate while scrolling is limited by how fast a heavy frame is encoded and drawn against its deadline \(see GPU\). The panel timing is the firmware's.

### Next action

- Shorten the encoding of heavy frames \(see GPU\), take screenshots from a snapshot, and move presentation to vsync interrupts.

### Evidence

- `source`: [VOP2 scanout presenter](https://github.com/Ken-u/UniXNU-evb10/blob/8ae5c74f52aff52adab778561c7e6dac9d31dc78/package/Evb10Display/NativeLegacyDisplay.cpp)
- `device`: [Checked by hand on the board \(reported 2026-10-30\): the panel works normally](https://github.com/Ken-u/UniXNU-evb10/blob/8ae5c74f52aff52adab778561c7e6dac9d31dc78/evidence/boot-v1-20261030.txt)
  Command: <code>cd uefi-evb10 &amp;&amp; tools/xnu-probe/run-kernel.sh TAG, then look at the panel</code>. Revision: `833f90fb52890090ad2bdd79285cc527b00d3ead`.
- `device`: [The kernel frame buffer \(1072x1904\) is scanned out by VOP2 behind its IOMMU and the display gap log shows 16.6 ms between frames: 52.6 frames per second with the finger down in the scripted swipes 3 to 11 \(run v1\)](https://github.com/Ken-u/UniXNU-evb10/blob/8ae5c74f52aff52adab778561c7e6dac9d31dc78/evidence/boot-v1-20261030.txt)
  Command: <code>cd uefi-evb10 &amp;&amp; CAPTURE_SECS=235 EARLY_STOP=0 EXTRA_KERNEL_ARGS="evb10-touch-demo=120 mali-timeline=1" tools/xnu-probe/run-kernel.sh v1; python3 tools/xnu-probe/frame_phases.py v1</code>. Revision: `833f90fb52890090ad2bdd79285cc527b00d3ead`.
- `host`: [UniXNU 066c8d8 -&gt; e2fdae4: the evb10\_display kernel links \(55922688 bytes\) with the rebased ArmCpu patches and native\_aks\_device\_id, the payload and boot.img build; nothing ran on the board](https://github.com/Ken-u/UniXNU-evb10/blob/8ae5c74f52aff52adab778561c7e6dac9d31dc78/evidence/host-unixnu-update-20261106.txt)
  Command: <code>source host/env.sh &amp;&amp; cd UniXNU-evb10 &amp;&amp; scripts/build-evb10-kernel.sh; cd ../uefi-evb10 &amp;&amp; PUSH=0 REBUILD=1 tools/board/make-payload-boot.sh</code>. Revision: `d73ee34a6f16202e38bfc39379f8b77a53335f8e`.

## Input {#input}

`device-verified`

### Hardware and dependencies

- Goodix GT1158 on I2C5, polled; coordinate grid 720x1280 on a 1080x1920 panel.

### Configuration

- Kernel arguments evb10-touch=1, evb10-touch-xmax=720, evb10-touch-ymax=1280, evb10-hid=1, evb10-hid-input=1, sheng-touch-hid=1.
- evb10-touch-khz sets the I2C5 clock \(100 to 400, default 100\). evb10-touch-demo=SECS plays scripted gestures without a finger from SECS seconds after the first poll \(a swipe up, then left and right swipes of 0.8 s every 7 s\), which is how the frame rate is measured without a person.

### Procedure

- Boot and watch the evb10: touch lines on the console; touch the panel and check the pointer in SpringBoard.

### Development findings

- The controller reports a configured 800x480 but delivers X 9..696 and Y 10..1270: the real grid is 720x1280.
- The input device is one HID device on the IOHIDResource; the original IOHIDEventDriver attaches to it and feeds backboardd.
- The poll runs as a thread call at priority 93 about every 11.5 ms and the master busy-waits: at 100 kHz one tick costs 535 us on average \(the slowest tick of a window of 1000 was 1.2 to 6.4 ms when it was preempted\), about 4.6 % of a fast core; at 400 kHz it costs 150 us \(191 us at most\). The kernel prints the average and the maximum every 1000 ticks.
- At 400 kHz the bus scan still sees 0x14 and 0x5d, reads Goodix product id 1158 and ten touch points, and counts no bus errors.
- evb10-touch-script=SECS plays taps and swipes from a script compiled in from the git-ignored package/Evb10Touch/touch\_script.inc \(scripts/gen-wifi-touch-script.py writes it from the join file\), to drive screens without a person; with evb10-ps and evb10-shot-img the serial log carries screenshots. On the board the lock screen needs two swipes up \(the first is always lost\); taps then open Settings, the Wi-Fi pane, a network's row, the password sheet and its keyboard, so the Settings Wi-Fi flow was checked this way \(docs/network.md, checkpoint 7\). The taps that earlier seemed to miss were Settings failing to start \(see GPU\). One launch in nine of the clean runs \(t45\) showed no Preferences process after the Dock tap and was not explained; a row that disappears from a list because the signal is weak makes a fixed tap land on the next row.
- The touch tick line is followed by a line from the event driver \(package/Evb10Hid\): wrapper installed, contacts begun, contacts at an edge, skipped events and reports with two or more fingers.

### Completion criteria

- Touch coordinates map to the panel and SpringBoard reacts.

### Current limits

- No keyboard, buttons or pen; the controller is polled every 10 ms. The 400 kHz setting was checked on the bus only: a finger on the panel at that speed was not tried.

### Next action

- Use the controller interrupt instead of polling.

### Evidence

- `source`: [I2C master and touch controller driver](https://github.com/Ken-u/UniXNU-evb10/blob/8ae5c74f52aff52adab778561c7e6dac9d31dc78/package/Evb10Touch/Evb10Touch.cpp)
- `device`: [With evb10-touch-khz=400 the poll tick took 150 us on average and 191 us at most over 1000 ticks, the I2C scan found 0x14 and 0x5d, the controller reported product id 1158, and there were no bus errors \(run tk4\)](https://github.com/Ken-u/UniXNU-evb10/blob/8ae5c74f52aff52adab778561c7e6dac9d31dc78/evidence/touch-400khz-tk4-20261030.txt)
  Command: <code>cd uefi-evb10 &amp;&amp; EXTRA_KERNEL_ARGS="evb10-touch-khz=400" tools/xnu-probe/run-kernel.sh tk4</code>. Revision: `11d08ffb699a5a3e8140b27d0dc943ff5b129986`.
- `device`: [Checked by hand on the board \(reported 2026-10-30\): the touch screen works normally](https://github.com/Ken-u/UniXNU-evb10/blob/8ae5c74f52aff52adab778561c7e6dac9d31dc78/evidence/boot-v1-20261030.txt)
  Command: <code>cd uefi-evb10 &amp;&amp; tools/xnu-probe/run-kernel.sh TAG, then touch the screen</code>. Revision: `833f90fb52890090ad2bdd79285cc527b00d3ead`.
- `device`: [The Goodix GT1158 answered at 0x14 on I2C5 at 100 kHz \(product id 1158, axes 720x1280 mapped to 1080x1920\), a poll tick took 536 us on average, and 352 HID reports by t+130 s drove the scripted swipes on the home screen \(run v1\)](https://github.com/Ken-u/UniXNU-evb10/blob/8ae5c74f52aff52adab778561c7e6dac9d31dc78/evidence/boot-v1-20261030.txt)
  Command: <code>cd uefi-evb10 &amp;&amp; CAPTURE_SECS=235 EARLY_STOP=0 EXTRA_KERNEL_ARGS="evb10-touch-demo=120 mali-timeline=1" tools/xnu-probe/run-kernel.sh v1</code>. Revision: `833f90fb52890090ad2bdd79285cc527b00d3ead`.

## GPU {#gpu}

`device-verified`

### Hardware and dependencies

- Mali-G610 \(Valhall CSF\) at 0xfb000000, CSF firmware from proprietary-files.txt, MaliMetal user-space stack \(PanVK, metal2vulkan, Metal plug-in\).

### Configuration

- Kernel arguments mali=8 and mali-metal=1; evb10-gpu-addon=1 makes the payload tool carry the Metal plug-in.
- mali-pll and mali-div choose the clock source and the divider minus one \(default mali-pll=1 mali-div=1: CPLL 1500 MHz over two, 750 MHz\); mali-npll=MHz \(400 to 1100\) retunes NPLL for source 3; mali-epri sets the priority of the encoding thread; mali-aflush=1 flushes surfaces asynchronously. The UEFI build option GPU\_RAIL\_UV sets the GPU rail in microvolts \(default 750000\).
- package/Mali is a submodule; scripts/build-mali-firmware.py generates the firmware include.

### Procedure

- Provid       †º            "ì   ƒº            –º            "ì                   ¯º            "ì   Ω             Ω            "ì   LΩ            XΩ            "ì   LΩ            àΩ            "ì                   ∏Ω            "ì   –Ω            ÿΩ            "ì   –Ω            æ            "ì   –Ω            8æ            "ì   ê∫            `æ            "ì   D∫            òæ (          "ì   »æ            –æ            "ì   ¸æ            (ø X          "ì   pø            Äø 8          "ì   D∫            ¿ø (          "ì                   Ëø            "ì    ¿            @¿            "ì                   h¿            "ì   $ª            à¿            "ì   $ª            ¿¿            "ì   $ª            ¯¿            "ì   $ª            (¡            "ì   $ª            P¡            "ì   $ª            à¡            "ì   dº            ¿¡            "ì   D∫            Ë¡            "ì   ¬            ¬            "ì                   @¬            "ì                   X¬            "ì   ê∫            x¬            "ì                   ê¬            "ì   dº            ∞¬            "ì   dº            Ë¬            "ì   √            (√            "ì   $ª            P√            "ì   |√            ê√            "ì   ê∫            ∏√            "ì   Ù√            ƒ            "ì   Dƒ            Pƒ            "ì                   pƒ            "ì   ê∫            ∞ƒ            "ì                   –ƒ            "ì                   Ëƒ            "ì   ≈            (≈            "ì                   P≈            "ì   D∫            p≈            "ì   ê∫            ò≈            "ì                   ∞≈            "ì   Ã≈            ‡≈            "ì   ê∫            ∆            "ì   4∆            P∆            "ì   |∆            ê∆            "ì                   ∏∆            "ì   LΩ            ‡∆            "ì   LΩ            «            "ì   D«            `«            "ì                   ê«            "ì   4∆            ∏«            "ì   D∫            Ë«            "ì   »             »            "ì   H»            `»            "ì                   ò»            "ì   ¿»            ÿ» 8          "ì   …            (…            "ì                   P…            "ì   Ù√            x…            "ì   ®…            ∏…            "ì   ¯…              0          "ì                   H             "ì   x             †             "ì   $ª            À            "ì                   8À            "ì   ê∫            XÀ            "ì   ê∫            pÀ            "ì                   àÀ            "ì   ê∫            ®À            "ì   ê∫            ¿À            "ì   ËÀ            0Ã P         "ì   ¿Ã             Õ P         "ì   åÕ            †Õ 8          "ì   ‹Õ            Õ 8          "ì                   (Œ            "ì                   PŒ            "ì   dº            pŒ            "ì   dº            òŒ            "ì   ∏Œ            »Œ            "ì   ê∫            ËŒ            "ì   dº            œ            "ì   $ª            Hœ            "ì   dº            Äœ            "ì   ê∫            ®œ            "ì   ¿œ            –œ            "ì   ê∫            œ            "ì   dº             –            hmÄ   ÄC Ä   0ê Ä   Unknown exception       ‡mÄ   ÄC Ä   0ê Ä   `nÄ   ÄC Ä   0ê Ä   8oÄ   ÄC Ä   0ê Ä   ∏oÄ   ÄC Ä   0ê Ä   8pÄ   ÄC Ä   0ê Ä   ∏pÄ   ÄC Ä   0ê Ä   8qÄ   ÄC Ä   0ê Ä   ∏qÄ   †I Ä   ÿrÄ   `X Ä   `w Ä    _ Ä   `_ Ä   0Z Ä   ÄL Ä   –I Ä    A Ä   `rÄ   Ä9 Ä   ‡‚Ä   ‡‚Ä   Å Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ®sÄ    9 Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ¯uÄ   êF Ä   êF Ä   †E Ä   < Ä    E Ä   G Ä   ®tÄ    Y Ä   0Å Ä   `ã Ä   `g Ä   ? Ä   0a Ä   xuÄ   ÄB Ä    f Ä   ‡á Ä   †ä Ä    V Ä   †z Ä    ] Ä   Äs Ä   0X Ä   êv Ä   0g Ä   Äà Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   @ Ä   0n Ä   q Ä   êÅ Ä   Z Ä   †|Ä   @X Ä    w Ä   ^ Ä   0_ Ä   0Z Ä   `L Ä   ∞I Ä   P> Ä   `I Ä   x|Ä   P9 Ä   ‡‚Ä   ‡‚Ä   Å Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   zÄ   8 Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ÄÄ   êF Ä   êF Ä   †E Ä   ∞< Ä    E Ä   G Ä   »~Ä    Y Ä   0Å Ä   `ã Ä   `g Ä   –> Ä   0a Ä   ËÄ   ÄA Ä   pe Ä   @á Ä   ‡â Ä    V Ä   y Ä   @\ Ä   ∞r Ä    X Ä    v Ä   0g Ä   Äà Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   @ Ä   0n Ä   q Ä   pÅ Ä   Y Ä   p}Ä   @X Ä    w Ä   ^ Ä   0_ Ä   0Z Ä   `L Ä   ∞I Ä   –= Ä   `I Ä   òÄ   ¿? Ä   pe Ä   @á Ä   ‡â Ä    V Ä   y Ä   @\ Ä   ∞r Ä    X Ä    v Ä   0g Ä   Äà Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   g Ä   0n Ä   q Ä   pÅ Ä   Y Ä   ‡‚Ä    Ä   ¿Ä    8 Ä    h Ä   ¿{ Ä   Å Ä   c Ä   ∞Å Ä   †Ç Ä   ÄzÄ   P? Ä   pe Ä   @á Ä   ‡â Ä    V Ä   y Ä   @\ Ä   ∞r Ä    X Ä    v Ä    g Ä   Äà Ä   –V Ä   P{ Ä   ^ Ä   0u Ä   @ Ä   g Ä   0n Ä   @o Ä   pÅ Ä   Y Ä   l Ä     Ä   P|Ä   8 Ä    h Ä   ¿{ Ä    Å Ä   c Ä   ∞Å Ä   †Ç Ä   êyÄ   `8 Ä   ‡‚Ä   pAgent  ®ÅÄ   @X Ä    w Ä   ^ Ä   0_ Ä   0Z Ä   `L Ä   ∞I Ä   ê> Ä   `I Ä   xÇÄ    B Ä   pe Ä   @á Ä   ‡â Ä    V Ä   y Ä   @\ Ä   ∞r Ä    X Ä    v Ä   0g Ä   Äà Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   @ Ä   0n Ä   q Ä   pÅ Ä   Y Ä   ¿xÄ   @X Ä    w Ä   ^ Ä   0_ Ä   0Z Ä   `L Ä   ∞I Ä   > Ä   `I Ä   (ÇÄ    @ Ä   pe Ä   @á Ä   ‡â Ä    V Ä   y Ä   @\ Ä   ∞r Ä    X Ä    v Ä   0g Ä   Äà Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   g Ä   0n Ä   q Ä   pÅ Ä   Y Ä   ‡‚Ä    Ä   PÇÄ   08 Ä    h Ä   ¿{ Ä   Å Ä   c Ä   ∞Å Ä   ÄÉ Ä   wÄ   Ä@ Ä   pe Ä   @á Ä   ‡â Ä    V Ä   y Ä   @\ Ä   ∞r Ä    X Ä    v Ä    g Ä   Äà Ä   PW Ä   Ä{ Ä   ‡^ Ä   †u Ä   @ Ä   g Ä   0n Ä   `p Ä   pÅ Ä   Y Ä   `m Ä   Ä Ä   òxÄ   P8 Ä    h Ä   ¿{ Ä   Å Ä   c Ä   ∞Å Ä   ÄÉ Ä   ¯ÉÄ   ¿B Ä   ‡i Ä   Ä} Ä   Å Ä   pd Ä   0Ç Ä   @Ö Ä   ‡‚Ä    Ä   @ Ä   g Ä   ÉÄ   p< Ä   ‡i Ä   Ä} Ä    Å Ä   pd Ä   0Ç Ä   @Ö Ä   êl Ä   ¿~ Ä   @ Ä   †g Ä   pAgents àÜÄ   @@ Ä    f Ä   ‡á Ä   †ä Ä    V Ä   †z Ä    ] Ä   Äs Ä   0X Ä   êv Ä   0g Ä   Äà Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   g Ä   0n Ä   q Ä   êÅ Ä   Z Ä   ‡‚Ä    Ä   ∞ÜÄ   @8 Ä    i Ä   †| Ä   Å Ä   0d Ä   Å Ä   `Ñ Ä   8ÜÄ   ∞: Ä    f Ä   ‡á Ä   †ä Ä    V Ä   †z Ä    ] Ä   Äs Ä   0X Ä   êv Ä   –f Ä   Äà Ä   ‡‚Ä    ^ Ä    ^ Ä    ^ Ä   @ Ä   g Ä   0n Ä   q Ä   êÅ Ä   Z Ä   ‡‚Ä    Ä   ‡‚Ä   `ÜÄ    8 Ä    i Ä   †| Ä   Å Ä   0d Ä   Å Ä   `Ñ Ä   pÑÄ   p: Ä    f Ä   ‡á Ä   †ä Ä    V Ä   †z Ä    ] Ä   Äs Ä   0X Ä   êv Ä   –f Ä   Äà Ä   @V Ä    ^ Ä    ^ Ä    ^ Ä   @ Ä   g Ä   0n Ä   `n Ä   êÅ Ä   Z Ä   –k Ä    Ä   PM Ä   ÜÄ   7 Ä    i Ä   †| Ä   Å Ä   0d Ä   Å Ä   `Ñ Ä   To use batched processing, you must override process_input_messages in the message block.       †ÇÄ   p; Ä    tÄ   †I Ä   Ä= Ä   _PMessage       _PSource                To use ordered message processing, you must override propagate_to_any_targets in the message block.             To use batched processing, you must override propagate_output_messages in the message block.    _PTarget        Deleting link registry before removing all the links    ‡ÄÄ   : Ä   @~Ä   †I Ä   0= Ä   async_send called without registering a callback        sync_send called without registering a callback _Link   ÿÜÄ    C Ä   ¿j Ä   `~ Ä   Å Ä   ∞d Ä   pÇ Ä   Ü Ä   XáÄ   ∞E Ä   ∞E Ä    H Ä   –P Ä   ¿G Ä   êI Ä   ÿáÄ   pF Ä   pF Ä   I Ä   0Q Ä   ‡G Ä   êI Ä   XàÄ   @C Ä   ¿j Ä   `~ Ä   Å Ä   ∞d Ä   pÇ Ä   Ü Ä   ÿàÄ   –E Ä   –E Ä   H Ä   ‡P Ä   ¿G Ä   êI Ä   XâÄ   PF Ä   PF Ä   H Ä    Q Ä   ¿G Ä   êI Ä   ÿâÄ   F Ä   F Ä   0H Ä    Q Ä   ¿G Ä   êI Ä   XäÄ   E Ä   E Ä   0H Ä   P Ä   ¿G Ä   êI Ä   ÿäÄ   0F Ä   0F Ä   êH Ä   Q Ä   ¿G Ä   êI Ä   XãÄ   ∞9 Ä   –d Ä   `Ü Ä   ∞à Ä   pU Ä   Py Ä   p[ Ä   ¿q Ä   ‡W Ä   ‡u Ä   ÿãÄ   `X Ä   `w Ä    _ Ä   `_ Ä   0Z Ä   ÄL Ä   –I Ä   ¿@ Ä   XåÄ   ; Ä    e Ä   êÜ Ä   ‡à Ä   êU Ä   Äy Ä   †[ Ä   q Ä   X Ä   v Ä   ÿåÄ   : Ä   –d Ä   `Ü Ä   ∞à Ä   pU Ä   Py Ä   p[ Ä   ¿q Ä   ‡W Ä   ‡u Ä   XçÄ   0< Ä    e Ä   êÜ Ä   ‡à Ä   êU Ä   Äy Ä   †[ Ä   q Ä   X Ä   v Ä   link_target is not supported on _AnonymousOriginator    release_ref is not supported on _AnonymousOriginator    acquire_ref is not supported on _AnonymousOriginator    release is not supported on _AnonymousOriginator        consume is not supported on _AnonymousOriginator        reserve is not supported on _AnonymousOriginator        unlink_targets is not supported on _AnonymousOriginator unlink_target is not supported on _AnonymousOriginator  "ì                   H–            "ì   `–            h– 0          "ì   ú–            ®– 0          "ì   ê∫            Ë–            "ì   —            —            ÿçÄ   ÄC Ä   0ê Ä   bad allocation  "ì   T—    d—    †— @          "ì   “    8“    ∞“ `          "ì                   8”            "ì                   P”            "ì   ê∫            p”            "ì   –”            ‡”            "ì   ‘            8‘            "ì   ê∫            à‘            "ì   ê∫            ∞‘            XéÄ   ÄC Ä   0ê Ä   XêÄ   ÄC Ä   0ê Ä   ®èÄ   ò Ä    ú Ä   (èÄ   êò Ä    ú Ä   ‡‚Ä   –èÄ   0ò Ä    ú Ä   @ú Ä    Ä@¿ †`‡êP–0∞pàH»(®hËòXÿ8∏x¯ÑDƒ$§d‰îT‘4¥tÙåLÃ,¨lÏú\‹<º|¸ÇB¬"¢b‚íR“2≤rÚ
äJ *™jÍöZ⁄:∫z˙ÜF∆&¶fÊñV÷6∂vˆéNŒ.ÆnÓû^ﬁ>æ~˛ÅA¡!°a·ëQ—1±qÒ	âI…)©iÈôYŸ9πy˘ÖE≈%•eÂïU’5µuıçMÕ-≠mÌù]›=Ω}˝ÉC√#£c„ìS”3≥sÛãKÀ+´kÎõ[€;ª{˚áG«'ßgÁóW◊7∑w˜èOœ/ØoÔü_ﬂ?øˇ"ì                   –‘            "ì   ê∫            ¯‘            "ì   $’    D’    p’ 0          "ì   ÿ’            ‡’ 0          "ì                   ÷            "ì                   (÷            ÿêÄ   ‡‚Ä   ‡‚Ä   ‡‚Ä   ¶ Ä   ‡‚Ä   ‡‚Ä   "ì                   @÷            "ì   T—    d÷    ê÷            "ì   T—    ÿ÷     ◊ X          "ì   ÿ    4ÿ 	   êÿ             ëÄ   ÄC Ä   0ê Ä   àëÄ   ÄC Ä   0ê Ä   íÄ   ÄC Ä   0ê Ä   êíÄ   ÄC Ä   0ê Ä   Index out of range      Index out of segments table range       Index is inside segment which failed to be allocated    argument to concurrent_vector::reserve() exceeds concurrent_vector::max_size()  "ì                   Ÿ            "ì   8Ÿ            HŸ            "ì   àŸ            òŸ            "ì   ÃŸ            ËŸ            "ì   ⁄            0⁄            "ì   d⁄            p⁄            "ì   d⁄            †⁄            "ì   `€            p€            "ì   º€            –€            "ì                   8‹            ìÄ   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   P» Ä   ËìÄ   ¿” Ä   ‡‚Ä   ‡” Ä   ‡‚Ä   ‡‚Ä   Ä» Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   0“ Ä   @“ Ä   P“ Ä   `“ Ä   †” Ä   ‡‚Ä   îÄ   ÄC Ä   0ê Ä   "ì                   p‹            "ì   î‹            †‹ H          "ì   ‰‹            ¯‹ @          "ì   LΩ            @›            "ì   t›         	   ê› ê          "ì                    ﬁ            "ì   LΩ            (ﬁ            "ì   \ﬁ            pﬁ            "ì   LΩ            ∏ﬁ            êîÄ   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ïÄ   êÙ Ä    ^ Ä    ^ Ä    Å Ä    ^ Ä   àïÄ   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   †ˆ Ä   ñÄ   ∞ı Ä   PÙ Ä   Ò Ä   p¯ Ä    ¯ Ä   †ˆ Ä   êñÄ    ˆ Ä    ^ Ä   @ Ä   ¿¯ Ä    ^ Ä   †ˆ Ä   óÄ   Ù Ä    ^ Ä   ¿Ò Ä   @¯ Ä    ^ Ä   †óÄ   `Ò Ä   pEvents òÄ   pÄ   0ê Ä   òòÄ   pÄ   0ê Ä    ôÄ   ÄC Ä   0ê Ä   †ôÄ   ÄC Ä   0ê Ä    öÄ   ÄC Ä   0ê Ä   †öÄ   ÄC Ä   0ê Ä    õÄ   ÄC Ä   0ê Ä   †õÄ   ÄC Ä   0ê Ä    úÄ   ÄC Ä   0ê Ä   †úÄ   ÄC Ä   0ê Ä    ùÄ   ÄC Ä   0ê Ä   †ùÄ   ÄC Ä   0ê Ä    ûÄ   ÄC Ä   0ê Ä   †ûÄ   ÄC Ä   0ê Ä    üÄ   ÄC Ä   0ê Ä   †üÄ   ÄC Ä   0ê Ä    †Ä   PÄ   @Ä   PÄ   †Ä   pScheduler      "ì   ﬂ            ﬂ            "ì                   @ﬂ            †Ä   ¿” Ä   êÄ   ‡” Ä   –Ä   Ä   PÄ   PÄ   †Ä   ¿Ä    Ä    Ä   @Ä   0“ Ä   @“ Ä   P“ Ä   `“ Ä   †” Ä    “ Ä   x°Ä    !Ä   ‡ Ä   ªÄ   pÄ    Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   PÄ   ‡‚Ä   X¢Ä    !Ä   ‡ Ä   ªÄ   pÄ    Ä   êÄ   ÄÄ   0 Ä   Ä   êÄ   pContext        switchState     "ì                   ®ﬂ            "ì                    ‡            "ì   $‡            0‡            "ì   `‡            p‡            @§Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   £Ä   ê/Ä   ¿/Ä   ∞/Ä    5Ä   ‡*Ä   Ä%Ä    *Ä   4Ä   @ Ä   §Ä   †/Ä   ‡/Ä   ‡” Ä   Ä:Ä   `1Ä   @%Ä   0(Ä   ê=Ä   p5Ä    3Ä   ¿'Ä    /Ä   0“ Ä   @“ Ä   P“ Ä   `“ Ä   †” Ä   ‡‚Ä   pThreadProxy            -CÎ‚6?¸©Ò“Mbp?333333√?      $@      ø        ˇˇˇˇˇˇˇˇˇˇˇˇˇˇk e r n e l 3 2 . d l l         SetThreadGroupAffinity  GetThreadGroupAffinity  GetCurrentProcessorNumberEx     GetLogicalProcessorInformationEx              %   C   I   ó         "ì   §·            ∞·            "ì                   ¯·            "ì                   (‚            "ì                   @‚            Lock already taken      Lock already taken as a writer  "ì                   h‚            "ì   §‚            ∏‚            "ì   ‚            „            "ì   P„            X„            "ì   P„            x„            "ì   P„            ò„            "ì   »„            –„ @          "ì   ‰            (‰ H          "ì   å‰            †‰            "ì   ‹‰            ‰            "ì   ê∫            0Â            "ì   dÂ            xÂ            "ì   ê∫            ËÂ            "ì   0Ê            8Ê            "ì   \Ê            pÊ            "ì   ê∫            ∞Ê            "ì   ÏÊ            ¯Ê (          "ì   @Á            PÁ            "ì   ‹‰            0Ë            •Ä   PäÄ   0äÄ   à•Ä   ∞äÄ   @äÄ   pãÄ    äÄ   äÄ   ¶Ä   ∞†Ä   0°Ä   ¿†Ä   0àÄ    äÄ   @ Ä   dwAffinityMask  count   pGroupAffinity  version HØºöÚ◊z>      ?"ì   ÄÈ            êÈ 0          "ì                   ¿È            "ì   ê∫             Í            "ì   4Í            hÍ 0          "ì   ê∫            –Í            "ì   ê∫            8Î            "ì   hÎ            pÎ            ®ßÄ   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   0æÄ    ®Ä   êæÄ   ‡‚Ä   ‡‚Ä   ‡‚Ä   ÿ¶Ä   êŒÄ   ê/Ä   ÀÄ   0ÀÄ   `æÄ   ê»Ä   ‡‚Ä   0ÕÄ   ‡‚Ä   ¿ƒÄ   proc           "ì   ÿÎ         	   0Ï @          "ì                   êÏ            "ì   ºÏ            –Ï            "ì   T—    Ì    8Ì            "ì   ∏Ì            ¿Ì 0          "ì   ê∫            ‡Ì            "ì    Ó            Ó (          "ì   ê∫            8Ó            "ì   ê∫            `Ó            "ì   P„            †Ó            "ì   »Ó            ÿÓ            "ì   Ô         	   0Ô Ä          "ì   ê∫            òÔ            "ì   ¿Ô            »Ô            "ì   Ô                         "ì   à            ò            "ì   ê∫            Ò            "ì   4Ò            @Ò            "ì   hÒ            pÒ            ®©Ä   ¿‹Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä    ™Ä   0›Ä   H™Ä   ê‹Ä   »´Ä   ‹Ä    ¸Ä   0àÄ   0˘Ä   –
Ä   PÄ   `Ä   ∞·Ä   `ÈÄ   pÈÄ   êÄ   Ä   PÄ   ‡‚Ä   `Ä    
Ä   ‡‚Ä   @ Ä   `Ä   ∞Ä   ∞ÍÄ   ‚Ä    Å Ä   ‡‚Ä   »™Ä    ‹Ä   ¿î Ä   †ë Ä   ¿˘Ä   H®Ä   êŒÄ   ê/Ä   ÀÄ   0ÀÄ   `æÄ   ê»Ä   pî Ä   0ÕÄ   ê‡Ä   ¿ƒÄ   H´Ä    ‹Ä   @ Ä   †ë Ä   ¿˘Ä   –®Ä   êŒÄ   ê/Ä   ÀÄ   0ÀÄ   `‹Ä   0Ä   ¿Ä   Ä    ·Ä   Ä   eventObject     ppVirtualProcessorRoots SchedulerKind   MaxConcurrency  MinConcurrency  TargetOversubscriptionFactor    LocalContextCacheSize   ContextStackSize        ContextPriority SchedulingProtocol      DynamicProgressFeedback WinRTInitialization     MaxPolicyElementKey     "ì   T—    ®Ò    –Ò            "ì   Ú            (Ú            "ì   lÚ            ÄÚ 0          "ì   ºÚ            »Ú            "ì   Û            Û            "ì   dÂ            HÛ            "ì   ÑÛ            òÛ            "ì   –Û            ‡Û            "ì   å‰             Ù            "ì   ê∫            XÙ            "ì   ê∫            ÄÙ            "ì   ®Ù            ∞Ù            "ì                   ÿÙ            H¨Ä   Ä=Ä   ∞>Ä   .Ä   ?Ä   ¿>Ä   †0Ä   –1Ä   Ä5Ä   05Ä   03Ä   pExecutionResource      "ì   ¯Ù            ı            "ì   8ı            Hı            "ì   Tˆ            hˆ                           0   @   P   `   p   Ä   ê   †   ∞   ¿   –   ‡              0  @  P  `  p  Ä  ê  †  ∞  ¿  –  ‡          @  `  Ä  †  ¿  ‡        @  `  Ä  †  ¿  ‡     @  Ä  ¿     @  Ä  ¿     @  Ä  ¿     @  Ä  ¿     Ä   	  Ä	   
  Ä
     Ä     Ä     Ä     Ä     Ä                                                             "ì                   êˆ            "ì                   ®ˆ            "ì                   ¿ˆ            "ì   T—    ‰ˆ     ˜ (          "ì   Ä˜            à˜            "ì   Ä˜            ¿˜            "ì   ê∫            ˜            "ì   T—     ¯    H¯            "ì   T—    à¯    ∞¯            "ì   T—    ¯¯ 	   @˘ 8          "ì   ∏˘            ¿˘            "ì   ˘            ¯˘            "ì   8˙            @˙ 8          "ì   `€            Ä˙            "ì   ∞˙            ∏˙            "ì   ‹˙            Ë˙            ≠Ä   0uÄ    ú Ä   ê≠Ä   ‡tÄ    ú Ä   ÆÄ   ÄtÄ   "ì                   ˚            "ì   (˚            8˚            "ì   `˚            p˚            "ì   ú˚            ∏˚            "ì   Ë˚            ˚            "ì   ¸             ¸            "ì   D¸            P¸            †∞Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   àÆÄ   ê/Ä   ¿/Ä   ∞/Ä    5Ä   ‡*Ä   Ä%Ä    *Ä   4Ä   @ Ä    ØÄ   †/Ä   ‡/Ä   ‡” Ä   Ä:Ä   `1Ä   0ñÄ   0(Ä   ê=Ä   p5Ä    3Ä   ¿'Ä    /Ä   0“ Ä   @“ Ä   P“ Ä   `“ Ä   †” Ä    Ä   HØÄ   òÄ   pòÄ   0òÄ   ñÄ   `òÄ   @ Ä   @ Ä   x∞Ä   @ñÄ    ¸Ä   0àÄ   PòÄ   –
Ä   PÄ   `Ä   ∞·Ä   `ÈÄ   pÈÄ   êÄ   Ä   PÄ    òÄ   `Ä    
Ä   @óÄ   @ Ä   `Ä   ∞Ä   ∞ÍÄ   ‚Ä    Å Ä   ∞óÄ   "ì                   p¸            p±Ä   `öÄ   ‡‚Ä   ‡‚Ä   ‡‚Ä   öÄ   ‡‚Ä   "ì   ê¸                            "ì   ¥¸            ¿¸            "ì   ‡¸            Ë¸            "ì                   ˝            "ì   (˝            @˝            ò±Ä   `öÄ   0#Ä   –"Ä   ∞°Ä   êúÄ   !Ä    ≤Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä   ‡‚Ä    ùÄ       @         x≥Ä   0†Ä   pûÄ   ‡‚Ä   ‡‚Ä   †I Ä   `úÄ   ‡‚Ä   ‡‚Ä   ‡‚Ä   PûÄ   ò≤Ä   0†Ä   üÄ   üÄ    †Ä   †I Ä   –úÄ   Ä°Ä   0ùÄ   †Ä   PûÄ   "ì   Ä˝            à˝            †≥Ä   ¢Ä    “ Ä    “ Ä    ∂Ä   ÆÄ   `πÄ   0±Ä    ∏Ä   Ä¥Ä   "ì   ®˝            ∞˝            "ì                   –˝            "ì                   ˛            p¥Ä   †¢Ä   ‡‚Ä   Ë¥Ä   0£Ä   †£Ä   £ó∂˜µM;Mæqƒ“ÑÊY/}J±rLp>Bí¯~mdºπ*ä	‚
1GÑ¢’|äRaø£Ëk®êCú`Sêπi“,†'WæPEÇV˜iòq˛À«NÖ~ƒÕZ@µ≤™˜…Á‘_Ä'/vÃNñ˙~∞ùD0/∆¶y»_RI§cÆÏ^∏[“'ı[yDéà∫ºdΩø 3±µ—=ÏÙIò£FMûFÇk⁄»1eaB@ãíîû1_MÑÖ◊∑\fù]F∫·FT4å∑µπòH¢∆yI‹Ì"ì    ˛            (˛ 0          "ì                   h˛            a d v a p i 3 2 . d l l         RegisterTraceGuidsW     UnregisterTraceGuids    TraceEvent      GetTraceLoggerHandle    GetTraceEnableLevel     GetTraceEnableFlags     "ì                   ò˛            "ì   º˛            »˛            hµÄ   –≠Ä    “ Ä    “ Ä    ∂Ä   ÆÄ   `πÄ   0±Ä    ∏Ä   Ä¥Ä   c o m b a s e . d l l   RoInitialize    RoUninitialize  "ì   ˇ             ˇ            "ì   Tˆ            Pˇ            "ì   º˛            ∞ˇ            "ì   ‡ˇ            ˇ            [ % d : % d : % d : % d ( % d ) ]       CreateRemoteThreadEx    CreateUmsCompletionList CreateUmsThreadContext  DeleteProcThreadAttributeList   DeleteUmsCompletionList DeleteUmsThreadContext  DequeueUmsCompletionListItems   EnterUmsSchedulingMode  ExecuteUmsThread        GetCurrentUmsThread     GetNextUmsListItem      GetUmsCompletionListEvent       InitializeProcThreadAttributeList       QueryUmsThreadInformation       SetUmsThreadInformation UmsThreadYield  UpdateProcThreadAttribute       êµÄ   ¿”Ä           ˇˇˇˇˇˇˇˇˇˇˇˇˇˇˇˇ        ∂Ä   ÄC Ä   0ê Ä   bad array new length     ´Ä   ¿´Ä               ,]       ]   å∂ å¢     ,]       Ï  Ï∂ Ï¢                                                                                               HqÄ                   `Ä   hÄ   ÿÄ   §       u                                                                                                                               Äq êm hm                            ®m         ∏m             Äq         ˇˇˇˇ    @   êm                        ‡q n ‡m                             n         8n ∏m                 ‡q        ˇˇˇˇ    @   n                        r àn `n                            †n         ¿n 8n ∏m                     r        ˇˇˇˇ    @   àn                         o         o             8r         ˇˇˇˇ    @   Ën                        ®q `o 8o                            xo         êo ∏m                 ®q        ˇˇˇˇ    @   `o                        pr ‡o ∏o                            ¯o         p ∏m                 pr        ˇˇˇˇ    @   ‡o                        †r `p 8p                            xp         êp ∏m                 †r        ˇˇˇˇ    @   `p                        ÿr ‡p ∏p                            ¯p         q ∏m                 ÿr        ˇˇˇˇ    @   ‡p                        s `q 8q                            xq         êq ∏m                 s        ˇˇˇˇ    @   `q                        ∏x ‡q ∏q                            ¯q         r 8r                 ∏x        ˇˇˇˇ    @   ‡q             8r        ˇˇˇˇ    @   Ën                        ¯x àr `r                            †r         ∞r             ¯x         ˇˇˇˇ    @   àr                        0y  s ÿr                            s         0s Xs                 0y        ˇˇˇˇ    @    s             êy         ˇˇˇˇ    @   Äs                        òs         Xs                        Ëy –s ®s                            Ës         ¯s             Ëy         ˇˇˇˇ    @   –s                        z Ht  t                            `t         Ät r 8r                     z        ˇˇˇˇ    @   Ht                        Pz –t ®t                            Ët          u (u                 Pz        ˇˇˇˇ    @   –t             òz         ˇˇˇˇ    @   Pu                        hu         (u                        ‡z †u xu                            ∏u         –u ¯s                 ‡z        ˇˇˇˇ    @   †u                        Ä{  v ¯u                            8v         Pv xv                 Ä{        ˇˇˇˇ    @    v             |         ˇˇˇˇ    @   †v                        ∏v         xv                        ‡v         v             `|         ˇˇˇˇ    @   »v                        ®| @w w                           Xw         àw ∞w x ¯s px                             ®|        ˇˇˇˇ    @   @w             |        ˇˇˇˇ    @   ÿw                       w         ∞w x ¯s px                         ¿}        ˇˇˇˇ    @   @x                        Xx         x ¯s                 ¯x     –  ˇˇˇˇ    @   àr                –      ®| @w òx                            `~ Ëx ¿x                             y         y @y                 `~        ˇˇˇˇ    @   Ëx             ¿~         ˇˇˇˇ    @   hy                        Äy         @y                         ∏y êy                            –y         ‡y                      ˇˇˇˇ    @   ∏y                        @ 0z z                            Hz         Xz             @         ˇˇˇˇ    @   0z                        ê ®z Äz                           ¿z         z { Ä{ Xz ÿ{                             ê        ˇˇˇˇ    @   ®z                     ˇˇˇˇ    @   @{                       X{         { Ä{ Xz ÿ{                         Å        ˇˇˇˇ    @   ®{                        ¿{         Ä{ Xz                 ‡Å     –  ˇˇˇˇ    @    |                        |         (|             ‡Å         ˇˇˇˇ    @    |                –      ê ®z P|                            ‡Å  | x|                            0Ç »| †|                            ‡|         ¯|  }                 0Ç        ˇˇˇˇ    @   »|             †Ç         ˇˇˇˇ    @   H}                        `}          }                        É ò} p}                            ∞}         »} }                 É        ˇˇˇˇ    @   ò}             ÄÉ         ˇˇˇˇ    @   ~                        0~         }                        É h~ @~                            Ä~         †~ r 8r                     É        ˇˇˇˇ    @   h~                        @Ñ ~ »~                                       H                 @Ñ        ˇˇˇˇ    @   ~             †Ñ         ˇˇˇˇ    @   p                        à         H                         @{ ò                    –       @{ ¿                            Å ®{ Ë                             Ö 8Ä Ä                            PÄ         hÄ xv                  Ö        ˇˇˇˇ    @   8Ä                        ®Ä         ∏Ä             ¿Ö         ˇˇˇˇ    @   êÄ                        0Ü Å ‡Ä                             Å         0Å             0Ü         ˇˇˇˇ    @   Å                        pÅ         ÄÅ             –Ü         ˇˇˇˇ    @   XÅ                         á –Å ®Å                            ËÅ          Ç Xs                  á        ˇˇˇˇ    @   –Å                        | ÿw (Ç                    –      | ÿw PÇ                            ¿} @x xÇ                            Äá »Ç †Ç                            ‡Ç         Ç             Äá         ˇˇˇˇ    @   »Ç                         à @É É                            XÉ         xÉ †É ∞r                      à        ˇˇˇˇ    @   @É             Pà        ˇˇˇˇ    @   »É                        ‡É         †É ∞r                            Pà »É ¯É                            8Ñ         HÑ             Ëà         ˇˇˇˇ    @    Ñ                         â òÑ pÑ                           ∞Ñ         ËÑ Ö ÄÖ –u ¯s ËÖ                                  â        ˇˇˇˇ    @   òÑ             pâ        ˇˇˇˇ    @   8Ö                       PÖ         Ö ÄÖ –u ¯s ËÖ                             –â        ˇˇˇˇ    @   ®Ö                       ¿Ö         ÄÖ –u ¯s ËÖ                         ‡Å     ∏  ˇˇˇˇ    @    |                ∏       â òÑ Ü                            pâ 8Ö 8Ü                    ∏      pâ 8Ö `Ü                            –â ®Ö àÜ                    ∏      –â ®Ö ∞Ü                            ¿ä  á ÿÜ                            á         0á (|                 ¿ä        ˇˇˇˇ    @    á                        ∞ã Äá Xá                            òá         ∞á ÄÅ                 ∞ã        ˇˇˇˇ    @   Äá                         å  à ÿá                            à         0à HÑ                  å        ˇˇˇˇ    @    à                        ∞å Äà Xà                            òà         ∞à ∞r                 ∞å        ˇˇˇˇ    @   Äà                        @ç  â ÿà                            â         0â v                 @ç        ˇˇˇˇ    @    â                        @é Äâ Xâ                            òâ         ∞â v                 @é        ˇˇˇˇ    @   Äâ                        `è  ä ÿâ                            ä         0ä v                 `è        ˇˇˇˇ    @    ä                        Äê Ää Xä                            òä         ∞ä ∏Ä                 Äê        ˇˇˇˇ    @   Ää                        ‡ë  ã ÿä                            ã         0ã v                 ‡ë        ˇˇˇˇ    @    ã                         ì Äã Xã                            òã         ∞ã Xz                  ì        ˇˇˇˇ    @   Äã                        `ì  å ÿã                            å         0å  }                 `ì        ˇˇˇˇ    @    å                        –ì Äå Xå                            òå         ∞å Xz                 –ì        ˇˇˇˇ    @   Äå                        0î  ç ÿå                            ç         0ç ¯s                 0î        ˇˇˇˇ    @    ç                        xî Äç Xç                            òç         ∞ç ¯s                 xî        ˇˇˇˇ    @   Äç                        ∏î  é ÿç                            é         0é ∏m                 ∏î        ˇˇˇˇ    @    é                        ‡î Äé Xé                            òé         ∞é ∏m                 ‡î        ˇˇˇˇ    @   Äé             (ï         ˇˇˇˇ    @    è                        è         ÿé                        `ï Pè (è                            hè         Äè ÿé                 `ï        ˇˇˇˇ    @   Pè                        (ï  è ®è                            ∞ï ¯è –è                            ê         0ê Äè ÿé                     ∞ï        ˇˇˇˇ    @   ¯è                        ñ Äê Xê                            òê         ∞ê ∏m                 ñ        ˇˇˇˇ    @   Äê                        | †v ÿê                            `ñ (ë  ë                            @ë         `ë 8n ∏m                     `ñ        ˇˇˇˇ    @   (ë                        àñ ∞ë àë                            »ë         Ëë 8n ∏m                     àñ        ˇˇˇˇ    @   ∞ë                        8ñ 8í í                            Pí         hí ∏m                 8ñ        ˇˇˇˇ    @   8í                        ∞ñ ∏í êí                            –í         í hí ∏m                     ∞ñ        ˇˇˇˇ    @   ∏í                        ÿñ @ì ì                            Xì         hì             ÿñ         ˇˇˇˇ    @   @ì                        ®ì         ¿ì hì                 ó        ˇˇˇˇ    @   êì                        ó êì Ëì                            @ó 8î î                            Pî         hî ∏m                 @ó        ˇˇˇˇ    @   8î                        Äó ∏î êî                            –î         ‡î             Äó         ˇˇˇˇ    @   ∏î                        ∏ó 0ï ï                            Hï         `ï ‡î                 ∏ó        ˇˇˇˇ    @   0ï                        ¯ó ∞ï àï                            »ï         ‡ï ‡î                 ¯ó        ˇˇˇˇ    @   ∞ï                        8ò 0ñ ñ                            Hñ         hñ ‡ï ‡î                     8ò        ˇˇˇˇ    @   0ñ                        pò ∏ñ êñ                            –ñ         ñ ‡ï ‡î                     pò        ˇˇˇˇ    @   ∏ñ                        ®ò @ó ó                            Xó         xó `ï ‡î                     ®ò        ˇˇˇˇ    @   @ó                        ò »ó †ó                            ‡ó         ó             ò         ˇˇˇˇ    @   »ó                        Pô @ò ò                            Xò         pò ∏m                 Pô        ˇˇˇˇ    @   @ò                        †ô ¿ò òò                            ÿò         ¯ò pò ∏m                     †ô        ˇˇˇˇ    @   ¿ò                        Ëô Hô  ô                            `ô         xô ∏m                 Ëô        ˇˇˇˇ    @   Hô                         ö »ô †ô                            ‡ô         ¯ô ∏m                  ö        ˇˇˇˇ    @   »ô                        `ö Hö  ö                            `ö         xö ∏m                 `ö        ˇˇˇˇ    @   Hö                        †ö »ö †ö                            ‡ö         ¯ö ∏m                 †ö        ˇˇˇˇ    @   »ö                        ‡ö Hõ  õ                            `õ         xõ ∏m                 ‡ö        ˇˇˇˇ    @   Hõ                         õ »õ †õ                            ‡õ         ¯õ ∏m                  õ        ˇˇˇˇ    @   »õ                        `õ Hú  ú                            `ú         xú ∏m                 `õ        ˇˇˇˇ    @   Hú                        òõ »ú †ú                            ‡ú         ¯ú ∏m                 òõ        ˇˇˇˇ    @   »ú                        ‡õ Hù  ù                            `ù         xù ∏m                 ‡õ        ˇˇˇˇ    @   Hù                        0ú »ù †ù                            ‡ù         ¯ù ∏m                 0ú        ˇˇˇˇ    @   »ù                        Äú Hû  û                            `û         xû ∏m                 Äú        ˇˇˇˇ    @   Hû                        »ú »û †û                            ‡û         ¯û ∏m                 »ú        ˇˇˇˇ    @   »û                        ù Hü  ü                            `ü         xü ∏m                 ù        ˇˇˇˇ    @   Hü                        Xù »ü †ü                            ‡ü         ¯ü ∏m                 Xù        ˇˇˇˇ    @   »ü                        àù H†  †                            `†         x† ††                 àù        ˇˇˇˇ    @   H†             »ù         ˇˇˇˇ    @   »†                        ‡†         ††                         û ° †                            0°         P° ¿ì hì                      û        ˇˇˇˇ    @   °                        @û †° x°                            ∏°         ÿ°  ¢ ††                     @û        ˇˇˇˇ    @   †°             Äû        ˇˇˇˇ    @   (¢                        @¢          ¢ ††                            ¿û Ä¢ X¢                            ò¢         ¿¢ ÿ°  ¢ ††                         ¿û        ˇˇˇˇ    @   Ä¢             ü        ˇˇˇˇ    @   £                       (£         Ë¢ P£ †£ »£                         Hü         ˇˇˇˇ    @   x£                        ê£         P£             ó       ˇˇˇˇ    @   êì             ÿñ        ˇˇˇˇ    @   @ì                        ü £ £                           ü £ §                            Hü x£ @§                            Ä§         ê§             Äü         ˇˇˇˇ    @   h§                        –§         ‡§             ¿ü         ˇˇˇˇ    @   ∏§                        ü 0• •                            H•         `• ê§                 ü        ˇˇˇˇ    @   0•                        @† ∞• à•                            »•         ‡• ‡§                 @†        ˇˇˇˇ    @   ∞•                        à† 0¶ ¶                            H¶         `¶ à¶                 à†        ˇˇˇˇ    @   0¶             »†         ˇˇˇˇ    @   ∞¶                        »¶         à¶                         °  ß ÿ¶                            ß         0ß Xß                  °        ˇˇˇˇ    @    ß             @°         ˇˇˇˇ    @   Äß                        òß         Xß                        @° Äß ®ß                 p°         ˇˇˇˇ    @   ¯ß                        ®         –ß                        p° ¯ß  ®                            ¿° p® H®                            à®         ®® 0ß Xß                     ¿°        ˇˇˇˇ    @   p®                        ¢ ¯® –®                            ©         0© 0ß Xß                     ¢        ˇˇˇˇ    @   ¯®             H¢         ˇˇˇˇ    @   Ä©                        ò©         X©                        Ä¢ –© ®©                            Ë©         ¯©             Ä¢         ˇˇˇˇ    @   –©                        H¢ Ä©  ™                            ∞¢ p™ H™                            à™         †™ X©                 ∞¢        ˇˇˇˇ    @   p™                        ¢ ™ »™                            ´          ´ –ß                 ¢        ˇˇˇˇ    @   ™                        @£ p´ H´                            à´         †´ –ß                 @£        ˇˇˇˇ    @   p´                        à£ ´ »´                            ¨          ¨ ¯©                 à£        ˇˇˇˇ    @   ´                        ¿£ p¨ H¨                            à¨         †¨ »¨                 ¿£        ˇˇˇˇ    @   p¨              §         ˇˇˇˇ    @   ¨                        ≠         »¨                        8§ @≠ ≠                            X≠         h≠             8§         ˇˇˇˇ    @   @≠                        x§ ∏≠ ê≠                            –≠         Ë≠ h≠                 x§        ˇˇˇˇ    @   ∏≠                        ¿§ 8Æ Æ                            PÆ         `Æ             ¿§         ˇˇˇˇ    @   8Æ                         • ∞Æ àÆ                           »Æ         ¯Æ Ë¢ P£ †£ »£                              •        ˇˇˇˇ    @   ∞Æ                        • ∞Æ  Ø                            `• pØ HØ                           àØ         ∞Ø ÿØ (∞ P∞                         `•        ˇˇˇˇ    @   pØ             †•         ˇˇˇˇ    @    ∞                        ∞         ÿØ             à£       ˇˇˇˇ    @   ´             Ä¢        ˇˇˇˇ    @   –©                       `• pØ x∞                            †•  ∞ †∞                 –•        ˇˇˇˇ    @   ∞                        ±         »∞  ±                 ¶         ˇˇˇˇ    @   H±                        `±          ±                        –• ∞ p±                            8¶ ¿± ò±                            ÿ±         ¯± »∞  ±                     8¶        ˇˇˇˇ    @   ¿±                        x¶ H≤  ≤                            `≤         p≤             x¶         ˇˇˇˇ    @   H≤                        ¿¶ ¿≤ ò≤                            ÿ≤         ¯≤  ≥ p≤                     ¿¶        ˇˇˇˇ    @   ¿≤             ß        ˇˇˇˇ    @   H≥                        `≥          ≥ p≤                            ß H≥ x≥                            Äß »≥ †≥                            ‡≥         ¯≥  ¥                 Äß        ˇˇˇˇ    @   »≥             »ß         ˇˇˇˇ    @   H¥                        `¥          ¥                        ® ò¥ p¥                            ∞¥         ¿¥             ®         ˇˇˇˇ    @   ò¥                        @® µ Ë¥                            (µ         @µ ¿¥                 @®        ˇˇˇˇ    @   µ                        »ß H¥ hµ                            Ä® ∏µ êµ                            –µ         ‡µ             Ä®         ˇˇˇˇ    @   ∏µ                        †® 0∂ ∂                            H∂         h∂ 0é ∏m                     †®        ˇˇˇˇ    @   0∂         RSDS-=;yPJµÂÌΩ™/å:   d:\agent\_work\3\s\\binaries\amd64ret\bin\amd64\\concrt140.amd64.pdb           `   .text$di    `  0” .text$mn    ê„    .text$mn$00 ¢„ >  .text$x ‡ˆ    .text$yd       `  .idata$5    `    .00cfg  p    .CRT$XCA    x    .CRT$XCC    à    .CRT$XCU    ò    .CRT$XCZ    †    .CRT$XIA    ®    .CRT$XIZ    ∞    .CRT$XPA    ∏    .CRT$XPB    ¿    .CRT$XPZ    »    .CRT$XTA    –    .CRT$XTZ    ÿ 8  .gfids   X[  .rdata  hm $I  .rdata$r    å∂ L  .rdata$zzzdbg   ÿπ    .rtc$IAA    ‡π    .rtc$IZZ    Ëπ    .rtc$TAA    π    .rtc$TZZ     ∫ (H  .xdata  ( Ë  .xdata$x     M  .edata  [ †   .idata$2    º[    .idata$3    –[ `  .idata$4    0` L  .idata$6     p Ä  .data   Äq P7  .data$r –®   .bss     ¿ 87  .pdata     `   .rsrc$01    `  ®  .rsrc$02                                            
 
4 
2p 20 R0 
4 
“px“ `   ! 	Ú0Ù“  r   ˇˇˇˇ≥Ê     ö7      ﬂ7  ˇˇˇˇ Ç  ÿ‚ 8 %3  ˇˇˇˇ Ç   r0ÿ‚ ` ˇˇˇˇÊ‚ zA       4	 
Rpÿ‚ à ˇˇˇˇÂ     AÊ    QÊ    aÊ     ˙      !      !      r0ÿ‚ ∞ 4  ˇˇˇˇe4       4 “pÿ‚ ÿ ˇˇˇˇˇÊ     Ef  ˇˇˇˇ]f      äf  ˇˇˇˇøf       4 “pÿ‚       à  ˇˇˇˇà      <à  ˇˇˇˇqà       4 “Pÿ‚ (     ≈ä  ˇˇˇˇÎä      ?ã  ˇˇˇˇ d 4 “pÿ‚ P Àz  ˇˇˇˇÈz       d 4 “pÿ‚ x K]  ˇˇˇˇo]      ñ]  ˇˇˇˇ“]       d 4 “pÿ‚ † ´s  ˇˇˇˇ»s      Ás  ˇˇˇˇt       4 ≤pÿ‚ » ˇˇˇˇøÊ     ªv  ˇˇˇˇŒv       B  " Ú0Ù“  r       ıb      .c  ˇˇˇˇ 4	 
Rpÿ‚  ˇˇˇˇVÂ     m  ˇˇˇˇÅ       4 Rpÿ‚ @     µ.  ˇˇˇˇ
 
r0 “0ÿ‚ h ˇˇˇˇLÁ óã  ˇˇˇˇµã      Ùã  ˇˇˇˇ 4 ≤pÿ‚ ê ˇˇˇˇÀÊ     gP  ˇˇˇˇàP      µP  ˇˇˇˇ d 4 ≤pÿ‚ ∏ √L  ˇˇˇˇ‰L       4 2p`P R0ÿ‚ ‡ x+  ˇˇˇˇ 
R0ÿ‚  ˇˇˇˇ£Ê d#  ˇˇˇˇì#      Ø#  ˇˇˇˇ 4
 
Rpÿ‚ 0     ‹"  ˇˇˇˇ
#      &#  ˇˇˇˇ 4
 
Rpÿ‚ X     L"  ˇˇˇˇz"      ñ"  ˇˇˇˇ R0ÿ‚ Ä 7  ˇˇˇˇ)7      
 
4 
2p& 4 Ú`Ù“ ® r       ´Z  ˇˇˇˇÌZ      #[  ˇˇˇˇ%  0  Ù“ – Ç   ˇˇˇˇXÁ `å      ñå  ˇˇˇˇ. µ p`0PÙ“ ¯ í  ˇˇˇˇdÁ     pÁ    |Á     |Á    àÁ     6ç  ˇˇˇˇôç     ÷ç     Ëç     sé  ˇˇˇˇ0 b ‡p`0P  Ù“     ˇˇˇˇîÁ     †Á 4è  ˇˇˇˇLè      `è     »è  ˇˇˇˇ. d T 4 ÚpÙ“ H r   ´_  ˇˇˇˇÔ_      :`  ˇˇˇˇ r0ÿ‚ p >-  ˇˇˇˇ
 
4
 
rp d 4 2p 4	 
Rpÿ‚ ò ˇˇˇˇÛ‰     ÓÂ    ˛Â    Ê Î     ¯            R0ÿ‚ ¿ P3  ˇˇˇˇ 4 “pÿ‚ Ë     ïe  ˇˇˇˇ≠e      ⁄e  ˇˇˇˇf       4 “pÿ‚      eá  ˇˇˇˇ~á      úá  ˇˇˇˇ—á       4 “Pÿ‚ 8     ä  ˇˇˇˇ+ä      ä  ˇˇˇˇ d 4 “pÿ‚ ` z  ˇˇˇˇ9z       d 4 “pÿ‚ à k\  ˇˇˇˇè\      ∂\  ˇˇˇˇÚ\       d 4 “pÿ‚ ∞ €r  ˇˇˇˇ¯r      s  ˇˇˇˇIs       4 ≤pÿ‚ ÿ     Kv  ˇˇˇˇ^v      " Ú0Ù“   r       Ωa      ˆa  ˇˇˇˇ 4	 
Rpÿ‚ ( ˇˇˇˇFÂ     Â  ˇˇˇˇ˘       4 Rpÿ‚ P     ı-  ˇˇˇˇ R0ÿ‚ x @+  ˇˇˇˇ 4 Rpÿ‚ †     ´A       r0ÿ‚ » ,  ˇˇˇˇ 4 
≤pÿ‚      ¬X  ˇˇˇˇ’X      ˛X  ˇˇˇˇ!
 !t d T 4 	≤‡ÿ‚  ºw  ˇˇˇˇ–w       x  ˇˇˇˇ d T 4 “pÿ‚ @ ˇˇˇˇ4Á     Ät      
u  ˇˇˇˇ t 4 “Pÿ‚ h `Q  ˇˇˇˇéQ      ˇQ  ˇˇˇˇ 4
 
Rpÿ‚ ê ˇˇˇˇrÂ     ~Â     W  ˇˇˇˇÑ      4 Rpÿ‚ ∏     À/  ˇˇˇˇe0       d 4
 rp t d 4 ≤Pÿ‚ ‡ ˇˇˇˇÔÊ ˇˇˇˇ„Ê ˇˇˇˇÊ‚     ÚÇ      <É     TÉ      r0 4	 
Rpÿ‚  ˇˇˇˇfÂ     „  ˇˇˇˇ"       R0ÿ‚ 0 ~/  ˇˇˇˇ d 4 2p t 4
 rP 4 Rpÿ‚ X     Å?       d	 4 Rpÿ‚ Ä ô8  ˇˇˇˇ r0ÿ‚ ® Œ-  ˇˇˇˇ 4	 
Rpÿ‚ – ˇˇˇˇÂ     !Ê    1Ê    Ê     {      à      °       R0ÿ‚ ¯ ¨3  ˇˇˇˇ" Ú0Ù“   r       Yb      íb  ˇˇˇˇ 4 Rpÿ‚ H     +B       r0ÿ‚ p Æ,  ˇˇˇˇ 4
 
Rpÿ‚ ò ˇˇˇˇëÂ     ùÂ     ˜  ˇˇˇˇ$      4 Rpÿ‚ ¿     ”0  ˇˇˇˇm1       t d 4 ≤Pÿ‚ Ë ˇˇˇˇÔÊ ˇˇˇˇ@Á ˇˇˇˇÊ‚     “É      Ñ     4Ñ      4	 
Rpÿ‚  ˇˇˇˇœÂ     €Â     7  ˇˇˇˇg      |      R0ÿ‚ 8 ¢2  ˇˇˇˇ t d 4 	≤‡ÿ‚ `     £m  ˇˇˇˇŒm      n  ˇˇˇˇ t d 4 	≤‡ÿ‚ à     √  ˇˇˇˇÓ      (Ä  ˇˇˇˇ 4
 
Rpÿ‚ ∞ ˇˇˇˇtÊ     ÄÊ    êÊ     e!      ∏!     ∆!      4 Rpÿ‚ ÿ     5  ˇˇˇˇ t d 4 ≤Pÿ‚       íÖ      œÖ     ÁÖ     " Ú0Ù“ ( r       ëc      ◊c  ˇˇˇˇ$  P  Ù“ P ≤   ˇˇˇˇÁ     ≥Ê ≈`     a  ˇˇˇˇ d 4
 Rpÿ‚ x ˇˇˇˇÂ     :Â     'Â R  ˇˇˇˇÖ     ó     •  ˇˇˇˇ 4 Rpÿ‚ †     Œ*  ˇˇˇˇ)  ‡p`P0  Ù“ » í   ˇˇˇˇ∞‰     Õ‰ ˇˇˇˇÕ‰ Ä  ˇˇˇˇ£      Ô     K  ˇˇˇˇ 2P 4
 
Rpÿ‚  ˇˇˇˇ∞Â     ºÂ     ó  ˇˇˇˇƒ      4 Rpÿ‚      €1  ˇˇˇˇ t d 4 ≤Pÿ‚ @     ≤Ñ      ¸Ñ     Ö      d
 4 Rpÿ‚ h ˇˇˇˇÁ     :Â cq  ˇˇˇˇåq      d T 4
 rp! !t d 4 r	‡ÿ‚ ê ˇˇˇˇ~‰     ä‰    ù‰ ë  ˇˇˇˇ’      ‚     ¯       ˇˇˇˇ R0ÿ‚ ∏ V'  ˇˇˇˇ+ +ƒ 't #d 4  ‡P  ÿ‚ ‡ ˇˇˇˇ◊Ê     ÔÊ     „Ê     Ê‚         âM  ˇˇˇˇËM      DN     ~N     ëN     ∏N     €N     ˜N      
 t d T 4 í‡ 4 “Pÿ‚      Ön  ˇˇˇˇ¶n      )o  ˇˇˇˇ R0ÿ‚ 0 ›(  ˇˇˇˇ 4 Rpÿ‚ X     ú;       R0ÿ‚ Ä ¶=       R0ÿ‚ ® ç(  ˇˇˇˇ 4 Rpÿ‚ –     ;       R0ÿ‚ ¯ V=      #	 #t1 d/ 4. , P  ÿ‚    ˇˇˇˇ∫„     ∆„    ÷„    ˆ„ ˇˇˇˇ¢„ ˇˇˇˇ‰    ‰ ˇˇˇˇÆ„         ¢      π     ‰          -     [  ˇˇˇˇã     ≠     …     Ô  ˇˇˇˇ)     L     h     ã     #	 #t1 d/ 4. , P  ÿ‚ H  ˇˇˇˇ6‰     ∆„    ÷„    ˆ„ ˇˇˇˇ‰ ˇˇˇˇB‰    ‰ ˇˇˇˇ*‰ Ú      	     4     ^     }     ¨  ˇˇˇˇ‹     ˛          A  ˇˇˇˇ|     ü     ª     ﬁ      d# 4"   p  ÿ‚ p  ˇˇˇˇN‰ ˇˇˇˇZ‰       ˇˇˇˇ<      k  ˇˇˇˇ|      d# 4"   p  ÿ‚ ò  ˇˇˇˇf‰ ˇˇˇˇr‰     “  ˇˇˇˇ¸      +  ˇˇˇˇ<      4	 Rpÿ‚ ¿      ê5  ˇˇˇˇ	 	B   4	 Rpÿ‚ Ë      D6  ˇˇˇˇ 4 ≤pÿ‚ !     WH  ˇˇˇˇmH       4 ≤pÿ‚ 8!     ∑H  ˇˇˇˇÕH       
R0ÿ‚ `! ˇˇˇˇÛ‰     ˇ‰ â      ö      ≤0ÿ‚ à! $)  ˇˇˇˇn)       4 ≤pÿ‚ ∞!     ∏Ü  ˇˇˇˇœÜ      ˝Ü  ˇˇˇˇ t d 4 “Pÿ‚ ÿ!     
â  ˇˇˇˇ6â      µâ  ˇˇˇˇ t d 4 	≤‡ÿ‚  "     lS  ˇˇˇˇ«S      ˆS  ˇˇˇˇ r0ÿ‚ (" A       
R0ÿ‚ P" ˇˇˇˇÂ     ˇ‰ Ò            ≤0ÿ‚ x" Ï)  ˇˇˇˇ6*       t d 4 	≤‡ÿ‚ †"     àT  ˇˇˇˇ‰T      U  ˇˇˇˇ b  ÿ‚ p9 Ëê  ˇˇˇˇ í0ÿ‚ ò9 ˇˇˇˇºÁ ∑í  ˇˇˇˇŸí      ì  ˇˇˇˇ d T 4 rpÿ‚ ¿9 ˇˇˇˇŸÁ     Ÿì  ˇˇˇˇî      =î  ˇˇˇˇ
 
4 
Rp d	 4 Rpÿ‚ Ë9     …ë  ˇˇˇˇÌë       4	 
Rpÿ‚ : ˇˇˇˇ¨Á     tê  ˇˇˇˇ£ê       d T 4 2p ≤
‡p`0ÿ‚ `: ˇˇˇˇ    ˇˇˇˇ                  x— 	   ‡î     Ë 8   @           ]Ë 8   ¨ü  ˇˇˇˇX†      q†  ˇˇˇˇ$°      @°  ˇˇˇˇIË    ÉË     
 
2Pÿ‚ `: 6 $d8  47 0 
‡–¿p  Ù“ à: s  ˇˇˇˇ        gÈ               ˇˇˇˇ                `“              à“ 	   ‡î     ëË 8   @           ŒË 8   	   ‡î     ¸Ë 8   @           9È 8   é°  ˇˇˇˇ2¢      F¢     X¢     ≠¢     ‚¢      #£  ˇˇˇˇb§     ~§  ˇˇˇˇ∫Ë    ÓË     %È    YÈ     
 
2Pÿ‚ à:  b  ÿ‚ ∞: ò  ˇˇˇˇ b  ÿ‚ ÿ: Òó  ˇˇˇˇ 4
 Rpÿ‚  ;     Éú  ˇˇˇˇ◊ú      ù  ˇˇˇˇù      #ù  ˇˇˇˇ+ù      
 t d
 T	 4 R‡ d 4
 Rpÿ‚ (; ˇˇˇˇË ˇˇˇˇÊ‚ ü      gü  ˇˇˇˇ~ü     Üü  ˇˇˇˇdownload \(evb10-wifi=2\); the images enter the kernel as wifi\_fw.inc, generated into the build tree's kits/evb10 \(a link to package/\) and ignored by git.
- The original AppleImage4 \(it matches on /defaults\) waits without a timeout for IOAESAccelerator while it starts; without a provider IOKit never goes quiet and the userland's network configuration waits for it. The SoftwareAES component \(a software AES-CBC behind IOAESAccelerator, CONFIG\_XNU\_NATIVE\_AES=y in the SoC repository's rk3588.config, build-software-aes-bindings.py in board.toml\) provides it: IOKit is quiet 26 s into the boot log.
- package/Evb10Audio is a third driver of this kind \(after Evb10Touch and Evb10Wifi\): kernel-side code with a polled I2C master for the ES8388 and the I2S0 controller, built into the display kernel and started with evb10-audio=N; the OS image and the userland are not changed \(docs/audio.md\).
- package/Evb10Audio is a driver archive like the others \(build-evb10-drivers.py Evb10Audio, force-loaded by the display kernel\): checkpoint 3 adds the IOService Evb10Audio with its user client and a polled engine thread, and the header Evb10AudioAbi.h that the audio server plug-in \(hal/\) shares. Observed on the board: audiomxd opens the service and the audio server's PCM reaches the I2S0 transmit FIFO \(evidence/audio-ipados-20261101.txt\).
- board.toml builds the SoC's frequency management with build-rk3588-dvfs.py kits/evb10/Rk3588DvfsBoard.cpp \(the board's rail table, package/Rk3588DvfsBoard.cpp\) after the audio driver; it needs the kernel record of the first pass like the other driver archives, so it sits in the same archive list. The SoC series gained rk3588-cpu-idle.patch \(a CPU's idle time for the governor\): scripts/build-evb10-kernel.sh re-clones and re-applies the series on every run, so a patch that fails to apply or to compile stops the build, and a failed compile of an XNU object leaves the archive steps without it until the object is built again \(compile it from its .o.json record, then rerun\).
- The rail table of package/Rk3588DvfsBoard.cpp has a fourth entry, the GPU rail \(RK806 DCDC\_REG1, 550 to 950 mV, 12.5 mV/us\); the SoC series' GPU governor \(Rk3588Gpu.cpp, compiled by the same build-rk3588-dvfs.py step\) uses it, and the display kernel with it ran for 600 s with the governors without a panic \(run gf1, docs/power.md\).
- With UniXNU e2fdae4 the kernel needs native\_aks\_device\_id\(\) from the board: package/KeyStoreProbe.cpp returns the payload platform seed \(/chosen unique-chip-id + chip-id, 12 bytes\). The kernel and the payload build on the host \(evidence/host-unixnu-update-20261106.txt\).

### Completion criteria

- The payload boots on the board to the lock screen.

### Current limits

- The two-pass kernel build of this layout completes on Linux \(evb10\_defconfig, then evb10\_display\_defconfig; kernel.macho 55.0 MB, sha256 db5e4c058e6516d9cb886d2819d1ca02366a29b9748fbd6b15123e0023e5bf2f, the one booted in run v1\). The payload needs a platform seed and the owner trust-cache digests, which are in no repository.

### Next action

- Make the user-space build reproducible, or compute the second trust\_cache\_sha256 entry in the payload step, so that board.toml does not change with every rebuild.

### Evidence

- `source`: [Device patch order](https://github.com/Ken-u/UniXNU-evb10/blob/8ae5c74f52aff52adab778561c7e6dac9d31dc78/patches/xnu/series)
- `device`: [A payload assembled from this layout \(96 MiB in a 106553344-byte boot image\) booted through U-Boot's fastboot to a running backboardd and SpringBoard with Mali-composited frames and no panic in 235 s; kernel.macho 55017472 bytes, sha256 db5e4c05 \(run v1\)](https://github.com/Ken-u/UniXNU-evb10/blob/8ae5c74f52aff52adab778561c7e6dac9d31dc78/evidence/boot-v1-20261030.txt)
  Command: <code>cd UniXNU-evb10 &amp;&amp; scripts/build-evb10-kernel.sh; cd ../uefi-evb10 &amp;&amp; CAPTURE_SECS=235 EARLY_STOP=0 EXTRA_KERNEL_ARGS="evb10-touch-demo=120 mali-timeline=1" tools/xnu-probe/run-kernel.sh v1</code>. Revision: `833f90fb52890090ad2bdd79285cc527b00d3ead`.
- `host`: [UniXNU 066c8d8 -&gt; e2fdae4: the evb10\_display kernel links with native\_aks\_device\_id from KeyStoreProbe.cpp, unixnu build payload and the boot.img \(106553344 bytes\) build; nothing ran on the board](https://github.com/Ken-u/UniXNU-evb10/blob/8ae5c74f52aff52adab778561c7e6dac9d31dc78/evidence/host-unixnu-update-20261106.txt)
  Command: <code>cd uefi-evb10 &amp;&amp; PUSH=0 REBUILD=1 tools/board/make-payload-boot.sh</code>. Revision: `d73ee34a6f16202e38bfc39379f8b77a53335f8e`.

## Diagnostics {#diagnostics}

`device-verified`

### Hardware and dependencies

- UART2 serial console at 1.5 Mbaud; DEVELOPMENT kernel.

### Configuration

- Kernel arguments -v, serial=3, vc\_mirror=1, debug=0x10014e, -enable\_kprintf\_spam.
- evb10-ps=N, evb10-bt, evb10-bt2, evb10-bt3, evb10-bt4 and mali-timeline=1 are added per run through EXTRA\_KERNEL\_ARGS: the process table costs the serial line about 3 MB a run and moves the frame rate, and the command line is limited to 1000 bytes.
- evb10-thr=N sets how many threads of each process the table shows \(default 8\): the thread that holds the lock or the paging reference is often not among the first eight.

### Procedure

- Read the serial console. evb10-ps prints the process table, evb10-bt prints user stacks of the named processes for symbolication on the host.

### Development findings

- Console lines longer than about 255 characters lose their tail.
- The serial input of XNU is dead on this board, so there is no command channel; judge the kernel's progress from the serial output only.
- The reset-path breadcrumbs of a secondary core are 16 words \(128 bytes\) per core, as rk3588-smp-el2.patch stores them; the dump reads them with that stride and prints the TTBR1, TCR and TTBR0 the core had when it was about to enable the MMU.
- A thread that waits in vm\_object\_destroy \(a file's last mapping went away and its vnode is reclaimed\) waits for the object's paging and activity counts; the table now prints the object \(references, paging, activity, resident and wired pages, the first wired pages\) next to such a thread, which is how a buffer object pinning a file's pages was found to hold up the render server.
- evb10\_range\_is\_file\_backed \(in the same patch\) tells a driver whether a task's address range sits on a vnode pager's pages; package/Mali uses it to copy such pages instead of pinning them.

### Completion criteria

- Every boot stage prints a checkpoint to the serial console.

### Current limits

- Panics reset the board after the text is out; no panic screen is drawn.

### Next action

- Add a panic screen on the frame buffer.

### Evidence

- `source`: [Process exit trace](https://github.com/Ken-u/UniXNU-evb10/blob/8ae5c74f52aff52adab778561c7e6dac9d31dc78/patches/xnu/evb10-exit-trace.patch)
- `device`: [Every stage of the boot printed a time-stamped checkpoint: U-Boot hand-off 4.6 s, UEFI 4.8 s, the UniXNU menu entry 20.7 s, hand-off to the kernel 20.8 s, first kernel line 21.3 s, root accepted 24.0 s, launchd 54.9 s, backboardd on the Mali 69.4 s and SpringBoard 96.1 s \(run v1\)](https://github.com/Ken-u/UniXNU-evb10/blob/8ae5c74f52aff52adab778561c7e6dac9d31dc78/evidence/boot-v1-20261030.txt)
  Command: <code>cd uefi-evb10 &amp;&amp; CAPTURE_SECS=235 EARLY_STOP=0 EXTRA_KERNEL_ARGS="evb10-touch-demo=120 mali-timeline=1" tools/xnu-probe/run-kernel.sh v1</code>. Revision: `833f90fb52890090ad2bdd79285cc527b00d3ead`.

</div>
