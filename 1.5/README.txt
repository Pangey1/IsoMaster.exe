# MasterIso v1.5 — GitHub Release Description

Here's a ready-to-paste `README.md` / release description in English:

---

# 🖴 MasterIso — MS ISO Image Manager v1.5

**A lightweight Windows utility for creating, converting and managing disk images (ISO, IMG, BIN, VHD, VHDX, VDI, VMDK and more).**

MasterIso is a single-file Win32 application written in pure C++ using the native Windows API. No .NET, no Electron, no third-party runtimes — just a fast, native executable that works on Windows 7 and newer.

---

## ✨ What's New in v1.5

### 🗂️ Pre-staged File Table (the biggest feature)
- Added a **file staging folder** at `%TEMP%\MS_ISO\` where you can collect files before building the image.
- A **ListView table** (Name / Path / Size) shows everything that will go into the image.
- Files are **copied** into the staging folder when added, so the original files can be moved or deleted safely.
- The file list is **persisted in the Windows Registry** under a hidden key (`HKCU\...\Explorer\Advanced\MS_ISO_InternalCache`) — it survives app restarts and is invisible to typical "registry cleaners".
- The staging folder is **automatically deleted on app exit** and recreated empty on the next launch.

### 🖱️ Drag & Drop
- Drag files directly onto the MasterIso window — they are automatically copied into `%TEMP%\MS_ISO\` and appear in the table.
- Works anywhere in the window, not only on the table.

### 📁 Folder Handling
- **Folders are intentionally NOT supported inside the ISO image** (flat file layout only).
- If you try to drop or add a folder, MasterIso shows a clear warning: *"Folders are not supported in the image! Only files were added."*
- The "New Folder" button was removed to avoid confusion.

### 🏗️ ISO Creation Engine
- Primary method: **7-Zip** (`7z a -tiso`) — produces a standards-compliant ISO 9660 image with correct directory records.
- Fallback method: **built-in legacy ISO writer** (flat file list, no folder support) used when 7-Zip is not installed.
- Volume label is **patched directly into the PVD sector** (offset `16×2048+40`) because 7-Zip has no native `-volume-label` switch for ISO.

### 💾 Virtual Disk Formats
Extended the virtual disk dropdown with **5 formats**:
- `VHD` — Hyper-V / legacy Windows
- `VHDX` — modern Hyper-V (up to 64 TB)
- `IMG` — raw image (created via `SetEndOfFile`)
- `VDI` — VirtualBox
- `VMDK` — VMware

Each format is created through `diskpart` (except `IMG`) and formatted as NTFS with the **user-defined volume label** from the "VHD Volume Name" field.

### 🗑️ Removed: Autorun / 54-Disk Mount Service
The entire autorun subsystem from earlier builds was removed:
- No more `msisomnt.exe` service
- No more `HKLM\...\Run` registry entry
- No more 54-disk grid UI
- No more `CleanAutoFileRegistryGarbage()`
- Cleaner codebase, smaller binary, no hidden background processes.

### 🐞 Bug Fixes
| Issue | Fix |
|---|---|
| `LNK1276` linker error | Escaped quotes in `#pragma comment(linker, "...")` |
| Archive created on Desktop with wrong name | Fixed 7-Zip command line; archive is now created exactly at the user-chosen path with the user-chosen name |
| `InputBox` identifier not found (C3861) | Moved full modal `InputBox` implementation above `AppWndProc` |
| Folder shown as 2048-byte file in UltraISO | Replaced broken custom ISO 9660 tree writer with 7-Zip |
| Volume label ignored in ISO | Direct PVD patching after 7-Zip finishes |

---

## 📋 Features Overview

| Feature | Status |
|---|---|
| Create ISO from files | ✅ |
| Create VHD / VHDX / IMG / VDI / VMDK | ✅ |
| Custom volume label (ISO + VHD) | ✅ |
| Drag & Drop files | ✅ |
| File staging table with Rename / Replace / Delete | ✅ |
| Persistent file list (Registry) | ✅ |
| Auto-cleanup of temp folder on exit | ✅ |
| Archive creation (ZIP / 7Z / TAR) via 7-Zip | ✅ |
| 15+ output formats in Save dialog | ✅ |
| Drive letter auto-assignment | ✅ |
| Dynamic / Fixed VHD | ✅ |
| Size slider up to ~60 TB | ✅ |
| Russian / English auto-detection | ✅ |
| UAC elevation (admin manifest) | ✅ |

---

## 🧩 Supported Formats

**Optical / disk images:** `ISO`, `IMG`, `BIN`, `CUE`, `NRG`, `MDF`, `MDS`, `DAA`, `IMA`, `DSK`, `VFD`

**Virtual disks:** `VHD`, `VHDX`, `VDI`, `VMDK`

**Archives (via 7-Zip):** `ZIP`, `7Z`, `TAR`

---

## ⚙️ Requirements

- **Windows 7 SP1** or newer (x86 / x64)
- **Administrator privileges** (required for diskpart and virtual disk creation)
- **7-Zip** (optional, but recommended — installed automatically from embedded resource if missing)

---

## 📦 Build

Open `MasterIso.sln` in Visual Studio 2022, select **Release / x86** (or x64), and build. The project uses only the Windows SDK — no external dependencies.

Required libraries (linked via `#pragma comment`):
- `comctl32.lib`
- `ole32.lib`
- `shell32.lib`
- `advapi32.lib`

---

## 📁 Project Structure

```
MasterIso/
├── MasterIso.cpp        # Single-file application (~2500 LOC)
├── Resource.h           # Resource IDs
├── Resource.rc          # Icon + embedded 7-Zip installers
├── App.ico              # Application icon
├── 7z2604.exe           # 7-Zip x86 installer (embedded resource #140)
└── 7z2604-x64.exe       # 7-Zip x64 installer (embedded resource #141)
```

---

## 📄 License

**MIT License** — see `LICENSE` file for details.

---

## 🏷️ Tags

`iso-creator` `virtual-disk` `vhd` `vhdx` `vdi` `vmdk` `win32` `cpp` `disk-image` `7-zip` `iso-9660`
