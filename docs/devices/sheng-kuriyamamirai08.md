# Xiaomi Pad 6S Pro \(KuriyamaMirai08\)

[KuriyamaMirai08/UniXNU-sheng](https://github.com/KuriyamaMirai08/UniXNU-sheng)

<div v-pre>

Xiaomi Pad 6S Pro 12.4 uses shared SM8550 support and board-owned storage, input, firmware and power integration. This record describes implementation coverage and the evidence required for each milestone.

Source record: [porting.toml](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/porting.toml), `abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4`.

This page is generated from the device record.

| Area | Status |
| --- | --- |
| [Configuration](#configuration) | `implemented` |
| [Firmware and boot](#firmware) | `implemented` |
| [CPU and interrupts](#cpu) | `implemented` |
| [Memory and DMA](#memory) | `implemented` |
| [Storage and root](#storage) | `implemented` |
| [Display](#display) | `implemented` |
| [Input](#input) | `implemented` |
| [keyboard](#keyboard) | `device-verified` |
| [GPU](#gpu) | `implemented` |
| [bluetooth](#bluetooth) | `device-verified` |
| [usb](#usb) | `device-verified` |
| [Network](#network) | `implemented` |
| [Audio](#audio) | `implemented` |
| [Power](#power) | `implemented` |
| [Image assembly](#packaging) | `implemented` |
| [Diagnostics](#diagnostics) | `implemented` |
| [arm64e-os](#arm64e-os) | `planned` |

## Configuration {#configuration}

`implemented`

### Hardware and dependencies

- SM8550 profile, iPadOS 26.5.2 build 23F84, arm64e sheng\_ipados26\_defconfig and pinned component sources.

### Configuration

- board.soc\_source = sm8550; board.os\_profile = ipados-26.5.2-23F84; schema\_version = 2.
- The device owns ShengUfs, ShengHidInput, ShengNovatekTouch and ShengPreflight submodules.

### Procedure

- Read https://unixnu.com/porting/device-repository and https://unixnu.com/porting/records.
- Run ./unixnu defconfig sheng\_ipados26\_defconfig -D ../UniXNU-sheng from UniXNU.
- Run ./unixnu status --json -D ../UniXNU-sheng and review profiles, components, source pins and patch order.

### Development findings

- The macOS 27.3 override of board.toml keeps the Bluetooth runtime tool with target macos27 and adds bluetooth=1 to the kernel arguments \(864 bytes\); the iPadOS settings are unchanged.
- The 24A446 kernel arguments include keyboard=1, which starts the keyboard cover driver; the 17 and 26 overrides do not.
- The 24A446 profile enables payload.runtime.appsync and appsync=1. The 17 and 26 overrides remove payload.runtime and replace the kernel arguments, so they do not select this adapter.
- Tables merge in ARM64, SoC, OS, device order. Arrays replace inherited selections, so include every required component and fragment.
- The selected defconfig applies after the explicit configuration fragments. Keep OS ABI and IPSW pins in the OS profile.
- The active 23F84 configuration remains minimal. Source storage/input archives are built separately and are not yet selected for boot. OS-profile source pins select the public macOS 26.5 families without claiming binary ABI compatibility.
- feeds.toml pins the SoC source at the commit that holds patches/xnu-12377/series, which board.toml lists as soc:patches/xnu-12377/series; a pin older than that commit leaves the series missing.
- board.toml carries the 27 values at the top level and the differences of the 17 and 26 profiles under os\_overrides, so one branch serves every profile., .github/workflows/package.yml runs scripts/package.sh on a macOS runner with the UniXNU and uefi-sheng checkouts beside the device repository; the platform seed comes from the UNIXNU\_UNIQUE\_CHIP\_ID secret, and the run offers boot.img, payload.img, kernel.macho and the manifest as its artifacts. Run it in a fork and delete the run after downloading them., and the run passes its own GITHUB\_TOKEN to the packaging step for api.github.com, whose anonymous quota a hosted runner exhausts., The kernel archives of the 27 and 26 profiles list build-sheng-source-storage.py after component:ShengUfs, so the source storage archive and root-policies.bin the defconfigs link no longer depend on a leftover of an earlier build., and name scripts/policies/&lt;profile&gt; in --policy-dir, the signed headers the repository ships., and the 27 kernel archives run fetch-adreno-inputs.py and the three prepare-sheng-\* generators before build-adreno740-kits.py, so the generated GMU and SMMU headers no longer come from earlier local runs., with fetch-sheng-dts.py first: the firmware step runs after the kernel step, and the generators read the DTS sources it fetches.
- \[firmware\] preflight lists scripts/fetch-sheng-dts.py before scripts/check-sheng.py, and \[bootimg\] dtb names the device tree it builds \(build/sheng/sheng.dtb\) for the pack step.
- .gitignore keeps policies/\*\*/\*.bin tracked under the global \*.bin ignore: the signed root-policy headers are repository inputs of the storage area.
- .gitignore keeps firmware/\*\*/\*.bin tracked under the global \*.bin ignore.
- The 27 kernel archives end with build-fileset-release-reference.py --tree . --lto, the comparison kernel the prelink step reads.
- .github/workflows/package.yml puts /opt/homebrew/opt/llvm/bin first on the package step PATH: the packaging step needs lld-link of the Homebrew LLVM the tools step installs.
- The tools step also installs cmake: the packaging step builds EDK II BaseTools with it.
- The package step PATH keeps /opt/homebrew/bin ahead of the LLVM tools: dropping it hid the tools step installs \(cmake\).
- The tools step installs lld beside llvm \(the keg-only llvm bottle has no lld-link; the packaging step finds /opt/homebrew/opt/lld/bin through the loader\), and the PATH override is gone: the default runner PATH keeps Apple clang driving the kernel link.
- The tools step installs the complete external set \(dtc, llvm, lld, cmake, mtools, blacktop/tap/ipsw\) and asserts every tool of the flow before the build: mtools builds the payload FAT volume, the ipsw tool fetches the AEA keys of the OS images.
- The keg-only tool check accepts either the llvm or the lld keg for a tool: ls with two paths fails when only one of them carries it.
- The uefi-sheng checkout carries its submodules recursively: the firmware volume builds from Binaries/sheng, itself a submodule.
- The firmware preflight runs the download, extract and import scripts between the DTS fetch and the memory-map check.
- .github/workflows/package.yml pins UniXNU revision be0e4fab0072bceaa8d744a4a6875ba5461cd7ff, which selects the GPU, Metal, display and source-storage latency integration. Existing installations retain their original Data seed through the packaging cache or an explicit seed import.
- The packaging workflow pins the UniXNU commit with the GMEM colour order fix and lazily allocated memory for memoryless attachments.
- The packaging workflow pins the Wi-Fi runtime builder and Data firmware integration; device gitlinks pin the matching Ath12kWifi and Wi-Fi DMA support.
- The 24A446 runtime selects signed Bluetooth userland and bluetooth=1. Other OS profiles remove the runtime stanza.
- drivers/QcomDwc3 is a submodule. The iPadOS 27 prelink roots add the USB stacks, and its boot arguments add usb=1 and aks-sls=3.
- The board's kernel.prelink.roots \(the iPadOS 27 list plus the USB stacks\) replaced every profile's list, so the macOS kernel was prelinked with the iPadOS closure. The list moved to os\_overrides."ipados-27.0.1-24A446"; iPadOS 27, 26 and 17 resolve to unchanged roots and macos-27.3-26C5035r uses its profile list. An os\_overrides remove deletes the merged key, so it cannot drop only the board value.
- The macOS override \(macos-27.3-26C5035r\) removes the iPadOS install entry, seed-edit tool and audio, Wi-Fi, Bluetooth, wallpaper and AppSync runtime layers, and sets ADT chip\_id 6050 \(T6050, Mac17,11\).

### Completion criteria

- All source pins resolve; every selected component has a record; status shows the intended overrides and patch order.

### Current limits

- Local overrides can select a different source from the published pin; record the effective source in each verification result.

### Next action

- Compare the effective status output whenever a profile, source or component selection changes.

### Evidence

- `source`: [Implementation and configuration described in this section](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/board.toml)
- `source`: [The lite=2 profile disables com.apple.iconservices.iconservicesagent in addition to the lite=1 jobs.](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/scripts/check-boot-watchdog-policy.py)
- `device`: [Boot 50d4021e7 with lite=2 recorded no iconservicesagent PID or associated main-thread wait. Settings opened. All app icon artwork was missing from the photographed Home Screen and Dock. The continuous-HID flip median changed from 15.358 to 9.631 ms and P99 from 43.232 to 46.384 ms.](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/reports/ipados27-touch-frame-gaps.md)
  Command: <code>fastboot boot sch4.img</code>. Revision: `fe636ce2c24b5f5ef406e2dc70504d2573f00092`.
- `source`: [On 24A446, iconservicesagent runs on demand with FORCE\_SOFTWARE\_RENDERER=0 and CI\_ENABLE\_METAL\_GPU=0. The stock J820 Jetsam profile sets a 15 MiB inactive hard limit and a 1,224 MiB active soft limit.](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/board.toml)
- `device`: [On 24A446 boot 41dcdcce, iconservicesagent PID 168 obtained the Adreno 740 Metal device and created a command queue. Eight completed command buffers contained 149 draws. The kernel recorded 495 paired submissions and retirements with zero replays. No fault or exit of that agent was recorded through the 240-second export.](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/reports/ipados27-touch-frame-gaps.md)
  Command: <code>fastboot boot ico4.img</code>. Revision: `1c0d9770f6b3cf8de565ba793146c8d5427b979f`.
- `device`: [On cold-cache boot 41ee75ce, the Home Screen displayed complete Settings and App Store icons. The 56 px Wi-Fi, Battery and About cache variants were transparent. All 488 GPU submissions from iconservicesagent PID 139 retired. Launchd recorded a per-process Jetsam termination after 173.752 s.](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/reports/ipados27-touch-frame-gaps.md)
  Command: <code>fastboot boot ico4-lock-fix.img</code>. Revision: `571fcc972a4ea3e8c402183ba98a0a8f67a4750a`.

## Firmware and boot {#firmware}

`implemented`

Components: `ShengPreflight`.

### Hardware and dependencies

- uefi-sheng firmware, stock firmware DTB, GOP handoff, PSCI SMC interface and vendor firmware inventory.

### Configuration

- firmware.dsc = Platforms/Xiaomi/shengPkg/sheng.dsc; firmware.config = sheng.
- proprietary-files.txt records input paths and provenance.
- The firmware DSC and FDF embed UniXNU, UniXNUDxe, DarwinBoot, UniXNURamDiskDxe, DiskIoDxe and FAT support.

### Procedure

- Run ./unixnu build firmware -D ../UniXNU-sheng --uefi ../uefi-sheng.
- Record the firmware commit, output FD and handoff memory map before a boot attempt.
- Build the payload, then run ./unixnu bootimg with the firmware DTB. Inspect boot.json ramdisk\_bytes and the required firmware modules.

### Development findings

- proprietary-files.txt pins nanosic/MCU\_Upgrade.bin, the keyboard controller image, under Keyboard.
- The firmware DTB is an input to boot-image assembly. XNU consumes the separately generated ADT.
- The sheng preflight component belongs with board integration and its firmware requirements.
- The shared UniXNURamDiskDxe reads the Mu-Silicium entry-argument HOB and FDT initrd range to publish the payload block device. ShengBootMemoryDxe owns memory expansion.
- Configured menu entries require a payload FAT filesystem containing EFI/UniXNU/unixnu.toml. Check the UNIXNURAMDISK initrd block-device status when entries are absent.
- fetch-sheng-dts.py writes the firmware device tree at build/sheng/sheng.dtb and the copy the GPU generators bind to at build/adreno-firmware/sheng.dtb.
- firmware/novatek/novatek\_nt36532\_n81a\_fw\_csot.bin is the pinned touch firmware of proprietary-files.txt; the build reads the extracting machine cache first and this copy on a clean checkout.
- board.toml \[firmware.image\] pins the official fastboot archive \(url, SHA-256, MD5, bytes\); the firmware preflight downloads it, streams out only the porting inputs, deletes the archive and generates Binaries/sheng in the firmware checkout from them. No extracted binaries live in any repository.
- A completed extraction skips both scripts: porting-inputs.json records the archive as deleted with the pinned source url and SHA-256, so a rerun rebuilds Binaries/sheng without downloading again.
- The extraction skip sits after the board.toml \[firmware.image\] load: it compares against the pinned table, which the first lines of the script have not read yet.
- import-sheng-uefi.py regenerates Binaries/sheng only when its manifest differs from the cache: a matching tree is left in place.
- Wi-Fi firmware files are pinned by firmware/wcn7850/manifest.json and packaged under the shared Data directory; VFS loading waits for addon installation.
- Bluetooth firmware and NVM files are pinned by firmware/bluetooth/manifest.json and staged by scripts/stage-bluetooth-firmware.py under firmware/qca in the Data addon.

### Completion criteria

- Firmware image builds, enters UniXNU, publishes the framebuffer and preserves the documented memory reservations.

### Current limits

- Boot-image assembly requires the selected firmware DTB and proprietary input files.

### Next action

- Capture firmware revision and memory reservations with the next image verification.

### Evidence

- `source`: [Implementation and configuration described in this section](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/proprietary-files.txt)
- `source`: [Shared FDT initrd block-device publication; board memory policy remains in uefi-sheng.](https://github.com/UniXNU/UniXNU/blob/8d157ee18ae9c4d518aba28cb3040a84e860dcd1/package/UniXNUPkg/Driver/UniXNURamDiskDxe/UniXNURamDiskDxe.c)
- `host`: [2026-10-26: DEBUG firmware and a 219283456-byte boot image built for the minimal arm64e kernel. DarwinBoot accepts arm64e capability bits. The kernel was relinked with legacy threaded starts, all 103192 fixups were walked, and the source corecrypto HMAC was regenerated after the entry and panic probes. Prior notes report fastboot download and boot returned OKAY; kernel and userspace execution remain unobserved. This handoff only rechecked the existing image SHA-256 against the archived manifest; it did not boot this image. The recorded base revision has uncommitted build changes.](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/reports/ipados26-boot-build.json)
  Command: <code>shasum -a 256 ../UniXNU/out/sheng/ipados-26.5.2-23F84/sheng_ipados26/boot/boot.img</code>. Revision: `2ab05c11ae80e8b59dac2d312f627e78cacc0fca`.

## CPU and interrupts {#cpu}

`implemented`

Components: `ArmCpu`, `ArmDTPlatform`.

### Hardware and dependencies

- SM8550 CPU affinities, GIC distributor at 0x17100000, redistributors at 0x17180000, 0x40000 stride and 19.2 MHz timer.
- PSCI uses SMC. All eight CPUs are enabled; the DTS tags cpu0 to cpu2 \(A510\) as an E cluster and cpu3 to cpu7 as a P cluster with unixnu,cluster-type.

### Configuration

- dts/sheng.dts includes sm8550.dtsi; shared CPU and interrupt definitions come from the SoC source.
- Kernel arguments select smp=1 and armcpu-spi-ipi=1.

### Procedure

- Compile the board DTS and inspect enabled CPUs, GIC ranges and timer properties in the ADT.
- Record per-CPU entry, timer interrupts and inter-processor interrupt delivery.

### Development findings

- cpufreq=4 is in the macOS 27.3 kernel arguments; the probe runs there unchanged.
- CPU affinity values are hardware identifiers. Enabled CPU count and MPIDR affinities must be checked together.
- GIC register ranges must use translated physical addresses from the hardware tree.
- XNU accepts work interval operations 6, 7 and 8 \(interval start, update and finish\) through patches/xnu/native-work-interval-instance.patch in UniXNU; without a performance controller they only succeed.
- patches/xnu/zzyf-sheng-amp.patch runs the Edge scheduler with the E and P clusters from the ADT; UI work stays on the P cluster and coreduetd is stopped.

### Completion criteria

- Every enabled CPU reaches its entry checkpoint and timer/IPI handling works on each enabled CPU.

### Current limits

- CPU selection and frequency policy are board inputs; SoC topology describes all cores.

### Next action

- Attach per-CPU and interrupt observations for the selected firmware and image.

### Evidence

- `source`: [Implementation and configuration described in this section](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/dts/sheng.dts)
- `device`: [Boot da1dbd496 recorded 6,680 exact SpringBoard samples with CPU IDs, 6,679 ready Arm PMU readings, 8,485 DVFS windows and main-thread Mach wait durations. The five busy long flips had maximum votes in all 82 governor windows. A synchronous XPC wait involving iconservicesagent overlapped 4.444 seconds of a flip gap.](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/reports/ipados27-touch-frame-gaps.md)
  Command: <code>fastboot boot sch3.img</code>. Revision: `948a8b8696e56c0ab74a4a1ee22753744ea462e3`.

## Memory and DMA {#memory}

`implemented`

### Hardware and dependencies

- Handoff DRAM at 0x80000000 with size 0x80000000; splash reservation at 0xb8000000 with size 0x2b00000.
- Payload owned-memory request is 0x130000000. Device DMA requires controller stream IDs, address widths and ownership.

### Configuration

- device\_tree.source = device:dts/sheng.dts; include\_dirs = \[soc:dts\].
- payload.adt.owned\_memory\_size and firmware reservations describe separate allocations.

### Procedure

- Compare firmware RAM ranges, reserved regions, DTS ranges and ADT memory-map entries.
- Check DMA buffers against controller address width, cache policy and SMMU mapping before submitting work.

### Development findings

- The sheng WLAN node exports the wlan ADT name used by wifid matching. It adds service-discovery metadata to the shared DTS; DRAM reservations and DMA resource ownership continue to use the existing board and controller descriptions.
- Physical register translation and CPU virtual mappings have different purposes. Preserve physical resource ranges in hardware descriptions.
- GPU and UFS use different SMMU instances and stream assignments.
- The DTS carries each CPU's cluster type for the ADT \(see the cpu area\).
- The GPU memory host fixture uses the current trace and task-role interfaces. Image backing reuse and deferred physical release are bounded by the Metal runtime; foreground placement and room-worker allocations can still overlap.
- The exported Bluetooth node carries transport encoding and baud as little-endian u32 properties; its runtime MAC address is derived from the chosen platform identity.

### Completion criteria

- All handoff regions are accounted for and each enabled DMA engine accesses its allocated range with the documented cache policy.

### Current limits

- The DTS declares the current handoff window and splash region; memory sizing requires the selected firmware map.

### Next action

- Record the firmware memory map and each DMA consumer when changing reserved memory.

### Evidence

- `source`: [Implementation and configuration described in this section](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/dts/sheng.dts)

## Storage and root {#storage}

`implemented`

Components: `ShengUfs`, `VirtioMmioBlock`, `RamBlock`, `VerifiedRoot`.

### Hardware and dependencies

- UFS host 0x01d84000/0x3000; PHY 0x01d80000/0x2000; GCC base 0x00100000.
- GCC AXI, AHB, UniPro, symbol and PHY auxiliary branches; power domains and firmware link state.
- Apps SMMU at 0x15000000, UFS stream 0x60, context-bank ownership, DMA width and cache maintenance.
- LUN 0 uses 4096-byte blocks; userdata spans LBAs 3094592 through 64007162.

### Configuration

- iOS 17 uses CONFIG\_XNU\_NATIVE\_UFS=y. The 23F84 source adapter uses the deferred source archive with native-source-storage=1 native-ufs-root=1; do not also install the old personality.
- userdata defines OS and SystemOS windows. 23F84 payload.adt.root\_match\_volume\_uuid = 546DFF4A-4172-4026-9F1B-7FDAD45F3D2E.

### Procedure

- Read https://unixnu.com/porting/ufs with this storage record.
- Inspect clock enables, power state, HCE/HCS, link state, request-list base and SMMU mappings before changing controller ownership.
- Validate SCSI capacity and GPT reads, then publish root windows and mount the configured root UUID.
- Verify persistent Data writes on the documented Data allocation with a recovery image available.

### Development findings

- ShengUfs also owns the apps SMMU stage 1 windows for the display bank \(dpu-scanout\) and the WiFi endpoint \(wifi=2 or more\); both are off by default.
- An idle AHB branch may report CLK\_OFF with hardware gating enabled. Check enable and gating bits together.
- SMMU bypass still has address-width constraints. Validate every DMA range and context-bank assignment.
- ShengUfs contains controller access, GPT/window parsing and sheng Data/log policy. Reuse each layer according to its inputs.
- iPadOS 26 source-interface build: ShengUfs and all 15 public IOStorageFamily 337.100.1 compilation units produce arm64e iOS 26 objects. Verified-root policy flags remain enabled; four root-path host suites pass ASan/UBSan.
- The Wi-Fi SMMU window is now 128 MiB: the mainline firmware/CE/DP allocation exceeded the previous 48 MiB window on device; stream ownership and 32-bit IOVA base remain unchanged. The display bank's TCR2 SEP field \(bits 17:15\) is set so IOVAs with bit 31 translate. The userdata reserve past the log and its export region is readable through native\_ufs\_import\_read and is never written by the driver.
- scripts/policies/ipados-\* carry the signed root-policy headers \(manifest.header.bin, trusted-key.bin, verification.json\) of each OS profile; the kernel archives pass scripts/policies/&lt;profile&gt; to build-sheng-source-storage.py with --policy-dir, and the full block tables stay local inputs of the userdata image., and .gitignore keeps scripts/policies/\*\*/\*.bin tracked under the global \*.bin ignore.
- ShengUfs runs up to 32 commands at once: the request list sits on a write-combined page of its own \(as Linux's coherent DMA memory on this non-coherent stream\) and slot s uses entry s; without that page 16 slots use the even entries of region A. Completion takes the controller interrupt \(GIC SPI 265, UTRCE, UTRD interrupt bit\) and wakes only the slots whose doorbell bits cleared; a wait polls for 200 us, then sleeps. Page-aligned buffers are read and written by DMA through a PRDT of up to 1 MiB per command. A full slot pool hands a freed slot to its oldest waiter.
- The link runs HS-G5 Rate A on two lanes in FAST mode as the boot firmware left it \(PA\_TxGear and PA\_RxGear 5, PA\_PWRMode 0x11\). ufs-bench=1 runs, before the boot goes on, the read tests of the Linux reader's ufsbench on the same LBAs of the root image, compares zero copy with the data-area path, prints the results into the message buffer and restarts into fastboot. scripts/linux-ufsbench.py runs the same tests on the same LBAs under the mainline Linux reader, unattended; scripts/compare-ufsbench.py compares the two.
- NativeRamBlock serves direct Data requests without its gate: reads take no lock, a write holds its page range and the flush lock shared and commits its bits under one lock, a flush holds the flush lock exclusive. A synchronize with no write since the last flush sends no command.
- macOS mounts Data at /System/Volumes/Data. The system volume's /private is empty; /etc, /var and /tmp resolve through the /private firmlink of /usr/share/firmlinks. APFS sets firmlinks only for the Data volume of the system volume's own group, and the owner Data volume is on another device, so macos-owner-data-firmlinks.patch sets each listed firmlink with vnode\_setasfirmlink after the mount and follows firmlinks on name cache misses.
- The macOS Data seed comes from /System/Library/Templates/Data \(about 0.8 GiB\). Its entries are owned by root and service accounts \(\_windowserver, \_mdnsresponder, \_postfix and others\), so scripts/make-macos-data-seed.py copies it with ditto as root; the iPadOS seed is written with owners off \(uid 99\).
- The Data seed is carried in every payload beside the 137 MiB macOS kernel, and the packed format holds at most 256 MiB, so the 0.8 GiB template is not copied whole: files below private/, Users/, Library/Preferences/ and Library/Keychains/ \(267 files, 18 MiB\) are copied, and the other 13004 files become links to the system volume's template, as macOS does for Data.symlink-patterns. The copy goes through a scratch volume so the seed image holds no blocks of the replaced files; the macOS payload volume is 192 MiB.

### Completion criteria

- Host: register, clock, link and SMMU facts match the board inventory.
- Reads: SCSI capacity, GPT and known blocks are correct; OS/SystemOS windows stay within userdata.
- Root: the configured volume mounts and launchd starts. Persistence: writes survive reboot within the allocated Data region.

### Current limits

- The SoC DTSI exports host and PHY ranges. GCC and UFS SMMU handling currently use constants and operations in ShengUfs.
- The root transport uses a polled request slot. Its firmware adoption path requires a usable existing request list.
- 23F84 now has deferred source storage registration, original IOStorageFamily/APFS loading, signed policy sidecar handoff and build selection. These latest changes have not been built or run: the user explicitly stopped testing. Runtime class/interface compatibility, root mount and persistence remain unqualified. See reports/ipados26-source-storage-runtime.json.
- The macOS Data template has 19 entries with the restricted flag \(Library/StagedExtensions, private/var/db/oah and others\). With System Integrity Protection enabled on the build Mac no process may set that flag, so make-macos-data-seed.py copies them without it and fails on any other copy error; on the device those Data directories are not SIP-protected.

### Next action

- Record clock/PHY/reset initialization ownership and the SMMU stream before adapting this driver to another board.

### Evidence

- `source`: [Implementation and configuration described in this section](https://github.com/UniXNU/ShengUfs/blob/e2b32cc429e8cf1501161c1d8c517f8994ceb9b2/NativeUfs.cpp)
- `host`: [Source-interface compile audit with uncommitted workspace changes; source and object hashes are recorded. Link/runtime/edge qualification remain false. Historical device results in this area apply to iOS 17.](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/reports/ipados26-source-drivers.json)
  Command: <code>cd ../UniXNU &amp;&amp; python3 scripts/build-sheng-source-drivers.py --tree out/sheng/ipados-26.5.2-23F84/sheng_ipados26/tree --device ../UniXNU-sheng --storage-source out/driver-sources/IOStorageFamily --hid-source out/driver-sources/IOHIDFamily --with-storage-family</code>. Revision: `2ab05c11ae80e8b59dac2d312f627e78cacc0fca`.
- `device`: [Every read test \(4 KiB to 1 MiB, queue depth 1, 8 and 32, random and sequential\) matches or exceeds the mainline Linux 7.2 ufshcd-qcom driver on the same tablet; worst ratio 1.013 \(4 KiB at queue depth 8\). 1000 zero-copy reads match the data-area path.](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/package/SourceStorage.cpp)
  Command: <code>boot with ufs-bench=1 and read the UFS log; ufsbench on the Linux reader over the same LBAs; three runs each</code>. Revision: `fd420df000f43213d9cd019725abff0849c98c72`.
- `source`: [The macos-27.3-26C5035r override selects the UniXNU macOS profile, whose macos-owner-data-firmlinks.patch mounts owner Data at /System/Volumes/Data and sets the firmlinks; not yet run on the device.](https://gÙH‹	è›   H‹H‰CHƒÄ [ÃÌÌH…Ét SHƒì H‹QH‹ÙH‹	è7   H‹H‰CHƒÄ [ÃÌÌH…Ét SHƒì H‹QH‹ÙH‹	è   H‹H‰CHƒÄ [ÃÌÌH;Êt5H‰\$WHƒì H‹úH‹ÙH‹HƒÃH…Ét
º   èÁÏıÿH;ßuåH‹\$0HƒÄ _ÃÌH;Êt<H‰\$WHƒì H‹úH‹ÙH‹HƒÃH…ÉtH‹º   H‹ ÿJ›G H;ßuŞH‹\$0HƒÄ _ÃÌÌH;ÊtJH‰\$H‰t$WHƒì H‹úH‹ÙH‹3HƒÃH…ötH‹ÎèÒ1şÿºˆ  H‹Îèm0 H;ßuÚH‹\$0H‹t$8HƒÄ _Ã@SHƒì L‹ÂH‹ÙHT$0èºc  H‹D$0H;Cu3ÀëHƒÀHƒÄ [ÃÌH‹H‰I‹ H‰AH‹ÁÃÌÌÌ@SHƒì L‹ÂH‹ÙHT$0èâ_  H‹D$0H;Cu3ÀëHƒÀ HƒÄ [ÃÌ@SHƒì L‹ÂH‹ÙHT$0è"b  H‹D$0H;Cu3ÀëH‹@HƒÄ [ÃÌH‹H‰A‹ ‰AH‹ÁÃ@SHƒì L‹ÂH‹ÙHT$0èF]  H‹D$0H;Cu3ÀëH‹@ HƒÄ [ÃÌ@SHƒì L‹ÂH‹ÙHT$0èò]  H‹D$0H;Cu3ÀëH‹@ HƒÄ [ÃÌH‹H‰A‹ ‰AH‹ÁÃ@SHƒì L‹ÂH‹ÙHT$0èú[  H‹D$0H;Cu3ÀëH‹@ HƒÄ [ÃÌL‹	I‹ÁM‹AA€x u?I‹H H;
rw	‹JA9H(|I‹ÀM‹ ëM‹@A€x tÙI;ÁtH‹H H9
r
w‹H(9J}I‹ÁI;Áu3ÀÃH‹@0ÃH‹H‰A‹ ‰AH‹ÁÃL‹ÜHƒìXA H‹MCØEŠKISÈI‰CØóD$8èo ŠD$(HƒÄXÃÌÌH‹ÄHƒìXDŠHHPÈAL@Øó@ØóHèèË ŠD$(HƒÄXÃÌÌL‹ÜHƒìHH‹ISèEŠKI‰CØI‹ MCØI‰Càè^ ŠD$8HƒÄHÃÌL‹ÜHƒìXI‹ ISÈEŠKMCØóD$0I‰Cèè¼ ŠD$(HƒÄXÃÌÌÌH‹H‰A‹ ‰AH‹ÁÃL‹ÜHƒìXI‹ ISÈEŠKMCØóD$0I‰Cèè<
 ŠD$(HƒÄXÃÌÌÌH‹H‰A‹ ‰AH‹ÁÃL‹ÜHƒìXI‹ ISÈEŠKMCØóD$0I‰Cèè` ŠD$(HƒÄXÃÌÌÌHƒìhI‹ LL$@H‰D$PHT$0ŠD$xˆD$ óD$@è€ä  ŠD$8HƒÄhÃÌÌÌH‰L$SHƒì0HÇD$(şÿÿÿH‹Ù3À‰D$ H‰AHÇA   ˆÇD$    H‹
HcBHL‹ËèCw  H‹ÃHƒÄ0[ÃÌÌH‹H‰I‹ H‰AH‹ÁÃÌÌÌL‹ÜHƒìXIÇCÈşÿÿÿH‹Hƒøt)HeãU I‰CĞH::şÿI‰CØÆD$8 M‰CèISĞè¬ğıÿHƒÄXÃÌÌH‰L$SHƒì0HÇD$(şÿÿÿH‹ÂH‹Ù3É‰L$ H‰KHÇC   ˆÇD$    H‹RH‹L‹Ëèäw  H‹ÃHƒÄ0[ÃÌÌÌ@SHƒì L‹ÂH‹ÙHT$0è¬ÿÿH‹D$0H;Cu3ÀëH‹@0HƒÄ [ÃÌ@SHƒì0ŠD$HM‹ÈE3ÀˆD$ H‹Úè€x  H‹ÃHƒÄ0[ÃÌÌÌ@SHƒì0ŠD$HM‹ÈE3ÀˆD$ H‹Úèhz  H‹ÃHƒÄ0[ÃÌÌÌ@SHƒì DŠL$8H‹Úè­¯  H‹ÃHƒÄ [Ã@SHƒì DŠL$8H‹Úè±  H‹ÃHƒÄ [Ã@SHƒì I‹ÀH‹ÙIƒÉÿIÿÁB€<
 uöL‹ÂH‹È3Òè±a  Hƒc Hƒc  HKHƒ` HÇ@   Æ  H‹ÃHƒÄ [ÃÌÌÌÌÌÌÌÌÌÌÌÌH‹ÄH‰HVWAVHƒì0HÇ@àşÿÿÿH‰XH‰hI‹ğL‹òH‹ùƒ`Ø Hƒa HÇA   Æ Ç@Ø   HƒÍÿH‹ÅHÿÀ€< u÷I@Hƒøt3H9As®èH‹YH+ÃE3ÀH‹Ğè\!  H‰_ëHƒøsHƒyrè¸ÁÿÿHÿÅA€<. uöL‹ÅI‹ÖH‹Ïè¸åıÿL‹FHƒ~rH‹6H‹ÖH‹ÏèŸåıÿH‹ÇH‹\$XH‹l$`HƒÄ0A^_^ÃÌÌÌÌÌÌÌÌÌ@SHƒì I‹ÀL‹ÊIƒÈÿH‹ÙIÿÀB€<  uöH‹ĞI‹ÉèXåıÿHƒc Hƒc  HKHƒ` HÇ@   Æ  H‹ÃHƒÄ [ÃÌÌÌÌÌÌÌH‹ÄH‰HVWAVHƒì0HÇ@àşÿÿÿH‰XH‰hM‹ğH‹òH‹ùƒ`Ø Hƒa HÇA   Æ Ç@Ø   HƒÍÿH‹ÅHÿÀA€<  uöHBHƒøt3H9As®èH‹YH+ÃE3ÀH‹Ğè   H‰_ëHƒøsHƒyrèwÀÿÿL‹FHƒ~rH‹6H‹ÖH‹ÏèväıÿHÿÅA€<. uöL‹ÅI‹ÖH‹Ïè^äıÿH‹ÇH‹\$XH‹l$`HƒÄ0A^_^ÃÌÌÌÌ‹ÃÌ@SHƒì L‹JM‹ĞH‹BL‹ÚM‹@I+ÁH‹ÙL;Àv%I‹BI+ÀI;ÁrHƒzrL‹M‹Ã3ÒI‹Êè_  ëIƒzrM‹I‹ÒI‹Ëèããıÿ3ÉH‰KH‰K HKH‰HHÇ@   ˆH‹ÃHƒÄ [ÃÌÌÌÌ@SHƒì I‹ÀL‹ÊM‹@H‹ÙHƒxrH‹ H‹ĞI‹Éèˆãıÿ3ÉH‰KH‰K HKH‰HHÇ@   ˆH‹ÃHƒÄ [ÃÌH‰L$SHƒì0HÇD$(şÿÿÿH‹ÂH‹Ù3É‰L$ H‰KHÇC   ˆÇD$    H‹RH‹L‹Ëè´x  H‹ÃHƒÄ0[ÃÌÌÌI;ĞtCH‰\$H‰t$WHƒì I‹øH‹ÚH‹ñL‹HT$8L‹ËH‹Îè y  HƒÃH;ßuäH‹\$0H‹t$@HƒÄ _ÃÌÌÌ@SHƒì0ŠD$HM‹ÈˆD$ H‹Úèÿy  H‹ÃHƒÄ0[ÃÌÌHƒìxHÇD$ şÿÿÿH‹ügb H3ÄH‰D$`ÇD$(   H­V H‰D$0ÇD$8Ø  fo8zV óD$PÆD$@ HV HL$(è„ÓıÿH‹Èè×ıÿHL$(è±Öıÿ3ÀH‹L$`H3ÌèÊx0 HƒÄxÃÌ@SHƒì0ŠD$HM‹ÈˆD$ H‹Úè_z  H‹ÃHƒÄ0[ÃÌÌº    éÚ3şÿÌÌkÒ8éĞ3şÿ’ÁâéÅ3şÿÌiÒˆ   é¹3şÿÌÁâé°3şÿ@USVWATAVAWHl$áHì°   HÇEşÿÿÿH‹gb H3ÄH‰EM‹ñM‹àL‹úH‹ñH‹]H‹Ièâz  H‹øHUïI‹ÎèûúıÿH‹HHƒxrH‹ L‹Ç‹ÑH‹Èè;ñıÿH‹UHƒúr-HÿÂH‹MïH‹ÁHú   rHƒÂ'H‹IøH+ÁHƒÀøHƒøwxè£v0 H‰»ˆ   ƒP ~HWÀfE¯I‹×HMŸèvßıÿWÀfEÏI‹ÔHM¿èaßıÿL‰ußH‰}çHUŸHNè¨/  HMŸè~.  H‹MH3Ìèbw0 HÄ°   A_A^A\_^[]Ãèk}1 ÌÌÌÌÌÌÌÌÌÌÌ@SHƒì HƒzH‹BrH‹HƒyL‹ArH‹	3ÛL;Àuè"§0 …Àu³ŠÃHƒÄ [ÃH‰\$H‰T$WHƒì H‹Ù¹0   èˆu0 H‰D$8H‹ğ   H‹øHëU H‰|$8H‰3ÀH‰GH‰GH‰G ‰G(H‰GH‹QH9Qt
H‰:HƒAë
LD$8è#‘  H‹\$0H‹ÇHƒÄ _ÃÌÁâéÄ1şÿ@SHƒì0ŠD$HM‹ÈˆD$ H‹Úè“y  H‹ÃHƒÄ0[ÃÌÌÁâé˜1şÿ@SHƒì H‹II‹ØiÒˆ   è€1şÿH‰HƒÄ [ÃÌÌÌ@SHƒì H‹II‹ØkÒ8è_1şÿH‰HƒÄ [ÃÌÌ@SHƒì H‹IRÁâI‹Øè<1şÿH‰HƒÄ [ÃÌÌÌ@SHƒì H‹II‹ØiÒˆ   è1şÿH‰HƒÄ [ÃÌÌÌ@SHƒì H‹I’ÁâI‹Øèô0şÿH‰HƒÄ [ÃÌÌÌ@SHƒì H‹II‹ØÁâèÓ0şÿH‰HƒÄ [ÃÌÌHƒì8L‹ÊL‰D$ I‹PL‹ÂèÀy  HƒÄ8ÃÌÌÌ‹ÃÌ‹ÃÌ@SHƒì HƒÈÿ3ÛHÿÀ8uøHƒyL‹ArH‹	L;Àuè@¥0 …Àu³ŠÃHƒÄ [ÃÌÌHƒì8L‹ÊL‰D$ I‹PL‹Âè|z  HƒÄ8ÃÌÌÌ@SHƒì H‹I’ÁâI‹Øè,0şÿH‰HƒÄ [ÃÌÌÌHƒì8L‹ÊL‰D$ I‹PL‹ÂèX{  HƒÄ8ÃÌÌÌHƒì8L‹ÊL‰D$ I‹PL‹ÂèX|  HƒÄ8ÃÌÌÌ@SHƒì H‹IRÁâI‹ØèÈ/şÿH‰HƒÄ [ÃÌÌÌHƒì8L‹ÊL‰D$ I‹PL‹Âè@}  HƒÄ8ÃÌÌÌHƒì8L‹ÊL‰D$ I‹PL‹Âè@~  HƒÄ8ÃÌÌÌÁâét/şÿH‹ÁÃH‹H9•ÀÃÌÌH‹ÁÃH‰\$H‰t$WHƒì H‹ùH‹òH‹	H‹Y€{ u#L‹CH‹ÖH‹Ïè  H‹ÓH‹èT·  €{ tàH‹ºH   H‹\$0H‹t$8HƒÄ _ér0 ÌÌH‹ÁÃ@SHƒì H‹Úè:  H‹ÃHƒÄ [ÃÌE3ÛE‹ÓëFH‹AIÿÂD8XtH‹AëH;HuH‹ÈH‹@D8XtíH‹ÈëL‹H‹ÈE8YuM‹I‹ÉM‹ÈE8XtñH;ÊuµI‹ÂÃÌH‹H‰H‹ÁÃÌÌH‰\$H‰t$WHƒì A€x I‹ØH‹úH‹ñu%L‹CH‹×H‹ÎèÒÿÿÿH‹Ëº(   H‹èŞq0 €{ tÛH‹\$0H‹t$8HƒÄ _ÃH‹ÁÃH‰\$H‰t$WHƒì H‹ùH‹òH‹	H‹Y€{ u(L‹CH‹ÖH‹ÏèwÿÿÿH‹Ëº(   H‹èƒq0 €{ tÛH‹º(   H‹\$0H‹t$8HƒÄ _éaq0 ÌH‹ÁÃ3ÀH‰H‰AH‰AH‹ÁÃÌÌÌE3ÛE‹ÓëFH‹AIÿÂD8XtH‹AëH;HuH‹ÈH‹@D8XtíH‹ÈëL‹H‹ÈE8YuM‹I‹ÉM‹ÈE8XtñH;ÊuµI‹ÂÃÌH‹H‰H‹ÁÃÌÌH‰\$H‰t$WHƒì H‹ùH‹òH‹	H‹Y€{ u(L‹CH‹ÖH‹Ïèÿ}  H‹Ëº(   H‹è£p0 €{ tÛH‹º(   H‹\$0H‹t$8HƒÄ _ép0 ÌE3ÛE‹ÓëFH‹AIÿÂD8XtH‹AëH;HuH‹ÈH‹@D8XtíH‹ÈëL‹H‹ÈE8YuM‹I‹ÉM‹ÈE8XtñH;ÊuµI‹ÂÃÌH‹H‰H‹ÁÃÌÌH‹ÁÃH‰\$H‰t$WHƒì H‹ùH‹òH‹	H‹Y€{ u(L‹CH‹ÖH‹Ïè›}  H‹Ëº    H‹è×o0 €{ tÛH‹º    H‹\$0H‹t$8HƒÄ _éµo0 ÌH‹ÁÃ3ÀH‰AH‰AJIH‰BˆHÇB   I‹ H‰A H‹ÁÃÌÌÌH‰\$H‰t$WHƒì HYH‹òH‹H‹ùH‹ËH‹èmµ  H‹H‹ÖH‹ÏL‹MAèœß  H‹\$0H‹ÆH‹t$8HƒÄ _ÃÌL‹AM‹ÈL+	IÁùI;ÑsHÁâHH‰QÃv4H‹AH+HÁøH;Ğv®èé‹}  I+ÑtIƒ  Aƒ` IƒÀHƒêuíL‰AÃÌÌH‹ÁÃH‹ÁÃA óÃÌÌÌH‰\$H‰l$H‰t$WAVAWHƒì H‹AL‹òH+H‹ÚL+1HºÿÿÿÿÿÿÿHÁøM‹øH‹ñH;Â„Û   HhH‹AH+HÁøH‹ÈHÑéH+ÑH;ÂvH‹ıëH<H;ıHBıH‹×èÂ0  AIƒæğL‹ĞóAH‹VH‹H;ÚuL‹ÀëHƒÁóA M@H;Êuëë=H;ËtHƒÁó H@H;ËuìH‹VH;ÚtI‹ÎH+ËIÊóDHƒÃH;ÚuîL‹ÏL‹ÅI‹ÒH‹Îè/  H‹H‹\$@IÆH‹l$HH‹t$PHƒÄ A_A^_ÃèÏ.  ÌÌÌ3ÀH‰H‰AH‰AH‹ÁÃÌÌÌH‰\$H‰t$WHƒì H‹qH‹ùL‹H‹ÎI+ÈHÁùH;ÑsIĞë:v<H‹GI+ÀHÁøH;Ğv®èH‹Ïè¡|  ëH+ÑH‹ÎH‹Ú3ÒHÁãL‹Ãè°­0 H3H‰GH‹\$0H‹t$8HƒÄ _ÃH‹ÁÃH‹ÁÃH‹ÁÃI‹ H‰ÃÌH‹ÄH‰XH‰hH‰pH‰x ATAVAWHƒì H‹qH‹êH+)L‹úH+1HºÿÿÿÿÿÿÿHÁıM‹àHÁşH‹ùH;ò„¬   H‹AHÿÆH+HÁøH‹ÈHÑéH+ÑH;ÂvH‹ŞëHH;ŞHBŞH‹ÓèÒ0  I‹$L‹ğH‰èH‹ÈL‹GH‹M;øuL+ÂëM‹ÇL+èˆ™0 L‹GHMM+ÇIÎI‹×èq™0 L‹ËL‹ÆI‹ÖH‹Ïè</  H‹H‹\$@H‹t$PH‹|$XHèH‹l$HHƒÄ A_A^A\Ãèı.  Ì3ÀH‰H‰AH‰AH‹ÁÃÌÌÌH‹ÁÃÂ  ÌH‹ÁÃH‹ÁÃA òAHòJA‹@‰BÃÌÌH‰\$H‰l$H‰t$WAVAWHƒì H‹ÚI¹%I’$I’$IH+H‹ñH‹II‹ÁH÷êH+M‹øL‹òI¸$I’$I’$	IÁşI‹ÆHÁè?LğI‹ÁH÷éHÁúH‹ÂHÁè?HĞI;Ğ„6  H‹NHjH+I‹ÁH÷éHÁúH‹ÂHÁè?HĞH‹ÂHÑèL+ÀI;ĞvH‹ıëH<H;ıHBıH‹×è„1  AL‹ĞL‹ÀMköAòAOòALA‹OA‰LH‹VH‹H;Ú„±   H;Ët*A M@òIòAHô‹AHƒÁA‰@üH;ËuÚH‹VH;Út,I‹ÎH+ËIÊDòKòL,‹C‰D4HƒÃH;ÚuİL‹ÏL‹ÅI‹ÒH‹ÎèV/  H‹H‹\$@IÆH‹l$HH‹t$PHƒÄ A_A^_ÃA M@òIòAHô‹AHƒÁA‰@üH;ÊuÚë¨èö.  ÌÌ3ÀH‰H‰AH‰AH‹ÁÃÌÌÌL‹I‹H€y u%L‹
L9I rw‹B9A(|L‹ÁH‹	ëH‹I€y tŞI‹ÀÃÌÌH‹ÁÃE3ÛE‹ÓëFH‹AIÿÂD8XtH‹AëH;HuH‹ÈH‹@D8XtíH‹ÈëL‹H‹ÈE8YuM‹I‹ÉM‹ÈE8XtñH;ÊuµI‹ÂÃÌH‹H‰H‹ÁÃÌÌH‰\$H‰t$WHƒì H‹ùH‹òH‹	H‹Y€{ u(L‹CH‹ÖH‹Ïèo  H‹Ëº8   H‹èi0 €{ tÛH‹º8   H‹\$0H‹t$8HƒÄ _éíh0 Ì3ÀëH‹	HÿÀH;ÊuõÃH‹H‰H‹ÁÃÌÌ3ÀëH‹	HÿÀH;ÊuõÃH‹H‰H‹ÁÃÌÌH‹ÁÃH‰\$H‰t$WHƒì H‹qH‹ùL‹H‹ÎI+ÈHÁùH;ÑsIĞë:v<H‹GI+ÀHÁøH;Ğv®èH‹Ïè©x  ëH+ÑH‹ÎH‹Ú3ÒHÁãL‹ÃèÜ¨0 H3H‰GH‹\$0H‹t$8HƒÄ _ÃH‹ÁÃH‹ÁÃI‹ H‰ÃÌH‹ÄH‰XH‰hH‰pH‰x ATAVAWHƒì H‹qH‹êH+)L‹úH+1HºÿÿÿÿÿÿÿHÁıM‹àHÁşH‹ùH;ò„¬   H‹AHÿÆH+HÁøH‹ÈHÑéH+ÑH;ÂvH‹ŞëHH;ŞHBŞH‹ÓèB3  I‹$L‹ğH‰èH‹ÈL‹GH‹M;øuL+ÂëM‹ÇL+è¸”0 L‹GHMM+ÇIÎI‹×è¡”0 L‹ËL‹ÆI‹ÖH‹Ïè¤1  H‹H‹\$@H‹t$PH‹|$XHèH‹l$HHƒÄ A_A^A\Ãèe1  Ì3ÀH‰H‰AH‰AH‹ÁÃÌÌÌH‹ÁÃH‰\$H‰t$WHƒì H‹qH‹ùL‹H‹ÎI+ÈHÁùH;ÑsIĞë:v<H‹GI+ÀHÁøH;Ğv®èH‹ÏèÅw  ëH+ÑH‹ÎH‹Ú3ÒHÁãL‹Ãè8§0 H3H‰GH‹\$0H‹t$8HƒÄ _Ã3ÀH‰H‰AH‰AH‹ÁÃÌÌÌH‹ÁÃH‰\$H‰t$WHƒì H‹qH‹ùL‹H‹ÎI+ÈHÁùH;ÑsIĞë:v<H‹GI+ÀHÁøH;Ğv®èH‹Ïèñw  ëH+ÑH‹ÎH‹Ú3ÒHÁãL‹Ãè¤¦0 H3H‰GH‹\$0H‹t$8HƒÄ _ÃH‹ÁÃH‹ÁÃI‹ H‰ÃÌH‹ÄH‰XH‰hH‰pH‰x ATAVAWHƒì H‹qH‹êH+)L‹úH+1HºÿÿÿÿÿÿÿHÁıM‹àHÁşH‹ùH;ò„¬   H‹AHÿÆH+HÁøH‹ÈHÑéH+ÑH;ÂvH‹ŞëHH;ŞHBŞH‹Óèæ3  I‹$L‹ğH‰èH‹ÈL‹GH‹M;øuL+ÂëM‹ÇL+è€’0 L‹GHMM+ÇIÎI‹×èi’0 L‹ËL‹ÆI‹ÖH‹ÏèH2  H‹H‹\$@H‹t$PH‹|$XHèH‹l$HHƒÄ A_A^A\Ãè	2  Ì3ÀH‰H‰AH‰AH‹ÁÃÌÌÌ3ÀëH‹	HÿÀH;ÊuõÃH‹H‰H‹ÁÃÌÌ3ÀëH‹	HÿÀH;ÊuõÃH‹H‰H‹ÁÃÌÌE3Ééˆ«  H‹ÁÃH‹Ê3ÒéN²ıÿÌÌH‹ÁÃ3ÀH‰BH‰BA AHJI‰@IÇ@   Aˆ ÃÌÌÌÌÌÌÌÌÌÌH‰\$H‰l$H‰t$WAVAWHƒì H‹AH‹úH+H‹ÚH+9HºÿÿÿÿÿÿÿHÁøM‹øH‹ñH;Â„[  LpH‹AH+HÁøH‹ÈHÑéH+ÑH;ÂvI‹îëH,I;îIBîH‹ÕH‹Îè³9  E3ÀHƒçàL‹ĞL‰DEHL‰DAAOLM‰GM‰OEˆH‹VH‹H;Úu=H;Â„©   IJL‰AøL‰HI  AÈHIØL‰@L‰HDˆ HƒÀ H;ÂuÒëuH;Ãt6IJL‰AøL‰HI  AÈHIØL‰@L‰HDˆ HƒÀ H;ÃuÒH‹VH;Út5HG8IÂL‰@øL‰ H@ @ÈKHØL‰CL‰KDˆHƒÃ H;ÚuÒL‹ÍM‹ÆI‹ÒH‹Îè/4  H‹H‹\$@HÇH‹l$HH‹t$PHƒÄ A_A^_Ãèë3  ÌÌÌH‹ÁÃÌÌÌÌHƒb H‹ÊHƒb I‹ĞéËıÿÌÌÌÌÌÌÌÌÌÌÌL‰D$H‰L$SVWATAUAVAWHƒì@HÇD$0şÿÿÿH‹ÚH‹ñL‹âL+!H‹AH+HÁøHºÿÿÿÿÿÿÿH;Â„’  LhH‹AH+HÁøH‹ÈHÑéH+ÑH;ÂvI‹ıëH<I;ıIBıH‰¼$˜   H‹×H‹ÎèÔ7  L‹ğH‰D$(IƒäàM<IO H‰L$ H‰Œ$ˆ   Iƒg Iƒg H‹”$   I‹Ïè­ÊıÿL‰¼$ˆ   H‹VH‹H;ÚuGH;Â„Ó   INE3ÀL‰AøL‰ AèHIøL‰@HÇ@   Dˆ HI HƒÀ H;ÂuÎé•   E3ÀH;Ãt:INL‰AøL‰ AèHIøL‰@HÇ@   Dˆ HI HƒÀ H;ÃuÎH‹VL‰´$ˆ   H;ÚtFIO8I+ÜI+ŞL‰AøL‰DÈAèLØIøL‰DØHÇDà   DˆDÈHƒÁ HCÈHÁH;ÂuÄL‹ÏM‹ÅI‹ÖH‹Îè2  H‹IÄHƒÄ@A_A^A]A\_^[Ãèİ1  Ì3ÀH‰H‰AH‰AH‹ÁÃÌÌÌH‰\$H‰t$WHƒì H‹qH‹ùL‹H‹ÎI+ÈHÁùH;ÑsIĞë:v<H‹GI+ÀHÁøH;Ğv®èH‹ÏèÙr  ëH+ÑH‹ÎH‹Ú3ÒHÁãL‹Ãè´ 0 H3H‰GH‹\$0H‹t$8HƒÄ _ÃH‹ÁÃH‹ÁÃI‹ H‰ÃÌH‹ÄH‰XH‰hH‰pH‰x ATAVAWHƒì H‹qH‹êH+)L‹úH+1HºÿÿÿÿÿÿÿHÁıM‹àHÁşH‹ùH;ò„¬   H‹AHÿÆH+HÁøH‹ÈHÑéH+ÑH;ÂvH‹ŞëHH;ŞHBŞH‹Óèú3  I‹$L‹ğH‰èH‹ÈL‹GH‹M;øuL+ÂëM‹ÇL+èŒ0 L‹GHMM+ÇIÎI‹×èyŒ0 L‹ËL‹ÆI‹ÖH‹Ïèd2  H‹H‹\$@H‹t$PH‹|$XHèH‹l$HHƒÄ A_A^A\Ãè%2  Ì3ÀH‰H‰AH‰AH‹ÁÃÌÌÌÌÌÌÌÌÌÌÌH‰\$H‰l$H‰t$WHƒì A€x I‹øH‹òH‹éu3L‹GH‹ÖH‹ÍèÍÿÿÿH‹ß3ÒH‹?HK è`¬ıÿº@   H‹Ëè^0 € tÍH‹\$0H‹l$8H‹t$@HƒÄ _ÃH‹ÁÃH‹ÁÃ@SHƒì L‹H‹ÙM‹@èwÿÿÿH‹º@   HƒÄ [éE^0 ÌH‹ÁÃH‹ÁÃH‹ÁÃI‹ H‰ÃÌH‹ÄH‰XH‰hH‰pH‰x ATAVAWHƒì H‹qH‹êH+)L‹úH+1HºÿÿÿÿÿÿÿHÁıM‹àHÁşH‹ùH;ò„¬   H‹AHÿÆH+HÁøH‹ÈHÑéH+ÑH;ÂvH‹ŞëHH;ŞHBŞH‹Óè5  I‹$L‹ğH‰èH‹ÈL‹GH‹M;øuL+ÂëM‹ÇL+èÄŠ0 L‹GHMM+ÇIÎI‹×è­Š0 L‹ËL‹ÆI‹ÖH‹ÏèÄ3  H‹H‹\$@H‹t$PH‹|$XHèH‹l$HHƒÄ A_A^A\Ãè…3  Ì3ÀH‰H‰AH‰AH‹ÁÃÌÌÌH‹ÁÃH‹ÁÃA‹ ‰ÃÌÌÌÌÌÌÌÌÌÌÌÌÌÌH‹ÄH‰XH‰hH‰pH‰x ATAVAWHƒì H‹qH‹êH+)L‹úH+1Hºÿÿÿÿÿÿÿ?HÁıM‹àHÁşH‹ùH;ò„®   H‹AHÿÆH+HÁøH‹ÈHÑéH+ÑH;ÂvH‹ŞëHH;ŞHBŞH‹ÓH‹ÏèO6  A‹$L‹ğ‰¨H‹ÈL‹GH‹M;øuL+ÂëM‹ÇL+è’‰0 L‹GHMM+ÇII‹×è{‰0 L‹ËL‹ÆI‹ÖH‹Ïè&4  H‹H‹\$@H‹t$PH‹|$XH¨H‹l$HHƒÄ A_A^A\Ãèç3  ÌÌÌH‹ÁÃA‹ ‰ÃÌÌH‹ÄH‰XH‰hH‰pH‰x ATAVAWHƒì H‹qH‹êH+)L‹úH+1Hºÿÿÿÿÿÿÿ?HÁıM‹àHÁşH‹ùH;ò„®   H‹AHÿÆH+HÁøH‹ÈHÑéH+ÑH;ÂvH‹ŞëHH;ŞHBŞH‹ÓH‹Ïè?5  A‹$L‹ğ‰¨H‹ÈL‹GH‹M;øuL+ÂëM‹ÇL+è‚ˆ0 L‹GHMM+ÇII‹×èkˆ0 L‹ËL‹ÆI‹ÖH‹Ïè3  H‹H‹\$@H‹t$PH‹|$XH¨H‹l$HHƒÄ A_A^A\Ãè×2  ÌÌÌ3ÀH‰H‰AH‰AH‹ÁÃÌÌÌH‰\$WHƒì I‹ÀL;ÊL‹ÂH‹úMBÁH‹ĞI‹Ùèã‹0 ‹È3À…Ét‹ÁëH;ûsƒÈÿë—ÀH‹\$0HƒÄ _ÃÌÌÌH…Òt$HBÿI;ÀLBÀLÁëL;ÁtIÿÈE8uóL+ÁI‹ÀÃHƒÈÿÃÌÌ@SHƒì I‹ÀH‹ÙL‹ÂH;Âs®èL+ÀA¾ÑHÈè&Ÿ0 H…Àt®èH+ÃëHƒÈÿHƒÄ [ÃÌÌÌL‹ÜI‰[UVWAVAWHƒì`L‹qH¿ÿÿÿÿÿÿÿH‹ÇIÇC   I+ÆIƒÈÿH‹ñH;Â‚   H‹iM<I‹ÏIÇC¨   HƒÉH;ÏwH‹ÕH‹ÇHÑêH+ÂH;èwH*H‹ùH;ÈHBøHGH=   r*®èHH'H;ÈIFÈèDY0 H…À„—   HX'HƒãàH‰Cøë3ÛH…Àt®èH‹ÈèY0 H‹ØL‰~MFH‰~H‹ËHƒır=H‹>H‹×èx†0 HUHú   rH‹OøHƒÂ'H+ùHGøHƒøw2H‹ù®èH‹ÏèY0 ëH‹Öè>†0 H‰H‹ÆH‹œ$    HƒÄ`A_A^_^]Ãè`1 Ìè}ÊıÿÌÌÌÌÌÌÌÌÌH‰\$H‰l$ VWATAVAWHƒìpL‹qH¿ÿÿÿÿÿÿÿH‹ÇIƒÈÿI+ÆEŠùH‹ñH;Â‚  H‹iM$I‹ÌHƒÉH;ÏwH‹ÕH‹ÇHÑêH+ÂH;èwH*H‹ùH;ÈHBøHGH=   r*®èHH'H;ÈIFÈèX0 H…À„±   HX'HƒãàH‰CøëH…Àt®èH‹ÈèÚW0 H‹Øë3ÛL‰fM‹ÆH‰~H‹ËHƒırGH‹>H‹×è4…0 HUFˆ<3BÆD3 Hú   rH‹OøHƒÂ'H+ùHGøHƒøwAH‹ù®èH‹ÏèºW0 ëH‹Öèğ„0 Fˆ<3BÆD3 L\$pH‰I‹[@H‹ÆI‹kHI‹ãA_A^A\_^ÃèÂ^1 Ìè ÉıÿÌÌÌÌH‹ÁÃH‹ÁÃH‹ÁÃL‹I‹@€x u‹
9H }H‹@ëL‹ÀH‹ €x téI‹ÀÃÌÌHƒ! H‹ÁHƒa ÃÌÌÌ@SHƒì0H‹ÚHT$ è   H‹D$(L‹D$ H‰CH‹ÃL‰HƒÄ0[ÃÌÌÌL‹M‹ÊI‹BH‹È€x u*M‹L9Y sH‹IëA€y tL;Y LBÉL‹ÑH‹	€y tÙA€y uI‹€x uI‹H;H sL‹ÈH‹ ëH‹@€x tèL‰H‹ÂL‰JÃÌHƒ! H‹ÁHƒa ÃÌÌÌH;Êt+H‰\$WHƒì H‹úH‹ÙH‹Ëè  HƒÃPH;ßuïH‹\$0HƒÄ _ÃÌÌÌL‹M‹ÊI‹BH‹È€x u*M‹L9Y sH‹IëA€y tL;Y LBÉL‹ÑH‹	€y tÙA€y uI‹€x uI‹H;H sL‹ÈH‹ ëH‹@€x tèL‰H‹ÂL‰JÃÌHƒ! H‹ÁHƒa ÃÌÌÌL‹M‹ÊI‹BH‹È€x u*E‹D9Y}H‹IëA€y tD;YLLÉL‹ÑH‹	€y tÙA€y uI‹€x uA‹;H}L‹ÈH‹ ëH‹@€x téL‰H‹ÂL‰JÃÌÌL‹I‹@€x u‹
9H}H‹@ëL‹ÀH‹ €x téI‹ÀÃÌÌHƒ! H‹ÁHƒa ÃÌÌÌ@SHƒì H‹BHƒ  H‹H…ÒtH‹è:i  H‹ÓH…ÛuğHƒÄ [ÃH‹Êº8   éÛT0 ÌÌÌH‹ÁÃ@SHƒì H‹BHƒ  H‹
H…ÉtH‹º(   è±T0 H‹ËH…ÛuëHƒÄ [ÃÌÌÌH‹Êº(   é“T0 ÌÌÌ@SHƒì H‹BHƒ  H‹
H…ÉtH‹º(   èmT0 H‹ËH…ÛuëHƒÄ [ÃÌÌÌH‹Êº(   éOT0 ÌÌÌ@SHƒì H‹BHƒ  H‹
H…ÉtH‹º(   è)T0 H‹ËH…ÛuëHƒÄ [ÃÌÌÌH‹Êº(   éT0 ÌÌÌ@SHƒì H‹BHƒ  H‹
H…ÉtH‹º0   èåS0 H‹ËH…ÛuëHƒÄ [ÃÌÌÌH‹Êº0   éÇS0 ÌÌÌÂ  ÌÂ  Ì@SHƒì0H‹ÚHT$ èéE  H‹D$ H‰H‹D$(H‰CH‹ÃHƒÄ0[ÃÌÌÌH‹ÁÃHƒ! H‹ÁHƒa ÃÌÌÌ@SHƒì H‹BHƒ  H‹
H…ÉtH‹º    èUS0 H‹ËH…ÛuëHƒÄ [ÃÌÌÌH‹Êº    é7S0 ÌÌÌH‹ÁÃH‹H‰I‹ H‰AH‹ÁÃÌÌÌ@SHƒì H‹BHƒ  H‹
H…ÉtH‹º(   èùR0 H‹ËH…ÛuëHƒÄ [ÃÌÌÌH‹Êº(   éÛR0 ÌÌÌH‹ÁÃH‹H‰I‹ H‰AH‹ÁÃÌÌÌ@SHƒì H‹BHƒ  H‹
H…ÉtH‹º   èR0 H‹ËH…ÛuëHƒÄ [ÃÌÌÌH‹Êº   éR0 ÌÌÌH‹H‰I‹ H‰AH‹ÁÃÌÌÌH‰\$WHƒì H‹BHƒ  H‹:H…ÿt#H‹HO3Òè ıÿº0   H‹Ïè3R0 H‹ûH…ÛuİH‹\$0HƒÄ _ÃH‹Êº0   éR0 ÌÌÌH‹H‰I‹ H‰AH‹ÁÃÌÌÌÌÌÌÌÌÌÌÌÌÌÌÌH;Êt-H‰\$WHƒì H‹úH‹Ù3ÒH‹Ëè•ŸıÿHƒÃ H;ßuíH‹\$0HƒÄ _ÃÌÌÌÌÌÌÌÌÌÌÌÌÌH‰\$H‰l$H‰t$WHƒì H‹1H‹úH‹^ëLHƒHK H‹×rH‹HƒyH‹irH‹	H9oL‹ÅLBGè‚0 …Àu
H;orw…ÀxH‹óH‹ëH‹[€{ t®H‹\$0H‹ÆH‹t$@H‹l$8HƒÄ _ÃÌÌHƒ! H‹ÁHƒa ÃÌÌÌH‹ÄH‰XUVWAVAWHƒìpIƒÈÿE¾ùH»ÿÿÿÿÿÿÿHÇ@   L‹òH‹ñH;Ó‡ï   H‹iH‹ÊHƒÉHÇ@    H;ËwH‹ÕH‹ÃHÑêH+ÂH;èwH*H‹ÙH;ÈHBØHCH=   r*®èHH'H;ÈIFÈèCP0 H…À„–   Hx'HƒçàH‰GøëH…Àt®èH‹ÈèP0 H‹øë3ÿA‹×L‰vM‹ÆH‰^H‹ÏèÏ0 BÆ7 Hƒır0H‹HUHú   rL‹AøHƒÂ'I+ÈHAøHƒøw+I‹È®èèP0 H‰>H‹ÆH‹œ$°   HƒÄpA_A^_^]Ãè‰ÁıÿÌèW1 ÌÌÌÂ  ÌÂ  ÌHƒa H‹ÁHƒa ÃÌÌH‹ÁÃH‹ÁÃHƒì(®è¹H   èkO0 H‰ H‰@H‰@fÇ@HƒÄ(ÃÌH‹ÁÃHƒì(®è¹(   è?O0 H‰ H‰@H‰@fÇ@HƒÄ(ÃÌH‹Êº(   é[O0 ÌÌÌHƒì(®è¹(   èO0 H‰ H‰@H‰@fÇ@HƒÄ(ÃÌHƒì(®è¹    èßN0 H‰ H‰@H‰@fÇ@HƒÄ(ÃÌÂ  ÌH‹ÁÃH‹ÁÃÂ  ÌH‹ÁÃÂ  ÌH‹ÁÃÂ  ÌH‹ÁÃÂ  ÌH‹ÁÃÂ  ÌHƒì(®è¹8   è‡N0 H‰ H‰@H‰@fÇ@HƒÄ(ÃÌH‰\$H‰t$WHƒì A€x I‹ØH‹úH‹ñu%L‹CH‹×H‹ÎèÒÿÿÿH‹Ëº8   H‹èrN0 €{ tÛH‹\$0H‹t$8HƒÄ _ÃH‹Êº8   éON0 ÌÌÌÂ  Ìéw–  ÌÌÌH‹ÁÃÂ  Ìéë–  ÌÌÌH‹ÁÃÂ  ÌÂ  ÌÂ  ÌÂ  ÌH‹ÁÃÂ  ÌH‹ÁÃÂ  ÌHƒì(º   èş"  H‰ H‰@H‰@fÇ@HƒÄ(ÃÂ  ÌÂ  ÌŠDŠˆDˆÃÌ3ÀH‰H‰AH‰AH‹ÁÃÌÌÌH‰T$SVWHƒì I‹ğH‹ù®è»   ‹ÓèÃ4  H‰H‰GH€   H‰WH‹H‰HƒÀHƒëuğH!\$HHL$HH‰Gè	  HƒÄ _^[ÃÌÌHƒ! H‹ÁHƒa ÃÌÌÌ3ÀH‰H‰AH‰AH‹ÁÃÌÌÌH‰T$SVWHƒì I‹ğH‹ù®è»   ‹ÓèÃ4  H‰H‰GH€   H‰WH‹H‰HƒÀHƒëuğH!\$HHL$HH‰Gè’	  HƒÄ _^[ÃÌÌHƒ! H‹ÁHƒa ÃÌÌÌ3ÀH‰H‰AH‰AH‹ÁÃÌÌÌH‰T$SVWHƒì I‹ğH‹ù®è»   ‹ÓèO5  H‰H‰GH€   H‰WH‹H‰HƒÀHƒëuğH!\$HHL$HH‰Gè.
  HƒÄ _^[ÃÌÌHƒ! H‹ÁHƒa ÃÌÌÌ3ÀH‰H‰AH‰AH‹ÁÃÌÌÌH‰T$SVWHƒì I‹ğH‹ù®è»   ‹ÓèÛ5  H‰H‰GH€   H‰WH‹H‰HƒÀHƒëuğH!\$HHL$HH‰GèÊ
  HƒÄ _^[ÃÌÌHƒ! H‹ÁHƒa ÃÌÌÌ3ÀH‰H‰AH‰AH‹ÁÃÌÌÌH‰T$SVWHƒì I‹ğH‹ù®è»   ‹Óè‹6  H‰H‰GH€   H‰WH‹H‰HƒÀHƒëuğH!\$HHL$HH‰Gèj  HƒÄ _^[ÃÌÌHƒ! H‹ÁHƒa ÃÌÌÌ3ÀH‰H‰AH‰AH‹ÁÃÌÌÌH‰T$SVWHƒì I‹ğH‹ù®è»   ‹ÓèO7  H‰H‰GH€   H‰WH‹H‰HƒÀHƒëuğH!\$HHL$HH‰Gèæ  HƒÄ _^[ÃÌÌH‹Êº    é¿J0 ÌÌÌH‹ÁÃHƒ! H‹ÁHƒa ÃÌÌÌ3ÀH‰H‰AH‰AH‹ÁÃÌÌÌH‰T$SVWHƒì I‹ğH‹ù®è»   ‹Óè{7  H‰H‰GH€   H‰WH‹H‰HƒÀHƒëuğH!\$HHL$HH‰GèZ  HƒÄ _^[ÃÌÌH‹Êº(   é'J0 ÌÌÌH‹ÁÃHƒ! H‹ÁHƒa ÃÌÌÌ3ÀH‰H‰AH‰AH‹ÁÃÌÌÌH‰T$SVWHƒì I‹ğH‹ù®è»   ‹Óè»7  H‰H‰GH€   H‰WH‹H‰HƒÀHƒëuğH!\$HHL$HH‰Gè®  HƒÄ _^[ÃÌÌH‹ÁÃHƒ! H‹ÁHƒa ÃÌÌÌH‹ºï¾­ŞH3ÂÃ3ÀH‰H‰AH‰AH‹ÁÃÌÌÌH…ÒtiSVWHƒì H‹ùI‹ğH¹ÿÿÿÿÿÿÿH‹ÚH;ÑwK®èH‹Ïè7  H‰H‰GHØH‰OH…ÛtH‹H‰HƒÀHƒëuğHƒd$@ HL$@H‰Gè  HƒÄ _^[Ãè(-  ÌÌÌÌH‹ÁÃHƒ! H‹ÁHƒa ÃÌÌÌH‹ÁÃI‹ H‰ÃÌH‹ÁÃH‹ÁÃI‹ H‰ÃÌH‹ÁÃI‹ H‰ÃÌH‹ÁÃI‹ H‰ÃÌH‹ÁÃI‹ H‰ÃÌH‹ÁÃI‹ H‰ÃÌH‹ÁÃH‹ÁÃI‹ H‰ÃÌH‹ÁÃH‹ÁÃI‹ H‰ÃÌH‹ÁÃI‹ H‰ÃÌ¸8   ÃÌÌ¸(   ÃÌÌIƒÈÿHIHÁàHºUUUUUUUH;ÊIGÀÃÌÌIƒÈÿH‹ÁHÁàHºÿÿÿÿÿÿÿH;ÊIGÀÃÌÌÌIƒÈÿHIHÁàHºªªªªªªª
H;ÊIGÀÃÌÌ@SHƒì H‹Ùè>øıÿºˆ  H‹ËèÙG0 H‹ÃHƒÄ [Ã@SHƒì H‹Q8H‹ÙHƒúr-H‹I HÿÂHú   rL‹AøHƒÂ'I+ÈHAøHƒøweI‹ÈèG0 Hƒc0 HÇC8   ÆC  H‹SHƒúr,H‹HÿÂHú   rL‹AøHƒÂ'I+ÈHAøHƒøwI‹ÈèIG0 Hƒc HÇC   Æ HƒÄ [ÃènN1 ÌÌ®è¹H   éßF0 ÌÌÌH‹ÁÃA‹ 9œÀÃÌÌÌH‹H9•ÀÃÌÌH‹H‰H‹ÂÃÌÌ®è¹(   é§F0 ÌÌÌH‹ÁÃHB ÃÌÌÌI‹ H9’ÀÃÌÌ3ÀH‰H‰AH‰AH‹ÁÃÌÌÌé   ÌÌÌL‹ÂL‹ÉH‹QH9Qtk3ÉH‰JH‰JA AAHJI‰HAˆI‰@H‰J0H‰J8A@ B AH0J0I‰H0AˆH I‰@8I‹@@H‰B@I‹@HH‰BHI‹AHHPI‰IÃé|]  L‹AL‹É3ÉI‰HI‰HAA JAHH‰Jˆ
H‰BI‰H0I‰H8B A@ J0AH0H‰J0ˆJ H‰B8H‹B@I‰@@H‹BHI‰@HI‹AHHPI‰IÃH‹ÁÃH‹H9•ÀÃÌÌH‹E3ÉH‹PD8JtH‹PëH;Bu*H‰H‹ÂH‹RD8JtêëL‹E8HuI‹ I‹ĞL‹ÀD8HtñH‰H‹ÁÃÌÌÌH‹H‰H‹ÂÃÌÌH‰H‹ÁÃÌH‹HƒÀÃ®è¹(   é÷D0 ÌÌÌH‹ÁÃH‹ÁÃHB ÃÌÌÌH‹H9•ÀÃÌÌH‹E3ÉH‹PD8JtH‹PëH;Bu*H‰H‹ÂH‹RD8JtêëL‹E8HuI‹ I‹ĞL‹ÀD8HtñH‰H‹ÁÃÌÌÌH‹H‰H‹ÂÃÌÌH‹HƒÀÃ®è¹    égD0 ÌÌÌH‹ÁÃH‹ÁÃA‹ 9œÀÃÌÌÌ3ÀH‰H‰AH‰AH‹ÁÃÌÌÌ3ÀH‰H‰AH‰AH‹ÁÃÌÌÌ3ÀH‰H‰AH‰AH‹ÁÃÌÌÌ@SHƒì H‹H…ÛtJH‹H…ÉtBH‹SH+ÑHƒâøHú   r®èL‹AøHƒÂ'I+ÈHAøHƒøwI‹Èè
D0 Hƒ# Hƒc Hƒc HƒÄ [Ãè1K1 ÌHAÃÌÌÌ@SHƒì H‹Ù®èº   èö*  H‰H‰CHƒè€H‰CHƒÄ [ÃÌM…ÀtI‹	H‰
HƒÂIƒèuğH‹ÂÃÌÌÌHƒ! H‹ÁHƒa ÃÌÌÌH‹Êº8   éƒC0 ÌÌÌ@SHƒì H‹Úè’rÿÿH‹ÃHƒÄ [ÃÌ3ÀH‰H‰AH‰AH‹ÁÃÌÌÌ@SHƒì H‹H…ÛtJH‹H…ÉtBH‹SH+ÑHƒâøHú   r®èL‹AøHƒÂ'I+ÈHAøHƒøwI‹Èè
C0 Hƒ# Hƒc Hƒc HƒÄ [Ãè1J1 ÌHAÃÌÌÌH‹ÁÃ@SHƒì H‹Ù®èº   èv*  H‰H‰CHƒè€H‰CHƒÄ [ÃÌM…ÀtI‹	H‰
HƒÂIƒèuğH‹ÂÃÌÌÌH‹H9”ÀÃÌÌH‹HƒÀÃHƒ! H‹ÁHƒa ÃÌÌÌH‹Êº(   ékB0 ÌÌÌHƒì(è;  H‹ÂHƒÄ(ÃÌÌÌH‹AH‰H‹ÂÃÌ3ÀH‰H‰AH‰AH‹ÁÃÌÌÌ@SHƒì H‹H…ÛtJH‹H…ÉtBH‹SH+ÑHƒâøHú   r®èL‹AøHƒÂ'I+ÈHAøHƒøwI‹ÈèêA0 Hƒ# Hƒc Hƒc HƒÄ [ÃèI1 ÌHAÃÌÌÌH‹ÁÃ@SHƒì H‹Ù®èº   èf*  H‰H‰CHƒè€H‰CHƒÄ [ÃÌM…ÀtI‹	H‰
HƒÂIƒèuğH‹ÂÃÌÌÌH‹H9”ÀÃÌÌH‹HƒÀÃHƒ! H‹ÁHƒa ÃÌÌÌH‹Êº(   éKA0 ÌÌÌHƒì(è÷  H‹ÂHƒÄ(ÃÌÌÌH‹AH‰H‹ÂÃÌ3ÀH‰H‰AH‰AH‹ÁÃÌÌÌ@SHƒì H‹H…ÛtJH‹H…ÉtBH‹SH+ÑHƒâøHú   r®èL‹AøHƒÂ'I+ÈHAøHƒøwI‹ÈèÊ@0 Hƒ# Hƒc Hƒc HƒÄ [ÃèñG1 ÌHAÃÌÌÌH‹ÁÃ@SHƒì H‹Ù®èº   èV*  H‰H‰CHƒè€H‰CHƒÄ [ÃÌM…ÀtI‹	H‰
HƒÂIƒèuğH‹ÂÃÌÌÌH‹H9”ÀÃÌÌH‹HƒÀÃHƒ! H‹ÁHƒa ÃÌÌÌH‹Êº(   é+@0 ÌÌÌ@SHƒì H‹Úè®  H‹ÃHƒÄ [ÃÌH‹AH‰H‹ÂÃÌ3ÀH‰H‰AH‰AH‹ÁÃÌÌÌ@SHƒì H‹H…ÛtJH‹H…ÉtBH‹SH+ÑHƒâøHú   r®èL‹AøHƒÂ'I+ÈHAøHƒøwI‹Èè¦?0 Hƒ# Hƒc Hƒc HƒÄ [ÃèÍF1 ÌHAÃÌÌÌH‹ÁÃ@SHƒì H‹Ù®èº   èf*  H‰H‰CHƒè€H‰CHƒÄ [ÃÌM…ÀtI‹	H‰
HƒÂIƒèuğH‹ÂÃÌÌÌH‹H9”ÀÃÌÌH‹HƒÀÃHƒ! H‹ÁHƒa ÃÌÌÌH‹Êº0   é?0 ÌÌÌ@SHƒì H‹ÚèÚ  H‹ÃHƒÄ [ÃÌH‹AH‰H‹ÂÃÌ3ÀH‰H‰AH‰AH‹ÁÃÌÌÌHƒì(H‰ÁU èÜ¨- ÌÌÌÌH‰\$H‰l$H‰t$WHƒì H‹ñI‹ÙH‹	I‹øH‹êH…Ét1H‹VH+ÑHƒâğHú   rL‹AøHƒÂ'I+ÈHAøHƒøw6I‹Èè_>0 HÁçHıHÁãHİH‰.H‹l$8H‰^H‹\$0H‰~H‹t$@HƒÄ _ÃèlE1 ÌÌÌÌL‹AH¸ÿÿÿÿÿÿÿL+IÁøI‹ÈHÑéH+ÁL;ÀwJH;ÂrH‹Ğ®èH‹ÂÃÌÌI;ĞtL+ÊóAHƒÂI;ĞuîÃÌëóAIƒÁHƒÂI;ĞuëI‹ÁÃÌM…ÀtHƒ" ƒb HƒÂIƒèuîH‹ÂÃÌH‹AH+HÁøÃH¸ÿÿÿÿÿÿÿÃÌHƒì(IƒÉÿL‹ÂIÁàH¸ÿÿÿÿÿÿÿH;ĞMGÁIø   r,®èIH'I;ÈIFÉè=0 H‹ÈH…Àt(H@'HƒààH‰HøHƒÄ(Ã3ÀM…Àt®èI‹Èèİ<0 HƒÄ(ÃèSD1 ÌÌÌH‹ÁÃ3ÀH‰H‰AH‰AH‹ÁÃÌÌÌHƒì(Hµ¿U è§- ÌÌÌÌH‰\$H‰l$H‰t$WHƒì H‹ÙI‹ñH‹	I‹èH‹úH…Ét1H‹SH+ÑHƒâøHú   rL‹AøHƒÂ'I+ÈHAøHƒøw0I‹Èè‹<0 HïH‰;H‹l$8H‰CH÷H‹t$@H‰CH‹\$0HƒÄ _ÃèC1 ÌÌL‹AH¸ÿÿÿÿÿÿÿL+IÁøI‹ÈHÑéH+ÁL;ÀwJH;ÂrH‹Ğ®èH‹ÂÃÌÌL+ÂI‹ÉéYi0 ÌH‰\$WHƒì I‹ØI‹ÉH+ÚI‹ùL‹Ãè:i0 H;H‹\$0HƒÄ _ÃÌÌÌH‰\$WHƒì I‹ØH‹úHÁã3ÒL‹ÃH‹ÏèW|0 H;H‹\$0HƒÄ _ÃH‹AH+HÁøÃH¸ÿÿÿÿÿÿÿÃÌHƒì(IƒÉÿL‹ÂIÁàH¸ÿÿÿÿÿÿÿH;ĞMGÁIø   r,®èIH'I;ÈIFÉè$;0 H‹ÈH…Àt(H@'HƒààH‰HøHƒÄ(Ã3ÀM…Àt®èI‹Èèù:0 HƒÄ(ÃèoB1 ÌÌÌH‹ÁÃ3ÀH‰H‰AH‰AH‹ÁÃÌÌÌH‹ÁÃHƒì(HÍ½U è ¥- ÌÌÌÌH‰\$H‰l$H‰t$WHƒì H‹ÙI‹ñH‹	I‹èH‹úH…ÉtLL‹SH¸%I’$I’$IL+ÑI÷êHÁúH‹ÂHÁè?HĞHkÒHú   rL‹AøHƒÂ'I+ÈHAøHƒøw6I‹Èèˆ:0 HkÅH‹l$8HÇH‰;H‰CHkÆH‹t$@HÇH‰CH‹\$0HƒÄ _Ãè•A1 ÌL‹AL‹ÊL+H¸%I’$I’$II÷èHÁúH‹ÂHÁè?HĞH¸$I’$I’$	H‹ÊHÑéH+ÁH;ĞwHI;ÁrL‹È®èI‹ÁÃI;Ğt(L+ÊAòJòAL‹BA‰DHƒÂI;ĞuÛÃÌÌë!AòJòAI‹JA‰IIƒÁHƒÂI;ĞuÚI‹ÁÃH¸$I’$I’$	ÃÌH‹QH¸%I’$I’$IH+H÷êHÁúH‹ÂHÁè?HÂÃÌHƒì(LkÂIƒÉÿH¸$I’$I’$	H;ĞMGÁIø   r,®èIH'I;ÈIFÉèÿ80 H‹ÈH…Àt(H@'HƒààH‰HøHƒÄ(Ã3ÀM…Àt®èI‹ÈèÔ80 HƒÄ(ÃèJ@1 ÌÌH‹ÁÃH‹E3ÉH‹PD8JtH‹PëH;Bu*H‰H‹ÂH‹RD8JtêëL‹E8HuI‹ I‹ĞL‹ÀD8HtñH‰H‹ÁÃÌÌÌH‹H9•ÀÃÌÌH‹H‰H‹ÂÃÌÌH‹HƒÀ Ã®è¹8   éG80 ÌÌÌHB ÃÌÌÌI‹ H9rw	A‹@9B|2ÀÃ°ÃÌÌÌL‹I‹ËM‹KA€y u>M‹M9Q rw
A‹@A9A(|I‹ÉM‹	ëM‹IA€y tÛI;ËtL;Q rw‹A(A9@}I‹ËH‰
H‹ÂÃÌÌÌ3ÀH‰H‰AH‰AH‹ÁÃÌÌÌ@SHƒì H‹H…ÛtJH‹H…ÉtBH‹SH+ÑHƒâøHú   r®èL‹AøHƒÂ'I+ÈHAøHƒøwI‹Èè¦70 Hƒ# Hƒc Hƒc HƒÄ [ÃèÍ>1 Ì@SHƒì H‹Ù®èº   èº#  H‰H‰CHƒè€H‰CHƒÄ [ÃÌM…ÀtI‹	H‰
HƒÂIƒèuğH‹ÂÃÌÌÌH‹HƒÀÃHƒ! H‹ÁHƒa ÃÌÌÌH‹Êº    é70 ÌÌÌ@SHƒì H‹Úèb  H‹ÃHƒÄ [ÃÌH‹AH‰H‹ÂÃÌ3ÀH‰H‰AH‰AH‹ÁÃÌÌÌ@SHƒì H‹H…ÛtJH‹H…ÉtBH‹SH+ÑHƒâøHú   r®èL‹AøHƒÂ'I+ÈHAøHƒøwI‹Èèš60 Hƒ# Hƒc Hƒc HƒÄ [ÃèÁ=1 Ì@SHƒì H‹Ù®èº   èr#  H‰H‰CHƒè€H‰CHƒÄ [ÃÌM…ÀtI‹	H‰
HƒÂIƒèuğH‹ÂÃÌÌÌH‹HƒÀÃHƒ! H‹ÁHƒa ÃÌÌÌH‹Êº(   é60 ÌÌÌ@SHƒì H‹Úèz  H‹ÃHƒÄ [ÃÌH‹AH‰H‹ÂÃÌH‹H9•ÀÃÌÌHƒH‹ÁÃH‹Ã3ÀH‰H‰AH‰AH‹ÁÃÌÌÌHƒì(H}¸U èĞŸ- ÌÌÌÌH‰\$H‰l$H‰t$WHƒì H‹ÙI‹ñH‹	I‹èH‹úH…Ét1H‹SH+ÑHƒâøHú   rL‹AøHƒÂ'I+ÈHAøHƒøw0I‹ÈèS50 HïH‰;H‹l$8H‰CH÷H‹t$@H‰CH‹\$0HƒÄ _Ãèf<1 ÌÌL‹AH¸ÿÿÿÿÿÿÿL+IÁøI‹ÈHÑéH+ÁL;ÀwJH;ÂrH‹Ğ®èH‹ÂÃÌÌL+ÂI‹Éé!b0 ÌH‰\$WHƒì I‹ØI‹ÉH+ÚI‹ùL‹Ãèb0 H;H‹\$0HƒÄ _ÃÌÌÌH‰\$WHƒì I‹ØH‹úHÁã3ÒL‹ÃH‹Ïèu0 H;H‹\$0HƒÄ _ÃH‹AH+HÁøÃH¸ÿÿÿÿÿÿÿÃÌH‹H‰AÃHƒì(IƒÉÿL‹ÂIÁàH¸ÿÿÿÿÿÿÿH;ĞMGÁIø   r,®èIH'I;ÈIFÉèä30 H‹ÈH…Àt(H@'HƒààH‰HøHƒÄ(Ã3ÀM…Àt®èI‹Èè¹30 HƒÄ(Ãè/;1 ÌÌÌH‹ÁÃH‹H9•ÀÃÌÌHƒH‹ÁÃH‹Ã3ÀH‰H‰AH‰AH‹ÁÃÌÌÌÂ  ÌH‰\$WHƒì I‹ØH‹úHÁã3ÒL‹ÃH‹Ïè't0 H;H‹\$0HƒÄ _ÃH‹AH+HÁøÃH‹H‰AÃL‹ÂH‹QH9QtI‹ H‰HƒAÃéO  ÌÌL‹ÂH‹QH9QtI‹ H‰H‹AHPH‰QÃéÛN  ÌÌÌH‹L‹AI‰ H‹AHPH‰QÃÌH‹ÁÃH‹H9•ÀÃÌÌHƒH‹ÁÃH‹Ã3ÀH‰H‰AH‰AH‹ÁÃÌÌÌHƒì(H¡µU èôœ- ÌÌÌÌH‰\$H‰l$H‰t$WHƒì H‹ÙI‹ñH‹	I‹èH‹úH…Ét1H‹SH+ÑHƒâøHú   rL‹AøHƒÂ'I+ÈHAøHƒøw0I‹Èèw20 HïH‰;H‹l$8H‰CH÷H‹t$@H‰CH‹\$0HƒÄ _ÃèŠ91 ÌÌL‹AH¸ÿÿÿÿÿÿÿL+IÁøI‹ÈHÑéH+ÁL;ÀwJH;ÂrH‹Ğ®èH‹ÂÃÌÌL+ÂI‹ÉéE_0 ÌH‰\$WHƒì I‹ØI‹ÉH+ÚI‹ùL‹Ãè&_0 H;H‹\$0HƒÄ _ÃÌÌÌH‰\$WHƒì I‹ØH‹úHÁã3ÒL‹ÃH‹ÏèCr0 H;H‹\$0HƒÄ _ÃH‹AH+HÁøÃH¸ÿÿÿÿÿÿÿÃÌH‹H‰AÃHƒì(IƒÉÿL‹ÂIÁàH¸ÿÿÿÿÿÿÿH;ĞMGÁIø   r,®èIH'I;ÈIFÉè10 H‹ÈH…Àt(H@'HƒààH‰HøHƒÄ(Ã3ÀM…Àt®èI‹Èèİ00 HƒÄ(ÃèS81 ÌÌÌH‹ÁÃ3ÀH‰H‰AH‰AH‹ÁÃÌÌÌ@SHƒì H‹H…ÛtJH‹H…ÉtBH‹SH+ÑHƒâøHú   r®èL‹AøHƒÂ'I+ÈHAøHƒøwI‹Èè®00 Hƒ# Hƒc Hƒc HƒÄ [ÃèÕ71 ÌHAÃÌÌÌH‹ÁÃ@SHƒì H‹Ù®èº   èR  H‰H‰CHƒè€H‰CHƒÄ [ÃÌM…ÀtI‹	H‰
HƒÂIƒèuğH‹ÂÃÌÌÌH‹H‰H‹ÂÃÌÌHƒ! H‹ÁHƒa ÃÌÌÌH‹Êº   é00 ÌÌÌ3ÀH‰H‰AH‰AH‹ÁÃÌÌÌ@SHƒì H‹H…ÛtJH‹H…ÉtBH‹SH+ÑHƒâøHú   r®èL‹AøHƒÂ'I+ÈHAøHƒøwI‹Èè¶/0 Hƒ# Hƒc Hƒc HƒÄ [Ãèİ61 ÌH‰\$WHƒì H‹ÙH‹úH¹ÿÿÿÿÿÿÿH;Ñw%®èH‹ËèÖ  H‰H‰CHøH‰CH‹\$@HƒÄ _Ãè‡  ÌÌÌM…ÀtI‹	H‰
HƒÂIƒèuğH‹ÂÃÌÌÌH‹H‰H‹ÂÃÌÌHƒ! H‹ÁHƒa ÃÌÌÌHƒì(H‹ÂK@HÁâHú   rH‹HøHƒÂ'H+ÁHƒÀøHƒøwH‹ÁH‹ÈHƒÄ(éÜ.0 è61 ÌÌÌ3ÀH‰H‰AH‰AH‹ÁÃÌÌÌHƒì(H}±U èĞ˜- ÌÌÌÌÌÌÌÌÌÌÌÌÌÌÌÌH‰\$H‰l$H‰t$WAVAWHƒì H‹I‹ñI‹èL‹úH‹ùH…ÛtSL‹qI;Şt3ÒH‹Ëè%|ıÿHƒÃ I;ŞuíH‹H‹WH+ÓHƒâàHú   rH‹KøHƒÂ'H+ÙHCøHƒøw=H‹ÙH‹Ëè!.0 H‹\$@HÁåIïHÁæI÷H‰oH‹l$HH‰wH‹t$PL‰?HƒÄ A_A^_Ãè*51 ÌÌL‹AH¸ÿÿÿÿÿÿÿL+IÁøI‹ÈHÑéH+ÁL;ÀwJH;ÂrH‹Ğ®èH‹ÂÃÌÌI;ĞtEI+ÑIIE3ÉL‰IøHBèL‰	D
èAèL
øIøL‰L
øHÇ
   DˆL
èHƒÁ HÁI;ÀuÅÃÌÌÌÌÌI;ĞtEM‹ÑHBL+Ò3ÒI‰TøI‰@èAHøAIH‰PøIƒÁ HÇ    ˆPèH@ HHèI;ÈuÇI‹ÁÃÌÌH¸ÿÿÿÿÿÿÿÃÌH‹AH‰H‹ÂÃÌH‹H‰H‹ÂÃÌÌ3ÀH‰H‰AH‰AH‹ÁÃÌÌÌHƒì(H•¯U èè–- ÌÌÌÌH‰\$H‰l$H‰t$WHƒì H‹ÙI‹ñH‹	I‹èH‹úH…Ét1H‹SH+ÑHƒâøHú   rL‹AøHƒÂ'I+ÈHAøHƒøw0I‹Èèk,0 HïH‰;H‹l$8H‰CH÷H‹t$@H‰CH‹\$0HƒÄ _Ãè~31 ÌÌL‹AH¸ÿÿÿÿÿÿÿL+IÁøI‹ÈHÑéH+ÁL;ÀwJH;ÂrH‹Ğ®èH‹ÂÃÌÌL+ÂI‹Éé9Y0 ÌH‰\$WHƒì I‹ØI‹ÉH+ÚI‹ùL‹ÃèY0 H;H‹\$0HƒÄ _ÃÌÌÌH‰\$WHƒì I‹ØH‹úHÁã3ÒL‹ÃH‹Ïè7l0 H;H‹\$0HƒÄ _ÃH‹AH+HÁøÃH¸ÿÿÿÿÿÿÿÃÌHƒì(IƒÉÿL‹ÂIÁàH¸ÿÿÿÿÿÿÿH;ĞMGÁIø   r,®èIH'I;ÈIFÉè+0 H‹ÈH…Àt(H@'HƒààH‰HøHƒÄ(Ã3ÀM…Àt®èI‹ÈèÙ*0 HƒÄ(ÃèO21 ÌÌÌH‹ÁÃÌÌÌÌÌÌÌÌHƒì(IƒÉÿL‹ÂIÁàH¸ÿÿÿÿÿÿÿH;ĞMGÁIø   r,®èIH'I;ÈIFÉè„*0 H‹ÈH…Àt(H@'HƒààH‰HøHƒÄ(Ã3ÀM…Àt®èI‹ÈèY*0 HƒÄ(ÃèÏ11 ÌÌÌH‰\$WHƒì IƒxM‹ÈI‹xH‹ÂrM‹HƒzH‹ZrH‹H;ûL‹ÃI‹ÑH‹ÈLBÇè{[0 …ÀuH;ßsƒÈÿë3ÀH;ß—ÀH‹\$0ÁèHƒÄ _ÃÌÌÌÌÌÌÌHƒì(IƒÉÿL‹ÂIÁàH¸ÿÿÿÿÿÿÿH;ĞMGÁIø   r,®èIH'I;ÈIFÉè¤)0 H‹ÈH…Àt(H@'HƒààH‰HøHƒÄ(Ã3ÀM…Àt®èI‹Èèy)0 HƒÄ(Ãèï01 ÌÌÌHƒì(Hi¬U è¼“- ÌÌÌÌH‰\$H‰l$H‰t$WHƒì H‹ÙI‹ñH‹	I‹èH‹úH…Ét1H‹SH+ÑHƒâøHú   rL‹AøHƒÂ'I+ÈHAøHƒøw0I‹Èè?)0 HïH‰;H‹l$8H‰CH÷H‹t$@H‰CH‹\$0HƒÄ _ÃèR01 ÌÌL‹AH¸ÿÿÿÿÿÿÿL+IÁøI‹ÈHÑéH+ÁL;ÀwJH;ÂrH‹Ğ®èH‹ÂÃÌÌL+ÂI‹ÉéV0 ÌH‰\$WHƒì I‹ØI‹ÉH+ÚI‹ùL‹ÃèîU0 H;H‹\$0HƒÄ _ÃÌÌÌH¸ÿÿÿÿÿÿÿÃÌHƒì(IƒÉÿL‹ÂIÁàH¸ÿÿÿÿÿÿÿH;ĞMGÁIø   r,®èIH'I;ÈIFÉè(0 H‹ÈH…Àt(H@'HƒààH‰HøHƒÄ(Ã3ÀM…Àt®èI‹Èèé'0 HƒÄ(Ãè_/1 ÌÌÌH‹ÁÃHƒì(HÕªU è(’- ÌÌÌÌH‰\$H‰l$H‰t$WHƒì H‹ÙI‹ñH‹	I‹èH‹úH…Ét1H‹SH+ÑHƒâüHú   rL‹AøHƒÂ'I+ÈHAøHƒøw0I‹Èè«'0 H¯H‰;H‹l$8H‰CH·H‹t$@H‰CH‹\$0HƒÄ _Ãè¾.1 ÌÌL‹AH¸ÿÿÿÿÿÿÿ?L+IÁøI‹ÈHÑéH+ÁL;ÀwJH;ÂrH‹Ğ®èH‹ÂÃÌÌL+ÂI‹ÉéyT0 ÌH‰\$WHƒì I‹ØI‹ÉH+ÚI‹ùL‹ÃèZT0 H;H‹\$0HƒÄ _ÃÌÌÌH¸ÿÿÿÿÿÿÿ?ÃÌH‹AH‰H‹ÂÃÌH‹H‰H‹ÂÃÌÌ@SHƒì HƒÈÿ3ÛHÿÀ8uøHƒyL‹ArH‹	L;ÀuèèW0 …Àu³ŠÃHƒÄ [ÃÌÌ@SHƒì HƒzH‹BrH‹HƒyL‹ArH‹	3ÛL;ÀuèªW0 …Àu³ŠÃHƒÄ [ÃH‹AÃÌÌÌIƒÉÿIÿÁC€< uö3ÒéÓ  ÌÌÌÌÌÌÌÌÌÌÌÌÌÌÌIƒxM‹HrM‹ é±  ÌHƒì(IƒÉÿL‹ÂIÁàH¸ÿÿÿÿÿÿÿ?H;ĞMGÁIø   r,®èIH'I;ÈIFÉè°%0 H‹ÈH…Àt(H@'HƒààH‰HøHƒÄ(Ã3ÀM…Àt®èI‹Èè…%0 HƒÄ(Ãèû,1 ÌÌÌH‹ÁÃH‹ÁÃH‹ÁÃH‹ÁÃH‹ÁÃH‹ÁÃH‹ÁÃH‹ÁÃH‹ÁÃH‹ÁÃH‹ÁÃH‹H9”ÀÃÌÌH‹ÂÃÂ  ÌH‹AH9A•ÀÃH‹ÁÃH‹ÁÃH‹ÁÃH‹H9”ÀÃÌÌH‰H‹ÁÃÌH‹€z uH‹H‹ÊH‹Ğ€x tñH‹ÁÃH‹ÂÃH‹ÁÃH‹ÁÃH‹ÁÃH‹H9”ÀÃÌÌH‹€z uH‹H‹ÊH‹Ğ€x tñH‹ÁÃH‰H‹ÁÃÌH¸ÿÿÿÿÿÿÿ?ÃÌH¸ÿÿÿÿÿÿÿÃÌHƒì(H•§U èè- ÌÌÌÌH‰\$WHƒì H‹ÚH‹ùèÓ  H‰H‰GHØH‹\$0H‰GHƒÄ _ÃÌH¸ÿÿÿÿÿÿÿÃÌHƒì(HE§U è˜- ÌÌÌÌH‰\$WHƒì H‹ÚH‹ùè  H‰H‰GHØH‹\$0H‰GHƒÄ _ÃÌH¸ÿÿÿÿÿÿÿÃÌH‹HƒÀÃH‹H‰H‹ÂÃÌÌH‰\$M‹McXH‹YL‹AMiÑÿÿ  MÓL#Q0MÒJ‹ÓN9ÓuI‹ÈëJ‹LÓH‹	H;Át+H‹HI;ÉruD9X}H‹ ëÒL;Éru	D;X}I‹ÀH‰ëL‰H‹\$H‹ÂÃHƒì(Hi¦U è¼- ÌÌÌÌH‰\$WHƒì H‹ÚH‹ùè;  H‰H‰GHØH‹\$0H‰GHƒÄ _ÃÌH¸ÿÿÿÿÿÿÿÃÌH‹HƒÀÃH‹H‰H‹ÂÃÌÌH‰\$M‹McXH‹YL‹AMiÑÿÿ  MÓL#Q0MÒJ‹ÓN9ÓuI‹ÈëJ‹LÓH‹	H;Át+H‹HI;ÉruD9X}H‹ ëÒL;Éru	D;X}I‹ÀH‰ëL‰H‹\$H‹ÂÃHƒì(H¥U èàŒ- ÌÌÌÌH‰\$WHƒì H‹ÚH‹ùèo  H‰H‰GHØH‹\$0H‰GHƒÄ _ÃÌH¸ÿÿÿÿÿÿÿÃÌH‹HƒÀÃH‹H‰H‹ÂÃÌÌH‰\$H‰t$H‰|$AVHƒì I‹0MpH‹úH‹ÙI‹ÖèVFÿÿL‹S0L‹[L‹KLiÆÿÿ  IÀL#ĞMÒK‹ÓO9ÓuI‹ÉëK‹LÓH‹	H;ÁtmH9pr+w.H‹HM‹L+ÁŠB:uHÿÁ„Òuñ3ÉëÉƒÉÁé„ÉtH‹ ë²H;pr)I‹L‹@L+ÁŠB:uHÿÁ„Òuñ3ÉëÉƒÉÁé„ÉtI‹ÁH‰ëL‰H‹\$0H‹ÇH‹|$@H‹t$8HƒÄ A^ÃÌHƒì(H=¤U è‹- ÌÌÌÌH‰\$WHƒì H‹ÚH‹ùèS  H‰H‰GHØH‹\$0H‰GHƒÄ _ÃÌH¸ÿÿÿÿÿÿÿÃÌH‹HƒÀÃH‹H‰H‹ÂÃÌÌH‰\$H‰t$H‰|$AVHƒì I‹0MpH‹úH‹ÙI‹ÖèEÿÿL‹S0L‹[L‹KLiÆÿÿ  IÀL#ĞMÒK‹ÓO9ÓuI‹ÉëK‹LÓH‹	H;ÁtmH9pr+w.H‹HM‹L+ÁŠB:uHÿÁ„Òuñ3ÉëÉƒÉÁé„ÉtH‹ ë²H;pr)I‹L‹@L+ÁŠB:uHÿÁ„Òuñ3ÉëÉƒÉÁé„ÉtI‹ÁH‰ëL‰H‹\$0H‹ÇH‹|$@H‹t$8HƒÄ A^ÃÌH¸ÿÿÿÿÿÿÿÃÌHAÃÌÌÌH‹ÁÃI;ĞtL+ÊóAHƒÂI;ĞuîÃÌH¸ÿÿÿÿÿÿÿÃÌHAÃÌÌÌH‹ÁÃL+ÂI‹ÉéM0 ÌH¸$I’$I’$	ÃÌHAÃÌÌÌH‹ÁÃI;Ğt(L+ÊAòJòAL‹BA‰DHƒÂI;ĞuÛÃÌÌH‹QH¸%I’$I’$IH+H÷êHÁúH‹ÂHÁè?HÂÃÌH‰H‹ÁÃÌH‹H9”ÀÃÌÌH‹HƒÀ ÃH‹ÁÃH‹ÁÃH‹ÂÃL‹	I‹I€y u&M‹L9Q rw	A‹@9A(|L‹ÉH‹	ëH‹I€y tİL‰
H‹ÂÃÌÌHƒì(HÅ¡U è‰- ÌÌÌÌH‰\$WHƒì H‹ÚH‹ùè#  H‰H‰GHØH‹\$0H‰GHƒÄ _ÃÌH¸ÿÿÿÿÿÿÿÃÌH‹H‰H‹ÂÃÌÌH‹ÄH‰XH‰pH‰xL‰p AWHƒì H‹úM‹øI‹ĞH‹Ùè–BÿÿL‹sH‹ğH#s0H‹KHöM‹öI9öuH‹ÁëI‹DöH‹ L;ÈtNM‹QI‹I‹ÒH‹ØI+ÚD¶D¶E+ÃuHÿÂE…ÛuêE…ÀyM‹	ë¸L+Ğ¶F¶A+ĞuHÿÀE…Àuë…ÒIIÉH‹\$0H‹ÇH‹t$8L‹t$HH‰H‹|$@HƒÄ A_ÃÌHƒì(H¡ U èô‡- ÌÌÌÌH‰\$WHƒì H‹ÚH‹ùèÃ
  H‰H‰GHØH‹\$0H‰GHƒÄ _ÃÌH¸ÿÿÿÿÿÿÿÃÌH‹H‰H‹ÂÃÌÌH‹ÄH‰XH‰pH‰xL‰p AWHƒì H‹úM‹øI‹ĞH‹ÙèrAÿÿL‹sH‹ğH#s0H‹KHöM‹öI9öuH‹ÁëI‹DöH‹ L;ÈtNM‹QI‹I‹ÒH‹ØI+ÚD¶D¶E+ÃuHÿÂE…ÛuêE…ÀyM‹	ë¸L+Ğ¶F¶A+ĞuHÿÀE…Àuë…ÒIIÉH‹\$0H‹ÇH‹t$8L‹t$HH‰H‹|$@HƒÄ A_ÃÌH‹H9”ÀÃÌÌHƒH‹ÁÃH‹ÃH¸ÿÿÿÿÿÿÿÃÌHAÃÌÌÌH‹ÁÃL+ÂI‹ÉéÅI0 ÌH‹H9”ÀÃÌÌHƒH‹ÁÃH‹ÃHAÃÌÌÌH‹AH9A•ÀÃH‹H9”ÀÃÌÌHƒH‹ÁÃH‹ÃH¸ÿÿÿÿÿÿÿÃÌHAÃÌÌÌH‹ÁÃL+ÂI‹Éé]I0 ÌHƒì(HÙU è,†- ÌÌÌÌH‰\$WHƒì H‹ÚH‹ùèÓ	  H‰H‰GHØH‹\$0H‰GHƒÄ _ÃÌH¸ÿÿÿÿÿÿÿÃÌHƒì(H‰U èÜ…- ÌÌÌÌH‰\$WHƒì H‹ÚH‹ùè
  H‰H‰GHØH‹\$0H‰GHƒÄ _ÃÌH¸ÿÿÿÿÿÿÿÃÌI‹ H9rw	A‹@9B|2ÀÃ°ÃÌÌÌH‰H‹ÁÃÌHAÃÌÌÌH‹ÁÃI;ĞtEI+ÑIIE3ÉL‰IøHBèL‰	D
èAèL
øIøL‰L
øHÇ
   DˆL
èHƒÁ HÁI;ÀuÅÃÌH‹AH+HÁøÃH¸ÿÿÿÿÿÿÿÃÌHAÃÌÌÌH‹ÁÃL+ÂI‹ÉéH0 ÌH¸ÿÿÿÿÿÿÿÃÌHAÃÌÌÌH‹ÁÃL+ÂI‹ÉéíG0 ÌH‹AH+HÁøÃHAÃÌÌÌH‹ÁÃL+ÂI‹ÉéÉG0 ÌH‹AH+HÁøÃH‹ÄH‰XH‰pH‰xL‰p AWHƒì0M‹ğI‹ñL‹AH‹ùL;Â‚»   H‹AI+À®èL;ÈwwHƒyKH‰ArH‹	L<KI;ÇvJL;ğwM;şw3ÛëI‹ßI+ŞëH‹ŞL+ÂKIÿÀI‹×è0G0 L‹ÃI‹ÖI‹Ïè"G0 L‹ÆJ3L+ÃJ;HÖèG0 H‹Çë3ÛH‰t$(L‹ÊL‰t$ DŠÃH‹Öè9  H‹\$@H‹t$HH‹|$PL‹t$XHƒÄ0A_Ãè]xÿÿÌH‹ÄH‰XH‰hH‰pH‰x AVHƒì H‹t$PM‹ğH‹ÚL‹ÆI‹ÖH‹ËI‹éè—F0 H‹T$XH<3H‹\$`H‹ÏL‹Ãè~F0 H+îI6HLEH‹\$0H‹l$8H‹t$@H‹|$HHƒÄ A^éPF0 H‹ÁÃH‹ÁÃHAÃÌÌÌHAÃÌÌÌH‹ÁÃH‹ÁÃH‹ÁÃH¸ÿÿÿÿÿÿÿÃÌH‹ÁÃHƒì(IƒÉÿL‹ÂIÁàH¸ÿÿÿÿÿÿÿH;ĞMGÁIø   r,®èIH'I;ÈIFÉè`0 H‹ÈH…Àt(H@'HƒààH‰HøHƒÄ(Ã3ÀM…Àt®èI‹Èè50 HƒÄ(Ãè«1 ÌÌÌH¸ÿÿÿÿÿÿÿÃÌH‹ÁÃHƒì(IƒÉÿL‹ÂIÁàH¸ÿÿÿÿÿÿÿH;ĞMGÁIø   r,®èIH'I;ÈIFÉèÜ0 H‹ÈH…Àt(H@'HƒààH‰HøHƒÄ(Ã3ÀM…Àt®èI‹Èè±0 HƒÄ(Ãè'1 ÌÌÌH‹H9•ÀÃÌÌH‹H‹H‹ÁH‰ÃÌÌÌH‹HƒÀÃH‰H‹ÁÃÌH‹ÁÃH‹ÁÃHcBHiÿÿ  HÂH#A0ÃÌL‹IMÀH‹AK9ÁuH‰ëK‹DÁH‹H‰
H‹ÂÃÌÌÌH‹AMÀJ‹ÀH‹ÂH‰
ÃÌÌL‰H‹ÂÃÌH¸ÿÿÿÿÿÿÿÃÌH‹ÁÃHƒì(IƒÉÿL‹ÂIÁàH¸ÿÿÿÿÿÿÿH;ĞMGÁIø   r,®èIH'I;ÈIFÉèÌ0 H‹ÈH…Àt(H@'HƒààH‰HøHƒÄ(Ã3ÀM…Àt®èI‹Èè¡0 HƒÄ(Ãè1 ÌÌÌH‹H9•ÀÃÌÌH‹H‹H‹ÁH‰ÃÌÌÌH‹HƒÀÃH‰H‹ÁÃÌH‹ÁÃH‹ÁÃHcBHiÿÿ  HÂH#A0ÃÌL‹IMÀH‹AK9ÁuH‰ëK‹DÁH‹H‰
H‹ÂÃÌÌÌH‹AMÀJ‹ÀH‹ÂH‰
ÃÌÌL‰H‹ÂÃÌH¸ÿÿÿÿÿÿÿÃÌH‹ÁÃHƒì(IƒÉÿL‹ÂIÁàH¸ÿÿÿÿÿÿÿH;ĞMGÁIø   r,®èIH'I;ÈIFÉè¼0 H‹ÈH…Àt(H@'HƒààH‰HøHƒÄ(Ã3ÀM…Àt®èI‹Èè‘0 HƒÄ(Ãè1 ÌÌÌH‹H9•ÀÃÌÌH‹H‹H‹ÁH‰ÃÌÌÌH‹HƒÀÃH‰H‹ÁÃÌH‹ÁÃH‹ÁÃH‰\$WHƒì H‹ÚH‹ùHƒÂè‹9ÿÿLiÿÿ  H‹\$0LÀH‹G0I#ÀHƒÄ _ÃÌÌÌL‹IMÀH‹AK9ÁuH‰ëK‹DÁH‹H‰
H‹ÂÃÌÌÌH‹AMÀJ‹ÀH‹ÂH‰
ÃÌÌL‰H‹ÂÃÌH¸ÿÿÿÿÿÿÿÃÌH‹ÁÃHƒì(IƒÉÿL‹ÂIÁàH¸ÿÿÿÿÿÿÿH;ĞMGÁIø   r,®èIH'I;ÈIFÉèˆ0 H‹ÈH…Àt(H@'HƒààH‰HøHƒÄ(Ã3ÀM…Àt®èI‹Èè]0 HƒÄ(ÃèÓ1 ÌÌÌH‹H9•ÀÃÌÌH‹H‹H‹ÁH‰ÃÌÌÌH‹HƒÀÃH‰H‹ÁÃÌH‹ÁÃH‹ÁÃH‰\$WHƒì H‹ÚH‹ùHƒÂèW8ÿÿLiÿÿ  H‹\$0LÀH‹G0I#ÀHƒÄ _ÃÌÌÌL‹IMÀH‹AK9ÁuH‰ëK‹DÁH‹H‰
H‹ÂÃÌÌÌH‹AMÀJ‹ÀH‹ÂH‰
ÃÌÌL‰H‹ÂÃÌH‹ÁÃH‹ÁÃH‹ÁÃH‹ÁÃH‹ÁÃH¸ÿÿÿÿÿÿÿÃÌH‹ÁÃHƒì(IƒÉÿL‹ÂIÁàH¸ÿÿÿÿÿÿÿH;ĞMGÁIø   r,®èIH'I;ÈIFÉè@0 H‹ÈH…Àt(H@'HƒààH‰HøHƒÄ(Ã3ÀM…Àt®èI‹Èè0 HƒÄ(Ãè‹1 ÌÌÌH‹ÁÃL‹IMÀH‹AK9ÁuH‰ëK‹DÁH‹H‰
H‹ÂÃÌÌÌH‹AMÀJ‹ÀH‹ÂH‰
ÃÌÌH¸ÿÿÿÿÿÿÿÃÌH‹ÁÃHƒì(IƒÉÿL‹ÂIÁàH¸ÿÿÿÿÿÿÿH;ĞMGÁIø   r,®èIH'I;ÈIFÉè|0 H‹ÈH…Àt(H@'HƒààH‰HøHƒÄ(Ã3ÀM…Àt®èI‹ÈèQ0 HƒÄ(ÃèÇ1 ÌÌÌH‹ÁÃL‹IMÀH‹AK9ÁuH‰ëK‹DÁH‹H‰
H‹ÂÃÌÌÌH‹AMÀJ‹ÀH‹ÂH‰
ÃÌÌH‹ÁÃÂ  ÌÂ  ÌH‹ÁÃÂ  ÌH¸ÿÿÿÿÿÿÿÃÌH‹ÁÃHƒì(IƒÉÿL‹ÂIÁàH¸ÿÿÿÿÿÿÿH;ĞMGÁIø   r,®èIH'I;ÈIFÉè¤0 H‹ÈH…Àt(H@'HƒààH‰HøHƒÄ(Ã3ÀM…Àt®èI‹Èèy0 HƒÄ(Ãèï1 ÌÌÌH¸ÿÿÿÿÿÿÿÃÌH‹ÁÃHƒì(IƒÉÿL‹ÂIÁàH¸ÿÿÿÿÿÿÿH;ĞMGÁIø   r,®èIH'I;ÈIFÉè 0 H‹ÈH…Àt(H@'HƒààH‰HøHƒÄ(Ã3ÀM…Àt®èI‹Èèõ0 HƒÄ(Ãèk1 ÌÌÌI‹ H9ru	A‹@9B|2ÀÃ°ÃÌÌÌI‹ H9ru	A‹@9B|2ÀÃ°ÃÌÌÌH‹ÁÃH‹ÁÃH‹ÁÃH‹ÁÃH‹ÁÃH‹ÁÃH‹H9”ÀÃÌÌL‰H‹ÂÃÌH‹AHƒÀHÁâHÂÃHÁâHQH‹ÂÃH‹AH‰H‹ÂÃÌH‹ÁÃH‹ÁÃH‹H9”ÀÃÌÌL‰H‹ÂÃÌH‹AHƒÀHÁâHÂÃHÁâHQH‹ÂÃH‹AH‰H‹ÂÃÌH‹ÁÃH‹ÁÃH‹H9”ÀÃÌÌL‰H‹ÂÃÌH‹AHƒÀHÁâHÂÃHÁâHQH‹ÂÃH‹AH‰H‹ÂÃÌH‹ÁÃH‹ÁÃH‹H9”ÀÃÌÌL‰H‹ÂÃÌH‹AHƒÀHÁâHÂÃHÁâHQH‹ÂÃH‹AH‰H‹ÂÃÌH‹ÁÃH‹AHƒÀHÁâHÂÃHÁâHQH‹ÂÃH‹AH‰H‹ÂÃÌH‹ÁÃH‹AHƒÀHÁâHÂÃHÁâHQH‹ÂÃH‹AH‰H‹ÂÃÌH‹ÁÃH‹ÁÃHi
ÿÿ  HcBHÁÃÌHi
ÿÿ  HcBHÁÃÌH‹ÁÃH‹HĞÃL‰H‹ÂÃÌH‹H‰H‹ÂÃÌÌH‹HĞÃL‰H‹ÂÃÌH‹H‰H‹ÂÃÌÌH‹HĞÃL‰H‹ÂÃÌH‹H‰H‹ÂÃÌÌH‹HĞÃL‰H‹ÂÃÌH‹H‰H‹ÂÃÌÌH‹HĞÃH‹H‰H‹ÂÃÌÌH‹HĞÃH‹H‰H‹ÂÃÌÌH‹ÁÃH‰H‹ÁÃÌH‹ÁÃH‰H‹ÁÃÌH‹ÁÃH‰H‹ÁÃÌH‹ÁÃH‰H‹ÁÃÌH‹ÁÃH‹ÁÃH‹ÁÃH‹ÁÃH‹ÁÃH‹ÁÃH‹ÁÃH‹ÁÃH‹ÁÃH‹ÁÃH‹ÁÃH‹ÁÃH‹ÁÃH‹ÁÃH‰\$WHƒì D‹AH‹ÙD;Â}ZH‹9EÀD;Â¸   ‹ÈDLÂD;ÀAOÈ‰KHcÉH÷áHÇÁÿÿÿÿH@ÁH‹ÈèŸ0 H‰H…ÿtLcCH‹×IÁàH‹Èè$;0 H‹Ïè\0 H‹\$0HƒÄ _ÃÌH‹ÃHcQH‹HÃH‰\$H‹M‹ØL‹ÓH‹KL‹É€y uBM‹ M9A r.w
A‹CA9A(|"A€z tM;A r
A‹A(A9C}M‹ÑI‹ÙM‹	ëM‹IA€y tÁA€z uI‹
€y u&M‹L;A rw	‹A(A9C|H‹IëL‹ÑH‹	€y tİH‰H‹ÂH‹\$L‰RÃÌHƒìHÇ$şÿÿÿHcÒH‹H‹ĞHƒÄÃÌ@SHƒì H‹ÙHcI;K}H‹QH‹È‰Së(‹S9Su
ÿÂH‹Ëè™YıÿèPZıÿHcSÿCH‹H‰ÑÿCHƒÄ [ÃÌHƒìHÇ$şÿÿÿHcÒH‹H‹ĞHƒÄÃÌ@SHƒì0HÇD$ şÿÿÿH‹ÙHcI;K}H‹H‹ÈQ‰Së;‹S9Su
ÿÂH‹Ëè$Yıÿ¹¸   è0 H‰D$@H‹Èè= ÿCHcSH‹H‰ÑÿCHƒÄ0[ÃÌHƒìHÇ$şÿÿÿHcÒH‹H‹ĞHƒÄÃÌ@SHƒì0HÇD$ şÿÿÿH‹ÙHcI;K}H‹H‹ÈQ‰Së;‹S9Su
ÿÂH‹ËèœXıÿ¹@   è†0 H‰D$@H‹ÈèµH ÿCHcSH‹H‰ÑÿCHƒÄ0[ÃÌHƒìHÇ$şÿÿÿHcÒH‹H‹ĞHƒÄÃÌ@SHƒì0HÇD$ şÿÿÿH‹ÙHcI;K}H‹H‹ÈQ‰Së;‹S9Su
ÿÂH‹ËèXıÿ¹@   èş
0 H‰D$@H‹Èè=_ ÿCHcSH‹H‰ÑÿCHƒÄ0[ÃÌHƒìHÇ$şÿÿÿHcÒH‹H‹ĞHƒÄÃÌ@SHƒì0HÇD$ şÿÿÿH‹ÙHcI;K}H‹H‹ÈQ‰Së;‹S9Su
ÿÂH‹ËèŒWıÿ¹P   èv
0 H‰D$@H‹Èèµ, ÿCHcSH‹H‰ÑÿCHƒÄ0[ÃÌHƒìHÇ$şÿÿÿHcÒH‹H‹ĞHƒÄÃÌ@SHƒì H‹ÙHcI;K}H‹QH‹È‰SëR‹S9Su
ÿÂH‹ËèWıÿ¹    è÷	0 H‹ĞH‰D$0H(€U H‰3ÀH‰BH‰B‰B‰BHcKH‹ÿCH‰ÈH‹ÂÿCHƒÄ [ÃÌÌÌHƒìHÇ$şÿÿÿHcÒH‹H‹ĞHƒÄÃÌ@SHƒì0HÇD$ şÿÿÿH‹ÙHcI;K}H‹H‹ÈQ‰Së;‹S9Su
ÿÂH‹ËèlVıÿ¹    èV	0 H‰D$@H‹Èè¥> ÿCHcSH‹H‰ÑÿCHƒÄ0[ÃÌHƒìHÇ$şÿÿÿHcÒH‹H‹ĞHƒÄÃÌ@SHƒì0HÇD$ şÿÿÿH‹ÙHcI;K}H‹H‹ÈQ‰Së;‹S9Su
ÿÂH‹ËèäUıÿ¹0   èÎ0 H‰D$@H‹ÈèR ÿCHcSH‹H‰ÑÿCHƒÄ0[ÃÌHƒìHÇ$şÿÿÿHcÒH‹H‹ĞHƒÄÃÌ@SHƒì0HÇD$ şÿÿÿH‹ÙHcI;K}H‹H‹ÈQ‰Së;‹S9Su
ÿÂH‹Ëè\Uıÿ¹8   èF0 H‰D$@H‹Èè•h ÿCHcSH‹H‰ÑÿCHƒÄ0[ÃÌHƒìHÇ$şÿÿÿHcÒH‹H‹ĞHƒÄÃÌHƒìHÇ$şÿÿÿHcÒH‹H‹ĞHƒÄÃÌH‹ÁÃH‹ÁÃH‹ÁÃH‹ÁÃH‹H‰A‹ ‰AH‹ÁÃH‹ÁÃH‹H‰A‹ ‰AH‹ÁÃH‹H‰A‹ ‰AH‹ÁÃH‹H‰H‹ÁA( óAÃÌHƒì8DŠL$HL‹ÂHT$ è¾Œ  ŠD$(HƒÄ8ÃÌH‹ÁóA(óIÃHƒì8DŠL$HL‹ÂHT$ è  ŠD$(HƒÄ8ÃÌH‹H‰I‹ H‰AH‹ÁÃÌÌÌHƒì8DŠL$HL‹ÂHT$ èª  ŠD$(HƒÄ8ÃÌóI‹ H‰AH‹ÁÃÌÌHƒì8DŠL$HL‹ÂHT$ è‘  ŠD$(HƒÄ8ÃÌH‹ÁÃóI‹ H‰AH‹ÁÃÌÌHƒì8DŠL$HL‹ÂHT$ è’’  ŠD$(HƒÄ8ÃÌH‹ÁÃóI‹ H‰AH‹ÁÃÌÌHƒì8DŠL$HL‹ÂHT$ èÂ“  ŠD$(HƒÄ8ÃÌHƒìHŠD$`L‹ÊHT$0ˆD$ è÷l  ŠD$8HƒÄHÃÌÌH;Ê„Õ   UVWHƒìPHÇD$ şÿÿÿH‰\$xH‹Cöa H3ÄH‰D$HI‹éH‹òH‹ùH‹ÙH;ßtA¸   HU H‹Íèpıÿ‹HL$(èåª HT$(Hƒ|$@HCT$(L‹D$8H‹ÍèrpıÿH‹T$@Hƒúr.HÿÂH‹L$(H‹ÁHú   rHƒÂ'H‹IøH+ÁHƒÀøHƒøw,èÈ0 HƒÃH;Ş…tÿÿÿH‹L$HH3ÌèÎ0 H‹\$xHƒÄP_^]ÃèÜ1 ÌÌÌÌH‹ÁÃH‹ÁÃH‹H‰I‹ H‰AH‹ÁÃÌÌÌL‹ÜHƒìXIÇCÈşÿÿÿH‹Hƒøt)H=kU I‰CĞHÂıÿI‰CØÆD$8 M‰CèISĞè„xıÿHƒÄXÃÌÌH;Ê„ä   H‹ÄWHƒìPHÇ@ÈşÿÿÿH‰XH‰hH‰pH‹ğôa H3ÄH‰D$HI‹éH‹òH‹ùH‹ÙH;ßtA¸   HJU H‹ÍèJoıÿ‹HL$(è’© HT$(Hƒ|$@HCT$(L‹D$8H‹ÍèoıÿH‹T$@Hƒúr.HÿÂH‹L$(H‹ÁHú   rHƒÂ'H‹IøH+ÁHƒÀøHƒøw4èu0 HƒÃH;Ş…tÿÿÿH‹L$HH3Ìè{0 H‹\$`H‹l$hH‹t$pHƒÄP_Ãè1 ÌH‹ÄDˆ@H‰HVWAUAVAWHƒì@HÇ@ĞşÿÿÿH‰XM‹ñH‹úH‹H‰D$0L‹èH‹X@¶€{ …Ö   L‹ëHC E„ÀtSI‹ÖIƒ~rI‹L‹xHƒxrH‹ M‹ÇM9~MBFH‹Èèğ40 ‹ğ…ÀuM;~sƒÎÿë
3öM;~@—ÆÁî@€öëML‹xHƒxrH‹ I‹vI‹ÎIƒ~rI‹L‹ÆL;şMBÇH‹Ğè›40 …ÀuI;÷sƒÈÿë3ÀI;÷—ÀÁè@Šğ@„ötH‹ëH‹[€{ DŠ„$€   „4ÿÿÿH‹D$0H‹L$pI‹İH‰\$0@„ötFL;(u2Š„$   ˆD$(L‰t$ M‹ÍA°HT$pè¿0  H‹ H‰ÆGH‹Çéœ   HL$0è¯.  H‹\$0HK I‹ÖIƒ~rI‹L‹yHƒyrH‹	M‹ÇM9~MBFèÒ30 …ÀuM;~sƒÈÿë	3ÀMcode>. Revision: `d846103b491c082ebf3f7928e5d8de12f7f1c343`.
- `source`: [Data firmware prefix shared by the VFS reader and staging tool; firmware/bluetooth/manifest.json pins both WCN7850 firmware inputs.](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/package/BluetoothFirmware.h)
- `host`: [ASan/UBSan register models pass exact rate ratios, DFS handoff, native DMA page translation, ASID conflicts, bounded timeouts and preserved storage/touch routes.](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/scripts/check-bluetooth-platform.py)
  Command: <code>python3 scripts/check-bluetooth-platform.py</code>. Revision: `d846103b491c082ebf3f7928e5d8de12f7f1c343`.
- `host`: [Production GIC/GCC code passes ASan/UBSan for shared level IRQs, edge/exclusive checks, direct dispatch, masking, concurrent registration and shared clock lifetime.](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/scripts/check-bluetooth-shared.py)
  Command: <code>python3 scripts/check-bluetooth-shared.py</code>. Revision: `d846103b491c082ebf3f7928e5d8de12f7f1c343`.
- `host`: [The QcaBluetooth native adapter passes 144 AArch64 instruction cases at two ASLR slides and 58 ASan/UBSan HCI/policy cases. The arm64e library builds and passes signature verification. PAC operations are modeled without device keys; runtime installation and device checks are pending.](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/reports/ipados27-bluetooth-native.md)
  Command: <code>cd drivers/QcaBluetooth &amp;&amp; out/native-venv/bin/python tools/test-native.py ORIGINAL_BLUETOOTHD &amp;&amp; python3 tools/test-type0.py ORIGINAL_BLUETOOTHD</code>. Revision: `97f48bf20bd47f233681668d50e5f5638e72384b`.
- `host`: [The combined runtime verifies 45 files, three signed arm64e Bluetooth binaries, 716 launchd jobs, preserved native entitlements, 12 unchanged input trust modules and the original Data seed. Host libxpc accepts the cache. Bluetooth UART properties encode as little-endian values; platform sources and the executable/library mount patch compile for the target. Protocol simulation covers the Linux address conversion. Device execution and a complete image rebuild are pending.](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/reports/ipados27-bluetooth-native.md)
  Command: <code>python3 scripts/check-bluetooth-runtime.py --runtime RUNTIME --os-root ORIGINAL_OS --seed-record ORIGINAL_RUNTIME_INPUTS</code>. Revision: `1258c87da0cdbb0a25f59b030cd48997c2793548`.
- `host`: [The complete kernel and fileset link; the 176 MiB FAT payload and temporary boot image build. Actual payload extraction verifies nine Bluetooth exports, six packed files, runtime/trust hashes, H4/3.2 Mbaud ADT, preserved Data seed and no automatic reset. Device operation is pending.](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/reports/ipados27-bluetooth-native.md)
  Command: <code>python3 drivers/QcaBluetooth/out/recovery-image/resume.py; python3 drivers/QcaBluetooth/out/recovery-image/verify-payload.py</code>. Revision: `b2c0146caafe7d23d57479ed401c7f4790e6c154`.
- `device`: [Device log untagged-55f92f8343 records successful cache and Bluetooth overlays, an AMFI cache-hash query, PID 1 No service cache and Bluetooth DMA allocation ENOSPC before UART startup. The log writer reports zero write errors; device Bluetooth operation is not verified.](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/reports/ipados27-bluetooth-startup.md)
  Command: <code>fastboot boot UniXNU/out/sheng/inputs/sheng-linux-log.img; python3 UniXNU-sheng/scripts/read-sheng-log.py --wait 50 --out CAPTURE</code>. Revision: `8f2af527c7204b07535b9e015a53c05d8029c0ee`.
- `device`: [AirPods Pro pair, reconnect after reboot and play A2DP at normal volume and quality; noise control and battery work; one bluetoothd process for the whole run with no panic and no UART errors. The images predate the kern.qbt\_\* rename and the board and driver were local checkouts.](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/scripts/read-sheng-log.py)
  Command: <code>fastboot boot boot.img (bluetooth=1 log-bluetooth=2); pair and play AirPods Pro; python3 scripts/read-sheng-log.py --wait 240</code>. Revision: `cc895db196751e155831d58e23a6e33984360367`.

## usb {#usb}

`device-verified`

Components: `QcomDwc3`.

### Hardware and dependencies

- AppleUSBXDCI, AppleUSBXHCI, IOUSBDeviceFamily, IOUSBHostFamily and AppleUSBDeviceMux from the 24A446 kernelcache.
- Linux reference https://github.com/ianchb/sm8550-mainline for the SoC sequences and sm8550-xiaomi-sheng.dts for the board.

### Configuration

- drivers/QcomDwc3 is a submodule of https://github.com/UniXNU/QcomDwc3.
- usb=1 runs the driver; 2 adds register sampling; 3 also takes the controller off the bus and back once.
- usb-host=&lt;s&gt; forces host mode after a delay; usb-back=&lt;s&gt; then returns to the cable's role.
- aks-sls=3 reports no passcode.
- board.toml adds the USB device and host stacks to the prelink roots for iPadOS 27 and leaves out AppleOnboardSerial and AppleSMC.
- chip\_id 0x8142 comes from board.toml; board-id 0xc and security-domain 1 come from the OS profile.
- The provider's configuration-string is standardMuxOnly.

### Procedure

- Generate the class layouts again after the kernelcache changes.
- Boot and connect to a Mac: the device lists as 05ac:12ab and lockdownd answers QueryType.
- Unlock the tablet and tap Trust: the Mac reports the device as paired and starts a lockdown session.

### Development findings

- With log-power=1 the boot log has a \[pmic rtc\] row: the PMK8550 real-time clock's control register and seconds counter, read only. The system has no real-time clock service yet; the calendar starts in 1970 until the network time arrives.
- The macOS 27.3 override of board.toml keeps the Bluetooth runtime tool with target macos27 and adds bluetooth=1 to the kernel arguments \(864 bytes\); the iPadOS settings are unchanged.
- ucsi-delay=&lt;seconds&gt; in ShengBattery.cpp holds the first UCSI command \(PPM\_RESET\) back after the channel comes up; it is a diagnosis of the missing USB input under this kernel and defaults to no delay.
- The \[kernel cpu\] rows that boot-ui-trace=1 adds to the boot log in BootLog.c do not change the \[usb\] rows or the USB stacks.
- keyboard=1 in board.toml and the keyboard cover in LegacyDisplayProbe.cpp, BootLog.c and the iPadOS 27 board build start after the USB probe and do not change the USB stacks.
- The boot log's \[usb\] rows travel in the text slot, which UFS log version 5 writes only up to its last used block.
- payload.runtime.appsync and appsync=1 in board.toml do not change the USB stacks; unsigned apps install over USB through installation\_proxy and the AppSync installation hook.
- AppleUSBXDCI programs the DWC3 itself; a subclass supplies the register window at base + 0xc000, one interrupter, power and PHYs. AppleUSBXDCI has no personality, so it needs an explicit kext load before the subclass registers.
- The driver does no cache maintenance. Stream 0x40 needs a stage 1 identity context with write-back inner shareable blocks; through the shared bypass bank the CPU reads stale event words.
- The eUSB2 reference is 38.4 MHz \(xo\_board 76.8 MHz, RPMH\_CXO\_CLK divides by 2\). With the 19.2 MHz table chirp passes and high-speed data fails.
- Slot 179 of the class keeps the family's configuration list when true, which leaves bNumConfigurations 0; it must stay false without an IOPort transport object.
- lockdownd starts on the IOResources property AppleUSBCableType=USBHost, one of its launch events; configd's USBDeviceConfiguration plug-in then sets the description and the family goes on the bus.
- UCSI reports the cable partner and selects the role. Until it answers, the charger's online value stands in for a host.
- In host mode the family's desired power is 0 once ports are idle, so the xHCI subclass answers on. The device stack answers 0 while the host role owns the core.
- A Mac looks up chip-id, board-id and security-domain in MobileDevice's device map. A pair that is missing makes it ask for a software update.
- SpringBoard accepts a CFUserNotification from a process on the system partition: it compares statfs f\_fsid of the executable with /System. The SystemOS union layer has its own number, so native-union-statfs-fsid reports the root volume's number for that layer.
- lockdownd completes Trust directly only in lock state 3. Any other state asks for a passcode.
- The BootLog.c DIO row does not change the USB stacks.

### Completion criteria

- A Mac enumerates the device, usbmuxd lists it and lockdownd answers, at 10 Gbps on a USB 3 cable and 480 Mbps on a USB 2 cable.
- A physical reconnect re-enumerates.
- Trust appears on the panel, the Mac pairs and starts a session, and lockdownd starts installation\_proxy, afc, atc and diagnostics\_relay.

### Current limits

- Sustained transfers and app installation have not run.
- One cable orientation has run on USB 3.
- Host mode runs Apple's xHCI stack and completes commands; enumerating a peripheral is not verified.
- MobileDeviceMinimumVersion has no answer; a Mac treats that as no update needed.
- fairplayd.A2 and adid stay disabled: with both enabled, SpringBoard does not finish starting.

### Next action

- Run a sustained transfer and an app installation.
- Test the reverse cable orientation on USB 3.
- Verify peripheral enumeration in host mode.

### Evidence

- `device`: [05ac:12ab at Device Speed 4 with a USB 3 cable; Trust accepted on the panel; a Mac reported Device Paired, then AMDeviceValidatePairing and AMDeviceStartSession succeeded.](https://github.com/UniXNU/QcomDwc3/blob/e4efe95c903a737e0f5955e5b50a8fb4d2a7d718/README.md)
  Command: <code>fastboot boot boot.img</code>. Revision: `1edc1ca7fc87defa8b2231254667ad4085320706`.

## Network {#network}

`implemented`

Components: `Ath12kWifi`.

### Hardware and dependencies

- WCN7850 PCIe endpoint, MSI routing, DMA callbacks and hash-pinned amss.bin, m3.bin and board-2.bin.

### Configuration

- wifi=5 selects the mainline cfg80211/mac80211/ath12k runtime; wpa\_supplicant 2.12 owns userspace authentication.
- WifiProbe supplies power/PCIe/MSI and the 128 MiB DMA window; WifiNet exposes en0/Apple80211. The DTS exports /arm-io/wlan for wifid.
- The signed service runs at /usr/libexec/unixnu-wpa\_supplicant. package/WifiFirmware.h defines the shared loader/packer directory /private/var/ngpu/firmware/ath12k/WCN7850/hw2.0/.

### Procedure

- Run host checks affected by source changes, build the kernel/payload/boot image and verify packed inputs.
- Check scanning, association, DHCP, traffic, cancellation and signal display on the device; measure throughput, jitter and heat.

### Development findings

- With log-power=1 the boot log has a \[pmic rtc\] row: the PMK8550 real-time clock's control register and seconds counter, read only. The system has no real-time clock service yet; the calendar starts in 1970 until the network time arrives.
- WifiProbe.cpp also hosts the read-only charger PMIC survey for the power log \(sheng\_charger\_pmic\_sample\); the WiFi power sequence is unchanged.
- On macOS 27.3 \(26C5035r\) the module's frames travel over en0, an IOEthernetController of the original IONetworkingFamily; the supplicant is built for macOS and its job is a plist in /Library/LaunchDaemons. Association, DHCP and traffic are verified on the device.
- The supplicant job runs with -q -s and no StandardOutPath: warnings and errors go to syslog and logd's bounded store, and no Wi-Fi log file grows on Data. The Ath12kWifi pin builds the supplicant with CONFIG\_DEBUG\_SYSLOG.
- Device verification covers Wi-Fi toggling, SSID scanning, WPA2 association, DHCP, traffic and join-result delivery.
- Accepted joins complete after port authorization, cancel once and time out after 30 seconds. Association and cached peer RSSI supply signal updates.
- TX/RX use direct copies, shared DMA storage, bounded reuse and batching; mac80211 supplies aggregation, reordering, FQ and AQL.
- Data firmware reads wait for addon installation. Packaging validates file hashes, service/cache signatures, stock jobs, trust modules and the preserved Data seed.
- The shared runtime cache retains the native Wi-Fi jobs and adds the supplicant alongside the Bluetooth service configuration; the original Data seed and existing trust modules are preserved.

### Completion criteria

- Scanning, association, address configuration and sustained bidirectional traffic pass with the selected firmware.

### Current limits

- Current-image device checks pending: cancellation/timeout completion, runtime signal display, Data firmware startup, throughput, jitter and heat.

### Next action

- Complete the pending device checks and tune packet processing, scheduling and power from the measured results.

### Evidence

- `host`: [The signed supplicant links openlog and vsyslog, and the staged job runs it with -q -s and no StandardOutPath or StandardErrorPath. Ath12kWifi tools/test-supplicant.py passes with the syslog build.](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/scripts/build-wifi-userspace.py)
  Command: <code>python3 scripts/build-wifi-userspace.py OUT ios27</code>. Revision: `9938cf3015072035fc0e27eed76c6b474ff26846`.
- `host`: [ASan/UBSan fixtures pass with simulated radio operations; the lifecycle releases 287 tracked allocations. Production audit: 125 objects, 13 XNU imports, zero missing imports and zero duplicate definitions. Kernel, payload and packed-image checks pass.](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/reports/ipados27-wifi-mainline-migration.md)
  Command: <code>python3 scripts/check-wifi-association.py</code>. Revision: `fa9af675a5c56e27e1aaf0693c77939a4641a3ef`.
- `device`: [Wi-Fi toggling, SSID scanning, WPA2 association, DHCP, traffic and join-result delivery are verified. The current image has been accepted for temporary boot.](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/reports/ipados27-wifi-association.md)
  Command: <code>fastboot boot build/wifi-mainline/fix9/boot.img</code>. Revision: `fa9af675a5c56e27e1aaf0693c77939a4641a3ef`.
- `source`: [The launchd cache fixture checks that the Wi-Fi job and other stock jobs retain their settings when the icon service environment is applied.](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/scripts/check-wifi-launchd.py)

## Audio {#audio}

`implemented`

### Hardware and dependencies

- ADSP firmware from modem\_a, SMEM, SMP2P, GLINK, the GPR channel adsp\_apps.
- Speakers: six CS35L43 amplifiers on QUP1 SE5 and QUP2 SE0 \(I2C 0x40 to 0x42\), shared reset gpio90, secondary MI2S \(gpio121 to 124\).
- Microphones: WCD938x codec on the TX SoundWire master \(0x6d30000\), reset gpio108, supply ldob15; TX and VA macros.

### Configuration

- audio takes bits \(adsp=2 is required\): any nonzero value serves the audio service, 2 plays a 1.5 s 750 Hz test tone at boot, 4 brings up the microphone path and reads two seconds of capture, 8 runs the lock sound test.
- audio-pa moves the DSP period buffer \(default 0xd0000000\); audio-tone-ms and audio-atten set the tone.
- The payload addon carries hal/ShengAudio.driver under audio/; patches/xnu/zzyd-sheng-audio-addon-mount.patch mounts it over /System/Library/Audio/Plug-Ins/HAL. Its CDHash joins the owner trust cache.

### Procedure

- Read the \[audio\], \[amps\], \[audio-glink\], \[audio-buffer\], \[mic\], \[mic regs\] and \[mic capture\] log lines with scripts/read-sheng-log.py.
- Read \[audio-props\], \[audio-service\], \[audio-io\], \[audio-thread\], \[audio-clock\], \[audio-requests\] and \[audio-sync\] for the iOS path: the plug-in's volume and peak, late and silent periods, write-ahead and read-behind, IO cycle intervals, clock skew, the audio server's IO thread scheduling and host clock, and the plug-in's last start and stop requests.
- Run scripts/checI‹H‹H@ˆiI‹H‹HL‹I‹@H‰I‹@@8huH‰HH‹AI‰@H‹H;HuL‰@ëH‹AH;HuL‰@ëL‰ I‰HéÔ   @8huÆAÆ@I‹H‹H@ˆiI‹H‹Pé³   H‹H;ĞuMH‹ÑH‹ÈH‹@H‰H‹A@8huH‰PI‹H‰AH‹H;PuH‰HëI‹H;PuH‰HëH‰H‰QI‰M‹ÓÆAI‹H‹H@ˆiI‹H‹HL‹AI‹ H‰AI‹ @8huH‰HH‹AI‰@H‹H;HuL‰@ëH‹AH;uL‰ ëL‰@I‰L‰AH‹B@8h„;şÿÿH‹H‹HÆAM‰I‹ÆH‹\$hH‹l$pHƒÄ@A^_^ÃH*iU è=+- ÌH‹H‰AŠ ˆAH‹ÁÃH‹H‰AŠ ˆAH‹ÁÃL‹ÜVWAVHƒì@IÇCÈşÿÿÿI‰[I‰kI‹ùAŠğL‹òH‹ÙH¸şÿÿÿÿÿÿH9Aƒz  H‹I‰CI‰KĞ3íI‰kØ®èM èeÀ/ L‹ÈH‹Œ$€   ‹‰PH‹L$`H‰H‰HH‰Hf‰hHÿCH‰xH‹H;øuL‰HH‹L‰H‹ë"@„ötL‰H‹H;8uL‰ëL‰OH‹H;xuL‰HI‹ÑI‹Aé»  LRI‹
LYM‹I‹ H;È…Å   I‹@@8h„½   L‹AI;ĞuIH‹ÑI‹ H‰AI‹ @8huH‰HI‹I‰@H‹H;HuL‰@ëI‹H;uL‰ ëL‰@I‰M‰M‹ÓëL‹ÁAÆ@I‹H‹H@ˆiI‹H‹HL‹I‹@H‰I‹@@8huH‰HH‹AI‰@H‹H;HuL‰@ëH‹AH;HuL‰@ëL‰ I‰HéÔ   @8huÆAÆ@I‹H‹H@ˆiI‹H‹Pé³   H‹H;ĞuMH‹ÑH‹ÈH‹@H‰H‹A@8huH‰PI‹H‰AH‹H;PuH‰HëI‹H;PuH‰HëH‰H‰QI‰M‹ÓÆAI‹H‹H@ˆiI‹H‹HL‹AI‹ H‰AI‹ @8huH‰HH‹AI‰@H‹H;HuL‰@ëH‹AH;uL‰ ëL‰@I‰L‰AH‹B@8h„;şÿÿH‹H‹HÆAM‰I‹ÆH‹\$hH‹l$pHƒÄ@A^_^ÃHHfU è[(- ÌÌÌH‹H‰AŠ ˆAH‹ÁÃH‹H‰AŠ ˆAH‹ÁÃH‰T$WHƒì0HÇD$ şÿÿÿH‰\$@H‹Ù¹H   è³½/ H‰D$HH‹ÈèòA H‹øH‹ğ   H‰D$HH‹QH9Qt
H‰HƒAë
LD$HèeÙÿÿH‹ÇH‹\$@HƒÄ0_ÃÌÌÌH‰T$WHƒì0HÇD$ şÿÿÿH‰\$@H‹Ù¹P   èC½/ H‰D$HH‹ÈèM H‹øH‹ğ   H‰D$HH‹QH9Qt
H‰HƒAë
LD$HèõØÿÿH‹ÇH‹\$@HƒÄ0_ÃÌÌÌH‰T$WHƒì0HÇD$ şÿÿÿH‰\$@H‹Ù¹H   èÓ¼/ H‰D$HH‹ÈèÒ\ H‹øH‹ğ   H‰D$HH‹QH9Qt
H‰HƒAë
LD$Hè…ØÿÿH‹ÇH‹\$@HƒÄ0_ÃÌÌÌH‰T$WHƒì0HÇD$ şÿÿÿH‰\$@H‹Ù¹H   èc¼/ H‰D$HH‹Èè"g H‹øH‹ğ   H‰D$HH‹QH9Qt
H‰HƒAë
LD$HèØÿÿH‹ÇH‹\$@HƒÄ0_ÃÌÌÌH‰T$WHƒì0HÇD$ şÿÿÿH‰\$@H‹Ù¹H   èó»/ H‰D$HH‹Èè’p H‹øH‹ğ   H‰D$HH‹QH9Qt
H‰HƒAë
LD$Hè¥×ÿÿH‹ÇH‹\$@HƒÄ0_ÃÌÌÌH‰T$WHƒì0HÇD$ şÿÿÿH‰\$@H‹Ù¹H   èƒ»/ H‰D$HH‹Èèz H‹øH‹ğ   H‰D$HH‹QH9Qt
H‰HƒAë
LD$Hè5×ÿÿH‹ÇH‹\$@HƒÄ0_ÃÌÌÌH‹H‹H‰ÃÌÌ@SHƒì H‹ÚH‹R@Hƒúr-H‹K(HÿÂHú   rL‹AøHƒÂ'I+ÈHAøHƒøw+I‹Èè,»/ Hƒc8 ºH   H‹ËHÇC@   ÆC( HƒÄ [é	»/ èDÂ0 ÌÌÌÌÂ  ÌH‰H‹ÁÃÌH‹ÁÃL‹ÜM‰K WHƒìPIÇCØşÿÿÿI‰[I‰sI‹ØH‹òH‹ùH‹I‰C I‰KàIƒcè ®è¹H   ènº/ LH H‹Œ$€   H‹	‹A‰Iƒa IÇA    AÆA H‹L$xH‰H‰HH‰Hfƒ` H‰D$ L‹ÃH‹ÖH‹Ïèl(  H‹ÆH‹\$`H‹t$hHƒÄP_ÃÌH‹H‰AŠ ˆAH‹ÁÃH‹H‰AŠ ˆAH‹ÁÃÂ  ÌH‹H‹H‰ÃÌÌH‹Êº(   éº/ ÌÌÌÂ  ÌH‹H‹H‰ÃÌÌH‹Êº    éï¹/ ÌÌÌÂ  ÌL‹ÜWHƒì@IÇCØşÿÿÿI‰[I‰sI‹ğH‹ÚH‹ùH¸’$I’$I’H9AtyH‹BI‰CI‰KàIƒcè ®è¹8   èY¹/ H‹ÈHƒ`  Hƒ`( @NH Hƒf HÇF   Æ H‹F H‰A0H‰H‹D$PH‰AHÿGH‰KH‰H‹\$XH‹t$`HƒÄ@_ÃHWaU èR#- ÌÌ@SHƒì H‹Úè~)  H‹ÃHƒÄ [ÃÌÂ  Ì2ÀÃÌH‰|$E3ÉL‹ÚL+ÙL‹ÑIƒÃIÁëH;ÊMGÙM…ÛtSIƒûrHI‹ HƒÁøJÙM;ĞwI;Ès3I‹ÓHƒâşIƒÁL;Êu÷HÁâI‹úH‹ÊHÁéóH«LÒëI‹ IÿÁI‰MRM;ËuîH‹|$ÃÌÌH‹Ê3ÒéJıÿÌÌÂ  ÌH‹ÁÃH‹ÁÃH‹ÁÃ@SHƒì H‹ÚH‹RHƒúr,H‹HÿÂHú   rL‹AøHƒÂ'I+ÈHAøHƒøwI‹Èè5¸/ Hƒc HÇC   Æ HƒÄ [ÃèZ¿0 ÌÌH‹ÁÃÂ  ÌÂ  ÌH‹ÁÃÂ  ÌH‹ÁÃÂ  ÌH‹ÁÃH‹ÁÃÂ  ÌH‹Ê3ÒéªıÿÌÌH‹ÁÃH‹ÁÃH‹ÁÃH‹ÁÃH‹ÁÃ2ÀÃÌH‰|$E3ÉL‹ÚL+ÙL‹ÑIƒÃIÁëH;ÊMGÙM…ÛtSIƒûrHI‹ HƒÁøJÙM;ĞwI;Ès3I‹ÓHƒâşIƒÁL;Êu÷HÁâI‹úH‹ÊHÁéóH«LÒëI‹ IÿÁI‰MRM;ËuîH‹|$ÃÌÌ2ÀÃÌH‰|$E3ÉL‹ÚL+ÙL‹ÑIƒÃIÁëH;ÊMGÙM…ÛtSIƒûrHI‹ HƒÁøJÙM;ĞwI;Ès3I‹ÓHƒâşIƒÁL;Êu÷HÁâI‹úH‹ÊHÁéóH«LÒëI‹ IÿÁI‰MRM;ËuîH‹|$ÃÌÌH‹ÁÃH‹ÁH…ÒtI‹H‰HƒÀHƒêuğÃÌÌÌH‹ÁH…ÒtI‹H‰HƒÀHƒêuğÃÌÌÌH‹ÁH…ÒtI‹H‰HƒÀHƒêuğÃÌÌÌH‹ÁH…ÒtI‹H‰HƒÀHƒêuğÃÌÌÌH‹ÁH…ÒtI‹H‰HƒÀHƒêuğÃÌÌÌH‹ÁÃH‹ÁÃH‹ÁÃH‹Aó HƒAÃÌÌÌH‰ÃH…ÒtHƒ! ƒa HƒÁHƒêuîH‹ÁÃÌH‹ÁÃH‹ÁÃH‰\$WHƒì H‹ÚI‹øH+ÙH‹ÑL‹ÃH‹Ïèã/ H;H‹\$0HƒÄ _ÃH‰ÃH‰\$WHƒì H‹ÚH‹ùHÁã3ÒL‹Ãè.ö/ H;H‹\$0HƒÄ _ÃÌÌÌH‹ÁÃH‹ÁÃL‹AA òJòAH‹BA‰@HƒAÃÌH‰ÃH‹ÁH…ÒtI‹H‰HƒÀHƒêuğÃÌÌÌH‹ÁH…ÒtI‹H‰HƒÀHƒêuğÃÌÌÌH‹ÁÃH‹ÁÃH‰\$WHƒì H‹ÚI‹øH+ÙH‹ÑL‹ÃH‹Ïè;â/ H;H‹\$0HƒÄ _ÃH‰ÃH‰\$WHƒì H‹ÚH‹ùHÁã3ÒL‹ÃèZõ/ H;H‹\$0HƒÄ _ÃÌÌÌH‰\$WHƒì H‹ÚH‹ùHÁã3ÒL‹Ãè*õ/ H;H‹\$0HƒÄ _ÃÌÌÌH‹ÁÃH‹ÁÃH‰\$WHƒì H‹ÚI‹øH+ÙH‹ÑL‹ÃH‹ÏèŸá/ H;H‹\$0HƒÄ _ÃH‰ÃH‰\$WHƒì H‹ÚH‹ùHÁã3ÒL‹Ãè¾ô/ H;H‹\$0HƒÄ _ÃÌÌÌH‹ÁH…ÒtI‹H‰HƒÀHƒêuğÃÌÌÌH‹ÁH…ÒtI‹H‰HƒÀHƒêuğÃÌÌÌH‹ÁÃH‹ÁÃH‹AE3ÀL‰@L‰@ JHL‰BHÇB   DˆHƒA ÃÌÌH‰ÃH‹ÁÃH‹ÁÃH‰\$WHƒì H‹ÚI‹øH+ÙH‹ÑL‹ÃH‹Ïè»à/ H;H‹\$0HƒÄ _ÃH‰ÃH‰\$WHƒì H‹ÚH‹ùHÁã3ÒL‹ÃèÚó/ H;H‹\$0HƒÄ _ÃÌÌÌH‹ÁÃH‹ÁÃH‰\$WHƒì H‹ÚI‹øH+ÙH‹ÑL‹ÃH‹ÏèOà/ H;H‹\$0HƒÄ _ÃH‰ÃH‹ÁÃH‰\$WHƒì H‹ÚI‹øH+ÙH‹ÑL‹ÃH‹Ïèà/ H;H‹\$0HƒÄ _ÃH‰ÃI‹ÀH;Ê„…   L‹ÈLA8L+ÉE3ÒEZO‰TØO‰TàA@È AHØHM‰PØHƒÀPM‰XàEˆPÈO‰TøO‰A@èCDèAHøCLøM‰PøM‰EˆPèI‹HK‰LI‹HK‰LM@PIHÈH;ÊuŒÃÌÌH‹H¸gfffffffH+H÷êHÁúH‹ÂHÁè?HÂÃÌÌIƒÈÿH‰HÁàHº3333333H;ÊIGÀÃÌÌH‰\$WHƒì H‹ÚI‹øH+ÙH‹ÑL‹ÃH‹Ïèß/ H;H‹\$0HƒÄ _ÃH‹H+HÁøÃÌ@SHƒì H‹QH‹ÙHƒúr,H‹	HÿÂHú   rL‹AøHƒÂ'I+ÈHAøHƒøw!I‹Èèq±/ Hƒc H‹ÃHÇC   Æ HƒÄ [Ãè“¸0 ÌÌÌ@SHƒì H‹QH‹ÙHƒúr,H‹	HÿÂHú   rL‹AøHƒÂ'I+ÈHAøHƒøwI‹Èè±/ Hƒc HÇC   Æ HƒÄ [Ãè6¸0 ÌÌH‹AH‰ÃH‰\$WHƒì H‹yH‹ëH‹ËèiÿÿHƒÃPH;ßuïH‹\$0HƒÄ _ÃÌH‰H‹ÁH‰QL‰AÃÌH‹AH‰ÃÂ  ÌH‰H‹ÁH‰QL‰AÃÌH‹AH‰ÃÂ  ÌH‰H‹ÁH‰QL‰AÃÌH‹AH‰ÃÂ  ÌH‰H‹ÁH‰QL‰AÃÌH‹AH‰ÃÂ  ÌH‰H‹ÁH‰QL‰AÃÌH‹AH‰ÃÂ  ÌH‰H‹ÁH‰QL‰AÃÌH‹AH‰ÃÂ  ÌH‰H‹ÁH‰QL‰AÃÌH‹AH‰ÃÂ  ÌH‰H‹ÁH‰QL‰AÃÌH‹AH‰ÃÂ  ÌH‰H‹ÁH‰QL‰AÃÌH‹AH‰ÃÂ  ÌH‰H‹ÁH‰QL‰AÃÌHƒì(H‹IH…Ét
º8   è™¯/ HƒÄ(Ã@SHƒì Hƒa H‹Ù®è¹8   è9¯/ H‰CHƒÄ [ÃÌÌÌH‹AHƒa ÃÌÌHƒa H‹ÁH‰ÃH¸fffffffÃÌL‹I‹@H‰I‹@€x uH‰PH‹BI‰@H‹H;PuL‰@ëH‹BH;PuL‰@ëL‰ I‰PL‰BÃÌL‹BI‹ H‰BI‹ €x uH‰PH‹BI‰@H‹H;PuL‰@ëH‹BH;uL‰ ëL‰@I‰L‰BÃÌÌÌH‹HƒÀÃH¸fffffffÃÌH‹E3ÉH‹PD8JtH‹PëH;Bu*H‰H‹ÂH‹RD8JtêëL‹E8HuI‹ I‹ĞL‹ÀD8HtñH‰H‹ÁÃÌÌÌHƒ! H‹ÁÃL‹I‹@H‰I‹@€x uH‰PH‹BI‰@H‹H;PuL‰@ëH‹BH;PuL‰@ëL‰ I‰PL‰BÃÌL‹BI‹ H‰BI‹ €x uH‰PH‹BI‰@H‹H;PuL‰@ëH‹BH;uL‰ ëL‰@I‰L‰BÃÌÌÌH‹HƒÀÃH‹Êº    é—­/ ÌÌÌH¸ÿÿÿÿÿÿÿÃÌH‹AÃÌÌÌHAÃÌÌÌH¸’$I’$I’ÃÌH‹H‹PH‹ÁH‰ÃÌÌHƒ! H‹ÁÃI‹@L‰I‹AH‰H‹BL‰ I‹AH‹JH‰BI‹@I‰AI‰HÃÌÌ@SHƒì H‹QH‹ÙWÀH…ÒxóH*ÂëH‹ÂƒâHÑèHÂóH*ÀóXÀH‹I8WÉH…ÉxóH*ÉëH‹ÁƒáHÑèHÁóH*ÈóXÉó^Á/CvH‹Ëè  H‹ĞH‹Ëè’  HƒÄ [ÃL‹IMÀH‹AK9ÁuH‰ëK‹DÁH‹H‰
H‹ÂÃÌÌÌH‹AMÀJ‹ÀH‹ÂH‰
ÃÌÌH‹AHƒÀHÁâHÂÃHÁâHQH‹ÂÃÂ  ÌH‰\$H‰t$H‰|$ AVHƒì H‹ñL‹òA‹Hºó ñï¾­ŞI‹øºñè†2 H‰D$0HÁè iÈ§A  iD$0  +ÈyÁÿÿÿH‹V0HcÁH‹NH#ĞHÒH9|Ñu#H9<ÑuH‹FH‰ÑH‹NH‹FëH‹GH‰DÑëH9<ÑuH‹H‰ÑH‹Gº   H‹H‰H‹H‹GH‰AH‹ÏHÿNè‡«/ H‹t$@I‹ÆH‹|$HI‰H‹\$8HƒÄ A^ÃÌÌÌH‹H‹PH‹ÁH‰ÃÌÌHƒ! H‹ÁÃI‹@L‰I‹AH‰H‹BL‰ I‹AH‹JH‰BI‹@I‰AI‰HÃÌÌ@SHƒì H‹QH‹ÙWÀH…ÒxóH*ÂëH‹ÂƒâHÑèHÂóH*ÀóXÀH‹I8WÉH…ÉxóH*ÉëH‹ÁƒáHÑèHÁóH*ÈóXÉó^Á/vH‹Ëè  H‹ĞH‹Ëè+  HƒÄ [ÃÌL‹IMÀH‹AK9ÁuH‰ëK‹DÁH‹H‰
H‹ÂÃÌÌÌH‹AMÀJ‹ÀH‹ÂH‰
ÃÌÌH‹AHƒÀHÁâHÂÃHÁâHQH‹ÂÃÂ  ÌH‰\$H‰t$WAVAWHƒì MpI‹øIƒ~L‹úH‹ñI‹ÆrI‹HT$@H‰D$@è ÎşÿH‹V0H‹NH#ĞHÒH9|Ñu#H9<ÑuH‹FH‰ÑH‹NH‹FëH‹GH‰DÑëH9<ÑuH‹H‰ÑH‹GI‹ÎH‹H‰H‹H‹GH‰B3ÒHÿNèh÷üÿº0   H‹Ïè—©/ H‹t$PI‹ÇI‰H‹\$HHƒÄ A_A^_ÃÌL‹I‹@H‰I‹@€x uH‰PH‹BI‰@H‹H;PuL‰@ëH‹BH;PuL‰@ëL‰ I‰PL‰BÃÌL‹BI‹ H‰BI‹ €x uH‰PH‹BI‰@H‹H;PuL‰@ëH‹BH;uL‰ ëL‰@I‰L‰BÃÌÌÌH‹HƒÀÃH‹HƒÀÃH¸ÿÿÿÿÿÿÿÃÌH¸fffffffÃÌH‹ÁÃH¸fffffffÃÌH‹ÁÃHƒ! H‹ÁÃH¸ÿÿÿÿÿÿÿÃÌH‹ÁÃH¸’$I’$I’ÃÌH‹Êº8   éw¨/ ÌÌÌH‹ÁÃH‹HĞÃH‹HƒÀÃH‰\$WHƒì M‹HH‹úI‹º   I‰M‹I‹@I‰AHÿII‹Èè-¨/ H‰H‹ÇH‹\$0HƒÄ _Ã@SUVWHƒìHH¸ÿÿÿÿÿÿÿH‹ñH½È»   I¸ÿÿÿÿÿÿÿ‹ÃHÓàH;Ğ‡   HnHBÿHÃH½ÈH‹EH+E ÿÁHÓãHÁøH<H;øvI;øwi®èH‹×H‹Íè  H‹FLD$pH‹×H‰D$pH‹Íè˜  HCÿH‰^8H‰F0H‹FH9 t$H‹xH‹^HT$(H‹ÎH‹L‹ËLCè  H;ßuàHƒÄH_^][Ãè-‹ÿÿÌHyOU è\- ÌÌÌÌ@SHƒì H‹QWÀH‹Y8H…ÒxóH*ÂëH‹ÂƒâHÑèHÂóH*ÀóXÀó^AèT32 ó©U 3É/Áró\Á/ÁsH¸       €H‹ÈóH,ÀHÁ¹   H;ÁHGÈH;ÙsHû   s	HÁãH;ÙsH‹Ù®èH‹ÃHƒÄ [ÃÌL‹IMÀL‹ÑK9TÁu&K9ÁuH‹AK‰ÁH‹II‹BJ‰DÁÃH‹BK‰DÁÃK9ÁuH‹K‰ÁÃÌÌÌóAÃÌÌH‹QWÀH…ÒxóH*ÂëH‹ÂƒâHÑèHÂóH*ÀóXÀH‹I8WÉH…ÉxóH*ÉëH‹ÁƒáHÑèHÁóH*ÈóXÉó^ÁÃÌÌÌL‰H‹ÂÃÌH‹HĞÃH‹HƒÀÃH‰\$H‰t$WHƒì I‹I‹øM‹@H‹ò3ÒI‰L‹H‹GI‰@HÿIHOègóüÿº0   H‹Ïè–¥/ H‰H‹ÆH‹t$8H‹\$0HƒÄ _Ã@SUVWHƒìHH¸ÿÿÿÿÿÿÿH‹ñH½È»   I¸ÿÿÿÿÿÿÿ‹ÃHÓàH;Ğ‡   HnHBÿHÃH½ÈH‹EH+E ÿÁHÓãHÁøH<H;øvI;øwi®èH‹×H‹Íè  H‹FLD$pH‹×H‰D$pH‹Íèœ  HCÿH‰^8H‰F0H‹FH9 t$H‹xH‹^HT$(H‹ÎH‹L‹ËLCèè  H;ßuàHƒÄH_^][ÃèáˆÿÿÌHİLU èÀ- ÌÌÌÌ@SHƒì H‹QWÀH‹Y8H…ÒxóH*ÂëH‹ÂƒâHÑèHÂóH*ÀóXÀó^è¹02 óq¦U 3É/Áró\Á/ÁsH¸       €H‹ÈóH,ÀHÁ¹   H;ÁHGÈH;ÙsHû   s	HÁãH;ÙsH‹Ù®èH‹ÃHƒÄ [ÃÌÌL‹IMÀL‹ÑK9TÁu&K9ÁuH‹AK‰ÁH‹II‹BJ‰DÁÃH‹BK‰DÁÃK9ÁuH‹K‰ÁÃÌÌÌóÃÌÌÌH‹QWÀH…ÒxóH*ÂëH‹ÂƒâHÑèHÂóH*ÀóXÀH‹I8WÉH…ÉxóH*ÉëH‹ÁƒáHÑèHÁóH*ÈóXÉó^ÁÃÌÌÌL‰H‹ÂÃÌH¸ÿÿÿÿÿÿÿÃÌH‹ÁÃH‹ÁÃH‹ÁÃH‹ÁÃH‹ÁÃHƒì(H‹AH+HÁøH;ĞvI¸ÿÿÿÿÿÿÿI;Ğw®èèé  HƒÄ(Ãèß†ÿÿÌÌÌH‰\$H‰t$H‰|$AVHƒì H‹úM‹ğH‹QH‹ñH‹ÚH+HÁûH;ûvBH‹AH+HÁøH;øv®èH‹×èÜ  3ÛëH‹	èü9  H+ûH‹^t$I‹H‰HƒÃHƒïuğë®èH‹	HùH‹ÓèÏ9  H‰^H‹\$0H‹t$8H‹|$@HƒÄ A^ÃÌH‹H‰H‹ H‰H‹ÂÃL‹BH‹I‰ H‹BL‹I‰@H‹ÂHÿIÃÌÌÌL‰H‹ÂÃÌHAÃÌÌÌHƒì(H‹QWÀH…ÒxóH*ÂëH‹ÂƒâHÑèHÂóH*ÀóXÀó^Aè:.2 óò£U 3É/Áró\Á/ÁsH¸       €H‹ÈóH,ÀHÁHƒÄ(ÃH‹A8ÃÌÌÌH‹AÃÌÌÌH‹AH‹H‹ÂH‰
ÃÌÌHƒì(H‹AH+HÁøH;ĞvI¸ÿÿÿÿÿÿÿI;Ğw®èèÙ  HƒÄ(Ãè…ÿÿÌÌÌH‰\$H‰t$H‰|$AVHƒì H‹ÚM‹ğH‹QH‹ñH‹úH+9HÁÿH;ßvEH‹AH+HÁøH;Øv®èH‹ÓèÈ  3ÿëH‹	E3ÉèíçÿÿH+ßH‹~t'I‹H‰HƒÇHƒëuğë®èH‹	E3ÉH<ÙH‹×è½çÿÿH‰~H‹\$0H‹t$8H‹|$@HƒÄ A^ÃÌÌÌH‹H‰H‹ H‰H‹ÂÃL‹BH‹I‰ H‹BL‹I‰@H‹ÂHÿIÃÌÌÌL‰H‹ÂÃÌH‹ÁÃHƒì(H‹QWÀH…ÒxóH*ÂëH‹ÂƒâHÑèHÂóH*ÀóXÀó^è—,2 óO¢U 3É/Áró\Á/ÁsH¸       €H‹ÈóH,ÀHÁHƒÄ(ÃÌH‹A8ÃÌÌÌH‹AÃÌÌÌH‹AH‹H‹ÂH‰
ÃÌÌH‹ÁÃH‹AH+HÁøÃH‹AH+HÁøÃ@SWHƒì(H¸ÿÿÿÿÿÿÿH‹úH‹ÙH;Ğ‡ˆ   H‹	H‹SH+ÑHÁúL‹ÂIÑèI+ÀH;ĞwIH;ÇHBÇH‹øH…Ét8HÁâHú   rL‹AøHƒÂ'I+ÈHAøHƒøw=I‹ÈèWŸ/ Hƒ# Hƒc Hƒc ®èH‹×èÿÿH‰H‰CHøH‰CHƒÄ(_[ÃèƒÿÿÌè]¦0 ÌH‰\$H‰t$WHƒì H‹yH‹òH+9H‹ÙHÁÿè×ŒÿÿL‹3ÉL‹SL‹ØM+ÑH‹ĞIƒÂIÁêL;KLGÑM…ÒtI‹HÿÁH‰HRMII;ÊuêL‹ÎL‹ÇI‹ÓH‹ËH‹\$0H‹t$8HƒÄ _éÚ  ÌÌH‹H‹H‹ÁH‰ÃÌÌÌHAÃÌÌÌÂ  ÌH‹AÃÌÌÌH‹H‹H‹ÂH‰
ÃÌÌÌHAÃÌÌÌH‹AH+HÁøÃH‹AH+HÁøÃ@SWHƒì(H¸ÿÿÿÿÿÿÿH‹úH‹ÙH;Ğ‡‹   H‹	H‹SH+ÑHÁúL‹ÂIÑèI+ÀH;ĞwIH;ÇHBÇH‹øH…Ét8HÁâHú   rL‹AøHƒÂ'I+ÈHAøHƒøw@I‹ÈèË/ Hƒ# Hƒc Hƒc ®èH‹×H‹ËèŒÿÿH‰H‰CHøH‰CHƒÄ(_[ÃèÈÿÿÌèÎ¤0 ÌÌH‰\$H‰t$WHƒì H‹yH‹òH+9H‹ÙHÁÿèË‹ÿÿL‹3ÉL‹SL‹ØM+ÑH‹ĞIƒÂIÁêL;KLGÑM…ÒtI‹HÿÁH‰HRMII;ÊuêL‹ÎL‹ÇI‹ÓH‹ËH‹\$0H‹t$8HƒÄ _éV  ÌÌH‹H‹H‹ÁH‰ÃÌÌÌHAÃÌÌÌÂ  ÌH‹AÃÌÌÌH‹H‹H‹ÂH‰
ÃÌÌÌH‹ÁÃHAÃÌÌÌHAÃÌÌÌH‰\$H‰l$H‰t$WHƒì H‹ÙI‹ñH‹	I‹èH‹úH…Ét1H‹SH+ÑHƒâøHú   rL‹AøHƒÂ'I+ÈHAøHƒøw0I‹Èègœ/ HïH‰;H‹l$8H‰CH÷H‹t$@H‰CH‹\$0HƒÄ _Ãèz£0 ÌÌL‹AH¸ÿÿÿÿÿÿÿL+IÁøI‹ÈHÑéH+ÁL;ÀwJH;ÂrH‹Ğ®èH‹ÂÃÌÌ3ÉM‹ĞL+ÒIƒÂIÁêI;ĞLGÑM…ÒtL+ÊH‹HÿÁI‰HRI;ÊuíÃÌHAÃÌÌÌHAÃÌÌÌHAÃÌÌÌH‰\$H‰l$H‰t$WHƒì H‹ÙI‹ñH‹	I‹èH‹úH…Ét1H‹SH+ÑHƒâøHú   rL‹AøHƒÂ'I+ÈHAøHƒøw0I‹Èè[›/ HïH‰;H‹l$8H‰CH÷H‹t$@H‰CH‹\$0HƒÄ _Ãèn¢0 ÌÌL‹AH¸ÿÿÿÿÿÿÿL+IÁøI‹ÈHÑéH+ÁL;ÀwJH;ÂrH‹Ğ®èH‹ÂÃÌÌ3ÉM‹ĞL+ÒIƒÂIÁêI;ĞLGÑM…ÒtL+ÊH‹HÿÁI‰HRI;ÊuíÃÌHAÃÌÌÌHAÃÌÌÌ3ÉM‹ĞL+ÒIƒÂIÁêI;ĞLGÑM…ÒtL+ÊH‹HÿÁI‰HRI;ÊuíÃÌHAÃÌÌÌ3ÉM‹ĞL+ÒIƒÂIÁêI;ĞLGÑM…ÒtL+ÊH‹HÿÁI‰HRI;ÊuíÃÌI‹ÀH‹ÊMcÁH‹ĞIÁàékÇ/ ÌÌÌH‹ÁÃ@SHƒì H‹Úè  H‹ÃHƒÄ [ÃÌ@SHƒì H‹Úè’   H‹ÃHƒÄ [ÃÌ@SHƒì H‹Úè>"  H‹ÃHƒÄ [ÃÌ@SHƒì H‹Úè¶#  H‹ÃHƒÄ [ÃÌ@SHƒì H‹Úèb%  H‹ÃHƒÄ [ÃÌ@SHƒì H‹Úè²&  H‹ÃHƒÄ [ÃÌ@WAVAWHƒì@HÇD$0şÿÿÿH‰\$hH‰t$pI‹ñH‹ÚL‹ùL‹I‹øI‹PA¶€z u,I‹	H‹úH;J rw	‹B(A9A|	E2öH‹RëA¶H‹€z t×H‹ÇH‰D$`E„ötFI;8u2Š„$€   ˆD$(H‰t$ L‹ÏA°HT$`I‹Ïèv'  H‹ H‰ÆCH‹Ãë^HL$`èM  H‹D$`H‹H9H rw‹N9H(|H‰ÆC H‹Ãë0Š„$€   ˆD$(H‰t$ L‹ÏEŠÆHT$`I‹Ïè'  H‹ H‰ÆCH‹ÃH‹\$hH‹t$pHƒÄ@A_A^_ÃÌH‹é¬e  H‹ÁÃH‹ÁÃH‹éf  H‹H‰AŠ ˆAH‹ÁÃH‹ÁÃH‰\$WHƒì HYH‹úH‹H‹ËH‹èQ0  H‹H‹\$0H‹H‹ÇH‰HƒÄ _ÃÌÌH‹H‰AŠ ˆAH‹ÁÃH‹ÁÃH‰\$WHƒì HYH‹úH‹H‹ËH‹è‘0  H‹H‹\$0H‹H‹ÇH‰HƒÄ _ÃÌÌH‹ÄH‰PSHƒì@HÇ@ØşÿÿÿI‹ØH‰HàHƒ`è ®è¹    è[—/ ‹‰HH‹L$XH‰H‰HH‰Hfƒ` HƒÄ@[ÃÌÌÌH‰\$H‰t$WHƒì H‹AL‹ÙH¹şÿÿÿÿÿÿM‹ÑH‹úH;ÁƒA  L‹L$XHÿÀI‰C3öM‰QI‹L;ĞuL‰HI‹L‰I‹ë"E„ÀtM‰
I‹L;uL‰ëM‰JI‹L;PuL‰HI‹AI‹Ñé»  LRI‹
HYL‹I‹ H;È…Å   I‹@@8p„½   L‹AI;ĞuII‹ H‹ÑH‰AI‹ @8puH‰HH‹I‰@I‹H;HuL‰@ëH‹H;uL‰ ëL‰@I‰L‹ÓL‰ëL‹ÁAÆ@I‹H‹H@ˆqI‹H‹HL‹I‹@H‰I‹@@8puH‰HH‹AI‰@I‹H;HuL‰@ëH‹AH;HuL‰@ëL‰ I‰HéÔ   @8puÆAÆ@I‹H‹H@ˆqI‹H‹Pé³   H‹H;ĞuMH‹ÑH‹ÈH‹@H‰H‹A@8puH‰PH‹H‰AI‹H;PuH‰HëH‹H;PuH‰HëH‰H‰QL‹ÓH‰ÆAI‹H‹H@ˆqI‹H‹HL‹AI‹ H‰AI‹ @8puH‰HH‹AI‰@I‹H;HuL‰@ëH‹AH;uL‰ ëL‰@I‰L‰AH‹B@8p„;şÿÿI‹H‹\$0H‹t$8L‰H‹HH‹ÇÆAHƒÄ _ÃH‹T$XèZçÿÿHÿ<U èÿ, ÌÌH‹ÄATAVAWHƒì@HÇ@ØşÿÿÿH‰XH‰pH‰x M‹áH‹úL‹ùH‹H‹òH‹BA¶€x uA‹	H‹ğ;HAœÆ}H‹ ëH‹@€x tåH‹ŞH‰\$`E„ötCH;2u/H‹„$€   H‰D$(L‹ÎA°HT$`I‹ÏèëüÿÿH‹ H‰ÆGH‹ÇëcHL$`è^¿ÿÿH‹\$`A‹$9C}/H‹„$€   H‰D$(L‹ÎEŠÆHT$`I‹Ïè¤üÿÿH‹ H‰ÆGH‹Çëº    H‹Œ$€   èû“/ H‰ÆG H‹ÇH‹\$hH‹t$pH‹|$xHƒÄ@A_A^A\ÃÌÌÌL‹ÜSHƒì@IÇCØşÿÿÿI‹ØH‹I‰CI‰KàIƒcè ®è¹(   èd“/ H‹H‰H H‹L$PH‰H‰HH‰Hfƒ` HƒÄ@[ÃÌÌH‹ÁÃL‹ÜSHƒì@IÇCØşÿÿÿI‹ØH‹I‰CI‰KàIƒcè ®è¹(   è“/ H‹H‰H H‹L$PH‰H‰HH‰Hfƒ` HƒÄ@[ÃÌÌH‹ÁÃL‹ÜSHƒì@IÇCØşÿÿÿI‹ØH‹I‰CI‰KàIƒcè ®è¹    è´’/ ‹‰HH‹L$PH‰H‰HH‰Hfƒ` HƒÄ@[ÃH‹ÁÃ@SHƒì H‹ÚH‹R Hƒúr-H‹KHÿÂHú   rL‹AøHƒÂ'I+ÈHAøHƒøwI‹Èè’/ Hƒc HÇC    ÆC HƒÄ [Ãè´™0 ÌÌÌÌH‰H‹ÁÃÌH‹ÁÃH‹ÁÃH‹ÁÃL‹ÜM‰K SHƒì@IÇCØşÿÿÿI‹ØH‹I‰C I‰KàIƒcè ®è¹H   èè‘/ H‹‹‰P Hƒ`8 HÇ@@   Æ@( H‹L$hH‰H‰HH‰Hfƒ` HƒÄ@[ÃL‹ÜATAVAWHƒìPIÇCÈşÿÿÿI‰[I‰sI‰{ M‹áI‹ØH‹úH‹ñL‹1Hƒy uH‹„$   I‰CÀM‹ÎA°è$  H‹Çéƒ  I;u-A‹@ A9K  H‹„$   H‰D$(L‹ËA°èl$  H‹ÇéQ  I;Şu/M‹NA‹$A9A   H‹„$   H‰D$(E3Àè8$  H‹Çé  E‹9E;x }ZH‰\$pHL$pè„  L‹L$pE9y }@I‹AH‹×H‹Î€x H‹„$   H‰D$(tE3Àèè#  H‹ÇéÍ   L‹ËA°èÕ#  H‹Çéº   D9{ Š   L‹KAŠQ„Òt'L‹KA€y u4H‹ÃI‹ÉI;Au(M‹IH‹ÁA€y téëI‹	€y uL‹ÉH‹H‹È€x tñM;ÎtE;y }4H‹„$   H‹ÎH‰D$(„ÒH‹×tL‹ËE3ÀèK#  H‹Çë3A°è>#  H‹Çë&H‹„$   H‰D$ M‹ÌHT$8H‹Îè¤%  H‹H‰H‹ÇL\$PI‹[(I‹s0I‹{8I‹ãA_A^A\ÃÌÌÌÌH‹ÁÃH‹ÁÃÂ  ÌH‹ÁÃÂ  Ì3ÀH‰BH‰BA AHJI‰@IÇ@   Aˆ I‹@ H‰B ÃÌÌI‹ H‰ÃÌH‹ÁÃH‹ÁÃL‰L$ H‰L$SVWATAUAVAWHƒì@HÇD$0şÿÿÿI‹ÙM‹øL‹âH‹ñI‹ÀIƒxrI‹ H‰„$   H”$   èh³şÿL‹v0L#ğM‹ÆIÁàL‰D$ H‹NH‹~J;<„  J‹|H‹?J;<„  H‹L‹O L‰Œ$   HWH‹O(H‰L$(HƒùrH‹WM‹oI‹ÏIƒrI‹M‹ÅM;ÍMBÁèÀ/ ‹È…ÀH‹„$   uL;èsƒÉÿë3ÉL;è—ÁÁé„ÉL‹D$ H‹N…{ÿÿÿIƒrM‹?Hƒ|$(rH‹OëHOL‹ÀL;èMBÅI‹×è¤¿/ …ÀuL‹Œ$   M;ÍsƒÈÿë3ÀM;Í—ÀÁè„Àt
H‹?L‹D$ ë3H‹KH‹H‰H‹H‹CH‰AHÿNH‹Óèh¢ÿÿI‰<$AÆD$ I‹Äéš   H‹H;øt-H‹KH‰H‹HH‰9H‹OH‰H‹WH‹HH‰OH‹KH‰HH‰SH‹VJ‹MöH;FuJ‰òH‹FJ‰\ğë/H;ÇuJ‰òë$J‹DòH‹J‰LòH;ËtH‹VJ‹DH‹HJ‰LH‹Îè¦  I‰$AÆD$I‹ÄHƒÄ@A_A^A]A\_^[ÃL‹AH‹I‰ HƒAÃL‹AH‹I‰ HƒAÃL‹AH‹I‰ HƒAÃL‹AH‹I‰ HƒAÃL‹AH‹I‰ HƒAÃH‹ÁÃA óÃÌÌÌH‹AHƒ  ƒ` HƒAÃÌÌ@SHƒì L‹ÂH‹ÚL+Á3ÒènÍ/ H‹ÃHƒÄ [ÃÌL‹AH‹I‰ HƒAÃL‹AH‹I‰ HƒAÃ@SHƒì L‹ÂH‹ÚL+Á3Òè.Í/ H‹ÃHƒÄ [ÃÌ@SHƒì L‹ÂH‹ÚL+Á3ÒèÍ/ H‹ÃHƒÄ [ÃÌ@SHƒì L‹ÂH‹ÚL+Á3ÒèîÌ/ H‹ÃHƒÄ [ÃÌL‹AH‹I‰ HƒAÃL‹AH‹I‰ HƒAÃ@SHƒì L‹ÂH‹ÚL+Á3Òè®Ì/ H‹ÃHƒÄ [ÃÌH‹ÁÃH‹ÁÃL‹AE3ÉM‰HAAM‰HA JAHL‰JH‰BDˆ
M‰H0M‰H8B A@ J0AH0L‰J0H‰B8DˆJ H‹B@I‰@@H‹BHI‰@HHƒAPÃÌÌH‰ÃH‹ÁÃH‹ÁÃH‰\$WHƒì H‹ÚI‹øH+ÙH‹ÑL‹ÃH‹Ïè³¸/ H;H‹\$0HƒÄ _ÃH‰ÃH‹H‹H‰ÃÌÌL‰L$ H‰L$SVWAVAWHƒì0HÇD$ şÿÿÿI‹ÙM‹øL‹òH‹ñA‹ñï¾­Şºñºó èe2 H‰D$pHÁè iÈ§A  iD$p  +ÈyÁÿÿÿHcÁL‹F0L#ÀM‹ÈMÉH‹NH‹~J;<ÉtXJ‹|ÉH‹?J;<ÉtJH‹H‹GI9rívH‹?ë6H‹KH‹H‰H‹H‹CH‰AHÿNº   H‹ËèŒŠ/ I‰>AÆF I‹Æé˜   H‹H;øt-H‹KH‰H‹HH‰9H‹OH‰H‹WH‹HH‰OH‹KH‰HH‰SH‹VJ‹ÊMÀH;FuJ‰ÂH‹FJ‰\Àë/H;ÇuJ‰Âë$J‹DÂH‹J‰LÂH;ËtH‹VJ‹DÊH‹HJ‰LÊH‹ÎèÌÜÿÿI‰AÆFI‹ÆHƒÄ0A_A^_^[ÃL‰L$ H‰L$SVWATAUAVAWHƒì@HÇD$0şÿÿÿI‹ÙM‹øL‹âH‹ñI‹ÀIƒxrI‹ H‰„$   H”$   èœ­şÿL‹v0L#ğM‹ÆIÁàL‰D$ H‹NH‹~J;<„-  J‹|H‹?J;<„  H‹L‹O L‰Œ$   HWH‹O(H‰L$(HƒùrH‹WM‹oI‹ÏIƒrI‹M‹ÅM;ÍMBÁè:º/ ‹È…ÀH‹„$   uL;èsƒÉÿë3ÉL;è—ÁÁé„ÉL‹D$ H‹N…{ÿÿÿIƒrM‹?Hƒ|$(rH‹OëHOL‹ÀL;èMBÅI‹×èØ¹/ …ÀuL‹Œ$   M;ÍsƒÈÿë3ÀM;Í—ÀÁè„Àt
H‹?L‹D$ ëCH‹KH‹H‰H‹H‹CH‰AHÿNHK3ÒèÖüÿº0   H‹ËèHˆ/ I‰<$AÆD$ I‹Äéš   H‹H;øt-H‹KH‰H‹HH‰9H‹OH‰H‹WH‹HH‰OH‹KH‰HH‰SH‹VJ‹MöH;FuJ‰òH‹FJ‰\ğë/H;ÇuJ‰òë$J‹DòH‹J‰LòH;ËtH‹VJ‹DH‹HJ‰LH‹ÎèŠÜÿÿI‰$AÆD$I‹ÄHƒÄ@A_A^A]A\_^[Ãéã  ÌÌÌ3ÀL‹ÒL+ÑL‹ÉIƒÂIÁêH;ÊLGĞM…ÒtM+ÈK‹HÿÀI‰IƒÀI;ÂuíI‹ÀÃÌÌÌH‹H+HÁøÃÌ3ÀL‹ÒL+ÑL‹ÉIƒÂIÁêH;ÊLGĞM…ÒtM+ÈK‹HÿÀI‰IƒÀI;ÂuíI‹ÀÃÌÌÌH‹H+HÁøÃÌ@SHƒì H‹Q H‹ÙHƒúr-H‹IHÿÂHú   rL‹AøHƒÂ'I+ÈHAøHƒøw"I‹Èè´†/ Hƒc H‹ÃHÇC    ÆC HƒÄ [ÃèÕ0 Ì@SHƒì H‹Q H‹ÙHƒúr-H‹IHÿÂHú   rL‹AøHƒÂ'I+ÈHAøHƒøwI‹ÈèT†/ Hƒc HÇC    ÆC HƒÄ [Ãèx0 ÌÌÌÌHƒì(H‹IH…Ét
º    è†/ HƒÄ(Ã@SHƒì Hƒa H‹Ù®è¹    è½…/ H‰CHƒÄ [ÃÌÌÌH‹AHƒa ÃÌÌHƒa H‹ÁH‰ÃI‹ÀH‹ÊMcÁH‹ĞIÁàé³/ ÌÌÌ@SHƒì H‹Ùè  H‹ÃHƒÄ [ÃÌH‹E3ÉH‹PD8JtH‹PëH;Bu*H‰H‹ÂH‹RD8JtêëL‹E8HuI‹ I‹ĞL‹ÀD8HtñH‰H‹ÁÃÌÌÌHƒ! H‹ÁÃH‹HƒÀÃé×ÉÿÿÌÌÌH‹AÃÌÌÌH‹H‹H‹ÂH‰
ÃÌÌÌH‹H‹PH‹ÁH‰ÃÌÌHƒ! H‹ÁÃI‹@L‰I‹AH‰H‹BL‰ I‹AH‹JH‰BI‹@I‰AI‰HÃÌÌ@SHƒì H‹QH‹ÙWÀH…ÒxóH*ÂëH‹ÂƒâHÑèHÂóH*ÀóXÀH‹I8WÉH…ÉxóH*ÉëH‹ÁƒáHÑèHÁóH*ÈóXÉó^Á/vH‹Ëè  H‹ĞH‹Ëè  HƒÄ [ÃÌL‹BH‹I‰ L‹H‹BI‰@HÿIéŠ˜ÿÿÌÌ@SHƒì H‹Ùè¢  H‹ÃHƒÄ [ÃÌÂ  ÌL‹ÂH‹H‹é>  ÌÌL‹BH‹ÂH‹I‰H‹PL‹ I‰Pº   HÿIH‹Èéïƒ/ ÌÌÌL‹ÂH‹H‹é  ÌÌ@SHƒì H‹ÚH‹RH‹H‰H‹H‹CH‰B3ÒHÿIHKèsÑüÿº0   H‹ËHƒÄ [éƒ/ ÌH‹H‹Ñ€x t	H‹@H‰ë[H‹€y t<H‹H€y u*L‹ÀL‹ÈL‹ÑL‹ÙI‹ÁL;uL‹ÁH‰
H‹IM‹ÈI‹À€y tÜ€x uëH‹AëH‹ÈH‹@€x tóH‰
H‹ÂÃH‹E3ÉH‹PD8JtH‹PëH;Bu*H‰H‹ÂH‹RD8JtêëL‹E8HuI‹ I‹ĞL‹ÀD8HtñH‰H‹ÁÃÌÌÌHƒ! H‹ÁÃH‹ÃH‹Êº    é¿‚/ ÌÌÌH‹H‹PH‹ÁH‰ÃÌÌHƒ! H‹ÁÃH‰\$WHƒì M‹HH‹úI‹s the firmware FDT. Keep the two inputs named explicitly.
- The device patch series adds zzyd-sheng-audio-addon-mount.patch: the payload addon's audio directory is union-mounted over /System/Library/Audio/Plug-Ins/HAL \(mount4 in the A log line\).
- zzyf-sheng-amp.patch follows it: the AMP Edge scheduler for the E and P clusters \(see the cpu area\).
- The selected xnu-12377 board series contains CPU-idle, AMP and audio-addon patches. The new source-driver archives are compile-audit outputs only and are not added to the minimal 23F84 boot payload.
- scripts/package.sh is the shared packaging script of the device repositories \(templates/package.sh in UniXNU\) and holds no board value: board.toml \[package\] names the UniXNU checkout and the defconfig of each OS profile, and \[os\_overrides\] holds the kernel, payload and component values of the 17 and 26 profiles. unixnu release --check lists 64 patches for 17, 75 for 26 and 78 for 27. scripts/package.sh --os 27 produces boot.img \(185733120 bytes\), payload.img \(184549376 bytes\) and kernel.macho \(96354304 bytes\) when --uefi and UNIXNU\_UNIQUE\_CHIP\_ID are given. The firmware preflight runs scripts/fetch-sheng-dts.py, which builds the firmware device tree that board.toml \[bootimg\] dtb names, and scripts/check-sheng.py reads the firmware checkout from UNIXNU\_UEFI. build-ath12k-wifi.py runs tools/fetch-sources.sh of Ath12kWifi first, which fetches the pinned Linux sources.
- The bringup patch includes sys/proc.h at its exception record: the RELEASE-config fileset reference build compiles the same tree without the DEVELOPMENT block that carried the declaration.
- The xnu-12377 board series includes optional latency hooks for IPC, user exceptions, fault registers and signal exit reasons. build-sheng-source-storage.py links BootLatencyTrace.c and includes its header hashes in the source identity.
- The xnu-12377 board series drops the IPC, user-client, contiguous-allocation and latency-detail trace patches and includes zzzzzzzzz-sheng-unnest-trace.patch, a board hook in log\_unnest\_badness before its rate limit; the latency trace patch keeps only the user-fault hook.
- The runtime merges the signed Wi-Fi service/cache and firmware into the Data addon, preserves stock launchd jobs and Data identity, and packages the bounded IEEE80211 association-event transport.
- Bluetooth and Wi-Fi share one signed launchd cache. The builder preserves existing trust modules and the Data seed, adds the service hashes, and installs the capability library before the executable overlay. Verified firmware downloads are cached after their hash check.
- The device series adds a patch that relaxes the disabled-signal assertion once sheng\_sigp\_recover has run.
- On macos-27.3-26C5035r the touch and keyboard firmware images \(0x5025c bytes\) are placed in \_\_DATA,\_\_firmware. Neither the kernel's \_\_TEXT nor its \_\_DATA\_CONST has room before the first retained kext segment of the macOS collection; native \_\_DATA has 0x9c000 bytes free. \_\_DATA,\_\_const is renamed to \_\_DATA\_CONST by the XNU link.
- The macOS closure \(84 bundles\) excludes AppleOnboardSerial and AppleSMC as on iPadOS and leaves out com.apple.kec.pthread, which the board builds from source. AMFI's \_\_start does not register its policy; the profile names \_amfi\_register\_mac\_policy \(0xfffffe0009840dd4\) as early\_security\_init. Prelink reports 0 unresolved closure references and 0 stubbed functions.

### Completion criteria

- Kernel and prelink succeed, payload contains all declared inputs, and the boot image matches the bootloader format and size limit.

### Current limits

- Device logging confirms the reference/import repair passed corecrypto initialization and reached the native legacy-display constructor. The next failure exposed unrelocated absolute adapter branches. Hardware verifies the branch repair and vnode descriptor repair through OS/SystemCryptex mounting. The final collection still reports two unresolved data references and 24 trap references; later boot validation must be recorded separately.
- Image output depends on the selected ABI audits, firmware and volume policy inputs.

### Next action

- Attach artifact paths and exact source revisions to the next image build record.

### Evidence

- `source`: [Implementation and configuration described in this section](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/patches/xnu/series)
- `source`: [The 27 archive recipe explicitly selects --lto for the fileset reference. The common builder invalidates stale references and handles LTO link objects; XnuPrelink records the recovered 24A446 ABI identities.](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/board.toml)
- `source`: [Historical working-tree observation: sheng b714917c, iPadOS 27.0.1 24A446, boot-prelink-fixed.img: instruction fetch abort at 0xfffffff00dbb4c74 with LR 0xfffffff00b5a3340 in native\_legacy\_display\_allocate. Corecrypto and SourceStorage initialization had completed.](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/reports/ipados27-startup-repair-2026-11-02.md)
- `source`: [Historical working-tree observation: 62 prelink regressions pass. The packed kernel has 266 fixed original-function branches \(205 mobile graphics, 51 HID, eight IOSurface, two GPU\), preserved absolute GOT values and no additional native external branch instructions. This is host evidence, not a desktop boot result.](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/reports/ipados27-startup-repair-2026-11-02.md)
- `source`: [Historical working-tree observation: sheng b714917c, 24A446: NativeLegacyDisplay and NativeHidInput initialized, APFS mounted the root OS and SystemCryptex, then load\_init\_program stopped with offline scratch Data mount failed: 2. The payload lacked initrd and PackedRAMDisk.](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/reports/ipados27-startup-repair-2026-11-02.md)
- `source`: [Historical working-tree observation: Recovered runtime inputs match boot-framepath.img: seed 1bde7901df3acd0e8a14cd89928bedc12c07ef2128c6bce18ffccf3611a666a3 equals the existing data-seed-215g-skipca/data.dbr. The payload includes the original owner trust cache and GPU addon, required ADT placeholders and 870-byte normal arguments without autoreset or data-reset. Checks cover 266 branches, five absolute data symbols and 189 vnode descriptor pointer sites. Local inputs are stored in the ignored UniXNU unixnu.local.toml.](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/reports/ipados27-startup-repair-2026-11-02.md)
- `source`: [Historical working-tree observation: The repaired v4 kernel and restored runtime inputs ran to the 120-second auto-reset deadline: log state 2, 61 rounds, zero write errors and no panic. SpringBoard PID 30, backboardd PID 61 and wifid PID 49 are present. The diagnostic image differs from the normal payload only by autoreset=120. Visual presentation was not verified. Two unresolved data imports and 24 trap references remain outside this boot qualification.](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/reports/ipados27-startup-repair-2026-11-02.md)
- `source`: [The iPadOS 27 payload runtime prepares IPSW trust modules, source-built GPU/audio addons and explicit first-install Data before kernel compilation. Existing installations reuse the original seed; its content hash and UUID are recorded. The normal board arguments now include the validated persistence, GPU, display and log switches without relying on unixnu.local.toml.](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/board.toml)
- `source`: [The package workflow selects the repair UniXNU revision, restores or imports the original Data seed, and preserves a seed backup. Cache loss fails unless first-install generation is explicitly selected. Rebuilding the full reference exposed lost order matches for IOCircularDataQueueCopyLatest and get\_aiotask; the fixture now fixes both identities and the profile rejects new unresolved references.](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/.github/workflows/package.yml)
- `source`: [The iPadOS 27 payload sets two environment variables for iconservicesagent in the launchd service cache.](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/board.toml)
- `source`: [Global AppSync scope, on-device signature repair, dynamic kernel trust, native ABI observations and successful host/kernel/payload/boot-image builds with the concurrent backlight sources. Original Data is preserved. The combined image was accepted by fastboot boot on b714917c; desktop and application behavior remain to be observed.](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/reports/ipados27-appsync.md)
- `source`: [On macOS the keyboard firmware image is placed in \_\_DATA,\_\_firmware.](https://github.com/KuriyamaMirai08/UniXNU-sheng/blob/abe901d7b83fc5a6ea26fddb8b9cd0ca4787e4e4/scripts/build-gop-legacy-display-27.py)

## Diagnostics {#diagnostics}

`implemented`

### Hardware and dependencies

- Serial or framebuffer diagnostics, panic region, boot checkpoints and a recovery path.

### Configuration

- boot-progress=2 enables checkpoints; source and image revisions accompany every log.
- On the iPadOS 27 native source path, log=1 plus boot-ui-trace=1 starts a separate process-capture worker. boot-ui-focus3=chronod adds the display-query client to backboardd and SpringBoard. Arm64e return-address PAC is stripped for diagnostic stacks.

### Procedure

- Run the existing check for the changed area and keep its command, output and input revision.
- Record the last completed checkpoint and the first failing operation; link the captured output.

### Development findings

- With log-power=1 the boot log has a \[pmic rtc\] row: the PMK8550 real-time clock's control register and seconds counter, read only. The system has no real-time clock service yet; the calendar starts in 1970 until the network time arrives.
- The macOS 27.3 override of board.toml keeps the Bluetooth runtime tool with target macos27 and adds bluetooth=1 to the kernel arguments \(864 bytes\); the iPadOS settings are unchanged.
- With log-power=1 the boot log has \[pmic chg\] rows: the charger PMIC's boost, charger, DC-DC, battery interface, USB input, Type-C and misc pages, registers 06 to 0d and 40 to 47, read through the arbiter's observer channel. The \[fb centre\] row prints the centre pixel of half-float frames in thousandths.
- With boot-ui-trace=1 each boot log slot has a \[kernel cpu\] section: the CPU time of all kernel threads in the last 10 s and the eight threads that used the most, by name. On macOS 27.3 under memory pressure it showed VM\_swapout and VM\_cswap\_trigger at 12 s of CPU per 10 s.
- The boot log K row shows the keyboard cover stage, boot ROM states, frames, reports, attach and hall state, I2C failures and the HID device counters; scripts/check-wn8030-host.py tests the controller codec.
- HidInputProbe logs \[hid\] digitizer usage pair published at +N ms each time it restores the pair.
- The device cache-only export contains five files and confirms identical parser, system-path and Data-path bytes with the packed cache as an exact prefix plus 55 stale bytes. GENI retains failed IRQ status for bounded error reports.
- A published parser-input snapshot triggers one cache-only export to the reserved diagnostic region. The export contains the immutable input, both fixed cache paths and the loader log, without starting GPU or latency capture.
- The shared bypass register fixture covers UART14 joining the touch bank with 64-bit physical DMA addresses and preserves the touch stream.
- A source implementation, a host check and a device observation establish different completion levels.
- Keep an unresolved cause explicit and record the next measurement that can distinguish it.
- The UFS log carries \[adsp\], \[qrtr\], \[battery\], \[battery-raw\] and \[charger\] lines for the DSP, the IPC router and the charger.
- BatteryProbe starts the battery with adsp=2, so the \[battery\] and \[charger\] lines appear on every DSP image; a missing \[battery\] line on such an image means battery=0 or a failed start.
- Host checks for the ADSP path: check-adsp-host.py, check-modem-fw-host.py, check-qrtr-host.py and check-battery-host.py.
- The log carries \[audio\], \[amps\], \[audio-glink\], \[audio-buffer\], \[mic\] and \[mic regs\] for the audio path, and \[gpu wptr\] for fenced GPU write pointer writes.
- GPU memory rows: \[vm map\], \[vm unmap\], \[vm kinds\] \(time per owned map, fast and full import, unmap by page and by ASID\) and \[bo memory\]. Governor rows: \[cpu gov\] with boost and frame-floor counts, \[cpu throttle\] and \[gpu dcvs\] with touch and wake boosts. Display rows \(dpu=2 or 3, dpu-scanout\): \[dpu vig0\], \[dpu vig1\], \[dpu ctl0\], \[swap surfaces\], \[direct scanout\] and \[dpu smmu\].
- The 23F84 branch lock and source-driver report describe different stages: unixnu.lock covers the selected minimal build, while reports/ipados26-source-drivers.json records separate public-family compile inputs, object hashes, warning counts and unresolved imports. Neither report qualifies source-driver device execution.
- unixnu.lock records the sm8550 source at the same commit as feeds.toml; fetch rewrites it, so a hand edit and a fetch must agree.
- scripts/check-sheng.py reads the firmware checkout from UNIXNU\_UEFI, which the firmware step of unixnu sets for its preflight scripts.
- The direct scanout log labels native\_legacy\_direct\[12\] as waits&gt;=250ms. This counter records a slow GPU wait; direct display retries busy queries and keeps the current frame until completion or swap cancellation.
- kernel.latency.bin pairs IPC send attempts and receive completions by message cookie, records user exception registers, accepted GPU frequency votes and touch coordinates, and exports a bounded LAT1 ring before filesystem logs. Events 61-63 expose encoding batch waits, frontend phases and render-thread identities; client samples mark the selected render thread with state 0x1000, and CPU process names follow xpcproxy exec. The exporter prioritizes the complete backboardd frames.trace before optional CPU reports; framework files, unified logs, shader inventories and images are excluded.
- Detailed capture records slow encoding operations, callback and destructor identities, outgoing IPC/reply ports, blocked-thread user/kernel stacks and Mach service peers. Faults retain registers, bounded worker-read stacks and image UUIDs; signal exits include reason descriptions. gpu-perf=1 enables the 19-counter A7XX BR plan with selector, reset and preemption validity. The source-storage archive includes the latency capture object.
- LAT1 separates 32768 fault/identity records from 491519 ordinary events and one coverage summary. IPC keeps traced requests, matching receives and tracked replies, with unmatched or ambiguous traffic counted. Tracking tables are allocated when capture starts and do not occupy linked kernel data. Pending display queries retain state changes, a 100 ms heartbeat and omitted counts. Idle runtime stages and duplicate generic IOKit/GPU/IPC streams are excluded before recording. Fast unannounced resource spans below 250 microseconds are omitted; paired callback spans remain. Dispatch task tracing uses the optional introspection SPI.
- The latency capture keeps only seven-issue evidence: the backboardd frame trace, kernel GPU submission and display records, large GPU allocations, CPU occupancy and process CPU time, 4 ms samples of the render server's render, encode and completion threads and SpringBoard's main thread, blocked-thread waits, faults with exit reasons, shared-region unnests with kernel and user callers, and touch report times that bound the analysed windows. Mach message flow, user-client calls, contiguous allocations, per-contact touch records and dispatch points are not collected, and Ét8HÁâHú   rL‹AøHƒÂ'I+ÈHAøHƒøw=I‹ÈècB/ Hƒ# Hƒc Hƒc ®èH‹×è,ÿÿH‰H‰CHøH‰CHƒÄ(_[Ãè_ÿÿÌèiI0 ÌH‰\$H‰t$WHƒì H‹yH‹òH+9H‹ÙHÁÿèË+ÿÿL‹3ÉL‹SL‹ØM+ÑH‹ĞIƒÂIÁêL;KLGÑM…ÒtI‹HÿÁH‰HRMII;ÊuêL‹ÎL‹ÇI‹ÓH‹ËH‹\$0H‹t$8HƒÄ _é’  ÌÌH‹AÃÌÌÌH‹H‹H‹ÂH‰
ÃÌÌÌH‹ÁÃH‹AH+HÁøÃH‹AH+HÁøÃ@SWHƒì(H¸ÿÿÿÿÿÿÿH‹úH‹ÙH;Ğ‡ˆ   H‹	H‹SH+ÑHÁúL‹ÂIÑèI+ÀH;ĞwIH;ÇHBÇH‹øH…Ét8HÁâHú   rL‹AøHƒÂ'I+ÈHAøHƒøw=I‹Èè÷@/ Hƒ# Hƒc Hƒc ®èH‹×èÚ+ÿÿH‰H‰CHøH‰CHƒÄ(_[ÃèCÿÿÌèıG0 ÌH‰\$H‰t$WHƒì H‹yH‹òH+9H‹ÙHÁÿè“+ÿÿL‹3ÉL‹SL‹ØM+ÑH‹ĞIƒÂIÁêL;KLGÑM…ÒtI‹HÿÁH‰HRMII;ÊuêL‹ÎL‹ÇI‹ÓH‹ËH‹\$0H‹t$8HƒÄ _é2  ÌÌH‹AÃÌÌÌH‹H‹H‹ÂH‰
ÃÌÌÌH‹ÁÃH‹AH+HÁøÃH‹AH+HÁøÃ@SWHƒì(H¸ÿÿÿÿÿÿÿH‹úH‹ÙH;Ğ‡ˆ   H‹	H‹SH+ÑHÁúL‹ÂIÑèI+ÀH;ĞwIH;ÇHBÇH‹øH…Ét8HÁâHú   rL‹AøHƒÂ'I+ÈHAøHƒøw=I‹Èè‹?/ Hƒ# Hƒc Hƒc ®èH‹×è¶+ÿÿH‰H‰CHøH‰CHƒÄ(_[ÃèO ÿÿÌè‘F0 ÌH‰\$H‰t$WHƒì H‹yH‹òH+9H‹ÙHÁÿèo+ÿÿL‹3ÉL‹SL‹ØM+ÑH‹ĞIƒÂIÁêL;KLGÑM…ÒtI‹HÿÁH‰HRMII;ÊuêL‹ÎL‹ÇI‹ÓH‹ËH‹\$0H‹t$8HƒÄ _éÒ  ÌÌH‹AÃÌÌÌH‹H‹H‹ÂH‰
ÃÌÌÌHAÃÌÌÌH‹AH+HÁøÃH‹AH+HÁøÃ@SWHƒì(H¸ÿÿÿÿÿÿÿH‹úH‹ÙH;Ğ‡ˆ   H‹	H‹SH+ÑHÁúL‹ÂIÑèI+ÀH;ĞwIH;ÇHBÇH‹øH…Ét8HÁâHú   rL‹AøHƒÂ'I+ÈHAøHƒøw=I‹Èè>/ Hƒ# Hƒc Hƒc ®èH‹×è
+ÿÿH‰H‰CHøH‰CHƒÄ(_[Ãè ÿÿÌè!E0 ÌH‰\$H‰t$WHƒì H‹yH‹òH+9H‹ÙHÁÿèÃ*ÿÿL‹3ÉL‹SL‹ØM+ÑH‹ĞIƒÂIÁêL;KLGÑM…ÒtI‹HÿÁH‰HRMII;ÊuêL‹ÎL‹ÇI‹ÓH‹ËH‹\$0H‹t$8HƒÄ _én  ÌÌH‹AÃÌÌÌH‹H‹H‹ÂH‰
ÃÌÌÌHAÃÌÌÌHAÃÌÌÌHAÃÌÌÌH‰\$H‰l$H‰t$WHƒì H‹ÙI‹ñH‹	I‹èH‹úH…Ét1H‹SH+ÑHƒâøHú   rL‹AøHƒÂ'I+ÈHAøHƒøw0I‹ÈèÓ</ HïH‰;H‹l$8H‰CH÷H‹t$@H‰CH‹\$0HƒÄ _ÃèæC0 ÌÌL‹AH¸ÿÿÿÿÿÿÿL+IÁøI‹ÈHÑéH+ÁL;ÀwJH;ÂrH‹Ğ®èH‹ÂÃÌÌ3ÉM‹ĞL+ÒIƒÂIÁêI;ĞLGÑM…ÒtL+ÊH‹HÿÁI‰HRI;ÊuíÃÌHAÃÌÌÌHAÃÌÌÌHAÃÌÌÌH‰\$H‰l$H‰t$WHƒì H‹ÙI‹ñH‹	I‹èH‹úH…Ét1H‹SH+ÑHƒâøHú   rL‹AøHƒÂ'I+ÈHAøHƒøw0I‹ÈèÇ;/ HïH‰;H‹l$8H‰CH÷H‹t$@H‰CH‹\$0HƒÄ _ÃèÚB0 ÌÌL‹AH¸ÿÿÿÿÿÿÿL+IÁøI‹ÈHÑéH+ÁL;ÀwJH;ÂrH‹Ğ®èH‹ÂÃÌÌ3ÉM‹ĞL+ÒIƒÂIÁêI;ĞLGÑM…ÒtL+ÊH‹HÿÁI‰HRI;ÊuíÃÌHAÃÌÌÌHAÃÌÌÌHAÃÌÌÌH‰\$H‰l$H‰t$WHƒì H‹ÙI‹ñH‹	I‹èH‹úH…Ét1H‹SH+ÑHƒâøHú   rL‹AøHƒÂ'I+ÈHAøHƒøw0I‹Èè»:/ HïH‰;H‹l$8H‰CH÷H‹t$@H‰CH‹\$0HƒÄ _ÃèÎA0 ÌÌL‹AH¸ÿÿÿÿÿÿÿL+IÁøI‹ÈHÑéH+ÁL;ÀwJH;ÂrH‹Ğ®èH‹ÂÃÌÌ3ÉM‹ĞL+ÒIƒÂIÁêI;ĞLGÑM…ÒtL+ÊH‹HÿÁI‰HRI;ÊuíÃÌHAÃÌÌÌHAÃÌÌÌHAÃÌÌÌH‰\$H‰l$H‰t$WHƒì H‹ÙI‹ñH‹	I‹èH‹úH…Ét1H‹SH+ÑHƒâøHú   rL‹AøHƒÂ'I+ÈHAøHƒøw0I‹Èè¯9/ HïH‰;H‹l$8H‰CH÷H‹t$@H‰CH‹\$0HƒÄ _ÃèÂ@0 ÌÌL‹AH¸ÿÿÿÿÿÿÿL+IÁøI‹ÈHÑéH+ÁL;ÀwJH;ÂrH‹Ğ®èH‹ÂÃÌÌ3ÉM‹ĞL+ÒIƒÂIÁêI;ĞLGÑM…ÒtL+ÊH‹HÿÁI‰HRI;ÊuíÃÌHAÃÌÌÌHAÃÌÌÌHAÃÌÌÌH‰\$H‰l$H‰t$WHƒì H‹ÙI‹ñH‹	I‹èH‹úH…Ét1H‹SH+ÑHƒâøHú   rL‹AøHƒÂ'I+ÈHAøHƒøw0I‹Èè£8/ HïH‰;H‹l$8H‰CH÷H‹t$@H‰CH‹\$0HƒÄ _Ãè¶?0 ÌÌL‹AH¸ÿÿÿÿÿÿÿL+IÁøI‹ÈHÑéH+ÁL;ÀwJH;ÂrH‹Ğ®èH‹ÂÃÌÌ3ÉM‹ĞL+ÒIƒÂIÁêI;ĞLGÑM…ÒtL+ÊH‹HÿÁI‰HRI;ÊuíÃÌHAÃÌÌÌHAÃÌÌÌHAÃÌÌÌH‰\$H‰l$H‰t$WHƒì H‹ÙI‹ñH‹	I‹èH‹úH…Ét1H‹SH+ÑHƒâøHú   rL‹AøHƒÂ'I+ÈHAøHƒøw0I‹Èè—7/ HïH‰;H‹l$8H‰CH÷H‹t$@H‰CH‹\$0HƒÄ _Ãèª>0 ÌÌL‹AH¸ÿÿÿÿÿÿÿL+IÁøI‹ÈHÑéH+ÁL;ÀwJH;ÂrH‹Ğ®èH‹ÂÃÌÌ3ÉM‹ĞL+ÒIƒÂIÁêI;ĞLGÑM…ÒtL+ÊH‹HÿÁI‰HRI;ÊuíÃÌHAÃÌÌÌHAÃÌÌÌ3ÉM‹ĞL+ÒIƒÂIÁêI;ĞLGÑM…ÒtL+ÊH‹HÿÁI‰HRI;ÊuíÃÌHAÃÌÌÌ3ÉM‹ĞL+ÒIƒÂIÁêI;ĞLGÑM…ÒtL+ÊH‹HÿÁI‰HRI;ÊuíÃÌHAÃÌÌÌ3ÉM‹ĞL+ÒIƒÂIÁêI;ĞLGÑM…ÒtL+ÊH‹HÿÁI‰HRI;ÊuíÃÌHAÃÌÌÌ3ÉM‹ĞL+ÒIƒÂIÁêI;ĞLGÑM…ÒtL+ÊH‹HÿÁI‰HRI;ÊuíÃÌHAÃÌÌÌ3ÉM‹ĞL+ÒIƒÂIÁêI;ĞLGÑM…ÒtL+ÊH‹HÿÁI‰HRI;ÊuíÃÌHAÃÌÌÌ3ÉM‹ĞL+ÒIƒÂIÁêI;ĞLGÑM…ÒtL+ÊH‹HÿÁI‰HRI;ÊuíÃÌ@SHƒì H‹Úè6ŒşÿH‹ÃHƒÄ [ÃÌ@SHƒì H‹ÚèN‰şÿH‹ÃHƒÄ [ÃÌHƒ! H‹Áƒa Ã2ÀÃÌH‹H‰AŠ ˆAH‹ÁÃH‹ÁÃH‰\$WHƒì HYH‹úH‹H‹ËH‹èa!  H‹H‹\$0H‹H‹ÇH‰HƒÄ _ÃÌÌH‹H‰AŠ ˆAH‹ÁÃH‹ÁÃH‰\$WHƒì HYH‹úH‹H‹ËH‹èõ  H‹H‹\$0H‹H‹ÇH‰HƒÄ _ÃÌÌ@SHƒì H‹Úè  H‹ÃHƒÄ [ÃÌH‹H‰AŠ ˆAH‹ÁÃH‹ÁÃH‰\$WHƒì HYH‹úH‹H‹ËH‹è%   H‹H‹\$0H‹H‹ÇH‰HƒÄ _ÃÌÌH‹H‰AŠ ˆAH‹ÁÃH‹ÁÃH‰\$WHƒì HYH‹úH‹H‹ËH‹è±  H‹H‹\$0H‹H‹ÇH‰HƒÄ _ÃÌÌ@SHƒì H‹Úèv  H‹ÃHƒÄ [ÃÌH‹H‰AŠ ˆAH‹ÁÃH‹ÁÃH‰\$WHƒì HYH‹úH‹H‹ËH‹è¹  H‹H‹\$0H‹H‹ÇH‰HƒÄ _ÃÌÌ@SHƒì H‹Úè>  H‹ÃHƒÄ [ÃÌH‹H‰AŠ ˆAH‹ÁÃH‹ÁÃH‰\$WHƒì HYH‹úH‹H‹ËH‹èÁ  H‹H‹\$0H‹H‹ÇH‰HƒÄ _ÃÌÌ@SHƒì H‹Úè  H‹ÃHƒÄ [ÃÌL‹ÜSHƒì@IÇCØşÿÿÿI‹ØH‹I‰CI‰KàIƒcè ®è¹8   è´2/ @ òKòH0H‹L$PH‰H‰HH‰Hfƒ` HƒÄ@[ÃH‹ÁÃH‹ÄWHƒì@HÇ@ØşÿÿÿH‰XI‹ØH‹úH‰HàHƒ`è º   è—ÿÿHƒ`0 Hƒ`8 @ KH0Hƒc HÇC   Æ H‰8H‰xH‰xfƒ` H‹\$PHƒÄ@_ÃÌÌÌH‹ÄWHƒì@HÇ@ØşÿÿÿH‰XH‰pI‹øH‹òH‰HàHƒ`è º   èÿÿH‹ØH‰D$0HH Hƒa Hƒa H‹×èõšüÿH‰3H‰sH‰sfƒc H‹ÃH‹\$PH‹t$XHƒÄ@_ÃÌÌH‹ÄH‰PSHƒì@HÇ@ØşÿÿÿI‹ØH‰HàHƒ`è ®è¹(   èo1/ H‹H‰H H‹L$XH‰H‰HH‰Hfƒ` HƒÄ@[ÃÌH‹ÄH‰PSHƒì@HÇ@ØşÿÿÿI‹ØH‰HàHƒ`è ®è¹(   è1/ H‹H‰H H‹L$XH‰H‰HH‰Hfƒ` HƒÄ@[ÃÌH‹ÄH‰PSHƒì@HÇ@ØşÿÿÿI‹ØH‰HàHƒ`è ®è¹    èÏ0/ ‹‰HH‹L$XH‰H‰HH‰Hfƒ` HƒÄ@[ÃÌÌÌH‹ÁÃH‰H‹ÁÃÌI‹‹Hƒb ‰
HÇB    ÆB ÃÌÌÌH‹ÂÃH‹ÁÃH‹ÁÃI‹ H‰ÃÌH‹ÁÃI‹ H‰ÃÌI‹ H‰ÃÌI‹ H‰ÃÌHƒb H‹ÊHƒb I‹Ğés™üÿÌÌÌI‹ H‰ÃÌH‹ÁÃL‰
H‹ÂÃÌH‰|$E3ÉL‹ÚL+ÙL‹ÑIƒÃIÁëH;ÊMGÙM…ÛtSIƒûrHI‹ HƒÁøJÙM;ĞwI;Ès3I‹ÓHƒâşIƒÁL;Êu÷HÁâI‹úH‹ÊHÁéóH«LÒëI‹ IÿÁI‰MRM;ËuîH‹|$ÃÌÌH‹ÁÃH‹ÁÃL‹AH‹I‰ HƒAÃH‰ÃH‹H‹H‰ÃÌÌH‹H‹H‰ÃÌÌH‹H‹H‰ÃÌÌL‰L$ H‰L$SVWHƒì0HÇD$ şÿÿÿI‹ùH‹òL‹ÉIcPI‹LiÁÿÿ  LÂM#A0M‹ĞMÒM‹YI‹YK;ÓtfK‹\ÓH‹K;ÓtXH‹[H‹CH;Èríu;S|æH;Ár<u9S|5H‹OH‹H‰H‹H‹GH‰AIÿIº(   H‹Ïè// H‰ÆF H‹Æéš   H‹H‹H;Øt-H‹OH‰H‹HH‰H‹KH‰9H‹SH‹HH‰KH‹OH‰HH‰WI‹QJ‹ÒMÀI;AuJ‰<ÂI‹AJ‰|Àë/H;ÃuJ‰<Âë$J‹DÂH‹J‰LÂH;ÏtI‹QJ‹DÒH‹HJ‰LÒI‹ÉèJÍÿÿH‰>ÆFH‹ÆHƒÄ0_^[ÃÌÌÌL‰L$ H‰L$SVWHƒì0HÇD$ şÿÿÿI‹ùH‹òL‹ÉIcPI‹LiÁÿÿ  LÂM#A0M‹ĞMÒM‹YI‹YK;ÓtfK‹\ÓH‹K;ÓtXH‹[H‹CH;Èríu;S|æH;Ár<u9S|5H‹OH‹H‰H‹H‹GH‰AIÿIº(   H‹Ïè´-/ H‰ÆF H‹Æéš   H‹H‹H;Øt-H‹OH‰H‹HH‰H‹KH‰9H‹SH‹HH‰KH‹OH‰HH‰WI‹QJ‹ÒMÀI;AuJ‰<ÂI‹AJ‰|Àë/H;ÃuJ‰<Âë$J‹DÂH‹J‰LÂH;ÏtI‹QJ‹DÒH‹HJ‰LÒI‹Éè.ÍÿÿH‰>ÆFH‹ÆHƒÄ0_^[ÃÌÌÌH‹ÄL‰H H‰HVWATAVAWHƒì0HÇ@ÈşÿÿÿH‰XI‹ÙM‹àL‹òH‹ñM‹8IPèÙPşÿMiÏÿÿ  IÁL‹N0L#ÈM‹ÁMÀL‹VH‹~K;<Â„±   K‹|ÂH‹?K;<Â„Ÿ   H‹L;rìw*I‹D$H‹WH+ĞŠ:uHÿÀ„Éuò3ÀëÀƒÈÁè„ÀuÀL9r`H‹GI‹T$H+ĞŠ:uHÿÀ„Éuò3ÀëÀƒÈÁè„Àu6H‹KH‹H‰H‹H‹CH‰AHÿNº(   H‹Ëèş+/ I‰>AÆF I‹Æé›   H‹?H‹H;øt-H‹KH‰H‹HH‰9H‹OH‰H‹WH‹HH‰OH‹KH‰HH‰SH‹VJ‹ÂMÉH;FuJ‰ÊH‹FJ‰\Èë/H;ÇuJ‰Êë$J‹DÊH‹J‰LÊH;ËtH‹VJ‹DÂH‹HJ‰LÂH‹Îè¯ÌÿÿI‰AÆFI‹ÆH‹\$hHƒÄ0A_A^A\_^ÃÌH‹ÄL‰H H‰HVWATAVAWHƒì0HÇ@ÈşÿÿÿH‰XI‹ÙM‹àL‹òH‹ñM‹8IPèOşÿMiÏÿÿ  IÁL‹N0L#ÈM‹ÁMÀL‹VH‹~K;<Â„±   K‹|ÂH‹?K;<Â„Ÿ   H‹L;rìw*I‹D$H‹WH+ĞŠ:uHÿÀ„Éuò3ÀëÀƒÈÁè„ÀuÀL9r`H‹GI‹T$H+ĞŠ:uHÿÀ„Éuò3ÀëÀƒÈÁè„Àu6H‹KH‹H‰H‹H‹CH‰AHÿNº0   H‹Ëè>*/ I‰>AÆF I‹Æé›   H‹?H‹H;øt-H‹KH‰H‹HH‰9H‹OH‰H‹WH‹HH‰OH‹KH‰HH‰SH‹VJ‹ÂMÉH;FuJ‰ÊH‹FJ‰\Èë/H;ÇuJ‰Êë$J‹DÊH‹J‰LÊH;ËtH‹VJ‹DÂH‹HJ‰LÂH‹Îè'ÌÿÿI‰AÆFI‹ÆH‹\$hHƒÄ0A_A^A\_^ÃÌL‰L$ H‰L$SVWATAUAVAWHƒì0HÇD$ şÿÿÿI‹ÙM‹èL‹òH‹ñI‹Ğè^MşÿL‹ÈL#N0M‹ÑMÒL‹fH‹~K;<Ô„•   K‹|ÔH‹?K;<Ô„ƒ   H‹H‹GM‹E I‹ÈL‹øM+ø¶F¶9A+ÓuHÿÁE…Ûuë…ÒxÈL+À¶B¶ +ÊuHÿÀ…Òuí…ÉyH‹?ë6H‹KH‹H‰H‹H‹CH‰AHÿNº    H‹Ëè¦(/ I‰>AÆF I‹Æé˜   H‹H;øt-H‹KH‰H‹HH‰9H‹OH‰H‹WH‹HH‰OH‹KH‰HH‰SH‹VJ‹ÒMÉH;FuJ‰ÊH‹FJ‰\Èë/H;ÇuJ‰Êë$J‹DÊH‹J‰LÊH;ËtH‹VJ‹DÒH‹HJ‰LÒH‹Îè®ËÿÿI‰AÆFI‹ÆHƒÄ0A_A^A]A\_^[ÃÌÌL‰L$ H‰L$SVWATAUAVAWHƒì0HÇD$ şÿÿÿI‹ÙM‹èL‹òH‹ñI‹ĞèÊKşÿL‹ÈL#N0M‹ÑMÒL‹fH‹~K;<Ô„•   K‹|ÔH‹?K;<Ô„ƒ   H‹H‹GM‹E I‹ÈL‹øM+ø¶F¶9A+ÓuHÿÁE…Ûuë…ÒxÈL+À¶B¶ +ÊuHÿÀ…Òuí…ÉyH‹?ë6H‹KH‹H‰H‹H‹CH‰AHÿNº(   H‹Ëè'/ I‰>AÆF I‹Æé˜   H‹H;øt-H‹KH‰H‹HH‰9H‹OH‰H‹WH‹HH‰OH‹KH‰HH‰SH‹VJ‹ÒMÉH;FuJ‰ÊH‹FJ‰\Èë/H;ÇuJ‰Êë$J‹DÊH‹J‰LÊH;ËtH‹VJ‹DÒH‹HJ‰LÒH‹ÎèÒÊÿÿI‰AÆFI‹ÆHƒÄ0A_A^A]A\_^[ÃÌÌéã  ÌÌÌé[  ÌÌÌéÓ  ÌÌÌéK  ÌÌÌ3ÀL‹ÒL+ÑL‹ÉIƒÂIÁêH;ÊLGĞM…ÒtM+ÈK‹HÿÀI‰IƒÀI;ÂuíI‹ÀÃÌÌÌH‹H+HÁøÃÌ3ÀL‹ÒL+ÑL‹ÉIƒÂIÁêH;ÊLGĞM…ÒtM+ÈK‹HÿÀI‰IƒÀI;ÂuíI‹ÀÃÌÌÌH‹H+HÁøÃÌ3ÀL‹ÒL+ÑL‹ÉIƒÂIÁêH;ÊLGĞM…ÒtM+ÈK‹HÿÀI‰IƒÀI;ÂuíI‹ÀÃÌÌÌH‹H+HÁøÃÌ3ÀL‹ÒL+ÑL‹ÉIƒÂIÁêH;ÊLGĞM…ÒtM+ÈK‹HÿÀI‰IƒÀI;ÂuíI‹ÀÃÌÌÌH‹H+HÁøÃÌ3ÀL‹ÒL+ÑL‹ÉIƒÂIÁêH;ÊLGĞM…ÒtM+ÈK‹HÿÀI‰IƒÀI;ÂuíI‹ÀÃÌÌÌH‹H+HÁøÃÌ3ÀL‹ÒL+ÑL‹ÉIƒÂIÁêH;ÊLGĞM…ÒtM+ÈK‹HÿÀI‰IƒÀI;ÂuíI‹ÀÃÌÌÌH‹H+HÁøÃÌH‹H‰H‹ÁÃÌÌHƒì(H‹IH…Ét
º(   èe$/ HƒÄ(Ã@SHƒì Hƒa H‹Ù®è¹(   è$/ H‰CHƒÄ [ÃÌÌÌH‹AHƒa ÃÌÌHƒa H‹ÁH‰ÃHƒì(H‹IH…Ét
º(   è	$/ HƒÄ(Ã@SHƒì Hƒa H‹Ù®è¹(   è©#/ H‰CHƒÄ [ÃÌÌÌH‹AHƒa ÃÌÌHƒa H‹ÁH‰ÃÌÌÌÌHƒì(H‹IH…Ét
º@   è©#/ HƒÄ(Ã@SHƒì Hƒa H‹ÙH‹	º   è‰øşÿH‰CHƒÄ [ÃÌÌÌH‹AHƒa ÃÌÌHƒa H‹ÁH‰ÃL‹ÂH‹H‹éÂ  ÌÌL‹BH‹ÂH‹I‰H‹PL‹ I‰Pº(   HÿIH‹Èé+#/ ÌÌÌH‰\$WHƒì Ii@ÿÿ  McHL‹ÑLÈH‹úL#I0H‹IMÉN9DÉu#N9ÉuI‹BJ‰ÉI‹JI‹BëI‹@J‰DÉëN9ÉuI‹ J‰ÉI‹@º(   I‹H‰I‹I‹@H‰AI‹ÈIÿJè¡"/ H‰H‹ÇH‹\$0HƒÄ _ÃL‹ÂH‹H‹é‚  ÌÌL‹BH‹ÂH‹I‰H‹PL‹ I‰Pº(   HÿIH‹ÈéW"/ ÌÌÌH‰\$WHƒì Ii@ÿÿ  McHL‹ÑLÈH‹úL#I0H‹IMÉN9DÉu#N9ÉuI‹BJ‰ÉI‹JI‹BëI‹@J‰DÉëN9ÉuI‹ J‰ÉI‹@º(   I‹H‰I‹I‹@H‰AI‹ÈIÿJèÍ!/ H‰H‹ÇH‹\$0HƒÄ _ÃL‹ÂH‹H‹éB  ÌÌL‹BH‹ÂH‹I‰H‹PL‹ I‰Pº(   HÿIH‹Èéƒ!/ ÌÌÌH‰\$H‰t$H‰|$AVHƒì L‹òI‹øIPH‹ñèmEşÿLiGÿÿ  H‹NIÀL‹F0L#ÀMÀJ9|Áu#J9<ÁuH‹FJ‰ÁH‹NH‹FëH‹GJ‰DÁëJ9<ÁuH‹J‰ÁH‹Gº(   H‹H‰H‹H‹GH‰AH‹ÏHÿNèã / H‹t$8I‹ÆH‹|$@I‰H‹\$0HƒÄ A^ÃÌÌÌL‹ÂH‹H‹éŞ  ÌÌL‹BH‹ÂH‹I‰H‹PL‹ I‰Pº0   HÿIH‹Èé‹ / ÌÌÌH‰\$H‰t$H‰|$AVHƒì L‹òI‹øIPH‹ñèuDşÿLiGÿÿ  H‹NIÀL‹F0L#ÀMÀJ9|Áu#J9<ÁuH‹FJ‰ÁH‹NH‹FëH‹GJ‰DÁëJ9<ÁuH‹J‰ÁH‹Gº0   H‹H‰H‹H‹GH‰AH‹ÏHÿNèë/ H‹t$8I‹ÆH‹|$@I‰H‹\$0HƒÄ A^ÃÌÌÌL‹ÂH‹H‹éz  ÌÌL‹BH‹ÂH‹I‰H‹PL‹ I‰Pº    HÿIH‹Èé“/ ÌÌÌL‹ÂH‹H‹éÊ  ÌÌL‹BH‹ÂH‹I‰H‹PL‹ I‰Pº(   HÿIH‹ÈéW/ ÌÌÌH‹Êº(   éG/ ÌÌÌH‹Êº(   é7/ ÌÌÌH‰\$WHƒì M‹HH‹úI‹º(   I‰M‹I‹@I‰AHÿII‹Èè/ H‰H‹ÇH‹\$0HƒÄ _ÃH‹H‰H‹ÁÃÌÌL‹IMÀL‹ÑK9TÁu&K9ÁuH‹AK‰ÁH‹II‹BJ‰DÁÃH‹BK‰DÁÃK9ÁuH‹K‰ÁÃÌÌÌL‰H‹ÂÃÌH‰\$WHƒì M‹HH‹úI‹º(   I‰M‹I‹@I‰AHÿII‹Èèa/ H‰H‹ÇH‹\$0HƒÄ _ÃH‹H‰H‹ÁÃÌÌL‹IMÀL‹ÑK9TÁu&K9ÁuH‹AK‰ÁH‹II‹BJ‰DÁÃH‹BK‰DÁÃK9ÁuH‹K‰ÁÃÌÌÌL‰H‹ÂÃÌH‰\$WHƒì M‹HH‹úI‹º(   I‰M‹I‹@I‰AHÿII‹ÈèÁ/ H‰H‹ÇH‹\$0HƒÄ _ÃH‹H‰H‹ÁÃÌÌL‹IMÀL‹ÑK9TÁu&K9ÁuH‹AK‰ÁH‹II‹BJ‰DÁÃH‹BK‰DÁÃK9ÁuH‹K‰ÁÃÌÌÌL‰H‹ÂÃÌH‰\$WHƒì M‹HH‹úI‹º0   I‰M‹I‹@I‰AHÿII‹Èè!/ H‰H‹ÇH‹\$0HƒÄ _ÃH‹H‰H‹ÁÃÌÌL‹IMÀL‹ÑK9TÁu&K9ÁuH‹AK‰ÁH‹II‹BJ‰DÁÃH‹BK‰DÁÃK9ÁuH‹K‰ÁÃÌÌÌL‰H‹ÂÃÌHƒì(IÁàH‹ÂIø   rH‹JøIƒÀ'H+ÁHƒÀøHƒøwH‹ÁI‹ĞH‹ÈHƒÄ(éy/ è´#0 ÌÌÌÌH‹H‰H‹ÂÃÌÌH‹H‰H‹ H‰H‹ÂÃH‹H‰H‹ÂÃÌÌL‹BH‹I‰ H‹BL‹I‰@H‹ÂHÿIÃÌÌÌL‰H‹ÂÃÌH‹H‰H‹ÂÃÌÌH‹H‰H‹ H‰H‹ÂÃH‹H‰H‹ÂÃÌÌL‹BH‹I‰ H‹BL‹I‰@H‹ÂHÿIÃÌÌÌL‰H‹ÂÃÌH‹H‰H‹ÂÃÌÌH‹H‰H‹ H‰H‹ÂÃH‹H‰H‹ÂÃÌÌL‹BH‹I‰ H‹BL‹I‰@H‹ÂHÿIÃÌÌÌL‰H‹ÂÃÌH‹H‰H‹ÂÃÌÌH‹H‰H‹ H‰H‹ÂÃH‹H‰H‹ÂÃÌÌL‹BH‹I‰ H‹BL‹I‰@H‹ÂHÿIÃÌÌÌL‰H‹ÂÃÌH‹H‹H‹ÁH‰ÃÌÌÌHAÃÌÌÌÂ  ÌH‹H‹H‹ÁH‰ÃÌÌÌHAÃÌÌÌÂ  ÌH‹H‹H‹ÁH‰ÃÌÌÌHAÃÌÌÌÂ  ÌH‹H‹H‹ÁH‰ÃÌÌÌHAÃÌÌÌÂ  Ì2ÀÃÌ2ÀÃÌ2ÀÃÌ2ÀÃÌH‹ÁÃH‹ÁÃH‹ÁÃH‹ÁÃL‹ÜSHƒì@IÇCØşÿÿÿH‹ÚH‹I‰CI‰KàIƒcè ®è¹8   è0/ @ òKòH0H‹L$PH‰H‰HH‰Hfƒ` HƒÄ@[Ã3ÀH‰BH‰BA AHJI‰@IÇ@   Aˆ ÃÌÌHƒb H‹ÊHƒb I‹Ğé÷‚üÿÌÌÌI‹ H‰ÃÌI‹ H‰ÃÌA‹ ‰ÃÌÌI‹ ‹H‹ÁHƒa ‰HÇA    ÆA ÃH‹ÁÃH‹ÁÃH‹ÁÃI‹ H‰ÃÌH‹ÁÃL‰
H‹ÂÃÌH‹ÁÃL‰
H‹ÂÃÌH‹ÁÃL‰
H‹ÂÃÌH‹ÁÃL‰
H‹ÂÃÌH‹ÁÃL‰
H‹ÂÃÌH‹ÁÃL‰
H‹ÂÃÌH‰|$E3ÉL‹ÚL+ÙL‹ÑIƒÃIÁëH;ÊMGÙM…ÛtSIƒûrHI‹ HƒÁøJÙM;ĞwI;Ès3I‹ÓHƒâşIƒÁL;Êu÷HÁâI‹úH‹ÊHÁéóH«LÒëI‹ IÿÁI‰MRM;ËuîH‹|$ÃÌÌH‰|$E3ÉL‹ÚL+ÙL‹ÑIƒÃIÁëH;ÊMGÙM…ÛtSIƒûrHI‹ HƒÁøJÙM;ĞwI;Ès3I‹ÓHƒâşIƒÁL;Êu÷HÁâI‹úH‹ÊHÁéóH«LÒëI‹ IÿÁI‰MRM;ËuîH‹|$ÃÌÌH‰|$E3ÉL‹ÚL+ÙL‹ÑIƒÃIÁëH;ÊMGÙM…ÛtSIƒûrHI‹ HƒÁøJÙM;ĞwI;Ès3I‹ÓHƒâşIƒÁL;Êu÷HÁâI‹úH‹ÊHÁéóH«LÒëI‹ IÿÁI‰MRM;ËuîH‹|$ÃÌÌH‰|$E3ÉL‹ÚL+ÙL‹ÑIƒÃIÁëH;ÊMGÙM…ÛtSIƒûrHI‹ HƒÁøJÙM;ĞwI;Ès3I‹ÓHƒâşIƒÁL;Êu÷HÁâI‹úH‹ÊHÁéóH«LÒëI‹ IÿÁI‰MRM;ËuîH‹|$ÃÌÌH‹ÁÃH‹ÁÃH‹ÁÃL‹AH‹I‰ HƒAÃH‰ÃH‹ÁÃH‹ÁÃH‹ÁÃL‹AH‹I‰ HƒAÃH‰ÃH‹ÁÃH‹ÁÃH‹ÁÃL‹AH‹I‰ HƒAÃH‰ÃH‹ÁÃH‹ÁÃH‹ÁÃL‹AH‹I‰ HƒAÃH‰ÃH‹ÁÃH‹ÁÃL‹AH‹I‰ HƒAÃH‰ÃH‹ÁÃH‹ÁÃL‹AH‹I‰ HƒAÃH‰ÃH‹H‹H‰ÃÌÌH‹H‹H‰ÃÌÌH‹H‹H‰ÃÌÌL‹ÜWHƒì@IÇCØşÿÿÿI‰[I‰sI‹ğH‹ÚH‹ùH¸fffffffH9AtVH‹BI‰CI‰KàIƒcè ®è¹(   è/ @òNòH H‰H‹L$PH‰HHÿGH‰CH‰H‹\$XH‹t$`HƒÄ@_ÃH&¾T è!€, ÌL‹ÜWHƒì@IÇCØşÿÿÿI‰[I‰sI‹ğH‹ÚH‹ùH¸fffffffH9AtVH‹BI‰CI‰KàIƒcè ®è¹(   èq/ @òNòH H‰H‹L$PH‰HHÿGH‰CH‰H‹\$XH‹t$`HƒÄ@_ÃH’½T è, ÌL‹ÜWHƒì@IÇCØşÿÿÿI‰[I‰sI‹ğH‹ÚH‹ùH¸fffffffH9AtVH‹BI‰CI‰KàIƒcè ®è¹(   èİ/ @òNòH H‰H‹L$PH‰HHÿGH‰CH‰H‹\$XH‹t$`HƒÄ@_ÃHş¼T èù~, ÌL‹ÜWHƒì@IÇCØşÿÿÿI‰[I‰sI‹ğH‹ÚH‹ùH¸UUUUUUUH9AtTH‹BI‰CI‰KàIƒcè ®è¹0   èI/ @NH H‰H‹L$PH‰HHÿGH‰CH‰H‹\$XH‹t$`HƒÄ@_ÃHl¼T èg~, ÌÌÌL‹ÜWHƒì@IÇCØşÿÿÿI‰[I‰sI‹ğH‹ÚH‹ùH¸ÿÿÿÿÿÿÿH9AtMH‹BI‰CI‰KàIƒcè ®è¹    èµ/ ó@H‰H‹L$PH‰HHÿGH‰CH‰H‹\$XH‹t$`HƒÄ@_ÃHß»T èÚ}, ÌÌL‹ÜWHƒì@IÇCØşÿÿÿI‰[I‰sI‹ğH‹ÚH‹ùH¸fffffffH9AtVH‹BI‰CI‰KàIƒcè ®è¹(   è)/ @òNòH H‰H‹L$PH‰HHÿGH‰CH‰H‹\$XH‹t$`HƒÄ@_ÃHJ»T èE}, ÌHƒì(H‹IH…Ét
º(   è/ HƒÄ(Ã@SHƒì Hƒa H‹Ù®è¹(   è­/ H‰CHƒÄ [ÃÌÌÌH‹AHƒa ÃÌÌHƒa H‹ÁH‰ÃHƒì(H‹IH…Ét
º    è±/ HƒÄ(Ã@SHƒì Hƒa H‹Ù®è¹    èQ/ H‰CHƒÄ [ÃÌÌÌH‹AHƒa ÃÌÌHƒa H‹ÁH‰ÃHƒì(H‹IH…Ét
º0   èU/ HƒÄ(Ã@SHƒì Hƒa H‹Ù®è¹0   èõ/ H‰CHƒÄ [ÃÌÌÌH‹AHƒa ÃÌÌHƒa H‹ÁH‰ÃHƒì(H‹IH…Ét
º(   èù/ HƒÄ(Ã@SHƒì Hƒa H‹Ù®è¹(   è™/ H‰CHƒÄ [ÃÌÌÌH‹AHƒa ÃÌÌHƒa H‹ÁH‰ÃHƒì(H‹IH…Ét
º(   è/ HƒÄ(Ã@SHƒì Hƒa H‹Ù®è¹(   è=/ H‰CHƒÄ [ÃÌÌÌH‹AHƒa ÃÌÌHƒa H‹ÁH‰ÃHƒì(H‹IH…Ét
º(   èA/ HƒÄ(Ã@SHƒì Hƒa H‹Ù®è¹(   èá/ H‰CHƒÄ [ÃÌÌÌH‹AHƒa ÃÌÌHƒa H‹ÁH‰ÃH¸fffffffÃÌH¸fffffffÃÌH¸fffffffÃÌH¸UUUUUUUÃÌH¸ÿÿÿÿÿÿÿÃÌH¸fffffffÃÌH¸fffffffÃÌH‹Êº(   é›/ ÌÌÌH‹ÁÃH¸fffffffÃÌH‹Êº(   é{/ ÌÌÌH‹ÁÃH¸fffffffÃÌH‹Êº(   é[/ ÌÌÌH‹ÁÃH¸UUUUUUUÃÌH‹Êº0   é;/ ÌÌÌH‹ÁÃH¸ÿÿÿÿÿÿÿÃÌH‹Êº    é/ ÌÌÌH‹ÁÃH¸fffffffÃÌH‹Êº(   éû/ ÌÌÌH‹ÁÃH‹ÁÃH‹ÁÃH‹ÁÃH‹ÁÃH‹ÁÃH‹ÁÃH‹ÄH‰PSHƒì@H