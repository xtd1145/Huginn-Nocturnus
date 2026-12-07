# 𝓗𝓾𝓰𝓲𝓷𝓷 𝓝𝓸𝓬𝓽𝓾𝓻𝓷𝓾𝓼 — Nikon Z 6II C 1.70 Autoboot Full Firmware

Integrated auto-boot firmware package for **Nikon Z 6II C 1.70** (Z6_2_0170.bin), featuring embedded Z62M ROM auto-boot into DRAM with **EdgeNet 32_focus_144x96+SMLAD+60Hz** (17 layers, 144x96x3, 35,120 bytes).

## Key Highlights

- **Direct ROM Auto-Boot**: Boots the embedded Z62M module directly from ROM into DRAM after CRC & relocation validation — no SD card file required.
- **Safe Bypass**: Place B:\Z62SAFE.TXT on the SD card to bypass the embedded module cleanly (SAFE_BYPASS=12, zero allocations).
- **SD Override**: Place a full B:\Z62APP.BIN on the SD card to override the embedded module.
- **Regression Verified**: 12/12 loader regression checks passed (see loader_regression.json).
- **Container Integrity**: All 5 module CRCs + package CRC + header SHA-1 signature validated; slave & controller modules unchanged.

## Contents

| File | Description |
|---|---|
| Z6_2_0170.bin | Nikon Z 6II C 1.70 autoboot firmware (49,105,920 bytes) |
| CHECKSUMS.txt | SHA-256 checksum (88E64FE34C971530419F30BBDB90A0B41B05A16E17253AFC82442C381B7301D4) |
| integration.manifest.json | Full build, symbol, model & container verification manifest |
| loader_regression.json | 12/12 auto-boot & fail-closed regression report |

## Download

See [Releases](https://github.com/xtd1145/Huginn-Nocturnus/releases) for the packaged zip archive.
