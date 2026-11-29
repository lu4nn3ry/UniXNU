# Xiaomi Pad 6S Pro \(bai805\)

[bai805/UniXNU-sheng](https://github.com/bai805/UniXNU-sheng)

<div v-pre>

Xiaomi Pad 6S Pro 12.4 uses shared SM8550 support and board-owned storage, input, firmware and power integration. This record describes implementation coverage and the evidence required for each milestone.

æºè®°å½•: [porting.toml](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/porting.toml), `a68ee4ee67cc71792fbf519de7e3e28072c717b5`.

æœ¬é¡µæŒ‰è®¾å¤‡è®°å½•è‡ªåŠ¨ç”Ÿæˆã€‚

| éƒ¨åˆ† | çŠ¶æ€ |
| --- | --- |
| [é…ç½®](#configuration) | `implemented` |
| [å›ºä»¶ä¸å¯åŠ¨](#firmware) | `implemented` |
| [CPU ä¸ä¸­æ–­](#cpu) | `implemented` |
| [å†…å­˜ä¸ DMA](#memory) | `implemented` |
| [å­˜å‚¨ä¸æ ¹å·](#storage) | `implemented` |
| [æ˜¾ç¤º](#display) | `implemented` |
| [è¾“å…¥](#input) | `implemented` |
| [keyboard](#keyboard) | `device-verified` |
| [GPU](#gpu) | `implemented` |
| [bluetooth](#bluetooth) | `device-verified` |
| [usb](#usb) | `device-verified` |
| [ç½‘ç»œ](#network) | `implemented` |
| [éŸ³é¢‘](#audio) | `implemented` |
| [ç”µæº](#power) | `implemented` |
| [é•œåƒç»„è£…](#packaging) | `implemented` |
| [è¯Šæ–­](#diagnostics) | `implemented` |
| [arm64e-os](#arm64e-os) | `planned` |

## é…ç½® {#configuration}

`implemented`

### ç¡¬ä»¶ä¸ä¾èµ–

- SM8550 profile, iPadOS 26.5.2 build 23F84, arm64e sheng\_ipados26\_defconfig and pinned component sources.

### é…ç½®

- board.soc\_source = sm8550; board.os\_profile = ipados-26.5.2-23F84; schema\_version = 2.
- The device owns ShengUfs, ShengHidInput, ShengNovatekTouch and ShengPreflight submodules.

### æ“ä½œæ­¥éª¤

- Read https://unixnu.com/porting/device-repository and https://unixnu.com/porting/records.
- Run ./unixnu defconfig sheng\_ipados26\_defconfig -D ../UniXNU-sheng from UniXNU.
- Run ./unixnu status --json -D ../UniXNU-sheng and review profiles, components, source pins and patch order.

### å¼€å‘ç»éªŒ

- The 24A446 kernel arguments include sheng-keyboard=1, which starts the keyboard cover driver; the 17 and 26 overrides do not.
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
- The 24A446 runtime selects signed Bluetooth userland and sheng-bluetooth=1. Other OS profiles remove the runtime stanza.
- drivers/QcomDwc3 is a submodule. The iPadOS 27 prelink roots add the USB stacks, and its boot arguments add sheng-usb=1 and sheng-aks-sls=3.

### å®Œæˆæ¡ä»¶

- All source pins resolve; every selected component has a record; status shows the intended overrides and patch order.

### å½“å‰èŒƒå›´

- Local overrides can select a different source from the published pin; record the effective source in each verification result.

### ä¸‹ä¸€æ­¥

- Compare the effective status output whenever a profile, source or component selection changes.

### è¯æ®

- `source`: [Implementation and configuration described in this section](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/board.toml)
- `source`: [The sheng-lite=2 profile disables com.apple.iconservices.iconservicesagent in addition to the sheng-lite=1 jobs.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/scripts/check-boot-watchdog-policy.py)
- `device`: [Boot 50d4021e7 with sheng-lite=2 recorded no iconservicesagent PID or associated main-thread wait. Settings opened. All app icon artwork was missing from the photographed Home Screen and Dock. The continuous-HID flip median changed from 15.358 to 9.631 ms and P99 from 43.232 to 46.384 ms.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/reports/ipados27-touch-frame-gaps.md)
  Command: <code>fastboot boot sch4.img</code>. Revision: `fe636ce2c24b5f5ef406e2dc70504d2573f00092`.
- `source`: [On 24A446, iconservicesagent runs on demand with FORCE\_SOFTWARE\_RENDERER=0 and CI\_ENABLE\_METAL\_GPU=0. The stock J820 Jetsam profile sets a 15 MiB inactive hard limit and a 1,224 MiB active soft limit.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/board.toml)
- `device`: [On 24A446 boot 41dcdcce, iconservicesagent PID 168 obtained the Adreno 740 Metal device and created a command queue. Eight completed command buffers contained 149 draws. The kernel recorded 495 paired submissions and retirements with zero replays. No fault or exit of that agent was recorded through the 240-second export.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/reports/ipados27-touch-frame-gaps.md)
  Command: <code>fastboot boot ico4.img</code>. Revision: `1c0d9770f6b3cf8de565ba793146c8d5427b979f`.
- `device`: [On cold-cache boot 41ee75ce, the Home Screen displayed complete Settings and App Store icons. The 56 px Wi-Fi, Battery and About cache variants were transparent. All 488 GPU submissions from iconservicesagent PID 139 retired. Launchd recorded a per-process Jetsam termination after 173.752 s.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/reports/ipados27-touch-frame-gaps.md)
  Command: <code>fastboot boot ico4-lock-fix.img</code>. Revision: `571fcc972a4ea3e8c402183ba98a0a8f67a4750a`.

## å›ºä»¶ä¸å¯åŠ¨ {#firmware}

`implemented`

ç»„ä»¶: `ShengPreflight`.

### ç¡¬ä»¶ä¸ä¾èµ–

- uefi-sheng firmware, stock firmware DTB, GOP handoff, PSCI SMC interface and vendor firmware inventory.

### é…ç½®

- firmware.dsc = Platforms/Xiaomi/shengPkg/sheng.dsc; firmware.config = sheng.
- proprietary-files.txt records input paths and provenance.
- The firmware DSC and FDF embed UniXNU, UniXNUDxe, DarwinBoot, UniXNURamDiskDxe, DiskIoDxe and FAT support.

### æ“ä½œæ­¥éª¤

- Run ./unixnu build firmware -D ../UniXNU-sheng --uefi ../uefi-sheng.
- Record the firmware commit, output FD and handoff memory map before a boot attempt.
- Build the payload, then run ./unixnu bootimg with the firmware DTB. Inspect boot.json ramdisk\_bytes and the required firmware modules.

### å¼€å‘ç»éªŒ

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

### å®Œæˆæ¡ä»¶

- Firmware image builds, enters UniXNU, publishes the framebuffer and preserves the documented memory reservations.

### å½“å‰èŒƒå›´

- Boot-image assembly requires the selected firmware DTB and proprietary input files.

### ä¸‹ä¸€æ­¥

- Capture firmware revision and memory reservations with the next image verification.

### è¯æ®

- `source`: [Implementation and configuration described in this section](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/proprietary-files.txt)
- `source`: [Shared FDT initrd block-device publication; board memory policy remains in uefi-sheng.](https://github.com/UniXNU/UniXNU/blob/8d157ee18ae9c4d518aba28cb3040a84e860dcd1/package/UniXNUPkg/Driver/UniXNURamDiskDxe/UniXNURamDiskDxe.c)
- `host`: [2026-10-26: DEBUG firmware and a 219283456-byte boot image built for the minimal arm64e kernel. DarwinBoot accepts arm64e capability bits. The kernel was relinked with legacy threaded starts, all 103192 fixups were walked, and the source corecrypto HMAC was regenerated after the entry and panic probes. Prior notes report fastboot download and boot returned OKAY; kernel and userspace execution remain unobserved. This handoff only rechecked the existing image SHA-256 against the archived manifest; it did not boot this image. The recorded base revision has uncommitted build changes.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/reports/ipados26-boot-build.json)
  Command: <code>shasum -a 256 ../UniXNU/out/sheng/ipados-26.5.2-23F84/sheng_ipados26/boot/boot.img</code>. Revision: `2ab05c11ae80e8b59dac2d312f627e78cacc0fca`.

## CPU ä¸ä¸­æ–­ {#cpu}

`implemented`

ç»„ä»¶: `ArmCpu`, `ArmDTPlatform`.

### ç¡¬ä»¶ä¸ä¾èµ–

- SM8550 CPU affinities, GIC distributor at 0x17100000, redistributors at 0x17180000, 0x40000 stride and 19.2 MHz timer.
- PSCI uses SMC. All eight CPUs are enabled; the DTS tags cpu0 to cpu2 \(A510\) as an E cluster and cpu3 to cpu7 as a P cluster with unixnu,cluster-type.

### é…ç½®

- dts/sheng.dts includes sm8550.dtsi; shared CPU and interrupt definitions come from the SoC source.
- Kernel arguments select sheng-smp=1 and armcpu-spi-ipi=1.

### æ“ä½œæ­¥éª¤

- Compile the board DTS and inspect enabled CPUs, GIC ranges and timer properties in the ADT.
- Record per-CPU entry, timer interrupts and inter-processor interrupt delivery.

### å¼€å‘ç»éªŒ

- CPU affinity values are hardware identifiers. Enabled CPU count and MPIDR affinities must be checked together.
- GIC register ranges must use translated physical addresses from the hardware tree.
- XNU accepts work interval operations 6, 7 and 8 \(interval start, update and finish\) through patches/xnu/native-work-interval-instance.patch in UniXNU; without a performance controller they only succeed.
- patches/xnu/zzyf-sheng-amp.patch runs the Edge scheduler with the E and P clusters from the ADT; UI work stays on the P cluster and coreduetd is stopped.

### å®Œæˆæ¡ä»¶

- Every enabled CPU reaches its entry checkpoint and timer/IPI handling works on each enabled CPU.

### å½“å‰èŒƒå›´

- CPU selection and frequency policy are board inputs; SoC topology describes all cores.

### ä¸‹ä¸€æ­¥

- Attach per-CPU and interrupt observations for the selected firmware and image.

### è¯æ®

- `source`: [Implementation and configuration described in this section](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/dts/sheng.dts)
- `device`: [Boot da1dbd496 recorded 6,680 exact SpringBoard samples with CPU IDs, 6,679 ready Arm PMU readings, 8,485 DVFS windows and main-thread Mach wait durations. The five busy long flips had maximum votes in all 82 governor windows. A synchronous XPC wait involving iconservicesagent overlapped 4.444 seconds of a flip gap.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/reports/ipados27-touch-frame-gaps.md)
  Command: <code>fastboot boot sch3.img</code>. Revision: `948a8b8696e56c0ab74a4a1ee22753744ea462e3`.

## å†…å­˜ä¸ DMA {#memory}

`implemented`

### ç¡¬ä»¶ä¸ä¾èµ–

- Handoff DRAM at 0x80000000 with size 0x80000000; splash reservation at 0xb8000000 with size 0x2b00000.
- Payload owned-memory request is 0x130000000. Device DMA requires controller stream IDs, address widths and ownership.

### é…ç½®

- device\_tree.source = device:dts/sheng.dts; include\_dirs = \[soc:dts\].
- payload.adt.owned\_memory\_size and firmware reservations describe separate allocations.

### æ“ä½œæ­¥éª¤

- Compare firmware RAM ranges, reserved regions, DTS ranges and ADT memory-map entries.
- Check DMA buffers against controller address width, cache policy and SMMU mapping before submitting work.

### å¼€å‘ç»éªŒ

- The sheng WLAN node exports the wlan ADT name used by wifid matching. It adds service-discovery metadata to the shared DTS; DRAM reservations and DMA resource ownership continue to use the existing board and controller descriptions.
- Physical register translation and CPU virtual mappings have different purposes. Preserve physical resource ranges in hardware descriptions.
- GPU and UFS use different SMMU instances and stream assignments.
- The DTS carries each CPU's cluster type for the ADT \(see the cpu area\).
- The GPU memory host fixture uses the current trace and task-role interfaces. Image backing reuse and deferred physical release are bounded by the Metal runtime; foreground placement and room-worker allocations can still overlap.
- The exported Bluetooth node carries transport encoding and baud as little-endian u32 properties; its runtime MAC address is derived from the chosen platform identity.

### å®Œæˆæ¡ä»¶

- All handoff regions are accounted for and each enabled DMA engine accesses its allocated range with the documented cache policy.

### å½“å‰èŒƒå›´

- The DTS declares the current handoff window and splash region; memory sizing requires the selected firmware map.

### ä¸‹ä¸€æ­¥

- Record the firmware memory map and each DMA consumer when changing reserved memory.

### è¯æ®

- `source`: [Implementation and configuration described in this section](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/dts/sheng.dts)

## å­˜å‚¨ä¸æ ¹å· {#storage}

`implemented`

ç»„ä»¶: `ShengUfs`, `VirtioMmioBlock`, `RamBlock`, `VerifiedRoot`.

### ç¡¬ä»¶ä¸ä¾èµ–

- UFS host 0x01d84000/0x3000; PHY 0x01d80000/0x2000; GCC base 0x00100000.
- GCC AXI, AHB, UniPro, symbol and PHY auxiliary branches; power domains and firmware link state.
- Apps SMMU at 0x15000000, UFS stream 0x60, context-bank ownership, DMA width and cache maintenance.
- LUN 0 uses 4096-byte blocks; userdata spans LBAs 3094592 through 64007162.

### é…ç½®

- iOS 17 uses CONFIG\_XNU\_NATIVE\_UFS=y. The 23F84 source adapter uses the deferred source archive with native-source-storage=1 native-ufs-root=1; do not also install the old personality.
- userdata defines OS and SystemOS windows. 23F84 payload.adt.root\_match\_volume\_uuid = 546DFF4A-4172-4026-9F1B-7FDAD45F3D2E.

### æ“ä½œæ­¥éª¤

- Read https://unixnu.com/porting/ufs with this storage record.
- Inspect clock enables, power state, HCE/HCS, link state, request-list base and SMMU mappings before changing controller ownership.
- Validate SCSI capacity and GPT reads, then publish root windows and mount the configured root UUID.
- Verify persistent Data writes on the documented Data allocation with a recovery image available.

### å¼€å‘ç»éªŒ

- ShengUfs also owns the apps SMMU stage 1 windows for the display bank \(sheng-dpu-scanout\) and the WiFi endpoint \(sheng-wifi=2 or more\); both are off by default.
- An idle AHB branch may report CLK\_OFF with hardware gating enabled. Check enable and gating bits together.
- SMMU bypass still has address-width constraints. Validate every DMA range and context-bank assignment.
- ShengUfs contains controller access, GPT/window parsing and sheng Data/log policy. Reuse each layer according to its inputs.
- iPadOS 26 source-interface build: ShengUfs and all 15 public IOStorageFamily 337.100.1 compilation units produce arm64e iOS 26 objects. Verified-root policy flags remain enabled; four root-path host suites pass ASan/UBSan.
- The Wi-Fi SMMU window is now 128 MiB: the mainline firmware/CE/DP allocation exceeded the previous 48 MiB window on device; stream ownership and 32-bit IOVA base remain unchanged. The display bank's TCR2 SEP field \(bits 17:15\) is set so IOVAs with bit 31 translate. The userdata reserve past the log and its export region is readable through native\_ufs\_import\_read and is never written by the driver.
- scripts/policies/ipados-\* carry the signed root-policy headers \(manifest.header.bin, trusted-key.bin, verification.json\) of each OS profile; the kernel archives pass scripts/policies/&lt;profile&gt; to build-sheng-source-storage.py with --policy-dir, and the full block tables stay local inputs of the userdata image., and .gitignore keeps scripts/policies/\*\*/\*.bin tracked under the global \*.bin ignore.
- ShengUfs runs up to 32 commands at once: the request list sits on a write-combined page of its own \(as Linux's coherent DMA memory on this non-coherent stream\) and slot s uses entry s; without that page 16 slots use the even entries of region A. Completion takes the controller interrupt \(GIC SPI 265, UTRCE, UTRD interrupt bit\) and wakes only the slots whose doorbell bits cleared; a wait polls for 200 us, then sleeps. Page-aligned buffers are read and written by DMA through a PRDT of up to 1 MiB per command. A full slot pool hands a freed slot to its oldest waiter.
- The link runs HS-G5 Rate A on two lanes in FAST mode as the boot firmware left it \(PA\_TxGear and PA\_RxGear 5, PA\_PWRMode 0x11\). sheng-ufs-bench=1 runs, before the boot goes on, the read tests of the Linux reader's ufsbench on the same LBAs of the root image, compares zero copy with the data-area path, prints the results into the message buffer and restarts into fastboot. scripts/linux-ufsbench.py runs the same tests on the same LBAs under the mainline Linux reader, unattended; scripts/compare-ufsbench.py compares the two.
- NativeRamBlock serves direct Data requests without its gate: reads take no lock, a write holds its page range and the flush lock shared and commits its bits under one lock, a flush holds the flush lock exclusive. A synchronize with no write since the last flush sends no command.

### å®Œæˆæ¡ä»¶

- Host: register, clock, link and SMMU facts match the board inventory.
- Reads: SCSI capacity, GPT and known blocks are correct; OS/SystemOS windows stay within userdata.
- Root: the configured volume mounts and launchd starts. Persistence: writes survive reboot within the allocated Data region.

### å½“å‰èŒƒå›´

- The SoC DTSI exports host and PHY ranges. GCC and UFS SMMU handling currently use constants and operations in ShengUfs.
- The root transport uses a polled request slot. Its firmware adoption path requires a usable existing request list.
- 23F84 now has deferred source storage registration, original IOStorageFamily/APFS loading, signed policy sidecar handoff and build selection. These latest changes have not been built or run: the user explicitly stopped testing. Runtime class/interface compatibility, root mount and persistence remain unqualified. See reports/ipados26-source-storage-runtime.json.

### ä¸‹ä¸€æ­¥

- Record clock/PHY/reset initialization ownership and the SMMU stream before adapting this driver to another board.

### è¯æ®

- `source`: [Implementation and configuration described in this section](https://github.com/UniXNU/ShengUfs/blob/e2b32cc429e8cf1501161c1d8c517f8994ceb9b2/NativeUfs.cpp)
- `host`: [Source-interface compile audit with uncommitted workspace changes; source and object hashes are recorded. Link/runtime/edge qualification remain false. Historical device results in this area apply to iOS 17.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/reports/ipados26-source-drivers.json)
  Command: <code>cd ../UniXNU &amp;&amp; python3 scripts/build-sheng-source-drivers.py --tree out/sheng/ipados-26.5.2-23F84/sheng_ipados26/tree --device ../UniXNU-sheng --storage-source out/driver-sources/IOStorageFamily --hid-source out/driver-sources/IOHIDFamily --with-storage-family</code>. Revision: `2ab05c11ae80e8b59dac2d312f627e78cacc0fca`.
- `device`: [Every read test \(4 KiB to 1 MiB, queue depth 1, 8 and 32, random and sequential\) matches or exceeds the mainline Linux 7.2 ufshcd-qcom driver on the same tablet; worst ratio 1.013 \(4 KiB at queue depth 8\). 1000 zero-copy reads match the data-area path.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/package/SourceStorage.cpp)
  Command: <code>boot with sheng-ufs-bench=1 and read the UFS log; ufsbench on the Linux reader over the same LBAs; three runs each</code>. Revision: `fd420df000f43213d9cd019725abff0849c98c72`.

## æ˜¾ç¤º {#display}

`implemented`

ç»„ä»¶: `GopFramebuffer`.

### ç¡¬ä»¶ä¸ä¾èµ–

- UEFI GOP framebuffer, stride, pixel format, splash reservation and board panel/backlight controls.

### é…ç½®

- Select GopFramebuffer; CONFIG\_XNU\_NATIVE\_LEGACY\_DISPLAY=y; artwork-display-gamut = sRGB.
- sheng-vsync=120 requests board display timing.
- sheng-dpu-scanout=2 lets the display pipes fetch the compositor surface through a stage 1 window of the display bank \(TCR2 SEP 7\); off by default. The flip waits for the GPU fence of the frame \(always on\).
- sheng-backlight=1 starts the backlight driver; sheng-backlight-control=0 leaves out backlight-control and the AppleARMBacklight metaclass answer.

### æ“ä½œæ­¥éª¤

- Verify GOP address, dimensions, stride and pixel layout before enabling presentation.
- Build the late display archive with the selected OS ABI records, then check display publication and frame presentation.

### å¼€å‘ç»éªŒ

- The GENI I2C core also moves buffered transfers of any length for the keyboard cover; the backlight register transfers are unchanged.
- iPadOS 27 reads the nits range from IODisplayParameters.BrightnessMilliNits and sets brightness-nits as signed 16.16. CoreBrightness needs backlight-marketing-table and backlight-calibration-parameters to create the display. BrightnessControl reads LmaxProduct as 4 bytes of 16.16 and LmidProduct and LminProduct as numbers; a zero LmaxProduct makes every slider position the maximum. iPadOS 17 uses brightness and FadePeriod; the service accepts both.
- ADT vmm-present makes MobileGestalt answer IsVirtualDevice, and iPadOS 27 CoreBrightness then selects VMBLControl, which drops every brightness request. AMFI and many frameworks need the answer, so UniXNU scripts/appsync/BacklightMode.m changes only backboardd: initBLControl: gets mode 1 instead of 3.
- The board archive records SmmuBypass.h and AppsSmmuLock.h from the resolved board package directory as Bluetooth build dependencies.
- The 24A446 display adapter declares fixed original targets. XnuPrelink relocates BTI/B stubs after native segment placement; a cached native-slide value is no longer used. The 2026-11-02 device log showed the unrelocated constructor branch jumping to 0xfffffff00dbb4c74 instead of 0xfffffff00a288c74, an excess of 0x392c000.
- The display source and ABI binding are selected independently from the physical panel configuration.
- The board configuration declares sRGB for the current 8-bit framebuffer path.
- scripts/build-gop-legacy-display.py also builds the board driver objects in the display archive, including the ADSP, IPC router, FAT reader and battery manager.
- With sheng-dpu=2 DisplayTimingProbe reads the VIG 0 and 1 pipes, CTL 0 and the tear checks; sheng-dpu=3 also rewrites the pipe addresses and times the flush latch \(5.4 ms, no start needed: the panel refreshes by itself\).
- Direct scanout: the compositor submits a swap when the command buffer is scheduled, so the flip waits until the GPU wrote the frame; the wait removes the flicker \(content changes of the shown surface fell from 808 to 2 per run\). Direct scanout needs the 8-bit BGRA framebuffer.
- The GENI I2C core also moves 1 to 8 byte writes and 1 to 4 byte reads \(the audio amplifiers use 32-bit registers\); the backlight keeps its 8-bit transfers.
- The legacy display builder now refuses arm64e/iOS 26 before reading original ABI addresses. Its existing use of kernel\_target.TRIPLE does not qualify the iOS 17 class layout for 23F84. Source input transport compilation is independent of this builder.
- The 24A446 adapter creates a BGRA IOSurface through the original IOSurfaceRoot factory, checks allocation and geometry, and transfers its reference to the family default-surface field. The void create\_default\_fb\_surface slot is invoked by the original start method.
- build-gop-legacy-display-27.py reads the device checkout from UNIXNU\_DEVICE \(set by the release\) before the sibling directory name, so a checkout under any name works., and the HID source is the tree pin \(refer/IOHIDFamily of the feed\) instead of a hand-placed driver-sources copy.
- The 24A446 board archive resolves QcaBluetooth from the assembled tree before the device fallback, matching the selected runtime component.
- The late probe starts USB through the weak sheng\_usb\_probe, and the board package build compiles QcomDwc3.

### å®Œæˆæ¡ä»¶

- A known frame appears with correct geometry and colors, then userland presentation and backlight controls work.

### å½“å‰èŒƒå›´

- The late display builder needs qualified prelink candidates and ABI records. A timing request requires a measured presentation result. The 24A446 default-surface adapter still requires a hardware boot result.
- On iPadOS 27 backlight off on sleep is not verified. The range of 2, 140 and 500 nits is not measured and only sets the slider's scale.

### ä¸‹ä¸€æ­¥

- Record frame timing, pixel format and presentation evidence for each image used to qualify display.
- On iPadOS 27, verify that sleep turns the backlight off.

### è¯æ®

- `source`: [Implementation and configuration described in this section](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/package/LegacyDisplayProbe.cpp)
- `source`: [The diagnostic ring timestamps VSync timer arms, sends, idle stops, late ticks, starts and refresh-rate reports.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/package/LegacyDisplayProbe.cpp)

## è¾“å…¥ {#input}

`implemented`

ç»„ä»¶: `ShengHidInput`, `ShengNovatekTouch`, `QcomGeniSpi`.

### ç¡¬ä»¶ä¸ä¾èµ–

- Novatek NT36532 sensor, GENI SPI controller, pin configuration, reset/interrupt lines, firmware and touch coordinate geometry.

### é…ç½®

- Select ShengHidInput, ShengNovatekTouch and QcomGeniSpi; sheng-touch=4 and sheng-touch-hid=1 select board integration.

### æ“ä½œæ­¥éª¤

- Read TouchBoard.h and verify the SPI clock and mode against the controller setup.
- Validate protocol reports, contact tracking and coordinate orientation before publishing HID events.

### å¼€å‘ç»éªŒ

- ButtonProbe retries the PMIC interrupt setup up to four times; a failure records the failing command in B err.
- backboardd caches the event service's usage pair when it first sees the service, and drops every touch if that pair is not 0x0d/4. The DriverKit driver writes 1/6 and registers the service, so HidInputProbe checks every 2 ms until the service has been registered for 10 s.
- The shared SMMU fixture adds UART14 stream 0x423 beside touch without modifying its route and accepts a 64-bit DMA buffer address.
- The arm64e HID adapter uses the same fixed-target stub contract as the display adapter. Host verification checks all 51 IOHIDFamily stub destinations after fileset placement.
- Controller transfer logic, sensor protocol and board sensor geometry are separate inputs.
- Track contact IDs across movement and lift events; a register read alone covers only transport access.
- sheng\_buttons\_press\(\) holds a button mask for a given time through the HID sink, for unattended tests \(the audio lock sound test uses it\).
- iPadOS 26 source-interface build: IOHIDDevice reports and independent touch/button, GENI SPI, Novatek and firmware archives compile. Four host model suites pass ASan/UBSan. The source path does not patch a foreign vtable.
- On arm64e the event driver's vtable is copied and every slot is re-signed with the 220 discriminators read from the 24A446 kernelcache; each slot is checked against the original table first, and AppleUserHIDEventService, this device's event driver, takes the copy as well. A search over 16-bit values can accept a second discriminator with the same 24-bit signature and stops touch events.
- With latency capture enabled, the HID input path records the time of each touch report handed to the event driver; these times bound the analysed touch windows. Contact IDs and coordinates are not recorded.

### å®Œæˆæ¡ä»¶

- Touches map to the display, simultaneous contacts keep stable IDs, release events arrive, and buttons produce expected HID reports.

### å½“å‰èŒƒå›´

- Sensor firmware and board dimensions remain sheng inputs.
- 23F84 HID linking/startup and edge gestures remain unqualified. Apple IOHIDFamily 2238.120.5 omits event-type/struct headers and the complete device build needs private reporting/analytics dependencies.

### ä¸‹ä¸€æ­¥

- Attach contact and orientation observations when firmware or geometry changes.

### è¯æ®

- `source`: [The joint latency capture exports vsync tick events and CPU frequency windows alongside HID report times. Exact user-stack samples are marked with peer -2.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/package/BootDiagExport.c)
- `host`: [Host replays cover adjacent-key taps, bottom-edge tip-down coordinates and four- and five-finger pinches with stable IDs.](https://github.com/UniXNU/ShengNovatekTouch/blob/3b44b1b7603eaadae942ea44ddc51bdcc48ad060/Test/touch-core.c)
  Command: <code>python3 scripts/check-touch-host.py</code>. Revision: `3b44b1b7603eaadae942ea44ddc51bdcc48ad060`.
- `source`: [Implementation and configuration described in this section](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/package/TouchBoard.h)
- `host`: [Source-interface compile audit with uncommitted workspace changes; source and object hashes are recorded. Link/runtime/edge qualification remain false. Historical device results in this area apply to iOS 17.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/reports/ipados26-source-drivers.json)
  Command: <code>cd ../UniXNU &amp;&amp; python3 scripts/build-sheng-source-drivers.py --tree out/sheng/ipados-26.5.2-23F84/sheng_ipados26/tree --device ../UniXNU-sheng --storage-source out/driver-sources/IOStorageFamily --hid-source out/driver-sources/IOHIDFamily --with-storage-family</code>. Revision: `2ab05c11ae80e8b59dac2d312f627e78cacc0fca`.
- `device`: [Boot 532856a9 retained 6,195 HID report timestamps. The median interval between reports was 8.334 ms.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/package/TouchProbe.cpp)
  Command: <code>fastboot boot sch1.img</code>. Revision: `8fcf9a4e0f3c5a23a820f85fd25189e2c7e83f87`.
- `device`: [Five fingers retained distinct IDs through a 250 ms pause. All 57 rapid typing contacts released. Both App Switcher gestures failed and rapid taps sometimes selected alternate characters.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/reports/ipados27-touch-frame-gaps.md)
  Command: <code>fastboot boot sch2.img</code>. Revision: `8ec842f38c21ef1d73e12000fae16df7442e0c73`.

## keyboard {#keyboard}

`device-verified`

### ç¡¬ä»¶ä¸ä¾èµ–

- Nanosic WN8030 keyboard controller on I2C9 \(QUP2 SE1 at 0x884000, client 0x4c, GIC SPI 583\); interrupt GPIO 62, reset GPIO 58, sleep GPIO 57, status GPIO 56, supplies vreg\_l12b\_1p8 and vreg\_l13b\_3p3, from sm8550-xiaomi-sheng.dts of https://github.com/ianchb/sm8550-mainline.
- Lid and tablet-mode hall sensors on GPIO 171 and 172, active low.
- The controller RAM image nanosic/MCU\_Upgrade.bin pinned in proprietary-files.txt.
- SmartCoverServiceFilter.plugin and the IOHIDFamily-2238.120.5 event driver of iPadOS 27.0.1 \(24A446\).

### é…ç½®

- sheng-keyboard=1 starts the driver. sheng-keyboard-khz selects 1000 \(default\), 400 or 100 kHz; sheng-keyboard-backlight sets the backlight from 0 \(default\) to 100.
- The supplies use active TCS 2 of the apps RSC under AppsSmmuLock, as the microphone and USB rails do.
- The iPadOS 27 build compiles KeyboardCover.cpp with the source interface command of NativeHidInput and embeds the pinned image.

### æ“ä½œæ­¥éª¤

- Run scripts/extract-files.py --section Keyboard before building.
- Run scripts/check-wn8030-host.py and scripts/check-geni-i2c-host.py.
- Boot with the cover attached, type, use the touchpad, fold the cover behind the tablet, close it and detach it, then read the K row of the boot log.

### å¼€å‘ç»éªŒ

- The boot ROM answers id 0xc8 in state 0, takes a 65-byte header \(state 1\), 99 data blocks of up to 503 bytes, a verify command \(state 3\) and a boot command. The image header's ram\_code\_checksum is the byte sum of the 49756 code bytes; the header command carries their 32-bit word sum.
- Controller frames start with 0x57 and byte 3 names the content: report 5 keyboard, 6 consumer, 0x19 touchpad, 0x22 to 0x24 vendor messages \(0xa2 attach state, 0x64 accelerometer, 0x24, 0x31 and 0x32 authentication\).
- SmartCoverServiceFilter matches a service whose usage pairs include Touch Pad, Finger and Keyboard and whose transport does not contain test, and it needs SurfaceDimensions. IOHIDDevice lists only Application and Physical collections as usage pairs, so the fingers are Physical collections of one device.
- The event driver's SurfaceDimensions conversion handles only centimetre units \(0x11\); the touchpad X and Y extents are 9.35 and 5.55 cm.
- Keyboard Power \(page 7, usage 0x66\) as a feature and an input element sets KeyboardEnabled, which decides whether the system shows the on-screen keyboard.
- Every I2C transfer runs from the engine interrupt. The keyboard thread sleeps until a controller, hall or engine event or the 12 s keep-awake deadline.
- The controller's touchpad Y grows toward the hinge; the driver sends 2031 minus Y.
- SmartCoverServiceFilter aborts backboardd \(index past the end of the hand event's children\) when a touching contact with Touch Valid 0 is the last child. The driver sends such palms as lifted.
- While a finger moves, the controller sends about 20 touchpad frames per second at both 100 kHz and 1 MHz.

### å®Œæˆæ¡ä»¶

- Keys, consumer keys and the touchpad reach iPadOS, with touchpad gestures from SmartCoverServiceFilter.
- Folding the cover behind the tablet or closing it releases input and shows the on-screen keyboard; attaching and detaching create and remove the device.

### å½“å‰èŒƒå›´

- The pointer hitches about once a second while moving; the cause is not known.
- Cover authentication needs the devauth trusted application and is not implemented; its requests stay unanswered.
- The tablet accelerometer is not available, so only the hall sensors gate input, not the hinge angle.
- The keyboard plug-in property of the battery manager \(Xiaomi property 0xe4\) and the mic mute LED are not sent, and the backlight is a fixed level.
- Controller suspend and resume are not implemented.

### ä¸‹ä¸€æ­¥

- Find the cause of the pointer hitch.
- Implement authentication and controller suspend and resume.

### è¯æ®

- `source`: [Implementation and configuration described in this section](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/package/KeyboardProbe.cpp)
- `host`: [2536 codec checks pass under ASan and UBSan. For the pinned image the header command and the first and last data commands match the script's own encoding of the boot ROM structures \(99 blocks, 49756 code bytes\).](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/scripts/check-wn8030-host.py)
  Command: <code>python3 scripts/check-wn8030-host.py</code>. Revision: `87dd80c2de24d40a5038e4d73f2ce444e23de84c`.
- `device`: [iPadOS 27.0.1 \(24A446\) with appsync=1: the image loads in 586 ms at 1 MHz, attach creates the HID device, typing, Caps Lock, the touchpad and its pointer and scroll gestures work, folding the cover behind the tablet disables input, and the buttons arm \(B st=3\).](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/package/KeyboardProbe.cpp)
  Command: <code>fastboot boot boot.img</code>. Revision: `87dd80c2de24d40a5038e4d73f2ce444e23de84c`.
- `host`: [3185 checks pass under ASan and UBSan, including 67- and 513-byte writes and 68-byte reads through a 16-word FIFO model.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/package/tests/geni_i2c_host.c)
  Command: <code>python3 scripts/check-geni-i2c-host.py</code>. Revision: `83e43ef798df30a889a3cea76d6393a962d35d77`.

## GPU {#gpu}

`implemented`

ç»„ä»¶: `Adreno740`, `AdrenoMetal`, `AirNir`, `Sm8550Platform`, `AdrenoPM4`, `AdrenoFirmware`, `ArmSmmu4K`.

### ç¡¬ä»¶ä¸ä¾èµ–

- A740 GPU/GMU registers, GPU SMMU streams 0/1 and GMU stream 5, signed ZAP firmware and board power votes.
- Turnip, metal2vulkan, AIR translation and the selected OS GPU/Metal ABI.

### é…ç½®

- Select Adreno740, AdrenoMetal and AirNir; shared SM8550 operations arrive through component dependencies.
- Board scripts combine shared GMU code with package/ShengGmuVotes.c.
- sheng-gpu-preempt defaults to 2: requested high priorities use ring 0, normal/low work uses ring 1. Mode 1 sends only low/background to ring 1; mode 0 selects one ring.

### æ“ä½œæ­¥éª¤

- Qualify power, firmware, SMMU and GMU startup before command submission.
- Check memory mapping, command completion and a known rendered image before staging the Metal plugin.

### å¼€å‘ç»éªŒ

- Each ring restores its executed page-table snapshot, saves GMEM and runs the SRAM postamble. GMU keepalive covers restore-register writes through the incoming WPTR update; board writes retry AHB-fence drops.
- The shared process queue keeps FIFO across priority changes. Current live Metal requests determine priority, with task GPU role selecting foreground or background.
- All AdrenoMetal clients use one sample by default; NATIVE\_METAL\_SINGLE\_SAMPLE=0 preserves a process's requested sample counts. The frontend implements heap aliasing, swizzles, mip/slice copies, function constants and callbacks, specialized link names, backing-allocation statistics, queue capacity and full viewport/scissor arrays.
- Writable same-user caches cover frontend, runtime and Turnip IR3 artifacts; restricted clients use private caches. Normal builds enable Mesa disk caching and apply the recorded vendor patches.
- The optional sheng-wallpaper-freeze=1 mode retains a Poster renderer's first completed large IOSurface draw and parks later runtime commits. PosterBoard and compositor clients keep running. Event 60 identifies the completion boundary and parked commands.
- The current sheng iPadOS 27 image boots and accepts touch interaction, and shader priming covers 280 of 280 selected libraries. Foreground and room-worker 64 MiB allocations still overlap. Focused latency capture retains full-width runtime memory phases, command and pass timings, paired callbacks and allocation roles. GPU pixel collection and per-frame content scans are disabled.
- The kernel GPU ring keeps submission, retirement, display arrival, fence, latch, build identity and the render server's render, encode and completion thread identities; client processes forward nothing else. The decoders read only these records and write touch-window subsets.
- check-gpu-trace.py checks that Turnip's GMEM swap trace \(passes, transfers, attachments\) leaves only the render server, and the kernel store keeps events 36, 37 and 44.
- AdrenoMetal carries 25 patches over metal2vulkan 963f0e64. The lowering thread, commit submission and pipeline warm pass are off by default and sheng-metal-flow=1 enables them for testing. They showed no measured frame rate gain, and one of four boots with them stopped€Rã»ë×ÍÏ›/RF»ˆıGµ¿©Yv¹t4Œm´‚;“ê³uKÚœë\¹£|
÷CƒHÜpÄOî=ÀrX¦Dnd¹#—á©³3klê‘Û0ÈÁ.e\	ÍD5Ë‰[“`Ó@‡¨}Mú Sç)M˜Íªİ¸õ¸¢<}«ÿğlî?XñÓwîãp8tApºØQ2ŒÄ±íŸs°!§ì&¦^†4ß45mr«¡óİÈ-²‘n¨ÅPõïrÇ¦Ì#”÷Zlê›àÇ#¼½4º.3iv˜²à3BÙÖ`;a[¡5s°Q²@ã³›°‡áÃ¶Ô4'SWÑ_›wİØÏ©èÅëçÑœËîàİW	Û‰ğAœ5(™$˜më-Ì¥Äápg^$GlûZ”(ZÏYÉİOŞ¡,TËéÃó¨ù-›²éèÁ˜rdòÊÇ‘ë°õŠ¤¥6óËÏ1Aú4(ø	NÕ÷¸àÍÅw¡œÙßîLCN›Ö7QÈØLo¨‹š–ìG¶™î‡İtÚ”„lˆè­~Î­Æ´÷6´×8¦,l“ImÖ´hof[0'©3¦7ùNZ“ °ò“OŞ&ĞğXÛÀ“Çø¸óíu¿LMçH_ã©I#EçĞÄÜíÊ„9_ç(xP²X,iˆÔ£M~fÒ°©*·OÔúçÀş1¥½ÜÀCªùvÿ…?õ‘6eÂÃ£GCÙØBe‚Jºğ%xïæ.c7F»waşèÀRˆ’­MC 	uÌ¯¹‹H3ÎcÛ‹nmÏ"`zª¦ÙãùìÃ…ØSƒF¥ÎùBËØK	ùHM6ö“X<d½“¾‚PÒÄº`inhaj†m57ùÏˆpêûyS>9ˆYÚ&¾S’Ç‘-7m´)	s¿¢¯
²("úĞFõ.Â+f¸Šnƒ™8®ªã}4M@6Uº ¦á•^ƒµ÷q‚ïXö¿O¦¨„GˆÄ‹Fåß%;‚Í0¶³Õ`‹[±C›°Á}ââ-²)½ÇC˜-7ªY`rÒoüÊW+XµÔ˜ì0Â½9dƒ·¡È—Íæ3=Ÿ³ğQŸM(âÚğ½eJ:”J&„1ãCCŸÜ·e†&ÜG{¨®Uô>ğéÄ³ëêøàjmÚüÿé¿ø×øÅ×ÿêgÛÅ•Â´?‚*áÎb\<‚ŸáşÅ>«ã¹bõÑ|Ò¶®q@z4Å„	a¬u “ßüÿñíâğg!ÿàşä|íoş¥?}ëG/¼÷ş{Æ“´íÏIêüäGôh¢ï£H?~”Æ~”5¤=ñ±'üÕW^üñWÿÖ_ûÜkŸâğëßøÎçß{°¾ôéÏ|w_¸ƒÃanÂ¦ziãœgöb¢~€3ïïø±‹1ï„8ÔÂØ°;6V=Ï9¥~&¿ÔÌ<şx\ñæßµ·ï}ğÒ×¿ñ}îµOqxç©g^üü³Ïã¥çŸÀã·.zİ$‹–QY­G¿
Pr¿¥çæõ8¾“äN ;!—°¿¸ &ĞÓ‰»«¡ÁÇÕ­ğŒéÇ»;ŠGoxáã×øáOŞC­õÅNŞ¿ªö©Wïà±ËC×Õ~×œ¨Ö˜Û,!÷hëğŠl«ÍVgœcçDd+—zibShïÕÑ	^v†â™™QµéCuÎËB–5f!s±å<@ë’—g„œĞÎÇ.xî™Çñ½?½g¸ãñ[‡­¡æ…œB‘|¥lâä3£=Ög²ç©5rLPkÑ;…¶cN6Ä!Îš4ÿ,ª·ü¦%ŠØæ<Ê¼QızOû—¥,6p ”œ`Š‰8ô„D,ÆõÜ¬!!À#;Ùí§:·ïêĞMhËô~ğ;Óº#OégmüwÁhSFt-jÙ²ûÆ;¯-qØ)'Ä¡¥®WO9CÊs .„G‹¬”J¸¤¦°,2dcN®‘¨Hÿ¥œ_dËÙ§]Óš¡QŸ…2XÕY›Ü½gÒî>>IÍæB^,Ö©¥if•xpÄÃ9âî¨ÉÍ›{`?&XêÚ3¥·èNÿ“ T‡]»ó©ÙîwÈdrÒØÌÊo/ÆµJŠî}xÎİ7\éÈÕÖCˆC…,tBƒ´Fû#ˆÃ—H'\ÂÔ"cÍò$5j¥š3¶(^;ò±ñÍ»ÔyGjrú I`áx¢VF¯8Gíû¡Äa9C.fşòhâĞ°Á³d[ğEkX°F06ÀÌ]ÔïÍ 'áhÓ
3×g mÑ¨/D0´¦o5É7Ôô9âPYlˆC(Ñ°ÁG‡5çñ< ‘’°-›ïòxíùéÑdŒÅá æ÷°ë¾xİ7Aaƒò!@ÏĞU}ÚŸ„ıhâ°ìM,ì.|HéÀİ£‰CçÀxsX.…B±¤òì˜pëüğN>¤ThÚÂ=+:HÔfN>ÁŞCO?ÅÙ×ülÄaÈb‡(>¸^ñ“{÷ûz%mîQ$¬Fd‰,?²ÖÌ|Ÿ¸©¹&­œÛ–•	î¨-5ç;=¯î)´4§Ü‡ŞìSóÃ)q(^xúöQ\]¸º®øé;÷G#Õ8œáV(c ıè€?ÍPJ¾nB´&DlÀ5¦iîYØ3cç„ÓLÚ¬ûÈq—£®£Ü¨ÕóQİ÷4{so˜Ğ)qèî¸º®XgD#l±‡‡)´Åêgë¼åàQÌ¡WÛ;Æm×£hÜ–ØSÛB±=h¤™0áSBQÛ¸@+PõÎ½ZG;O‰Ñ½„`mğmàÓ{âp±^¤wLÚ§"³“ƒ-L[#ş,…ÅşÈ,fa9ÙÀ}3ÈEk-±™VtŒ»9±çÉC3?0útßğëÍ5
.ƒ14¦U ŒzÖ^m6&Úw¼ñe åú†8,<%{+ğ˜FAËˆ‹M‚c[?(Â4G+Í„lZÈ»áœã9ü§-¼“)ƒ«V¬3œ{+eœ¨"Zö:åâ4Ì’œ–Bj´¸Ã•+Ö¸âp3íCƒl"7Ì†õ»ßgÆ¨W,L¯û§¹ñ¼¸¤¶û 3\ÚÃJDØ1çŒ‚®˜©l5Wmm+ì‰¢12$Á+²&Vˆ¹¡dRé9`¢\ib5ˆƒ­(%æã˜RšÆ4¡Øìc8ù Æ¶ší„ÂÁ£wVö”8œóv~kê´—`4eíØTÂkú\%4¦^={[;á^!7Ğ«†Š›„q+ Õ±,+%—×²îKºf”J’‹–æÅÉi›aòSÃéÏé§æ›TgîtmÈÂèZá¶ç§ÿc× !RY²=Ü§C6Âkªˆp:Œ%4)Ö§]xP}+ •‚ÕQÊÕ´&YHù~9ï¨gMÂD<b6«]ù,¤m÷w³)Œ±nÇDÙÄÄq›»èù‘Gí(O“Œ	Ç0EÇİ¡:„D
Ü¡2Ï¬à~õ€P»æÄ°}F·Ô³á‡8™^i³×Í{HokxfnÊ¹c³6MgÚŒ'l¢š9ÙR¤ö‚è01a‡¬Àj 5518<[^*ªˆû«r|X*ğ`_ùğè(³§ÌğÛ.TóÜE»P›Cx«Ø§h5eÍà.¯ÂüŞ£ùŠí<GM•½‘R»õI·Ş‰ÆÏ÷¢)kEõ•Ìf>N=½¹¿ÖAşóõï¾óå¿ñ·?SÃÅå!ò—†Í´ğÎ–£LùFèÆ”-™®w¹F‚ÎÎğ¤Gh7é37†KsËİ(÷g mY©1´}¥‰ZıáÂÕÕ~½â?ı?}÷†8üYˆÃïıŸü½ÿğµÿú‰·~ôÓÏÇ;œf“øög‰»éıy†ìÌ¹æn½zİèô0z?ğ’	ß#‰OéÌdø´Ãáğî+/>÷İ¿ÿÕ¿y÷SŸ|9ˆÃßüíoİ•İ~ı/~îğòóOàp°X’;òokÕ¸a3¶éähk˜SŞ³ƒX÷S‡“Œ\Û–Şí€Ê¹J_ó³Ún»ª,„GÇ~òŞ{öáë¿ùÛßÒ?úäËA>óÜË¯½üÊ]¼ğìÇpûöa~Ó¼—mšª&§;¸ı¹ñg¶YÀ{ÿuÒ”7#Ì¾dGÎÜÙÌë„hÔ”Œ)ÃíˆTìÿø«Güøí÷qu½¾àM€cõ'yêq\^.[!Ìæ²¹ÅÜ˜Ğh#fl›æÎñÏ¹›+İ½/îÇ.·Ü–8vl†Ív®aÓÃ½½nÜÁ¸ù——yêq«?Ñó 3àö­%
Ìiär(´¹ø7Ïí±ÜÌlìw9e6eÒ›½w±C‹Út¯6;éPI	šªzƒ»#¬»#œkéõEàx3­0d1w¹†R’*‡Møò¶B£7äÎ©é²İæ1»Bê¤3hŸ4ã¥¥ˆt¢m{¿p÷›ïa1¶6ŠĞ€êùÃ{ÖÑ§áÙs#G¹ qo¹t1gÌA{;~of‰;ûÔˆĞ{š'Æcf;\8åÊ°<$FkŞÉxÔä³Jáé(B1ÃºÖíØÑÄ[)UÏ;¿úÙ¡ûâfí?¶©';—.lë«I}Jh3…Èé¦ğÌtÆ,Ç<Í!lIÂ¹OÚ
³$J1QÏŠ9Í–Êç5ØÜ‚>¥ëÑWİš3§\¸;ŸF¦nÍÌë4ÄÎ}s»ø410ÌÀ{ï{ˆ‡Õ¶ó®Óè÷Ô@­	Bñİ(z1öVá }cˆ5£²6ıZŸqhÍş±¬TVâÓ¼Xíâ<:«î²Om¿3§“9W«ú,Ú<Ñ8	_>iG¬³s’SùÙÑòÄ³ót8Ö J¸ §í'~2%3]Œ[k&ÓGÌ§¢L»Ï+µNÆÄÅ3˜öišé¾£·æŒºOûVc›¾qwG[~Cş'@)ÌNšib»î®éNÎ¤C‰§;:g–‰¢:›7Ø¦à³‹ul’›¡¨yNÄ¦&ü½°ïÏÈHn¨níìXÓ8C»ş‘Ÿ}ˆëcÅ½wä(·ÎAßXa_•¡0–;¦¦ó*rŒ?Ùfmš°YE'Ì*1&Oj²,Ez'‡OıA``™ç‚qù¼¶Ş O"rj$¯'¿ìÒ'«ã÷®Ğgë=‰	œ#¬µƒöìd!úCÊoš=ŠÛÅN´«ó¶€Ù<ã*œ–èMRÙÉáS³‚;ªG+Ì`[t´×ŠZçŞD%r8>ïÛ0¯Òèâ°·?ûPRkÒØĞE³˜”n”ó<JÕ2r›1é]í6;ğ‰j<™8œWš\MYZ“”e÷Z£w,Çz´èÔ¶ÏÕgg‰XˆyC=¡hÆR¸37¯F
æ"!œ¼è2¨e+=ÑDM0›¶™Â`\7«½ì
ÚGöU÷äS}¾Woä`şı(ú•6d›w“õXÉ:“4årA<Ò†,¦DÑà=5†ÔK•Üw¢1±ìb&šs&Ÿää4Mâ¤.BÇS;hßª¸é
æ‚q¤æ@PrEf›‚–)jªÃ‡ +‚µukM¢/4#ÊáL  <IDATtk!QJ„üRløŸÂ¡)M»fí™õ¬9İAóÙ¶¼ğ¡Z4‡g$ Ÿ‰&ëâo>Ô\|º
=€xMMõR­9ed¹Â1Õæ†5Ÿ:¯-í½Ğe)°RB8©=±8gjC	"±tAeZ>™Y×œ›Œg*ÿ3è"ÏŒ_6“Â(ØsndÀ¹hqşÍh¥ŒÑİÑGùè@5ÄZè5ãˆ¥ k¿À¼Ø­™áÚãÏ%”ÿºù¤PšOj›œ3z÷G®ˆ½ıÜa3ª¸[&g;QÈ‰gÆ¤N*ôV	%ı#û*kğõ¬áA1Ó!Œ•§ÚŠû„p-íú¤‹á:—dXÊäoÌ†£îN:YÕb“²	Iœ»DlÆ”6=ê<iX°3Ó&›9Ü|S»ÁíO'ôZ…œî"şàFú$(–>ª¢ı­â:JúmwÇµ¥”ŞceÏ­X§¥ÇjÖ;?4™Ó²åfs^"çQËş¨›¨4*ùN%Ö`Ö—E-{ŞWˆT ®@£Ê‚WchßµêÙ ¼3\­9†8¯@Û …®œ– 4âd•;n0ì­pl3—?şÙ™s}kûaâyèx3Ï?GLN„%7äeïn››¸²Ğ}pôÖ@K•şòWşîgÊ…áâr	§[2•Úô q³‚Â¸ğÉœxººmd{:‘hAPißíº[åÅg"qÖû¼b^dÕ­ı®/E&ïŠ\ğê¸ºZQ¿öë_ûîÿj»Š<æj”‰    IEND®B`‚  ‰PNG

   IHDR   d   ˆ   dN­   	pHYs    Òİ~ü  gIDATxÚíİ!KqÇñç/C4Y:®_µ\» Í†[òE-İ…aœm°° XVÁ2†A”‹ŠåL¾†¿áó}	¿Oxâ“""–«m—R´¡lcô7×—³´\m»Ó“ã¶,¦VÉØnÿ_ß?ı$¥hËbŸÃÁ*+‹i¼¼îÛ#Sü¯€  D@€ D@€ D@€ D@€ D@€ D@€ D@€å+EDÌë.…T9#ú»Û«Yš/ÖİÅùYÛÔ•U2¶yzáĞORDÛÔUìŞ«d¬©«¸xôƒÊQ D@€ D@€ D@€ D@€ D@€ D@€ D@€Ñ_¿°//‘ÌU    IEND®B`‚   ‰PNG

   IHDR   d   "   ©ã|%   	pHYs  Ã  ÃÇo¨d  8IDAThŞí™!O1 …_ïÚëîÿd‚‡aI‚ ˆ›š<b`®bÁ9È$ns3—àîŸ5‚Õ'Ş“•ß—×&}fñ¾û{xxœBI—Û›1ÚÏv{Ğ++Q!È·²Ü&!Ş{Ñ`â|O4¨„8'LB¬•2!…h0	ÉòL4˜„äY.jˆò»5DB”?…èÊ"{CÔ
!1"lÚ®öE#a6m›! x}[7Æ –t‰áüôhhgËxyvŒúú^T&Lîğ²øø1PUÚC¨õ²Ú&!^.™/!TB
-†\Bœ6u²†j•ë´2D?Š¬1F0¨„ 2¢†(jˆ¢üOHB3_Õã‹h$L3_¡ØTO³ec *e"FW'Ã/ƒ20Gƒ¿‘    IEND®B`‚  ‰PNG

   IHDR      n   #Åã—   	pHYs  Ä  Ä•+  
bIDAThŞí™Ñ«,ÛQÆUµVwÏŞçÜ‚‰î§€7èÅ
FEüW}
y0„<|ôIğ]ÑŠQÄ„@7÷Şsöt¯*j­î}ø²·pÁ9Ì93=_W¯UUß÷Uğ­ï~ï‡ıæÍGŸòœï~ï‡ÿøãş×pg}–7o>úô“O¾Íº:Ïpo"@xf`Du…ˆŸXy¡Çÿ¿<phÍù·ÿüñÜÀ¶µçÎ‡¿LôÂ~	àø
 /±¼DÓ#~ÎW~ıëÏşéïÿáÇŸşÑşÁ³F,ƒ÷›Lø‹y¾şÜ½B¾ÿƒıì·ÿÏ>¯QK0i0[PT	¦ª={â4w6ÖÍqŞ]w›s]w× Êå²<|)o ‚mœàJ xnhÍ’?wÏoZPL(E3+^-à.ä¿\xE;¨&pœK):pv]wğÈHİ;8Àı,„ƒ h¿ŞĞ};DŞÛ¡GÊ‡ül ßU9éŠ@ú)òı¨H9õ©è/	Ü0¹*x©BDşX;€ìù(·ï8öuÏW•^y¦‘Úâ)ğ‡J>ˆÈWe`¿¶±J~¨’—‘¥-·àèOqºˆÉ+é–›#F4ı$ò¿m<ù_şH&äıAÄQQDFÌñ¾n7ôtIrø/ÿæçˆ*¥LLóD­V
ZÕ¬<éBA"‡hhAlN4‡hNx#ÂxİVÔ
V'Ì‘)˜æÀªb
¦G*Ò‚hŠoí
í
~uÀG¾ô¬(†š ¤*eQ–;a…Z‚b`*¨ô¥i‚7h«²Ö`+p¡]ñğ<Oˆ	:êEYî…åËSªAÑLEAZƒmÖ¢<J@×P¼5ˆ\–	5¡ŞU.¯
ËqY”¥
sÙ„¢`=	= 5áZàZ@‰,-wbÖ6"¾Lhæ;ãîRXex1X& hæ‰;¬EÕ@\ˆP¼)Ûª´Ö³bš+V•eQ¦¦I˜*Ì%¸˜p'Â¬PE‚¦ÂÕÁ$›@ÌÙéÚ¦lÊõ±WÕB„:C)d“7˜TY‹“€ˆĞ"A³³	›+[UJ¬
j£@z«‚Zæ®		Š“
‹ÂŒ ÀUÀ[°J.)˜™b&¨)åíÛwÿõÇ¯õğîÍoq5£Ø‹£wb˜$K½EQ€‚°LF5åõìØGû»¬ÉïÿàG?»\–‡ggé—Pô·,mAµÈ(AQ˜4(å¶G66wÖÍi-xÜœÇ5¸në|şØ’¥?‹7(ÁÖ‚ÖnYZ;;'¡úŞ(K´N¦™5÷‹eV¼^@8³´ì
4Å‘N]°,à~°tŒ~üj@ÚµDÀéıŞ—wBˆ¼gg?±ô|7zâĞË²3ôÎÔg†æ)èÁÒ,-;Şà`¿g”OY:öî¦¾äD£ò–}æÈ§,qbé¬"§ùÅ‰©?ÄÒg­xbé8<HÜİÛ#ÿ#S€D?ÄÒÒEŞ@’Ş˜ôLó"ï…Ä!ï³´¾´Iÿ«¿û%_\¡X¡Ö‰Z&Š¦Ú7ëée'#+R+ÎôïÜÏ2*OùÍ»Ww$Šî›šnsy€AÈXÊ¤ÿ×£¤_]*å³-)¾kÓ ¨8t2±†ã{ï A=?ó~Â©ˆ/Sİ°bLEòi‚©çIÏœ®b>p	G<ûÉÁr W.ó„©0•ÂTŒjª8”è>zğÀ=h‘—ŞZ—JpÀ¯.…ûeI+J5A50SIşÓèJHğpÖ&¬›Ğ6gë*½@–©››Ëd\æÀÄ©ûC‘*SŠIgæ ¹²5xwuéW™Ï.P‡©šª¨P,¨šì\,R	•ü~ÔB„°µ^şc¹=?oÔÒYzûü—ßùÖ7N²ûÔÉâ<nˆS÷(|ıŞ€é¦«Åy ûÕcé×ßüøá?~ñ˜6JH¡'Ãìşï°^Ã™fj·‘~4‡µy²ô÷óÍßu”è’ÔO,'2ƒ~H%,½t¾*©S“t=øNOÀé=è~ylç<Xº¿_jïs¡CÅd€ïŒ=€GÒx?ÙX1	ØuÅTd§ù[]qâ¿xâJ#p"¾tÅ\íV¤¼<*ëÌkÒûPFìš~Ü.£¤?eÀùqZù!Xdß¼ınD@·ãxÀ4!áTå´·©¶G,rZë~„ùÛ}ÒÚ†jŸRˆfÿİ5FŒ±Ğ²G>˜e£N
Ã°µ‹ôÏù}úå|éı»¡[öïúçúâ,ı·ÿò%ªÊTfj­”"˜ÒMœäö’–p"Ò ?eé?‘nî‘>GÕ©¦˜ÙûåmŒáÉy­9ÍškÏŠRQEJú¼¹
S	jé5ôÉÆ mƒ¦ĞDØ¶`ì/eôŠ©Î¨Â<)—Ù¸LÊT Xç<$ÑÌa\ğh4ƒmƒmlVôÎ6Òí2O˜Á2Ë\X&Ià:^‡ğ¶MØ,ØV†ŸÎÕ¬Ã™¾º›0…¹*Ë¤ÌŠÇ”cÓC$6wÖM¸nÂUzûŠ¼İáM¨eD¼”.Á\ƒÉ„R`2e.tñ2
;ùZÀ®]ÇEŸ¸x£n‚©EŸIm&Ëhgë ¦}Â’³6÷ÀZV£»Ğ6¡i?ÆUI–ş½òÓ»¼ÂÔ0“î£S¥ˆb¢]×åç»îê£‘İ‡ôé,ş•eéWßøøá'?Ìu&r£v–~r·¡_¶î¾3óÎÔVï,ı§ßù„?{oÉ­2º±O½ûØ78M
¯Û­s’İÄí	âÖ•ÆöÇpà4$áíš_ë­-<n¼ÜøèCzïrù4K&8
äËÇ.®“woÀoütœ!™·úX¸mó‹øğØŸ Ó½ÇaÒİ9Èô7ï2£|—X,ŞÛ*Âë»’ÀŸ½İÈ‘zÖ’	ˆd”:î‡„ï›CjuaØ<˜{öîÖ¦üå‘>kÓô ÖÍÌ.wà8€}È«Œ¸yöï­ùXŠ5%¬*“[§¥"'å9€ã v?"ÀESí%ıo-ı„ARcôİŞÕ‘*ûødØÜÓDerj›ÿş‹Ïq‚Õak°Œ¢‡ïúME %U0˜jQ>º¾ıx×Ea5<@=ï†‰¢c8ûİIZ¦ç«ÆQç’>QOé6O%×M²YëË!YjùºßiNª¬ÜsˆîT“´c wK…ŞÕjI90ã¦ÓL£ò¼­O[“Ng»åP	ªe×ÒÇ¶Ú5Bended advertising commands have been used. Apple's scan extension stays off because it has no type zero backend.
- A random address \(0x2005\) is queued before a scan can be enabled, and starting an advertising set always sends its address \(0x2035\). When no resolvable address can be generated, the refresh uses a non-resolvable address and completes, so the daemon does not restart on the busy flag.
- Pairing keys need the keychain, which needs AppleKeyStoreState software key wrapping. The board returns /chosen/unique-chip-id through native\_aks\_device\_id.

### å®Œæˆæ¡ä»¶

- The integrated kernel and payload boot with independent Bluetooth power and live UART DMA/IRQ.
- The native stack scans, pairs, reconnects, stores keys, supports BLE and plays Bluetooth audio.
- Idle power, audio continuity, recovery and Wi-Fi coexistence have device measurements tied to the image revision.

### å½“å‰èŒƒå›´

- Calls and microphone \(HFP/SCO\), sleep and wake, idle power and recovery are not tested.
- The kern.qbt\_\* sysctl names compile but have not run on the device; the device results use the earlier names. A build that resolves the driver from the submodule has not been run.
- Features that need Apple vendor commands are unavailable. Non-connectable advertising uses a non-resolvable address because the secondary IRK is zero.

### ä¸‹ä¸€æ­¥

- Boot an image built from the submodule to confirm the kern.qbt\_\* sysctls, then test calls and microphone, sleep and wake, idle power and recovery.

### è¯æ®

- `host`: [Production ownership code passes ASan/UBSan for both startup orders, idempotent votes, independent release, Bluetooth-only PCIe exclusion and failed transitions. The power operations are simulated.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/scripts/check-wcn-power.py)
  Command: <code>python3 scripts/check-wcn-power.py</code>. Revision: `bea420e4520654670b95549fb4d3ecb6511ae8e1`.
- `host`: [WifiProbe, BluetoothProbe, ArmCpu, touch, audio and boot-log sources compile using the selected iPadOS 27 arm64e kernel commands. The Bluetooth builder compiles eight protocol and SM8550 objects.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/scripts/check-bluetooth-board.py)
  Command: <code>python3 scripts/check-bluetooth-board.py ASSEMBLED_TREE --extra-source ../UniXNU/drivers/ArmCpu/ArmCpu.cpp --extra-source package/TouchProbe.cpp --extra-source package/AudioProbe.cpp --extra-source package/BootLog.c</code>. Revision: `d846103b491c082ebf3f7928e5d8de12f7f1c343`.
- `source`: [Data firmware prefix shared by the VFS reader and staging tool; firmware/bluetooth/manifest.json pins both WCN7850 firmware inputs.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/package/BluetoothFirmware.h)
- `host`: [ASan/UBSan register models pass exact rate ratios, DFS handoff, native DMA page translation, ASID conflicts, bounded timeouts and preserved storage/touch routes.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/scripts/check-bluetooth-platform.py)
  Command: <code>python3 scripts/check-bluetooth-platform.py</code>. Revision: `d846103b491c082ebf3f7928e5d8de12f7f1c343`.
- `host`: [Production GIC/GCC code passes ASan/UBSan for shared level IRQs, edge/exclusive checks, direct dispatch, masking, concurrent registration and shared clock lifetime.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/scripts/check-bluetooth-shared.py)
  Command: <code>python3 scripts/check-bluetooth-shared.py</code>. Revision: `d846103b491c082ebf3f7928e5d8de12f7f1c343`.
- `host`: [The QcaBluetooth native adapter passes 144 AArch64 instruction cases at two ASLR slides and 58 ASan/UBSan HCI/policy cases. The arm64e library builds and passes signature verification. PAC operations are modeled without device keys; runtime installation and device checks are pending.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/reports/ipados27-bluetooth-native.md)
  Command: <code>cd drivers/QcaBluetooth &amp;&amp; out/native-venv/bin/python tools/test-native.py ORIGINAL_BLUETOOTHD &amp;&amp; python3 tools/test-type0.py ORIGINAL_BLUETOOTHD</code>. Revision: `97f48bf20bd47f233681668d50e5f5638e72384b`.
- `host`: [The combined runtime verifies 45 files, three signed arm64e Bluetooth binaries, 716 launchd jobs, preserved native entitlements, 12 unchanged input trust modules and the original Data seed. Host libxpc accepts the cache. Bluetooth UART properties encode as little-endian values; platform sources and the executable/library mount patch compile for the target. Protocol simulation covers the Linux address conversion. Device execution and a complete image rebuild are pending.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/reports/ipados27-bluetooth-native.md)
  Command: <code>python3 scripts/check-bluetooth-runtime.py --runtime RUNTIME --os-root ORIGINAL_OS --seed-record ORIGINAL_RUNTIME_INPUTS</code>. Revision: `1258c87da0cdbb0a25f59b030cd48997c2793548`.
- `host`: [The complete kernel and fileset link; the 176 MiB FAT payload and temporary boot image build. Actual payload extraction verifies nine Bluetooth exports, six packed files, runtime/trust hashes, H4/3.2 Mbaud ADT, preserved Data seed and no automatic reset. Device operation is pending.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/reports/ipados27-bluetooth-native.md)
  Command: <code>python3 drivers/QcaBluetooth/out/recovery-image/resume.py; python3 drivers/QcaBluetooth/out/recovery-image/verify-payload.py</code>. Revision: `b2c0146caafe7d23d57479ed401c7f4790e6c154`.
- `device`: [Device log untagged-55f92f8343 records successful cache and Bluetooth overlays, an AMFI cache-hash query, PID 1 No service cache and Bluetooth DMA allocation ENOSPC before UART startup. The log writer reports zero write errors; device Bluetooth operation is not verified.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/reports/ipados27-bluetooth-startup.md)
  Command: <code>fastboot boot UniXNU/out/sheng/inputs/sheng-linux-log.img; python3 UniXNU-sheng/scripts/read-sheng-log.py --wait 50 --out CAPTURE</code>. Revision: `8f2af527c7204b07535b9e015a53c05d8029c0ee`.
- `device`: [AirPods Pro pair, reconnect after reboot and play A2DP at normal volume and quality; noise control and battery work; one bluetoothd process for the whole run with no panic and no UART errors. The images predate the kern.qbt\_\* rename and the board and driver were local checkouts.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/scripts/read-sheng-log.py)
  Command: <code>fastboot boot boot.img (sheng-bluetooth=1 log-bluetooth=2); pair and play AirPods Pro; python3 scripts/read-sheng-log.py --wait 240</code>. Revision: `cc895db196751e155831d58e23a6e33984360367`.

## usb {#usb}

`device-verified`

ç»„ä»¶: `QcomDwc3`.

### ç¡¬ä»¶ä¸ä¾èµ–

- AppleUSBXDCI, AppleUSBXHCI, IOUSBDeviceFamily, IOUSBHostFamily and AppleUSBDeviceMux from the 24A446 kernelcache.
- Linux reference https://github.com/ianchb/sm8550-mainline for the SoC sequences and sm8550-xiaomi-sheng.dts for the board.

### é…ç½®

- drivers/QcomDwc3 is a submodule of https://github.com/UniXNU/QcomDwc3.
- sheng-usb=1 runs the driver; 2 adds register sampling; 3 also takes the controller off the bus and back once.
- sheng-usb-host=&lt;s&gt; forces host mode after a delay; sheng-usb-back=&lt;s&gt; then returns to the cable's role.
- sheng-aks-sls=3 reports no passcode.
- board.toml adds the USB device and host stacks to the prelink roots for iPadOS 27 and leaves out AppleOnboardSerial and AppleSMC.
- chip\_id 0x8142 comes from board.toml; board-id 0xc and security-domain 1 come from the OS profile.
- The provider's configuration-string is standardMuxOnly.

### æ“ä½œæ­¥éª¤

- Generate the class layouts again after the kernelcache changes.
- Boot and connect to a Mac: the device lists as 05ac:12ab and lockdownd answers QueryType.
- Unlock the tablet and tap Trust: the Mac reports the device as paired and starts a lockdown session.

### å¼€å‘ç»éªŒ

- sheng-keyboard=1 in board.toml and the keyboard cover in LegacyDisplayProbe.cpp, BootLog.c and the iPadOS 27 board build start after the USB probe and do not change the USB stacks.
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

### å®Œæˆæ¡ä»¶

- A Mac enumerates the device, usbmuxd lists it and lockdownd answers, at 10 Gbps on a USB 3 cable and 480 Mbps on a USB 2 cable.
- A physical reconnect re-enumerates.
- Trust appears on the panel, the Mac pairs and starts a session, and lockdownd starts installation\_proxy, afc, atc and diagnostics\_relay.

### å½“å‰èŒƒå›´

- Sustained transfers and app installation have not run.
- One cable orientation has run on USB 3.
- Host mode runs Apple's xHCI stack and completes commands; enumerating a peripheral is not verified.
- MobileDeviceMinimumVersion has no answer; a Mac treats that as no update needed.
- fairplayd.A2 and adid stay disabled: with both enabled, SpringBoard does not finish starting.

### ä¸‹ä¸€æ­¥

- Run a sustained transfer and an app installation.
- Test the reverse cable orientation on USB 3.
- Verify peripheral enumeration in host mode.

### è¯æ®

- `device`: [05ac:12ab at Device Speed 4 with a USB 3 cable; Trust accepted on the panel; a Mac reported Device Paired, then AMDeviceValidatePairing and AMDeviceStartSession succeeded.](https://github.com/UniXNU/QcomDwc3/blob/e4efe95c903a737e0f5955e5b50a8fb4d2a7d718/README.md)
  Command: <code>fastboot boot boot.img</code>. Revision: `1edc1ca7fc87defa8b2231254667ad4085320706`.

## ç½‘ç»œ {#network}

`implemented`

ç»„ä»¶: `Ath12kWifi`.

### ç¡¬ä»¶ä¸ä¾èµ–

- WCN7850 PCIe endpoint, MSI routing, DMA callbacks and hash-pinned amss.bin, m3.bin and board-2.bin.

### é…ç½®

- sheng-wifi=5 selects the mainline cfg80211/mac80211/ath12k runtime; wpa\_supplicant 2.12 owns userspace authentication.
- WifiProbe supplies power/PCIe/MSI and the 128 MiB DMA window; WifiNet exposes en0/Apple80211. The DTS exports /arm-io/wlan for wifid.
- The signed service runs at /usr/libexec/unixnu-wpa\_supplicant. package/WifiFirmware.h defines the shared loader/packer directory /private/var/ngpu/firmware/ath12k/WCN7850/hw2.0/.

### æ“ä½œæ­¥éª¤

- Run host checks affected by source changes, build the kernel/payload/boot image and verify packed inputs.
- Check scanning, association, DHCP, traffic, cancellation and signal display on the device; measure throughput, jitter and heat.

### å¼€å‘ç»éªŒ

- The supplicant job runs with -q -s and no StandardOutPath: warnings and errors go to syslog and logd's bounded store, and no Wi-Fi log file grows on Data. The Ath12kWifi pin builds the supplicant with CONFIG\_DEBUG\_SYSLOG.
- Device verification covers Wi-Fi toggling, SSID scanning, WPA2 association, DHCP, traffic and join-result delivery.
- Accepted joins complete after port authorization, cancel once and time out after 30 seconds. Association and cached peer RSSI supply signal updates.
- TX/RX use direct copies, shared DMA storage, bounded reuse and batching; mac80211 supplies aggregation, reordering, FQ and AQL.
- Data firmware reads wait for addon installation. Packaging validates file hashes, service/cache signatures, stock jobs, trust modules and the preserved Data seed.
- The shared runtime cache retains the native Wi-Fi jobs and adds the supplicant alongside the Bluetooth service configuration; the original Data seed and existing trust modules are preserved.

### å®Œæˆæ¡ä»¶

- Scanning, association, address configuration and sustained bidirectional traffic pass with the selected firmware.

### å½“å‰èŒƒå›´

- Current-image device checks pending: cancellation/timeout completion, runtime signal display, Data firmware startup, throughput, jitter and heat.

### ä¸‹ä¸€æ­¥

- Complete the pending device checks and tune packet processing, scheduling and power from the measured results.

### è¯æ®

- `host`: [The signed supplicant links openlog and vsyslog, and the staged job runs it with -q -s and no StandardOutPath or StandardErrorPath. Ath12kWifi tools/test-supplicant.py passes with the syslog build.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/scripts/build-wifi-userspace.py)
  Command: <code>python3 scripts/build-wifi-userspace.py OUT ios27</code>. Revision: `9938cf3015072035fc0e27eed76c6b474ff26846`.
- `host`: [ASan/UBSan fixtures pass with simulated radio operations; the lifecycle releases 287 tracked allocations. Production audit: 125 objects, 13 XNU imports, zero missing imports and zero duplicate definitions. Kernel, payload and packed-image checks pass.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/reports/ipados27-wifi-mainline-migration.md)
  Command: <code>python3 scripts/check-wifi-association.py</code>. Revision: `fa9af675a5c56e27e1aaf0693c77939a4641a3ef`.
- `device`: [Wi-Fi toggling, SSID scanning, WPA2 association, DHCP, traffic and join-result delivery are verified. The current image has been accepted for temporary boot.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/reports/ipados27-wifi-association.md)
  Command: <code>fastboot boot build/wifi-mainline/fix9/boot.img</code>. Revision: `fa9af675a5c56e27e1aaf0693c77939a4641a3ef`.
- `source`: [The launchd cache fixture checks that the Wi-Fi job and other stock jobs retain their settings when the icon service environment is applied.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/scripts/check-wifi-launchd.py)

## éŸ³é¢‘ {#audio}

`implemented`

### ç¡¬ä»¶ä¸ä¾èµ–

- ADSP firmware from modem\_a, SMEM, SMP2P, GLINK, the GPR channel adsp\_apps.
- Speakers: six CS35L43 amplifiers on QUP1 SE5 and QUP2 SE0 \(I2C 0x40 to 0x42\), shared reset gpio90, secondary MI2S \(gpio121 to 124\).
- Microphones: WCD938x codec on the TX SoundWire master \(0x6d30000\), reset gpio108, supply ldob15; TX and VA macros.

### é…ç½®

- sheng-audio takes bits \(sheng-adsp=2 is required\): any nonzero value serves the audio service, 2 plays a 1.5 s 750 Hz test tone at boot, 4 brings up the microphone path and reads two seconds of capture, 8 runs the lock sound test.
- sheng-audio-pa moves the DSP period buffer \(default 0xd0000000\); sheng-audio-tone-ms and sheng-audio-atten set the tone.
- The payload addon carries hal/ShengAudio.driver under audio/; patches/xnu/zzyd-sheng-audio-addon-mount.patch mounts it over /System/Library/Audio/Plug-Ins/HAL. Its CDHash joins the owner trust cache.

### æ“ä½œæ­¥éª¤

- Read the \[audio\], \[amps\], \[audio-glink\], \[audio-buffer\], \[mic\], \[mic regs\] and \[mic capture\] log lines with scripts/read-sheng-log.py.
- Read \[audio-props\], \[audio-service\], \[audio-io\], \[audio-thread\], \[audio-clock\], \[audio-requests\] and \[audio-sync\] for the iOS path: the plug-in's volume and peak, late and silent periods, write-ahead and read-behind, IO cycle intervals, clock skew, the audio server's IO thread scheduling and host clock, and the plug-in's last start and stop requests.
- Run scripts/check-audioreach-host.py, scripts/check-cs35l43-host.py and scripts/check-geni-i2c-host.py after changing the codecs.

### å¼€å‘ç»éªŒ

- The GENI I2C core also moves buffered transfers of any length for the keyboard cover; the amplifier register transfers are unchanged.
- The ADSP image loads in place from the split adsp and adsp\_dtb files in /image of the modem\_a FAT volume.
- The DSP offers 24 intents of 128 bytes on adsp\_apps and grants a 4 KiB one on request; the GLINK remote intent table keeps it.
- The amplifiers play ASP RX1 directly \(DSP bypassed, no amplifier firmware\): top three slot 0, bottom three slot 1, gain 18 dB, 16-bit I2S at 48 kHz from the SoC as clock master.
- The DSP takes buffers as a 32-bit address with the stream index \(0x1001 &amp; 0xf\) in the upper word. The period buffer is low DRAM outside the kernel's window, mapped write-combined; the audio streams stay in SMMU pass-through.
- Programming a translating SMMU context for the audio streams resets the board; the hypervisor keeps those context banks.
- PRM commands go from the PRM port \(2\) and use PRM clock ids: the TX core clock is 0x30c. The macro and digital codec votes make the LPASS registers accessible.
- The VA macro gates the TX SoundWire master's clock on SM8550; with its gate and the TX macro's on, the link comes up and the codec enumerates as device 1.
- The primary microphone is AMIC3 on micbias 3 into ADC2, codec data port 1 channel 2, master port 2, TX decimator 0 from SWR\_MIC1 and codec DMA TX3, mono 48 kHz.
- iOS sees the plug-in device only with the Thunderbolt transport type: VirtualAudio makes it a driver device with one output and one input port. Built-in devices need Apple port descriptions, and a USB device needs a location the audio server does not take from a plug-in.
- The plug-in and the service share one timeline anchored at boot on the 19.2 MHz host timer \(400 ticks per frame, computed in 128-bit\). Playback and capture rings hold 65536 frames; the service takes 480-frame periods and keeps four in flight.
- The DSP answers a playback buffer once it has copied it, so the steady lead is measured per run \(about 1600 to 2000 frames\) and the published lead is at least 300 ms.
- Capture answers carry a byte count and an offset; only those bytes are taken, and a short period is normal.
- CoreAudio takes the host clock to be 24 MHz \(one constant behind AudioGetHostClockFrequency\). The plug-in finds that constant and the service sets it to 19.2 MHz on its shared page; without it the audio server's IO cycles ran 25 percent long and playback and recording stuttered.
- The zero time stamps start at the frame IO starts on, every 65536 frames, with the raw clock algorithm. A period under the safety offset stops the audio server's IO.
- The audio server's IO thread runs with a time constraint \(priority 97, period 409600 ticks, computation 204800\).
- The audio server is arm64e on iPadOS 27: dlsym signs the pointer it returns, so the plug-in strips the signature to read the two instructions behind AudioGetHostClockFrequency and calls through the signed pointer. The VirtualAudio image-added rebind is built for arm64 only, because the slot pointers there are authenticated with their slot address and a plain rebind faults.
- The audio overlay hides the system HAL plug-in directory from audiomxd. board.toml audio\_system\_plugins lists BTAudioHALPlugin.driver, and the runtime builder copies its unchanged bundle from the OS image. Other system plug-ins stay hidden.
- Audio takes AppsSmmuLock and uses sm8550\_gcc\_update32 for its GCC clock vote when present, so the vote and shared SMMU setup do not race Bluetooth and touch.
- The microphone rail request holds AppsSmmuLock because TCS 2 is shared with the USB rails. ADSP messages reach 560 bytes to fit UCSI.

### å®Œæˆæ¡ä»¶

- Each declared route carries the selected audio format through playback or capture and handles start/stop correctly.

### å½“å‰èŒƒå›´

- Playback sounds harsh in places; no speaker equalization or protection runs.

### ä¸‹ä¸€æ­¥

- Qualify iOS playback and capture across apps and routes, then add speaker equalization and protection.

### è¯æ®

- `source`: [Implementation and configuration described in this section](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/package/AudioProbe.cpp)
- `host`: [PASS audioreach: 182 checks; PASS cs35l43: 225 checks; PASS GENI I2C: 2169 checks](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/scripts/check-audioreach-host.py)
  Command: <code>python3 scripts/check-audioreach-host.py; python3 scripts/check-cs35l43-host.py; python3 scripts/check-geni-i2c-host.py</code>. Revision: `9e9971883be72b2fd76b8fb552367a9e4940aa63`.
- `device`: [Speaker test tone: DSP mapped the buffer, 155 periods sent and 151 returned, all six amplifiers PLL-locked with no error interrupts. WCD938x enumerated \(manufacturer 0x0217, part 0x010d\). Capture: 200 of 200 periods returned, 191328 bytes, 97 percent non-zero samples, peak 128 in a quiet room.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/scripts/read-sheng-log.py)
  Command: <code>fastboot boot boot.img (sheng-adsp=2 sheng-audio=6); python3 scripts/read-sheng-log.py --wait 240</code>. Revision: `9e2e6de1e63d9493e841d51c6b41108e75c7d537`.
- `device`: [Playback and recording smooth from the start. Host clock set to 19200000 Hz, IO thread period 409600 ticks. 4822 of 4843 IO cycles 15 to 25 ms apart. Write-ahead 16501 to 19638 frames, skew -474 to 1 frames, 0 late periods.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/scripts/read-sheng-log.py)
  Command: <code>fastboot boot boot.img (sheng-adsp=2 sheng-audio=14); play music and record in Voice Memos; python3 scripts/read-sheng-log.py --wait 240</code>. Revision: `dea464ef093349dd746582691b0eaa3807fe1441`.

## ç”µæº {#power}

`implemented`

ç»„ä»¶: `AppleKeyStoreState`.

### ç¡¬ä»¶ä¸ä¾èµ–

- Board PMGR integration, clocks/regulators and per-peripheral power requirements.
- ADSP battery manager: PMIC GLINK owner 32778 on PMIC\_RTR\_ADSP\_APPS; board properties use opcode 0x50; fuel gauges 0x8a/0x8b and 0xa6/0xa7.

### é…ç½®

- CONFIG\_XNU\_SHENG\_PMGR=y; sheng-pmgr=2 selects the board integration.
- AppleKeyStoreState is selected with the OS event integration.
- sheng-adsp=2 publishes the battery as an IOPMPowerSource; sheng-battery=0 leaves it off.
- sheng-usb-sdp-ma sets the input limit on a standard computer port \(default 900; 0 keeps the firmware limit\).
- sheng-cpufreq=4 scales the CPU domains with load \(sheng-cpufreq-min sets a floor in MHz\); sheng-cpufreq=3 fixes the highest non-turbo level.
- sheng-gpu-dcvs=1 scales the GPU clock with its busy time \(sheng-gpu-dcvs-min sets the floor level, default 3\); sheng-gpu-perf fixes a level instead.

### æ“ä½œæ­¥éª¤

- Document each clock, regulator and firmware-owned state before enabling power transitions.
- Check battery units and update behavior separately from suspend/resume and peripheral power.
- Read the \[battery\], \[battery-raw\] and \[charger\] log lines with scripts/read-sheng-log.py.

### å¼€å‘ç»éªŒ

- The ADSP firmware runs charging and PD/PPS negotiation without host requests.
- Battery properties after 11 are shifted by one: charge current 12, temperature 13, charge counter 15, cycles 16, design 17, full 18, time to full 20, time to empty 21.
- Charge is the sum of both fuel gauges' remaining over full capacity. Battery current is reported discharge-positive.
- USB property 6 reads SDP on every port. Property 7 carries the adapter type \(6 PD, 8 PD PPS\).
- A PPS adapter gets a 3 A input limit at about 8.7 V; the battery charges at the 2000 mA charge current with the charge pump off.
- Both cells and the PD adapter read unauthenticated.
- A Mac USB-C port negotiates PD 5 V with a 1.2 A input limit: about 1.1 A in, and the battery gains 0.25 to 0.4 A on the desktop.
- Power policy belongs to the board even when controller operations are shared.
- The GPU power probe hands the ring its register window without a GMU fence callback: only the GPU service checks fenced WPTR writes.
- The CPU governor reads each CPU idle time through patches/xnu/zzye-sheng-cpu-idle.patch. Domain 0, the E cluster, scales with load like the other domains.
- The GPU governor reads the GMU XO busy counter and votes over HFI with the level bandwidth.
- A touch holds the P CPU domains and the GPU at their top level for sheng-cpufreq-boost-ms and sheng-gpu-dcvs-boost-ms \(1000\) after the last report. GPU submits in 2 of 4 windows keep every CPU domain at 60 percent of its top for 300 ms. A fence waiter sleeps up to sheng-gpu-pause-us \(1000\) and the fence interrupt wakes it.
- The existing xnu-12377 migration uses kernel\_target.TRIPLE and DEPLOYMENT for platform-power binding assembly and the deployment audit instead of a fixed iOS 17 target. This compilation-target change does not provide new 23F84 power or charging device evidence.
- GpuPowerProbe retries AHB-fenced context-switch writes for up to 2 ms while keepalive is held. The governor records accepted frequency votes and, with sheng-gpu-perf=1 and diagnostic export enabled, samples 19 A7XX BR counters approximately every 32 ms with selector, reset and preemption validity.
- package/WcnPower.h keeps independent Wi-Fi and Bluetooth votes over the six shared WCN supplies; the last owner releases them. scripts/check-wcn-power.py covers both startup orders, independent release, repeated votes and failed transitions.
- ShengBattery routes GLINK owner 32779 to the UCSI client and passes the charger's USB online value to QcomDwc3.

### å®Œæˆæ¡ä»¶

- Declared power controls and battery readings match observations; each claimed sleep/resume transition restores its dependent peripherals.

### å½“å‰èŒƒå›´

- Adapter details shown to iOS come from USB property 6, so every adapter reads as a computer port.
- Charge current stays at 2 A without fuel gauge and adapter authentication.
- A low-battery shutdown panics in vnode\_rele\_ext during unmount.
- Per-peripheral controls and battery publication have separate coverage from system suspend.
- The GPU governor changes level several times a second and spends most busy time at 680 MHz; its effect on frame times is not measured.

### ä¸‹ä¸€æ­¥

- Take adapter details from property 7.
- Authenticate both fuel gauges, then qualify PPS charge pump charging; Xiaomi adapter authentication follows.

### è¯æ®

- `source`: [Implementation and configuration described in this section](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/package/ShengBattery.cpp)
- `host`: [PASS battery manager: 4074 checks](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/scripts/check-battery-host.py)
  Command: <code>python3 scripts/check-battery-host.py</code>. Revision: `8719a19294bc79eed72366a19070acfd8e131737`.
- `device`: [PPS adapter: 8.72 V at 1.3 A in, battery +1.99 A, 1 to 3 percent in 3 minutes. Mac: PD 5 V at 1.1 A in \(1.2 A limit\), battery +0.25 to +0.4 A on the desktop, 20 to 21 percent. Temperature 31.4 to 32.9 C; full 9353 mAh, design 9800 mAh, 172 cycles.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/scripts/read-sheng-log.py)
  Command: <code>fastboot boot boot.img; python3 scripts/read-sheng-log.py --wait 240</code>. Revision: `8f5d921d7a3b71a20a97f551cad546dc8e2f3700`.
- `device`: [CPU: domain 1 between 499 and 2803 MHz, domain 2 between 595 and 2956 MHz, about 1.2 GHz and 620 MHz mean when idle. GPU: every vote accepted, 61 percent of the time at 680 MHz at 7 percent mean busy.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/scripts/read-sheng-log.py)
  Command: <code>fastboot boot boot.img (sheng-cpufreq=4 sheng-gpu-dcvs=1); python3 scripts/read-sheng-log.py --wait 240</code>. Revision: `a338c71a6f83809c84686b4996478f1c4cd3f3ab`.
- `source`: [The GPU hard interrupt schedules CP preemption completion on a high-priority thread call that can take the submission mutex.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/package/GpuPowerProbe.cpp)

## é•œåƒç»„è£… {#packaging}

`implemented`

ç»„ä»¶: `DarwinBoot`, `XnuPrelink`, `SoftwareAES`.

### ç¡¬ä»¶ä¸ä¾èµ–

- Prelinked kernel, hardware DTB, generated ADT, trust cache, Data seed, platform identity and firmware DTB.

### é…ç½®

- The 27 archive recipe builds the fileset comparison kernel with --lto; the reference builder validates its inputs and output digest before reuse.
- Payload volume is 208 MiB. kernel.patch\_series selects ARM64, SoC, OS and device series in order.

### æ“ä½œæ­¥éª¤

- Build kernel and package, then payload with --unique-chip-id and the selected trust-cache/Data inputs.
- Run ./unixnu bootimg -D ../UniXNU-sheng --uefi ../uefi-sheng --dtb &lt;firmware.dtb&gt; and inspect the assembly report.

### å¼€å‘ç»éªŒ

- The iPadOS 27 kernel embeds the pinned keyboard controller image \(82524 bytes\).
- The AppSync runtime applies native ad-hoc installation and FrontBoard trust to every user .app tree on Data. Rejected unsigned, fakesigned and expired bundles are repaired on device by the source-pinned ldid library inside installd, preserving entitlements, then revalidated. XNU registers validated CodeDirectory hashes on demand before AMFI checks, covering new apps, updates and nested code without per-app build inputs. Runtime hashes remain in the boot trust bundle; Data and original trust modules are preserved. Exec runs these apps without platform status. An unsigned arm64 app installs over USB, launches and stays installed across reboots; reports/ipados27-appsync.md describes the runtime.
- Addon replacement sets va\_data\_size explicitly with va\_mode after a successful write, removing stale tails when kernel vnode\_open leaves an existing size. The host fixture reproduces and removes the observed 55-byte tail.
- The cache-only export retains full plist bytes from the parser and filesystem; it is enabled by sheng-cache-log=1 and preserves the existing Data seed.
- The 27 patch series includes the opt-in launchd cache-input diagnostic; payloads retain the panic screen with automatic reset disabled.
- The next 24A446 device run passed the display branch but aborted in vfs\_fsadd+0x364: APFS still referenced an old vnop\_mknod descriptor address, which now held zone\_array data \(index 0xaaaaab\). XnuPrelink now pins 13 missing vnode descriptors, four metaclass pointer slots, gIODTPHandleKey and audio\_active by data identity and source consumers. A subsequent run mounted the OS root and SystemCryptex, then stopped because the payload omitted its Data seed. The payload now rejects CONFIG\_XNU\_OWNER\_DATA\_MOUNT without a seed; a persistent overlay also requires the original seed.
- Fileset adapters contain N\_ABS function branches without split-segment records. XnuPrelink now retargets them after placement and rejects destinations outside retained executable code. The final packed 24A446 kernel passes checks for 266 branches and five absolute data symbols; the scan covers 317146 branch-shaped words, with two source-confirmed inline constants.
- The 2026-11-02 packaged 24A446 image panicked at corecrypto\_kext\_start: its kprintf import was rebound to unixnu\_fileset\_unmapped. The recipe omitted --lto and the reference builder accepted any existing output. Restore LTO and rebuild the reference and mapping; packaging success with --allow-missing does not establish boot compatibility.
- The OS boot-progress integration follows the SoC hooks in patch order.
- The payload carries kernel.macho.adt; the boot image carries the firmware FDT. Keep the two inputs named explicitly.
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

### å®Œæˆæ¡ä»¶

- Kernel and prelink succeed, payload contains all declared inputs, and the boot image matches the bootloader format and size limit.

### å½“å‰èŒƒå›´

- Device logging confirms the reference/import repair passed corecrypto initialization and reached the native legacy-display constructor. The next failure exposed unrelocated absolute adapter branches. Hardware verifies the branch repair and vnode descriptor repair through OS/SystemCryptex mounting. The final collection still reports two unresolved data references and 24 trap references; later boot validation must be recorded separately.
- Image output depends on the selected ABI audits, firmware and volume policy inputs.

### ä¸‹ä¸€æ­¥

- Attach artifact paths and exact source revisions to the next image build record.

### è¯æ®

- `source`: [Implementation and configuration described in this section](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/patches/xnu/series)
- `source`: [The 27 archive recipe explicitly selects --lto for the fileset reference. The common builder invalidates stale references and handles LTO link objects; XnuPrelink records the recovered 24A446 ABI identities.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/board.toml)
- `source`: [Historical working-tree observation: sheng b714917c, iPadOS 27.0.1 24A446, boot-prelink-fixed.img: instruction fetch abort at 0xfffffff00dbb4c74 with LR 0xfffffff00b5a3340 in native\_legacy\_display\_allocate. Corecrypto and SourceStorage initialization had completed.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/reports/ipados27-startup-repair-2026-11-02.md)
- `source`: [Historical working-tree observation: 62 prelink regressions pass. The packed kernel has 266 fixed original-function branches \(205 mobile graphics, 51 HID, eight IOSurface, two GPU\), preserved absolute GOT values and no additional native external branch instructions. This is host evidence, not a desktop boot result.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/reports/ipados27-startup-repair-2026-11-02.md)
- `source`: [Historical working-tree observation: sheng b714917c, 24A446: NativeLegacyDisplay and NativeHidInput initialized, APFS mounted the root OS and SystemCryptex, then load\_init\_program stopped with offline scratch Data mount failed: 2. The payload lacked initrd and PackedRAMDisk.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/reports/ipados27-startup-repair-2026-11-02.md)
- `source`: [Historical working-tree observation: Recovered runtime inputs match boot-framepath.img: seed 1bde7901df3acd0e8a14cd89928bedc12c07ef2128c6bce18ffccf3611a666a3 equals the existing data-seed-215g-skipca/data.dbr. The payload includes the original owner trust cache and GPU addon, required ADT placeholders and 870-byte normal arguments without autoreset or data-reset. Checks cover 266 branches, five absolute data symbols and 189 vnode descriptor pointer sites. Local inputs are stored in the ignored UniXNU unixnu.local.toml.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/reports/ipados27-startup-repair-2026-11-02.md)
- `source`: [Historical working-tree observation: The repaired v4 kernel and restored runtime inputs ran to the 120-second auto-reset deadline: log state 2, 61 rounds, zero write errors and no panic. SpringBoard PID 30, backboardd PID 61 and wifid PID 49 are present. The diagnostic image differs from the normal payload only by sheng-autoreset=120. Visual presentation was not verified. Two unresolved data imports and 24 trap references remain outside this boot qualification.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/reports/ipados27-startup-repair-2026-11-02.md)
- `source`: [The iPadOS 27 payload runtime prepares IPSW trust modules, source-built GPU/audio addons and explicit first-install Data before kernel compilation. Existing installations reuse the original seed; its content hash and UUID are recorded. The normal board arguments now include the validated persistence, GPU, display and log switches without relying on unixnu.local.toml.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/board.toml)
- `source`: [The package workflow selects the repair UniXNU revision, restores or imports the original Data seed, and preserves a seed backup. Cache loss fails unless first-install generation is explicitly selected. Rebuilding the full reference exposed lost order matches for IOCircularDataQueueCopyLatest and get\_aiotask; the fixture now fixes both identities and the profile rejects new unresolved references.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/.github/workflows/package.yml)
- `source`: [The iPadOS 27 payload sets two environment variables for iconservicesagent in the launchd service cache.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/board.toml)
- `source`: [Global AppSync scope, on-device signature repair, dynamic kernel trust, native ABI observations and successful host/kernel/payload/boot-image builds with the concurrent backlight sources. Original Data is preserved. The combined image was accepted by fastboot boot on b714917c; desktop and application behavior remain to be observed.](https://github.com/bai805/UniXNU-sheng/blob/a68ee4ee67cc71792fbf519de7e3e28072c717b5/reports/ipados27-appsync.md)

## è¯Šæ–­ {#diagnostics}

`implemented`

### ç¡¬ä»¶ä¸ä¾èµ–

- Serial or framebuffer diagnostics, panic region, boot checkpoints and a recovery path.

### é…ç½®

- boot-progress=2 enables checkpoints; source and image revisions accompany every log.
- On the iPadOS 27 native source path, sheng-log=1 plus boot-ui-trace=1 starts a separate process-capture worker. boot-ui-focus3=chronod adds the display-query client to backboardd and SpringBoard. Arm64e return-address PAC is stripped for diagnostic stacks.

### æ“ä½œæ­¥éª¤

- Run the existing check for the changed area and keep its command, output and input revision.
- Record the last completed checkpoint and the first failing operation; link the captured output.

### å¼€å‘ç»éªŒ

- The boot log K row shows the keyboard cover stage, boot ROM states, frames, reports, attach and hall state, I2C failures and the HID device counters; scripts/check-wn8030-host.py tests the controller codec.
- HidInputProbe logs \[hid\] digitizer usage pair published at +N ms each time it restores the pair.
- The device cache-only export contains five files and confirms identical parser, system-path and Data-path bytes with the packed cache as an exact prefix plus 55 stale bytes. GENI retains failed IRQ status for bounded error reports.
- A published parser-input snapshot triggers one cache-only export to the reserved diagnostic region. The export contains the immutable input, both fixed cache paths and the loader log, without starting GPU or latency capture.
- The shared bypass register fixture covers UART14 joining the touch bank with 64-bit physical DMA addresses and preserves the touch stream.
- A source implementation, a host check and a device observation establish different completion levels.
- Keep an unresolved cause explicit and record the next measurement that can distinguish it.
- The UFS log carries \[adsp\], \[qrtr\], \[battery\], \[battery-raw\] and \[charger\] lines for the DSP, the IPC router and the charger.
- BatteryProbe starts the battery with sheng-adsp=2, so the \[battery\] and \[charger\] lines appear on every DSP image; a missing \[battery\] line on such an image means sheng-battery=0 or a failed start.
- Host checks for the ADSP path: check-adsp-host.py, check-modem-fw-host.py, check-qrtr-host.py and check-battery-host.py.
- The log carries \[audio\], \[amps\], \[audio-glink\], \[audio-buffer\], \[mic\] and \[mic regs\] for the audio path, and \[gpu wptr\] for fenced GPU write pointer writes.
- GPU memory rows: \[vm map\], \[vm unmap\], \[vm kinds\] \(time per owned map, fast and full import, unmap by page and by ASID\) and \[bo memory\]. Governor rows: \[cpu gov\] with boost and frame-floor counts, \[cpu throttle\] and \[gpu dcvs\] with touch and wake boosts. Display rows \(sheng-dpu=2 or 3, sheng-dpu-scanout\): \[dpu vig0\], \[dpu vig1\], \[dpu ctl0\], \[swap surfaces\], \[direct scanout\] and \[dpu smmu\].
- The 23F84 branch lock and source-driver report describe different stages: unixnu.lock covers the selected minimal build, while reports/ipados26-source-drivers.json records separate public-family compile inputs, object hashes, warning counts and unresolved imports. Neither report qualifies source-driver device execution.
- unixnu.lock records the sm8550 source at the same commit as feeds.toml; fetch rewrites it, so a hand edit and a fetch must agree.
- scripts/check-sheng.py reads the firmware checkout from UNIXNU\_UEFI, which the firmware step of unixnu sets for its preflight scripts.
- The direct scanout log labels native\_legacy\_direct\[12\] as waits&gt;=250ms. This counter records a slow GPU wait; direct display retries busy queries and keeps the current frame until completion or swap cancellation.
- kernel.latency.bin pairs IPC send attempts and receive completions by message cookie, records user exception registers, accepted GPU frequency votes and touch coordinates, and exports a bounded LAT1 ring before filesystem logs. Events 61-63 expose encoding batch waits, frontend phases and render-thread identities; client samples mark the selected render thread with state 0x1000, and CPU process names follow xpcproxy exec. The exporter prioritizes the complete backboardd frames.trace before optional CPU reports; framework files, unified logs, shader inventories and images are excluded.
- Detailed capture records slow encoding operations, callback and destructor identities, outgoing IPC/reply ports, blocked-thread user/kernel stacks and Mach service peers. Faults retain registers, bounded worker-read stacks and image UUIDs; signal exits include reason descriptions. sheng-gpu-perf=1 enables the 19-counter A7XX BR plan with selector, reset and preemption validity. The source-storage archive includes the latency capture object.
- LAT1 separates 32768 fault/identity records from 491519 ordinary events and one coverage summary. IPC keeps traced requests, matching receives and tracked replies, with unmatched or ambiguous traffic counted. Tracking tables are allocated when capture starts and do not occupy linked kernel data. Pending display queries retain state changes, a 100 ms heartbeat and omitted counts. Idle runtime stages and duplicate generic IOKit/GPU/IPC streams are excluded before recording. Fast unannounced resource spans below 250 microseconds are omitted; paired callback spans remain. Dispatch task tracing uses the optional introspection SPI.
- The latency capture keeps only seven-issue evidence: the backboardd frame trace, kernel GPU submission and display records, large GPU allocations, CPU occupancy and process CPU time, 4 ms samples of the render server's render, encode and completion threads and SpringBoard's main thread, blocked-thread waits, faults with exit reasons, shared-region unnests with kernel and user callers, and touch report times that bound the analysed windows. Mach message flow, user-client calls, contiguous allocations, per-contact touch records and dispatch points are not collected, and their xnu hooks are removed from the series. The export reads the sampler rings at their allocated sizes.
- scripts/sheng-latency-report.py prints the acceptance figures of a capture inside touch windows: frame intervals, large allocations, full-screen pass times, slow completions, encode thread priority and run-queue share, client crashes and Metal refusal texts.
- sheng-shots=&lt;s&gt; adds bursts of six quarter-resolution screenshots 50 ms apart, one burst every 10 s, as screen-&lt;s&gt;-&lt;index&gt;.bgrx; they are compared by code with a system memory reference tile by tile. With SHENG\_GPU\_TRACE the render server's Turnip sends its GMEM passes \(36\), transfers between tile memory and memory \(37\) and attachments \(44\) to the GPU trace, decoded by decode-gpu-trace.py.
- Disabled GPU/display groups skip collection, formatting and register reads. Wi-Fi fixtures cover native control, association events, RX batching, DMA capacity, cache serialization and VFS firmware reads.
- check-bluetooth-runtime.py validates the actual packed runtime, signatures, firmware, launchd jobs, preserved trust modules and Data seed. The bluetooth-runtime boot row records library and executable mount stages.
- Full image extraction verifies the Bluetooth startup, protocol, DMA, transport, firmware and diagnostic exports. The panic screen remains enabled with no automatic reset.
- Cache-loader capture uses the log writer's relative boot time and requires sheng-cache-log=1. On a 24A446 launchd cache failure this flag also records the parser input length, head, trailer and complete FNV-1a hash through bounded copyin reads. Bluetooth allocation failures²DsÜÄìİrÀGufnw•ô†|æï–±³Ë_ğîxÙ‚WI/3·ë pul‘'¦ïB„T²£&àÔùYHÅ(;’i\éD4©“Ú½.„ à¥—/<V´4ùs ®
fiköe5’ø0êï‰.xKÑPOıJ$¨I<â3··/±
àŒ ¢ñÍí±îŞÖ¸hé)Ô’ÏDå³RÓKÿ>9ú}³WJÅüëİ¹Ù¼ã­ÖwCÔŸ;ôL×t×¦èËDôVU3Í¥³ß¹pe!:>»Î¬ıÄMñ@vGwb¹¿·yÕcéß%¢“µì¼À> ÌÜID.€K N8GDÎÃçõ* ˆVŒQöşr€™Ì=ÀÌ{_{ö…á«+í+ÙrÒ• ]£åHÈšßµ52ÉÌ¿ ¢Ó 0ó'ü«ëGVÖœ¾pĞ¬kmö#à]ßÎİËkÎ†óW2]7góMÌüS"zã€™÷}uôHÉ–{:7 (]¬æÖÛõ˜âñˆU7·hï9úê(˜yˆN¥TË›g^°Ù×¾1`¸’±–¯À•]Ğ5‡×Ú7Û‘}§†Ó_VJ%õŒßÊ·7Æ¼u–©A*†ÇÒªJ*†ejhŒyë®Nä:ˆh› U‘HnŒX°K^K«i"¥ñˆ…ÉùB@‡ áµ´X8hÀ.I~¶¥&àÄĞmŠ.¼–ĞÀĞÁ‚SQ`æÚ/”Š0R X°xéÚÜ½µµºäâ’ÓÃS5†. A×h‘¹mF ˜ˆG=ókù2¢aBpM…:,“Ğ“ŠŒÑ° pe`GbÒ.–V¼¦@}Ø‚F\U±‰pÀ„€Jî¹®i ×t"Z`æ_N/7Î§³û34°š+Ã.®?4}^á ÓĞ^Ê?ñdëßCAë×DäÒÃ£|ì#_›_íúÍH8hÁç5Ö£¼Xy¸øÌ@ë©ı»7ıˆşV-ö^¼¶ø¥¡á[©ôR¾µä¸D¤¼c~skıØ¡§»næ+Bˆ‘Zy°•™·Q€0	`Àèı|xPÿüÿ…³İl®F    IEND®B`‚   ‰PNG

   IHDR   Z      âªè   	pHYs    Òİ~ü   «IDATXÃíÔ=Eáó^Ô*
BGˆJa¡êY†u(T~b¢ÁL„fT"’«°†§zg	_n®Ô÷§ÈÂêuÛÖªïO•§+ëÍ!EZÌ'¿!W·FËb•‹jY¬Tİ¹$Ü-E‚r7$áÌ<E‚2s8¹èğE#á¯÷‡<è¸¼Ş\)+ıûh¥r¸uBÿÚve­Kõ`_S$ éhÈ ßÁ ¶Ç:gØlÜ³/5'SŞ+¤ĞO    IEND®B`‚       ‰PNG

   IHDR   V      cÒp   	pHYs    Òİ~ü  5IDATHÇ•–MÔ0Fß÷•“tÏ €¸ÿ5Øp@,XÀÌ	#uO±ˆÓ“N'éL¤ÈvıÅy.—­Ïw’Å'¯Šó¥¾+¶¹Ñîì¨¶Ã¸—ås¿ê¤±~¤Söâ“NHBrßb¬@2¦¶
D`•ş%ªMĞêåÓİûÅ‰ç"Ì¼úã§^æŒU[åàÉ|Æ±fà ÀuìDµ/W;×WUçìõ%ìBØX…p!h·„ZB¥ö;ï(ŞQÔQÜ´„ŞQ~ü¾g[şå<ÀEúË.&'òEß¼ÈVH°rB€Y}íºM¯võµE8ÅVKqKyj	wµ”ìÙÓrÃ“÷dH˜–òóÏı|FLÁf.,@®.Ä³ßÜbLç¹ïÅÊÓ|Şº"Ï³²‚•EÍNƒ9²ƒ¨ã¨~¶).„ÂÅ:Jt' {nxâ‘ÔÌ#™GĞ‘`Gùòõã¶š¶ 6gÀ¬—‹KØ9)	[JdÍÎ
£m¯¨¥ Àµ²ÓQ37@Ñg®kYk›…â†lİòMìh¼§xO·´¾¡ókZßÒÆ-ö¼ykÊú‘1¥cÖ&·lZ8ÔfbI¹èŸs¡Î¸É.Ægúœ‘_ÆÒèÀÈ‡Š´ò»/81ÑŠZWâç¶Xã¹kÓBÍÈ´à…OñëïwÊxvšÔØÔË±âÚ•LËw´a•ë‡†p™şÂyq…š$Ñ6nÃíàú×¥‚‡Çoüh Ì½:CáS    IEND®B`‚     ‰PNG

   IHDR         1ñ5;   	pHYs    Òİ~ü   #IDAT×cf``ˆa``P```b```g``øËÄ€¬  ÷Œ¤û²V£    IEND®B`‚       ‰PNG

   IHDR   V   ğ   š“   	pHYs  Ã  ÃÇo¨d  uIDATxÚí[sÇ‘F¿Ìnüÿ¿ãØØ}ñƒ¡}ğjw½ÖÅ"	”L›”(É©Ì}¨[Võm.=˜î™ÃH
‰šªS_Î¦¯ŸıA@á×œx}îg)¿í·?ıªŠí1ï£ı×ãığÀÚÇöíã¶{†Â>»ÿn›
ÎQØ<án9¼•àL#V,Z&­ãçï§TQúßû×4Çª"zi÷†9öï?Q…ª@U¡ÛÜ{n½	@Bqca·¢ÎTX…¨ *­°§öùıwp"P8_àTØm*8‘c5Ôb"ŞÇ.jÄ’ÌÒ@Aº¸ºJıÛ«?ª¥€ø\_3Ÿ;¸è7Ì±Ïÿù¨x
u	·DıB¢ØÛcr*øõÃO‰D=hç¹ ªøo=
ûîãÏpQËÁ‰ƒªƒˆó¦—Fë6b÷åØ¿‡sÎXÙù"§çŠ¦„m*8”c‘ßâÅó¸XéÒö¨8¶<¥­&sXALeÔò#×V[/¶n­’cxı•Úù³æØ„[©è(ğ+ÿ…ÇûğË_ÇÆE«Ä,Ï²Îg¶æõ²ø[®Ğ™
ĞÊ%Üq	³¤.ºæÜV4êíQö·O¯!ÎÁÉ"»PX	¿O5l*
‘­°ÂŞÿøœ88·ƒÓœ3\+N4Z âÒ‘lSÁ Çöf¯û°«nÙíÇ …õšò¢MyßøöÀ+p€:€@I1+>)”$=O;32£ùÌƒu•ûã/_+*~iVš?ë×Q~=êçqšĞæØ×¿}[ •«¿$ôriÁŠ‰—ô Wí&Üî¼Û¾ÿüÆIvEª%²ƒK,k~%¦-¹vsªÂ~øüÖã”ÛÁi@,çzÅb†×ÛŠJÂ1»[ÛÜË±/ŸAÜ.2«Ûa';ˆìüfÁùÂîÜÎäµ.=ómŸ›pÃ…M¡!QµüëZQ€]ƒº	·Ê±D¹¨± ©ÈñuJÅ/v*^Ú–c5œq©ƒÂ¥Uİºğ,ÿTbd¨0ZÏå&¬’cÿñø7ÕPNfµÌeı×ˆÉn¥Ã²öï°±¢?åÑÛàØ·Ÿ~•œ^©‡‰6:,ó[›vmnBš
~ÿòk:Ã¬.m2<¿Fv››Pöãî×b°Üê3Z—1¬úè¤/^ÜÜ„TØ‡—ÏsæZ/e´.s­|)6;·KˆÍM¨òØ„\ğ)Fˆ’á\µ¤•±+®G››ĞÇ±V	ì?’ñ(R.¡æ^JUŞÜ„*¨îüv™gıy–Ør „â…ìÖ»	©æwVÉ±o>ş]û3ÕÚ1Ê;¨Xv„q»Î-fpoÎ±ï>=˜âÄèOÃbã:lëãÂ#ñI7AÒ×¥ç•—pM‹ZûÙı–¿ù˜©š¬5óª3L+jÅb»	†‰Í¦AL8~MkZûÉıvY.0é3æµñx\Âs'!ÇrbÄ˜F·qTßÊUíÚ‡W/ "!WU|ãès;ù’Y×d´v£p°›¦–käÛ–‰à˜@BĞ€U)'ÑÌzÌ
"p!^L¹á€›@Óş5º	0˜D&61MÏ©fXTÜj6Èy¢c:O¤…sì.€³IVâ[kæ¹QMNëİ„˜Ü7$8
ğ~Bí&ìÉ·«äØ_>=`Yğd}WusÜ’gEûY÷07a¥ûşË«Ô›ÀKÅRÂ(/8Ö5(-Äùİ„ufíg÷X˜+õ7Xgª9•*§•.ÓŞ°›Ğ~–÷Å[³À h*DD1³Ú
§’›PG·ç&´/_½€ÆƒÀ8BU“ÿ*º3Òq„}“İ:‡î*7!rïnÂJ§I
(…Y–@
/xŠ‚Ô£TúŞ˜<ÃZ¬ÒÊM`õÇlnÂú
Ë‰<ÃrâXÜÊ>¡¬Ku0n_¤ß·í&´ªåYTôdÅœÒ:¸t8˜±İ
ìë.e¸sº	ëäØßŸi:Š©O,Û*zx´ÇMH@Ñâ 7AW”İ}üò2Œêîáí¢¿‹’¢İ¬uØMp)¼7¡ı,©°y´W!š‘˜òZ-Bpë»	.æq–Ÿİ¶Ÿİ#ˆû
‹îÛYJ³Qã´›Ğw–Ÿİ¶¯^€¹é±¢ Tò!bzûjµÛíá&Øüúİ„–zYÇ(C¡ háHQ?H€5á& …s¸	Ëg[¦ˆ´«g[˜ÂqúX¥›`«—x÷FÜ„VÄØBí·“.AÒ"Io˜ğş­ê—•Úµu)»=ÖM`4˜°ensı×‡oÔ¦ÿ ›õ@X?ßöqh‡s;=êˆ²ÇM˜¥oÂ8ö—O/ÀÔoï¸¥}6ˆ®sÛ;B
DRƒQ§¹	ëé›Ğ~rïÂÚ„şy:óªöA‹0Üº	¶×Ú˜ğ$7a=}Ba5h˜á[p`êÂÂl
˜S ë&¸ªï„#õ£Ü„öMh|ù·`jÀÌ 4fjè±qn‹»0„Ûƒ39›°Ğ¾	-G_€2¡'Ê¹m¢QŸ¹j *‹Ÿš(11,»	åêx=}Æ!HY,Y evKEv‹ì&Øÿ(ÿ™>7Á~Í5õMhU$œ _ñ©³‚À%Ûö¶*W|ìRV›™·vJÆnBİ7ì$¼˜*ŞW`"ÿgå²|[pì«ßş[ã\jORâÕ9àşì¶æÛ™Ü¥oÂ8öŸ¾óWœ
8<GXÀØs-‡BóHv»¹	f*øğåjÁÜ !qŠìé€Õ“BœSy$»İÜSØ_Ş¢á»PØÆ£‡¢RV_äX\Èn77¡æØWÏĞĞEmÑpF(p,r*lv»¹	<Ö$v”C>âZË:¦Œº¹	%Ç¢taK¦ìÕşâÁìvsz9–ıˆ5çŸ9œËnÏå&¤÷™#È™º2ˆ,
1yÖ•'±Ç>û•–ö6—67òn,¾ŞåÛ¼âÛ£İ„Yú&<•›`8öÕ»¿†Ê¿…ãbEl+àW~›7^¯?ˆQ¾ÅMXOß„öñÓkZ‘ vqL¼(`(öóg`ÜA¾v²›°¾	íãç×h"bq·	½ba[nıH•ğµ!Ã»2ãÛ1ì&¬§oB{ÿğš¦õ›ƒ¦EÃwEaÎŸóx.,‡ÂNòm\NwÖÓ7¡MS™¹R.SŠòL¤HDuh‚o•Óİ„5õMˆb ÈâŒaYXZauÇ¹ºˆnˆowÖÚ7¡õçÿŞv°§J:14û“D b†# Q…h´Á§ùVtDÅ°tÌgËNtä0ÌéGÜéErQ0P¹	z^ıöÔ<‚L.Ûw…¢Éj9M	–{ã85£‡º·gè›Pôˆs÷M0{ÿö¿Òª9–óáb8½¥È´†o#×&BHoyÎoçc:ï€şôMhßışS.häØ¸ê³åØ¶`ZOl¸6º1¡x“»P\-va2ê&¬¹oBûîãÏà†3RÕñ!·h9 VàYnÚK(:Z?š9 ÂHænaa,š17aÍ}Úß§QÚpnBñøMãGf›
¸¶¹K|ëwj-˜îRaÑ¤iÁÜ?b5¸·cnÂšû&äûÒ‚ÒÅIZ´8¶F¦¯Œ3dB\ÎLWeîá"‹”ÜÆuõMHJ¨Tø­d{$.ËS'ãÌºƒnwxöÚú&´1ï
ˆ<ÉrœØÉ|„ƒ(ƒÂ<åG/â@LáÄ¿İs¨âÛLRQÀpß—°
Fıô#QÍˆÓ2 's’á|I5>'³!¯enüe'ãû/ÿC	=§ÿ¸ÙÆr±£.÷îå&Lg·sº	óİÓá@ıáõú·.sàV_ÌÂ1`.¶“ÕÚ(qÂMØ7»í2î¥İ„ÃFqûË‡—©¨¹°‘k9­üuf›iÀ<ßÃMØ/»Õp´sª›p¹{:´¿~|éwW™¡ˆM½›¦ÉˆÕ´	Ï2†íç&ì—İš¹÷$7ár÷thŸßbFÃìw[M“6–oÓæ!°m“Ïä&¤·ŸÌà&\î-H{2¶zuÕNö™²Ô”îë&Lg·ŞO˜ÁM¸à=¸s&O¨81s`‘Õî7a:»ÍaÎ‰nÂïéĞ¦æú*!ùTR‚ƒ‚ï:(D ŸÙMxÙiå&hx=fiK
-F¦,÷7á@ıŸÿ¦İŸlùÓïcÜ’gëRí&t3İƒøöÔ¾	Oæ&ıîç?ûoØ3™í%ù–0¬bU9¦ß·Õ×œî&¬­oBûæıC(ÿ&™ca9i›Ì‘t§Ü6²àÜM*ğ<nÂÚú&´oß?„â„ÊdNòF™N5eÔh±Œ›p„Ş¸	-XšƒÜ„5öMhŸßçWáÆâğÜÓ4şx&òlÜ$´¶¨‘k›Æ¸	wùóÉM¸Ë#xO7a}Ú|orÙNi>ÇĞšS¤t˜n°¥×M@×M(ôÍ.ß®±oB÷êùŞŠÀÀ—÷\Ï•¾±N*V¹	çÛ5öMhı•…êßjÄ!/U(ç>¯¯½
Gƒ à|½–r˜ØÉ¸	"W¹	~q<ÙMPéºµ¡ÏW¾#™$ÔÊï6ÿwÍã&”;²‚c¿~öí¸ü6.¹×ösî„›>ÏÕçP°®3Ù¾	kqÂÖí7¯şT­,23‡ó+*dHT°í€›âÄHÜqo³·Ğß7a}nBûæñÇ¼§..0¦€#ÌoÌ”3ÛÉÆÜ'š×˜"ïfO¡è› 6gbërÚ7ÅœÂd.B…ğ1cXO>â&$ç–"®µIm¸	\{×í›€&ü`Ù„AëpÚg÷ß+8Ûù’	7ÅÑMQÔNvÛï&ÄÂ¶äeï*Üy$7wİ¾	ğÓÈĞˆ]²›À€¹Q¤Í&;ÁŠÑÎyıˆ›ƒÚÀ¥V8°dÕ7ÜåÅ;ŸÇ:ş™êº4ªsßÊMÀünÂpÿPBuÍzVgß#nBB˜4«~w˜ †¯ÀMhcËï!¼å(ü(Ü¿ ÜÇ@ÓµWş';é&¨wp…|öÙ§¸L!â€f¸o’[º	ß†³1;¿f'áün‚ÿáú;p¬vv&„¯¶©ÆŒéÍn»J}wDâ&„^`ké›:)µß¼úSÿLPWP9tÃî§rÖĞ7ÁsìğµÇÅB@`Ãl¨ÀÜ›Ç»	9Ë]{ß„öÍãÃàˆ-ÎçD9»õßdÃ4ê&0ÅhqÊM¯ oBûìşÛáÂÚUÉ§ı³…%c¿»	I^tÚê³õöMàÌlİ_Z³œåÛ¾çn…•wØMÀˆ›€ú&ä¯·9/q¹à‰µ8z‡E)Û7*7#nB‘Çğ(#iêRC8ÛÿÉA7FÜ^eß„¶]TŒ·<Šâ’àuEHãYÅª!ÁøjptÊMp`%Hè«Õu(¥ûÑMˆsì°›€Ô÷ ¸ÙM@øóÄc;º#CyDcçcPùºÉlªÙ{»	kè›_äØÁºšëjm†{œ›À%Ç^Qß„aÈbaÙÄƒÜÎ+¯›°î¾	ƒ;<bÍa‡+cL¾¿›ÀE^›İ„ëè›0È±cSAZé¹ÜŞæ&ppî*7á:ú&´Ç\!¢rUD±¯›€ÚMÀUõM˜ï~NSnBozFeÊ{E}9vì‚"»Ë ìå&°uâ1±7AŒ›0Ô7Á_GFàà&88"4
ˆºä&Lñí±n‚îÑ7@|.{8ÇŒÖnvÛ3/WíŞnÂ€P<‡Ù=nÂl÷tqbF{0Çe·7Â‰»…;ŞMh¶Q¯{»Œ{:Î±c#¶v,×RF±ãÜŸÓæ81 Õ.î2îép0ÇXT£aôÙì–öpÚâR¨ÌºwóŞ…ÂG7¡MÇçK¸§ÃÁ;uŒC•—À¶¨{¹	m
ÈK7á.lîß¥Â·i‡Ö.æíœ½§
¾-x¶vp‡Ü„ğCêë›P.Õ%TÁ3[Ğ=Ú³_¸_Æš]7ÁÂwıG¨ÇM¨6VÖ;üñO|P‘[d	²óÄ=¨ïép0Ç±-zø¶<©×Ä·>Ç)n¸'­W!^aæTÂ7Wj.Ù6ğ'+yÏTÜÓö¾§L&k\,Óç6~^ÉOµ› E­3qìXÉÉ&(WöqÖÖ7!ŞïfÎn—ç&œ»oÂ<;qÚ0‡›°¶¾	³pìxv;›°¶¾	³pìtv{º›°¶¾	í¹»­kĞÀueWÖ7áü{¬›pÁ¾	öÌ`E¾UO(ª~ó@´Õ®›0ÇNg·G¸	¦o‚†ø/6^şû‚±÷vU 8WÜø·ìñnB¾î>nBî&OÀ±«Ú¾nÂ¼}ì×«o‚¿pù¬û4nÂ2û&œ—cÏî&,·oÂY9öünÂrû&œ•cÏï&,·oB{©»bÎâ&,¸ocI+ê›pVËM ªÎìæ‡ìwç@¢IN€BÉUn‚œÉMpÊ/Â±Cÿõ»	óõMà¢Fû&ÄqzÜ=.Â±£|»¾	8ñ—áØ1¾]HßœxO‡‹pì$ß.¢oÂi÷t¸ÇòíBú&ÄÂ{O‡ö’ww?ÜMÀnÂ|}N¹§C‹¥?.Ğ7Õ=Æİ‚† ŞO>Æ¼ÇÂ·™¸krFw÷ºÊân¼We‹ï¦ÎÙÁMP"ˆ8°o—à{Æj·cX4pO‡Ì·Î‹âØ‘/=¥oÂ<nÂa}Å±C¤p¾¾	ñõùû&,‹cÏì&”}r~{¾	‹âØs»	±°Môv£oÂ¢8v°°³öMˆn,ÚİYú&,cÏé&Pàİ¢åYú&,-ÛM(‚²PeØÙû&,Šc‡FkRíÑ•/üu=‹›¹¢0zT]rşë3[™ÍMX>ÇNĞÂRİ„ÅsìZİ„åsìD†°T7añ;™İ.ÔMX<Çf·q~] ›°
İ+»]˜›°ZJÃzáã	İ„Ås¬ÿ>yàÇÆƒ\ì0pù}ú.Ïì&¬—cÍnÍG2—m«oÂj9v,»]Bß„õrìØˆ]@ß„Õrìğˆ]Fß„ÕrìÔ1Î¥û&¬šc÷âÛõM¸>âÛ'ê›°Zf¸Ìn9ÅˆÕñuá(äJØ»" ^‘çxˆ=û&\ÇÃ·³º	9®¼*ÎnËÅíœ}®‹c'N²oÂUqìxvk•'è›pU;İ>]ß„«äØ¡eô)û&ÜÇöN½çë›p];F±™ï¡nÆÜ„nß!³ÛàØ	Z(3Ûİ„ê÷ñ@ó&8všoçwnƒc§¶Àgpn‚cÇùö<nÂMpì4ßÎï&ÜÇî•İ}OtÜ„›æØÉì¶`¨äX›åÚ/¿	
q¨tâH½b ½qäÛcú&øpÓ;¹S;¡oÂmsìØˆ=±oÂMsì$ßĞ7á¦9v|QÃI}nc÷âÛ#ú&l{`®PRÍpß„›æØÑ©€ËH0çµ#}ïYÖl{ènlÜMÓÀÆ±²-öw6=p7¶¯›°qìAlìë&l{È‚fwenÂÆ±.Åûº	Ç<õö»	ÇBn‚¿nL Ú8v6Z(X÷VüØ§áÛ2Ãİ8v¦¡v6…o»nÂÆ±³ñmé&l;Ëİu6=ÓcãØ9¦‚¢kœ‚¸Áÿ=ÕÀT™<è    IEND®B`‚     ‰PNG

   IHDR      H   c›¢X   	pHYs    Òİ~ü  IDATXÃ­–ÛoG‡ÏmÆ^ç²Æ$«¹¨J¥ŠÒJ…÷şİH}ïS+qie(å’ÄC	˜Û»3sN–rS²kíÃh¥óé\3øóİ»   fõ«ƒ @Öéìíïoln:çjQBãÓÓÇƒ™I;Ëv÷öñÁ½{eQÔùVk{gçëÃÃÇƒyï7·¶N‹¢0€Z_Q'ÇÇ×··ÍL Ñ9W–%4²²,«‚È‚•şà(PìGùø«	é£ßB©}jR!– ZZDËNMõÿc×T fóù‚sD°$“/Ô ¹ŒT§f ÏW¤Êh95}Y£%€1„ĞjµBüs•#Àh8üjw×{_—â½ÿjw÷t4BD	!<ölÿààö;®&+”åx<şëÉ ùl–eÙh8<êË‘…RŒï‹=ÎBzUën."‘cB@e¹ıã­^ï
ÕË¤:ûõ^Û‘´×ò½ı}öíg£¿cª§Âte-¿õıwïß§¢[½³ÉÅ<¤¨Vë›‡t6¹Ø¹~-&•£0•!6›Ã¤ÊÂöa²SZ\!  nuşo×  F]<"€˜Òââ¿¤ˆªÔÂ2R[È b\¸FU,Ÿ/ëÊÆå€˜—¡Ù àœ, hyYNDí–[È/
b‘"¤õÕvšŒ’w\†„ ÔYé>?yyØï¶<×¥´<ö»G£WÂ$^`0xtóæ·?ıĞo¹z¬"¤áÙë?>h3Êìõé^ÿÆ›ó—/şY÷Öï¤-Š€b¦'GGï’Ç,'\U¦É4™%PES E0B &B&Ç$Lš©&)Äü`rr4<!óe—1Ëü^ã›ƒëç/Ç2µÎ›“ãOæW7Wó\œ¿üëLì|2_]_¿~møû/ùÕÍíí•æzõîf”gÚqF$.Æ¸šw³ú  ‘n7'çÉL‰Yœ£ú”½C 1Mˆ€Ôğ\9bBavÒD ˜H4%BôÂíFJâ¡Š¦H„Îq3IòÂ„˜*":!ï¸Q¥‰Ô@,ÅÿªÖLÿ “‚¨Æ¢Lg¯gs¼h€é­¹<£¤&–â¬ˆÇã·rÑä"éotú=È4ÂÂÕÄ4U]j6øşÁ' 	ˆğòúñÙ® BR€j²É5ºl…“š )"£“& 'DT Q˜|}®´Ø1ªA»í}ıˆ˜p-syÛ	£t<ïlå¾Cİ®'âË7Ëå+~«ÛšLcî“´¼\YSqq«“z½5¹´˜0!3½ÆgÓN1B\ñ¬8Ÿ¼^L^±‹cd!b$$@6DTC5PUSDÈ(tŠÓbúÏ¿ë‘%7amO    IEND®B`‚ ‰PNG

   IHDR         K0À„   	pHYs    Òİ~ü   UIDAT×m¡À0ÃÜ\6ö^YíçÈÁÆO‚[Ò‚ô*( Ó1ÆÈÌ9§m’’j­gf®µZk  ôŞ "®ˆ(¶±c»üX’EÒÓz»’ß‡H=äTÕ¹    IEND®B`‚     ‰PNG

   IHDR         ´´   	pHYs    Òİ~ü   gIDAT(Ïµ’1€ GÃ“¨(‘gSPmkcåWäĞ®p³ådŠÍn­5I,$¥$ÅK)s´Ö*ir>ÆxçÍù `6XK º“6İ=î§ûÜö£ûÇM–÷Şû:ÍÆ¼÷u›ëƒœx‡ |şz    IEND®B`‚   ‰PNG

   IHDR      ö   æ‰¶¥   	pHYs    Òİ~ü  ÒIDAThŞíZ±jTQ=³¼*rqáIÜ%XH
;±Hc)¤PHo½õ~€EªØlÀÆÚß±—HbH@‹»{lv“%iîœ{™Ç3Ùn‹afÎœ™;3oÀ«Ã÷Æ;^Àñ³él~ùî`¸;i³…ç_Ğlmnw'-N/YB;£m @s­Úàú şdÁSUA¯d³’É•³:>š#vP-Ó¨øØ·8š#‘­³|¬ ±Å*´t<ŞsÁev 3Ex#Èë¿¹b5™Ù¦VÑH‡FÖĞH0[#—*ãQmDâ¬½È`8k>ªàH¦:À!käc|é ‡·ku¡†ƒJ8ü*âÅ$ŠU!ªÊİ% ¯NYv1G"@Qv@£”ÈáO@A%÷Sgä¾>§Yüşsñıìjôìéc—©àõt6ÿ¼µ¹1ôö9şZœy{ ›Îæ—oö‡“'m¶'Ÿ–¤É¸Å×oy¤½ñv¥‚…/$Ê8/Oå]¡jÀ ×T«G	‡©Ã¡ú8€èc<å*s,”9”5r"÷£t<lÉş£RW+‹Èq^;
F$ÕG:ÆŞjt“ÏÅ³UrYZªDÒ‡k‘ )” $‘RîÄÊJqLÊ²K‡“Jr*$g¾©w+@¢ªQ¢\	ÉU’¨êåÑAòz Yå±ĞÅ~UÖ˜B5ÊKKyƒt~~5zù¼¤·$OV7Hã§?Ä$q¿Z´îV$Èi%6H©>vVr¿*×DV¹²×*Õp:WõÎÊóĞ7ô¨<–}¹5U@µp-#¼]Ş 9«Ãsb/ú¦Ñ@X¦F«¶Ğ“?[°Æ|pP[ƒ9§û¯“ñÁ$T…¾NGq 3Æ 4;Äc‰B¡ù–È¾±ªqŒ."
¿?F?¬ÿ°ZÔÃººAÚ‹ºAúÓ„#É?jÙ    IEND®B`‚‰PNG

   IHDR      ö   æ‰¶¥   	pHYs    Òİ~ü  ÑIDAThŞíZ=kUA=ó¸• X(Xi¡Iaaçïx@„ˆ •…EZ­mA	ˆ`íÏ°´”˜È‹‘€Ï(Úí±ÉÇã¾Â3Ë\®ÉíŞƒavÎœ™İ9»¶şdƒp|Ÿ¶¿¾óâñ£ Ş›V~ÜœİºxáüÛîğíİy•áÊµË8wöÌ¥#C3¸¾	ÄO6<^ªjèµìmjí¬MŒæH‡Tc•Ç–Gs²V<£Y¥¶SÃnxPX{øà±!~Öšµ(d’™àĞá‘-<¬öÈ—ù¨v"qvd0œ…Up¤¥:À![Ôc~é ‡ıC=F¨é ’¿ËN£x˜äB³
¢ê Ü2 @ØubÕbD€Pu@Î£TÈé[@ “û©³@r($n\¿Reøy¶‡ù_» <ù®:¶ıŸ¿÷=½Ç}øö}>ğ§€µ»Ójl6·z
Ò‡­:iõj_AÊšæâ‚äQçå©|(T˜Ô.ÕšåQÇ±Ô†éPcœ@Œ1Ÿr•9–ÊœZ‡š¹ÇÑ:NU²ÿHAJ²Èçå¹#0"©1Ò1>°wĞ-¾[ÌVÅµÒ¨GE®E”TD)µ+å±(b—	•äÒ4Çú¥.w€BÕ£D¹ÉU’¨êíÑAòv ™Ùí±0„¾*{,©eÑ2¤ İ¾Y§ íì,(H¯³¤kÓêCùò¤/•oú
’¨¯†änõ€¹¬ÄRGŒÁ“•|^•{2»\l·JE5İ£ÎUıdåó06Œ¨=Æn®s—* ”e„½cÈ7HÎÂğ9±—cóh ¬Ò£5ôäë`KöXš€c0ÿ;­êÑ ¾@0	UAÓ—Á( `ÆD«C|,ŒZŒi…ÜàUÍcv{	¼ÌŞX-cµìuUzƒôÊ¯ ı@4¿¨ˆ‹!    IEND®B`‚ ‰PNG

   IHDR   d   "   ©ã|%   	pHYs  Ã  ÃÇo¨d  ;ID