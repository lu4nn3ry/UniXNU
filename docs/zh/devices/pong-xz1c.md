# Nothing Phone \(2\): UniXNU UEFI bring-up \(xz1c\)

[xz1c/UniXNU-pong](https://github.com/xz1c/UniXNU-pong)

<div v-pre>

Nothing Phone \(2\), iPadOS18 Darwin24 local format2 migration and board adaptation

æºè®°å½•: [porting.toml](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/porting.toml), `e0ee6df109b4b5dc706cac660d4f8210dc911dac`.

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
| [ç½‘ç»œ](#network) | `implemented` |
| [éŸ³é¢‘](#audio) | `implemented` |
| [ç”µæº](#power) | `implemented` |
| [é•œåƒç»„è£…](#packaging) | `implemented` |
| [è¯Šæ–­](#diagnostics) | `implemented` |
| [mobilegestalt-device-information](#mobilegestalt-device-information) | `implemented` |
| [native-category-volume](#native-category-volume) | `implemented` |
| [native-ringtone-display-wake](#native-ringtone-display-wake) | `implemented` |
| [main-gpu-metal-ringer149](#main-gpu-metal-ringer149) | `implemented` |
| [adreno-ringer-freeze150](#adreno-ringer-freeze150) | `implemented` |
| [control-center-native-ringtone151](#control-center-native-ringtone151) | `implemented` |
| [upstream-metal-keyboard152](#upstream-metal-keyboard152) | `implemented` |
| [gpu-guide-memory-bgra153](#gpu-guide-memory-bgra153) | `implemented` |
| [gpu-real-execution-hotpath155](#gpu-real-execution-hotpath155) | `implemented` |
| [metal-interface-ui-stalls156](#metal-interface-ui-stalls156) | `implemented` |
| [gpu-priority-timing160](#gpu-priority-timing160) | `implemented` |
| [audio-wake-active-acquire162](#audio-wake-active-acquire162) | `implemented` |
| [audio-prepare-command-stages163](#audio-prepare-command-stages163) | `implemented` |
| [lock-sound-admission164](#lock-sound-admission164) | `implemented` |
| [scheduling-metal-audio-clock165](#scheduling-metal-audio-clock165) | `implemented` |
| [submit-retirement-publication166](#submit-retirement-publication166) | `implemented` |
| [frame-ownership-pac167](#frame-ownership-pac167) | `implemented` |
| [local-runtime-integration](#local-runtime-integration) | `implemented` |
| [cumulative-runtime-pr167](#cumulative-runtime-pr167) | `implemented` |

## é…ç½® {#configuration}

`implemented`

ç»„ä»¶: `PongPlatform24`.

### ç¡¬ä»¶ä¸ä¾èµ–

- Pong live Android DTã€NothingOSS SM8475æºç ä¸åŒ¹é…22H374 restore

### é…ç½®

- board.tomlã€pong\_ipados18\_defconfig ä¸å¯¹åº”æ¿çº§é…ç½®

### æ“ä½œæ­¥éª¤

- é€‰æ‹© ARM64ã€SM8475ã€22H374 å’Œ Pong å››å±‚é…ç½®ï¼Œæ•°ç»„å®Œæ•´åˆ—å‡ºã€‚

### å¼€å‘ç»éªŒ

- æ ¼å¼2åŸç”Ÿæ„å»ºä¾èµ–å·²è¡¥é½å…¬å¼€å›ºå®šæ¥æºã€local.tomlè·¯å¾„å’Œé…ç½®å‰ç½®æ¡ä»¶ï¼›æœ¬è½®ä¸ºæœªå‘å¸ƒçš„æœ¬åœ°æºç å®¡è®¡ã€‚
- drivers/ ä¸‹ 12 ä¸ªæ¿çº§é©±åŠ¨å·²æ‹†åˆ° Chengdong-Yu/pong-\* ç‹¬ç«‹ä»“åº“å¹¶ä»¥ submodule å¼•ç”¨ï¼Œè·¯å¾„åä¸å˜ï¼›AdrenoMetal ä» pin ä¸Šæ¸¸ c6d29caã€‚

### å®Œæˆæ¡ä»¶

- åœ¨è®¾å¤‡ä¸Šè§‚å¯Ÿè¯¥æ¥å£çš„å®é™…å·¥ä½œç»“æœå¹¶ä¿å­˜å¯¹åº”æ—¥å¿—

### å½“å‰èŒƒå›´

- SM8475å…¬å…±å±‚ä¸Pongèšåˆæºç åˆ†ç›®å½•å›ºå®šï¼›å¹³å°ç»„ä»¶è¿›ä¸€æ­¥æ‹†åˆ†å¾…å®Œæˆã€‚

### ä¸‹ä¸€æ­¥

- è¯»å–æœ¬è½®å¯åŠ¨æ—¥å¿—å¹¶ç»§ç»­å®Œæˆæ¿çº§æ¥å£

### è¯æ®

- `source`: [drivers/ converted to 12 Chengdong-Yu/pong-\* submodules with original path names; README driver table lists hardware per repository; package.yml already uses submodules: recursive.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/README.md)
- `source`: [Explicit CDC REC/Fastboot commands and a physical DWC3 Mux bridge to native lockdownd implemented; root-only queues and real iOS pairing retained. Pong MI2S playback hardware endpoint direction/container adapted. Automatic restart remains off; device results pending.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services136-usb-mux-manual-reset-audio.md)
- `source`: [services129: UniXNU core fast-forward 066c8d8 -&gt; f0721e9; upstream delta contains device records only. Existing core overrides and user scripts preserved. Matching Darwin24 kernel compiled; hardware effects pending.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services129-prm-usb-dma.md)
- `source`: [é…ç½®ã€è·å–å…¥å£å’Œå®é™…ç¼–è¯‘å™¨è·¯å¾„å·²å¯¹é½ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services74-source-audit.md)
- `source`: [UniXNUåŒæ­¥è‡³40d21ccï¼Œæ„å»ºè®°å½•ä¿å­˜çœŸå®ä¸Šæ¸¸HEADä¸æœ¬åœ°ä¿®æ”¹çŠ¶æ€ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services76-upstream-audit.md)

## å›ºä»¶ä¸å¯åŠ¨ {#firmware}

`implemented`

ç»„ä»¶: `PongPlatform24`.

### ç¡¬ä»¶ä¸ä¾èµ–

- Pong live Android DTã€NothingOSS SM8475æºç ä¸åŒ¹é…22H374 restore

### é…ç½®

- board.tomlã€pong\_ipados18\_defconfig ä¸å¯¹åº”æ¿çº§é…ç½®

### æ“ä½œæ­¥éª¤

- å¤ç”¨ Pong UEFIï¼ŒDarwinBoot24 æ¥ç®¡çœŸå®å¯åˆ†é…åŒºé—´å¹¶ä½¿ç”¨ PSCIã€‚

### å¼€å‘ç»éªŒ

- ç°æœ‰è®¾å¤‡å¯è¿›å…¥æ¡Œé¢ï¼Œç‰©ç†å†…å­˜ä¸å¯åˆ†é…å†…å­˜åˆ†åˆ«è®°å½•ã€‚
- drivers/DarwinBoot24 æ”¹ä¸º Chengdong-Yu/pong-darwin-boot24 submoduleï¼Œè·¯å¾„ä¸æ„å»ºè„šæœ¬ä¸å˜ã€‚

### å®Œæˆæ¡ä»¶

- åœ¨è®¾å¤‡ä¸Šè§‚å¯Ÿè¯¥æ¥å£çš„å®é™…å·¥ä½œç»“æœå¹¶ä¿å­˜å¯¹åº”æ—¥å¿—

### å½“å‰èŒƒå›´

- å›ºä»¶è¾“å…¥ä¸UEFIæºç åœ¨ç‹¬ç«‹ä»“åº“ã€‚

### ä¸‹ä¸€æ­¥

- è¯»å–æœ¬è½®å¯åŠ¨æ—¥å¿—å¹¶ç»§ç»­å®Œæˆæ¿çº§æ¥å£

### è¯æ®

- `source`: [ç°æœ‰è®¾å¤‡å¯è¿›å…¥æ¡Œé¢ï¼Œç‰©ç†å†…å­˜ä¸å¯åˆ†é…å†…å­˜åˆ†åˆ«è®°å½•ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/format2/README.zh.md)

## CPU ä¸ä¸­æ–­ {#cpu}

`implemented`

ç»„ä»¶: `PongPlatform24`.

### ç¡¬ä»¶ä¸ä¾èµ–

- Pong live Android DTã€NothingOSS SM8475æºç ä¸åŒ¹é…22H374 restore

### é…ç½®

- board.tomlã€pong\_ipados18\_defconfig ä¸å¯¹åº”æ¿çº§é…ç½®

### æ“ä½œæ­¥éª¤

- ä½¿ç”¨ 0x000..0x700 affinityã€GICv3 å’Œ 19.2 MHz timerã€‚

### å¼€å‘ç»éªŒ

- services90åŸºäºservices89å…«æ ¸first bootå®Œæˆè®°å½•ï¼Œæ–°å¢éRT/éç»‘å®šçº¿ç¨‹çš„ç©ºé—²æ ¸å¿ƒæ’åºX2â†’A710â†’A510ï¼›ä¿ç•™å…¨éƒ¨nativeæ¨èæ ¸å¿ƒã€RTå’Œç»‘å®šè§„åˆ™ï¼Œç¼–è¯‘é€šè¿‡ï¼Œå®æœºæ€§èƒ½å¾…ç¡®è®¤ã€‚
- services81å®é™…å¯åŠ¨8æ ¸ï¼ŒEPSSæœ€é«˜éboostè¯·æ±‚ä¸ºCPU0-3 1804800kHzã€CPU4-6 2496000kHzã€CPU7 2995200kHzï¼›æ€§èƒ½é—®é¢˜ä¸èƒ½ç®€å•å½’å› äºæ²¡æœ‰å¼€å¯å¤šæ ¸ã€‚
- drivers/ArmCpuã€drivers/ArmDTPlatform æ”¹ä¸º Chengdong-Yu/pong-arm-cpuã€pong-arm-dt-platform submoduleã€‚

### å®Œæˆæ¡ä»¶

- åœ¨è®¾å¤‡ä¸Šè§‚å¯Ÿè¯¥æ¥å£çš„å®é™…å·¥ä½œç»“æœå¹¶ä¿å­˜å¯¹åº”æ—¥å¿—

### å½“å‰èŒƒå›´

- è¯·æ±‚é¢‘ç‡å¹¶éæŒç»­æœ‰æ•ˆé¢‘ç‡æµ‹é‡ï¼›æœªè¿è¡Œæ€§èƒ½åŸºå‡†ã€‚

### ä¸‹ä¸€æ­¥

- è¯»å–æœ¬è½®å¯åŠ¨æ—¥å¿—å¹¶ç»§ç»­å®Œæˆæ¿çº§æ¥å£

### è¯æ®

- `source`: [ä¾æ®services98é˜»å¡æ ˆæ‹†å¼€ç½‘ç»œå¼€å¯ä¸SCé…ç½®ï¼›åŸç”ŸVADå®é™…ç«¯å£è·¯ç”±ã€GLINK48é¡¹ã€SCMå…±äº«é”ã€GPU512MiBæ± åŠé”å¤–fenceç­‰å¾…å·²ç¼–è¯‘ã€‚ç”¨æˆ·æˆæƒé‡å»ºDataï¼›è®¾å¤‡ç»“æœå¾…è§‚å¯Ÿã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services99-speaker-network-data.md)
- `source`: [CPU 4/3/1 æ‹“æ‰‘ä¿æŒ SM8475ï¼›å—ç®¡å†…å­˜æ²¿ç”¨å·²å¯åŠ¨å®ç°ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/format2/README.zh.md)
- `source`: [å›ºå®šé«˜é¢‘è¯·æ±‚å·²ç¼–è¯‘ï¼›å®é™…é¢‘ç‡ä¸æŒç»­è´Ÿè½½æœªå®æœºç¡®è®¤ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services75-performance.md)
- `source`: [åŸºäºservices81æ—¥å¿—çš„æ¿çº§ä¸è¿è¡Œæ—¶å®é™…ä¿®è¡¥å·²å®Œæ•´ç¼–è¯‘ï¼›è®¾å¤‡æ•ˆæœå¾…ç¡®è®¤ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services82-runtime-performance.md)

## å†…å­˜ä¸ DMA {#memory}

`implemented`

ç»„ä»¶: `PongPlatform24`.

### ç¡¬ä»¶ä¸ä¾èµ–

- Pong live Android DTã€NothingOSS SM8475æºç ä¸åŒ¹é…22H374 restore

### é…ç½®

- board.tomlã€pong\_ipados18\_defconfig ä¸å¯¹åº”æ¿çº§é…ç½®

### æ“ä½œæ­¥éª¤

- ä»å®é™…ä¸è¿ç»­ DRAM å’Œä¿ç•™åŒºæ¥ç®¡å·²å–å¾—æ‰€æœ‰æƒçš„ RAMã€‚

### å¼€å‘ç»éªŒ

- ç‰©ç†å®¹é‡12GiBï¼›æ­¤å‰å—ç®¡å®¹é‡9728MiBï¼Œä¸èƒ½å°†ç‰©ç†ç©ºæ´åˆ†é…ç»™VMã€‚
- drivers/PongAdreno/ArmSmmu4K éš PongAdreno è¿åˆ° Chengdong-Yu/pong-adreno submoduleã€‚

### å®Œæˆæ¡ä»¶

- åœ¨è®¾å¤‡ä¸Šè§‚å¯Ÿè¯¥æ¥å£çš„å®é™…å·¥ä½œç»“æœå¹¶ä¿å­˜å¯¹åº”æ—¥å¿—

### å½“å‰èŒƒå›´

- å°šæœªæ¥é€šå…¨éƒ¨ç‰©ç†å†…å­˜ã€‚

### ä¸‹ä¸€æ­¥

- è¯»å–æœ¬è½®å¯åŠ¨æ—¥å¿—å¹¶ç»§ç»­å®Œæˆæ¿çº§æ¥å£

### è¯æ®

- `source`: [ä¾æ®services98é˜»å¡æ ˆæ‹†å¼€ç½‘ç»œå¼€å¯ä¸SCé…ç½®ï¼›åŸç”ŸVADå®é™…ç«¯å£è·¯ç”±ã€GLINK48é¡¹ã€SCMå…±äº«é”ã€GPU512MiBæ± åŠé”å¤–fenceç­‰å¾…å·²ç¼–è¯‘ã€‚ç”¨æˆ·æˆæƒé‡å»ºDataï¼›è®¾å¤‡ç»“æœå¾…è§‚å¯Ÿã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services99-speaker-network-data.md)
- `source`: [ç‰©ç†å®¹é‡12GiBï¼›æ­¤å‰å—ç®¡å®¹é‡9728MiBï¼Œä¸èƒ½å°†ç‰©ç†ç©ºæ´åˆ†é…ç»™VMã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/format2/README.zh.md)

## å­˜å‚¨ä¸æ ¹å· {#storage}

`implemented`

ç»„ä»¶: `PongPlatform24`.

### ç¡¬ä»¶ä¸ä¾èµ–

- Pong live Android DTã€NothingOSS SM8475æºç ä¸åŒ¹é…22H374 restore

### é…ç½®

- board.tomlã€pong\_ipados18\_defconfig ä¸å¯¹åº”æ¿çº§é…ç½®

### æ“ä½œæ­¥éª¤

- åŸç”Ÿ UFS + 22H374 IOStorageFamilyï¼Œç‹¬ç«‹ OS/SystemOS/Data çª—å£ã€‚

### å¼€å‘ç»éªŒ

- 8GiBå¯å†™UFS Dataå·²æœ‰å¯åŠ¨è®°å½•ï¼›æœ¬è½®åªå‡†å¤‡æœ¬æœºOSæ›´æ–°ï¼Œæœªå†™å…¥æ‰‹æœºã€‚
- drivers/NativeUfs æ”¹ä¸º Chengdong-Yu/pong-ufs submoduleï¼›RootLayout ä¸ SmmuTakeover è·¯å¾„ä¸å˜ã€‚

### å®Œæˆæ¡ä»¶

- åœ¨è®¾å¤‡ä¸Šè§‚å¯Ÿè¯¥æ¥å£çš„å®é™…å·¥ä½œç»“æœå¹¶ä¿å­˜å¯¹åº”æ—¥å¿—

### å½“å‰èŒƒå›´

- åˆ†åŒºä¸é•œåƒè¾“å…¥æœ¬åœ°ä¿å­˜ã€‚

### ä¸‹ä¸€æ­¥

- è¯»å–æœ¬è½®å¯åŠ¨æ—¥å¿—å¹¶ç»§ç»­å®Œæˆæ¿çº§æ¥å£

### è¯æ®

- `source`: [services129 REC stops during root SID e0 -&gt; bank74 migration before APFS/APM. services130 serializes UFS Apps-SMMU plan/configuration with the shared lease and delays optional USB until actual root readiness. Kernel compiled; restored boot pending device observation.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services130-root-smmu-order.md)
- `source`: [services115/116ï¼šOS-only rootful æˆæƒåŠçœŸå®æ ¹å·å†™æ¢é’ˆé€šè¿‡ï¼›SystemOS ä¿æŒåªè¯»ï¼ŒUFS Data ä¿ç•™ã€‚å¯å†™ OS çš„åç»­ä¸»æœºæ›´æ–°é‡‡ç”¨å®Œæ•´ä¸€è‡´ä»£é™…ï¼Œä¸å åŠ æ—§ä¸»æœºå…ƒæ•°æ®åˆ° guest æ”¹å†™åçš„ APFSã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services116-runtime-adapters.md)
- `source`: [ä¾æ®services98é˜»å¡æ ˆæ‹†å¼€ç½‘ç»œå¼€å¯ä¸SCé…ç½®ï¼›åŸç”ŸVADå®é™…ç«¯å£è·¯ç”±ã€GLINK48é¡¹ã€SCMå…±äº«é”ã€GPU512MiBæ± åŠé”å¤–fenceç­‰å¾…å·²ç¼–è¯‘ã€‚ç”¨æˆ·æˆæƒé‡å»ºDataï¼›è®¾å¤‡ç»“æœå¾…è§‚å¯Ÿã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services99-speaker-network-data.md)
- `source`: [æœ¬æœºOSä¸­initåŠéŸ³é¢‘ç­–ç•¥å·²æ›´æ–°ï¼Œè®¾å¤‡ä»ä¿ç•™services72ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services73-smmu-audio.md)

## æ˜¾ç¤º {#display}

`implemented`

ç»„ä»¶: `PongPlatform24`.

### ç¡¬ä»¶ä¸ä¾èµ–

- Pong live Android DTã€NothingOSS SM8475æºç ä¸åŒ¹é…22H374 restore

### é…ç½®

- board.tomlã€pong\_ipados18\_defconfig ä¸å¯¹åº”æ¿çº§é…ç½®

### æ“ä½œæ­¥éª¤

- Pong 1080x2412ã€stride4320ï¼›DCSèƒŒå…‰å’ŒåŸæœ‰æ˜¾ç¤ºæœåŠ¡ã€‚

### å¼€å‘ç»éªŒ

- services83é©±åŠ¨è€—æ—¶çº¦40â€“52ms/å¸§ï¼›services84å¤ç”¨çº¿æ€§çº¹ç†å¹¶å°†scanoutå¯¼å…¥é™å®šä¸ºä¸‰å¸§ï¼Œä¿ç•™ç¼“å­˜ç»´æŠ¤å’ŒçœŸå®fenceã€‚
- services85 DBVå†™å…¥åå›è¯»32å¹¶æ°¸ä¹…åœç”¨ï¼›services86åŠ å…¥LPä¼˜å…ˆã€é”å­˜ç­‰å¾…å’Œæœ‰ç•Œé‡è¯•ï¼Œä¿ç•™çœŸå®é”™è¯¯åŠåç»­è¯·æ±‚ã€‚
- services86æ˜¾ç¤ºæœåŠ¡è¿ç»­SIGSEGVå¼•å‘SpringBoard/replicatordé€€å‡ºï¼›services87ä¿®å¤GPUè¿æ¥æ‰€æœ‰æƒå›é€€ï¼Œæ¡ŒéÃH‹\$0HƒÄ _ÃH‰\$WHƒì ‹ÚE3ÀH‹QH‹ùèíL ‰XH‹OH…ÉtH‰ëH‰GH‰GH‹\$0HƒÄ _ÃÌH‰\$WHƒì H‹ùH…Òt$H‹Zë‹SH‹ÏH‹èšÿÿÿH…ÛuíH‹\$0HƒÄ _Ãèù‚ıÿÌH‰\$H‰l$H‰t$WHƒì 3ÀA‹èH‹ÚH‹ùE…ÉtH…ÒuHğ_" H…ÛtH‹Ëèëø D‹ÀH°  H‹Óè)ÔüÿH‹\$0H‹t$@‰¯,  H‹l$8HƒÄ _ÃÌÌH‰\$H‰l$H‰t$WHƒì 3ÀA‹èH‹ÚH‹ùE…ÉtH…ÒuH„_" H…ÛtH‹Ëèø D‹ÀH   H‹Óè½ÓüÿH‹\$0H‹t$@‰¯¸  H‹l$8HƒÄ _ÃÌÌH‰‹ ÃÌÌÌÌÌÌÌÌHÙ‚ ÃÌÌÌÌÌÌÌÌ‹h  ÃÌÌÌÌÌÌÌÌÌH‰\$WHƒì H‹H‹ùH‹˜  H‹ËèUq H‹ÏÿÓH‹È3ÀH…Ét‹„  H‹\$0HƒÄ _ÃÌH‰\$H‰t$WHƒì 3ö95±¼' t%è2zÿÿH‹øH‹H‹YXH‹Ëèq H‹ÏÿÓ…Àt¾   H‹\$0‹ÆH‹t$8HƒÄ _Ã3À9œ  t9Ì  u¸   ÃÌÌÌÌÌÌÌÌ@USVWATAUAVAWHl$áHì˜   H‹«& H3ÄH‰E3ÿE‹áI‹ØL‹òL‹ùH9¹À  u3Òèƒ  I‹—À  E3ÀI‹Îè!°ıÿI‹NL‹èÿ¼2 HM¿è£ä A‹·(  ¹øÿÿÿ+M¿EÇfsØf~ÂÑ‰UÏóEç‰Uçƒşÿ…ê   I‹‡°  A‹·,  9xğ„Ó   ‹MÓH‹EÇHÁè +ÈI‹MÇóE×‰MÏH‹˜  ‰M×H‹Ë‰UßèØo I‹ÖI‹ÏÿÓH‰E·H…À„5  »   I‹Î‹Óè@°ıÿ9=
¿' uH¿' è(b ‰ö¾' I‹H‹X`H‹Ëè‹o ‹¿' I‹ÎÿÓI‹I‹Ÿ°  H‹¸Ğ   H‹Ïègo D‹CğLM×H‹ÓÇD$ %€  I‹Îÿ×I‹H‹XPH‹Ëè@o H‹U·I‹ÎÿÓ3ÿ¸şÿÿÿHMÇD‹À‹Ğÿ=Ô) 9=w¾' uHn¾' è•a Ç_¾'    D‹ˆ¾' HUÇE‹ÈI‹Îè™èşÿƒËÿHMÇD‹Ã‹Óÿ÷Ó) 9=1¾' uH(¾' èOa Ç¾'    D‹N¾' HUÇE‹ÈI‹ÎèSèşÿD‹ÃHMÇ‹Óÿ´Ó) ƒşÿtxAöÄur9=ã½' uHÚ½' èa ÇË½'    ƒ=LÀ' uI‹À  ‹ÖH‹Iÿ—0 ·ğºî‹ÖHM×èQ•ıÿL‹EßHUÇI‹NÿÑ) HÄÍ HM×H‰E×è7hıÿ(EçHM÷ºşÿÿÿfE÷D‹ÂÿÓ) 9=¹' t[(E÷fE×èwÿÿA‹ÜH‹ğƒãH‹H‹¹  H‹ÏèÏm A‹  LE×‰L$(D‹ËA‹  I‹Ö‰L$ H‹Îÿ×3ÿ…À…ß   ƒËÿ9=ó¼' uHê¼' è` ÇÛ¼'    L‹„½' HUçI‹NÿFĞ) Hƒe· HE·AÁìLEçAƒäH‰D$ E‹Ìº   I‹ÎèxÜ 9=–¼' uH¼' è´_ Ç~¼'    D‹³¼' HUçD‹¬¼' I‹Îè´æşÿD‹ÃHMç‹ÓÿÒ) 9=O¼' uHF¼' èm_ Ç7¼'    D‹\¼' HUçD‹U¼' I‹ÎèmæşÿM…ítE3ÀI‹ÕI‹Îèb¬ıÿH‹MH3Ìèa HÄ˜   A_A^A]A\_^[]Ãè}ıÿÌÌÌÌÌH‹ÄH‰XH‰hH‰pWAVAWHƒì@ƒ=ù·'  I‹èL‹úL‹ñtYA ó@ØèhuÿÿI‹ÎH‹ğH‹èê^şÿH‹‹˜  3ÿ…À@”Çè*l D‹ÏÇD$(   ƒd$  LD$0I‹×H‹Îÿ“˜  …À…“   ƒ=V»'  uHM»' èt^ Ç>»'    D‹g»' H‹ÕD‹i»' I‹ÏèuåşÿƒÊÿH‹ÍD‹ÂÿÖĞ) Aƒ¾è    t
Aƒ¾   t8ƒ=ûº'  uHòº' è^ Çãº'    D‹»' H‹ÕD‹şº' I‹ÏèåşÿH‹\$`H‹l$hH‹t$pHƒÄ@A_A^_ÃÌ@SVWHƒì@H‹©¥& H3ÄH‰D$8H‹ùI‹ØHL$ H‹òèvß A¸øÿÿÿH‹ÖD+D$ H‹ÏD$(fsØf~ÀAÀLD$(‰D$0è“ÑÿÿH‹L$8H3Ìèæ_ HƒÄ@_^[ÃÌÌÌÌÌÌÌÌÌÌÌÌÌÌH‰\$H‰t$WHƒì I‹ØH‹úH‹ñèƒùÿÿ…ÀuL‹ÃH‹×H‹Îè1Óÿÿë3ƒ=ø¹'  uHï¹' è] Çà¹'    L‹éº' H‹ÓH‹OÿLÍ) H‹\$0H‹t$8HƒÄ _ÃÌÌÌÌÌÌÌÌÌÌÌÌ@UVWAVAWH‹ìHƒì@HÇEèşÿÿÿH‰\$pM‹ğL‹úH‹ùèÖmıÿH‹ğH…Àu¹@ €è+üÿÌH‹ H‹XH‹Ëèj H‹ÎÿÓHƒÀH‰EàE‹ÇHUàI‹Îè¸TÿÿH‹UàHMğè¿” ƒe8 LE8HËƒ HMğè¿ …Àt%D‹M8A¸   H‹ÏE…Ét	Híƒ ëE3É3Òè÷ÿÿƒe@ LE@Hêƒ HMğèÅ¾ …Àt"D‹M@E3ÀH‹ÏE…Ét	H„ ëE3É3ÒèãöÿÿèmıÿH‹ğH…Àu¹@ €èD*üÿÌH‹ H‹XH‹Ëè8i H‹ÎÿÓHƒÀH‰EHE3ÉLEHHáƒ HMğè$• …ÀtH‹EHƒxğ tH‹Èèjˆ …À~‰‡  H‹EHHpèAƒÎÿA‹ÆğÁFAÆ…ÀH‹>H‹H‹XH‹ËèÇh H‹ÖH‹ÏÿÓHMğè” H‹uàA‹ÆğÁFøAÆ…ÀH‹~èH‹H‹XH‹Ëèh HVèH‹ÏÿÓ3ÀH‹\$pHƒÄ@A_A^_^]ÃÌÌÌÌÌÌÌÌÌÌÌÌÌÌH‰\$WHƒì BàH‹ù©÷ÿÿÿtè<ÚıÿëH‹H‹˜8  H‹Ëè4h H‹ÏÿÓH‹\$0HƒÄ _ÃH‰\$WHƒì H‹ùèŠ]şÿH‹H‹˜8  H‹Ëè h H‹ÏÿÓH‹\$0HƒÄ _ÃÌÌÌÌÌÌÌÌÌÌÌÌH‰\$H‰t$L‰D$WHƒì ‹±è   ‹úH‹ÙèŒöÿÿ…Àt
Çƒè      L‹D$@‹×H‹ËèïÚÿÿ‰³è   H‹\$0H‹t$8HƒÄ _ÃÌÌÌÌÌÌÌÌÌH‹ÄWHì€   HÇ@ÈşÿÿÿH‰XH‰pH‹Æ¡& H3ÄH‰D$xH‹ñH‹‰˜  H…Ét!E3ÉE3ÀAQH‹I@ÿ3Ï) Hƒ¦˜   éÉ  Hƒ¾@   uH–0  3Éè. ¹Ø.  èeıÿH‰D$XH…ÀtbL‹¨  L‹–   L‹°  H–X  L†0  ‹,  ‰L$H‹  ‰L$@H‰T$8L‰L$0L‰T$(L‰\$ D‹(  H‹ÖH‹ÈèÁïÿÿH‹Èë3ÉH‰˜  ‹†   ‰Ğ.  WÀóD$hHT$hH‹N@ÿ«Î) H‹¾˜  H‹H‹˜   H‹ËèVf ƒd$0 ‹†   ‰D$(Hƒd$  D‹L$tD‹D$hH‹ÖH‹ÏÿÓ…ÀuHƒ¦˜   é§   ƒ¾    t<H‹¾˜  H‹H‹˜  H‹Ëèüe H‹ÏÿÓH‹ĞHÉ‘& è¸«şÿH…Àt
Ç€P     Hƒd$X Hƒd$` H‹˜  HT$XH‹I@ÿóÍ) HT$XH‹˜  èÖ¥ ƒ¾$   t&H‹¾˜  H‹H‹˜  H‹Ëè„e H‹ÏÿÓH‹ÈèïZşÿƒ¾    tÿ$Ë) ƒ¦    H‹L$xH3ÌèPZ Lœ$€   I‹[I‹s I‹ã_ÃÌÌÌÌÌÌÌÌÌÌÌ@SHƒì H‹Ùè"şıÿ3ÒH‹Ëè    H‹K@3ÒDBÿøÌ) H‹K@HƒÄ [Hÿ%˜Æ) H‹ÄWHƒìPHÇ@ÈşÿÿÿH‰XH‰hH‰p H‹êH‹ñH‹¹À  H…ÿtH‹H‹XH‹Ëè¿d º   H‹ÏÿÓ¹   è3cıÿH‰D$`H…ÀtHƒ` H‰u H‰H‰†À  H‹ÖHL$(èÚ‹ıÿH…íu,¹  èJcıÿH‹øLH3ÒA¸   H‹L$0ÿ¨& Ç  ëGLD$`º   H‹MÿŒ( ·\$`   ècıÿH‹øLHD‹Ã3ÒH‹Mÿ]& ¸   f‰f‰_H‹À  H‹Ïÿ1& H‹ĞH‹ËèÖ˜ıÿH‹ÏèÎbıÿHL$(èßŒıÿH‹\$hH‹l$pH‹t$xHƒÄP_ÃÌÌ@SHƒì H‹Ù‰‘(  H‹I@H…Ét3ÒDBÿˆË) H‹K@ÿ.Å) HƒÄ [ÃÌÌÌÌÌÌÌÌH‰\$H‰t$WHƒì H‹ùè­ÿÿÿH‹O@ÿ¯Ç) H‹ÈèïÚıÿH‹ğH…Àt"H‹_@H‹ÏèoRşÿH‹N@L‹ËD·Àº  ÿ-Ë) H‹\$0H‹t$8HƒÄ _ÃÌH‹ÄH‰HVWAVHƒì0HÇ@ØşÿÿÿH‰XH‰hH‹ùè±¯ıÿHe H‰H·ü   3íH‰.H‰nH‰¯  è~fıÿL‹ğH…Àu¹@ €è¼#üÿÌH‹ H‹XH‹Ëè°b I‹ÎÿÓHƒÀH‰‡  èGfıÿL‹ğH…Àu¹@ €è…#üÿÌH‹ H‹XH‹Ëèyb I‹ÎÿÓHƒÀH‰‡   èfıÿL‹ğH…Àu¹@ €èN#üÿÌH‹ H‹XH‹ËèBb I‹ÎÿÓHƒÀH‰‡0  H@  è‚2 H‹ÎÿqÇ) H‰¯ì   ‰¯ô   ‰¯<  Ç‡(     H‰l$PH‹ÅH‰‡  Ç‡è      Ç‡ø      H‹ÇH‹\$XH‹l$`HƒÄ0A^_^ÃÌÌÌH‹ÄAVHƒì0HÇ@èşÿÿÿH‰XH‰pH‰xL‹ñH~ H‰HÁ@  è.2 I‹¶0  ƒÈÿğÁFøƒèH‹~èH‹H‹XH‹Ëèfa HVèH‹ÏÿÓI‹¶   ƒÈÿğÁFøƒèH‹~èH‹H‹XH‹Ëè4a HVèH‹ÏÿÓI‹¶  ƒÈÿğÁFøƒèH‹~èH‹H‹XH‹Ëèa HVèH‹ÏÿÓI‹ÎH‹\$@H‹t$HH‹|$PHƒÄ0A^émşÿÌÌÌÌÌÌH‰\$WHƒì ‹úH‹Ùèüşÿÿ@öÇtH‹Ë@öÇuè˜_ıÿë
ºP  è|òûÿH‹ÃH‹\$0HƒÄ _ÃÌÌH‰\$WHƒì 3ÛH‹ùH…ÉtRH9Y@tL‹Ã…Ò•À‰<  HÁ@  è%6 ‹ÃH‰Ÿ  H‹H‰\$0H‹˜Ø  H‹Ëè=` H‹ÏH‹ÃH‹\$8HƒÄ _Hÿàè¡pıÿÌH‹ÄH‰XH‰hH‰pH‰x ATAVAWHƒì 3ÛE‹ùI‹èH‹òH‹ùH…É„µ   H9Y@„«   H…ÒÇ<     L%vM" IDôH…öu‹ÃëH‹Îèiæ D‹ÀH  H‹Öè§ÁüÿH…íIDìH…ít
H‹ÍèCæ ‹ØD‹ÃH   H‹ÕèÁüÿH‹ÏD‰¿(  è<  H‹H‹˜Ø  H‹Ëèb_ H‹ÏH‹ÃH‹\$@H‹l$HH‹t$PH‹|$XHƒÄ A_A^A\Hÿàè²oıÿÌÌH‰\$H‰l$H‰t$WHƒì 3ÀA‹èH‹ùH…É„   H9A@„ƒ   H9âÇ' ttH…ÒÇ<     HŒL" HEÚH…ÛtH‹Ëèƒå D‹ÀH0  H‹ÓèÁÀüÿH‹Ï‰¯8  è  H‹H‹˜Ø  H‹Ëè¥^ H‹ÏH‹ÃH‹\$0H‹l$8H‹t$@HƒÄ _HÿàèÿnıÿÌèùnıÿÌÌÌÌÌÌÌÌÌH‰ ÃÌÌÌÌÌÌÌÌH™z ÃÌÌÌÌÌÌÌÌH‰\$H‰t$WHƒì H‹ÙH‹‰    H…ÉuH‹K@ÿxÂ) H‹Èè¸ÕıÿH…À„‚   H‹‹    H‹{@H…ÉuH‹ÏÿNÂ) H‹ÈèÕıÿH‹ËH‹ğèMşÿH‹N@L‹ÏLcÀº   ÿ¾¿) H‹‹    H‹s@H…ÉuH‹ÎÿÂ) H‹ÈèMÕıÿH‹ËH‹øèÖLşÿH‹O@L‹ÎLcÀº   ÿ}¿) H‹\$0H‹t$8HƒÄ _ÃÌÌÌÌÌH‹ÄUATAUAVAWH¨¨øÿÿHì0  HÇEˆşÿÿÿH‰XH‰pH‰x H‹³—& H3ÄH‰…   L‹ñE3íE‹åD‰l$PH…ÉA‹ÅtH‹A@H…ÀuèmıÿÌ‹‰<  ƒé„l  ƒù…S  L9-åÅ' „F  è¢`ıÿH‹øH…Àu¹@ €èàüÿÌH‹ H‹XH‹ËèÔ\ H‹ÏÿÓHƒÀH‰D$hHT$hI‹ÎèÜıÿè``ıÿH‹øH…Àu¹@ €èüÿÌH‹ H‹XH‹Ëè’\ H‹ÏÿÓHƒÀH‰D$`I‹0  ‹Ağ÷ØHÒH#ÑL‰l$0A‹†8  ‰D$(H‰T$ L‹L$hM‹ÆHT$`H‹-Å' èüy …Àt^H‹T$hH…Òu¹@ €è(üÿÌH‹L$`èE© …Àt;H‹T$`I‹ÎèèRşÿE3Éº¹   EAI‹N@ÿöÃ) I‹H‹˜à  H‹Ëèè[ I‹ÎÿÓL‹|$`ƒÎÿ‹ÆğAÁGøÆ…ÀI‹èH‹H‹XH‹Ëè¹[ IWèH‹ÏÿÓL‹|$héÆ  èL_ıÿH‹øH…Àu¹@ €èŠüÿÌH‹ H‹XH‹Ëè~[ H‹ÏÿÓHƒÀH‰D$PHT$PI‹ÎèGÛıÿH‹D$PƒÎÿD9hğ„Õ  L‰l$@L‰l$8HÇD$0   H   H‰L$(L‰l$ E3ÉE3À3ÒH‹ÈèU} H•   HL$XètLıÿHL$XèA  HL$XèK  H‹D$XD9hğu
HL$Pèş¾üÿH| HL$pè9LıÿH‹T$pH‹L$Pè…¬ H…À„Ø   H+D$PHÑø…ÀˆÈ   I‹H‹˜è  H‹Ëè–Z HT$PI‹ÎÿÓ…À…¤   I‹ÎèôOşÿL‹t$pƒÎÿ‹ÆğAÁFøÆ…ÀI‹~èH‹H‹XH‹ËèRZ IVèH‹ÏÿÓL‹t$X‹ÆğAÁFøÆ…ÀI‹~èH‹H‹XH‹Ëè"Z IVèH‹ÏÿÓL‹t$P‹ÆğAÁFøÆ…ÀT  I‹~èH‹H‹XH‹ËèîY IVèH‹ÏÿÓé3  L‹|$p‹ÆğAÁGøÆ…ÀI‹èH‹H‹XH‹ËèºY IWèH‹ÏÿÓL‹|$X‹ÆğAÁGøÆ…ÀI‹èH‹H‹XH‹ËèŠY IWèH‹ÏÿÓH‹D$PI‹–   ‹Jğ÷ÙMÉL#ÊI‹–  ‹Jğ÷ÙMÀL#ÂA¿   D‰|$@D‰l$8L‰l$0L‰L$(A‹(  ‰L$ L‹ÈA‹×HMèĞR HMè` I;Çu5HT$xHMèb E‹çH‹H…Òu¹@ €èîüÿÌH‹L$Pè¦ …ÀtEŠïE„çt2L‹d$x‹ÆğAÁD$øÆ…ÀI‹|$èH‹H‹XH‹Ëè³X IT$èH‹ÏÿÓE„ítwHU€HMè£a H‹I‹ÎècOşÿL‹e€‹ÆğAÁD$øÆ…ÀI‹|$èH‹H‹XH‹ËècX IT$èH‹ÏÿÓE3ÉM‹Çº¹   I‹N@ÿ@À) I‹H‹˜à  H‹Ëè2X I‹ÎÿÓI‹N@ÿo¼) H‹Èè¯ÏıÿH…Àt(I‹N@ÿX¼) H‹Èè˜ÏıÿA¹  E3À3ÒH‹H@ÿË») HMèqU L‹|$P‹ÆğAÁGøÆ…ÀI‹èH‹H‹XH‹Ëè¾W IWèH‹ÏÿÓI‹Îè%MşÿH‹   H3ÌèšL Lœ$0  I‹[8I‹s@I‹{HI‹ãA_A^A]A\]ÃÌÌÌÌÌÌÌÌÌ@SHƒì H‹ÙèZÉıÿH‹Ëè
Jşÿ…Àtÿ½) ƒ£ì    A¹  ƒ£ô    E3Àƒ£ğ    3ÒH‹K@HƒÄ [Hÿ% ») H‰\$WHƒì@3ÛH‹ùH…É„   H9Y@„†   ‹  KƒÀÇD$0'   ;Á‰\$(‰\$ LÁE3ÉE3À‰‡è   3ÒH‹ÏèëLşÿ9Ÿ<  t8H‹O@HŸü   H‹Óÿë¾) ‹‡  H‹Ó+‡è   H‹Ï‰è6”ıÿH‹\$PHƒÄ@_ÃHü   ÿÒ») ëæèófıÿÌÌÌH‹ÄUVWATAUAVAWH‹ìHì€   HÇEÈşÿÿÿH‰X H‹­& H3ÄH‰EğD‰M¸M‹àL‹òH‹ñ¹   YÿE…ÉtD‹ûëE3ÿD9}`DEùƒ=m¥'  uHd¥' è‹H ‰Y¥' ‹‡¥' ‰E°A$óEĞè_ÿÿH‹øH‹H‹™x  H‹ËèĞU HE°H‰D$(D‰|$ L‹ÎLEĞI‹ÖH‹ÏÿÓ3ÿ…À„  D‹ïH†@  H…À„¼   H9x„²   9¾ø   t‹<  ƒéuDoA‹D$A$™+ÂÑøD‹ø‹†  ™+ÂÑøD+øA‹D$AD$™+ÂÑøD‹à‹†  ™+ÂÑøD+à9}¸t+èH^ÿÿH‹øH‹H‹™Ø  H‹ËèU H‹ÏÿÓ3ÿ…ÀtAÿÇAÿÄM…öL‹ÇtM‹F‰|$(D‰d$ E‹ÏA‹ÕH‹H  è  é6  I‹H‹X`H‹ËèËT ‹U°I‹ÎÿÓD‹ø¾   ‹ÖI‹Îè=•ıÿD‹èI‹H‹YHH‹ËèŸT VI‹ÎÿÓH‰EÀA$óEà^ıD‹ÃAƒÌÿA‹ÔHMàÿ¹) D‹Ã3ÒHMàÿ¿¹) 9}¸tD‹Æ‹ÖHMàÿ«¹) Htu HM¸è§EıÿH‹]¸‹{ğI‹H‹°Ğ   H‹Îè%T ÇD$ %   LMàD‹ÇH‹ÓI‹ÎÿÖH‹u¸A‹ÄğÁFøAÄ…ÀH‹~èH‹H‹XH‹ËèçS HVèH‹ÏÿÓI‹H‹X`H‹ËèÏS A‹×I‹ÎÿÓA‹ÕI‹ÎèH”ıÿI‹H‹XPH‹Ëè­S H‹UÀI‹ÎÿÓH‹MğH3Ìè”H H‹œ$Ø   HÄ€   A_A^A]A\_^]ÃÌÌÌÌÌÌÌÌÌ@VWAVHƒì0HÇD$ şÿÿÿH‰\$PH‰l$XL‹òH‹éèùVıÿH‹øH…Àu¹@ €è7üÿÌH‹ H‹XH‹Ëè+S H‹ÏÿÓHXH‰\$`¿ ñ  ‹Ïè]nıÿH…ÀtD‹ÇH‹ĞHL$`èHHıÿH‹\$`èVıÿH‹ğH…Àu¹@ €èÜüÿÌH‹ H‹xH‹ÏèĞR H‹Îÿ×HƒÀH‰D$hL‹ËM‹Hùs HL$hèÇFıÿA¹0   E3ÀH‹\$hH‹ÓH‹Íè:ÚıÿHsèƒÍÿ‹ÅğÁFÅ…ÀH‹>H‹H‹XH‹ËèkR H‹ÖH‹ÏÿÓH‹t$`‹ÅğÁFøÅ…ÀH‹~èH‹H‹XH‹Ëè=R HVèH‹ÏÿÓ3ÀH‹\$PH‹l$XHƒÄ0A^_^ÃÌÌÌÌÌÌÌÌÌÌÌ@VWAVHƒì@HÇD$ şÿÿÿH‰\$`H‰l$xI‹èL‹òH‹ùè–UıÿH‹ğH…Àu¹@ €èÔüÿÌH‹ H‹XH‹ËèÈQ H‹ÎÿÓHƒÀH‰D$pE‹ÆHT$pH‹Íèv<ÿÿH‹T$pHL$(è{| èAUıÿH‹ğH…Àu¹@ €èüÿÌH‹ H‹XH‹ËèsQ H‹ÎÿÓHƒÀH‰D$hE3ÉLD$hH²r HL$(è\} …ÀtWH‹L$hƒyğ tLè¤p …Àt8ƒètƒèt	ƒøu4‹Ğë'3ÒDBH‹Ïèßñÿÿë A¹   E3À3ÒH‹ÏèÚğÿÿë3ÒH‹ÏèbğÿÿH‹t$hƒÍÿ‹ÅğÁFøÅ…ÀH‹~èH‹H‹XH‹ËèÉP HVèH‹ÏÿÓHL$(è| H‹t$p‹ÅğÁFøÅ…ÀH‹~èH‹H‹XH‹ËèP HVèH‹ÏÿÓ3ÀH‹\$`H‹l$xHƒÄ@A^_^ÃÌÌÌÌÌÌÌÌÌÌÌÌÌ@SHƒì ƒ¹<   H‹ÙtVHÁü   I‹Ğÿ¸) …ÀtBH‹Ëè®EşÿH‹K@¸   ‰ƒì   ‰ƒô   ÿÏµ) H‹Èè§ÇıÿH‹K@A¹  E3À3ÒÿÚ³) ëH‹ËèèÁıÿHƒÄ [ÃÌÌÌÌÌÌÌÌÌÌH‰\$L‰D$WHƒì 3ÛH‹ù9™ô   tWÿ~µ) H‹O@A¹  E3ÀH‰Ÿì   3Ò‰Ÿô   ÿ|³) H‹T$@Hü   ÿj·) …ÀtH‹H‹˜È  H‹ËèxO H‹ÏÿÓëè`ÁıÿH‹\$0HƒÄ _ÃÌÌÌÌÌÌÌÌÌÌÌÌÌ@SHƒì ƒ¹ô    H‹Ùt5HÁü   I‹Ğÿ·) ;ƒì   tcH‹K@A¹  E3À‰ƒì   3Òÿë²) ëFƒ¹ğ    t5HÁü   I‹ĞÿĞ¶) …Àu!!ƒğ   ÿ ´) H‹K@A¹  E3À3Òÿ«²) H‹Ëè»ÀıÿHƒÄ [ÃÌÌÌÌÌÌÌÌÌÌÌÌÌH‰\$WHƒì I‹øH‹Ùè“Àıÿƒ»<   t	‹ƒè   )GH‹\$0HƒÄ _ÃÌÌÌÌÌÌÌÌÌÌÌÌÌÌ@SHƒì H‹ÙH‰T$0H‹I@HT$0ÿ;¶) ƒ»<   tH‹T$0H‹ü   ÿ¶) …Àt¸   ëH‹ËèÀıÿHƒÄ [ÃÌÌÌÌÌÌÌÌÌÌÌÌÌÌÌ@SHƒì ƒ¹ô    H‹Ùu[H‹I@HT$0L‰D$0ÿÒµ) H‹T$0H‹ü   ÿ¸µ) …Àt1H‹K@ÿ‚³) H‹ÈèZÅıÿH‹K@A¹  E3ÀÇƒğ      3Òÿƒ±) H‹Ëè“¿ıÿHƒÄ [ÃÌÌÌÌÌH‹ÄUWAVHh¡HìĞ   HÇE·şÿÿÿH‰XH‰pH‹Ï‡& H3ÄH‰E7H‹ñèP¿ıÿƒ¾<   „J  H‹ÖHM×è×uıÿWÀóEÿHUÿH‹N@ÿhµ) H¾ü   Eÿó‹†  +†è   ‰WÀóEHUH‹N@ÿ5¯) HUH‹Îè‚ıÿ‹–è   +UUE3ÀH‹Ïÿ1²) ‹ED‹EA+À†   ‹E+E†  óE'A÷Ø‹Uÿ÷ÚHM'ÿû±) Hƒe¯ L5·# L‰u§HM'ÿ™ H‹ĞHM§èeıÿHU§HM×èdŠıÿ(E'fEÇH‹H‹˜Ğ  H‹ËèQL ‹†ğ   ‰D$ D‹ì   LEÇHU×H‹ÎÿÓ3ÒHM×è ŠıÿH‹×H‹Îè½‰ıÿL‰u§HM§è+FıÿHM×èáuıÿH‹M7H3Ìèõ@ Lœ$Ğ   I‹[(I‹s0I‹ãA^_]ÃÌÌÌÌÌÌÌÌÌÌÌÌÌ@SHƒì ƒ¹<   H‹ÙtHÁü   I‹Ğÿ³) …ÀuH‹Ëèš½ıÿHƒÄ [ÃÌÌÌÌÌÌÌÌÌÌÌÌH‰\$WHƒì z  H‹ùu5ƒ¹<   t,L‹BIƒè'IƒøwH‹H‹šÈ  H‹ËèUK H‹ÏÿÓ¸   ëè ÷ıÿH‹\$0HƒÄ _ÃÌH‰\$H‰l$VWAVHƒìPH±@  3ÛH‹éH…ötH9^tH‹ÎèÏ  9]š' uHTš' è{= ÇEš'    9§œ' tƒ=¾œ' |9œ' u9Šœ' ¿   t‹ûè8cıÿ÷ßÇD$(    ¿   ‰\$ HÒE3ÉH‹HH#×HÂˆB  E3Àÿ¸¬) L‹ğH…À„¨   LD$0H‹ÈWÿÃ ·L$Bƒùt!ƒùt!ƒùt¿!   ƒù GäEøë¿   ë¿	   º   ‰\$(D‹Â‰\$ D‹ÏH‹Îèø I‹ÎèX‚ıÿH…ÀtH‹XH‹H  A¸ÿ ÿ H‹ÓèWÿÿÇD$p   ÇD$t   H‹D$pH‰…  Ç…ø      L\$PI‹[(I‹k0I‹ãA^_^ÃÌÌÌH‰\$H‰l$H‰t$WHƒì H‹H‹ù·è^ 3íëHƒÃ·èN …ÀuğH‹H;Ø„   ‹PğH+ØHÑû…Òˆ”   ¹   +Hø‹@ô+ÂÈ}H‹Ïè`wüÿL‹HcÃA‹Iğ‹ñ+óIAFLcÀMÀt-M…ÉuèÀ Ç    ëbH…ÒtîAHcÈHÉI;ÈrDI‹ÉèvŸ …öxNH‹;pôF‰pğH‹HcÎf‰,HH‹\$0H‹ÇH‹l$8H‹t$@HƒÄ _Ã¹W €èË	üÿÌèµ¿ Ç "   èZ¾ è5YıÿÌ¹W €èª	üÿÌÌH‰\$H‰l$H‰t$WHƒì H‹93íH‹ñ‹İ·f…Àt:·Èè> …Àt
H…ÛuH‹ßëH‹İHƒÇ·f…ÀuÛH…ÛtH+H‹ÎHÑû‹Óè   H‹\$0H‹ÆH‹t$@H‹l$8HƒÄ _ÃH‰\$H‰t$WHƒì 3öHcÚH‹ù…Òx>H‹N+Hø‹@ô+ÃÈ}
‹ÓH‹Ïè	vüÿH‹;Xô%‰XğH‹f‰4XH‹\$0H‹t$8HƒÄ _Ã¹W €èÍüÿÌ¹W €èÂüÿÌÌH‹ÄH‰XH‰pH‰xL‰` AUAVAWHƒì@E‹ñM‹øD‹âL‹é3ö‰pØH‹#”' H!pà3ÿ‹W' …ÀtH|¶ ÿ6 ‹ìV' …Àu	è3şÿ…ÀtHT$8H‹om& ÿA ¹   …ÀEù…ÿu3Àé„   H…ÛuHXc èÃ,şÿH‹ØH…Àt9H‰¬“' H‹ËèG ‹„$ˆ   ‰D$(‹„$€   ‰D$ E‹ÎM‹ÇA‹ÔI‹ÍÿÓ‹ğ‰D$03Û…ö”Ã…Ût
ÿ‘ ‹øë3ÿH‹T$83Éÿ¾ …Ût‹Ïÿâ ‹ÆH‹\$`H‹t$hH‹|$pL‹d$xHƒÄ@A_A^A]ÃÌH‹ÄH‰XH‰pH‰xATAVAWHƒì0M‹ğD‹úL‹áƒÏÿ‰xØH‹ñ’' Hƒ`  3ö‹ØU' …ÀtHQµ ÿ ‹ÁU' …Àu	èô1şÿ…ÀtHT$hH‹Dl& ÿ ¹   …ÀEñ…öuƒÈÿëlH…ÛuHb èš+şÿH‹ØH…Àt H‰{’' H‹ËèçE M‹ÆA‹×I‹ÌÿÓ‹ø‰D$ 3Ûƒÿÿ”Ã…Ût
ÿ€ ‹ğë3öH‹T$h3Éÿ­
 …Ût‹ÎÿÑ ‹ÇH‹\$PH‹t$XH‹|$`HƒÄ0A_A^A\ÃÌH‰L$SHƒì0HÇD$ şÿÿÿH‹Ùè%’ıÿH	h H‰H‹è   è² ƒ£ø    H‹ÃHƒÄ0[ÃÌÌH‹ÄH‰HWHƒì0HÇ@èşÿÿÿH‰XH‰p H‹úH‹ñH·j H‰HYH‰\$HH‹JHƒéèN¦üÿHƒÀH‰H^H‰\$HH‹OHƒéè1¦üÿHƒÀH‰ŠGˆFŠGˆF‹G‰FH‹ÆH‹\$PH‹t$XHƒÄ0_ÃÌ@SHƒì HOg H‹ÙH‰HÁè   è9 H‹ËHƒÄ [éœPşÿH‹ÄWHƒì0HÇ@èşÿÿÿH‰XH‰hH‰pH‹éH‹qƒÈÿğÁFøƒèH‹~èH‹H‹XH‹ËèID HVèH‹ÏÿÓH‹uƒÈÿğÁFøƒèH‹~èH‹H‹XH‹ËèD HVèH‹ÏÿÓH‹\$@H‹l$HH‹t$PHƒÄ0_ÃÌÌÌÌÌÌH‰\$WHƒì ‹úH‹Ùè(ÿÿÿ@öÇtH‹Ë@öÇuè¸Bıÿë
º   èœÕûÿH‹ÃH‹\$0HƒÄ _ÃÌÌÌÌÌÌÌÌÌÌÌÌÌÌH‰\$WHƒì ‹úH‹Ùèÿÿÿ@öÇtH‹Ë@öÇuèhBıÿë
º    èLÕûÿH‹ÃH‹\$0HƒÄ _ÃÌÌH‰\$H‰t$H‰|$AVHƒì H‹ùH‹I@ÿ‚¦) …À„¤   ƒ¿ø    …   H‹O@E3ÉE3ÀºF  3öÿ«) …À~QH‹O@E3ÉLcÆºP  ÿõª) L‹ğH…ÀtH‹H‹YH‹ËèâB º   I‹ÎÿÓH‹O@E3ÉE3ÀºF  ÿÆÿ½ª) ;ğ|¯H‹O@E3ÉE3ÀºK  ÿ¤ª) H‹\$0H‹t$8H‹|$@HƒÄ A^Ãè	SıÿÌÌÌÌÌÌÌÌÌ@VWAVHƒì0HÇD$ şÿÿÿH‰\$PH‰l$hH‹òH‹éD·rèFıÿH‹øH…Àu¹@ €èBüÿÌH‹ H‹XH‹Ëè6B H‹ÏÿÓHƒÀH‰D$`LD$`A‹ÖH‹Íè˜Tşÿ·v è»EıÿH‹øH…Àu¹@ €èùüÿÌH‹ H‹XH‹ËèíA H‹ÏÿÓHƒÀH‰D$XLD$X‹ÖH‹ÍèPTşÿH‹T$XH‹L$`èI— ‹èH‹t$XAƒÎÿA‹ÎğÁNøAÎ…ÉH‹~èL‹I‹XH‹Ëè”A HVèH‹ÏÿÓH‹t$`A‹ÆğÁFøAÆ…ÀH‹~èH‹H‹XH‹ËècA HVèH‹ÏÿÓ‹ÅH‹\$PH‹l$hHƒÄ0A^_^ÃÌH‹ÄUVWATAUAVAWHh¡Hìà   HÇEŸşÿÿÿH‰XH‹|{& H3ÄH‰EH‹úH‹ñE3ÿHÁè   tL9yuÇD$ ÿÿÿ E3ÉºhB  EAèø H‹O èïxıÿL‹ğHW(HM§ÿú¤) öGtHU§I‹Nÿ~¦) I‹H‹Y8H‹Ëè£@ I‹ÎÿÓD‹èL‰}‡H,  H‰D$8A¼   D„gtmD9=Ô' uHË' èò2 D‰%¿' ‹' ÿ H‹ĞHL$8è6uıÿD9=Ÿ' uH–' è½2 D‰%Š' I‹H‹X`H‹Ëè@ ‹Á' I‹ÎÿÓëI‹Nÿl ‹Èÿ´ H‹ĞHL$8èßtıÿA‹ÔI‹Îèt€ıÿL‹E‡HU§I‹Nÿ²¢) D‹gE…äˆâ  L‰}—Hr– H‰EH‹_83ÿH…Û„î   ‹KöÁt6‹E³+E«ƒè™+ÂÑøE«Ñé÷Ñƒá‰|$(‰D$ D‹M§M‹F‹ÑH‹ğ   è©÷ÿÿƒE§9=gŒ' „    €{„–   9=©' uH ' èÇ1 Ç‘'    LE·º\   H‹1' ÿs H‹SHMÓÿÕ ¶K¶EÎ€ùEÁˆEÎ‹E·…ÀyƒèëƒÀ‰E·HM·ÿX H‹ĞHMèÄsıÿI‹H‹XPH‹ËèÉ> HUI‹ÎÿÓL‹øèdBıÿH‹øH…Àu¹@ €è¢ÿûÿÌH‹ H‹XH‹Ëè–> H‹ÏÿÓHƒÀH‰D$0LD$0A‹ÔH‹ÎèøPşÿH‹\$0‹{ğI‹H‹°Ğ   H‹Îè^> ÇD$ $   LM§D‹ÇH‹ÓI‹ÎÿÖM…ÿtI‹H‹XPH‹Ëè3> I‹×I‹ÎÿÓH‹t$0ƒÈÿğÁFøƒèH‹~èH‹H‹XH‹Ëè> HVèH‹ÏÿÓH¨” H‰EHMè8ıÿI‹H‹X@H‹ËèØ= A‹ÕI‹ÎÿÓHd H‰D$8HL$8èÕ7ıÿH‹MH3Ìè©2 H‹œ$0  HÄà   A_A^A]A\_^]ÃÌÌÌÌÌÌÌÌÌÌÌÌÌÌH¹c Ã@SHƒì H‹ÙH‹I@ÿµ¡) H‹Èèõ´ıÿH~f& H‹ÈèŞƒşÿ‰ƒø   …ÀuE3ÉPA°H‹Ëèÿ  HƒÄ [ÃÌÌÌÌÌÌÌÌÌÌÌÌÌ@SHƒì@H‹{w& H3ÄH‰D$0H‹I@H‹ÚWÀHT$ óD$ ÿ0¥) ‹D$(+D$ ‰C‹?Œ' …ÉuH4Œ' è[/ ¹   ‰$Œ' ‹Æ' ‹ø²' ;Â~"…Éu H	Œ' è0/ ‹¦' Çô‹'    ë‹Â¹   ;ÁLÁ‰CH‹L$0H3Ìèv1 HƒÄ@[Ã@SHƒì H‹ÙèZ®ıÿƒøÿuÀë
H‹ËèÙşÿÿ3ÀHƒÄ [ÃÌÌÌÌÌÌÌÌÌ@SHƒì H‹ÙèÖøÿÿH‹ËHƒÄ [éåÆıÿÌÌÌÌÌH‹ÄUVWAVAWH‹ìHƒìPHÇEàşÿÿÿH‰XM‹ğL‹úH‹ñè¥?ıÿH‹øH…Àu¹@ €èãüûÿÌH‹ H‹XH‹Ëè×; H‹ÏÿÓHƒÀH‰EØE‹ÇHUØI‹Îè‡&ÿÿH‹UØHMèèf »   ‰]8LE8Hæa HMèèÑ ‹ˆ' …ÀEM8‰ƒˆ' ‰]@LE@Hõa HMèè¨ ‰]HLEHH&b HMèè‘ ‰]ĞLEĞHOb HMèèz 3ÒC9U@EĞƒ}H tÓƒ}Ğ tƒÊE3ÉDŠÃH‹ÎèØ  HMèènf H‹uØƒÈÿğÁFøƒèH‹~èH‹H‹XH‹Ëèá: HVèH‹ÏÿÓ3ÀH‹œ$€   HƒÄPA_A^_^]ÃÌÌÌÌÌÌÌÌÌÌÌÌÌÌ@SHƒì H‹Ùè‚Ìûÿè™SıÿHƒx( uH‹ËèıÿÿHƒÄ [ÃÌÌÌÌÌÌÌÌH‰\$H‰t$WHƒì 3öH‹úH‹Ù9±ø   „  z   …ş   95Âf& …ò   H‹I@ÿŠ) H‹ÈèÊ±ıÿH‹ÈH‹GHƒø	„¯   HƒøteHƒÀÚH©ıÿÿÿ…¹   Nÿª) f…Àˆ§   Nÿ˜) f…Àˆ•   H‹K@E3ÉE3ÀºW  ÿÒ¡) …Àu|H‹K@DFE3ÉºO  ÿ¸¡) ë=H‹Ÿ°' H…ÀuH‹Ëèê·ıÿH‹ÈH‹ˆ°' ëH‹ÈH…ÉtH…ÀuH‹ËèÉ·ıÿH‹Èèõ.şÿ¸   ë+H…ÉtôH‹S@E3ÀH‹I@ÿ,) H‹Èèì°ıÿëÑH‹×H‹Ëè§åıÿH‹\$0H‹t$8HƒÄ _ÃÌÌÌ@SUVWAVHìà  HÇD$HşÿÿÿH‹~s& H3ÄH‰„$Ğ  AŠñAŠø‹ÚL‹ñH‹I@ÿ>œ) …ÀuèmIıÿÌAƒ¾ø    t3Àé5  I‹Îèwõÿÿ@ˆt$8ƒd$0 ÇD$(   @ˆ|$ D‹ËAƒÈÿ3ÒHL$`è1a 3íHL$`èè- H…ÀŞ   ‹ÕHL$`è. H‹ĞHL$@èæ)ıÿ‹ÕHL$`èY. H‹ØL‹L$@IƒÈÿºX  I‹N@ÿR ) …ÀS¹    èĞ6ıÿH‰D$PH…ÀtH‹ÓH‹ÈèïòÿÿH‹Øë3ÛL‹L$@E3ÀºC  I‹N@ÿ ) LcÀL‹ËºQ  I‹N@ÿüŸ) H‹t$@ƒÈÿğÁFøƒèH‹~èH‹H‹XH‹ËèÚ7 HVèH‹ÏÿÓÿÅHL$`è- HcÍH;ÈŒ"ÿÿÿHL$`èó` ¸   H‹Œ$Ğ  H3Ìè–, HÄà  A^_^][ÃH‹ÄH‰HWHƒì0HÇ@èşÿÿÿH‰XH‰p H‹ùèœŒÿÿHÔ_ H‰è;ıÿH‹ğH…Àu¹@ €èBøûÿÌH‹ H‹XH‹Ëè67 H‹ÎÿÓHƒÀH‰‡0  èÍ:ıÿH‹ğH…Àu¹@ €èøûÿÌH‹ H‹XH‹Ëèÿ6 H‹ÎÿÓHƒÀH‰‡8  Ç‡è      ƒd$H ƒd$L H‹D$HH‰‡P  ¸   ‰‡ø   ƒ§    ‰‡$  ƒ§(   ƒ§,   H‹Ïè½·ÿÿH‹ÇH‹\$PH‹t$XHƒÄ0_ÃÌH‹ÄAVHƒì0HÇ@èşÿÿÿH‰XH‰pH‰xL‹ñHÙ^ H‰H‹±8  ƒÈÿğÁFøƒèH‹~èH‹H‹XH‹Ëè;6 HVèH‹ÏÿÓI‹¶0  ƒÈÿğÁFøƒèH‹~èH‹H‹XH‹Ëè	6 HVèH‹ÏÿÓI‹ÎH‹\$@H‹t$HH‹|$PHƒÄ0A^éyŒÿÿÌÌÌÌÌÌÌÌÌÌÌÌÌH‰\$WHƒì ‹úH‹Ùè4ÿÿÿ@öÇtH‹Ë@öÇuè˜4ıÿë
º@  è|ÇûÿH‹ÃH‹\$0HƒÄ _ÃÌÌÌÌÌÌÌÌÌÌÌÌÌÌH™a ÃÌÌÌÌÌÌÌÌH©] ÃÌÌÌÌÌÌÌÌ@VWAVHƒì@HÇD$0şÿÿÿH‰\$`H‹ñèñ'şÿ…À„4  ƒ¾(   t(ƒ¦$   3ÒDBH‹N@ÿ	) H‹N@ÿ¯–) 3Àé  èƒMıÿH‹HèrTşÿH‹0  Hƒéè9–üÿHƒÀH‰D$pƒxğ uHT$pH‹Îèµ´ıÿH–8  LD$pHL$xèJÿÿÇD$(   Hƒd$  E3ÉL‹ 3Ò3ÉÿÑ•) L‹t$xƒÈÿğAÁFøƒèI‹~èH‹H‹XH‹Ëèw4 IVèH‹ÏÿÓÇ†,     ƒ¦$   3ÒDBH‹N@ÿ9œ) H‹N@ÿß•) H‹t$pƒÈÿğÁFøƒèH‹~èH‹H‹XH‹Ëè4 HVèH‹ÏÿÓHL$hè½ıÿ¸   H‹\$`HƒÄ@A^_^ÃÌÌ@SUVWAUAVAWHƒì`HÇD$8şÿÿÿH‹9n& H3ÄH‰D$PI‹èL‹òH‹ùH5ƒ' A½   ƒ¹$   uƒ¹$   uè<®ÿÿë3ƒ=ó‚'  uH‹Îè& D‰-â‚' I‹H‹XPH‹Ëèw3 HÄ„' I‹ÎÿÓL‹øH…ÀuèÚCıÿÌƒ¿$   t ƒ=©‚'  uH‹ÎèË% D‰-˜‚' ‹5æ‚' ëGƒ¿,   t ƒ=€‚'  uH‹Îè¢% D‰-o‚' ‹5Á‚' ëƒ=`‚'  faces å’Œ 22H374 UUID-qualified 8-bit compositor policyã€‚Darwin24 kernel + final 22H374 runtime compiled/linked. OS install complete, Data/SystemOS retained; Fastboot services123 Sending 2.332s / Booting 10.176s OKAY. No automatic reboot. Keyboard responsiveness/freeze fix remains unconfirmed on device.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services123-keyboard-gpu-memory.md)
- `source`: [services115/116ï¼šPong SMMU/GMU/CP è®¤è¯ fence å’ŒçœŸå®åŠ é€Ÿå™¨å‘å¸ƒé€šè¿‡ã€‚Metal æŸ¥è¯¢è¿”å›æˆåŠŸä½†å‚æ•°å…¨é›¶ï¼Œå®šä½å¹¶ä¿®å¤æ™®é€šåˆ†æ”¯æ¼æ‰æ ¸å¿ƒ dispatchï¼›services117 ç¼–è¯‘/è®¾å¤‡ç»“æœå¾…è®°å½•ã€‚æœªç¡®è®¤å®é™…æ¸²æŸ“ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services116-runtime-adapters.md)
- `source`: [services110 REC: actual scan but no association, native audio ports present without PCM/volume, GPU waits dominate display copies. services111 corrects 22H374 association offsets, native VAD defaults and upstream Metal tile-store/query/TLB overhead; actual device results pending.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services111-association-metal-route.md)
- `source`: [ä¾æ®services98é˜»å¡æ ˆæ‹†å¼€ç½‘ç»œå¼€å¯ä¸SCé…ç½®ï¼›åŸç”ŸVADå®é™…ç«¯å£è·¯ç”±ã€GLINK48é¡¹ã€SCMå…±äº«é”ã€GPU512MiBæ± åŠé”å¤–fenceç­‰å¾…å·²ç¼–è¯‘ã€‚ç”¨æˆ·æˆæƒé‡å»ºDataï¼›è®¾å¤‡ç»“æœå¾…è§‚å¯Ÿã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services99-speaker-network-data.md)
- `source`: [é¦–å¸§ SwapWait é›¶IDä¸åŸç”Ÿè½®è¯¢è¯­ä¹‰å·²ä¿®å¤ï¼›audiomxd stderræƒé™å›å½’ä¿®å¤ï¼Œ576é¡¹æœåŠ¡ç¼“å­˜ä¸ç‹¬ç«‹plistä¸€è‡´ã€‚è‡ªåŠ¨é‡å¯å®ç°å·²åˆ é™¤ï¼ŒçœŸæœºæ•ˆæœå¾…è§‚å¯Ÿã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services98-first-frame-launch-policy.md)
- `source`: [services97: native en0 SC service/arrival, exact preferences entitlements, real VirtualAudio UID defaults, authorized IOSurface GPU/CPU handoff and actual swap retirement compiled. Device effects remain unconfirmed; base build scripts and Data retained.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services97-native-endpoint-handoff.md)
- `source`: [å·²æœ‰æ¡Œé¢ç¡¬ä»¶æ¸²æŸ“è®°å½•ï¼Œä¿ç•™æ­¤å‰é«˜RAM BOå’Œcopyåˆ†é…ä¿®è¡¥ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/format2/README.zh.md)
- `source`: [GPUé«˜é¢‘è¯·æ±‚å’Œæäº¤èŒƒå›´ä¼˜åŒ–å·²ç¼–è¯‘ï¼Œæœªå®æœºç¡®è®¤ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services75-performance.md)
- `source`: [ä¸Šæ¸¸å¥æŸ„ç´¢å¼•ã€16384å¯¹è±¡å®¹é‡å’Œ64æ¬¡è¯Šæ–­å–æ ·å·²ç§»æ¤ï¼Œä¿ç•™Pongæ‰¹é‡ABIä¸V500åŒæ­¥ï¼›å®Œæ•´Darwin24ç¼–è¯‘é€šè¿‡ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services76-upstream-audit.md)
- `source`: [åŸºäºservices81æ—¥å¿—çš„æ¿çº§ä¸è¿è¡Œæ—¶å®é™…ä¿®è¡¥å·²å®Œæ•´ç¼–è¯‘ï¼›è®¾å¤‡æ•ˆæœå¾…ç¡®è®¤ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services82-runtime-performance.md)
- `source`: [services92 completed timed REC capture after 72 MiB OS update. User confirms brightness adjustment works; native IOHID report device now opens. Wi-Fi remains unavailable to user, no association or PCM StartIO observed; no BV/OOM error in this capture. Source repairs and remaining interface faults recorded separately.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services92-peripherals-latency.md)

## ç½‘ç»œ {#network}

`implemented`

ç»„ä»¶: `PongPlatform24`.

### ç¡¬ä»¶ä¸ä¾èµ–

- Pong live Android DTã€NothingOSS SM8475æºç ä¸åŒ¹é…22H374 restore

### é…ç½®

- board.tomlã€pong\_ipados18\_defconfig ä¸å¯¹åº”æ¿çº§é…ç½®

### æ“ä½œæ­¥éª¤

- Pong PCIe0/QCA6490ï¼Œ82é¡¹PHYåºåˆ—ã€GPIO80/94/95/96/204ã€RPMhã€‚

### å¼€å‘ç»éªŒ

- services89åœ¨ç‰©ç†ç”µæºé‡‡æ ·ä¸­æå‰é€€å‡ºã€æœªåŠ è½½å›ºä»¶ï¼›services90åœ¨æ—¢æœ‰ç¨³å®šæœŸé™å†…é‡è¯•å¤±è´¥çš„å®Œæ•´SPMIæ ·æœ¬ï¼Œä»éœ€çœŸå®ç‰©ç†ä¾›ç”µå°±ç»ªï¼Œç»§ç»­ä½¿ç”¨Pongæ´»åŠ¨æ§½QCA6490å›ºä»¶ï¼Œç¼–è¯‘é€šè¿‡ã€‚
- services83å®ŒæˆçœŸå®stationå’Œ13ä¸ªçƒ­ç‚¹æ‰«æï¼Œæœªå†è§RDDMï¼›services84ä¿®è¡¥19å­—èŠ‚èƒ½åŠ›æšä¸¾ã€åª’ä½“åˆ—è¡¨å’Œç‰©ç†æ¥å£æŸ¥è¯¢ã€‚
- services86å®é™…æ‰«æ15ä¸ªBSSï¼Œæœªè§å…³è”/DHCPæˆåŠŸï¼›ç•Œé¢ç¼ºå¤±ä¸»å› ä¸ºæ˜¾ç¤ºæœåŠ¡å´©æºƒã€‚
- services88æ ¹æ®22H374 IO80211åŸç”Ÿç”¨æˆ·å®¢æˆ·ç«¯è¡¥é½selector0è¯·æ±‚è½¬äº¤ã€selector1/7èƒ½åŠ›æŸ¥è¯¢ï¼Œç§»é™¤è‡ªåˆ¶è®¾ç½®é¡µé¢å’Œboardç§æœ‰æ§åˆ¶APIï¼›æ‰«æ/è¿æ¥å¤ç”¨çœŸå®stationã€‚
- services89ä¿®è¡¥æ–°å¢åŸç”Ÿè¯·æ±‚15KiB OOLæè¿°ç¬¦åœ¨readBytes/writeByteså‰æœªprepareçš„é”™è¯¯ï¼Œè¾“å…¥è¾“å‡ºé…å¯¹prepare/completeï¼›ä¿ç•™services88æ¥å£ä¸è¿è¡Œæ—¶ï¼Œå¯åŠ¨æ¢å¤å¾…å®æœºç¡®è®¤ã€‚
- ç”¨æˆ·ç¡®è®¤services112 Wi-Fiè¿æ¥æ­£å¸¸ï¼Œservices113ä¸æ”¹åŠ¨QCA6490å›ºä»¶ã€å…³è”è·¯å¾„æˆ–ç°æœ‰Dataé…ç½®ã€‚
- drivers/PongWifi æ”¹ä¸º Chengdong-Yu/pong-wifi submoduleã€‚

### å®Œæˆæ¡ä»¶

- åœ¨è®¾å¤‡ä¸Šè§‚å¯Ÿè¯¥æ¥å£çš„å®é™…å·¥ä½œç»“æœå¹¶ä¿å­˜å¯¹åº”æ—¥å¿—

### å½“å‰èŒƒå›´

- æ‰«æå·²ç¡®è®¤ï¼›è®¾ç½®åˆ—è¡¨ã€å…³è”ä¸IPè”ç½‘ä»éœ€æ–°ä¸€è½®å®æœºç»“æœã€‚

### ä¸‹ä¸€æ­¥

- è¯»å–æœ¬è½®å¯åŠ¨æ—¥å¿—å¹¶ç»§ç»­å®Œæˆæ¿çº§æ¥å£

### è¯æ®

- `source`: [services111 REC identifies null ath11k split-BSS callback panic, mobile HAL default setters rejected, native input modes persisted but phone keyboard layout absent. services112 real BSS adapters, UID-selected VAD ports, native kbd startup and same-build phone resources compiled/staged; stock arm64e Phone deferred, baseband still absent. Device effects pending.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services112-wifi-audio-phone-input.md)
- `source`: [services110 REC: actual scan but no association, native audio ports present without PCM/volume, GPU waits dominate display copies. services111 corrects 22H374 association offsets, native VAD defaults and upstream Metal tile-store/query/TLB overhead; actual device results pending.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services111-association-metal-route.md)
- `source`: [User confirms services108 Wi-Fi fixed after native InterfaceNamer handshake. Device count1 and real scan observed; association/DHCP/throughput not independently confirmed.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services108-native-audio-port-query.md)
- `source`: [services107 timed REC complete: native InterfaceNamer timeout completion unblocks wifid manager and SpringBoard; real device count1, 29 scanned BSS, first visible frame and continuing swaps. Native audio UID preference and PowerUI retained; Settings association, PCM route and audible output remain unconfirmed.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services107-interface-namer-handshake.md)
- `source`: [services103: ADSP ready/channel up, actual battery 100% 4428mV republished, QCA6490 en0 scanned 10 BSS after 64MiB DMA fix. Native Wi-Fi manager still timed out; no audio StartIO or confirmed VAD route. services104 runtime corrections pending device evidence.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services104-system-peripheral-order.md)
- `source`: [services99å®é™…åœ¨åŠ è½½å›ºä»¶å‰128MiB DMAåˆ†é…å¤±è´¥ï¼›æœ¬è½®æ”¹ç”¨VMå†…å­˜å¯¹è±¡å¹¶æ˜¾å¼å›ºå®šé¡µé¢ï¼Œä¿ç•™WC/SIDéš”ç¦»ä¸512MiB GPUæ± ï¼Œå®Œæ•´ç¼–è¯‘é€šè¿‡ï¼›æ³¨å†Œã€å¼€å…³å’Œè”ç½‘å¾…ç¡®è®¤ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services100-native-speaker.md)
- `source`: [ä¾æ®services98é˜»å¡æ ˆæ‹†å¼€ç½‘ç»œå¼€å¯ä¸SCé…ç½®ï¼›åŸç”ŸVADå®é™…ç«¯å£è·¯ç”±ã€GLINK48é¡¹ã€SCMå…±äº«é”ã€GPU512MiBæ± åŠé”å¤–fenceç­‰å¾…å·²ç¼–è¯‘ã€‚ç”¨æˆ·æˆæƒé‡å»ºDataï¼›è®¾å¤‡ç»“æœå¾…è§‚å¯Ÿã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services99-speaker-network-data.md)
- `source`: [é¦–å¸§ SwapWait é›¶IDä¸åŸç”Ÿè½®è¯¢è¯­ä¹‰å·²ä¿®å¤ï¼›audiomxd stderræƒé™å›å½’ä¿®å¤ï¼Œ576é¡¹æœåŠ¡ç¼“å­˜ä¸ç‹¬ç«‹plistä¸€è‡´ã€‚è‡ªåŠ¨é‡å¯å®ç°å·²åˆ é™¤ï¼ŒçœŸæœºæ•ˆæœå¾…è§‚å¯Ÿã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services98-first-frame-launch-policy.md)
- `source`: [services97: native en0 SC service/arrival, exact preferences entitlements, real VirtualAudio UID defaults, authorized IOSurface GPU/CPU handoff and actual swap retirement compiled. Device effects remain unconfirmed; base build scripts and Data retained.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services97-native-endpoint-handoff.md)
- `source`: [ç½‘ç»œå…¥å£ã€stationè¾¹ç•Œå’Œnative4Kå‡½æ•°å‡æœ‰å®šä¹‰ï¼›å°šæœªéªŒè¯æ‰«ææˆ–è”ç½‘ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services74-source-audit.md)
- `source`: [MSI/TX wakeæ¥å…¥æœ‰ç•Œäº‹ä»¶ç­‰å¾…ï¼Œç™»è®°åå¤æŸ¥é¿å…ä¸¢å¤±é€šçŸ¥ï¼›æ— çº¿ç¼–è¯‘é€šè¿‡ï¼Œé“¾è·¯å’Œæ‰«ææœªå®æœºç¡®è®¤ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services76-upstream-audit.md)
- `source`: [å·²åˆå¹¶ç”¨æˆ·ä¸Šæ¸¸å¹¶å®Œæˆå®Œæ•´Darwin24ç¼–è¯‘ï¼ŒåŒ…å«æœ¬è½®SMMUç­–ç•¥ä¿®å¤ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services79-upstream-runtime-audit.md)
- `source`: [Pongå½“å‰modem\_bå›ºä»¶ã€å»¶åMACå¯åŠ¨ä¸RDDMè¯·æ±‚ç»ˆç»“å·²å®Œæ•´ç¼–è¯‘æ‰“åŒ…ï¼›Fastboot Sending/Bootingå‡OKAYï¼Œè®¾ç½®/æ‰«æ/è”ç½‘å¾…å®æœºç¡®è®¤ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services81-wifi-firmware.md)
- `source`: [åŸºäºservices81æ—¥å¿—çš„æ¿çº§ä¸è¿è¡Œæ—¶å®é™…ä¿®è¡¥å·²å®Œæ•´ç¼–è¯‘ï¼›è®¾å¤‡æ•ˆæœå¾…ç¡®è®¤ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services82-runtime-performance.md)
- `source`: [æŒ‰å®˜æ–¹å››ä»½æ–‡æ¡£æ ¸å¯¹ä¼ è¾“ã€æœåŠ¡å’ŒDarwin24æ¥å£ï¼Œå®é™…ä¿®è¡¥å·²å®Œæ•´ç¼–è¯‘ï¼Œè®¾å¤‡ç»“æœå¾…ç¡®è®¤ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services83-official-peripherals.md)
- `source`: [æœ¬è½®æ¿çº§æ¥å£ã€æŒ‰é”®å»æŠ–ã€éŸ³é¢‘æ’ä»¶å’Œæ˜¾ç¤ºèµ„æºå¤ç”¨å·²å®Œæ•´ç¼–è¯‘ï¼Œå®é™…åŠŸèƒ½æ•ˆæœå¾…è®¾å¤‡åé¦ˆã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services84-peripheral-interfaces.md)
- `source`: [å®Œæ•´å†…æ ¸ä¸åŒ¹é…è¿è¡Œæ—¶å·²ç¼–è¯‘ï¼Œ56MiB OSå·®é‡å®‰è£…å®Œæˆï¼›ä¸´æ—¶å¯åŠ¨Sending 2.341s/Booting 10.177så‡OKAYï¼Œå®é™…å¤–è®¾æ•ˆæœå¾…ç¡®è®¤ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services88-native-peripherals.md)
- `source`: [services92 completed timed REC capture after 72 MiB OS update. User confirms brightness adjustment works; native IOHID report device now opens. Wi-Fi remains unavailable to user, no association or PCM StartIO observed; no BV/OOM error in this capture. Source repairs and remaining interface faults recorded separately.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services92-peripherals-latency.md)

## éŸ³é¢‘ {#audio}

`implemented`

ç»„ä»¶: `PongPlatform24`.

### ç¡¬ä»¶ä¸ä¾èµ–

- Pong live Android DTã€NothingOSS SM8475æºç ä¸åŒ¹é…22H374 restore

### é…ç½®

- board.tomlã€pong\_ipados18\_defconfig ä¸å¯¹åº”æ¿çº§é…ç½®

### æ“ä½œæ­¥éª¤

- ADSP/GPR/APMã€TFA9873åŒæ‰¬å£°å™¨ã€MI2S LPAIF0 tertiary/SD0ã€‚

### å¼€å‘ç»éªŒ

- services83å®ä½“HALå·²è¿æ¥ä½†æœªè§StartIOï¼›services84åˆ é™¤æ’ä»¶å†…éæ³•é‡å…¥å®¢æˆ·ç«¯HALçš„è·¯ç”±çº¿ç¨‹ï¼Œè¡¥é½èº«ä»½å’Œclass qualifierè¿‡æ»¤ã€‚
- services86å®ä½“gain/muteå˜åŒ–é€šçŸ¥HALå±æ€§ç¼“å­˜ï¼Œè®°å½•çœŸå®è®¾å¤‡å‘ç°ç»“æœï¼›å°šæ— StartIOæˆ–å‡ºå£°ç¡®è®¤ã€‚
- services88åˆ é™¤SpringBoardç›´æ”¹å¢ç›Šå®¢æˆ·ç«¯ï¼Œè¡¥é½æ ‡å‡†HALé™éŸ³å¯¹è±¡ã€OwnedObjects/ControlListä¸é€šçŸ¥ï¼›ç°æœ‰UIDåŒ¹é…é€šç”¨é©±åŠ¨ï¼Œå°šæ— StartIOæˆ–PCMå‡ºå£°è¯æ®ã€‚
- services113 preserves the repaired real HAL port selection; fixes the ADSP mapping failure that prevented physical output readiness. Audible PCM remains unconfirmed.
- drivers/PongPower éŸ³é¢‘æºæ”¹ä¸º Chengdong-Yu/pong-power submoduleã€‚

### å®Œæˆæ¡ä»¶

- åœ¨è®¾å¤‡ä¸Šè§‚å¯Ÿè¯¥æ¥å£çš„å®é™…å·¥ä½œç»“æœå¹¶ä¿å­˜å¯¹åº”æ—¥å¿—

### å½“å‰èŒƒå›´

- å®ä½“PCMæ’­æ”¾å°šæœªç¡®è®¤ï¼›ä¸å‘å¸ƒä¸å­˜åœ¨çš„è¾“å…¥ç«¯å£ã€‚

### ä¸‹ä¸€æ­¥

- è¯»å–æœ¬è½®å¯åŠ¨æ—¥å¿—å¹¶ç»§ç»­å®Œæˆæ¿çº§æ¥å£

### è¯æ®

- `source`: [services142 native0..16 volume applies linear amplitude and matching piecewise dB metadata; avoids exponential attenuation of already scaled CoreAudio PCM. Physical speaker gain/protections retained; audible output unconfirmed.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services142-wake-usb-audio.md)
- `source`: [services141 temporary boot succeeded; native CoreAudio S16-&gt;Q31 produced nonzero peak66496 at volume4/gain1039/mute0; both real TFA9873 AMPS/SWS and hard\_mute0 observed. Audible output remains unconfirmed.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services141-native-usb-pcm.md)
- `source`: [services141 native S16 ring explicitly converts to physical Q31; ASBD, byte counts and volume curve agree. Kernel/init compiled; factory amp gains and protections retained. Actual audible output unconfirmed.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services141-native-usb-pcm.md)
- `source`: [Live Pong DT tertiary RX data line is BIT\(1\), SD1, while TX feedback is SD0. Corrected AudioReach SD index from1 to2; matching native kernel compiled. Prior PCM/WRITE\_DONE was real but did not prove analog output. Audible result pending device observation.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services137-native-mux-speaker-sd1.md)
- `source`: [services134 native AudioConverterService/IOAudio2 starts, nonzero committed PCM and DSP WRITE\_DONE confirmed; TFA status11 remains8040 after PCM, audible output still absent. services135 removes the unreturned self-HAL graph query and builds an independent software-first installed Apple decoder adapter for audio-only targets. Actual decoding/audible result pending.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services135-codecs-usb-global-metal.md)
- `source`: [services133 REC confirms native Speaker discovery, nonzero committed CoreAudio PCM and DSP WRITE\_DONE; audible output absent per user. services134 adds real TFA9873 KEY2 volatile configuration, checked format/amp state, native stream active state and restart position reset, plus audiomxd-local HAL route inspection. Kernel and HAL compiled; actual audible result pending.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services134-speaker-usb-qup.md)
- `source`: [services132 REC has native Speaker, PRM clock, real DSP completions and nonzero PCM. services133 explicitly enables TFA9873 TDMSPKE and observes amp state after initial PCM; audible result pending.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services133-parity-audio-usb.md)
- `source`: [services132 volume follow-up: hardware DSP start wait no longer holds PCM/volume gate; registry controls publish through a separate lock. Native volume HID and controls retained, no fabricated running state. Kernel compiled; actual key/HUD result pending.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services132-wake-usb-ownership.md)
- `source`: [services131 restores the original exclusive 64KiB UEFI audio DMA contract, preserving native PCM/MI2S clock/retry fixes. Audible output remains unconfirmed.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services131-usb-conflict-isolation.md)
- `source`: [services130 preserves real native PCM and tertiary MI2S clock path. Keeps the original failure across cleanup, reports start failure to CoreAudio and allows explicit retry only after proven graph/amp retirement; unknown DMA remains retained. No audible output confirmed.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services130-root-smmu-order.md)
- `source`: [services128 real nonzero native PCM and DSP WRITE\_DONE confirmed, audible output still absent by user report. services129 adds actual tertiary MI2S PRM clock 0x104 at 3.072 MHz, dedicated PRM replies and release lifecycle. Pong TFA profile retained; actual sound pending.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services129-prm-usb-dma.md)
- `source`: [services127 no longer crashes audiomxd; native and legacy PCM devices coexisted. services128 makes native Speaker the sole owner, retains clock adapter, consumes only committed sample ranges. Actual speaker sound remains pending.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services128-speaker-identity-usb.md)
- `source`: [services126 real PCM output started, then audiomxd SIGBUS on read-only native status+0x18; services127 corrects shared RW status. Slider and HID keys work by user observation; audible PCM after fix remains pending.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services127-native-audio-rootful.md)
- `source`: [services126 builds true builtin Speaker UID/transport, writable native controls, native/legacy stream mapping IDs and transport-matched VAD queries; no fake Hawking/capture. Actual PCM/StartIO/output remains unconfirmed.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services126-audio-package-latency.md)
- `source`: [services116ï¼šç‰©ç† TFA9873/ADSP ç«¯ç‚¹å­˜åœ¨ï¼ŒçœŸå® HAL ç¡®è®¤ rtcf 32 å­—èŠ‚ä¸”å¯å†™ï¼›åŸç”Ÿè·¯ç”±é…ç½®è¿”å› -12986ï¼ŒVAD éŸ³é‡èƒ½åŠ›ä»0ï¼ŒPCM/å£°éŸ³å°šæœªç¡®è®¤ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services116-runtime-adapters.md)
- `source`: [services111 REC identifies null ath11k split-BSS callback panic, mobile HAL default setters rejected, native input modes persisted but phone keyboard layout absent. services112 real BSS adapters, UID-selected VAD ports, native kbd startup and same-build phone resources compiled/staged; stock arm64e Phone deferred, baseband still absent. Device effects pending.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services112-wifi-audio-phone-input.md)
- `source`: [services110 REC: actual scan but no association, native audio ports present without PCM/volume, GPU waits dominate display copies. services111 corrects 22H374 association offsets, native VAD defaults and upstream Metal tile-store/query/TLB overhead; actual device results pending.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services111-association-metal-route.md)
- `source`: [services109 REC: ADSP stage9 ENOMEM removed physical audio/battery sources, SBRenderer Neutrino abort follows refused Metal connection, keyboard list persisted but not shown. services110 early PAS/bounce allocation, 10 isolated GPU client scopes and native TextInput refresh compiled; device effects unverified. Timed restart stays off.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services110-adsp-poster-textinput.md)
- `source`: [Native audio plugin-ID AudioValueTranslation and prts/rtcf target corrected; Consumer-only volume HID and missing keyboard defaults built. Wi-Fi retained; audible output and keyboard device result pending. Timed restart disabled by latest user request.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services109-audio-plugin-keyboard.md)
- `source`: [services107 timed REC complete: native InterfaceNamer timeout completion unblocks wifid manager and SpringBoard; real device count1, 29 scanned BSS, first visible frame and continuing swaps. Native audio UID preference and PowerUI retained; Settings association, PCM route and audible output remain unconfirmed.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services107-interface-namer-handshake.md)
- `source`: [services103: ADSP ready/channel up, actual battery 100% 4428mV republished, QCA6490 en0 scanned 10 BSS after 64MiB DMA fix. Native Wi-Fi manager still timed out; no audio StartIO or confirmed VAD route. services104 runtime corrections pending device evidence.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services104-system-peripheral-order.md)
- `source`: [22H374åŸç”ŸIOAudio2è¾“å‡ºã€S32ç¯ã€åŸç”ŸéŸ³é‡/é™éŸ³ã€DSPç¡¬ä»¶å¯åŠ¨åæ—¶é’Ÿå·²å®Œæ•´ç¼–è¯‘ã€‚ä¿æŒå®é™…PongåŠŸæ”¾ä¸DMAï¼Œæ— è¾“å…¥ç«¯ç‚¹ï¼›å‡ºå£°ä¸ç³»ç»Ÿè·¯ç”±å¾…çœŸæœºç¡®è®¤ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services100-native-speaker.md)
- `source`: [ä¾æ®services98é˜»å¡æ ˆæ‹†å¼€ç½‘ç»œå¼€å¯ä¸SCé…ç½®ï¼›åŸç”ŸVADå®é™…ç«¯å£è·¯ç”±ã€GLINK48é¡¹ã€SCMå…±äº«é”ã€GPU512MiBæ± åŠé”å¤–fenceç­‰å¾…å·²ç¼–è¯‘ã€‚ç”¨æˆ·æˆæƒé‡å»ºDataï¼›è®¾å¤‡ç»“æœå¾…è§‚å¯Ÿã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services99-speaker-network-data.md)
- `source`: [é¦–å¸§ SwapWait é›¶IDä¸åŸç”Ÿè½®è¯¢è¯­ä¹‰å·²ä¿®å¤ï¼›audiomxd stderræƒé™å›å½’ä¿®å¤ï¼Œ576é¡¹æœåŠ¡ç¼“å­˜ä¸ç‹¬ç«‹plistä¸€è‡´ã€‚è‡ªåŠ¨é‡å¯å®ç°å·²åˆ é™¤ï¼ŒçœŸæœºæ•ˆæœå¾…è§‚å¯Ÿã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services98-first-frame-launch-policy.md)
- `source`: [services97: native en0 SC service/arrival, exact preferences entitlements, real VirtualAudio UID defaults, authorized IOSurface GPU/CPU handoff and actual swap retirement compiled. Device effects remain unconfirmed; base build scripts and Data retained.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services97-native-endpoint-handoff.md)
- `source`: [éŸ³é¢‘æœåŠ¡ã€ç”¨æˆ·å®¢æˆ·ç«¯å’Œç°ä»£HALç¼–è¯‘é“¾æ¥é€šè¿‡ï¼ŒPCMæ’­æ”¾ä»æœªéªŒè¯ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services74-source-audit.md)
- `source`: [ç‰©ç†DMAäº¤æ¥ã€éŸ³é‡/é™éŸ³å¯¹åº”å’Œé…å¥—HALå·²ç¼–è¯‘ï¼Œå®é™…å‡ºå£°ä»å¾…ç¡®è®¤ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services79-upstream-runtime-audit.md)
- `source`: [åŸºäºservices81æ—¥å¿—çš„æ¿çº§ä¸è¿è¡Œæ—¶å®é™…ä¿®è¡¥å·²å®Œæ•´ç¼–è¯‘ï¼›è®¾å¤‡æ•ˆæœå¾…ç¡®è®¤ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services82-runtime-performance.md)
- `source`: [æŒ‰å®˜æ–¹å››ä»½æ–‡æ¡£æ ¸å¯¹ä¼ è¾“ã€æœåŠ¡å’ŒDarwin24æ¥å£ï¼Œå®é™…ä¿®è¡¥å·²å®Œæ•´ç¼–è¯‘ï¼Œè®¾å¤‡ç»“æœå¾…ç¡®è®¤ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services83-official-peripherals.md)
- `source`: [æœ¬è½®æ¿çº§æ¥å£ã€æŒ‰é”®å»æŠ–ã€éŸ³é¢‘æ’ä»¶å’Œæ˜¾ç¤ºèµ„æºå¤ç”¨å·²å®Œæ•´ç¼–è¯‘ï¼Œå®é™…åŠŸèƒ½æ•ˆæœå¾…è®¾å¤‡åé¦ˆã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services84-peripheral-interfaces.md)
- `source`: [å®Œæ•´å†…æ ¸ä¸åŒ¹é…è¿è¡Œæ—¶å·²ç¼–è¯‘ï¼Œ56MiB OSå·®é‡å®‰è£…å®Œæˆï¼›ä¸´æ—¶å¯åŠ¨Sending 2.341s/Booting 10.177så‡OKAYï¼Œå®é™…å¤–è®¾æ•ˆæœå¾…ç¡®è®¤ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services88-native-peripherals.md)
- `source`: [services94: 72 MiB OS update and temporary boot completed; timed REC captured. QCA6490 registered en0 and scanned 19 BSS with Pong firmware; Settings/association remain unconfirmed. Native HID and physical audio ASPL registered; no button press or PCM StartIO in this capture. Brightness repair retained.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services94-native-volume-wlan.md)

## ç”µæº {#power}

`implemented`

ç»„ä»¶: `PongPlatform24`.

### ç¡¬ä»¶ä¸ä¾èµ–

- Pong live Android DTã€NothingOSS SM8475æºç ä¸åŒ¹é…22H374 restore

### é…ç½®

- board.tomlã€pong\_ipados18\_defconfig ä¸å¯¹åº”æ¿çº§é…ç½®

### æ“ä½œæ­¥éª¤

- SM8475 ADSP/RPMhã€PMIC batteryç®¡ç†å’ŒPongç”µæºç­–ç•¥ã€‚

### å¼€å‘ç»éªŒ

- services90å¯¹ç…§Nothing qti\_battery\_chargerä¿®æ­£0x04é€šçŸ¥è®¢é˜…ä¸ºTYPE\_NOTIFYï¼Œå…¼å®¹ç²¾ç¡®åŒ¹é…çš„è®¢é˜…å“åº”ï¼Œç»§ç»­å‘IOPMPowerSourceå‘å¸ƒçœŸå®çŠ¶æ€ï¼›å……ç”µæ˜¾ç¤ºå¾…å®æœºç¡®è®¤ã€‚
- services84æŒ‰Nothingåè®®ä½¿ç”¨USB\_ADAP\_TYPE=7è¯†åˆ«æºï¼Œå¹¶æŒ‰æœ€å¤§ç”µæµ/è¾“å…¥é™å€¼æè¿°é€‚é…å™¨ï¼›ä¸æ”¹å›ºä»¶å……ç”µæ§åˆ¶ã€‚
- services86åŒè½®freshå¿«ç…§ã€çœŸå®VBUSå­˜åœ¨åˆ¤æ–­ã€ä¸¤è½®sourceç¡®è®¤å’Œ5ç§’åˆ·æ–°ï¼Œå……ç”µæ§åˆ¶ä»å½’å›ºä»¶ã€‚
- services112 REC: ADSP stage9 failed at whole-carveout CPU mapping, leaving battery/audio unavailable. services113 loads bounded physical slices with original Pong PAS/MDT inputs; device result pending.
- drivers/PongPower æ”¹ä¸º Chengdong-Yu/pong-power submoduleã€‚

### å®Œæˆæ¡ä»¶

- åœ¨è®¾å¤‡ä¸Šè§‚å¯Ÿè¯¥æ¥å£çš„å®é™…å·¥ä½œç»“æœå¹¶ä¿å­˜å¯¹åº”æ—¥å¿—

### å½“å‰èŒƒå›´

- åŠ¨æ€å……ç”µå›¾æ ‡ã€å……æ”¾ç”µå’Œæ’æ‹”æ›´æ–°ä»éœ€è®¾å¤‡è§‚å¯Ÿã€‚

### ä¸‹ä¸€æ­¥

- è¯»å–æœ¬è½®å¯åŠ¨æ—¥å¿—å¹¶ç»§ç»­å®Œæˆæ¿çº§æ¥å£

### è¯æ®

- `source`: [services126 logs external VBUS through charging/FULL; services127 separates completed-cycle charger validity and retains real state across timeout/debounce; actual UI state after temporary boot pending.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services127-native-audio-rootful.md)
- `source`: [services109 REC: ADSP stage9 ENOMEM removed physical audio/battery sources, SBRenderer Neutrino abort follows refused Metal connection, keyboard list persisted but not shown. services110 early PAS/bounce allocation, 10 isolated GPU client scopes and native TextInput refresh compiled; device effects unverified. Timed restart stays off.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services110-adsp-poster-textinput.md)
- `source`: [services107 timed REC complete: native InterfaceNamer timeout completion unblocks wifid manager and SpringBoard; real device count1, 29 scanned BSS, first visible frame and continuing swaps. Native audio UID preference and PowerUI retained; Settings association, PCM route and audible output remain unconfirmed.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services107-interface-namer-handshake.md)
- `source`: [services103: ADSP ready/channel up, actual battery 100% 4428mV republished, QCA6490 en0 scanned 10 BSS after 64MiB DMA fix. Native Wi-Fi manager still timed out; no audio StartIO or confirmed VAD route. services104 runtime corrections pending device evidence.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services104-system-peripheral-order.md)
- `source`: [å…±äº«èµ„æºä¸å¯åŠ¨è°ƒç”¨å·²å®é™…é“¾æ¥ï¼Œæœªè¿›è¡Œè®¾å¤‡è¿è¡Œã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services74-source-audit.md)
- `source`: [æŒ‰å®˜æ–¹å››ä»½æ–‡æ¡£æ ¸å¯¹ä¼ è¾“ã€æœåŠ¡å’ŒDarwin24æ¥å£ï¼Œå®é™…ä¿®è¡¥å·²å®Œæ•´ç¼–è¯‘ï¼Œè®¾å¤‡ç»“æœå¾…ç¡®è®¤ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services83-official-peripherals.md)
- `source`: [æœ¬è½®æ¿çº§æ¥å£ã€æŒ‰é”®å»æŠ–ã€éŸ³é¢‘æ’ä»¶å’Œæ˜¾ç¤ºèµ„æºå¤ç”¨å·²å®Œæ•´ç¼–è¯‘ï¼Œå®é™…åŠŸèƒ½æ•ˆæœå¾…è®¾å¤‡åé¦ˆã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services84-peripheral-interfaces.md)
- `source`: [services92 completed timed REC capture after 72 MiB OS update. User confirms brightness adjustment works; native IOHID report device now opens. Wi-Fi remains unavailable to user, no association or PCM StartIO observed; no BV/OOM error in this capture. Source repairs and remaining interface faults recorded separately.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services92-peripherals-latency.md)

## é•œåƒç»„è£… {#packaging}

`implemented`

ç»„ä»¶: `PongPlatform24`.

### ç¡¬ä»¶ä¸ä¾èµ–

- UniXNU c96b299ï¼ˆrelease ä¸ templates/package.shï¼‰ã€uefi-pong å›ºä»¶æ ‘ã€åŒ¹é… 22H374 restoreã€UNIXNU\_UNIQUE\_CHIP\_ID å¹³å°ç§å­

### é…ç½®

- board.toml çš„ \[package\]/\[package.defconfig\]/\[bootimg\]/\[userdata\]ï¼Œos-profiles/ipados-18.7.10-22H374ï¼Œconfigs/pong\_ipados18\_ci\_defconfig

### æ“ä½œæ­¥éª¤

- scripts/package.sh --check èµ° deps/preflight/patchesï¼›CI çš„ package job è·‘ scripts/package.sh --os â€¦ --skip-prelinkï¼Œå†è·‘ scripts/finalize-pong-adt.pyï¼šç”¨æœ¬åœ°åŒä¸€ä»½ make-pong-adt-ipados18.py ä¸åŒä¸€ç»„å‚æ•°ï¼ˆ12 GiB DRAMã€4 GiB çª—å£ã€å• CPUï¼‰é‡å†™ payload é‡Œçš„ ADTï¼Œå¹¶é‡æ‰“ boot.img ä¸ PONGFAT1 åŒ…è£…çš„ boot.img.pongã€‚

### å¼€å‘ç»éªŒ

- scripts/package.sh --check --no-deps åœ¨ Linux ä¸Šé€šè¿‡ï¼š1 ä¸ªè¡¥ä¸ã€pong\_ipados18\_defconfigã€OS ipados-18.7.10-22H374ã€‚release åªè·‘ kernel/package/firmware/payloadï¼Œä¸å« userdataï¼›æœ¬æ¿å†…æ ¸éœ€è¦ MACHINE\_CONFIGS=PONGï¼Œå…±äº« kernel æ­¥éª¤å†™æ­» BCM2837ï¼Œå› æ­¤ç”± kits/PongPlatform24 ä½œä¸ºç»„ä»¶ recipe ç¼–è¯‘ï¼›å…±äº« kernel æ­¥éª¤çš„ tree å·²æœ‰çœŸå® drivers/ ç›®å½•ï¼Œè®¾å¤‡ builder å¦ç”¨ä¸€æ£µæ ‘å¹¶åœ¨ç¼–å®Œåå›å¡« mach.development.pongã€‚bootimg çš„ validate åªè®¤ v0-v2 å¤´ï¼Œboard è¦†å†™ header\_version = 0ã€‚æœ¬æ¿å›ºä»¶åªè®¤ PONGFAT1 åŒ…è£…çš„ ramdiskï¼Œæ•…è§„èŒƒäº§ç‰© boot/boot.img ä¹‹å¤–å¦å‡º boot.img.pongã€‚userdata ä¸èµ° unixnu userdataï¼šå®ƒå†™ SHNGROOT v2 ä¸”ç¼º Data çª—å£ï¼Œæœ¬æ¿ RootLayout.h åªæ¥å— v1 ä¸”å¼ºåˆ¶ OS/SystemOS/Data ä¸‰çª—å£ã€‚
- package.yml å»æ‰æœªä½¿ç”¨çš„ blacktop/tap/ipswï¼›porting-record.yml æ”¹ä¸º submodules: recursiveï¼Œä¸ drivers/ submodule æ‹†åˆ†å¯¹é½ã€‚

### å®Œæˆæ¡ä»¶

- åœ¨ macOS runner ä¸Šè·‘é€š package.yml ä¸¤ä¸ª jobï¼Œå¹¶å–å¾— boot.imgã€boot.img.pongã€payload.imgã€kernel.machoã€package.manifest.json ä¸ userdata åˆ†ç‰‡

### å½“å‰èŒƒå›´

- CI å°šæœªåœ¨ macOS runner ä¸Šè¿è¡Œï¼›çœŸæœºæœªåˆ·å…¥ã€‚prelink slide å°šæœªåœ¨æœ¬æ¿è¡¨è¾¾ï¼Œæµæ°´çº¿ç”¨ --skip-prelinkã€‚devicetree.generate\(\) è¦æ±‚å•æ®µ /memoryï¼Œè‡ªå®šä¹‰ DT å±æ€§ä¸é€ä¼ ã€‚

### ä¸‹ä¸€æ­¥

- åœ¨ fork ä¸Šæ‰‹åŠ¨è§¦å‘ package.ymlï¼Œå¸¦ ipsw\_urlï¼Œæ ¸å¯¹ä¸¤å¤„äº§ç‰©å†ä¸ŠçœŸæœº

### è¯æ®

- `source`: [board.tomlã€os-profiles ä¸ PongPlatform24 kit å·²æŒ‰ docs/porting/packaging.md ç»„ç»‡ï¼›package.sh --check é€šè¿‡ï¼ŒCI æœªè·‘ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/format2/README.zh.md)

## è¯Šæ–­ {#diagnostics}

`implemented`

ç»„ä»¶: `PongPlatform24`.

### ç¡¬ä»¶ä¸ä¾èµ–

- Pong live Android DTã€NothingOSS SM8475æºç ä¸åŒ¹é…22H374 restore

### é…ç½®

- board.tomlã€pong\_ipados18\_defconfig ä¸å¯¹åº”æ¿çº§é…ç½®

### æ“ä½œæ­¥éª¤

- ä¿ç•™å±å¹•å¯åŠ¨æ—¥å¿—å’Œramoopsï¼ŒRECæŠ“å–å®Œæ•´consoleã€‚

### å¼€å‘ç»éªŒ

- å·²è¯»å–services81 REC consoleåŠDataä¸­çš„Sileo/éŸ³é¢‘è¯Šæ–­ï¼ŒæŒ‰å…·ä½“é”™è¯¯ä¿®è¡¥ã€‚
- services82ä¿ç•™å†…æ ¸å¯åŠ¨æ—¥å¿—ï¼Œå‡å°‘launchdé¢å¤–æ´»åŠ¨æ—¥å¿—ï¼Œå¹¶é™åˆ¶æ²¡æœ‰å®é™…è“ç‰™ä¼ è¾“å±‚çš„åå¤æ‹‰èµ·ã€‚
- services86å·²æå–REC consoleå’Œå¯¹åº”IPSï¼ŒåŒºåˆ†æ˜¾ç¤ºä¸»æ•…éšœä¸åç»­è¿›ç¨‹é€€å‡ºï¼›å¯é€‰softwareupdatedé‡å¤SIGSEGVå·²è®¾ç½®åœç”¨ã€‚
- drivers/ æ¿çº§é©±åŠ¨æ‹†ä¸º Chengdong-Yu/pong-\* submoduleï¼›æœ¬ area è·¯å¾„ä¸‹çš„æ–‡ä»¶éšå¯¹åº”ä»“åº“è¿å‡ºï¼Œè·¯å¾„åä¸å˜ã€‚
- porting-record.yml æ”¹ä¸º submodules: recursiveï¼Œä¸ drivers/ submodule æ‹†åˆ†å¯¹é½ã€‚

### å®Œæˆæ¡ä»¶

- åœ¨è®¾å¤‡ä¸Šè§‚å¯Ÿè¯¥æ¥å£çš„å®é™…å·¥ä½œç»“æœå¹¶ä¿å­˜å¯¹åº”æ—¥å¿—

### å½“å‰èŒƒå›´

- æ²¡æœ‰è¿è¡Œæµ‹è¯•ã€æ€§èƒ½åŸºå‡†ã€é•œåƒå“ˆå¸Œæˆ–é•œåƒå›è¯»æ¯”è¾ƒã€‚

### ä¸‹ä¸€æ­¥

- è¯»å–æœ¬è½®å¯åŠ¨æ—¥å¿—å¹¶ç»§ç»­å®Œæˆæ¿çº§æ¥å£

### è¯æ®

- `source`: [Device checkout now uses submodules: recursive so the porting record can see the drivers/ trees.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/.github/workflows/porting-record.yml)
- `source`: [services142 native lockdownd matches actual Pong Mux service with real IsActive/configuration interest events; same actual board-derived software identity used by descriptor and native service. Native trust/TLS retained; Finder pairing unconfirmed.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services142-wake-usb-audio.md)
- `source`: [services141 Mac automatically configured iPhone05ac:12a8 at480Mbps with CDC. Real native QueryType returned com.apple.mobile.lockdown; GetValue returned iPhone17,1/iPhone/18.7.10/22H374. Pairing unconfirmed; native UID remains all-f placeholder and protected identity GetProhibited.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services141-native-usb-pcm.md)
- `source`: [services140 auto-enumerates iPhone config1/480Mbps with CDC, but QueryType times out. services141 adapts exact22H374 optional CESM startup and preserves native pairing/TLS; device outcome pending.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services141-native-usb-pcm.md)
- `source`: [services139 automatic Mac Apple/iPhone05ac12a8 configuration1 at480Mbps and CDC logging confirmed; explicit CDC fastboot returned the phone to Fastboot. Native62078 accepted real request bytes but did not reply. services140 compiled explicit native lockdownd root context and audio media-format length/hard-mute handling; actual sound remains unconfirmed.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services140-native-lockdown-audio-volume.md)
- `source`: [services138 actual Apple/iPhone05ac12a8 High-Speed enumeration and retained CDC observed after manual host configuration; native62078 QueryType timed out. services139 compiled native PreferredConfig response, DWC3 EP0 stall fix and root-only in-kernel loopback socket backing. Native trust/TLS and all unrelated working features retained; actual139 result pending.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services139-usb-native-configuration.md)
- `source`: [services136 physical CDC captured454884bytes. macOS usbmuxd claimed the real Mux interface and VERSION2 negotiated, then frame parsing failed. Explicit CDC reboot rec accepted, synced reset marker committed, actual ADB REC returned and1254275bytes pstore captured. Automatic restart remains off. services137 adapts native directional v2 magic and v1 VERSION framing.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services137-native-mux-speaker-sd1.md)
- `source`: [services135 real USB CDC enumerates as Pong XNU console and cu.usbmodemPONG\_SM84751; received108518 bytes of real console in12s without REC. Live log confirms GPU scanout completions and25 completed actual buffers. Codec/audible output not yet observed. Apple Mux remains unimplemented; phone left running.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services135-codecs-usb-global-metal.md)
- `source`: [services135 final matching OS 9663676416 bytes installed complete, pending cleared, Data/SystemOS retained. Temporary boot Sending2.424s / Booting10.178s OKAY, no permanent boot write. Codec rule precedes ElleKit refresh. Actual new audio/USB/GPU effects unconfirmed; automatic restart remains off.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services135-codecs-usb-global-metal.md)
- `source`: [services134 real NXP/eUSB2 and DWC3 running confirmed, but no host configuration. services135 adds PMIC BmUsbOnline-driven Qualcomm QSCRATCH session and actual RUN\_STOP lifecycle, preserving disjoint USB DMA/SID0/root-ready. Compiled; CDC/Apple Mux not claimed working. Automatic restart off.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services135-codecs-usb-global-metal.md)
- `source`: [services134 matching HAL OS installation completed, 9663676416 bytes; Data/SystemOS retained. Fastboot temporary boot Sending 2.320s / Booting 5.023s OKAY. Device left running, auto reboot off. Audible output and USB enumeration not confirmed by the boot command.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services134-speaker-usb-qup.md)
- `source`: [services133 USB fails before repeater access: QUP clock idle 0x80000002 is legal HWCG, confirmed in live REC. services134 fixes readiness and restores Pong GPIO206/207 plus actual DFS timing; compiled with independent USB DMA and quiesced firmware handoff retained. CDC enumeration unconfirmed; Apple Mux remains unimplemented. Automatic reboot off.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services134-speaker-usb-qup.md)
- `source`: [services132 console/pmsg captured in REC. USB firmware StopController stage2 status0, flags2; actual frame and PCM completions recorded. Automatic reboot remains off.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services133-parity-audio-usb.md)
- `source`: [services132 loader allocates independent reserved USB DMA and attempts standard USB Function StopController with actual status recorded. It does not certify PHY/repeater retention, so MMIO remains guarded; no claim of CDC or Apple Mux enumeration.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services132-wake-usb-ownership.md)
- `source`: [services130 REC confirms OS/SystemOS/Data mount and init before stopping immediately after USB takeover begins. services131 requires real independent USB DMA and quiesced-controller handoff before any MMIO; current loader lacks these records, so hardware takeover is skipped. USB is not working yet; boot recovery pending device observation.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services131-usb-conflict-isolation.md)
- `source`: [services129 console/pmsg captured \(8990 bytes\), no panic or audio init reached. services130 fixes optional USB/root-storage SMMU concurrency and bounds root-ready wait in USB worker; automatic reboot stays disabled.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services130-root-smmu-order.md)
- `source`: [services129 fixes USB runtime low32 contiguous allocation failure with disjoint UEFI-reserved 32KiB audio / 32KiB DWC3 partitions, preserving exclusive SID0. CDC enumeration and Apple Mux remain unconfirmed / incomplete.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services129-prm-usb-dma.md)
- `source`: [services114ã€115ã€116 å‡ç”±ä¸´æ—¶å¯åŠ¨åå®šæ—¶åŒæ­¥é‡å¯è‡ªåŠ¨è¿”å› RECï¼›å–å¾—åŒ¹é…æœ¬è½® ID çš„ console/pmsg å’Œ reset-commit æ ‡è®°ã€‚å·²æœ‰ç‹¬ç«‹å¼ºåˆ¶å¤ä½æœŸé™ï¼›å®Œå…¨ç¡¬ä»¶/è°ƒåº¦å™¨å¤±æ•ˆä»ä¸ç”±è½¯ä»¶è®¡æ—¶å™¨ä¿è¯ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services116-runtime-adapters.md)
- `source`: [å®¡è®¡ç»“è®ºä¸ç¡¬ä»¶ç»“æœåˆ†å¼€è®°å½•ï¼Œæ²¡æœ‰è¿è¡Œæµ‹è¯•æˆ–é•œåƒæ ¡éªŒã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services74-source-audit.md)
- `source`: [åŸºäºservices81æ—¥å¿—çš„æ¿çº§ä¸è¿è¡Œæ—¶å®é™…ä¿®è¡¥å·²å®Œæ•´ç¼–è¯‘ï¼›è®¾å¤‡æ•ˆæœå¾…ç¡®è®¤ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services82-runtime-performance.md)
- `source`: [å·²æŒ‰çœŸå®backboardd IPSä¿®å¤22H374èƒŒå…‰é»˜è®¤æ˜ å°„åˆå§‹åŒ–ï¼Œå¹¶åœ¨çœŸå®UFSæ ¹å·è¡¥é½æ ‡å‡†åŒ¹é…å±æ€§ï¼›å®Œæ•´å†…æ ¸å’Œè¿è¡Œæ—¶å·²ç¼–è¯‘ï¼Œç•Œé¢æ¢å¤å¾…è®¾å¤‡åé¦ˆã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services85-backlight-startup.md)
- `source`: [services91 timed return: native filesystem sync, matching console/pmsg boot ID and reset commit marker; automatic REC pull completed. RESET2 unsupported, standard SYSTEM\_RESET succeeded. A total scheduler hard hang remains outside software timer coverage.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services91-autocapture-wifi.md)
- `source`: [services94: 72 MiB OS update and temporary boot completed; timed REC captured. QCA6490 registered en0 and scanned 19 BSS with Pong firmware; Settings/association remain unconfirmed. Native HID and physical audio ASPL registered; no button press or PCM StartIO in this capture. Brightness repair retained.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services94-native-volume-wlan.md)
- `source`: [services94 REC shows AppleUserHIDEventDriver waiting about 120 seconds before kernel HID fallback. services95 adds an exact Pong SPMI volume-key personality without IOMatchDefer, retaining native Consumer reports and stock HID rules. Prelink boot image built from the completed Darwin24 kernel; device result pending.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services95-hid-driverkit-wait.md)

## mobilegestalt-device-information {#mobilegestalt-device-information}

`implemented`

ç»„ä»¶: `PongPlatform24`.

### ç¡¬ä»¶ä¸ä¾èµ–

- 22H374 native lockdownd call sites
- actual Pong IOPMPowerSource and Speaker IOAudio2Device

### é…ç½®

- root-owned Pong board identity seed; existing native USB pairing retained

### æ“ä½œæ­¥éª¤

- Scoped USB model presentation; fresh measured power/audio capability answers; native DiskUsage Data uses actual statfs SInt64

### å¼€å‘ç»éªŒ

- services142 Finder recognition and native pairing/session succeeded. Old disk\_usage contained negative free capacity and wrapped Data capacity.

### å®Œæˆæ¡ä»¶

- Read real paired USB information and actual driver state after boot

### å½“å‰èŒƒå›´

- No synthetic IMEI, activation, Apple fuse identity or audio calibration. Actual audible output and wake require device observation.

### ä¸‹ä¸€æ­¥

- Preserve native pairing and expanded Data; continue native audio volume repair

### è¯æ®

- `source`: [services144 native paired queries confirm disk128000000000, Data127790243840 and available125038678016 bytes; user hears a quiet lock sound. Media sound remains unresolved.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services144-data128-components-audio.md)
- `source`: [Live 8GiB Data preserved with UUID; APFS expanded to 127790243840 bytes and installed in an independent 128000000000-byte SHNGROOT window at40GiB. Original Data/OS/SystemOS retained. New native boot/capacity query pending.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services144-data128-components-audio.md)
- `source`: [Native22H374 make\_level\_map traverses all16 ranges; mapping retained. Bounded real audio tail drain and old-running-state invalidation compiled. Synthetic PONG component identifiers and real Data media capacity runtime staged; no factory database alteration.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services144-data128-components-audio.md)
- `source`: [MobileGestalt adapter and static init compiled; existing services142 kernel/Metal retained. Device effects pending.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services143-mobilegestalt-device-information.md)

## native-category-volume {#native-category-volume}

`implemented`

ç»„ä»¶: `PongPlatform24`.

### ç¡¬ä»¶ä¸ä¾èµ–

- 22H374 AVSystemController and CoreAudio native control ABI
- services144 user audible lock sound and actual integer volume1

### é…ç½®

- One-time native media/ringer low-volume migration; retain full mute and subsequent user volume choices

### æ“ä½œæ­¥éª¤

- Run outside SpringBoard main/dyld callbacks, validate method ABI, require real native readback

### å¼€å‘ç»éªŒ

- Native selector2 scalar order matches driver. The actual endpoint is not muted but runs at1/16 gain.
- drivers/ æ¿çº§é©±åŠ¨æ‹†ä¸º Chengdong-Yu/pong-\* submoduleï¼›æœ¬ area è·¯å¾„ä¸‹çš„æ–‡ä»¶éšå¯¹åº”ä»“åº“è¿å‡ºï¼Œè·¯å¾„åä¸å˜ã€‚

### å®Œæˆæ¡ä»¶

- Native category readback plus audible media and system playback

### å½“å‰èŒƒå›´

- No analog gain/protection/calibration changes, no external competing HAL

### ä¸‹ä¸€æ­¥

- Temporarily boot services146 with modest digital gain and higher native volume defaults

### è¯æ®

- `source`: [Matched curve/runtime compiled; 78 native ringtones present, persistent synthetic component metadata22/17/17/21 saved. Fresh guest OS baseline captured and40MiB changed-band update prepared; no image hashes/comparison.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services146-volume-ringtones-incremental.md)
- `source`: [Native media0.6473/ringer0.2974, physical control1/mute0; user confirms normal but quiet sound. Native pairing/session retained.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services145-native-category-volume.md)
- `source`: [Signed4KiB iPhoneOS runtime compiled; existing services144 kernel, USB pairing and128GB Data retained. Native volume restoration pending device result.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services145-native-category-volume.md)

## native-ringtone-display-wake {#native-ringtone-display-wake}

`implemented`

ç»„ä»¶: `PongPlatform24`.

### ç¡¬ä»¶ä¸ä¾èµ–

- services146 native volume preferences and real PCM/DSP completions
- services146 wake scanout not-submitted and surface timeout logs

### é…ç½®

- Serialized bounded IOAudio2 restart; native ringtone config; CPU/GPU opaque scanout; existing128GB Data/pairing retained

### æ“ä½œæ­¥éª¤

- Compile complete matching kernel/runtime and install only changed OS bands

### å¼€å‘ç»éªŒ

- Ringer native volume0.6763 is nonzero; missing sound not resolved by another global gain boost. Existing78 ringtone resources retained.
- CPU scanout copied source alpha while GPU supplied opaque alpha; idle optional import retention and start/stop Busy window corrected.
- drivers/ æ¿çº§é©±åŠ¨æ‹†ä¸º Chengdong-Yu/pong-\* submoduleï¼›æœ¬ area è·¯å¾„ä¸‹çš„æ–‡ä»¶éšå¯¹åº”ä»“åº“è¿å‡ºï¼Œè·¯å¾„åä¸å˜ã€‚

### å®Œæˆæ¡ä»¶

- Native ringtone selection/decoder and repeated sleep/wake actual audio/display observations

### å½“å‰èŒƒå›´

- No synthetic DSP/GPU completions, analog gain or factory protection changes

### ä¸‹ä¸€æ­¥

- Temporarily boot services147 and read native ringtone/USB/display state

### è¯æ®

- `source`: [Darwin24 kernel and native UI/codec/Metal frontend compiled. Expanded bounded injection configuration matches init and tweak-refresh. Device effect pending.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services147-ringtone-wake.md)

## main-gpu-metal-ringer149 {#main-gpu-metal-ringer149}

`implemented`

ç»„ä»¶: `PongPlatform24`.

### ç¡¬ä»¶ä¸ä¾èµ–

- core6790e7c, AdrenoMetal a0f0287, Adreno740 a9a2cbb
- actual22H374 SBRingerControl method ABI and148 logs

### é…ç½®

- A730/SM8475 ABI1 and22H374 kept; diagnostics opt-in

### æ“ä½œæ­¥éª¤

- Native ringer full selector; &lt;=128KiB optional contig/backoff, advisory unlocked fence polls, async runtime room keeper and pressure releaH‹ÄUVWATAUAVAWHh¡Hìà   HÇE·şÿÿÿH‰XM‹éI‹ğL‹âL‹ùHƒd$0 I‹ H‹X H‹Ëè¾r LL$0E‹‡ø   3ÒH‹ÎÿÓ…Àˆ]  H‹|$0H…ÿ„O  A¾   D‰ugH‹H‹XH‹Ëè|r éê  ƒ}g „  3ÒDB8HL$8èÍ ÇD$8g   H‹H‹XH‹ËèFr H‹ÎÿÓº   J(ÿ§9 H‹øH…À„À  H‹L$(H‰HL‹D$(I‹ÕH‹óÚ& èú H‰GH‰7H‰}¯I‹H‹™È  H‹Ëèíq L‹ÇHT$ I‹ÏÿÓH‹D$ ‹Pğ…Òˆ]  E‹ÆD+@ø‹Hô+ÊAÈ}HL$ èÀŸûÿH‹D$ H‰E—I‹H‹˜Ğ  H‹Ëè™q E3ÀH‹×I‹ÏÿÓ‰E£I‹H‹˜Ğ  H‹Ëèyq E‹ÆH‹×I‹ÏÿÓ‰E§ÇEwÀ°H‹H‹XHH‹ËèUq LMwLD$(A‹ÖH‹ÎÿÓ‹Ew%   ‰E«÷Ew   tƒL$8M“   ºmD$8)E×M)MçEŸ)E÷òM¯òMHÇEÏ ÿÿL‰eÇLMÇE3Àº2  I‹O@ÿÖØ( ƒeg L‹t$ ƒÈÿğAÁFøƒèI‹~èH‹H‹XH‹Ëè°p IVèH‹ÏÿÓH‹|$0H‹H‹XH‹Ëè“p A¾   LMgLD$(A‹ÖH‹ÏÿÓ…À‰ııÿÿë¹W €èd1ûÿèŞ€üÿÌH‹|$0H‹H‹XH‹ËèMp H‹ÏÿÓ3ÀH‹œ$(  HÄà   A_A^A]A\_^]ÃÌÌÌH‹ÄUVWAVAWHh¡Hì   HÇE×şÿÿÿH‰XL‹úH‹ùèxˆüÿH‹Hègıÿ3ÒDB8HM÷èŸÊ ÇE÷   L‰}ÿLM÷E3Àº>  H‹O@ÿ¾×( …ÀuHMgèi½üÿ3Àé"  E3ÉE3ÀAQH‹O@ÿ–×( H‹u'H…öuè€üÿÌHƒeo L‹6M…öuHMoÿˆĞ( ë+I‹H‹X(H‹Ëèco HEoH‰D$ L¯W! E3ÀH‹VI‹ÎÿÓ…ÀyE3ÉAQEAH‹O@ÿ*×( ékÿÿÿH‹H‹˜Ø  H‹Ëèo L‹NL‹EoI‹×H‹ÏÿÓL‰}ßH˜ûÿÿH‰EçHƒeï LMßE3Àº  H‹O@ÿÙÖ( E3ÉAQEAH‹O@ÿÄÖ( A¹  E3À3ÒH‹O@ÿÒ( H‹}oH‹H‹XH‹Ëè n H‹ÏÿÓHMgèE¼üÿ¸   H‹œ$Ğ   HÄ   A_A^_^]ÃÌH™À Ã@SHƒì H‹ÙH‹‰ğ   H…Ét*ÿ•Ñ( …Àt H‹‹ğ   èæüÿH‹ĞH{n HƒÄ [éı³ıÿ3ÀHƒÄ [ÃÌH‹ÄUVWHh¡HìÀ   HÇEßşÿÿÿH‰XH‹ñHƒ=àÖ&  uèq~üÿÌLEw3Ò3ÉÿÏ( …Ày3Àé¤  HMÿåÎ( …ÀxëÇE§g   º   J(ÿ,5 H‹øH…Àuè'~üÿÌH‹EwH‰GH‹UwH‹{Ö& èN H‰GHƒ' H‰}×H‹H‹˜È  H‹Ëètm L‹ÇHUoH‹ÎÿÓH‹Eo‹Pğ…Òy¹W €èN.ûÿÌA¸   D+@ø‹Hô+ÊAÈ}HMoè@›ûÿH‹EoH‰E¿H‹H‹˜Ğ  H‹Ëèm E3ÀH‹×H‹ÎÿÓ‰EËH‹H‹˜Ğ  H‹Ëèúl A¸   H‹×H‹ÎÿÓ‰EÏÇEÓ   E§)E÷M·)MEÇ)EòM×òM'HÇEï ÿÿHÇEç  ÿÿLMçE3Àº2  H‹N@ÿ–Ô( L‹Èº  A¸   H‹N@ÿ~Ô( H‹}H‹H‹XH‹Ëèol H‹ÏÿÓH‹uoƒÉÿğÁNøƒéH‹~èL‹I‹XH‹ËèEl HVèH‹ÏÿÓ¸   H‹œ$à   HÄÀ   _^]ÃHº ÃH‰\$WHì  H‹l¦% H3ÄH‰„$   H‹ùº  HŒ$ğ  ÿ»1 3Û…ÀtQA¹¸  ÇD$ @  LD$03ÒHŒ$ğ  ÿêÌ( H‹ÈèæA  H…ÀtH‹XH‹O@L‹ËE3Àº	  ÿ”Ó( H‹ÈèÀA  H‹Ïèl
  H‹Œ$   H3Ìèt` H‹œ$(  HÄ  _ÃÌÌÌH‹ÄH‰XH‰hH‰pH‰x AVHƒì0I‹ùM‹ğ‹êH‹ÙƒúN…œ   ƒ¹ì    …   M…É„»   Ay=şÿÿu|è¦üÿÿH‹ğH…ÀtoH‹K@DE»E3Éº
  ÿğÒ( H…ÀtTH‹K@DE»E3Éº
  ÿÕÒ( H‹ĞH‹ËèªA  H‹½   H‹ø‰®p  H‹™  H‹Ëè®j H‹×H‹ÎÿÓƒ¦p   ‹ÅëH‹D$`L‹ÏM‹ÆH‰D$ ‹ÕH‹ËèMóüÿH‹\$@H‹l$HH‹t$PH‹|$XHƒÄ0A^ÃèİzüÿÌÌÌÌÌÌÌÌÌÌÌÌÌHƒì(ƒ¹è    t
I‹Ğè  ëè,ÜüÿHƒÄ(ÃÌÌÌÌÌÌÌÌÌÌÌÌÌÌÌ@SHƒì H‹Ùè
ÜüÿƒÉÿ;Áu‹ÁëHƒ=çÒ&  tòH‹Ëèİıÿÿ3ÀHƒÄ [ÃÌÌÌÌÌÌÌÌÌÌÌÌÌH‰\$H‰t$H‰|$AVHƒì M‹ğH…ÒtcH‹zPH‹ Ò& H‹WèsŠ H‹WH‹ŒÒ& ècŠ H‹7H…ötH‹H‹XH‹ËèŒi H‹ÎÿÓH‹ÏÿÚ0 Iƒ& H‹\$0H‹t$8H‹|$@HƒÄ A^ÃèÛyüÿÌÌÌÌÌÌÌÌÌÌÌ@SHƒì H‹ÙèÚúÿÿH…ÀtHƒ `   H‹ËHƒÄ [éhD  ÌÌÌÌÌÌÌÌHì  H‹z£% H3ÄH‰„$ğ  L‹ÒH…ÒtOI‹JA÷ØA¹¸  LD$0À3Ò%€ÿÿ	À  ‰D$ ÿÊ( ƒÉÿH…ÀEL$8‹ÁH‹Œ$ğ  H3Ìè¸] HÄ  Ãè+yüÿÌÌÌÌÌÌÌÌÌÌÌ@SHì  H‹ø¢% H3ÄH‰„$   ƒd$0 I‹ÀH‹ÚM…ÀtTH‹HLD$@A¹¸  ÇD$   3Òÿ†É( H‹ËHT$PH…ÀuH‚º è©YüÿH‹ÃH‹Œ$   H3Ìè*] HÄ  [ÃèœxüÿÌÌÌÌÌÌÌÌÌÌÌÌ@UVWAVAWH‹ìHƒì@HÇEàşÿÿÿH‰\$pM‹ğL‹úH‹ñè–küÿH‹øH…Àu¹@ €èÔ(ûÿÌH‹ H‹XH‹ËèÈg H‹ÏÿÓHƒÀH‰E@E‹ÇHU@I‹ÎèxRşÿH‹U@HMèè’ èEküÿH‹øH…Àu¹@ €èƒ(ûÿÌH‹ H‹XH‹Ëèwg H‹ÏÿÓHƒÀH‰E8E3ÉLE8HÈ¹ HMèèc“ …Àt1H‹E8ƒxğ t'HM8è´—şÿHÑl H‹M8èP´ …À”À¶È‰è   H‹u8AƒÎÿA‹ÆğÁFøAÆ…ÀH‹~èH‹H‹XH‹Ëèôf HVèH‹ÏÿÓHMèèI’ H‹u@A‹ÆğÁFøAÆ…ÀH‹~èH‹H‹XH‹Ëèºf HVèH‹ÏÿÓ3ÀH‹\$pHƒÄ@A_A^_^]ÃÌÌÌÌÌÌÌÌÌÌH‰\$H‰t$WHƒì`I‹ğH‹ùH…Ò„ö   H‹Z`H…Û„ï   ‹Jƒétaƒù…Ä   H‹ÓH‹Ïè%öÿÿH‹O@L‹Ëº
  A¸   ÿ1Î( H…À…˜   3ÒD@8HL$ èØÀ LL$ H‰\$(E3ÀÇD$ @   º?  ëbH‹O@E3Éº
  EA	ÿæÍ( ëH‹O@L‹Èº
  A¸   ÿÌÍ( H;ÃtH…ÀuŞëH‹O@L‹Ëº  A¸	   ÿ¨Í( L‹Ëº  A¸€  H‹O@ÿÍ( Hƒ& H‹t$xH‹\$pHƒÄ`_Ãè÷uüÿÌèñuüÿÌL‰D$SHƒì H‹ÙèÚZıÿH‹T$@LD$0ƒd$0 H‹Ëè³>  H‹K@L‹Èº  A¸	   ÿ/Í( HƒÄ [ÃÌH‹ÄH‰PUVWATAUAVAWHh¡Hìğ   HÇEÇşÿÿÿH‰XH‹`Ÿ% H3ÄH‰EL‹ñE3íL9-D³& …h  D9©è   u
èÈÖüÿéU  ƒ}oÿudƒ}sÿu^WÀóEE3Éº
  EA	H‹I@ÿ¡Ì( H‹ØH…À„  E3ÉLEH‹ĞI‹Îèã;  …ÀtI‹M‰Mo‹EÿÀ‰EsHUoI‹N@ÿ3Ç( ë+H‰UHUH‹I@ÿ7Ì( D‰l$@LD$@H‹UI‹Îè¥=  H‹ØH…Û„·  3ÒDB8HMÏèŞ¾ ÇEÏ   H‰]×LMÏE3Àº>  I‹N@ÿıË( …À„  L‹}ÿM…ÿ„r  I‹?H‰}‡H…ÿuHM‡ÿêÄ( …ÀyèItüÿÌH‹H‹XH‹Ëè½c H‹ÏÿÓL9m‡„4  I‹N@ÿğÇ( H‹Èè0ÛüÿH…ÀM‹åtL‹`@L‰l$@H‹u‡H‹H‹xPH‹Ïèxc HD$@H‰D$0L‰l$(H®K! H‰D$ MOA¿   E‹ÇI‹ÔH‹Îÿ×…Àˆ©  ÿÖÈ( H‹ğH…À„t  H‹|$@H‹H‹ZH‹Ëèc ÇD$(   ÇD$ ÿ  E‹ÏE3ÀH‹ÖH‹ÏÿÓ…Àˆ:  H‹|$@H‹H‹H‹Ëèáb L6±& HK! H‹ÏÿÓI‹^@L‰l$0H‰\$(D‰l$ D‹MsD‹Eoº  H‹ÎÿiÆ( ‹ğH‹ËÿŞÅ( …À„Ø   H‹=ç°& H…ÿtH‹H‹ZH‹Ëèwb H‹ÏÿÓL‰-Ç°& …ö„©   èÚzüÿH‹HèÉıÿHÇE8   L‰e—NÿH‰MŸWÀóE§HÇE·   L‰m¿H‹|$@H‹H‹X H‹Ëèb HUH‹ÏÿÓ…Àx?I‹N@ÿNÆ( H‹ÈèÙüÿH…Àt(I‹N@ÿ7Æ( H‹ÈèwÙüÿL‹ÆE3É‹ÃÊ& H‹H@ÿÉÉ( I‹Îè=WıÿHL$Hèn¯üÿH‹|$@H…ÿtH‹H‹XH‹Ëè¡a H‹ÏÿÓL‰l$@H‹}‡H…ÿtH‹H‹XH‹Ëèa H‹ÏÿÓH‹MH3ÌèjV H‹œ$@  HÄğ   A_A^A]A\_^]ÃÌÌÌÌÌÌÌÌÌÌÌÌÌÌÌ@SHƒì H‹Ùèóúÿè)züÿHƒx( uH‹ËèõÿÿHƒÄ [Ã@SHƒì H‹ÙIÇÁ  ÿÿH‹I@E3Àº  ÿöÈ( H‹ËèÎòÿÿH‹K@E3Éº!  EAdHƒÄ [Hÿ%ÒÈ( ÌÌH‹ÄUVWATAUAVAWH¨¸úÿÿHì  HÇD$xşÿÿÿH‰XH‹›% H3ÄH‰…   E‹øD‰D$0L‹òH‹ù3ÛH…Òu3Àé¥  E3ÉE3Àº
  H‹I@ÿeÈ( H‹ğE3ÉE3ÀAQH‹O@ÿNÈ( I‹ÖH‹,É& èS …À„·  H€² H‰D$@WÀóD$XH‰\$PH‰\$Hfo°= óD$hI‹ÖH‹èÈ& è» H‹ĞHL$@èzI I‹ÖëH‹T$8HL$@èfI H‹T$8LD$8H‹±È& èü€ …À×L‹t$HM…ö„(  M‹nM‹6H…ö„û   L‹Îº
  A¸   H‹O@ÿŠÇ( H…ÀuL‹Îº  D@H‹O@ÿoÇ( D‹ãL‹Îº
  A¸   H‹O@ÿTÇ( L‹øM…ÿ„˜   I‹×H‹Ïè6  H…ÀtdÇD$   A¹¸  L…@  3ÒH‹HÿGÀ( H…Àt>ÇD$   A¹¸  LE€3ÒI‹Íÿ%À( H…ÀtHUHP  ÿ¯& …ÀuD`I‹÷M‹Ïº
  A¸   H‹O@ÿ¼Æ( L‹øE…ä„_ÿÿÿA÷ÜHÀH#ğI‹ÕH‹…Ç& è\ M…ö…İşÿÿD‹|$0HL$@èXêÿÿH…ötzÇ‡ì      L‹Îº  A¸	   H‹O@ÿYÆ( E…ÿt3L‹Îº
  A¸   H‹O@ÿ<Æ( H…ÀuL‹Îº  D@H‹O@ÿ!Æ( L‹ÎE3Àº  H‹O@ÿÆ( ‰Ÿì   »   E3ÉAQEAH‹O@ÿìÅ( A¹  E3À3ÒH‹O@ÿ·Á( ‹ÃH‹   H3ÌèÆR H‹œ$`  HÄ  A_A^A]A\_^]ÃÌÌÌÌÌÌÌÌÌÌÌH‹ÄH‰XH‰hH‰pH‰x AVHƒì BÕI‹éM‹ğ‹úƒøvú  u,H‹5È«& H…öt H‹H‹X0H‹ËèX] L‹ÍM‹Æ‹×H‹ÎÿÓ3ÀëèîıÿH‹\$0H‹l$8H‹t$@H‹|$HHƒÄ A^ÃÌÌÌH‹ÄH‰XH‰pH‰xL‰p AWHƒì I‹øH‹òL‹ùM…Àt	H…Ò„‰   ‹A ÷Ğ¨tHM…Àt(»ÿÿÿH‹ÖH;ûI‹ÏBßD‹ÃAÁàèq›ıÿ‹ÃH4H+øuØH‹\$0H‹t$8H‹|$@L‹t$HHƒÄ A_ÃM…ÀtàA¾ÿÿÿH‹ÖI;şI‹ÏDB÷A‹ŞÁãD‹Ãè—ıÿ;ÃuA‹ÆJ4¶H+øuÏë­èâlüÿÌ3ÒJè{‡ıÿÌÌÌH‰L$SHƒì0HÇD$ şÿÿÿH‹ÙèM   HQ» H‰ƒ£à   ƒ£ä   H‹è  è¨  Hƒ£Ø   ƒÈÿ‰D$@‰D$DH‹D$@H‰ƒà  H‹ÃHƒÄ0[ÃH‹ÄH‰XH‰hH‰p H‰HWHƒì H‹ùèˆ¨üÿ3íHã³ H‰H™³ H‰‡è   Hãl H‰¯   H‰¯  M
H‰¯ø   H‰¯ğ   H‰¯  H‰  H‰‡   Hp³ H‰¯8  H‰¯@  H‰¯0  H‰¯(  H‰¯H  H‰P  H‰‡X  Hğ± H‰¯`  Ç‡h     H‰¯p  H‰¯x  H‰¯€  H‰ˆ  H‰¯¨  H‰¯°  H‰¯¸  H‰¯È  H‰‡À  è“^üÿH‹ğH…ÀtbH‹ H‹XH‹ËèĞZ H‹ÎÿÓH‹\$8HƒÀH‹t$HH‰‡Ğ  ‹ÅH‰‡¨  EH‰‡˜  ‰‡¤  H‹ÇH‰l$0H‰¯  ‰¯   H‹l$@HƒÄ _Ã¹@ €èoûÿÌÌÌ@SHƒì H‹ÙèB÷şÿƒ£P   HH¶ Hƒ£X   H‰H‹ÃHƒÄ [ÃHƒì8HÇD$ şÿÿÿH² H‰è`UşÿHƒÄ8ÃÌÌHƒì8HÇD$ şÿÿÿH² H‰èXX HƒÄ8ÃÌÌH‰\$H‰t$WHƒì H‹±Ø  H÷¸ H‰H‹ùH…ötH‹H‹XH‹ËèÁY º   H‹ÎÿÓHè  Hµ H‰èİ÷şÿH‹ÏH‹\$0H‹t$8HƒÄ _é   ÌÌH‹ÄAVHƒì0HÇ@èşÿÿÿH‰XH‰hH‰pH‰x H‹ñHy± H‰Hƒ¹    t:Hè   è< H‹øH…ÀtH‹H‹YH‹Ëè,Y º   H‹ÏÿÓHƒ¾    uÆL‹¶Ğ  ƒÈÿğAÁFøƒèI‹~èH‹H‹XH‹ËèîX IVèH‹ÏÿÓHÀ  H‰¯ H‰èéRüÿHX  è¤şÿÿH   èËâşÿHè   èfşÿÿH‹ÎH‹\$@H‹l$HH‹t$PH‹|$XHƒÄ0A^éweıÿÌÌÌÌÌÌÌÌÌÌÌÌÌÌÌH‰\$WHƒì ‹úH‹Ùè şÿÿ@öÇtH‹Ë@öÇuè8Wüÿë
º8   èêúÿH‹ÃH‹\$0HƒÄ _ÃÌÌÌÌÌÌÌÌÌÌÌÌÌÌH‰\$WHƒì ‹úH‹Ùèôıÿÿ@öÇtH‹Ë@öÇuèèVüÿë
º8   èÌéúÿH‹ÃH‹\$0HƒÄ _ÃÌÌÌÌÌÌÌÌÌÌÌÌÌÌH‰\$WHƒì ‹úH‹Ùè¬(  @öÇtH‹Ë@öÇuè˜Vüÿë
ºè   è|éúÿH‹ÃH‹\$0HƒÄ _ÃÌÌÌÌÌÌÌÌÌÌÌÌÌÌH‰\$WHƒì ‹úH‹Ùèxıÿÿ@öÇtH‹Ë@öÇuèHVüÿë
ºH  è,éúÿH‹ÃH‹\$0HƒÄ _ÃÌÌÌÌÌÌÌÌÌÌÌÌÌÌH‰\$WHƒì ‹úH‹Ùè˜ıÿÿ@öÇtH‹Ë@öÇuèøUüÿë
ºØ  èÜèúÿH‹ÃH‹\$0HƒÄ _ÃÌÌÌÌÌÌÌÌÌÌÌÌÌÌH‰\$WHƒì HÇ² ‹úH‰H‹Ùèõşÿ@öÇtH‹Ë@öÇuèUüÿë
º`  è‚èúÿH‹ÃH‹\$0HƒÄ _Ã@USVWATAUAVAWHl$ñHì˜   HÇEÏşÿÿÿH‹Ô% H3ÄH‰EÿE·áM‹øD‹êH‹ñ3ÛH…É„´  H9Y@„ª  H‰]ïH‰]÷HMïÿ‰»( ¹   è³TüÿH‰E§H…ÀtH‹ÈèN«şÿL‹ğëL‹óH‹   I‹ƒÃH‹¹È  H‹ÏèöU ‰\$(H‰t$ LMïA¸  PH€C! I‹Îÿ×…À„2  AÇ†è      ‹†   A‰†  Aƒ¦ü    E3ÉE3ÀA‹ÕI‹ÎèÚĞşÿE3íM…ÿ„;  I‹×HM¯èîFüÿfE…ä„é   fD‰m»ŠEwˆE·fD‰e¹HU·HM¿èXµ èYüÿH‹øH…Àu¹@ €è@ûÿÌH‹ H‹XH‹Ëè4U H‹ÏÿÓHƒÀH‰E§HU§HM¿èB· HÏº èºÛ D‹ÀHÀº HM¯è‡¹ûÿH‹U§D‹BğHM¯èv¹ûÿH¬ èŠÛ D‹ÀHp¬ HM¯èW¹ûÿL‹}§ƒÈÿğAÁGøƒèI‹èH‹H‹XH‹Ëè¥T IWèH‹ÏÿÓHM¿è¢´ H‹U¯I‹ÎèVÖşÿL‹}¯ƒÈÿğAÁGøƒèI‹èH‹H‹XH‹Ëè`T IWèH‹ÏÿÓI‹H‹˜à  H‹ËèET E3ÀHU×I‹ÎÿÓWÀóEßHUßI‹N@ÿ_¼( ‹Eç+Eß‰E§‹Eë+Eã‰E«L9®   uH‹E§H‰†¨  Hè   I‹Öèbí  A·Äf÷ØÉ"Mw¶ÑÁâA·ÄĞH   èÒàşÿ‹]…ÛtH‹–   ÿÊHX  èJ” ‰H‹Îè  ¸   ë3ÀH‹MÿH3Ìè‹H HÄ˜   A_A^A]A\_^[]ÃÌÌÌÌÌÌÌH‰\$H‰t$WHƒìPA‹ÁI‹ØH‹òH‹ùH…É„´   Hƒy@ „©   H‹‰Ø  H…É„™   …ÀyH‹I@E3ÉE3Àº  ÿ»( Hƒd$8 D‹ÀƒL$0ÿº   ƒd$( L‹H‹Ø  ƒd$  èü,  H‹Ø  A¹   H‰\$@E3Àƒd$8 ‹Ğƒd$0 ‹ğƒd$( Hƒd$  è	/  …öuH‹H‹™ø  H‹Ëè§R 3ÒH‹ÏÿÓ‹ÆëƒÈÿH‹\$`H‹t$hHƒÄP_ÃÌH…É„|  H‹ÄUWAVHh¡HìÀ   HÇEßşÿÿÿH‰XH‰pH‹ºŒ% H3ÄH‰E7H‹ùHƒy@ „  H‹H‹˜ˆ  H‹Ëè/R H‹ÏÿÓH‹Èè¶ÉüÿL‹ğH…À„ğ  WÀóEçHUçH‹O@ÿ<´( Eçó‡°  H‹×HM·èDyüÿ3öHŸÀ  H…Ût6H9st0H‹ÓHM·è‘üÿH‹ğH…ÛuE3ÀëL‹CE3ÉAQ0I‹N@ÿ¡¹( ëeH‹O@ÿåµ( H‹Èè%ÉüÿE3ÉE3ÀAQ1H‹H@ÿy¹( H‹Èè±‰üÿH‹ØH…Àt/E3ÉL‹@AQ0I‹N@ÿT¹( H‹ÓHM·è˜üÿH‹ğH…Àuè»aüÿÌHU÷H‹MÇÿŒ H…ötH‹ÖHM·èküÿ‹M÷Áá¸VUUU÷é‹ÂÁèĞ‹¬  ;ÑOÊ´  ‰¼  ‹—¨  D‹MïA‹ñ+òÿÎH‹Ÿø   H…ÛtRH‹KH‹[H…Ét?‹‡¼  +‡´  ƒèD‹EëAÿÀÇD$(   ‰D$ D‹Ê‹ÖèvDıÿ‹—¨  +òH…ÛuºD‹MïëèaüÿÌ‹‡´  +‡¼  +EëEó‹UçD+ÊD‹‡¼  D+‡´  DEëÇD$(   ‰D$ I‹ÎèDıÿH‹H‹˜˜  H‹Ëè5P H‹ÏÿÓHM·è.yüÿH‹M7H3ÌèE Lœ$À   I‹[(I‹s0I‹ãA^_]ÃÌÌÌÌÌÌÌÌÌÌÌÌÌÌH‹ÄVWAVHƒì0HÇ@ØşÿÿÿH‰XH‰hH‹ñHs=! HHè.AüÿH‹H‹˜Ø  H‹Ëè³O ƒÏÿD‹ÏE3ÀHT$PH‹ÎÿÓ‹èL‹t$P‹ÏğAÁNøÏ…ÉI‹~èL‹I‹XH‹ËèxO IVèH‹ÏÿÓÇ†”     H‹H‹˜   H‹ËèSO ‹ÕH‹ÎH‹ÃH‹\$XH‹l$`HƒÄ0A^_^HÿàÌÌH‰\$UVWHƒìpH‹…‰% H3ÄH‰D$`H¹è  HcêHƒ§X   H‹Ùƒ§P   H…É„  Hƒy@ „  H‹‰Ø  H…É„ò   èLDıÿH‹‹Ø  L‹ÅE3Éºv  H‹I@ÿ´¶( H‹ÈèDÆüÿH‹ğH…À„½   H‹P@H‹ÏèÜ
ıÿ‹“œ  H‹ÏèúíşÿH‹‹Ø  LD$PWÀA¹   ‹ÕóD$Pè¨%  WÀHT$@óD$@H‹N@ÿŒ°( ‹L$LAƒÈÿ+L$DE‹È‹D$X3Ò+D$PÇD$0   ‰L$(H‹Î‰D$ è?Dıÿ¾   H‰ŸX  ‰·P  H‹›ø   ëH‹KH‹[H…Ét/3Òè¬<ıÿH…Ûuç‹Æë3ÀH‹L$`H3ÌèÔB H‹œ$    HƒÄp_^]Ãè?^üÿÌÌÌH‰\$WHƒì H‹p  ‹úH÷ØMÀL‰D$Ht6H™X  ƒL$@ÿLL$0ƒd$0 LD$@HT$HH‹Ëè  9|$0tHƒ|$H uÑƒÈÿH‹\$8HƒÄ _Ã‹D$@ëïÌÌH…Ét)Hƒy@ t"H‹‰Ø  H…ÉtH‹I@E3ÉE3Àº  Hÿ%"µ( ƒÈÿÃÌÌÌÌÌÌÌÌÌÌÌÌÌÌH…ÉtHƒy@ tH‹‰Ø  H…É…x#  3ÀÃÌ@SHƒì0ƒd$  H‹ÚH…ÉtHƒy@ tH‹‰Ø  H…Ét
E3Éè>$  ëHa:! H‹Ëè>üÿH‹ÃHƒÄ0[ÃÌÌÌÌÌÌÌÌH‹‘Ø  3ÀH…ÒtH‹B@ÃÌÌÌÌÌÌÌÌÌÌÌÌÌH)³ ÃÌÌÌÌÌÌÌÌH©° ÃH‰\$H‰t$WHƒì L‹YI‹ùI‹ğH‹ÚL‹ÑM…ÛtlH‹
H…ÉtjHƒùÿu3ÒA9RvI‹ÓH…Éu
ÿÂA;RrïëOL‹AM…Àu‹A3ÒE‹JA÷ñë	M‹ÓM…ÀuÿÂA;ÑrğL‰‹H‹\$0‰‹AH‹t$8‰HƒÄ _ÃèS\üÿÌèM\üÿÌèG\üÿÌÌÌÌÌÌÌH¡ª ÃÌÌÌÌÌÌÌÌHQ£ ÃÌÌÌÌÌÌÌÌHY§ ÃÌÌÌÌÌÌÌÌH…Ét-Hƒy@ t&H‹‰Ø  H…ÉtH‹I@A¹   IƒÈÿº  Hÿ%^³( ƒÈÿÃÌÌÌÌÌÌÌÌÌÌHù° ÃH‰\$WHƒì E3É3ÒH‹ùEA
è!>ıÿH‹H‹˜  H‹ËèK H‹ÏÿÓH…ÀtH‹Ïè…øÿÿH‹\$0HƒÄ _ÃÌÌÌÌÌÌÌÌÌÌÌÌÌÌH‰\$H‰t$WHƒì H‹¹X  H…ÿt1H‹H‹w@H‹˜x  H‹ËèÃJ H‹ÏÿÓH‹Îÿù­( …Àt	H‹ÎÿŒ­( H‹\$0H‹t$8HƒÄ _ÃÌÌÌÌ@UVWAUAVHƒì0HÇD$ şÿÿÿH‰\$h‹úH‹ñƒ¹   „P  H‹H‹˜ğ  H‹ËèVJ H‹ÎÿÓ‹èƒd$` HX  LD$`‹×è‹Œ D‹t$`Aƒşò‚  A½óÿÿÿE;õvsAƒşôt&Aƒşõ…õ  H‹H‹˜€  H‹ËèûI H‹ÎÿÓéÙ  …íˆÑ  H‹H‹˜P  H‹Ëè×I ‹ÕH‹ÎÿÓ…À„°  H‹H‹˜à  H‹Ëè¶I ‹ÕH‹ÎÿÓé’  …íˆŠ  E;õu…íëH‹H‹˜è  H‹Ëè‡I H‹ÎÿÓÿÈ;è„`  E3ÉE3ÀAQH‹N@ÿ`±( H‹H‹˜   H‹ËèRI D‹ÅHT$pH‹ÎÿÓH‹H‹˜  H‹Ëè2I ‹ÕH‹ÎÿÓH‹øƒ¦˜   H‹H‹™à  H‹ËèI ‹ÕH‹ÎÿÓÇ†˜     MÿÍE;õEéH‹H‹˜Ø  H‹ËèáH D‹ÍL‹ÇHT$pH‹ÎÿÓH‹H‹˜ø  H‹Ëè¿H ‹ÕH‹ÎÿÓE3ÉAyD‹ÇW
H‹N@ÿ°( H‹H‹˜ˆ  H‹ËèH H‹ÎÿÓH‹ÈèÀüÿH…ÀtD‹Ç3ÒH‹H@ÿZ°( H‹E;õu	H‹˜h  ëH‹˜p  H‹ËèNH ‹ÕH‹ÎÿÓH‹t$pƒÈÿğÁFøƒèH‹~èH‹H‹XH‹Ëè!H HVèH‹ÏÿÓH‹\$hHƒÄ0A^A]_^]ÃÌÌÌH‰\$H‰t$WHƒì L‹‰ğ   H‹ù3öëI‹IM‹	H…ÉtqL9A@tÿÆM…ÉuçH‹ÏèòĞüÿH‹\$0H‹t$8HƒÄ _ÃH‹H‹˜ˆ  H‹Ëè¤G H‹ÏÿÓH‹Èè+¿üÿH…ÀtH‹Èè=ıÿH‹H‹™(  H‹ËèxG ‹ÖH‹ÏÿÓ¸   ë¤èáWüÿÌ@SHƒì H‹ÙèJ¹üÿƒøÿuÀë
H‹Ëèùûÿÿ3ÀHƒÄ [ÃÌÌÌÌÌÌÌÌÌL‹ÜWHì€   IÇCÈşÿÿÿI‰[H‹z% H3ÄH‰D$pH‹ùH…É„ì   Hƒy@ „á   Hƒ¹Ø   …Ó   IƒcØ Iƒcà IKØÿ)¬( ¹è   èSEüÿH‹ØH‰D$XH…ÀtH‹Èèn“üÿH{› H‰ë3ÛH‰ŸØ  Hƒd$@ ÇD$8   H‰|$0HD$`H‰D$(ÇD$ B PL4! L:0 º   H‹Ëèí´üÿH‹Ø  A¹    E3Àº6  H‹I@ÿ>®( ƒÈÿ‰D$(‰D$ E3ÉLÑ3! 3ÒH‹Ø  è¿  H‹‡Ø  ë3ÀH‹L$pH3Ìè; H‹œ$˜   HÄ€   _ÃÌÌH‰\$H‰t$WHƒì Iƒ  H‹ùH‹H‹˜ğ  H‹ËèÌE H‹ÏÿÓö‡  ‹ğtƒøÿuH‹H‹˜€  H‹Ëè¥E H‹ÏÿÓë…öxH‹H‹˜   H‹ËèˆE ‹ÖH‹ÏÿÓH‹\$0H‹t$8HƒÄ _ÃÌÌÌÌÌÌÌÌÌÌÌÌÌH‰\$H‰t$WHƒì ‹òH‹ùè?·üÿH‹Ÿø   ë+H‹KH‹[…ötƒ¿    u3Àë¸   ‹Ö‰  èÓ3ıÿH…ÛuĞH‹H‹˜ˆ  H‹Ëè E H‹ÏÿÓH‹Èè‡¼üÿH…Àt
‹ÖH‹Èè 3ıÿH‹O@A¹  E3À3ÒH‹\$0H‹t$8HƒÄ _Hÿ%›¨( ÌÌÌÌÌÌÌÌÌÌÌH‹ÄWHƒì0HÇ@èşÿÿÿH‰XH‰hH‰p H‹êH‹ùH‹H‹˜ğ  H‹Ëè€D H‹ÏÿÓ‹ğ…Àˆ·   H2! H…íHEÕHL$@èÁ5üÿH‹D$@ƒxğ t<H‹H‹˜  H‹Ëè;D LD$@‹ÖH‹ÏÿÓH‹ƒ¿”   t	H‹˜X  ëH‹˜`  ëƒ¿”   tH‹H‹˜à  H‹ËèöC ‹ÖH‹ÏÿÓƒ§”   H‹t$@ƒÈÿğÁFøƒèH‹~èH‹H‹XH‹ËèÃC HVèH‹ÏÿÓH‹\$HH‹l$PH‹t$XHƒÄ0_ÃÌH‰\$H‰t$H‰|$AVHƒì M‹ğH‹ñH…ÒtbHzH…ÿt_H‹H‹˜8  H‹ËèiC H‹WH‹ÎÿÓH‹ø   ëH‹KH‹[H…Ét4º   èü1ıÿH…ÛuäI!H‹\$0H‹t$8H‹|$@HƒÄ A^Ãè™SüÿÌè“SüÿÌèSüÿÌÌÌÌÌÌÌÌÌÌÌÌÌ¸   ÃÌÌÌÌÌÌÌÌÌÌ3ÀHÁÀ  tH‹AÃH‰\$H‰t$H‰|$AVHƒì I‹ğL‹ñH…ÒtEHzH…ÿtBötH‹H‹˜@  H‹Ëè¤B H‹×I‹ÎÿÓ‰G$Hƒ& H‹t$8H‹\$0H‹|$@HƒÄ A^ÃèöRüÿÌèğRüÿÌÌÌÌÌÌÌÌÌÌÌÌÌÌÌÌH‹ÄUVWAVAWH‹ìHƒìPHÇEàşÿÿÿH‰XM‹ğL‹úH‹ùèåEüÿH‹ğH…Àu¹@ €è#ûÿÌH‹ H‹XH‹ËèB H‹ÎÿÓHƒÀH‰EØE‹ÇHUØI‹ÎèÇ,şÿH‹UØHMèèÎl ¾   ‰u8LE8H–¨ HMèè— …Àt	‹E8‰‡œ  3Û!]@LE@H¨¨ HMèèë– AƒÎÿ…Àt9]@tºõÿÿÿH‹ÏèÑóÿÿA;ÆDŞƒeH LEHH ¨ HMèè³– …Àtƒ}H tºôÿÿÿH‹ÏèœóÿÿA;ÆuƒËƒeĞ LEĞH¡¨ HMèè|– …Àtƒ}Ğ tºóÿÿÿH‹ÏèeóÿÿA;ÆuƒËƒeÔ LEÔHš¨ HMèèE– …Àtƒ}Ô tºòÿÿÿH‹Ïè.óÿÿA;ÆuƒË…Ût‹ÓH‹Ïè  HMèè6l H‹uØA‹ÆğÁFøAÆ…ÀH‹~èH‹H‹XH‹Ëè§@ HVèH‹ÏÿÓ3ÀH‹œ$€   HƒÄPA_A^_^]ÃÌÌÌÌH‰\$H‰t$WHƒì I‹øH‹ñH…Òt;ƒz(u!‹B$3B ¨tH‹H‹˜H  H‹ËèH@ H‹ÎÿÓHƒ' H‹\$0H‹t$8HƒÄ _Ãè¦PüÿÌÌÌÌÌÌH‹ÄH‰XH‰hH‰pH‰x AVHƒì H‹H‹ñAŠøD·òH‹˜ğ  H‹Ëèï? H‹ÎÿÓA‹Îº   ‹èÿî¥( @„ÿu*…íx&fƒø tfAƒşquH‹H‹˜   H‹Ëè²? ‹ÕH‹ÎÿÓH‹\$0H‹l$8H‹t$@H‹|$HHƒÄ A^ÃÌÌÌÌÌÌÌÌÌÌÌÌH‰\$H‰l$H‰t$WAVAWHƒì E3ÿH‹òM‰8H‹ùH…Ò„³   AOÿ±¤( fÁèAO$¶Øÿ¤( ŠÓAO
Ñ½ €  f#ÅD¶ÂDDÃA¶Øÿ|¤( H‹—(  ŠË€Éf#ÅD¶ñA‹ïDDóH…Òt7‹JH‹…Étf9NuÁéD:ñtÿÅëßH‹H‹˜(  H‹ËèË> ‹ÕH‹ÏÿÓëH‹H‹˜0  H‹Ëè°> ·VEŠÆH‹ÏÿÓH‹\$@H‹l$HH‹t$PHƒÄ A_A^_ÃÌÌÌÌÌÌÌH‹ÄH‰XH‰hH‰pH‰x AVHƒì McğA‹éH‹ñƒú	uQH‹¹X  H‹H‹˜è  H‹ËèD> H‹ÏÿÓƒøu.H‹†X  ƒ¸”   tÁåº   LcÍA¸   MÎH‹Îèj¯üÿëH‹Îèø¯üÿH‹\$0H‹l$8H‹t$@H‹|$HHƒÄ A^ÃÌÌÌÌÌHƒì(ƒ¹P   uèïşÿHƒÄ(ÃÌÌÌÌÌÌÌÌÌH‹ÄUWAVHh¡HìĞ   HÇE¯şÿÿÿH‰XH‰pH‹ÿw% H3ÄH‰E7H‹ùH‹ÑHMÇèaeüÿL5ÙŒ& ¾   ƒ=ÍŒ&  uI‹Îèï/  ‰5½Œ& HŸ°  L‹_& H‹ÓH‹MÏÿ" ( ƒ=›Œ&  uI‹Îè½/  ‰5‹Œ& D‹´Œ& D‹©Œ& H‹ÓHMÇèÁ¶ıÿóE·E3ÀAPûHM·ÿ¢( ‹ÖHMÇè}}üÿH‹Ïè•/ıÿ…Àtƒ=:Œ&  uI‹Îè\/  ‰5*Œ& ‹XŒ& ëƒ=Œ&  uI‹Îè=/  ‰5Œ& ‹IŒ& HMÇèœ~üÿE3öH—À  H…ÒtL9rtHMÇèÎ{üÿL‹ğëMH‹O@ÿ¿ ( H‹Èèÿ³üÿE3ÉE3ÀAQ1H‹H@ÿS¤( H‹Èè‹tüÿH…ÀtH‹ĞHMÇèŠ{üÿL‹ğH…Àuè­LüÿÌè×?üÿH‹ğH…Àu¹@ €èıúÿÌH‹ H‹XH‹Ëè	< H‹ÎÿÓHƒÀH‰E§ƒ¿¤   tHU§H‹ÏèË»üÿëH—Ğ  HM§è•œûÿH‹]§‹{ğH‹EÇH‹°Ğ   H‹Îè»; ÇD$ $   LM·D‹ÇH‹ÓHMÇÿÖM…ötI‹ÖHMÇèŞzüÿH‹u§ƒÈÿğÁFøƒèH‹~èH‹H‹XH‹Ëèm; HVèH‹ÏÿÓHMÇèÖdüÿH‹M7H3ÌèJ0 Lœ$Ğ   I‹[(I‹s0I‹ãA^_]ÃÌÌH‰\$WHƒì H‹H‹ùH‹˜ˆ  H‹Ëè; H‹ÏÿÓH‹Èèœ²üÿH…ÀtH‹Èès0ıÿH‹\$0HƒÄ _ÃÌÌÌÌÌÌÌÌÌÌÌÌH‰\$H‰t$ WHì   H‹/u% H3ÄH‰„$€   A‹ğH‹ÚH‹ùè¦¬üÿH…Ût9H‹KLD$ º\   ÿíş HŸÀ  H‹ËèöpüÿHL$ ÿóş H‹ĞH‹Ëè`oüÿH…ÿu3ÉëH‹O@ÿ¥( …Àt&H‹ÏèÍçÿÿ…ötH‹O@3ÒDBÿ-¢( H‹O@ÿÓ›( H‹Œ$€   H3Ìè#/ Lœ$   I‹[ I‹s(I‹ã_ÃÌÌÌÌÌÌÌÌÌÌÌÌÌÌH‰\$H‰t$WHƒì H‹òH‹ùH…Òt#H‹ÊèÀ D‹ÀHĞ  H‹ÖèÌ›ûÿƒ§¤   ëÇ¤     HÁĞ  èÍûÿH‹O@A¹  E3À3Òÿx( H‹ÏH‹\$0H‹t$8HƒÄ _éy«üÿÌ@SHƒì H‹Ùèj«üÿH‹ËHƒÄ [éáæÿÿÌÌÌÌÌH…É„›   H‰\$WHƒì@H‹®s% H3ÄH‰D$0H‹ùH‹I@H…Ét_Hƒ¿Ø   tUWÀHT$ óD$ ÿT›( ‹\$(¹-   +\$ ÿ¡( À¹   +Øÿ
¡( H‹Ø  E3À+Øº  D·ËH‹I@ÿÓ ( H‹L$0H3ÌèÆ- H‹\$XHƒÄ@_ÃÌÌÌÌÌÌÌÌÌÌÌƒ¹P   tƒJ é–ªüÿÌÌÌÌÌÌÌÌÌÌÌÌÌÌ@SHƒì H‹ÙèbÊúÿèyQüÿHƒx( uH‹Ëè&íÿÿHƒÄ [ÃÌÌÌÌÌÌÌÌH‰\$H‰t$ UWAVH‹ìHƒì z  H‹ÚH‹ù…  H‹‰Ø  H…É„   H‹I@E3ÉE3Àº  ÿ ( H‹Èè£¯üÿH…À…Ú   H‹‡Ø  H…Àu3öëH‹p@ÿˆ›( H‹Èèx¯üÿH…ÀtH‹@@H;ğ…¦   H‹Ø  HU0ƒÎÿ‰u(‰u,H‹E(H‰‡à  H‹C$H‰E0H‹I@ÿ…Ÿ( H‹U0LE(H‹Ø  è¡  …ÀˆG  öE(„=  H‹Ø  DNLcÀº,  H‹I@ÿZŸ( ƒà<…  H‹E0H‹O@H‰‡à  ÿòœ( H‹ÈèÊ®üÿ¸   éù   {  …á   ƒÎÿ‰u(‰u,9·à  uH‹E(HÁè 9‡ä  „¼   ÿ°œ( H‹Ø  HU(H‹C$H‰E(H‹I@ÿ»( H‹U(E3ÀH‹Ø  èØ  D‹ğ…ÀxE‹M(+à  èoZ ¹D   ‹Øÿ¶( ;Ø}&‹M,+ä  èPZ ¹E   ‹Øÿ—( ;Ø}¹   ë3É‰u0‰u4H‹E0H‰‡à  …É„'ÿÿÿH‹H‹˜   H‹ËèK6 A‹ÖH‹ÏÿÓéÿÿÿH‹ÓH‹ÏèâüÿH‹\$@H‹t$XHƒÄ A^_]ÃÌÌÌÌÌÌÌÌÌÌÌÌH‰\$H‰t$WHƒì HcòH‹ùH…É„³   Hƒy@ „¨   Hƒ¹Ø   „š   H‹H‹˜ğ  H‹ËèË5 H‹ÏÿÓH‹Ø  3Û;ÆL‹Æº  ”ÃE3ÉH‹I@ÿŸ( …Àt\…ÛtXH‹H‹˜è  H‹Ëè‰5 H‹ÏÿÓ…Àt=H‹H‹˜è  H‹Ëèn5 H‹ÏÿÓ;ğ|ÿÎH‹H‹™ø  H‹ËèQ5 ‹ÖH‹ÏÿÓ¸   ë3ÀH‹\$0H‹t$8HƒÄ _ÃÌÌÌÌÌÌÌÌÌÌÌÌÌH‰\$WHƒì HcúH‹ÙH…ÉtEHƒy@ t>H‹‰Ø  H…Ét2A¸   ‹×E‹Èè   …ÀtH‹‹Ø  L‹ÇE3Éº  H‹I@ÿÈœ( ë3ÀH‹\$0HƒÄ _ÃÌÌÌÌÌÌÌÌÌH‰\$H‰l$ VWAVHƒì ‹B A¾   ÷ĞH‹òH‹ùA„ÆtgH‹QH‹ÎèàtıÿHƒ „—   Hƒ „Œ   3Û9_†   H‹GH‹,Øë!M‹ÆH‹ÕH‹Îè#×ÿÿHUM‹ÆH‹Îè×ÿÿH‹mH…íuÚAŞ;_rÈëGH‹ÎèípıÿH‹èH…Àt7M‹ÆHT$PH‹ÎèáÖÿÿM‹ÆHT$HH‹ÎèÑÖÿÿ‹T$PH‹Ï‹\$Hèt ‰I+îuÉH‹\$@H‹l$XHƒÄ A^_^ÃÌÌÌÌÌÌÌHƒìX3ÀH…Ét4H9A@t.H‹‰Ø  H…Ét"L‰D$@DH‰D$8E3À‰D$0‰D$(H‰D$ èÑ  HƒÄXÃÌÌÌÌÌÌÌÌÌÌÌÌHƒì(H…ÉtHƒy@ tH‹‰Ø  H…ÉtM‹E3Àè‘  HƒÄ(ÃH‹ÄWAVAWHƒì@HÇ@ØşÿÿÿH‰XH‰hH‰p ‹êH‹ùE3öH…É„U  L9q@„K  è´6üÿH‹ğHcklog434ms
- 163 real restart/PCM/WRITE\_DONE but audible unlock recovery not confirmed
- native short-sound StopIO ownership audit

### é…ç½®

- Pong SM8475/A730, 22H374 arm64/native4KiB; board.toml and pong\_ipados18\_defconfig; matching per-round kernel/runtime recipes documented in the evidence reference.

### æ“ä½œæ­¥éª¤

- Serialize retained StartIO with last StopIO
- Per-client start/stop ownership lock with real client/user logs
- Drain frozen committed HAL tail up to400ms before physical stop
- Remove only genuinely observed completed admission fences

### å¼€å‘ç»éªŒ

- Darwin24 kernel and matched Turnip compiled;48MiB OS changed bands installed; Fastboot Sending2.332s/Booting10.177s OKAY. Native audio client/tail and GPU stage capture pending.
- drivers/ æ¿çº§é©±åŠ¨æ‹†ä¸º Chengdong-Yu/pong-\* submoduleï¼›æœ¬ area è·¯å¾„ä¸‹çš„æ–‡ä»¶éšå¯¹åº”ä»“åº“è¿å‡ºï¼Œè·¯å¾„åä¸å˜ã€‚

### å®Œæˆæ¡ä»¶

- Actual audible wake and short sounds
- Reduced Busy retries and submission backlog without lost GPU work

### å½“å‰èŒƒå›´

- No lock-sound removal
- No fabricated PCM/fences
- Bounded drain keeps actual mappings until stop returns

### ä¸‹ä¸€æ­¥

- Build and temporarily boot164; capture native client/PCM and GPU phase logs

### è¯æ®

- `source`: [Darwin24 kernel and matched Turnip compiled;48MiB OS changed bands installed; Fastboot Sending2.332s/Booting10.177s OKAY. Native audio client/tail and GPU stage capture pending.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services164-lock-sound-admission.md)

## scheduling-metal-audio-clock165 {#scheduling-metal-audio-clock165}

`implemented`

ç»„ä»¶: `PongPlatform24`.

### ç¡¬ä»¶ä¸ä¾èµ–

- upstream fix/gpu-scheduling-and-metal d6bd3dd complete core merge
- 164 poster scheduler2.3s vs CP8.7-14.5ms
- native audio PCM/DSP/TFA normal-looking but unlock silence confirmed

### é…ç½®

- Pong SM8475/A730, 22H374 arm64/native4KiB; board.toml and pong\_ipados18\_defconfig; matching per-round kernel/runtime recipes documented in the evidence reference.

### æ“ä½œæ­¥éª¤

- Adapt full generic Metal/compiler/cache delta to22H374
- Enable actual Mesa shader-cache and live priority lowering
- Batch physical cache maintenance across fragmented spans
- Restore independent native audio clock adaptation
- Only changed96MiB/12OSbands installed; temporary boot

### å¼€å‘ç»éªŒ

- Darwin24/Rust/Metal/Turnip/codec builds complete;96MiB changed-band installation; Fastboot Sending2.333s/Booting10.172s OKAY; actual device results pending.
- drivers/ æ¿çº§é©±åŠ¨æ‹†ä¸º Chengdong-Yu/pong-\* submoduleï¼›æœ¬ area è·¯å¾„ä¸‹çš„æ–‡ä»¶éšå¯¹åº”ä»“åº“è¿å‡ºï¼Œè·¯å¾„åä¸å˜ã€‚

### å®Œæˆæ¡ä»¶

- Real GPU frames and lower scheduler/cache time
- Audible lock/unlock recovery; actual clock observation

### å½“å‰èŒƒå›´

- A730 remains single-ring admission; A740 two-ring source present in core but not falsely enabled
- No fake fences or cache-coherence shortcuts
- Existing user build scripts preserved
- Data128GB and pairing preserved

### ä¸‹ä¸€æ­¥

- Capture native CoreAudio actual frequency and genuine GPU submissions/slow phases

### è¯æ®

- `source`: [Darwin24/Rust/Metal/Turnip/codec builds complete;96MiB changed-band installation; Fastboot Sending2.333s/Booting10.172s OKAY; actual device results pending.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services165-scheduling-metal-audio-clock.md)

## submit-retirement-publication166 {#submit-retirement-publication166}

`implemented`

ç»„ä»¶: `PongPlatform24`.

### ç¡¬ä»¶ä¸ä¾èµ–

- 165-final real nested-IB FSR80000402/FAR0xe0d4100
- kernel-accepted submit precedes user last\_fence publication
- BO retirement/cache reuse samples last\_fence concurrently

### é…ç½®

- Pong SM8475/A730, 22H374 arm64/native4KiB; board.toml and pong\_ipados18\_defconfig; matching per-round kernel/runtime recipes documented in the evidence reference.

### æ“ä½œæ­¥éª¤

- Serialize actual submission/fence publication with retirement snapshots
- Keep Busy waits outside mutex
- Retain shader cache, single-sample resolve and page batching
- Keep165-final actual native audio clock/conversions

### å¼€å‘ç»éªŒ

- Final166 rebuilt matchedDarwin24/Rust/Metal/Turnip after latest135b0da merge;112MiB changedOS bands installed; actual9216submits without capturedCP/SMMU fault; frame traces reveal CPU handoff overhead.

### å®Œæˆæ¡ä»¶

- Sustained real GPU submissions without SMMU fault
- Audible lock/unlock recovery remains separate observation

### å½“å‰èŒƒå›´

- No false fault recovery or fake fences
- A730 ABI1/actual firmware unchanged
- Data128GB and native USB pairing preserved

### ä¸‹ä¸€æ­¥

- Install matching changed Turnip bands and temporary boot166

### è¯æ®

- `source`: [Final166 rebuilt matchedDarwin24/Rust/Metal/Turnip after latest135b0da merge;112MiB changedOS bands installed; actual9216submits without capturedCP/SMMU fault; frame traces reveal CPU handoff overhead.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services166-submit-retirement-publication.md)

## frame-ownership-pac167 {#frame-ownership-pac167}

`implemented`

ç»„ä»¶: `PongPlatform24`.

### ç¡¬ä»¶ä¸ä¾èµ–

- official GPU,diagnostics and arm64e documents
- core135b0da includes latest main04573c5
- 166 native60/180/300s frame links
- backboardd35.890ms command with actual4.617ms CP execution

### é…ç½®

- Pong SM8475/A730, 22H374 arm64/native4KiB; board.toml and pong\_ipados18\_defconfig; matching per-round kernel/runtime recipes documented in the evidence reference.

### æ“ä½œæ­¥éª¤

- Batch up to64 real retained host-import ownership ranges in one gate/table pass
- Preserve full cache operations and exact coverage before omitting duplicate VA flush
- Record actual synchronization phases and useO3 frontend
- Port upstream nativePAC key source to conditional Darwin24 path
- Read PAC feature registers on every enabledCPU without enabling an unqualified architecture

### å¼€å‘ç»éªŒ

- Darwin24 kernel,Turnip,O3 Metal frontend and matched plugin compiled;96MiB changed OS bands installed.
- Real scanout; no captured CP/SMMU error through5120submits.30216ranges became1793requests/473105us; typical handoff0.3-0.4ms, poster41-267ms backlog remains.8CPUs report address/genericPAC, key-access unprobed. Native audio clock corrected24MHz to19.2MHz; audible wake recovery unresolved.
- drivers/ æ¿çº§é©±åŠ¨æ‹†ä¸º Chengdong-Yu/pong-\* submoduleï¼›æœ¬ area è·¯å¾„ä¸‹çš„æ–‡ä»¶éšå¯¹åº”ä»“åº“è¿å‡ºï¼Œè·¯å¾„åä¸å˜ã€‚

### å®Œæˆæ¡ä»¶

- Actual reduced CPU handoff latency without GPU faults
- PerCPU PAC requirements recorded before anyarm64e enablement
- Audible wake recovery remains separate

### å½“å‰èŒƒå›´

- 22H374 remainsarm64; no claim of arm64e execution
- PAC key access and EL0/EL1 instruction roundtrip not qualified
- No cache skips,fake fences,benchmarks or image hashes
- 128GB Data and working board services preserved

### ä¸‹ä¸€æ­¥

- Continue reducing measured poster inbox/admission/cache latency
- Qualify PAC key access and EL0/EL1 roundtrips before arm64e
- Confirm audible audio recovery after lock

### è¯æ®

- `source`: [Darwin24 kernel,Turnip,O3 Metal frontend and matched plugin compiled;96MiB changed OS bands installed.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services167-frame-ownership-and-pac.md)
- `source`: [Real scanout; no captured CP/SMMU error through5120submits.30216ranges became1793requests/473105us; typical handoff0.3-0.4ms, poster41-267ms backlog remains.8CPUs report address/genericPAC, key-access unprobed. Native audio clock corrected24MHz to19.2MHz; audible wake recovery unresolved.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services167-frame-ownership-and-pac.md)

## local-runtime-integration {#local-runtime-integration}

`implemented`

ç»„ä»¶: `PongPlatform24`.

### ç¡¬ä»¶ä¸ä¾èµ–

- Pong live Android DTã€NothingOSS SM8475æºç ä¸åŒ¹é…22H374 restore

### é…ç½®

- board.tomlã€pong\_ipados18\_defconfig ä¸å¯¹åº”æ¿çº§é…ç½®

### æ“ä½œæ­¥éª¤

- Darwin24/XNU11417ä¸22H374åŸå§‹ç»„ä»¶ï¼Œæ ¼å¼2ç¡¬ä»¶è¾“å…¥ä¸å›ºå®šABIã€‚

### å¼€å‘ç»éªŒ

- services85å®Œæ•´å†…æ ¸ä¸åŒ¹é…è¿è¡Œæ—¶å·²ç¼–è¯‘ï¼Œ96MiB OSæ›´æ–°å·²å®‰è£…ï¼›Fastboot Sending/Bootingå‡OKAYï¼ŒData/SystemOSä¿ç•™ã€‚
- services113: official rootful Procursus/Sileo, genuine iphoneos-arm repository indices and mobile sileolists permissions staged; expanded writable OS and real package configuration required before qualifying installation.

### å®Œæˆæ¡ä»¶

- åœ¨è®¾å¤‡ä¸Šè§‚å¯Ÿè¯¥æ¥å£çš„å®é™…å·¥ä½œç»“æœå¹¶ä¿å­˜å¯¹åº”æ—¥å¿—

### å½“å‰èŒƒå›´

- æ–°ä¸€è½®å¤–è®¾åŠæ€§èƒ½æ•ˆæœä»å¾…è®¾å¤‡åé¦ˆï¼›æ„å»ºè„šæœ¬æœªä¿®æ”¹ã€‚

### ä¸‹ä¸€æ­¥

- è¯»å–æœ¬è½®å¯åŠ¨æ—¥å¿—å¹¶ç»§ç»­å®Œæˆæ¿çº§æ¥å£

### è¯æ®

- `source`: [services127 stages real arm64 rootful ElleKit libraries, native exec composition, maintainer integration and recovery switch; preserves device-generated actual package records, existing Sileo/root helper and DNS. Real tweak execution remains to be observed.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services127-native-audio-rootful.md)
- `source`: [services126 kernel/runtime compiled and full OS installed; Data/SystemOS retained. Temporary Fastboot Sending 2.319s / Booting 10.176s OKAY. Automatic reboot off; actual audio/package installation/performance unconfirmed; native USB backend remains unimplemented.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services126-audio-package-latency.md)
- `source`: [services125 rootful log: real root write/Sileo registration/configuration succeeds but repository DNS fails. services126 adds configd-selected conventional resolver bridge and bounded native name resolution, Data configuration marker and idempotent dpkg state; actual package install unconfirmed.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services126-audio-package-latency.md)
- `source`: [services116ï¼šrootful Sileo dpkg configure å®Œæˆï¼Œå®é™…æ¶æ„ iphoneos-armï¼Œmobile LS proxy æœ‰æ•ˆä¸”è·¯å¾„ /Applications/Sileo.appã€‚çœŸå® APT ç´¢å¼•ä¿ç•™ï¼›åœ¨çº¿åˆ·æ–°æŠ¥ DNS è§£æå¤±è´¥ã€‚å®é™…æ–°åŒ…å®‰è£…ä»å¾…è¯æ®ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services116-runtime-adapters.md)
- `source`: [é¦–å¸§ SwapWait é›¶IDä¸åŸç”Ÿè½®è¯¢è¯­ä¹‰å·²ä¿®å¤ï¼›audiomxd stderræƒé™å›å½’ä¿®å¤ï¼Œ576é¡¹æœåŠ¡ç¼“å­˜ä¸ç‹¬ç«‹plistä¸€è‡´ã€‚è‡ªåŠ¨é‡å¯å®ç°å·²åˆ é™¤ï¼ŒçœŸæœºæ•ˆæœå¾…è§‚å¯Ÿã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services98-first-frame-launch-policy.md)
- `source`: [services97: native en0 SC service/arrival, exact preferences entitlements, real VirtualAudio UID defaults, authorized IOSurface GPU/CPU handoff and actual swap retirement compiled. Device effects remain unconfirmed; base build scripts and Data retained.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services97-native-endpoint-handoff.md)
- `source`: [services90å†…æ ¸ä¸é¢„é“¾æ¥æ‰“åŒ…å®Œæˆï¼Œä¸´æ—¶å¯åŠ¨Sending 2.326s/Booting 6.828så‡OKAYï¼›OS/Data/æ°¸ä¹…bootæœªå†™å…¥ï¼Œå…«æ ¸è°ƒåº¦å’Œå¤–è®¾å®é™…æ•ˆæœå¾…ç¡®è®¤ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services90-gpu-wlan-power-cpu.md)
- `source`: [æœ€ç»ˆåŸç”Ÿå†…æ ¸æ— æœªè§£æç¬¦å·ï¼Œé…å¥—ç”¨æˆ·æ€ä¿ç•™åœ¨æœ¬æœºã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services74-source-audit.md)
- `source`: [Sileo/Procursuså·²æš‚å­˜å¹¶ç­¾åï¼›é™æ€initå·²ç¼–è¯‘ï¼Œç‹¬ç«‹æœ¬æœºDataå€™é€‰ä¸OSå‰¯æœ¬å·²æ›´æ–°ï¼Œæœªå¯åŠ¨æ‰‹æœºã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/sileo.md)
- `source`: [åŸºäºservices81æ—¥å¿—çš„æ¿çº§ä¸è¿è¡Œæ—¶å®é™…ä¿®è¡¥å·²å®Œæ•´ç¼–è¯‘ï¼›è®¾å¤‡æ•ˆæœå¾…ç¡®è®¤ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services82-runtime-performance.md)
- `source`: [æŒ‰å®˜æ–¹å››ä»½æ–‡æ¡£æ ¸å¯¹ä¼ è¾“ã€æœåŠ¡å’ŒDarwin24æ¥å£ï¼Œå®é™…ä¿®è¡¥å·²å®Œæ•´ç¼–è¯‘ï¼Œè®¾å¤‡ç»“æœå¾…ç¡®è®¤ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services83-official-peripherals.md)
- `source`: [æœ¬è½®æ¿çº§æ¥å£ã€æŒ‰é”®å»æŠ–ã€éŸ³é¢‘æ’ä»¶å’Œæ˜¾ç¤ºèµ„æºå¤ç”¨å·²å®Œæ•´ç¼–è¯‘ï¼Œå®é™…åŠŸèƒ½æ•ˆæœå¾…è®¾å¤‡åé¦ˆã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services84-peripheral-interfaces.md)
- `source`: [144MiB OSæ›´æ–°å·²å®‰è£…ï¼›Fastboot Sending 2.316sã€Booting 10.172så‡OKAYï¼Œè®¾å¤‡ç•™åœ¨è¿è¡ŒçŠ¶æ€ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services84-peripheral-interfaces.md)
- `source`: [å·²æŒ‰çœŸå®backboardd IPSä¿®å¤22H374èƒŒå…‰é»˜è®¤æ˜ å°„åˆå§‹åŒ–ï¼Œå¹¶åœ¨çœŸå®UFSæ ¹å·è¡¥é½æ ‡å‡†åŒ¹é…å±æ€§ï¼›å®Œæ•´å†…æ ¸å’Œè¿è¡Œæ—¶å·²ç¼–è¯‘ï¼Œç•Œé¢æ¢å¤å¾…è®¾å¤‡åé¦ˆã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services85-backlight-startup.md)
- `source`: [96MiB OSå†™å…¥å®Œæˆï¼›ä¸´æ—¶å¯åŠ¨Sending 2.322sã€Booting 10.127så‡OKAYï¼Œæ¡Œé¢æ¢å¤å¾…ç”¨æˆ·è§‚å¯Ÿã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services85-backlight-startup.md)
- `source`: [æ˜¾ç¤ºå•è®¾å¤‡ä¿®æ­£ç‰ˆç¼–è¯‘å®Œæˆï¼Œ120MiB OSå·®é‡å®‰è£…å®Œæˆï¼›services87 Sending/Bootingå‡OKAYï¼Œè®¾å¤‡ç•™åœ¨è¿è¡ŒçŠ¶æ€ï¼Œæ¡Œé¢æ¢å¤å¾…ç¡®è®¤ã€‚](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services87-display-recovery.md)
- `source`: [services94 REC shows AppleUserHIDEventDriver waiting about 120 seconds before kernel HID fallback. services95 adds an exact Pong SPMI volume-key personality without IOMatchDefer, retaining native Consumer reports and stock HID rules. Prelink boot image built from the completed Darwin24 kernel; device result pending.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6df109b4b5dc706cac660d4f8210dc911dac/migration/ipados18/services95-hid-driverkit-wait.md)

## cumulative-runtime-pr167 {#cumulative-runtime-pr167}

`implemented`

ç»„ä»¶: `PongPlatform24`.

### ç¡¬ä»¶ä¸ä¾èµ–

- Remote main aaa2d739 packaging and AppCryptex changes
- All accumulated local board/runtime repairs through167
- Pinned public Mesa and metal2vulkan sources

### é…ç½®

- Pong SM8475/A730, 22H374 arm64/native4KiB; board.toml and pong\_ipados18\_defconfig; matching per-round kernel/runtime recipes documented in the evidence reference.

### æ“ä½œæ­¥éª¤

- Preserve existing remote scripts and workflows
- Select required merged recipes in an output-only source overlay
- Prepare the complete compiled Mesa and translator source deltas
- Compile merged frontend, CPU/GPU objects and native userland helpers

### å¼€å‘ç»éªŒ

- Merged native helper/UI/audio/sleep/Sileo/phone/route binaries, frontend,ArmCpu and changed GPU units compiled. Prepared Mesa source reproduces all25 changed source files; current device results remain separately recorded.
- drivers/ ä¸‹ 12 ä¸ªæ¿çº§é©±åŠ¨æ‹†ä¸º Chengdong-Yu/pong-\* submoduleï¼›è·¯å¾„åä¸ç›¸å¯¹ include ä¿æŒä¸å˜ï¼Œpackage.yml å·²æœ‰ submodules: recursiveã€‚

### å®Œæˆæ¡ä»¶

- Reviewable source-only pull request with cumulative WiFi,brightness,input,audio,battery,USB,storage,userland,GPU/Metal and conditional PAC changes

### å½“å‰èŒƒå›´

- No private binaries,firmware,restore images,Data or credentials
- Full hosted build and packaging pipeline not run
- Poster frame backlog and audible wake recovery still unresolved
- Running22H374 remainsarm64

### ä¸‹ä¸€æ­¥

- Review and run the preserved hosted packaging workflow with required local inputs

### è¯æ®

- `source`: [Twelve Chengdong-Yu/pong-\* driver repositories referenced as submodules under drivers/ with original path names.](https://github.com/xz1c/UniXNU-pong/blob/e0ee6d+l H‰HK3ÒÿÄ¼ …Àuÿ¢¼ ·ÈÉ  €…ÀNÈë3É…ÉyèÇ³úÿH‹ÃHƒÄ0[ÃÌH‹ÄAVHƒì0HÇ@èşÿÿÿH‰XH‰hH‰pH‰x L‹ñH‹q(ƒÍÿ‹ÅğÁFøÅ…ÀH‹~èH‹H‹XH‹Ëèuò HVèH‹ÏÿÓI‹v ‹ÅğÁFøÅ…ÀH‹~èH‹H‹XH‹ËèFò HVèH‹ÏÿÓI‹v‹ÅğÁFøÅ…ÀH‹~èH‹H‹XH‹Ëèò HVèH‹ÏÿÓI‹v‹ÅğÁFøÅ…ÀH‹~èH‹H‹XH‹Ëèèñ HVèH‹ÏÿÓI‹v‹ÅğÁFøÅ…ÀH‹~èH‹H‹XH‹Ëè¹ñ HVèH‹ÏÿÓI‹6‹ÅğÁFøÅ…ÀH‹~èH‹H‹XH‹Ëè‹ñ HVèH‹ÏÿÓH‹\$@H‹l$HH‹t$PH‹|$XHƒÄ0A^ÃÌ@SHƒì Hëj H