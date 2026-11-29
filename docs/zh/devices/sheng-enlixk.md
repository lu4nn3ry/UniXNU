# Xiaomi Pad 6S Pro \(Enlixk\)

[Enlixk/UniXNU-sheng](https://github.com/Enlixk/UniXNU-sheng)

<div v-pre>

Xiaomi Pad 6S Pro 12.4 uses shared SM8550 support and board-owned storage, input, firmware and power integration. This record describes implementation coverage and the evidence required for each milestone.

æºè®°å½•: [porting.toml](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/porting.toml), `0f666a0eb0cccbadbf09cf704d4f5720423edd96`.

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
| [GPU](#gpu) | `implemented` |
| [bluetooth](#bluetooth) | `device-verified` |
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
- The fork package workflow uses UniXNU e2fdae4312d0acc3d8a52bc457101e7918095e6a with the current upstream sheng configuration and builds a fresh installation seed plus the matching root image.
- runner-probe.yml requests independent macos-26 and macos-15 hosted jobs with no checkout or secrets, to distinguish runner allocation from build failures.
- The hosted ARM64 build failed before any step: GitHub reported that no hosted runner acquired the job and macOS ARM64 capacity was constrained. The fork package job now requests macos-26-intel and resolves Homebrew tool paths with brew --prefix; the iPadOS target architecture and board arguments are unchanged.
- The pinned UniXNU tree records an unavailable ArmCpu gitlink 2e11cda72740b985dedde3e32ba72b0fd64eb475, while components.toml selects the available 93a5030c5d983d0ef90f0fca93879d6e36ad1ba8. The fork aligns the checkout index to the component catalog before recursive submodule initialization; no CPU source is patched.
- The Intel runner Homebrew rejected the blacktop ipsw cask zap stanza before tool installation. The fork installs the official ipsw v3.1.742 macOS x86\_64 archive directly, checks its pinned release SHA-256, and prints its version before using it.
- The pinned ipsw release uses the version subcommand. Tool setup now runs before source checkout and explicitly adds the keg-only Homebrew rustup directory to both the current PATH and GITHUB\_PATH, checking rustup, cargo and rustc.
- The fork normalizes missing new-file mode metadata in the recorded Mesa patches before packaging. The exact iPadOS 27 decrypted OS and its AEA/plain digest records are cached separately; the IPSW loader rechecks identities and content before reuse.

### å®Œæˆæ¡ä»¶

- All source pins resolve; every selected component has a record; status shows the intended overrides and patch order.

### å½“å‰èŒƒå›´

- Local overrides can select a different source from the published pin; record the effective source in each verification result.

### ä¸‹ä¸€æ­¥

- Compare the effective status output whenever a profile, source or component selection changes.

### è¯æ®

- `source`: [Implementation and configuration described in this section](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/board.toml)
- `source`: [The sheng-lite=2 profile disables com.apple.iconservices.iconservicesagent in addition to the sheng-lite=1 jobs.](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/scripts/check-boot-watchdog-policy.py)
- `device`: [Boot 50d4021e7 with sheng-lite=2 recorded no iconservicesagent PID or associated main-thread wait. Settings opened. All app icon artwork was missing from the photographed Home Screen and Dock. The continuous-HID flip median changed from 15.358 to 9.631 ms and P99 from 43.232 to 46.384 ms.](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/reports/ipados27-touch-frame-gaps.md)
  Command: <code>fastboot boot sch4.img</code>. Revision: `fe636ce2c24b5f5ef406e2dc70504d2573f00092`.
- `source`: [On 24A446, iconservicesagent runs on demand with FORCE\_SOFTWARE\_RENDERER=0 and CI\_ENABLE\_METAL\_GPU=0. The stock J820 Jetsam profile sets a 15 MiB inactive hard limit and a 1,224 MiB active soft limit.](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/board.toml)
- `device`: [On 24A446 boot 41dcdcce, iconservicesagent PID 168 obtained the Adreno 740 Metal device and created a command queue. Eight completed command buffers contained 149 draws. The kernel recorded 495 paired submissions and retirements with zero replays. No fault or exit of that agent was recorded through the 240-second export.](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/reports/ipados27-touch-frame-gaps.md)
  Command: <code>fastboot boot ico4.img</code>. Revision: `1c0d9770f6b3cf8de565ba793146c8d5427b979f`.
- `device`: [On cold-cache boot 41ee75ce, the Home Screen displayed complete Settings and App Store icons. The 56 px Wi-Fi, Battery and About cache variants were transparent. All 488 GPU submissions from iconservicesagent PID 139 retired. Launchd recorded a per-process Jetsam termination after 173.752 s.](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/reports/ipados27-touch-frame-gaps.md)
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

- `source`: [Implementation and configuration described in this section](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/proprietary-files.txt)
- `source`: [Shared FDT initrd block-device publication; board memory policy remains in uefi-sheng.](https://github.com/UniXNU/UniXNU/blob/8d157ee18ae9c4d518aba28cb3040a84e860dcd1/package/UniXNUPkg/Driver/UniXNURamDiskDxe/UniXNURamDiskDxe.c)
- `host`: [2026-10-26: DEBUG firmware and a 219283456-byte boot image built for the minimal arm64e kernel. DarwinBoot accepts arm64e capability bits. The kernel was relinked with legacy threaded starts, all 103192 fixups were walked, and the source corecrypto HMAC was regenerated after the entry and panic probes. Prior notes report fastboot download and boot returned OKAY; kernel and userspace execution remain unobserved. This handoff only rechecked the existing image SHA-256 against the archived manifest; it did not boot this image. The recorded base revision has uncommitted build changes.](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/reports/ipados26-boot-build.json)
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

- `source`: [Implementation and configuration described in this section](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/dts/sheng.dts)
- `device`: [Boot da1dbd496 recorded 6,680 exact SpringBoard samples with CPU IDs, 6,679 ready Arm PMU readings, 8,485 DVFS windows and main-thread Mach wait durations. The five busy long flips had maximum votes in all 82 governor windows. A synchronous XPC wait involving iconservicesagent overlapped 4.444 seconds of a flip gap.](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/reports/ipados27-touch-frame-gaps.md)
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

- `source`: [Implementation and configuration described in this section](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/dts/sheng.dts)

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
- The fork userdata artifact includes the OS.vroot and SystemOS.vroot data objects required by CONFIG\_XNU\_SOURCE\_STORAGE\_TABLES=userdata. Block tables are regenerated from the selected root bytes and checked against the shipped signed headers before packaging.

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
- `host`: [Source-interface compile audit with uncommitted workspace changes; source and object hashes are recorded. Link/runtime/edge qualification remain false. Historical device results in this area apply to iOS 17.](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/reports/ipados26-source-drivers.json)
  Command: <code>cd ../UniXNU &amp;&amp; python3 scripts/build-sheng-source-drivers.py --tree out/sheng/ipados-26.5.2-23F84/sheng_ipados26/tree --device ../UniXNU-sheng --storage-source out/driver-sources/IOStorageFamily --hid-source out/driver-sources/IOHIDFamily --with-storage-family</code>. Revision: `2ab05c11ae80e8b59dac2d312f627e78cacc0fca`.

## æ˜¾ç¤º {#display}

`implemented`

ç»„ä»¶: `GopFramebuffer`.

### ç¡¬ä»¶ä¸ä¾èµ–

- UEFI GOP framebuffer, stride, pixel format, splash reservation and board panel/backlight controls.

### é…ç½®

- Select GopFramebuffer; CONFIG\_XNU\_NATIVE\_LEGACY\_DISPLAY=y; artwork-display-gamut = sRGB.
- sheng-vsync=120 requests board display timing.
- sheng-dpu-scanout=2 lets the display pipes fetch the compositor surface through a stage 1 window of the display bank \(TCR2 SEP 7\); off by default. The flip waits for the GPU fence of the frame \(always on\).

### æ“ä½œæ­¥éª¤

- Verify GOP address, dimensions, stride and pixel layout before enabling presentation.
- Build the late display archive with the selected OS ABI records, then check display publication and frame presentation.

### å¼€å‘ç»éªŒ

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

### å®Œæˆæ¡ä»¶

- A known frame appears with correct geometry and colors, then userland presentation and backlight controls work.

### å½“å‰èŒƒå›´

- The late display builder needs qualified prelink candidates and ABI records. A timing request requires a measured presentation result. The 24A446 default-surface adapter still requires a hardware boot result.

### ä¸‹ä¸€æ­¥

- Record frame timing, pixel format and presentation evidence for each image used to qualify display.

### è¯æ®

- `source`: [Implementation and configuration described in this section](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/package/LegacyDisplayProbe.cpp)
- `source`: [The diagnostic ring timestamps VSync timer arms, sends, idle stops, late ticks, starts and refresh-rate reports.](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/package/LegacyDisplayProbe.cpp)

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

- `source`: [The joint latency capture exports vsync tick events and CPU frequency windows alongside HID report times. Exact user-stack samples are marked with peer -2.](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/package/BootDiagExport.c)
- `host`: [Host replays cover adjacent-key taps, bottom-edge tip-down coordinates and four- and five-finger pinches with stable IDs.](https://github.com/UniXNU/ShengNovatekTouch/blob/3b44b1b7603eaadae942ea44ddc51bdcc48ad060/Test/touch-core.c)
  Command: <code>python3 scripts/check-touch-host.py</code>. Revision: `3b44b1b7603eaadae942ea44ddc51bdcc48ad060`.
- `source`: [Implementation and configuration described in this section](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/package/TouchBoard.h)
- `host`: [Source-interface compile audit with uncommitted workspace changes; source and object hashes are recorded. Link/runtime/edge qualification remain false. Histori6À@Œ’âv»}?‚[y•xdK'.%ÅH24MóS’¹m«dº0ã’!Kè>hëÈ¸©PĞ­ƒÚ´?…šG
ŞT|o»ÑH^E ¡i·ï™ÙCë”ÚU\Ä%€"€àM{¿í\WÊà6„nøT”dòö—ŞâV) ´»’,’äVx°PûüâºF@Æ`ö˜$# ƒøŒ¨ĞU\.ã2>`1UCØ&Tê¶Ô h‘Rx»»_,½­P„#À{@æí•]4·VM)ëÕfy…¥]ô€ËÅ].ñªNê³½'Å{@Ë‹åİ‹‹ ‹ËU•ah^"9 bàíBcXTé¶Ín‹¼ 1Ür§¤í²J§ ÅmÀ¯§`x)D’M€ô‚¤z@ Œ]a;TZ1 6 ’¬2c¨lCŒ‰ÕZ%‰Y»2 àî!Æ¨Jm(LU.’\T*˜Y® *Bˆäs)Ìe:¥™óÏêyaªra•\.iWØQ9²Úñ”ìÔRúàŞ¶m»5«³.çîmjû¢tÛV:jlf‹‘„Ìlif³¾
1 äá–µª\r
@S`Zt¿d•ZJê)‰Lf*U¹˜‚ë*"ciC‡\¸$}Èà‘ïGLAf¶!ÀÌlİw°¤üZhZéÒúÀ*éÑS<LªÃ§¼÷œ û\.JÉ…™ÙsÊ‡æ€hÂñŠ×‘Œf•<CÖA>!9İ×óOÜ0c#.WØO¾'İĞİy$Š+_7½g>·ï§¶!áˆS¶]ª›ÜıIìe§—ËûÌİ3™µ­â»cÔg¨)äøCÒnĞ#|†Fı,c$¤b‘ÂêÄÆ=1uó½ô ±Ì‡²„tB|9èruäx‚ñóÏ›qİ½—{"@Úß>+ÆÓ€õd"&ÃÁâNÚÓğgåº5Óò²»ç:€e"É}”f„7¢'ô’<ÔpÎOš1&Ï¶/m(#­N 2WÙ¹)X»VéîJSqsÖáòÓ¾‡ñ	=Ø±ûMã‘
¯Ùg9Id²àƒ¾êDÒ‰'¹¯ñÇî£‰ÖôÅn¾iÁá¼»À÷ÜÈ÷Üü 8&á°zûûRn· ÅÅ:b˜<òÀ9£à	¢Ñ	¢Ôíè¾—˜mh@~B£SŸIªšüİ?èòaOW\«|mºß‰)H–\µr={»G_çA%SBAÌ)IKİ‡k•ïOR;¶Û¶£>—k
İ+™Àğ &QkÔ`-5–COìÄøùk¥2Ì gÈiòÚ,µ#óÍL¿»—‹8ÙÃo
ĞNdŞG¥²DKµe¡y¹Csã‹çŒgè@Kmí™Â@»#ÖÜÇÄÍ³×Àäÿ4ã…4ë%Ø7!æNŠ©*µ–´=1”ÛŒ™wÒ)ÀöÚˆ†€É‰ëÚ†ç{d·½JÁİ™åWrX›í}òPĞAÕL*4A!›üoµÍâŠê5€ÍL|`f+çTåtsß—zhF%‡´<µÃŠÀ*`I ªĞ5€ ,l†“ğÍY`§–$l'·RñÕ´ö°¥BcG}Ü}%iÅı½^: NÀpBNxb:İIÉw ªÆ”:¨=œnÁ"c½Nv´óğ‰²ªØŒ4Xè;O O½Fjäézëµö8
Ÿ„äKŒ$³]O%ã»RêAõ@£z8çiÿ¾*)5$eÃ%ñ”c<™çNÈ'€µ`!ÖkI+%/W4®ôx`Î1ö©Ÿ ?R!­ìÍzi¹`¬4HL"Ù÷†ğ[€6›ÍÚÌ®Ã|nÂµÃ¾ó‰ÉÌ%f‡jÛ©_»7OwÀm×VT8¥ô'D³Ì®" ¬V«€UÈçĞèĞ?ØŠäoht`ªv<qîdŸš7t/ø”¥V‚jÓïÈ¨·})øúúz-éÚÜ•º¸´—N¥ºó6’IÂ†k-Ñõ	$í0 >pJ™ÔM“ï”MpYªÿQGRUÆ¡…1ÇÑ(I?^·m»
©hŞ*À9a DHçœé3Óõ3’:4W@íœ¤õ·,JŸÕÂC7ĞØƒ»º¸X`\ÆZ­VkwßÄ¬n!©Vš·@Ò¦à'(1—#2à¾Üd%{/iM:Ú¤JŞÓÆwü¿`’Ú‘„òï@r±XXÛ•³;•Ûl64Móøî­[±Ø¥€“!ä§’ÊÒ€ş<Œ°½u`Ò¾tÒæ^½Ü€Ö¤EïŠ
@o#Àî'"$yÈê'Im«ÅâbÃâ^`¸É(é_?~üú+¯¼ò/w./ïÆŸİDÚpj±±WcÜt–ha¹ˆvõİÿø÷;îşMÀ[o½õföÇ¨øp÷ï|éK_úÇ Ûxu)=»¹rN{Ùä÷? AíÍÏ ü â?ë;ùÛŸşô_êîÇ>óŒª>”¹W,b@»¸şî7¾ñF8>÷›}å37ğúµ:n//ñèzÍÛ‹;Ÿ%ù‘„¥,Øëµ 1•ñ])e§ª}\©n/É"’×ë}³]RÎ=B$h DT.!B$-ª'±5K=g5€u/¤ Á‘0¤u}’MUìärJbŠˆªºi	Á.€sU±S¸ ±@±”ÔV•¾eœˆ)!0-ö%“Ğ zP+ ¶K-Ù «}¿^	µ1MCiîşp»mT+ õ¦…»‡Î)@b½mügµÚl›€¸ÛIÈáX7ÛÍÏk´İ¶àXˆñŞ4mÅjÚ‡"6Û¦ÉëÔ´íQ+3 p+ç{õÒ£ n%…èeØÂí—ÕÆ!×µ[IŒ$ÌÀÆˆjëÖµ2°!Ù`­ë‘ €K-ª›¼Ô­ÿWëz$ x7%½·p±jV·«Í‡èK€ ›˜DµŒñåZñ,á¶¤¥¤&"¶\Ş«P´Û0\|Sydcx±V@ì’&^ ÀBÚV(—èg’´$Y­Ê™…[’–è–Ò$‘²½z½2ÆaFhÅkS'0J )!d¬RåÈ !äÀJ	6Ù
™”U.vãÛVx¼êË@‚²Ëu“¡X³„’É\N’XÖ
(MOèTiÂGÍêæ®ppÛrLÛZ5Û¶UzG¶ór Y­ÊŒ³S ÒïËªU.'xì^Æ03[ÔÈ²SP7üe‰ÜÕ	Hˆ	CïÙhfõ²~ùF¨gÛ5Ç¡0bÛ‚hªµ!‘!3DNUµ„B7w¶°!'k^0dÈS³;·MYÍ€†„Ñû¼¼â8dÌåƒm»{µä´ÉW^tR”À´¶TµLAj
ı\³z%K¯¾2ÂÉîmUV¬r4u›±Û
$êU¹.¹ë¼|YªN¿r>T¾ÈT)C·,¨ê–I&Èo·Õ½%™z}`Ådñ²êt.¿’·.¦?ª¢¹qHLN¡›‘ ŞE[³’•ÁT@÷¶~­6”·¼K	^÷úä¶bŸà	Cr
İùu­€\j²H…FÒ{ •P9ú¼ù ÚyÛ6>8…ÎmKZUìšz’y¿¦B•G+m”V-ÂuÅ648…N	 Wìå6	cñnd½ï>´Ød5‹³—«ZB	Cç¶M[·„\ÍvÛ€6mÕj¥õv“ÇX	nÖ[¬×ëj%Ô4m³YûHå¸Z­ª´Ùn7ÛFC¡±Ù8<xP/ ¦Ù4#,ë·M›W©òX7Û¦mxIÆKk›Ç>xğ J¶ı_?ñ/Ü]ò¶ˆK Ş	›õû?y„|¾F@/,ü‡Ÿ{í“·şóÍãòEo¿ıößø*~ş±ßzV¹sï
üâÃ3É‡ï¯ğÂ«ïÿÀ€·ß~ûï |uo¼şúëàáÃ‡÷H~²f4’î ¿şõ¯ÿııû÷ÿê³¿ó‡×5ZÜÁå~ğƒˆ$¿öÅ?ù³÷Š%œª<^º÷Ò{ï¼óÎ×" \İºÚÈÕÖmBV/[./Öª»rÚ×±#»åj[©âÊi–‰<h¼Ğà´/86sKëVÀFç$!A*®mï rpš+§% ’0håg ¨÷r.mÔ-"~.6Ä•¼ŞªÏ V­‘\ÉÏÈ†@¬^ŸÊ5[ÿ¿Ívûşù8¡¡¬9rª´>23ws?•ÑJÖ -Û³±¡´:¼ŸÉä2‘í®_¹Ê… 4ÔÙ¨\è&
óœT1 ç£rİì`Êuëh—Ê‘‘gÈHíyH§W9vn*×oC}6nÛq&Jnû,ë@NAãhg©ú<+öâª_åš­­·Ûg£rçy9Ö¾Ø×¬—kÏÈË‘xVÕ»mÁÏFåí‡(ï>û<É)‰gç8¡Qy{D•ûƒ*¶D-÷çÓlzrÊçX¹»ƒáŞÏsßXå?ä¦<OyWÛçä5‘P·¨¤v>ïMÁwÂÜ¶£å·öœlbÙy:2ÛPèk;saHÀZvŸÛ_a¼ÊÏ:XÑN+?éŸÚbÈ_õ E~~{XåDŒimœ´§#é¿…“Ô¾#UÑ
‡ÊBSOÛ‰ıÃ¤86!Œ$A SŸ£›*ßØœoêßâº2}  s‚Ö¹DŸáÜeÔ°ÇğSK²¼×Üg 0á°ÊQJ[ßªsÉ]dç@UÒ†ìıïrsUöH(ˆ3®uîüÎ¹nƒ±â*:+Ù8÷e^FeĞk Qıïp8¨§N÷“ì[xè\÷¿3W·)	’ÍÓ´!°FÁkÜic’Vá6v\³rÏğvÌ~R'Ê!S¹¤n¶§!”ApŒ-Ø÷úÒ"/YŞ{¼%§ŞmÜË)ëíVÙÜ‘w>ó¯4ŞÍ}n—7ÎßÃu„œÒa‰Ë•›”kO»·çuxm £ ©½sÔ¥ûRÌÆ’¡[V3ï2-q§ğÈ™ ›ÎÙ±ÄSb‰†–¦çÌÊB½û=ÄPlVpœkHqŞFçæâÓM‚ğ|Ì1ö.g,)Ë‡:éXƒÊFî6p'…aÌ<Ë°±ÃÁ®,]ê)ÎIGİvê›f!9	sëŠâ>8N“fzŞrÀÌËN1 C•çË™bÑ$®ajèùşÁºõç¦é˜F£èñ¹¿'^ÎÓ„ßi¼‰t;É†|×	cjğ™8'JH{òÎ}k,!±×nšò«ıııÛ6eµ#8ğ+›õlŞ‹jÖİğ	Ø·vX~ ÜœÃ(kÔ·Át+éõô.¥S«[Ÿ6Í1ÍÒ~óĞ´X2heOR…¼¡’Q4±\xRcu°6:«j‡\ö\î ¤8>Ÿh8è<L}TÆ¡’™å†Øl¯s—dn¾Ì§zCOçDX™k×qÆã•aä¨*÷Sc4x¹¬¿6;C4UZ’®ğÄNlĞ³Ãi»›H…Ş:]“ò°²Ùw¦¾I<bC,%TFOÛU#×p'y‰ƒ}¤ù¸DÍ¦İ2¥‰Ø«¬ü¹Ëó=ŒıöØ‡ër®T»4¢l¼txÎw¯¼æã  ›2ˆ½ºâ…_<y¿O9ÖÅÒ~‘?àÙ÷Ä"=Ï‰R%÷UÏ§¾{÷·^ÅÊ`ËQ¬íç˜÷¾Ê©I0‘óÙÍN¶³!=a6º×,¬~½EÒ3ìcm’”l›‡Fì»ñ!ï=Ô> biÉÎ•#KOÇãi‡Ú{·ÎÙXêÅ¦¬nä6_¾ÇRIgDØ)às@IXÌÜÄáÇ£»üM,sWœÆ\:Å)É†<ı§Lèèe-$cÀN æXymôíà±:ŸÎ!M„T4P>â“âP¶!v*ÔXœcf1«kPCØ¥9;%.¤Îèå)É¶E(óÿHõóúrF8…~õÖ] D®pqÊ¨=Û‚¶Ö‹ÖvÔuğØ>¨¯u3‡\…İ%µd
°İó}?½z÷İw¿uÿşı/¼ø‰ßıf¿LhA{d…mõŠ1ñ„êkr³*q¤ 0¢:Q\ÒdLO€ ß}5èÁÿûO_~ùåo Ş}÷İom6›/ âc¹\~ûÕW_ıâÿ(º‰	¦Îû    IEND®B`‚    ‰PNG

   IHDR   9   x   HZL   	pHYs  Ä  Ä•+  IDATxÚíšÏe÷QÅÏ©ªïíîùå8™¶¢x€˜à°ƒ ˜!–Øf‡–,²â@2^!!±FbÅ&¯Ù alËa‘HH¢XÛÉŒí±=OO÷»UuX¼÷Æİã‰,î¤ÛïHİ÷ŞÖûõyUßªúÛÀFm´ÑFm´ÑFm´ÑFm´ÑFm´ÑFı?ÅÃÏ?ÿüo’ü# _ğ É Î'„gÀw%ıËåË—_şä‹/¾øõî~ìá‡şÑ£>úI 8Gò€ ñKx à‡?şñßzóÍ7ïîï=õÔSßÃá.éOüñç.^¼øĞıÛO÷Ş½vû?¦3–[ÃóÌQáSûÜÈíwúâÅ3õ‹"yç=ß¿~Ç>xw¬…ïİH?˜+{ıÊ¹‡¾úÇ_ùì¥K—ö~ğƒü©¤=’/ t÷¼ôÒK¿~ñâÅóÏ}ç¿ŸëYû0Nµ¥ËúÀçÚ1f97zàÎgwú¸ï¼wÇ7<Ë­TÑîÙó¨…¢gÅ›¯ŞüàúÕışæŸ}ék .IÚ¾I’[’>ÀÔÜ;æ[Ó˜±e9…''Ë±tuMÛ#³½H{4³İ§íğ:˜clÃ»,¶r+h[Ñq°˜Çb?À |äÖátİZ™>{nºÀ°š¶9s²a9¶™Ã™6"i1Y-n/z:;[4·“Ù\î6c®Ğƒ´°Dh0¸oCS;€ Î 8¹½ª g¶ÎÏ¸1}²ŒÉrk²™a5¶l¶=ÃT­ªö( ÇÙnÖsz˜|Úv‡"h6&o?XôHïpï¨V¬
åšëÃH®ŠÏÖö}†îéÃ2ÆÖ‡ÍcË2L…ğ4g“¨ÌìˆĞ'¦™$aæô
³È
í¸Ã5sLÆ0·¨èPUH:Âuä@Œí¸@·ô`aIgÆ°ô°´°2g™±H‰–ô‰C’\BİœÉÜ®F@#ƒÖaÎP1îå:rA’1ÙY#Ë"ÒBnÉ%Xj×d¹Ğ 
€![IÁ›4’.£¯€c„y²#aÈh7'ÉÕç:9­_ÍÂwœ,ÒÂ“Î
CÑ˜NKíBÁPhvë²a0Ğ.ÂfeŠ0FİH—:H~è™ÓaÈ±Z“rÃ ÉÜ$Œd‚4
FÊH+‘FÃĞ$£ø¦e$l§¢9)'îôR‡7üĞ$©w¯Ü¾b“ç0›}0}0=bIaÓHÖ>PcxyÖ'Y›çòšá=·åbÌ\0*sÔ¬¨Y1w^T\úÊƒ¬FÖ!%­ğşàfî‡×ìÎÙ¶˜#löQsL–1l­Î–6y×P¹ë i‹¹¼esväAGÎ=rÑQs9{ô¢J™¥±jm¾æZO<¾‚mªÚ@ƒ Å¢h¶:zŠyˆÙ3ÂaMVÃº›óÜ‘‹°š5:¤Ò@+¨’€¯¹âR=h‘È’ÑaL9¬Š2U«<¦êšÙŞëäèE{—¢[Ë£-† 0–nãĞ> ®C (´Qn9SA0….T’"ÌtY¦O²	²éÙÍœ;Tí*zgGNÑ… ËAàúj¬Û;ysu|äPÃi–R;Š)°*;(–7*¥nV“h¸}òq¬†kÁ”°j¸ª]-W­ÁÌÕ À[ ^sÅİ.õ3 ¿A0ÑŠš¹mT¡Y¥jƒµˆ†I¨cÚŒ4)ÁºÚ$š$ï‚K0$#h‚À« ¾¶æZC¾»:¾ñ·8Ô-0)îR±ºèlu‹DÃp|jA‚I ªMKğL!…Dƒè ^?Ìu/äÏ l(hÕè««ÍD©H6ÁL„}?)ĞÑM	”dÒò K2ÀW\§ëU©‡`ÁFSj34Z-B”N±ºa<~ï£"%Š0HËn™&Â¨&€«÷pm´ñ]7¾ëÆwİø®ßuã»n|×ïºñ]7¾ëÆwıEú®×zçŠÅÊŠ¦;Ó·b_VÛ–6¬-PÓğ‚ƒ[Wµ´$sé»ÎÙ‘‹¬:ÈQ¥¨TÌÙ£Sï»\[ìÛğ¹‚³‡¥;g˜ÇPiŒEmY·œ&W•,®^”«‰˜÷ÿ«´ã¡Øè¾ûâåo­Î…åÂ§fù¼(ÎÕÑí‹yrfäœs•FeG¦²çúxßÕÖ‹ŒFO…Í–˜4|–àJIH¶›ºi ƒ¡@ì.´>Ë#@X=j%HZ­u¡ÍÔª¦ xŠ½Pt¶0÷êÑI"1PˆN÷÷]%qí»Fúd¢¸S!v´Ëšmiâ İ½µ€5A •7–ë‚•` lH®@ûPtm½/X‚ĞF4 	,SWÓº…V7Sfé²$Q4•˜-2İÙğÌ}×5W  ›·	ÑÜrØp3 “!3Ò†nS1
°D…€Ò…–Ş»DŞË7¢Ş¿7@F¶„6R\UnŠ- œš(5ª¡²FG/ÛWD[[CU Š„ÊĞ¸Ağ›{ O?ı4QøÀ`DãPl`Ş#=hf¢b.ª&Q£…Ñİ£A­Òİmj™t  ¡ç¦€Uæ¬r DĞ ˜‘ a(N8) gg³“íIcu±("áòFã]“=ŒÂÏ>û¬Åc=Æn
²*¼=5¿ìF’£.a»J[­Şªn+Iİİ)	ê®´ä“º×wè¾g^œ¶Ê] Ì@#H`¤4sºaÛÍÏ‘´£ÉìC80YŠ:yuuUÕ«\n“nîîî2vww‰9¯œXÔ5—ı‰ağ	Ôt6ÑÛ™ÅÌÎ¹ªªº+¥F§ºÔBK½
Z·´,pT¯{–pŸyŞ H' ‘¶ü†IÒÑhnÃÛiˆğˆğ3á~>`4ì¹°0ØA‰®fZäû»×v-v¯íšJïHİÑ;&5ÙP÷¤í¹u&çêƒ¹²æâ\ÅœİÕİÕ%	İÙBõ2f]ë& ©—”ºÛp¨Í€DÒ@,Ë•­Î0ĞÜ–C«;ÒÓÃƒ>Š##Ü4âlĞ'kÜ!8¼¹¨Û¸î"u pÁc:7±oõMŠÌ[xß¤-BÛ ¶gáLÎ¥ƒEê`1[eõ¼(V5z‘¦jõœènª%TZKï}™½„šk8Ş“¯"—3c­fgl_¦.ÃYa4ºÕdfáªhD8z’i(Qw&Ğ)@×mİ0ûVßòm'^öõ÷_zÿÁÓlI XšŸfÈã‚ O?ıtüáï^ş3ü%‚‡º7ïöµ#'wÇ-/ˆût>ÿçÌr$aL‡Şôç¾?¼ĞúOj}WêºüÔåïŞ8„MÆU‹â7~ïò"âw.}şìÉ-ÇíƒùosúÒóÿşâ7üÕİ/áê¿^={~:şûüşŸ¿ûÆ÷ûO<¼Cã‰MÍy‘x}OoûşOşñÉ'ŸüÛ»³ë­Å­æ6¿ıÄ×/íœ½°}²ï{ˆ[û»¯]Á·<@1ß˜û½ı÷À/ò+¯|ïuüê—wO|¡™vI>´*¬ påúûâ¹e‡>Á©z÷¦ÈŞâp÷¨Ø?·ßWß¼ŠGñ(¸4Nºöoçò~óªEÆâƒ…ŞºùV/!‰“VUïë{µÖËıäµİk}³oözÑ†HŞ»Û‰k×®éÿy£Ö¥é4¬ÉôĞW^yE/_y¹Ö‘äécD<óÌ3ZoôHÂüFò°õâTûA™¢Oåš¼w$²Ó‰SÒ'?6’Ÿt=‘¼÷¶ğGÓÕ6éz"e’üÉ'ŸŒNÉİ`†ÿ“£Rı­o}kHr¾óÎíK?üáşÍú‹Ï_|äÂ¥/|wòÆ}¼ú“WŞß~Àşù‰'ø{>ÿÜy=íÎo]güüyÆ)H×qfÂ›¯]×ÿ¾ö£Û[çü,>:¶Së»ş§Öw]Ÿ¼ğÂ}ª}×åVòû®ë~Irßwÿã”ú®‡!O­ïz¤
ŸVßõ4:úXgàS±Õ:¾ëQÈÓë»7¾ë©1²6¾ëÆÈ:Aéºñ]7éúK«ïzRõ©ô]ÿñÖîmy    IEND®B`‚      ‰PNG

   IHDR   P      İŠo   	pHYs  Ä  Ä•+  ¦IDATXÃí–1nGEÿ¯îå’’!S¬+ø|Eº…ïag>‚)s¢ÌWqäĞ€°¤şÏAÏ,II4L&J¶€ÅnMWïL½şU5şñÕ«‹^¼x¯“İÛ~zızßÛÛı“7oŞüuÂqko÷Oúî¬]=ÿ{÷î„ãşöûY®º†¾oùó„ã6ô´kÔ³wô?N4p<ëÖ¸j‡ñèDãşf«>¢Kû0ºì˜Ëeäâ„ãş†¹ì?6ãü„ã ‡w1.–Ã8•ğƒ¶‹j>°ûRÏ°ƒzÈ¾ƒ/ÎOjİĞÈá^ ‹öŸI÷²%)øÎ8{Æ OŸéÿ¾ƒ$uV¸ó9Íò’»ãâñ ÃpµÖm,K¿†S7’nkr±$UÍ5ƒ7’ÔbÓf\“äÌ½Ç
ªÓn_snûÔ­än¾Ll$o¥®÷x$­tôğêe×’o{ÇÈùrv´^Ğ=¼7¶‹’±íîù+Í®fÊöQV¥j3;Ä6a.¶-ËøúVÕ"Ùø¨8ë¬:ÖÆZYË¾IÌ¨M‘0! UMY*ÜğÀr„4&Ç„ªS3^ìˆÁĞ°ÈlÛ=«Ó»ñ®áGN•±MU+¹Rå¢”î*—°-WQ’ÕJ%D¶×Rµ\–­&¯ñGH—êŒõjÍşº,ê³¥<Ól[ı#OFÖZ¦–„ˆš°³Á Ñ%‹œI#ŠŒJŒ“2‰#ˆï2†¨‚DI¡I½·hÎş+™ŞÜl¹l—¥f·²p£•
·YŠ.krµØTXk1[¸\¶5ÿÌ[³³¦6u³çYšto	í£:ß@~´ê˜w˜w"l‚jB>¢ÁN”	Uëµ	˜áØ	ÎP“FFš2¤¾DQ‘ÑUgı¬úùyéë©jÍÕ=ÓnM.µ	Ë¢É­lJ®©FQ¦J°ª(T«be‰Z•À*{ëYu=8¼­½ös…+1EÈq  m³F¬å×Éfˆˆ„‰`ŠÍa„I 4V¨ƒÔr†2’,˜”Ùw§ÿ³ôoKîšbÙ1IŸwæĞë5ÉÑ©¢Ñ‰Z¤BT¤ªˆµH&Ô\W!d¤b6.oÚY¥tç°ÙàØGÖÌßb6k­MÜ©µ¶r,¥¤a«RÖ°e[Ãò˜ëY¬Z$§ÌAÒbi‘µ8}Qi1†YLmŒçıİ7¿~ÿò»_NoÅ÷·Ÿùíå¿$pĞì8Áı    IEND®B`‚    ‰PNG

   IHDR   P   \   ùÓ2Ö   	pHYs  Ä  Ä•+  &IDATxÚí1kQ…Ï}óv³ËºÄ±JaÔˆ…ÿÀ2E
ÁÂôVZYûë-ìÄŸ`‚¤×´1Iaa¶3ÙIfŞ»™Mv’Yx³³ â90„MºsÎ½of7+  ª²»»»šçùkçÜ3U]uMªz àSçï××× @ `{{{­Ûí¾¹³rïi+ê,ºÖ{…ª’ZÉDc%Ï5şøy°<<ŞØØøbH«ÕzywuíI'ê-g§‘"r›°Ş…mwáÆí÷şşö}ï€¯€ˆÈó~¯¿”Ÿ*ÚK`ÓB ôº½ecÌ&€€1ÆÜ1ˆ,#j±Öb0,Y  ŒH‹hB; ½x-— ÂÇ±1 ·F²—¶$ÇYdˆ`N¤ëÉ{¯%€<t4í@QBŞ«"\Ú·©°M°%Ø ØàyÒ…a¨S",tj®ÏkŒ‡÷ä@3m‘æ\ªj®V`ƒ0éÍ²IÛIó‘aİ%æÊC‚Ö…@¸HI!Âlv2ÖÄW«å
@a„ƒJõH|õ§Hi
“`ƒ)ác¥Yö@>Tj¨Ò¦kœ£"ä9ûÃ³ğL¢åæaZpæ«ò=ÑÁ7TéÀy98Ï!Â×‹o¥	1^ÅÈí>và¼;îãş»'ºga:ğ_ìA:¦ÙŒ0E€Œ0øŸ;îãÍF˜ 9…Ùƒt ÏÂt RH€H€  E€H€H]ogÑH€6Vé©?¥TkK’$e€Î9Ò	qµPU»¿¿?*Ì²ŒÏ†æyî¶¶¶ÎlnÀ£4ME?;<EãŠk·Û:>;Ğ}LÓô÷^“$±Æp¶TÉ9çûı~Ç±=<<ü À@ÀÍ·qŸ8çÔ{Ï«âÊ²Ì‡Ã_ƒÁ`À" +8ÿ´ 7Š«Sü.ËÈŒ Ä  gãøN\(bÍ¯
ª¨@ @à¬øéÇ&AÊÄE•jáD?~ıÈ(èÌSD     IEND®B`‚    <STYLE>
	<VERSION>
		<NUMBER>2007</NUMBER>
		<TYPE>20</TYPE>
		<ID_PREFIX>SILVER_</ID_PREFIX>
	</VERSION>
	<DESCRIPTION>
		<NAME>Obsidian (black)</NAME>
	</DESCRIPTION>
	<GLOBALS>
		<BarText>0, 0, 0</BarText>
		<BarFace>233, 238, 247</BarFace>
		<ActiveCaption>233, 238, 247</ActiveCaption>
		<CaptionText>70, 70, 70</CaptionText>
		<InactiveCaption>186, 193, 202</InactiveCaption>
		<InactiveCaptionText>70, 70, 70</InactiveCaptionText>
		<FloatToolBarBorder>124, 124, 124</FloatToolBarBorder>
		<BarShadow>172, 175, 183</BarShadow>
		<BarDkShadow>124, 124, 124</BarDkShadow>
		<BarLight>233, 238, 247</BarLight>
		<AutoPremultiply>TRUE</AutoPremultiply>
		<HighlightGradientDark>255, 219, 117</HighlightGradientDark>
		<HighlightGradientLight>255, 245, 204</HighlightGradientLight>
		<HighlightDnGradientDark>255, 184, 94</HighlightDnGradientDark>
		<HighlightDnGradientLight>252, 151, 61</HighlightDnGradientLight>
		<HighlightCheckedGradientDark>255, 171, 63</HighlightCheckedGradientDark>
		<HighlightCheckedGradientLight>255, 207, 146</HighlightCheckedGradientLight>
		<PressedButtonBorder>251, 140, 60</PressedButtonBorder>
		<Highlight>180, 201, 233</Highlight>
		<HighlightText>0, 0, 0</HighlightText>
		<MenuShadowColor>240, 240, 240</MenuShadowColor>
		<TOOLTIP>
			<DRAW_SEPARATOR>FALSE</DRAW_SEPARATOR>
			<ROUNDED_CORNERS>TRUE</ROUNDED_CORNERS>
			<COLOR_FILL>255, 255, 255</COLOR_FILL>
			<COLOR_FILLGRADIENT>233, 238, 247</COLOR_FILLGRADIENT>
			<COLOR_TEXT>76, 76, 76</COLOR_TEXT>
			<COLOR_BORDER>118, 118, 118</COLOR_BORDER>
		</TOOLTIP>
	</GLOBALS>
	<MAINWND>
		<CAPTION>
			<FONT>
				<WEIGHT>NORMAL</WEIGHT>
				<QUALITY>CLEARTYPE</QUALITY>
			</FONT>
			<ActiveStart>62, 62, 62</ActiveStart>
			<ActiveFinish>47, 48, 48</ActiveFinish>
			<InactiveStart>153, 153, 153</InactiveStart>
			<InactiveFinish>146, 146, 146</InactiveFinish>
			<ActiveText>92, 98, 106</ActiveText>
			<InactiveText>138, 138, 138</InactiveText>
			<ActiveTitleText>53, 110, 170</ActiveTitleText>
			<InactiveTitleText>138, 138, 138</InactiveTitleText>
			<TextCenter>TRUE</TextCenter>
			<BORDER>
				<SIZE>35, 31</SIZE>
				<CORNERS>5, 9, 5, 3</CORNERS>
			</BORDER>
			<BUTTONS>
				<NORMAL>
					<ConstSize>23, 23</ConstSize>
					<IconSize>17, 16</IconSize>
					<SIZE>17, 16</SIZE>
					<CORNERS>2, 2, 2, 2</CORNERS>
				</NORMAL>
				<SMALL>
					<ConstSize>16, 16</ConstSize>
					<IconSize>13, 12</IconSize>
					<SIZE>17, 16</SIZE>
					<CORNERS>2, 2, 2, 2</CORNERS>
				</SMALL>
			</BUTTONS>
		</CAPTION>
		<ROUND_BORDER>9, 9</ROUND_BORDER>
		<BORDER>
			<SIZE>35, 23</SIZE>
			<CORNERS>17, 0, 17, 22</CORNERS>
			<SIDES>17, 0, 17, 17</SIDES>
		</BORDER>
		<BORDER_MDICHILD>
			<SIZE>35, 23</SIZE>
			<CORNERS>17, 0, 17, 22</CORNERS>
			<SIDES>17, 0, 17, 17</SIDES>
		</BORDER_MDICHILD>
		<MainClientArea>186, 193, 202</MainClientArea>
	</MAINWND>
	<EDIT>
		<BorderHighlighted>255, 189, 105</BorderHighlighted>
	</EDIT>
	<COMBO>
		<BorderHighlighted>255, 189, 105</BorderHighlighted>
		<BorderPressed>255, 189, 105</BorderPressed>
		<BUTTON>
			<GradientStartNormal>209, 214, 222</GradientStartNormal>
			<GradientFinishNormal>233, 238, 247</GradientFinishNormal>
			<GradientStartHighlighted>255, 220, 122</GradientStartHighlighted>
			<GradientFinishHighlighted>255, 244, 199</GradientFinishHighlighted>
			<BtnBorderHighlighted>255, 189, 105</BtnBorderHighlighted>
			<GradientStartPressed>255, 183, 91</GradientStartPressed>
			<GradientFinishPressed>252, 153, 61</GradientFinishPressed>
			<BtnBorderPressed>251, 140, 61</BtnBorderPressed>
		</BUTTON>
	</COMBO>
	<MENU>
		<Light>250, 250, 250</Light>
		<Rarely>195, 199, 205</Rarely>
    <Border>154, 154, 154</Border>
    <Separator1>197, 197, 197</Separator1>
		<Separator2>245, 245, 245</Separator2>
		<GroupBackground>235, 235, 235</GroupBackground>
		<ItemBorder>205, 181, 130</ItemBorder>
		<ItemBack>
			<SIZE>20, 20</SIZE>
			<CORNERS>2, 2, 2, 2</CORNERS>
		</ItemBack>
		<ItemCheck>
			<SIZE>10, 14</SIZE>
		</ItemCheck>
		<ItemRadio>
			<SIZE>10, 14</SIZE>
		</ItemRadio>
		<Highlighted>
			<SIZE>55, 22</SIZE>
			<CORNERS>2, 2, 2, 2</CORNERS>
		</Highlighted>
		<HighlightedDisabled>
			<SIZE>55, 22</SIZE>
			<CORNERS>2, 2, 2, 2</CORNERS>
		</HighlightedDisabled>
		<ScrollBtn_T>
			<SIZE>30, 12</SIZE>
			<CORNERS>2, 2, 2, 2</CORNERS>
		</ScrollBtn_T>
		<TextNormal>76, 83, 92</TextNormal>
		<TextHighlighted>76, 83, 92</TextHighlighted>
		<TextDisabled>167, 167, 167</TextDisabled>
		<COLORS>
			<Black>124, 124, 124</Black>
			<Black2>90, 90, 90</Black2>
		</COLORS>
		<BorderSize>2</BorderSize>
		<ButtonBorder>
			<SIZE>2, 19</SIZE>
		</ButtonBorder>
	</MENU>
	<BARS>
		<DEFAULT>
			<Bkgnd>233, 238, 247</Bkgnd>
			<GradientLight>208, 212, 221</GradientLight>
			<GradientDark>208, 212, 221</GradientDark>
		</DEFAULT>
		<TOOLBAR>
			<GradientLight>233, 238, 247</GradientLight>
			<GradientDark>209, 214, 222</GradientDark>
			<GradientVertLight>233, 238, 247</GradientVertLight>
			<GradientVertDark>209, 214, 222</GradientVertDark>
			<CustomizeButtonGradientLight>186, 193, 202</CustomizeButtonGradientLight>
			<CustomizeButtonGradientDark>172, 175, 183</CustomizeButtonGradientDark>
			<BottomLineColor>172, 175, 183</BottomLineColor>
			<GRIPPER>
				<SIZE>4, 4</SIZE>
				<TRANSPARENT>255, 0, 255</TRANSPARENT>
			</GRIPPER>
			<TEAR>
				<SIZE>35, 3</SIZE>
				<TRANSPARENT>255, 0, 255</TRANSPARENT>
			</TEAR>
			<BUTTON>
				<SIZE>22, 22</SIZE>
				<CORNERS>2, 3, 2, 2</CORNERS>
			</BUTTON>
			<BORDER>
				<SIZE>9, 9</SIZE>
				<CORNERS>4, 4, 4, 4</CORNERS>
				<SIDES>2, 2, 2, 2</SIDES>
			</BORDER>
			<TextNormal>76, 83, 92</TextNormal>
			<TextHighlighted>76, 83, 92</TextHighlighted>
			<TextDisabled>141, 141, 141</TextDisabled>
		</TOOLBAR>
		<MENUBAR>
			<GradientLight>208, 212, 221</GradientLight>
			<GradientDark>208, 212, 221</GradientDark>
			<GradientVertLight>208, 212, 221</GradientVertLight>
			<GradientVertDark>208, 212, 221</GradientVertDark>
			<TextNormal>76, 83, 92</TextNormal>
			<TextHighlighted>76, 83, 92</TextHighlighted>
			<TextDisabled>141, 141, 141</TextDisabled>
			<BUTTON>
				<SIZE>22, 19</SIZE>
				<CORNERS>1, 1, 1, 1</CORNERS>
				<TRANSPARENT>255, 0, 255</TRANSPARENT>
			</BUTTON>
		</MENUBAR>
		<POPUPBAR>
			<ROUND_BORDER>3, 3</ROUND_BORDER>
			<BORDER>
				<SIZE>7, 7</SIZE>
				<CORNERS>3, 3, 3, 3</CORNERS>
				<SIDES>2, 2, 2, 2</SIDES>
			</BORDER>
			<RESIZEBAR>
				<BACK>
					<SIZE>3, 11</SIZE>
					<CORNERS>1, 2, 1, 1</CORNERS>
				</BACK>
				<ICON_HV>
					<SIZE>9, 8</SIZE>
					<TRANSPARENT>255, 0, 255</TRANSPARENT>
				</ICON_HV>
				<ICON_HVT>
					<SIZE>9, 8</SIZE>
					<TRANSPARENT>255, 0, 255</TRANSPARENT>
				</ICON_HVT>
				<ICON_V>
					<SIZE>15, 3</SIZE>
					<TRANSPARENT>255, 0, 255</TRANSPARENT>
				</ICON_V>
			</RESIZEBAR>
		</POPUPBAR>
		<STATUSBAR>
			<BACK>
				<SIZE>35, 23</SIZE>
				<CORNERS>5, 8, 5, 5</CORNERS>
				<SIDES>1, 8, 1, 3</SIDES>
			</BACK>
			<BACK_EXT>
				<SIZE>35, 23</SIZE>
				<CORNERS>3, 8, 5, 5</CORNERS>
				<SIDES>3, 8, 1, 3</SIDES>
			</BACK_EXT>
			<PANEBORDER>
				<SIZE>2, 20</SIZE>
			</PANEBORDER>
			<SIZEBOX>
				<SIZE>11, 11</SIZE>
			</SIZEBOX>
			<TextNormal>35, 38, 42</TextNormal>
			<TextDisabled>141, 141, 141</TextDisabled>
		</STATUSBAR>
		<CAPTIONBAR>
			<GradientLight>233, 238, 247</GradientLight>
			<GradientDark>186, 193, 202</GradientDark>
			<TextNormal>55, 60, 67</TextNormal>
		</CAPTIONBAR>
	</BARS>
	<TASK>
		<GradientDark>233, 238, 247</GradientDark>
		<GradientLight>255, 255, 255</GradientLight>
		<GROUP>
			<NORMAL>
				<CAPTION>
					<DarkNormal>221, 224, 227</DarkNormal>
					<LightNormal>240, 241, 242</LightNormal>
					<DarkHighlighted>231, 232, 235</DarkHighlighted>
					<LightHighlighted>255, 255, 255</LightHighlighted>
					<TextNormal>55, 60, 67</TextNormal>
					<TextHighlighted>55, 60, 67</TextHighlighted>
				</CAPTION>
				<AREA>
					<DarkNormal>255, 255, 255</DarkNormal>
					<LightNormal>255, 255, 255</LightNormal>
				</AREA>
			</NORMAL>
			<SPECIAL>
				<CAPTION>
					<DarkNormal>221, 224, 227</DarkNormal>
					<LightNormal>240, 241, 242</LightNormal>
					<DarkHighlighted>231, 232, 235</DarkHighlighted>
					<LightHighlighted>255, 255, 255</LightHighlighted>
					<TextNormal>55, 60, 67</TextNormal>
					<TextHighlighted>55, 60, 67</TextHighlighted>
				</CAPTION>
				<AREA>
					<DarkNormal>255, 255, 255</DarkNormal>
					<LightNormal>255, 255, 255</LightNormal>
				</AREA>
			</SPECIAL>
			<BORDER>76, 83, 92</BORDER>
		</GROUP>
		<SCROLL_BUTTON>
			<SIZE>30, 12</SIZE>
			<CORNERS>2, 2, 2, 2</CORNERS>
		</SCROLL_BUTTON>
	</TASK>
	<TABS>
		<3D>
			<BUTTON>
				<SIZE>57, 24</SIZE>
				<CORNERS>5, 5, 5, 2</CORNERS>
			</BUTTON>
		</3D>
		<FLAT>
			<Black>109, 109, 109</Black>
			<Highlight>73, 73, 73</Highlight>
			<BUTTON>
				<SIZE>24, 15</SIZE>
				<CORNERS>4, 4, 0, 6</CORNERS>
				<TRANSPARENT>255, 0, 255</TRANSPARENT>
			</BUTTON>
			<BorderInnerNormal>233, 238, 247</BorderInnerNormal>
			<BorderInnerActive>233, 238, 247</BorderInnerActive>
			<BorderOuterNormal>109, 109, 109</BorderOuterNormal>
			<BorderOuterActive>109, 109, 109</BorderOuterActive>
		</FLAT>
	</TABS>
	<HEADER>
		<NormalStart>247, 247, 247</NormalStart>
		<NormalFinish>222, 222, 222</NormalFinish>
		<NormalBorder>182, 182, 182</NormalBorder>
		<HighlightedStart>249, 216, 157</HighlightedStart>
		<HighlightedFinish>241, 193, 94</HighlightedFinish>
		<HighlightedBorder>242, 149, 54</HighlightedBorder>
		<PressedStart>255, 211, 139</PressedStart>
		<PressedFinish>242, 145, 56</PressedFinish>
		<PressedBorder>242, 149, 54</PressedBorder>
	</HEADER>
	<RIBBON>
		<PANEL>
			<BACK>
				<TOP>
					<SIZE>100, 68</SIZE>
					<CORNERS>3, 15, 3, 0</CORNERS>
				</TOP>
				<BOTTOM>
					<SIZE>100, 17</SIZE>
					<CORNERS>3, 0, 4, 4</CORNERS>
				</BOTTOM>
			</BACK>
			<CAPTION>
				<LAUNCH_BTN>
					<SIZE>15, 14</SIZE>
					<CORNERS>2, 2, 2, 2</CORNERS>
				</LAUNCH_BTN>
				<LAUNCH_ICON>
					<SIZE>8, 8</SIZE>
				</LAUNCH_ICON>
				<TextNormal>83, 84, 89</TextNormal>
				<TextHighlighted>83, 84, 89</TextHighlighted>
			</CAPTION>
			<SEPARATOR>
				<SIZE>2, 55</SIZE>
			</SEPARATOR>
			<QAT>
				<SIZE>11, 24</SIZE>
				<CORNERS>3, 3, 3, 3</CORNERS>
			</QAT>
			<BUTTONS>
				<BUTTON_GROUP_F>
					<SIZE>22, 22</SIZE>
					<CORNERS>2, 3, 2, 2</CORNERS>
				</BUTTON_GROUP_F>
				<BUTTON_GROUP_M>
					<SIZE>22, 22</SIZE>
					<CORNERS>2, 3, 2, 2</CORNERS>
				</BUTTON_GROUP_M>
				<BUTTON_GROUP_L>
					<SIZE>22, 22</SIZE>
					<CORNERS>2, 3, 2, 2</CORNERS>
				</BUTTON_GROUP_L>
				<BUTTON_GROUP_S>
					<SIZE>22, 22</SIZE>
					<CORNERS>2, 3, 2, 2</CORNERS>
				</BUTTON_GROUP_S>
				<BUTTON_GROUPMENU_F_C>
					<SIZE>23, 22</SIZE>
					<CORNERS>2, 3, 2, 2</CORNERS>
				</BUTTON_GROUPMENU_F_C>
				<BUTTON_GROUPMENU_F_M>
					<SIZE>9, 22</SIZE>
					<CORNERS>1, 3, 2, 2</CORNERS>
				</BUTTON_GROUPMENU_F_M>
				<BUTTON_GROUPMENU_M_C>
					<SIZE>23, 22</SIZE>
					<CORNERS>2, 3, 2, 2</CORNERS>
				</BUTTON_GROUPMENU_M_C>
				<BUTTON_GROUPMENU_M_M>
					<SIZE>9, 22</SIZE>
					<CORNERS>1, 3, 2, 2</CORNERS>
				</BUTTON_GROUPMENU_M_M>
				<BUTTON_GROUPMENU_L_C>
					<SIZE>23, 22</SIZE>
					<CORNERS>2, 3, 2, 2</CORNERS>
				</BUTTON_GROUPMENU_L_C>
				<BUTTON_GROUPMENU_L_M>
					<SIZE>10, 22</SIZE>
					<CORNERS>1, 3, 2, 2</CORNERS>
				</BUTTON_GROUPMENU_L_M>
				<BUTTON_NORMAL_S>
					<SIZE>22, 22</SIZE>
					<CORNERS>2, 2, 2, 2</CORNERS>
				</BUTTON_NORMAL_S>
				<BUTTON_NORMAL_B>
					<SIZE>43, 66</SIZE>
					<CORNERS>2, 2, 2, 2</CORNERS>
				</BUTTON_NORMAL_B>
				<BUTTON_DEFAULT>
					<SIZE>52, 84</SIZE>
					<CORNERS>2, 15, 2, 2</CORNERS>
				</BUTTON_DEFAULT>
				<BUTTON_DEFAULT_ICON>
					<SIZE>38, 38</SIZE>
					<CORNERS>7, 7, 8, 12</CORNERS>
				</BUTTON_DEFAULT_ICON>
				<BUTTON_DEFAULT_IMAGE>
					<SIZE>15, 16</SIZE>
				</BUTTON_DEFAULT_IMAGE>
				<BUTTON_DEFAULT_QAT_ICON>
					<SIZE>20, 12</SIZE>
					<CORNERS>3, 3, 3, 3</CORNERS>
				</BUTTON_DEFAULT_QAT_ICON>
				<BUTTON_DEFAULT_QAT>
					<SIZE>22, 22</SIZE>
					<CORNERS>3, 3, 3, 3</CORNERS>
				</BUTTON_DEFAULT_QAT>
				<BUTTON_MENU_H_C>
					<SIZE>22, 22</SIZE>
					<CORNERS>4, 4, 2, 1</CORNERS>
				</BUTTON_MENU_H_C>
				<BUTTON_MENU_H_M>
					<SIZE>11, 22</SIZE>
					<CORNERS>0, 4, 3, 2</CORNERS>
				</BUTTON_MENU_H_M>
				<BUTTON_MENU_V_C>
					<SIZE>43, 39</SIZE>
					<CORNERS>3, 6, 3, 2</CORNERS>
				</BUTTON_MENU_V_C>
				<BUTTON_MENU_V_M>
					<SIZE>43, 27</SIZE>
					<CORNERS>3, 0, 3, 2</CORNERS>
				</BUTTON_MENU_V_M>
				<BUTTON_CHECK>
					<SIZE>13, 13</SIZE>
				</BUTTON_CHECK>
				<BUTTON_PNL_T>
					<SIZE>15, 21</SIZE>
					<CORNERS>3, 3, 3, 3</CORNERS>
				</BUTTON_PNL_T>
				<BUTTON_PNL_M>
					<SIZE>15, 19</SIZE>
					<CORNERS>3, 3, 3, 3</CORNERS>
				</BUTTON_PNL_M>
				<BUTTON_PNL_B>
					<SIZE>15, 20</SIZE>
					<CORNERS>3, 3, 3, 3</CORNERS>
				</BUTTON_PNL_B>
			</BUTTONS>
			<EDIT>
				<Normal>232, 234, 236</Normal>
				<Highlighted>255, 255, 255</Highlighted>
				<Disabled>239, 239, 239</Disabled>
				<Pressed>255, 255, 255</Pressed>
				<BorderNormal>169, 177, 184</BorderNormal>
				<BorderHighlighted>164, 164, 164</BorderHighlighted>
				<BorderDisabled>177, 187, 198</BorderDisabled>
				<BorderPressed>164, 164, 164</BorderPressed>
				<Selection>174, 196, 232</Selection>
				<BUTTON>
					<IMAGE>
						<SIZE>12, 22</SIZE>
						<CORNERS>2, 3, 2, 2</CORNERS>
					</IMAGE>
				</BUTTON>
			</EDIT>
			<TextNormal>76, 83, 92</TextNormal>
			<TextHighlighted>76, 83, 92</TextHighlighted>
		</PANEL>
		<CATEGORY>
			<BACK>
				<SIZE>80, 92</SIZE>
				<CORNERS>5, 18, 5, 10</CORNERS>
			</BACK>
			<TAB>
				<BUTTON>
					<SIZE>57, 24</SIZE>
					<CORNERS>5, 5, 5, 2</CORNERS>
				</BUTTON>
				<TextNormal>76, 83, 92</TextNormal>
				<TextHighlighted>76, 83, 92</TextHighlighted>
			</TAB>
			<TAB_SEPARATOR>
				<SIZE>1, 23</SIZE>
			</TAB_SEPARATOR>
			<BUTTON_PAGE_L>
				<SIZE>14, 92</SIZE>
				<CORNERS>4, 18, 3, 6</CORNERS>
			</BUTTON_PAGE_L>
			<BUTTON_PAGE_R>
				<SIZE>14, 92</SIZE>
				<CORNERS>3, 18, 4, 6</CORNERS>
			</BUTTON_PAGE_R>
		</CATEGORY>
		<CONTEXT>
			<CATEGORY>
				<BACK>
					<SIZE>80, 92</SIZE>
					<CORNERS>5, 18, 4, 10</CORNERS>
				</BACK>
				<TAB>
					<BUTTON>
						<SIZE>57, 24</SIZE>
						<CORNERS>5, 5, 5, 2</CORNERS>
					</BUTTON>
					<TextNormal>76, 83, 92</TextNormal>
					<TextHighlighted>76, 83, 92</TextHighlighted>
				</TAB>
				<CAPTION>
					<BACK>
						<SIZE>80, 19</SIZE>
						<CORNERS>1, 1, 1, 2</CORNERS>
					</BACK>
					<TextNormal>76, 83, 92</TextNormal>
				</CAPTION>
				<BUTTON_DEFAULT>
					<SIZE>52, 84</SIZE>
					<CORNERS>2, 15, 2, 2</CORNERS>
				</BUTTON_DEFAULT>
			</CATEGORY>
			<PANEL>
				<BACK>
					<TOP>
						<SIZE>100, 68</SIZE>
						<CORNERS>3, 15, 3, 0</CORNERS>
					</TOP>
					<BOTTOM>
						<SIZE>100, 17</SIZE>
						<CORNERS>3, 0, 4, 4</CORNERS>
					</BOTTOM>
				</BACK>
				<CAPTION>
					<TextNormal>83, 84, 89</TextNormal>
					<TextHighlighted>83, 84, 89</TextHighlighted>
				</CAPTION>
				<TextNormal>76, 83, 92</TextNormal>
				<TextHighlighted>76, 83, 92</TextHighlighted>
			</PANEL>
			<SEPARATOR>
				<SIZE>3, 26</SIZE>
				<CORNERS>1, 1, 1, 1</CORNERS>
			</SEPARATOR>
		</CONTEXT>
		<CAPTION>
			<QA>
				<SIZE>32, 26</SIZE>
				<CORNERS>15, 4, 12, 4</CORNERS>
			</QA>
			<QA_GLASS>
				<SIZE>32, 26</SIZE>
				<CORNERS>15, 4, 12, 4</CORNERS>
			</QA_GLASS>
		</CAPTION>
		<MAIN_BUTTON>
			<SIZE>38, 38</SIZE>
		</MAIN_BUTTON>
		<MAIN>
			<BACK>
				<SIZE>9, 38</SIZE>
				<CORNERS>4, 10, 4, 27</CORNERS>
			</BACK>
			<BORDER>
				<SIZE>5, 5</SIZE>
				<CORNERS>2, 2, 2, 2</CORNERS>
			</BORDER>
			<BUTTON>
				<SIZE>54, 23</SIZE>
				<CORNERS>2, 3, 2, 2</CORNERS>
			</BUTTON>
		</MAIN>
		<STATUS>
			<PANE_BUTTON>
				<SIZE>22, 22</SIZE>
				<CORNERS>3, 4, 3, 3</CORNERS>
			</PANE_BUTTON>
			<SLIDER>
				<THUMB>
					<SIZE>11, 15</SIZE>
					<CORNERS>0, 0, 0, 0</CORNERS>
				</THUMB>
				<PLUS>
					<SIZE>18, 18</SIZE>
					<CORNERS>0, 0, 0, 0</CORNERS>
				</PLUS>
				<MINUS>
					<SIZE>18, 18</SIZE>
					<CORNERS>0, 0, 0, 0</CORNERS>
				</MINUS>
			</SLIDER>
			<PROGRESS>
				<BACK>
					<SIZE>90, 12</SIZE>
					<CORNERS>2, 2, 2, 2</CORNERS>
				</BACK>
				<NORMAL>
					<SIZE>86, 8</SIZE>
					<CORNERS>1, 1, 1, 1</CORNERS>
				</NORMAL>
				<NORMAL_EXT>
					<SIZE>5, 8</SIZE>
				</NORMAL_EXT>
				<INFINITY>
					<SIZE>86, 8</SIZE>
					<CORNERS>1, 1, 1, 1</CORNERS>
				</INFINITY>
			</PROGRESS>
		</STATUS>
		<BORDERS>
			<QAT>
				<SIZE>7, 7</SIZE>
				<CORNERS>3, 3, 3, 3</CORNERS>
				<SIDES>2, 2, 2, 2</SIDES>
			</QAT>
			<FLOATY>
				<SIZE>7, 7</SIZE>
				<CORNERS>3, 3, 3, 3</CORNERS>
				<SIDES>2, 2, 2, 2</SIDES>
			</FLOATY>
		</BORDERS>
		<KEYTIP>
			<BACK>
				<SIZE>15, 15</SIZE>
				<CORNERS>2, 2, 2, 2</CORNERS>
				<SIDES>1, 1, 1, 1</SIDES>
			</BACK>
		</KEYTIP>
		<HYPERLINK>
			<Inactive>0, 102, 226</Inactive>
			<Active>0, 144, 255</Active>
		</HYPERLINK>
	</RIBBON>
	<PLANNER>
		<WorkColor>176, 182, 190</WorkColor>
		<NcAreaColor>233, 238, 247</NcAreaColor>
		<NcLineColor>76, 83, 92</NcLineColor>
		<NcTextColor>76, 83, 92</NcTextColor>
		<TODAY>
			<Caption1Start>247, 208, 112</Caption1Start>
			<Caption1Finish>251, 230, 148</Caption1Finish>
			<Caption2Start>239, 155,  30</Caption2Start>
			<Caption2Finish>250, 224, 139</Caption2Finish>
			<BorderColor>238, 147, 17</BorderColor>
		</TODAY>
	</PLANNER>
	<GRID>
		<HEADER>
			<NormalStart>251, 253, 253</NormalStart>
			<NormalFinish>212, 214, 219</NormalFinish>
			<NormalBorder>76, 83, 92</NormalBorder>
			<Separator>145, 153, 164</Separator>
		</HEADER>
		<ExpandBoxLight>144, 168, 192</ExpandBoxLight>
		<ExpandBoxDark>48, 72, 96</ExpandBoxDark>
		<LeftOffset>232, 234, 236</LeftOffset>
		<GroupLine>145, 153, 164 </GroupLine>
		<GroupSubLine>227, 239, 255</GroupSubLine>
	</GRID>
	<OUTLOOK>
		<CAPTION>
			<TextNormal>55, 60, 67</TextNormal>
		</CAPTION>
		<PAGEBUTTON>
			<BACK>
				<SIZE>54, 31</SIZE>
			</BACK>
			<TextNormal>55, 60, 67</TextNormal>
			<TextHighlighted>55, 60, 67</TextHighlighted>
			<TextPressed>0, 0, 0</TextPressed>
		</PAGEBUTTON>
		<BAR>
			<BACK>
				<SIZE>54, 31</SIZE>
			</BACK>
		</BAR>
	</OUTLOOK>
	<POPUP>
		<GradientFillDark>200, 203, 213</GradientFillDark>
		<GradientFillLight>229, 232, 244</GradientFillLight>
	</POPUP>
</STYLE>‰PNG

   IHDR   F      ¶ü9Ö   	pHYs    Òİ~ü    cHRM  z%  €ƒ  ùÿ  €è  u1  ê\  :—  nõ=C   íIDATxÚìÒ¯nÂP†ñèz¢kš:\b›j{8
5ÉEÔÕõ"6‚#©éT3³ìj7PM¨O{ŠxyÌ÷æ—3Ø¼lÏëÕ’ãñßÀuv7/JŸYÄsÚ¶e2;ßrê:<Ï£ª†¨Œ`#ÁF0‚Œ`#%ÁF0‚¹˜$ÍÈ‹²×yQ’¤QPÕM¯[ªº!
Föğñı×Ë[wO]×+Ğ`x?ìŞ^X¯–N
@’f ø³) Ÿ_? ,â¹ÓŸ…Á5Œe@.2Ë`,r‘X   ÿÿ õ­A¦ñœ©O    IEND®B`‚ ‰PNG

   IHDR   F      ¶ü9Ö   	pHYs    Òİ~ü    cHRM  z%  €ƒ  ùÿ  €è  u1  ê\  :—  nõ=C    IDATxÚìØ!‚@†áOÌÿà 6‹A=ˆÍf"=ÆY(4ÀŞa3 9cĞŠxß¶i¿yfÓîªúµ<w…0©(JmİûŞ¦ít»^t>cÔ!Ï7ß2§$3S?ŒÚ‹¾0À 0À 0À CÀ 0À ã¹ìóÂäfØœ’˜|„ÿÊÌ|¼˜¦íÜ ôÃèbÇ
  ÿÿ ²É®DœuÃ    IEND®B`‚      ‰PNG

   IHDR   F      Z¯»»   	pHYs    Òİ~ü    cHRM  z%  €ƒ  ùÿ  €è  u1  ê\  :—  nõ=C  şIDATxÚì˜ÏKQ…¿yï.4¡"ŠÊ(¨SWş"*íYZ(”B¥iwR²h­¡R‚‹BÉ"B’yïÙE¬˜¶¸KæZæì³˜Ã¹ß=o˜¨R=¹áõ“R²³7rŞX[9·[Í±½Û9€ˆ °P^y.÷	!ptübìxï9ıú…ß>cŒù+ v«‰÷ôÙîØ<dY@Ç\]^Òºú‰µö. ¨R=¹iÔkd™ãèø9“ÖëW/‰c!ÙÙccm™v«‰s4İ¸—³³SD„…òÒ˜û‡d·xMRû‡¼{ûf„¦­íÂÄ½lm§œ¯W©Q¯‘$›whå¡$Ù¤Q¯ñdÆP*•	Áçæ¥T*Ón5‡Ä¬¬®3äÌÊê: fçæñ>äæevnN§8çèv¯™ÊÍL¿?À9‡s^¯GÇ¹yÉ²ç""kré—ß2Ö "ˆÖZBÈk-"‚¡Ğ?% n_¡ŞÀë	†(Ò3ªH1Æè	&R2$°ÆÁüy!5û 1b­CFÓ*‰Õ–¾#ŠˆQÒwÅ*å[¬ÒºJšÊ×jº•Šyc­RTtÌcøò§ô£dH·«+"FG0Eù>DLdE#Må«æ¢6b>U?¨1ôñ}%wOù5 U(˜vQ=9t    IEND®B`‚‰PNG

   IHDR   F      ¶ü9Ö   	pHYs    Òİ~ü    cHRM  z%  €ƒ  ùÿ  €è  u1  ê\  :—  nõ=C  YIDATxÚì×=KÃ@ ‡ñ'—´~)¥»PÔE’|'G¿O†@7—Bql;K)š6}q)v±[î?ô C²ÜÃ/wGâ]^]/OZ-\v§ÃÅùÙ÷ó–Ú.àôøHF¥åùõ­€™Íæ¨•0™æ20*- ›Le`TZ,ÀO¦£ÒR¬!˜L
f’m%¡3fšëÀ¨´X€ñøKF¡e¯V+`<Ï“Qi± ¾od`TZ
ãëÀˆ´X ku`TZ
_F e6_laş…ñ…`4ZòíŠÙxø.KgÆxk‡¯B‹	Âˆ8I1ÆsvÅIJF4uÃ‘Ó–ÁpD³Qgõ5Õ~zqò†\Í»qå aD¿×%NÒJ'“”~¯KF«gåªG•¶”s6õâ×äşáqmCßİŞTóàğ`íşıã³²–¤¿ !`A    IEND®B`‚     ‰PNG

   IHDR   F      ¶ü9Ö   	pHYs    Òİ~ü    cHRM  z%  €ƒ  ùÿ  €è  u1  ê\  :—  nõ=C  ~IDATxÚÌ™¿JÃP‡ç&ƒ
*J:ôJ©£ Ÿ@]|'GHpÌ”ÒN…ŠP(4ISâ`soZƒ"=¿³Â=_¾sîŸ$òøæ ˆaá¼ßg@ÁÎŞ.ü³Ó„aˆë›[u1,,Ï/¯ğ‹‹,[‚%X¬˜d± ÃÀâÄ$Db"1qÌ#†ÅŠùLR1,n*Å<bXœ˜”HLJ$f<#8Ş H#_.Í ªri³91"@1n£pC–Ê\,VŒ1²Zd{-[•‹ÅŠñŒÄ¬nø{ò†ı[•‹Å‰ñ=cj÷¤4}­ÈÅÀbÅø1ò/ÖxG `qbÊUÒŞ*	XJb|ˆ°ˆÑg)M%²Í-à×©¤ÏbËâyzÚüş¢ÉÒnëb´*”eKŒF..¯ ÍÒn˜Îæèu;P_T&oïÓ·è”kŒFC Xë­˜Îæ €^·óİµw÷j	6…¤ñ‡š˜BH_ ‘Äsşu³˜    IEND®B`‚‰PNG

   IHDR         ©¬w&   	pHYs  Ã  ÃÇo¨d   GIDATÓc`  
Êêş”Õıg````b œ½pó?#±
(Èn$ÚÍèVãt3L¡±:#ùnÆçFœnÆæF¬nÆåFt> ³GË‡gŸ    IEND®B`‚   ‰PNG

   IHDR         ([{õ   	pHYs    Òİ~ü   IDAT×c˜1cÆÃ‡™– dÓ’«@±ó    IEND®B`‚ ‰PNG

   IHDR          ôK“ò   	pHYs  Ã  ÃÇo¨d  OIDATHÇUMkdE=§ª^w“ÌFtèìgaPaT]èm‚ËÙ¸rãÏğ'¸$BC˜•$
Â(ãbâ&˜lAtÆi&W÷ÃE½zı:A0E÷½uêÔ9·î# œœœ|Šÿ9vww?ãñññ'[[[ïmooÜàôôô«óóóÇÉİßšN§m @¡O"¹¶Éİ Ö­ÓéôàìììEÀ’€µ„@ö›†£ÆkŒdH$é¨Y·qÅàß˜¸;ÜW3óaÂ ä«ªUµŠ¬f=úŠÍpò–.•‰Ùê~k'Şø	w_Ëqw¨ª&ñ,Š‹+4)¢I£¦¬1„~“»CÍE‘EÑfEØ$TÕ’»ëPz{¡®Å¬|TUSÎÙVŠ—D3‡ÒàN	²ügƒï€E$'U•ºÑÌ¡j+6·\1/9õĞ¶m“uÿ"$Àœ}á+÷ÜËîè…]íª:ˆBÇÄ†Öš£f«rÎ‹tqqñë«—Ï¿xãµ×?
$B HvÎÛk}¬×“£½^>¹¼¼üî¾uxxøp2™`4éd2ñ¦i¬iK)yÁËÈy‘FUCÎ9ííí}HÏçó’û"‚Åbq‡ò÷G$s>ŸLrç÷gwí'OŸ|äîÉıû;f<_ ÅˆC¯K]«s}˜ÁÌqçÁìÙÓ‘ àº\-3šÆCXºùvD€¨"ÅRÏ‰$–mÆ²ÍÈR)E„@Ş`Ò±QˆšA²0isyT¼O®m²¯[ÅT¢†6ka  ˜#°$¡£c€©ƒ(o¥–»u3Ë DDK!Õ»wEµT­wLúXÕ§‚Ä_¿ÂâêM*îÄ°îĞÚu¬ˆ«f7	‰D"©1GÊŒhšˆ1¬µDUƒ`VPû¸&3ÓÉ¸Aí;[Š1†Ûî¤îŠ$‚“qƒåKÓD2oNFQ¤¤İì§µ1eQÄ°9ášÌ	€lnŒÑv5C@J+]†_DQƒ¨"H1`scŒ?I$ó½1–×q j QµªºQ„@¤XJÿŞÆ$s"ùÍoÏ~–7ß~÷á]à/?ığ9Éo	 GGG’üà® îşİl6ûò‚*Æ¤Ù)    IEND®B`‚   ‰PNG

   IHDR          ôK“ò   	pHYs  Ã  ÃÇo¨d  OIDATHÇUMkdE=§ª^w“ÌFtèìgaPaT]èm‚ËÙ¸rãÏğ'¸$BC˜•$
Â(ãbâ&˜lAtÆi&W÷ÃE½zı:A0E÷½uêÔ9·î# œœœ|Šÿ9vww?ãñññ'[[[ïmooÜàôôô«óóóÇÉİßšN§m @¡O"¹¶Éİ Ö­ÓéôàìììEÀ’€µ„@ö›†£ÆkŒdH$é¨Y·qÅàß˜¸;ÜW3óaÂ ä«ªUµŠ¬f=úŠÍpò–.•‰Ùê~k'Şø	w_Ëqw¨ª&ñ,Š‹+4)¢I£¦¬1„~“»CÍE‘EÑfEØ$TÕ’»ëPz{¡®Å¬|TUSÎÙVŠ—D3‡ÒàN	²ügƒï€E$'U•ºÑÌ¡j+6·\1/9õĞ¶m“uÿ"$Àœ}á+÷ÜËîè…]íª:ˆBÇÄ†Öš£f«rÎ‹tqqñë«—Ï¿xãµ×?
$B HvÎÛk}¬×“£½^>¹¼¼üî¾uxxøp2™`4éd2ñ¦i¬iK)yÁËÈy‘FUCÎ9ííí}HÏçó’û"‚Åbq‡ò÷G$s>ŸLrç÷gwí'OŸ|äîÉıû;f<_ ÅˆC¯K]«s}˜ÁÌqçÁìÙÓ‘ àº\-3šÆCXºùvD€¨"ÅRÏ‰$–mÆ²ÍÈn described in this section](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/package/ShengBattery.cpp)
- `host`: [PASS battery manager: 4074 checks](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/scripts/check-battery-host.py)
  Command: <code>python3 scripts/check-battery-host.py</code>. Revision: `8719a19294bc79eed72366a19070acfd8e131737`.
- `device`: [PPS adapter: 8.72 V at 1.3 A in, battery +1.99 A, 1 to 3 percent in 3 minutes. Mac: PD 5 V at 1.1 A in \(1.2 A limit\), battery +0.25 to +0.4 A on the desktop, 20 to 21 percent. Temperature 31.4 to 32.9 C; full 9353 mAh, design 9800 mAh, 172 cycles.](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/scripts/read-sheng-log.py)
  Command: <code>fastboot boot boot.img; python3 scripts/read-sheng-log.py --wait 240</code>. Revision: `8f5d921d7a3b71a20a97f551cad546dc8e2f3700`.
- `device`: [CPU: domain 1 between 499 and 2803 MHz, domain 2 between 595 and 2956 MHz, about 1.2 GHz and 620 MHz mean when idle. GPU: every vote accepted, 61 percent of the time at 680 MHz at 7 percent mean busy.](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/scripts/read-sheng-log.py)
  Command: <code>fastboot boot boot.img (sheng-cpufreq=4 sheng-gpu-dcvs=1); python3 scripts/read-sheng-log.py --wait 240</code>. Revision: `a338c71a6f83809c84686b4996478f1c4cd3f3ab`.
- `source`: [The GPU hard interrupt schedules CP preemption completion on a high-priority thread call that can take the submission mutex.](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/package/GpuPowerProbe.cpp)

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
- restore-root-tables.py reconstructs OS.vroot and SystemOS.vroot from the root windows, verifies image and block-table digests against the pinned signed headers, then the second userdata build embeds both objects. Synthetic local checks cover exact reconstruction and rejection of changed bytes. This fork has not yet been verified on the tablet.
- fix-mesa-patch-headers.py inserts missing new file mode 100644 metadata without changing patch hunks. All 17 Mesa patches were applied to commit 85fda3b36405bcaea8bffc64aa4f2651dc90770d and the upstream reverse validator reconstructed the exact pinned source bytes. This is host source validation, not tablet boot evidence.

### å®Œæˆæ¡ä»¶

- Kernel and prelink succeed, payload contains all declared inputs, and the boot image matches the bootloader format and size limit.

### å½“å‰èŒƒå›´

- Device logging confirms the reference/import repair passed corecrypto initialization and reached the native legacy-display constructor. The next failure exposed unrelocated absolute adapter branches. Hardware verifies the branch repair and vnode descriptor repair through OS/SystemCryptex mounting. The final collection still reports two unresolved data references and 24 trap references; later boot validation must be recorded separately.
- Image output depends on the selected ABI audits, firmware and volume policy inputs.

### ä¸‹ä¸€æ­¥

- Attach artifact paths and exact source revisions to the next image build record.

### è¯æ®

- `source`: [Implementation and configuration described in this section](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/patches/xnu/series)
- `source`: [The 27 archive recipe explicitly selects --lto for the fileset reference. The common builder invalidates stale references and handles LTO link objects; XnuPrelink records the recovered 24A446 ABI identities.](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/board.toml)
- `source`: [Historical working-tree observation: sheng b714917c, iPadOS 27.0.1 24A446, boot-prelink-fixed.img: instruction fetch abort at 0xfffffff00dbb4c74 with LR 0xfffffff00b5a3340 in native\_legacy\_display\_allocate. Corecrypto and SourceStorage initialization had completed.](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/reports/ipados27-startup-repair-2026-11-02.md)
- `source`: [Historical working-tree observation: 62 prelink regressions pass. The packed kernel has 266 fixed original-function branches \(205 mobile graphics, 51 HID, eight IOSurface, two GPU\), preserved absolute GOT values and no additional native external branch instructions. This is host evidence, not a desktop boot result.](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/reports/ipados27-startup-repair-2026-11-02.md)
- `source`: [Historical working-tree observation: sheng b714917c, 24A446: NativeLegacyDisplay and NativeHidInput initialized, APFS mounted the root OS and SystemCryptex, then load\_init\_program stopped with offline scratch Data mount failed: 2. The payload lacked initrd and PackedRAMDisk.](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/reports/ipados27-startup-repair-2026-11-02.md)
- `source`: [Historical working-tree observation: Recovered runtime inputs match boot-framepath.img: seed 1bde7901df3acd0e8a14cd89928bedc12c07ef2128c6bce18ffccf3611a666a3 equals the existing data-seed-215g-skipca/data.dbr. The payload includes the original owner trust cache and GPU addon, required ADT placeholders and 870-byte normal arguments without autoreset or data-reset. Checks cover 266 branches, five absolute data symbols and 189 vnode descriptor pointer sites. Local inputs are stored in the ignored UniXNU unixnu.local.toml.](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/reports/ipados27-startup-repair-2026-11-02.md)
- `source`: [Historical working-tree observation: The repaired v4 kernel and restored runtime inputs ran to the 120-second auto-reset deadline: log state 2, 61 rounds, zero write errors and no panic. SpringBoard PID 30, backboardd PID 61 and wifid PID 49 are present. The diagnostic image differs from the normal payload only by sheng-autoreset=120. Visual presentation was not verified. Two unresolved data imports and 24 trap references remain outside this boot qualification.](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/reports/ipados27-startup-repair-2026-11-02.md)
- `source`: [The iPadOS 27 payload runtime prepares IPSW trust modules, source-built GPU/audio addons and explicit first-install Data before kernel compilation. Existing installations reuse the original seed; its content hash and UUID are recorded. The normal board arguments now include the validated persistence, GPU, display and log switches without relying on unixnu.local.toml.](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/board.toml)
- `source`: [The package workflow selects the repair UniXNU revision, restores or imports the original Data seed, and preserves a seed backup. Cache loss fails unless first-install generation is explicitly selected. Rebuilding the full reference exposed lost order matches for IOCircularDataQueueCopyLatest and get\_aiotask; the fixture now fixes both identities and the profile rejects new unresolved references.](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/.github/workflows/package.yml)
- `source`: [The iPadOS 27 payload sets two environment variables for iconservicesagent in the launchd service cache.](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/board.toml)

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
- Cache-loader capture uses the log writer's relative boot time and requires sheng-cache-log=1. On a 24A446 launchd cache failure this flag also records the parser input length, head, trailer and complete FNV-1a hash through bounded copyin reads. Bluetooth allocation failures emit one cached selection row without rescanning MMIO.

### å®Œæˆæ¡ä»¶

- Each claimed milestone has a reproducible command, a matching source/image revision and an accessible result.

### å½“å‰èŒƒå›´

- Source references in this record describe implemented behavior. Host and device status require their respective evidence entries.

### ä¸‹ä¸€æ­¥

- Add captured host or device evidence when repeating a checkpoint on a known image.

### è¯æ®

- `source`: [Implementation and configuration described in this section](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/scripts/read-sheng-log.py)
- `source`: [CLI1 header flag 1 identifies exact user-mode samples with the interrupting CPU ID in the wait field. The target CPU records its own timestamp, PC, LR and FP. CPF1 records the policy vote and EPSS domain state per governor window.](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/package/BootUiTraceProbe.c)
- `host`: [The shared sampler retains the three expected return addresses for a blocked thread. The regression covers the TH\_WAIT \| TH\_RUN transition observed in boot 6ba5a54e, terminating threads, missing or out-of-stack saved state and a wrapping frame address.](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/scripts/check-boot-ui-trace.py)
  Command: <code>python3 scripts/check-boot-ui-trace.py</code>. Revision: `571fcc972a4ea3e8c402183ba98a0a8f67a4750a`.
- `source`: [With cs-profile=1, exact cross-calls target the SpringBoard main thread. The trace includes Mach wait durations and destinations, per-core PMU availability, EL0 instructions and cycles, and sampler time.](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/scripts/sheng-springboard-profile.py)

## arm64e-os {#arm64e-os}

`planned`

### ç¡¬ä»¶ä¸ä¾èµ–

- iPadOS 26.5.2 build 23F84 IPSW for iPad17,1 to iPad17,4; target identity iPad17,3 J820AP.
- Public XNU source xnu-12377.121.6; arm64e profile requirements in https://unixnu.com/porting/arm64e.

### é…ç½®

- board.os\_profile = ipados-26.5.2-23F84 with \[os\] arch = "arm64e"; kernel defconfig sheng\_ipados26\_defconfig selects the full sheng component set; the xnu-12377 patch series is split into arch, SoC, OS and device layers.
- Payload kernel arguments: -v serial=3 debug=0x14e kt\_fixed\_zones=120 -no\_slto\_panic; no install menu.
- The arm64e build uses the BCM2837 machine config restored for xnu-12377, the non-SPTM pmap and no Apple CPU counters.

### æ“ä½œæ­¥éª¤

- Check FEAT\_PAuth, EL1 key register writes and PAC instruction behavior on all eight CPUs.
- Build the arm64e kernel from xnu-12377.121.6 with the ported 4 KiB patches, then prelink the 23F84 kexts.
- Follow the bring-up order: arm\_init, bsd\_init, root mount, launchd, SpringBoard.

### å¼€å‘ç»éªŒ

- The matched 24A446 failure frame publishes a bounded 4 MiB copyin snapshot through a weak board callback before process teardown.
- The 24A446 cache failure diagnostic uses the selected launchd frame layout and bounded copyin reads to record parser input under sheng-cache-log=1.
- The 23F84 kernelcache is xnu-12377.122.8; xnu-12377.121.6 is the closest public source.
- SM8550 CPUs implement FEAT\_PAuth; signatures are created on the device, so the PAC algorithm need not match Apple's.
- Public XNU programs PAC keys only for VMAPPLE through HVC; the arm64e profile provides native key programming.
- The 23F84 dyld cache is arm64e and contains SME code; SM8550 has no SME.
- The arm64e xnu-12377.121.6 kernel compiles and links as MH\_EXECUTE with chained fixups.
- The 23F84 kernelcache is an MH\_FILESET with stripped symbol tables; kext code branches directly into the kernel, so the prelink step for iPadOS 17 does not apply.
- The bringup patch includes sys/proc.h at its exception record: the RELEASE-config fileset reference build compiles the same tree without the DEVELOPMENT block that carried proc\_pid's declaration.
- The shared xnu-12377 device series carries latency, fault-detail and signal-exit hooks backed by BootLatencyTrace.c. The capture is enabled by diagnostic export; qualification of another OS profile requires its own build and device evidence.
- The iPadOS 27 kernel keeps the board user-fault and exit hooks and adds the shared-region unnest hook; the IPC send/receive, user-client call and contiguous-allocation hooks are no longer patched in.
- The selected device series supplies the launchd cache/executable overlays and the bounded 540-byte IEEE80211 association event transport for 24A446.
- The 24A446 Bluetooth runtime patch compiles with the target kern\_exec command. The signed native daemon retains its identifier and all original entitlements; the platform service carries typed properties for native transport selection.

### å®Œæˆæ¡ä»¶

- The arm64e kernel reaches launchd on sheng from the 23F84 root volume, then SpringBoard.

### å½“å‰èŒƒå›´

- Facts: only the boot core has a recorded PAC check; the other seven cores are unmeasured.
- Facts: no fileset prelink output exists yet, so the kernel has not booted.
- Facts: the storage, AES, HID, platform power, Adreno and GOP binding archives use original kext addresses recorded from the iPadOS 17 kernelcache; the iPadOS 26 kernelcache has no symbols for them.
- Guess: the SME functions are selected at run time from hw.optional and commpage features; this is unconfirmed.

### ä¸‹ä¸€æ­¥

- Produce a fileset kernel collection from the native kernel and the selected 23F84 kexts.
- Read ID\_AA64ISAR1\_EL1 and ID\_AA64ISAR2\_EL1 on all eight CPUs and run a PACIA and AUTIA round trip on each.

### è¯æ®

- `host`: [IPSW SHA-256 f7f55fa36097a0c8f8784eefcd9eabfce3a1c55ecd470f6885f4862a9446f9c3; kernel Darwin 25.5.0, xnu-12377.122.8\~1/RELEASE\_ARM64\_T8142; 317 kexts.](https://updates.cdn-apple.com/2026SpringFCS/fullrestores/140-25976/000BB0A6-045B-47FF-AE4E-D8BF722E24FD/iPad17%2C1%2CiPad17%2C2%2CiPad17%2C3%2CiPad17%2C4_26.5.2_23F84_Restore.ipsw)
  Command: <code>shasum -a 256 &lt;ipsw&gt;; ipsw extract --kernel &lt;ipsw&gt;; ipsw kernel version &lt;kernelcache&gt;</code>. Revision: `759eb61b6b8d475de5b3d1b39e1de1f5294e8d9a`.
- `host`: [dyld cache iOS 26.5, 4261 images, 83 subcaches; 1208 SMSTART SM and 1287 SMSTART ZA in 11 subcaches. Sampled functions with names include \_sme\_sgemm, \_sme\_strsm and \*\_SME2.](https://updates.cdn-apple.com/2026SpringFCS/fullrestores/140-25976/000BB0A6-045B-47FF-AE4E-D8BF722E24FD/iPad17%2C1%2CiPad17%2C2%2CiPad17%2C3%2CiPad17%2C4_26.5.2_23F84_Restore.ipsw)
  Command: <code>ipsw extract --dyld -a arm64e &lt;ipsw&gt;; scan 4-byte aligned words for SMSTART SM (0xd503437f) and SMSTART ZA (0xd503457f)</code>. Revision: `759eb61b6b8d475de5b3d1b39e1de1f5294e8d9a`.
- `host`: [27 patches on xnu-12377.121.6; mach.development.bcm2837 links, 19789128 bytes, arm64e MH\_EXECUTE with LC\_DYLD\_CHAINED\_FIXUPS \(pointer format 7\). The prelink step stops: the input is MH\_FILESET.](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/configs/sheng_ipados26_defconfig)
  Command: <code>./unixnu defconfig sheng_ipados26_defconfig -D ../UniXNU-sheng; ./unixnu kernel -D ../UniXNU-sheng</code>. Revision: `4ed86f68213ed7dc83726987c2d3a78b7c16114a`.
- `host`: [298 entries, base 0xfffffe0007004000, 585131 fixups in pointer format 8, 0 symbols in every entry. For the 31 prelink roots \(30 with code, 7 kernel resources\): 1864 kernel targets, 47807 pointer sites, 42027 branch sites.](https://updates.cdn-apple.com/2026SpringFCS/fullrestores/140-25976/000BB0A6-045B-47FF-AE4E-D8BF722E24FD/iPad17%2C1%2CiPad17%2C2%2CiPad17%2C3%2CiPad17%2C4_26.5.2_23F84_Restore.ipsw)
  Command: <code>parse LC_FILESET_ENTRY, LC_DYLD_CHAINED_FIXUPS and kext __TEXT_EXEC branches of the decompressed kernelcache</code>. Revision: `4ed86f68213ed7dc83726987c2d3a78b7c16114a`.
- `source`: [The XNU patch records Mach receive waits for the selected thread and handles trapped PMU reads during profiling.](https://github.com/Enlixk/UniXNU-sheng/blob/0f666a0eb0cccbadbf09cf704d4f5720423edd96/patches/xnu-12377/sheng-main-thread-profile.patch)

</div>
