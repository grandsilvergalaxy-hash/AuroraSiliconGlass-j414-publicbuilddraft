# Windows 11 ARM64 on MacBook Pro 14" (2023, `Mac14,9` / `J414s` / M2 Pro) — Build from Source Guide (Public Draft)

This standalone **public draft** explains how another owner of the same hardware can reproduce every boot, firmware, driver, and WinPE artifact from their own downloads and sources, then generate machine-local disk configuration and run **non-formatting target inspection** without reusing anyone else's backups, UUIDs, firmware blobs, or signing keys.

> **Draft Scope:** The active walkthrough in this draft ends at **non-formatting target inspection** (§4.2). Installation, formatting, and OOBE steps (§4.3) are held as *Pending Verification* until the exact-GUID gate (`UNIQUE_GUID_CHECK=EXACT_MATCH` / `exit 25`) and trusted ARM64 drivers under normal Windows integrity checks are verified.

## Supported Hardware

| Model Identifier | Board / SoC | `chip-id` | `board-id` | RAM | Status |
| --- | --- | --- | --- | --- | --- |
| `Mac14,9` (`J414s`) | MacBook Pro 14" (2023), Apple M2 Pro (`T6020`) | `0x6020` | `0x04` | 16 GB | Baseline documented here |

Other M-series Macs (including peer `T602x` models such as `J416s` / `J474s` / `T6021` / `T6022`) will be added only after independent hardware verification.

> **Redistribution & Privacy Rules**
> - Obtain Windows 11 ARM64 installation media directly from Microsoft and macOS restore images (IPSW) directly from Apple. Do not redistribute Microsoft or Apple binaries.
> - Generate your own self-signed test code-signing certificate locally. Never publish `.key`, `.pfx`, or `.pem` files.
> - Never include ECIDs, serial numbers, raw backups, or machine-specific partition UUIDs in public docs, commits, or PRs.

> **Verification Status**
> The reference J414s hardware boot verified Windows 11 `26300.9457` (desktop, right USB-C keyboard, built-in keyboard/trackpad via MTP handoff) using existing signed driver packages built on `2026-12-22` under **development test-signing** (`testsigning=Yes`, `nointegritychecks=Yes`). Two items still require verification before a general public release:
> 1. A completely fresh end-to-end rebuild from the pinned inputs on a second `Mac14,9` / `J414s`.
> 2. Trusted ARM64 driver packages that load under **normal Windows code-integrity checks** (without `testsigning` or `nointegritychecks`).

---

## 1. Prerequisites & Pinned Inputs

Set a clean working directory on your Mac:

```sh
export WORKDIR="$HOME/j414s-windows-build"
mkdir -p "$WORKDIR"/{sources,work,out,certs}
```

### 1.1 External Downloads (Obtain Yourself)

| Input | Pinned Identity | Size / Details | Verification |
| --- | --- | --- | --- |
| **Windows 11 ARM64 ISO** | `Windows11_Client_arm64_en-us_26300_9457.iso` (Microsoft) | `8,528,523,264` B; `install.wim` `26300.9457` (idx `1` Home, `2` Home SL, `3` Pro); `boot.wim` `26100.9457` (idx `1` WinPE, `2` Setup) | SHA-256 `8992f2d2cfd2fa647e579e9eb31fc21f34da8333c29b6170fde17d2ed6623e9c` |
| **macOS Restore Image (IPSW)** | `ProductVersion 27.3`, `ProductBuildVersion 26C62` (Apple) | `BuildManifest.plist`: `DeviceClass=j414sap`, `ApChipID=0x6020`, `ApBoardID=0x04`, `ApSecurityDomain=0x01`, `Mac14,9` in `SupportedProductTypes` (Identities `12` Erase IPSW, `78` Upgrade IPSW, `144` macOS Customer) | Verify extracted `.im4p` digests against `BuildManifest.plist` below |
| ↳ `Firmware/J414S_MtpFirmware.im4p` | Extracted from IPSW | `891,536` B | SHA-256 `3c8ef448f0cb4f2cf00b330c593c5ffef718cec1c210b295ed1e40c2fcbf1dee` · Manifest SHA-384 `91d661ef7f5b29487a37b50930647a0a731532f07faa62b0033225aad996a410ef3a36a81f06b85764cc5c9a6fd805d5` |
| ↳ `Firmware/J414s_Multitouch.im4p` | Extracted from IPSW | `108,733` B → converts to `tpmtfw.bin` (`78,538` B) | `.im4p` SHA-256 `8de5de94eccdc3c3c88b59501671f843c6403d800f820e54354a55427b2fc79b` · Manifest SHA-384 `760737e13247f600ae1fb1b376af754c24e7ea33575049d312450a6b1bb28173c7ec409ccc28b21e96d928af9548d8bb` · Expected `tpmtfw.bin` SHA-256 `0382694f91da21c07752a5de026780f5fa162be3fb0d17964c001ff4480ef8e3` |
| **Windows WDK & SDK (ARM64)** | `wdk-arm64-26100.6584`, `windows-sdk-cpp-26100.6584`, `windows-sdk-cpp-arm64-26100.6584` (Microsoft) | Provides ARM64 `makecat.exe` and WDK public/test certs (`OEM_Root_CA_2017.cer`, `OEM_HAL_Extension_Test_Cert_2017.cer`) | Verify against Microsoft package feeds |

Public WDK certificate fingerprints (for reference):
- `OEM_Root_CA_2017.cer` — SHA-1 `24994193F5805DEBA452AF357DB9C0A6E272BEB3` · SHA-256 `a194f4ce19e836b0d9ba45d633c17ef63842d648dee003fd89a7ad6cfdf97a0a`
- `OEM_HAL_Extension_Test_Cert_2017.cer` — SHA-1 `7074114C75B3AE020B5684971E67BABFFA5DBDCD` · SHA-256 `aa15cddcdd7604b4e230c1eba265f724ba87d8ecb31f4128bc69e8cf5024ecd1`

### 1.2 Pinned Source Repositories & Patches

| Repository | Pinned Commit | Patch Required |
| --- | --- | --- |
| `aurora-silicon/aura` | `cbd9e9ca189c7ddd06eb976729ca4cfac9e267c9` | Apply [`patches/aura.diff`](patches/aura.diff) (SHA-256 `213d28915dd6e037fcecc19c7c7031b9454d238e2d051b6d6eae2b6d16cda197`, 9 files, `+264/-35`) |
| `aurora-silicon/mu` | `9b0a3b7820a6f10b6b58f713a8dcfb4f31ed704b` | Apply [`patches/mu.diff`](patches/mu.diff) (34 lines, `Silicon/Apple/AppleSiliconPkg/Drivers/AppleNANDStorageDxe/AppleNANDStorageDxe.c`) |
| `aurora-silicon/Glass` | `06a10b88a44351d3969de2b8c28a2675f243bb10` | Clean (no patch) |
| `aurora-silicon/aurora-installer` (`AuroraFirmware`) | [`51503e822053ebd0e6e89a215f319ff55c7d8bb7`](https://github.com/aurora-silicon/aurora-installer/commit/51503e822053ebd0e6e89a215f319ff55c7d8bb7) | Six Swift files match byte-for-byte; `Constants.swift` and `main.swift` are separate inputs below |

Verify all 8 Swift source files (6 from `aurora-installer` commit `51503e822053ebd0e6e89a215f319ff55c7d8bb7`, plus `Constants.swift` and `main.swift` provided in §2.1):

| File | Source | SHA-256 |
| --- | --- | --- |
| `Compression.swift` | `aurora-installer` `51503e822053…` | `d7685dec06019a2b72b4ba46db9ee05397f29eb1f870b9436bfa79f9d4f28bd0` |
| `FirmwareDER.swift` | `aurora-installer` `51503e822053…` | `e81a645da23310c7d9735924b613c69e3a16dfebca7bb00c2f5fd71936507046` |
| `FirmwareImage.swift` | `aurora-installer` `51503e822053…` | `fab474d5e5414c5267263c74b998b0a5d2c0341c46cde8508b782c481b22d226` |
| `MultitouchFirmware.swift` | `aurora-installer` `51503e822053…` | `ee623c8ad8e4ec4df90b6ed563f49f36a36d74e1340ea76a14a8245343f32d35` |
| `OrderedFirmwarePlist.swift` | `aurora-installer` `51503e822053…` | `a71489d9bffc68379d5aedea6cefaa69398ac229ce7f71e7542a24b46c5588dc` |
| `Support.swift` | `aurora-installer` `51503e822053…` | `b8a73e306b2a657be06c9f8f57ceda787b70c2e85b839a6087718f25a85833de` |
| `Constants.swift` | Separate input (§2.1; absent from `51503e822053…`) | `dbbe0b51aa8ff1d726710e1327b9bb5a879ee5c000b21c16e4bddeeaf51eddc6` |
| `main.swift` | Separate wrapper (§2.1; save without path comment) | `1b5c441ed167ba12c599955836c42900850e62426ceeb96a723cbc2449963b09` |

### 1.3 Host Toolchain Versions (Reference macOS Build Environment)

- macOS `27.3` (`26C62`)
- Apple clang `21.0.0` (CommandLineTools), Apple Swift `6.4.4`
- Homebrew LLVM/Clang `23.1.8` & Homebrew LLD `23.1.8`
- `rustc` / `cargo` `1.100.1` (`~/.cargo/bin`)
- Python `3.9.6` (system) and Python `3.12.16` (`mu` `.venv-native`)
- `wimlib-imagex` `1.14.5`, `qemu-system-aarch64` `11.2.0`
- `osslsigncode` `2.16` (OpenSSL `4.1.1`), GNU `mtools` (`mcopy`) `4.0.50`, `dosfstools` (`mkfs.fat`)

### 1.4 Required Source Patches Summary

- **`mu.diff`** (`Silicon/Apple/AppleSiliconPkg/Drivers/AppleNANDStorageDxe/AppleNANDStorageDxe.c`): adds `SILICON_PLATFORM` `6020`/`6021`/`6022`, compatible strings `t6020`/`t6021`/`t6022`, and board compatibles `j414`/`j416` to the `T603x` hardware-discovery branch.
- **`aura.diff`** (9 files, applies to `cbd9e9ca189c7ddd06eb976729ca4cfac9e267c9`):
  - `rust/src/chainload.rs`: raises file-size/read-budget limits from `256`/`512` MiB to `1024` MiB so `aurora-v2-mu-winpe.fd` (`~799 MiB`) loads cleanly.
  - `src/hv/windows/hv_platform.c`: enables `.supports_mtp_handoff = true` and `.standalone_board_prep = true` on `T6020`.
  - `src/hv/windows/mtp_handoff.{c,h}`: adds the `J414s` (`Mac14,9`, `T6020`, `board_id = 0x04`, `dart_sid = 1`, `iop,ascwrap-v4`) profile, `hv_windows_mtp_reserve_carveout()`, and diagnostic logging.
  - `src/hv/windows/hv.c`: enables `HV_WINDOWS_MTP` on `T6020`, maps high-DRAM carveouts minus TZ carveouts, maps the MTP staging alias (`0x1800000 -> 0x10020000000`), maps xHCI aliases (`XHC1`: `0x60000000 -> 0xb02280000`, `XHC2`: `0x61000000 -> 0xf02280000`), masks absent ANS2 `UNKNOWN_CTRL` (`+0x24008`), skips absent `/arm-io/spi3`, and falls back without built-in MTP on standalone handoff failure.
  - `src/hv/windows/hv_exc.c`, `hv_logstrip.c`, `hv_vgic.c`, `src/payload.c`: standalone `T602x` transient SError clearing, `M mtp-handoff:` log-strip retention, live-CPU vGIC sizing, and reserving the MTP carveout before loading large `winmu` payloads.

---

## 2. Generate Each Artifact from Source

### 2.1 Convert J414s Multitouch Firmware (`tpmtfw.bin`)

Place the 6 `AuroraFirmware` Swift files from `aurora-silicon/aurora-installer` commit `51503e822053ebd0e6e89a215f319ff55c7d8bb7` in `$WORKDIR/work/afw/`, then save these two separate files verbatim (with no extra header/path comment so their SHA-256 hashes match §1.2):

`$WORKDIR/work/afw/Constants.swift` (`56` B, SHA-256 `dbbe0b51aa8ff1d726710e1327b9bb5a879ee5c000b21c16e4bddeeaf51eddc6`):

```swift
let segmentBytes = 16 << 20
let maxFileBytes = 64 << 20
```

`$WORKDIR/work/afw/main.swift` (`561` B, SHA-256 `1b5c441ed167ba12c599955836c42900850e62426ceeb96a723cbc2449963b09`):

```swift
import Foundation
let inputURL = URL(fileURLWithPath: CommandLine.arguments[1])
let outDir = URL(fileURLWithPath: CommandLine.arguments[2])
let data = try Data(contentsOf: inputURL)
let result = try MultitouchFirmware.convert(data, machine: "j414s")
for (name, bytes) in result.sorted(by: { $0.key < $1.key }) {
    let dest = outDir.appendingPathComponent(name)
    try FileManager.default.createDirectory(at: dest.deletingLastPathComponent(), withIntermediateDirectories: true)
    try bytes.write(to: dest)
    print("OUTPUT \(name) \(bytes.count) bytes")
}
```

Compile and convert:

```sh
swiftc -O "$WORKDIR/work/afw/"*.swift -o "$WORKDIR/work/convert-tpmtfw"
"$WORKDIR/work/convert-tpmtfw" "$WORKDIR/work/J414s_Multitouch.im4p" "$WORKDIR/work/fw-out/"
shasum -a 256 "$WORKDIR/work/fw-out/"**/tpmtfw.bin
# Expect: 0382694f91da21c07752a5de026780f5fa162be3fb0d17964c001ff4480ef8e3
```

### 2.2 Generate Local Test Certificate & Build/Sign ARM64 Driver Packages

> **Development vs. Production Signing:** The steps below create a **local development test certificate** that requires `testsigning=Yes` and `nointegritychecks=Yes` in BCD. For a public rebuild running under normal Windows code-integrity checks, replace these with trusted/properly signed ARM64 driver packages and verify they load without test-signing enabled.

Create your own local self-signed code-signing keypair and PKCS#12 bundle (`$WORKDIR/certs/owner-test.pfx` + public `$WORKDIR/certs/owner-test.cer`). Record its uppercase SHA-1 thumbprint without colons as `<OWNER_TEST_CERT_SHA1>`:

```sh
openssl req -x509 -newkey rsa:2048 -nodes \
  -keyout "$WORKDIR/certs/owner-test.key" \
  -out "$WORKDIR/certs/owner-test.pem" -days 3650 \
  -subj "/CN=Aurora Silicon J414s Local Test Cert" \
  -addext "extendedKeyUsage=codeSigning"
openssl x509 -in "$WORKDIR/certs/owner-test.pem" -outform DER -out "$WORKDIR/certs/owner-test.cer"
openssl pkcs12 -export -out "$WORKDIR/certs/owner-test.pfx" \
  -inkey "$WORKDIR/certs/owner-test.key" -in "$WORKDIR/certs/owner-test.pem" -passout pass:
openssl x509 -inform DER -in "$WORKDIR/certs/owner-test.cer" -noout -fingerprint -sha1
```

Build the required ARM64 drivers from `Glass` (`06a10b88…`) using `Glass/drivers/<Name>/build-macos.sh`, then generate SHA-256 `.cat` catalogs with ARM64 `makecat.exe` (inside QEMU ARM64 WinPE) and sign each catalog with `osslsigncode`:

```sh
osslsigncode sign -pkcs12 "<PFX>" -pass "" -h sha256 \
  -n "Aurora Silicon <Package> catalog" \
  -in "<Package>.cat.unsigned" -out "<Package>.cat"
osslsigncode verify -catalog "<Package>.cat" -in "<Package>.sys"   # or .dll for aic-hal
```

| Package | Reference `DriverVer` | Staging Path on `WINSRC` | Signed With |
| --- | --- | --- | --- |
| `AppleNvme` | `0.25.0.0` (`12/14/2026`) | `aurora/drivers/AppleNvme/` (+ injected into `boot.wim` idx `2`) | Owner test PFX |
| `aic-hal` (`HalExtAppleInterruptController.dll`) | `1.0.0.9` (`12/15/2026`) | `aurora/drivers/aic-hal/` | `OEM_HAL_Extension_Test_Cert_2017.pfx` |
| `AppleTso` (`AppleTso.sys`) | — | `aurora/drivers/AppleTso/` | Owner test PFX (loaded under `testsigning`) |
| `AppleMtpHid` | `0.2.17.0` (`12/17/2026`) | `aurora/drivers/pnp/AppleMtpHid/` (+ patched into WIMs) | Owner test PFX |
| `AppleSmcGpio` | `0.7.8.0` (`12/10/2026`) | `aurora/drivers/pnp/AppleSmcGpio/` (+ patched into WIMs) | Owner test PFX |
| `AppleAopSensors` | `1.0.356.210` (`12/23/2026`) | `aurora/drivers/pnp/AppleAopSensors/` | Owner test PFX |
| `AppleDisplay` | `0.8.8.0` (`12/07/2026`) | `aurora/drivers/pnp/AppleDisplay/` | Owner test PFX |
| `AppleKbdBacklight` | `0.2.2.0` (`12/17/2026`) | `aurora/drivers/pnp/AppleKbdBacklight/` | Owner test PFX |
| `ApplePmp` | `1.0.9.0` (`12/18/2026`) | `aurora/drivers/pnp/ApplePmp/` | Owner test PFX |
| `AppleSerial` | `0.2.0.0` (`08/01/2026`) | `aurora/drivers/pnp/AppleSerial/` | Owner test PFX |
| `AppleSmcBattery` | `0.5.2.0` (`12/07/2026`) | `aurora/drivers/pnp/AppleSmcBattery/` | Owner test PFX |
| `AppleSmcButtons` | `0.4.3.0` (`12/16/2026`) | `aurora/drivers/pnp/AppleSmcButtons/` | Owner test PFX |
| `AppleSmcSensors` | `1.0.6.0` (`12/14/2026`) | `aurora/drivers/pnp/AppleSmcSensors/` | Owner test PFX |
| `AppleTypeC` | `0.3.4.5` (`12/18/2026`) | `aurora/drivers/pnp/AppleTypeC/` | Owner test PFX |

*(Optional: `AppleSdHost` `0.51.0.0` is excluded from the baseline because it lacks a signed `.cat`.)*

### 2.3 WinPE Media Recipe (`boot.wim`, `install.wim`, `winpe-bcd-patched`)

Mount your Microsoft ISO read-only and copy `sources/boot.wim`, `sources/install.wim`, `efi/`, `boot/`, and `efi/microsoft/boot/bcd` into `$WORKDIR/work/`:
- `$WORKDIR/work/iso-boot-tree/{efi,boot}`
- `$WORKDIR/work/boot.wim` (writable copy)
- `$WORKDIR/work/install.wim` (writable copy)
- `$WORKDIR/work/winpe-bcd-patched` (writable copy of `efi/microsoft/boot/bcd`)

#### Step A — Inject WinPE Launcher & `AppleNvme` into `boot.wim` Index 2

Create `$WORKDIR/work/winpe/winpeshl.ini` (**CRLF line endings**):

```ini
[LaunchApps]
X:\Windows\System32\cmd.exe, /c X:\Windows\System32\aurora-j414s-install.cmd
```

Create `$WORKDIR/work/winpe/aurora-j414s-install.cmd` (**CRLF line endings**). This template **starts in non-formatting inspection mode by default** (`AURORA_ALLOW_FORMAT=0`, `FORMAT_ESP=0`): it displays detected disks, volumes, and `config.cmd` values, logs them to `WINSRC\aurora\results\`, and leaves a WinPE command shell open until you explicitly set `AURORA_ALLOW_FORMAT=1` in `config.cmd`:

```bat
@echo off
rem SPDX-License-Identifier: MIT
rem Aurora Silicon J414s WinPE Installer (safe non-formatting default).
setlocal EnableExtensions EnableDelayedExpansion

set "XLOG=X:\aurora-install.log"
set "SRC="
set "RESDIR="
set "ESP_DRV=S:"
set "WIN_DRV=W:"
set "TARGET_DISK="
set "ESP_PART="
set "WIN_PART="
set "WIM_INDEX=3"
set "AURORA_ALLOW_FORMAT=0"
set "FORMAT_ESP=0"
set "ERR=0"

echo === Aurora J414s WinPE Installer === >"%XLOG%"
call :main >>"%XLOG%" 2>&1
set "ERR=!ERRORLEVEL!"

if not "%RESDIR%"=="" (
    copy /y "%XLOG%" "%RESDIR%\install.log" >nul 2>&1
    echo !ERR!>"%RESDIR%\install.result"
)

echo [AURORA] exit !ERR!
if "!AURORA_ALLOW_FORMAT!"=="1" (
    if not "!ERR!"=="0" ping -n 21 127.0.0.1 >nul
    wpeutil shutdown
) else (
    echo [AURORA] Safe mode ^(AURORA_ALLOW_FORMAT!=1^). Leaving shell open.
    cmd.exe /k
)
exit /b !ERR!

:log
echo [AURORA] %*
echo [AURORA] %* >con
exit /b 0

:main
wpeinit
if exist "X:\Windows\System32\certutil.exe" if exist "X:\aurora\certs\owner-test.cer" (
    X:\Windows\System32\certutil.exe -addstore Root "X:\aurora\certs\owner-test.cer"
    X:\Windows\System32\certutil.exe -addstore TrustedPublisher "X:\aurora\certs\owner-test.cer"
)
if exist "X:\aurora\drivers\AppleNvme\AppleNvme.inf" (
    drvload.exe "X:\aurora\drivers\AppleNvme\AppleNvme.inf"
)
for /L %%T in (1,1,10) do (
    if "!SRC!"=="" for %%D in (C D E F G H I J K L M N O P Q R S T U V W Y Z) do (
        if "!SRC!"=="" if exist "%%D:\aurora\config.cmd" if exist "%%D:\aurora\install.wim" set "SRC=%%D:"
    )
    if "!SRC!"=="" ping -n 3 127.0.0.1 >nul
)
if "!SRC!"=="" (
    call :log ERROR: Could not locate WINSRC with \aurora\config.cmd and \aurora\install.wim
    echo list volume | diskpart.exe
    exit /b 10
)
set "RESDIR=!SRC!\aurora\results"
if not exist "!RESDIR!" mkdir "!RESDIR!"
if /I "!SRC!"=="!ESP_DRV!" set "ESP_DRV=Q:"
if /I "!SRC!"=="!WIN_DRV!" set "WIN_DRV=V:"

call "!SRC!\aurora\config.cmd"
call :log Configured DISK_GUID=!DISK_GUID!
call :log Configured ESP_GUID=!ESP_GUID! ESP_OFFSET_BYTES=!ESP_OFFSET_BYTES!
call :log Configured WINDOWS_GUID=!WINDOWS_GUID! WINDOWS_OFFSET_BYTES=!WINDOWS_OFFSET_BYTES!
call :log WIM_INDEX=!WIM_INDEX! AURORA_ALLOW_FORMAT=!AURORA_ALLOW_FORMAT! FORMAT_ESP=!FORMAT_ESP!
echo list disk | diskpart.exe
echo list volume | diskpart.exe

if "!DISK_GUID!"=="" ( call :log ERROR: DISK_GUID missing & exit /b 11 )
if "!ESP_GUID!"=="" ( call :log ERROR: ESP_GUID missing & exit /b 18 )
if "!WINDOWS_GUID!"=="" ( call :log ERROR: WINDOWS_GUID missing & exit /b 19 )
if "!ESP_OFFSET_BYTES!"=="" ( call :log ERROR: ESP_OFFSET_BYTES missing & exit /b 12 )
if "!WINDOWS_OFFSET_BYTES!"=="" ( call :log ERROR: WINDOWS_OFFSET_BYTES missing & exit /b 13 )

rem --- Resolve exact target disk (token equality, never substring/prefix) ---
for /L %%K in (0,1,7) do if "!TARGET_DISK!"=="" (
    (echo select disk %%K & echo detail disk) >"X:\dp-disk.txt"
    diskpart.exe /s "X:\dp-disk.txt" >"X:\dp-disk-out.txt" 2>&1
    for /f "usebackq tokens=1,2,*" %%A in ("X:\dp-disk-out.txt") do (
        if /I "%%A %%B"=="Disk ID:" (
            if /I "%%C"=="{!DISK_GUID!}" set "TARGET_DISK=%%K"
            if /I "%%C"=="!DISK_GUID!" set "TARGET_DISK=%%K"
        )
    )
)
if "!TARGET_DISK!"=="" (
    call :log ERROR: No disk matched exact DISK_GUID=!DISK_GUID!
    exit /b 14
)

rem --- Resolve exact partitions by full-token byte offset (reject numeric prefixes) ---
set "ESP_TYPE="
set "WIN_TYPE="
set "ESP_VOL="
set "WIN_VOL="
for /L %%P in (1,1,16) do (
    (echo select disk !TARGET_DISK! & echo select partition %%P & echo detail partition) >"X:\dp-part.txt"
    diskpart.exe /s "X:\dp-part.txt" >"X:\dp-part-out.txt" 2>&1
    set "CUR_OFF="
    set "CUR_TYPE="
    set "CUR_VOL="
    for /f "usebackq tokens=1-4" %%A in ("X:\dp-part-out.txt") do (
        if /I "%%A %%B %%C"=="Offset in Bytes:" set "CUR_OFF=%%D"
        if /I "%%A"=="Type" if "%%B"==":" set "CUR_TYPE=%%C"
        if /I "%%A"=="Type:" set "CUR_TYPE=%%B"
        if /I "%%A"=="*" if /I "%%B"=="Volume" set "CUR_VOL=%%A %%B %%C %%D"
    )
    if defined CUR_OFF (
        if "!CUR_OFF!"=="!ESP_OFFSET_BYTES!" (
            set "ESP_PART=%%P"
            set "ESP_TYPE=!CUR_TYPE!"
            set "ESP_VOL=!CUR_VOL!"
        )
        if "!CUR_OFF!"=="!WINDOWS_OFFSET_BYTES!" (
            set "WIN_PART=%%P"
            set "WIN_TYPE=!CUR_TYPE!"
            set "WIN_VOL=!CUR_VOL!"
        )
    )
)

call :log Resolved TARGET_DISK=!TARGET_DISK! ^(exact DISK_GUID=!DISK_GUID!^)
call :log Resolved ESP_PART=!ESP_PART! OFFSET=!ESP_OFFSET_BYTES! TYPE=!ESP_TYPE! VOL=!ESP_VOL!
call :log Resolved WIN_PART=!WIN_PART! OFFSET=!WINDOWS_OFFSET_BYTES! TYPE=!WIN_TYPE! VOL=!WIN_VOL!

if "!ESP_PART!"=="" ( call :log ERROR: No partition matched exact ESP_OFFSET_BYTES=!ESP_OFFSET_BYTES! & exit /b 15 )
if "!WIN_PART!"=="" ( call :log ERROR: No partition matched exact WINDOWS_OFFSET_BYTES=!WINDOWS_OFFSET_BYTES! & exit /b 16 )
if "!ESP_PART!"=="!WIN_PART!" ( call :log ERROR: ESP_PART and WIN_PART matched the same partition & exit /b 17 )

rem --- Verify exact GPT partition type GUIDs ---
if /I not "!ESP_TYPE!"=="c12a7328-f81f-11d2-ba4b-00a0c93ec93b" (
    call :log ERROR: ESP_PART !ESP_PART! type !ESP_TYPE! is not EFI System Partition ^(c12a7328-f81f-11d2-ba4b-00a0c93ec93b^)
    exit /b 23
)
if /I not "!WIN_TYPE!"=="ebd0a0a2-b9e5-4433-87c0-68b6b72699c7" (
    call :log ERROR: WIN_PART !WIN_PART! type !WIN_TYPE! is not Microsoft Basic Data ^(ebd0a0a2-b9e5-4433-87c0-68b6b72699c7^)
    exit /b 24
)

rem --- Require exact GPT unique partition GUIDs + offsets (fail closed) ---
set "GUID_CHECK=MISSING_GET_PARTITION"
set "PS=%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe"
if exist "!PS!" (
    "!PS!" -NoProfile -Command "if (-not (Get-Command Get-Partition -ErrorAction SilentlyContinue)) { exit 26 }; $d=!TARGET_DISK!; $ep=Get-Partition -DiskNumber $d -PartitionNumber !ESP_PART!; $wp=Get-Partition -DiskNumber $d -PartitionNumber !WIN_PART!; Write-Host ('ESP_ACTUAL=' + $ep.Guid + ' OFFSET=' + $ep.Offset); Write-Host ('WIN_ACTUAL=' + $wp.Guid + ' OFFSET=' + $wp.Offset); if (($ep.Guid.Trim('{}') -ieq '!ESP_GUID!') -and ([string]$ep.Offset -eq '!ESP_OFFSET_BYTES!') -and ($wp.Guid.Trim('{}') -ieq '!WINDOWS_GUID!') -and ([string]$wp.Offset -eq '!WINDOWS_OFFSET_BYTES!')) { exit 0 } else { exit 25 }"
    set "PS_RC=!ERRORLEVEL!"
    if "!PS_RC!"=="0" (
        set "GUID_CHECK=EXACT_MATCH"
    ) else if "!PS_RC!"=="26" (
        set "GUID_CHECK=MISSING_GET_PARTITION"
    ) else (
        set "GUID_CHECK=MISMATCH"
    )
) else (
    call :log NOTE: PowerShell / Get-Partition absent in this WinPE image; unique GPT partition GUID verification cannot complete.
)
call :log Target verification summary: DISK=!TARGET_DISK! ESP_PART=!ESP_PART! WIN_PART=!WIN_PART! UNIQUE_GUID_CHECK=!GUID_CHECK!

if not "!AURORA_ALLOW_FORMAT!"=="1" (
    call :log Non-formatting inspection mode active. Review resolved targets above before enabling formatting.
    exit /b 0
)

if not "!GUID_CHECK!"=="EXACT_MATCH" (
    if "!GUID_CHECK!"=="MISSING_GET_PARTITION" (
        call :log ERROR: Get-Partition / PowerShell missing; UNIQUE_GUID_CHECK=!GUID_CHECK!. Refusing to format.
        exit /b 26
    )
    call :log ERROR: Exact GPT unique partition GUID or offset mismatch ^(UNIQUE_GUID_CHECK=!GUID_CHECK!^). Refusing to format.
    exit /b 25
)

set "ESP_LTR=!ESP_DRV:~0,1!"
set "WIN_LTR=!WIN_DRV:~0,1!"
if "!FORMAT_ESP!"=="1" (
    (echo select disk !TARGET_DISK! & echo select partition !ESP_PART! & echo set id=c12a7328-f81f-11d2-ba4b-00a0c93ec93b override & echo format fs=fat32 quick label="WINESP" & echo assign letter=!ESP_LTR! & echo select partition !WIN_PART! & echo format fs=ntfs quick label="WINDOWS" & echo assign letter=!WIN_LTR!) >"X:\dp-format.txt"
) else (
    (echo select disk !TARGET_DISK! & echo select partition !ESP_PART! & echo assign letter=!ESP_LTR! & echo select partition !WIN_PART! & echo format fs=ntfs quick label="WINDOWS" & echo assign letter=!WIN_LTR!) >"X:\dp-format.txt"
)
diskpart.exe /s "X:\dp-format.txt" || exit /b 20

dism.exe /Apply-Image /ImageFile:"!SRC!\aurora\install.wim" /Index:!WIM_INDEX! /ApplyDir:!WIN_DRV!\ || exit /b 30
dism.exe /Image:!WIN_DRV!\ /Add-Driver /Driver:"!SRC!\aurora\drivers\AppleNvme\AppleNvme.inf" /ForceUnsigned || exit /b 40
if exist "!SRC!\aurora\drivers\pnp" dism.exe /Image:!WIN_DRV!\ /Add-Driver /Driver:"!SRC!\aurora\drivers\pnp" /Recurse /ForceUnsigned || exit /b 41
copy /b /y "!SRC!\aurora\drivers\aic-hal\HalExtAppleInterruptController.dll" "!WIN_DRV!\Windows\System32\HalExtAppleInterruptController.dll" || exit /b 42
if exist "!SRC!\aurora\drivers\AppleTso\AppleTso.sys" copy /b /y "!SRC!\aurora\drivers\AppleTso\AppleTso.sys" "!WIN_DRV!\Windows\System32\drivers\AppleTso.sys" || exit /b 43

reg.exe load HKLM\OFFSYS "!WIN_DRV!\Windows\System32\config\SYSTEM" || exit /b 44
reg.exe add "HKLM\OFFSYS\ControlSet001\Control\OSExtensionDatabase\VEN_APPL&DEV_0008" /v HALExtension /t REG_SZ /d HalExtAppleInterruptController.dll /f || exit /b 45
reg.exe add "HKLM\OFFSYS\ControlSet001\Services\AppleNvmeSart3" /v Start /t REG_DWORD /d 0 /f || exit /b 46
if exist "!WIN_DRV!\Windows\System32\drivers\AppleTso.sys" (
    reg.exe add "HKLM\OFFSYS\ControlSet001\Services\AppleTso" /v Type /t REG_DWORD /d 1 /f
    reg.exe add "HKLM\OFFSYS\ControlSet001\Services\AppleTso" /v Start /t REG_DWORD /d 2 /f
    reg.exe add "HKLM\OFFSYS\ControlSet001\Services\AppleTso" /v ErrorControl /t REG_DWORD /d 1 /f
    reg.exe add "HKLM\OFFSYS\ControlSet001\Services\AppleTso" /v ImagePath /t REG_EXPAND_SZ /d "\SystemRoot\System32\drivers\AppleTso.sys" /f
    reg.exe add "HKLM\OFFSYS\ControlSet001\Services\AppleTso" /v DisplayName /t REG_SZ /d "Apple Silicon Hardware TSO Control" /f
)
reg.exe unload HKLM\OFFSYS || exit /b 48

if exist "!SRC!\aurora\vendorfw\tpmtfw.bin" copy /b /y "!SRC!\aurora\vendorfw\tpmtfw.bin" "!WIN_DRV!\Windows\System32\drivers\tpmtfw.bin"
if not exist "!WIN_DRV!\Windows\Setup\Scripts" mkdir "!WIN_DRV!\Windows\Setup\Scripts"
if exist "!SRC!\aurora\SetupComplete.cmd" copy /b /y "!SRC!\aurora\SetupComplete.cmd" "!WIN_DRV!\Windows\Setup\Scripts\SetupComplete.cmd"
if not exist "!WIN_DRV!\Aurora\certs" mkdir "!WIN_DRV!\Aurora\certs"
if exist "!SRC!\aurora\certs" copy /b /y "!SRC!\aurora\certs\*.cer" "!WIN_DRV!\Aurora\certs\" >nul 2>&1

bcdboot.exe "!WIN_DRV!\Windows" /s !ESP_DRV! /f UEFI || exit /b 50
set "BCD=!ESP_DRV!\EFI\Microsoft\Boot\BCD"
bcdedit.exe /store "!BCD!" /set {default} testsigning on || exit /b 51
bcdedit.exe /store "!BCD!" /set {default} nointegritychecks on || exit /b 52
bcdedit.exe /store "!BCD!" /set {default} bootstatuspolicy ignoreallfailures
bcdedit.exe /store "!BCD!" /set {default} recoveryenabled no
bcdedit.exe /store "!BCD!" /enum all /v >"!RESDIR!\bcd-after.txt" 2>&1
dism.exe /Image:!WIN_DRV!\ /Get-Drivers >"!RESDIR!\drivers-after.txt" 2>&1
exit /b 0
```

Inject those files into `boot.wim` index `2` on macOS:

> **Important:** The bare Microsoft Setup `boot.wim` (`26100.9457`) does **not** include `powershell.exe` or the `Storage` (`Get-Partition`) module. With the fail-closed gate above (`UNIQUE_GUID_CHECK=EXACT_MATCH` required and no offset-only override), bare Setup WinPE intentionally stops at exit `26` before formatting.
>
> To build a WinPE image with `Get-Partition`, install Microsoft's matching **26100-series Windows ADK WinPE add-on** inside a Windows VM, locate `Windows Preinstallation Environment\arm64`, and copy:
> - `en-us\winpe.wim` → `<ADK_ARM64_DIR>/winpe.wim`
> - `WinPE_OCs\` (keeping `WinPE_OCs/en-us/` intact, from the same add-on install) → `<ADK_ARM64_DIR>/WinPE_OCs/`
>
> Then run `Glass/tools/service-arm64-winpe-powershell-qemu.sh <ADK_ARM64_DIR> <OUTPUT_WIM>` (set `QEMU`, `UEFI_CODE`, and `WINDOWS_SETUP_TREE` if not using `AURORA_ASAHI_WORKSPACE`). It adds `WinPE-WMI`, `WinPE-NetFX`, `WinPE-Scripting`, `WinPE-PowerShell`, and `WinPE-StorageWMI` plus their `en-us` language packs into **index `1`** via `Glass/integration/qemu/nvme/service-winpe-powershell.cmd` and writes a separate serviced WIM (`<OUTPUT_WIM>`). Because the serviced ADK WIM has index `1` as its WinPE image (unlike Setup `boot.wim`, which uses index `2`), inject `winpeshl.ini` and `aurora-j414s-install.cmd` into **index `1`** of `<OUTPUT_WIM>`.

```sh
wimlib-imagex update "$WORKDIR/work/boot.wim" 2 --check <<EOF
add '$WORKDIR/work/winpe/winpeshl.ini' '\Windows\System32\winpeshl.ini'
add '$WORKDIR/work/winpe/aurora-j414s-install.cmd' '\Windows\System32\aurora-j414s-install.cmd'
add '$WORKDIR/out/drivers/AppleNvme' '\aurora\drivers\AppleNvme'
add '$WORKDIR/certs/owner-test.cer' '\aurora\certs\owner-test.cer'
EOF
```

#### Step B — Offline ARM64 DISM Pass (`patch-wims.cmd` in QEMU WinPE)

Prepare a helper data disk image containing:
- `boot.wim` (from Step A), `install.wim` (raw ISO copy), `winpe-bcd-patched` (raw ISO `efi/microsoft/boot/bcd`)
- `tpmtfw.bin`, `SetupComplete.cmd`, `certs/*.cer` (public certs only: `owner-test.cer`, `OEM_Root_CA_2017.cer`, `OEM_HAL_Extension_Test_Cert_2017.cer`)
- `pkgs/AppleMtpHid/` and `pkgs/AppleSmcGpio/` (signed `.inf`/`.sys`/`.cat`)
- `patch-wims.cmd` (below, CRLF, replacing `<OWNER_TEST_CERT_SHA1>` with your own cert's SHA-1):

```bat
@echo off
setlocal EnableExtensions EnableDelayedExpansion
set "D=%~d0"
set "LOG=%D%\dism-patch.log"
set "RC=0"

>X:\dp-fmt.txt (
    echo select disk 2
    echo clean
    echo convert gpt
    echo create partition primary
    echo format fs=ntfs quick label=DISMSCRATCH
    echo assign letter=M
    echo exit
)
diskpart /s X:\dp-fmt.txt >"%LOG%" 2>&1 || (set "RC=10" & goto :finish)
mkdir M:\mnt M:\tmp >>"%LOG%" 2>&1

certutil.exe -addstore -f Root "%D%\certs\owner-test.cer" >>"%LOG%" 2>&1 || set "RC=20"
certutil.exe -addstore -f TrustedPublisher "%D%\certs\owner-test.cer" >>"%LOG%" 2>&1 || set "RC=21"
certutil.exe -addstore -f Root "%D%\certs\OEM_Root_CA_2017.cer" >>"%LOG%" 2>&1 || set "RC=22"
certutil.exe -addstore -f TrustedPublisher "%D%\certs\OEM_HAL_Extension_Test_Cert_2017.cer" >>"%LOG%" 2>&1 || set "RC=23"

bcdedit.exe /store "%D%\winpe-bcd-patched" /enum all >"%D%\bcd-winpe-before.txt" 2>&1
bcdedit.exe /store "%D%\winpe-bcd-patched" /set {default} testsigning on >>"%LOG%" 2>&1 || set "RC=30"
bcdedit.exe /store "%D%\winpe-bcd-patched" /set {default} nointegritychecks on >>"%LOG%" 2>&1 || set "RC=31"
bcdedit.exe /store "%D%\winpe-bcd-patched" /enum all >"%D%\bcd-winpe-after.txt" 2>&1

call :patch_one "%D%\boot.wim" 1 0 || set "RC=41"
call :patch_one "%D%\boot.wim" 2 0 || set "RC=42"
call :patch_one "%D%\install.wim" 1 1 || set "RC=51"
call :patch_one "%D%\install.wim" 2 1 || set "RC=52"
call :patch_one "%D%\install.wim" 3 1 || set "RC=53"

:finish
echo FINAL_RC=!RC! >>"%LOG%"
echo !RC!>"%D%\dism-patch.result"
wpeutil shutdown
exit /b !RC!

:patch_one
set "WIM=%~1"
set "IDX=%~2"
set "IS_INSTALL=%~3"
set "LOCAL_ERR=0"
dism.exe /Mount-Wim /WimFile:"%WIM%" /Index:%IDX% /MountDir:M:\mnt /ScratchDir:M:\tmp >>"%LOG%" 2>&1 || exit /b 1
dism.exe /Image:M:\mnt /Add-Driver /Driver:"%D%\pkgs\AppleMtpHid\AppleMtpHid.inf" /ScratchDir:M:\tmp >>"%LOG%" 2>&1 || set "LOCAL_ERR=1"
dism.exe /Image:M:\mnt /Add-Driver /Driver:"%D%\pkgs\AppleSmcGpio\AppleSmcGpio.inf" /ScratchDir:M:\tmp >>"%LOG%" 2>&1 || set "LOCAL_ERR=1"
copy /b /y "%D%\tpmtfw.bin" "M:\mnt\Windows\System32\drivers\tpmtfw.bin" >>"%LOG%" 2>&1 || set "LOCAL_ERR=1"
if not exist "M:\mnt\Aurora\certs" mkdir "M:\mnt\Aurora\certs"
copy /b /y "%D%\certs\*.cer" "M:\mnt\Aurora\certs\" >>"%LOG%" 2>&1
if "%IS_INSTALL%"=="1" (
    if not exist "M:\mnt\Windows\Setup\Scripts" mkdir "M:\mnt\Windows\Setup\Scripts"
    copy /b /y "%D%\SetupComplete.cmd" "M:\mnt\Windows\Setup\Scripts\SetupComplete.cmd" >>"%LOG%" 2>&1
)
reg.exe load HKLM\OFFSOFT "M:\mnt\Windows\System32\Config\SOFTWARE" >>"%LOG%" 2>&1 || set "LOCAL_ERR=1"
reg.exe copy "HKLM\SOFTWARE\Microsoft\SystemCertificates\ROOT\Certificates\<OWNER_TEST_CERT_SHA1>" "HKLM\OFFSOFT\Microsoft\SystemCertificates\ROOT\Certificates\<OWNER_TEST_CERT_SHA1>" /s /f >>"%LOG%" 2>&1 || set "LOCAL_ERR=1"
reg.exe copy "HKLM\SOFTWARE\Microsoft\SystemCertificates\TrustedPublisher\Certificates\<OWNER_TEST_CERT_SHA1>" "HKLM\OFFSOFT\Microsoft\SystemCertificates\TrustedPublisher\Certificates\<OWNER_TEST_CERT_SHA1>" /s /f >>"%LOG%" 2>&1 || set "LOCAL_ERR=1"
reg.exe copy "HKLM\SOFTWARE\Microsoft\SystemCertificates\ROOT\Certificates\24994193F5805DEBA452AF357DB9C0A6E272BEB3" "HKLM\OFFSOFT\Microsoft\SystemCertificates\ROOT\Certificates\24994193F5805DEBA452AF357DB9C0A6E272BEB3" /s /f >>"%LOG%" 2>&1 || set "LOCAL_ERR=1"
reg.exe copy "HKLM\SOFTWARE\Microsoft\SystemCertificates\TrustedPublisher\Certificates\7074114C75B3AE020B5684971E67BABFFA5DBDCD" "HKLM\OFFSOFT\Microsoft\SystemCertificates\TrustedPublisher\Certificates\7074114C75B3AE020B5684971E67BABFFA5DBDCD" /s /f >>"%LOG%" 2>&1 || set "LOCAL_ERR=1"
reg.exe unload HKLM\OFFSOFT >>"%LOG%" 2>&1 || set "LOCAL_ERR=1"
dism.exe /Image:M:\mnt /Get-Drivers /Format:Table /ScratchDir:M:\tmp >>"%LOG%" 2>&1 || set "LOCAL_ERR=1"
if "!LOCAL_ERR!"=="0" (
    dism.exe /Unmount-Wim /MountDir:M:\mnt /Commit /ScratchDir:M:\tmp >>"%LOG%" 2>&1 || exit /b 1
) else (
    dism.exe /Unmount-Wim /MountDir:M:\mnt /Discard /ScratchDir:M:\tmp >>"%LOG%" 2>&1
    exit /b 1
)
exit /b 0
```

Run inside ARM64 QEMU WinPE (`-M virt,highmem=on -accel hvf -cpu host -smp 4 -m 4096`) with the helper disk and an empty 45 GB scratch disk attached as `disk 2`. Confirm `dism-patch.result` equals `0` and `bcd-winpe-after.txt` shows `testsigning Yes` and `nointegritychecks Yes` under `{default}`.

### 2.4 Build Both Mu Images (`MACBOOKPROEARLY2023_EFI.fd` & `aurora-v2-mu-winpe.fd`)

1. **Installed-Windows Mu FD:** Check out `aurora-silicon/mu` at `9b0a3b7820a6f10b6b58f713a8dcfb4f31ed704b`, apply `mu.diff`, and build with `Tools/mu-build` (config `j414s-wireless`, `MacBookProEarly2023Pkg/MacBookProEarly2023.dsc`, `DEBUG`, `CLANGPDB`, `AARCH64`, `94` images verified). Effective flags:

   ```text
   -D SHIP_MODE=FALSE
   -D NTASI_ANS_DXE_BRINGUP=TRUE -D NTASI_ANS_PRESERVE_FOR_OS=TRUE
   -D NTASI_ANS_PUBLISH_ACPI=TRUE -D NTASI_ANS_PUBLISH_BLOCK_IO=TRUE -D NTASI_ENABLE_ANS=TRUE
   -D NTASI_ENABLE_AOP_PUBLICATION=0 -D NTASI_ENABLE_BATTERY_PUBLICATION=1
   -D NTASI_ENABLE_DISPLAY_INTERRUPTS=0 -D NTASI_ENABLE_GPU_ACPI_PUBLICATION=1
   -D NTASI_ENABLE_ISP_PUBLICATION=0 -D NTASI_ENABLE_MCA_PUBLICATION=0
   -D NTASI_ENABLE_WIRELESS_DART_HANDOFF=0 -D NTASI_ENABLE_XHC2=1
   -D NTASI_GPU_ACPI_HID=24 -D NTASI_GPU_RESOURCE_PROFILE=1
   -D NTASI_USB3_PIPE_SWITCH_PORT_MASK=0x4 -D NTASI_USB4_ROUTED_PIPE_SWITCH_PORT_MASK=0x0
   -D NTASI_T6020_J414S_HOMOGENEOUS_EFFICIENCY=0 -D NTASI_DEPLOY_EVIDENCE_ECHO=0
   ```

   *(Note: `NTASI_GPU_ACPI_HID=24` configures unified `NTAS0024` publication, which Mu withholds at runtime unless Stage 2 supplies an authenticated `AGBP` v1 backing pool.)*

2. **WinPE Mu FD (`aurora-v2-mu-winpe.fd`):** Wrap the patched `boot.wim` + `winpe-bcd-patched` with `Glass/tools/build-winpe-fat-ramdisk.sh` (internally calls `wrap-fat-ramdisk-gpt.py` with UniquePartitionGUID `4E544153-492D-4742-9414-000000000002` and `prepare-appended-fat-ramdisk.py` for the 4096-byte `NTASIRDK` v2 header), zero-pad `MACBOOKPROEARLY2023_EFI.fd` to `0x1e00000` (`31,457,280` B), and append:

   ```sh
   WINDOWS_SETUP_TREE="$WORKDIR/work/iso-boot-tree" \
   WINPE_BOOT_BCD="$WORKDIR/out/winpe-bcd-patched" \
   WINPE_FAT_TOOL=mtools \
   WINPE_APPENDED_OUTPUT="$WORKDIR/out/winpe-appended.img" \
   zsh "$WORKDIR/sources/Glass/tools/build-winpe-fat-ramdisk.sh" \
     "$WORKDIR/out/boot.wim" "$WORKDIR/out/winpe-gpt.img"

   cp "$WORKDIR/out/MACBOOKPROEARLY2023_EFI.fd" "$WORKDIR/out/aurora-v2-mu-winpe.fd"
   truncate -s 31457280 "$WORKDIR/out/aurora-v2-mu-winpe.fd"
   cat "$WORKDIR/out/winpe-appended.img" >> "$WORKDIR/out/aurora-v2-mu-winpe.fd"
   ```

### 2.5 Build Aura Stage 1 & Bare Stage 2

Check out `aurora-silicon/aura` at `cbd9e9ca189c7ddd06eb976729ca4cfac9e267c9` and apply `aura.diff`:

```sh
# Bare Stage 2 (aura.bin, ends at STACKBOT, 5,849,088 B on reference build):
make -C "$WORKDIR/sources/aura" \
  USE_CLANG=1 BUILDSTD=1 WINDOWS=1 CHAINLOADING=1 ESP_STAGE2=1 \
  RELEASE=1 BUILTIN_LOGO=aurora FILE_LIMIT=0x200000

# Generic unfilled Stage 1 (819,200 B):
# Build aura's Stage 1 target (without ESP_STAGE2=1) to produce stage1-aura.bin.
```

---

## 3. Generate Local Disk Config & Stage Your Mac

### 3.1 Create Partitions (Inside Free Space After Your macOS APFS Container)

Never modify `disk0s1` (`Apple_APFS_ISC`), your macOS APFS container (`disk0s2`), or `Apple_APFS_Recovery`. Inside the unallocated free space, create:
1. `WINESP` — `512 MB`, EFI System Partition (`C12A7328-F81F-11D2-BA4B-00A0C93EC93B`)
2. `WINSRC` — `16 GB`, ExFAT
3. `WINPE` — `2 GB`, FAT32 (**4096-byte clusters** for one-shot `aura-try`)
4. `WINDOWS` — remainder, ExFAT (WinPE formats NTFS during install)

### 3.2 Read Live Disk GUID, UUIDs, Block Size, and Byte Offsets

Always read values from **your** Mac's actual internal disk and created partitions — never hardcode an SSD model name or partition numbers:

```sh
# 1. Identify your internal NVMe disk (note its Device Identifier, e.g. /dev/disk0):
diskutil list internal physical
DISK_DEV=/dev/disk0   # replace with your actual internal NVMe identifier

# 2. Read block size, media name, and live GPT Disk GUID (no sudo needed):
diskutil info "$DISK_DEV" | grep -E "Device / Media Name|Disk Size|Device Block Size"
ioreg -r -c IOMedia -l -d 3 | awk -v b="\"BSD Name\" = \"${DISK_DEV#/dev/}\"" \
  '$0 ~ b {found=1} found && /"IOGUIDPartitionScheme"|IOGUIDPartitionScheme/ {in_gpt=1} in_gpt && /"UUID" =/ {print; exit}'

# 3. Enumerate every partition on $DISK_DEV to record WINESP, WINSRC, WINPE, and WINDOWS:
for p in $(diskutil list -plist "$DISK_DEV" | python3 -c '
import plistlib, sys
d = plistlib.loads(sys.stdin.buffer.read())
for w in d.get("AllDisksAndPartitions", []):
    for part in w.get("Partitions", []):
        print(part["DeviceIdentifier"])
'); do
  echo "=== $p ==="
  diskutil info "$p" | grep -E "Volume Name|Partition Type|Allocation Block Size|Disk / Partition UUID|Partition Offset"
done
```

### 3.3 Generate `config.cmd` (Safe Non-Formatting Default)

Write `/Volumes/WINSRC/aurora/config.cmd` (**CRLF line endings**):

```bat
@echo off
set "DISK_GUID=<LIVE_DISK_GUID>"
set "ESP_GUID=<LIVE_WINESP_UUID>"
set "ESP_OFFSET_BYTES=<LIVE_WINESP_OFFSET_BYTES>"
set "WINDOWS_GUID=<LIVE_WINDOWS_UUID>"
set "WINDOWS_OFFSET_BYTES=<LIVE_WINDOWS_OFFSET_BYTES>"
set "WIM_INDEX=3"
set "AURORA_ALLOW_FORMAT=0"
set "FORMAT_ESP=0"
```

Stage `/Volumes/WINSRC/aurora/` (stripping any macOS `._*` AppleDouble files):
- `install.wim` (patched `26300.9457`), `tpmtfw.bin` (at both `aurora/tpmtfw.bin` and `aurora/vendorfw/tpmtfw.bin`)
- `drivers/{AppleNvme,aic-hal,AppleTso}/` and `drivers/pnp/` (11 baseline packages, excluding `AppleSdHost`)
- `certs/` (public `.cer` files only), [`templates/SetupComplete.cmd`](templates/SetupComplete.cmd), `config.cmd`, `boot-artifacts/MACBOOKPROEARLY2023_EFI.fd`

### 3.4 Fill Stage 1 & Compose Both Stage 2 Files

Keep Stage 1 pointing to **`WINPE`** (not `WINESP`), so WinPE cannot wipe Stage 2 when formatting `WINESP`:

```sh
mkdir -p /Volumes/WINPE/aurora-v2 /Volumes/WINPE/aurmtp
COPYFILE_DISABLE=1 cp -X "$WORKDIR/out/aurora-v2-mu-winpe.fd" /Volumes/WINPE/aurora-v2/mu-winpe.fd

python3 "$WORKDIR/sources/aura/tools/fill_stage1_config.py" \
  --input "$WORKDIR/out/stage1-aura.bin" \
  --output /Volumes/WINPE/aurmtp/stage1-j414s.bin \
  --esp-partuuid <live-winpe-uuid-lowercase> \
  --stage2-path aurmtp/stage2.bin \
  --window-ms 0

printf 'winmu=%s;aurora-v2/mu-winpe.fd\n' <live-winpe-uuid-lowercase> \
  | cat "$WORKDIR/out/aura.bin" - > /Volumes/WINPE/aurmtp/stage2-winpe.bin

printf 'winmu=%s;aurora/MACBOOKPROEARLY2023_EFI.fd\n' <live-winesp-uuid-lowercase> \
  | cat "$WORKDIR/out/aura.bin" - > /Volumes/WINPE/aurmtp/stage2-windows.bin

cp -f /Volumes/WINPE/aurmtp/stage2-winpe.bin /Volumes/WINPE/aurmtp/stage2.bin
cp "$WORKDIR/sources/aura/tools/recovery/enroll-stage1.sh" /Volumes/WINPE/aurmtp/enroll-stage1.sh
find /Volumes/WINSRC/aurora /Volumes/WINPE -name '._*' -delete
sync
md5 -q /Volumes/WINPE/aurmtp/stage1-j414s.bin
```

Before rebooting, verify:
- `AURORA-S1-CFG01` CRC32 is valid and encodes `<live-winpe-uuid-lowercase>` and `;aurmtp/stage2.bin`.
- `stage2.bin` ends with `STACKBOT` followed by `winmu=<live-winpe-uuid-lowercase>;aurora-v2/mu-winpe.fd\n`.
- Zero `._*` AppleDouble files exist on `WINSRC` or `WINPE`.

---

## 4. Enroll Stage 1 & Inspect Targets Safely

1. **Enroll Stage 1 in paired 1TR** for a dedicated stub macOS volume (never your main `Macintosh HD`):
   ```bash
   bash /Volumes/WINPE/aurmtp/enroll-stage1.sh --raw --no-rollback <STUB_VOLUME> /Volumes/WINPE/aurmtp/stage1-j414s.bin <MD5>
   ```
   If stopped on `Kernel CTRR is enabled`, run `bputil -nc -v <STUB_APFS_GROUP_UUID>` and **immediately re-run `enroll-stage1.sh` in the same 1TR session before rebooting** (because `bputil -nc` clears `coih`). Wait for `DONE. Restart to boot the new Stage 1.`
2. **First WinPE boot (non-formatting inspection — end of active draft walkthrough):** Boot `<STUB_VOLUME>`. Confirm `list disk`, `list volume`, resolved `DISK`, `ESP_PART`, `WIN_PART`, exact byte offsets, and GPT type GUIDs match your intended target partitions. With stock Setup `boot.wim`, inspection reports `UNIQUE_GUID_CHECK=MISSING_GET_PARTITION` and exits `0` cleanly without formatting. Shut down back to macOS.

### 4.3 Install & OOBE Steps (Pending Verification — Do Not Run Yet)

Hold these steps until:
- `UNIQUE_GUID_CHECK=EXACT_MATCH` and wrong-unique-GUID (`exit 25`) are verified on a disposable GPT disk using a WinPE image with ADK `WinPE-WMI`, `WinPE-NetFX`, `WinPE-Scripting`, `WinPE-PowerShell`, and `WinPE-StorageWMI` (or an equivalent tested read-only ARM64 GPT GUID verifier), **and**
- Trusted ARM64 driver packages are verified under normal Windows code-integrity checks (without `testsigning=Yes` / `nointegritychecks=Yes`).

Once both prerequisites pass:
1. Edit `/Volumes/WINSRC/aurora/config.cmd` to set `AURORA_ALLOW_FORMAT=1` (and `FORMAT_ESP=1` if `WINESP` needs FAT32 formatting), `sync`, and boot `<STUB_VOLUME>` again. WinPE installs Windows and shuts down automatically.
2. Back in macOS:
   - Mount `WINESP` (`sudo diskutil mount <WINESP_DEVICE>`), copy `MACBOOKPROEARLY2023_EFI.fd` to `/Volumes/WINESP/aurora/MACBOOKPROEARLY2023_EFI.fd`, verify SHA-256, and unmount.
   - Check `/Volumes/WINSRC/aurora/results/{install.log,install.result,bcd-after.txt}`.
   - Swap Stage 2 to installed Windows:
     ```sh
     cp -f /Volumes/WINPE/aurmtp/stage2-windows.bin /Volumes/WINPE/aurmtp/stage2.bin && sync
     ```
3. Boot Windows to OOBE with an external keyboard on the **right USB-C port** as fallback and verify built-in keyboard typing, pointer movement, and clicking. If built-in input fails, capture the Aura `M mtp-handoff:` lines and run `reg query HKLM\SYSTEM\CurrentControlSet\Services\AppleMtpHid\Parameters\MtDiag /s` before changing files.

---

## 5. Known Limitations & Pending Verification

- **Fresh build verification:** End-to-end build from the pinned inputs on a second `Mac14,9` / `J414s` is not yet verified.
- **Trusted ARM64 driver signing:** The current documented run relies on development test-signing (`testsigning=Yes` and `nointegritychecks=Yes`). A public rebuild still needs verification with trusted ARM64 driver packages that load under normal Windows code-integrity checks.
- **GPU (`NTAS0024`):** Mu is built with `NTASI_GPU_ACPI_HID=24`, which requires an authenticated `AGBP` v1 backing pool from Stage 2. The current `aura` Stage 2 baseline does not install `AGBP` v1 on `T6020`, so `NTAS0024` is withheld at runtime and GPU acceleration remains unverified.
- **Left USB-C port (`usb-drd1`, `0x60000000`):** Enumeration test pending.
- **One-shot testing:** To test an alternate Stage 2 without re-enrolling Stage 1, copy it to `/Volumes/WINPE/<dir>/stage2.bin` and write `/Volumes/WINPE/aura-try` last with exact LF content `armed\n<dir>/stage2.bin\n`.
- **`AuroraFirmware` inputs:** Six Swift files match `aurora-silicon/aurora-installer` commit [`51503e822053ebd0e6e89a215f319ff55c7d8bb7`](https://github.com/aurora-silicon/aurora-installer/commit/51503e822053ebd0e6e89a215f319ff55c7d8bb7) byte-for-byte; `Constants.swift` and `main.swift` are provided verbatim in §2.1.
