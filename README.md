# Windows 11 ARM64 on MacBook Pro 14" (2023, `Mac14,9` / `J414s` / M2 Pro)

> **Status: Public Draft (Build & Target Inspection)**
> The active walkthrough in [BUILD-FROM-SOURCE-J414s.md](BUILD-FROM-SOURCE-J414s.md) ends at **non-formatting target inspection**. Automated install/formatting and OOBE steps are held under *Pending Verification* until exact unique-GPT-GUID verification (`UNIQUE_GUID_CHECK=EXACT_MATCH` / `exit 25`) and trusted ARM64 drivers under normal Windows code-integrity checks are verified.

This repository documents how to reproduce every boot, firmware, driver, and WinPE artifact for **`Mac14,9` / `J414s`** (`T6020`, `chip-id=0x6020`, `board-id=0x04`, 16 GB RAM) from your own downloads and pinned upstream sources, without reusing anyone else's backups, partition UUIDs, firmware blobs, or signing keys.

Other Apple Silicon models (including peer `T602x` boards) will be added only after independent hardware verification.

---

## Repository Layout

| Path | Description |
| --- | --- |
| [BUILD-FROM-SOURCE-J414s.md](BUILD-FROM-SOURCE-J414s.md) | Complete build-from-source guide, pinned inputs/hashes, recovered WinPE recipe, local disk config generator, and non-formatting inspection steps |
| [patches/aura.diff](patches/aura.diff) | Local patch on `aurora-silicon/aura` (`cbd9e9ca…`, 9 files, `+264/-35`) adding `J414s` MTP handoff, `T6020` xHCI/MTP aliases, ANS2 mask, and `1024 MiB` chainload limits |
| [patches/mu.diff](patches/mu.diff) | Local patch on `aurora-silicon/mu` (`9b0a3b78…`, 34 lines) adding `T602x` / `J414s` / `J416s` recognition in `AppleNANDStorageDxe.c` |
| [templates/SetupComplete.cmd](templates/SetupComplete.cmd) | Sanitized first-boot verification template (`owner-test.cer` placeholder, CRLF) |

---

## Quick Start

1. Read [BUILD-FROM-SOURCE-J414s.md](BUILD-FROM-SOURCE-J414s.md) from §1 through §4.2.
2. Obtain required external inputs directly from Microsoft and Apple:
   - Windows 11 ARM64 ISO `26300.9457` (SHA-256 `8992f2d2cfd2fa647e579e9eb31fc21f34da8333c29b6170fde17d2ed6623e9c`)
   - macOS `27.3` (`26C62`) restore image (`BuildManifest.plist`: `j414sap`, `ApChipID=0x6020`, `ApBoardID=0x04`)
   - Microsoft WDK / Windows SDK `26100.6584` (ARM64)
3. Check out the pinned upstream revisions and apply the patches in `patches/`:
   - `aurora-silicon/aura`: `cbd9e9ca189c7ddd06eb976729ca4cfac9e267c9` + `patches/aura.diff`
   - `aurora-silicon/mu`: `9b0a3b7820a6f10b6b58f713a8dcfb4f31ed704b` + `patches/mu.diff`
   - `aurora-silicon/Glass`: `06a10b88a44351d3969de2b8c28a2675f243bb10` (clean)
   - `aurora-silicon/aurora-installer`: [`51503e822053ebd0e6e89a215f319ff55c7d8bb7`](https://github.com/aurora-silicon/aurora-installer/commit/51503e822053ebd0e6e89a215f319ff55c7d8bb7) (6 Swift files; `Constants.swift` and `main.swift` are provided verbatim in §2.1)
4. Generate machine-local `config.cmd`, Stage 1, and Stage 2 from **your own** Mac's live disk GUID, partition UUIDs, block size, and byte offsets (§3), keeping `AURORA_ALLOW_FORMAT=0`.
5. Enroll Stage 1 against a dedicated stub macOS volume in paired 1TR (never your main `Macintosh HD`) and run non-formatting target inspection (§4.1–§4.2).

---

## Verification Status

### Verified
- **Reference `Mac14,9` / `J414s` boot** (development test-signing, pre-built driver packages from `2026-12-22`): Windows 11 `26300.9457` desktop boot, right USB-C external keyboard, built-in keyboard and trackpad via MTP handoff, and one-shot `aura-try` staging on a 4096-byte-cluster FAT32 `WINPE` partition.
- **WinPE target gate (5/5 disposable GPT disk tests in ARM64 QEMU, disk SHA-256 unchanged):**
  - Missing `Get-Partition` / PowerShell → `exit 26` (`UNIQUE_GUID_CHECK=MISSING_GET_PARTITION`)
  - Numeric prefix offset → `exit 15`
  - Wrong `DISK_GUID` → `exit 14`
  - Swapped partition type → `exit 23`
  - Non-formatting inspection mode (`AURORA_ALLOW_FORMAT=0`) → `exit 0`

### Pending / Unverified
- **`UNIQUE_GUID_CHECK=EXACT_MATCH` & wrong unique GPT GUID (`exit 25`)** — stock Microsoft Setup `boot.wim` (`26100.9457`) omits `powershell.exe` and `Get-Partition`; requires ADK WinPE PowerShell + `StorageWMI` optional components (or an equivalent read-only ARM64 GPT GUID verifier) tested on a disposable disk.
- **Trusted ARM64 drivers under normal Windows code-integrity checks** — the reference run used `testsigning=Yes` and `nointegritychecks=Yes`.
- **Fresh end-to-end rebuild** from the pinned inputs on a second `Mac14,9` / `J414s`.
- **GPU (`NTAS0024`)** — Mu is configured with `NTASI_GPU_ACPI_HID=24`, which withholds `NTAS0024` at runtime until Stage 2 supplies an authenticated `AGBP` v1 backing pool (`T6020` baseline does not provide it yet).
- **Left USB-C port (`usb-drd1`, `0x60000000`)** — enumeration test pending.
- **Other M-series / `T602x` models** — untested.

---

## Privacy & Redistribution

- **Do not redistribute** Microsoft Windows ISOs/WIMs/WDK packages or Apple IPSW/`.im4p`/`tpmtfw.bin`/Mu-derived firmware binaries.
- **Never commit or publish** private signing keys (`.key`, `.pfx`, `.pem`), ECIDs, serial numbers, raw backups, or machine-specific partition UUIDs.
- Contributions should be scoped cleanly (one topic per PR) and use human `Signed-off-by:` trailers.

## Acknowledgments

Built on top of the work in [aurora-silicon/aura](https://github.com/aurora-silicon/aura), [aurora-silicon/mu](https://github.com/aurora-silicon/mu), [aurora-silicon/Glass](https://github.com/aurora-silicon/Glass), and [aurora-silicon/aurora-installer](https://github.com/aurora-silicon/aurora-installer).
