<!-- JEROMEX-LICENSE-START -->
<div align="center">

![Closed Source](https://img.shields.io/badge/Source-Closed-e11d48?style=for-the-badge)
![Private Use](https://img.shields.io/badge/License-Private_Use_Only-0891b2?style=for-the-badge)
![Freeware](https://img.shields.io/badge/Price-Freeware-16a34a?style=for-the-badge)
![Commercial Use](https://img.shields.io/badge/Commercial_Use-Prohibited-dc2626?style=for-the-badge)

**Proprietary Software · Free for private use only**

Kostenlose Privatnutzung · Keine kommerzielle Nutzung · Closed Source

[License / Lizenz](LICENSE)

Copyright © 2026 Malte Speck (JeromeX)

</div>

<!-- JEROMEX-LICENSE-END -->

# BlackIce Core

**Professional disk, partition and image management for personal use.**

**English** · [Deutsch](README.de.md)

![Version](https://img.shields.io/badge/Version-1.10.80-087BC1)
![Technology](https://img.shields.io/badge/.NET-10-512BD4)
![Interface](https://img.shields.io/badge/UI-Avalonia%2012-7251BA)
![License](https://img.shields.io/badge/License-Private%20Use%20Only-B42339)
![Source](https://img.shields.io/badge/Source-Closed%20Source-142C42)

BlackIce Core combines graphical disk management, partition operations, drive diagnostics, bootable media and sector-based backups in a single desktop application. Its English and German interface presents detected disks and partitions clearly and provides safety checks before changes are made.

**Copyright © 2026 Malte Speck. All rights reserved.**

> [!CAUTION]
> **Use at your own risk.** Storage operations may permanently destroy data or render an operating system unusable. Back up important files on a separate physical disk and carefully verify every target. Do not interrupt non-cancellable operations by powering off or removing the device.

## Screenshots

[![Drive overview](docs/screenshots/drive-overview.png)](docs/screenshots/README.md)

See all 16 screenshots in the [screenshot gallery](docs/screenshots/README.md).

## What's new in 1.10.80 (Release Candidate)

- Redesigned bilingual activity overlay with a distinct inventory-refresh state, indeterminate animation, developer portrait, free-license notice and GitHub address. The animation indicates activity rather than measured progress. Windows visual testing is pending.
- Revised safe eject: a rejected device-level request (PnP veto 8) may be retried on a uniquely associated USB parent with one child. Busy-device vetoes and system protection remain in force. Physical Windows testing is pending.
- Installer build also produces a portable Windows x64 ZIP with the same single-file executable, icon and third-party notices.
- Windows x64 installer with framework-dependent single-file publishing: managed dependencies bundled into BlackIceCore.exe, native libraries extracted when needed.
- Separate third-party license and copyright notices in ThirdPartyNotices; the build blocks installer generation when required license texts cannot be collected.
- Corrected Avalonia 12.0.0 license retrieval to use the upstream licence.md and NOTICE.md files; Inter font licensing is handled separately.
- Updated Inno Setup architecture identifier to x64os.

### Earlier improvements (1.10.48–1.10.77)

- Fixed a C# syntax error (CS1003) in the integrated handbook introduced in 1.10.76. No other functional changes.
- Safe eject shortcut in the top toolbar for eligible removable drives; boot and system disks remain protected. Confirmation, identity verification and inventory refresh.
- Collapsible color-coded navigation and modern Parameters, BlackIce Media and BIC Images tabs.
- Hidden volumes can be shown again without formatting. BOOT/EFI/OS markers identify detected boot files or system roles, not guaranteed bootability.
- Graphical resizing with live target sizes, automatic queuing and exact supported byte limits for maximum Windows extension. Partition-start relocation is not supported.
- Free personal licensing: seven-day trial, .bicreq email attachment, signed .biclic import, local activation/deactivation and embedded RSA public key. No purchase option.
- Full-disk BIC backups preserve boot sectors, MBR/GPT and EFI/system partitions. New images record logical sector size and reject incompatible targets. Firmware NVRAM is not captured.
- Wider bilingual searchable offline manual with 31 chapters.

**Validation:** 1.10.78 compiled successfully as a single-file Windows x64 executable and installer, with embedded license key verification. 1.10.79 compiled but installer creation was blocked by missing upstream notices. Version 1.10.80 is a release candidate; successful installer generation, review of the complete notices and installation/activation testing remain pending. No comprehensive regression test or legal certification is claimed. See [Releases](../../releases) for published downloads.

## Contents

- [Features](#features)
- [User interface](#user-interface)
- [Getting started](#getting-started)
- [Partitions and file systems](#partitions-and-file-systems)
- [Drive diagnostics](#drive-diagnostics)
- [BlackIce Media](#blackice-media)
- [BlackIce Image Container (BIC)](#blackice-image-container-bic)
- [Operation queue and history](#operation-queue-and-history)
- [Manual and settings](#manual-and-settings)
- [System requirements](#system-requirements)
- [Technology](#technology)
- [Troubleshooting](#troubleshooting)
- [Safety and privacy](#safety-and-privacy)
- [License and terms of use](#license-and-terms-of-use)

## Features

| Area | Functionality |
| --- | --- |
| Drive overview | Live detection of physical disks, partitions and volumes |
| Drive information | Model, connection type, capacity, file system, partition scheme and reported health |
| Partition management | Create, resize, merge and manage supported partitions |
| Formatting | Supported file systems, quick format and whole-disk formatting |
| Erase operations | Quick Erase and separate partition and disk deletion options |
| Diagnostics | Read-only surface scan with 128 graphical test areas |
| Maintenance | File system checks and platform-dependent optimization |
| BlackIce Media | Official image sources, downloads and bootable USB media creation |
| BIC Images | Sector-based backup, ZIP packaging, information reports and restoration |
| Organization | Operation queue and searchable local history |
| Help | Integrated searchable offline manual in English and German |

Availability depends on the operating system, file system, detected device and protection status. Not every displayed option can be executed on every platform.

## User interface

- **Left navigation:** seven color-coded expandable categories and collapsible icon rail.
- **Top toolbar:** drive information, health, Quick Format, Quick Erase, safe eject, functions and refresh.
- **Drive cards:** color-coded devices, capacity and reported health.
- **Partition map:** proportional partition blocks with area fills representing known storage usage. Very small partitions may be enlarged for legibility.
- **Right functions panel:** Parameters, BlackIce Media and BIC Images, with a draggable horizontal splitter.
- **Volume drawer:** collapsible volume and file system table with adjustable height.
- **Dialogs:** graphical target summaries, safety warnings, animated activity indicators and operation results.

Window positions, sizes and panel dimensions are stored locally. The startup notice and general progress dialog are centered instead of restoring a saved position. The sidebar adapts its font size and width to the available window size. Activity animations are separate from measured progress and do not themselves indicate how much data has been processed. During active operations, the main window is locked, blurred and dimmed. Normal window closure is blocked until completion or failure; supported cancellation options remain accessible. The task-in-progress overlay is rendered separately from the blur so its text remains readable.

## Getting started

1. Download an available application package from [Releases](../../releases).
2. Launch the installed or extracted application. Follow the release-specific runtime requirements.
3. Read and accept the startup safety notice. Declining it exits the application.
4. Choose English or German and review the detected storage devices.
5. Select the required disk or partition. Selection alone does not modify data.

Use **Refresh** to update the inventory. On Windows, connecting or disconnecting storage devices also triggers an automatic inventory refresh. During active operations, this refresh is deferred until completion. The target selection is reset after a device change; verify and select the intended device again. If physical disk detection is unavailable, the application may show only mounted volumes, and physical write operations may be unavailable.

## Partitions and file systems

### Creating and resizing partitions

BlackIce Core displays suitable unallocated space and supports size inputs in GB. The Maximum button uses the detected limit. Unallocated disk space is different from free space inside a file system.

For resizing, the input represents the **change in size**, not final capacity. Eligible partitions show drag handles with a live target size; release or Maximum queues the change. The map shows confirmed sizes. Windows uses supported byte limits and contiguous free space. FAT/FAT32/exFAT resizing is not supported by the Windows engine. Linux/macOS use existing native functions.

### Formatting

Formatting creates a new file system and removes access to existing files. Quick Format on Windows retains the existing file system for eligible mounted non-system partitions. The default volume label is `BlackIce Core`, or `BLACKICE` where shorter labels are required. Empty RAW disks can be initialized without an unnecessary preliminary partition deletion.

### Merging and volume management

Partition merging is intended for eligible adjacent partitions. The service checks prerequisites and verifies copied files using SHA-256. Depending on the platform, volume management also supports changing labels and drive letters, mounting, unmounting and safely ejecting eligible removable media.

Windows supports FAT/FAT32-to-NTFS conversion for suitable volumes. Conversion is different from formatting and does not provide automatic reverse conversion.

### Erase operations

Quick Erase provides 1, 3 or 7 overwrite-pass choices for the existing partition deletion function. Partition deletion, whole-disk formatting and partition table removal are distinct operations with different consequences. These changes are irreversible and subject to explicit confirmation and protection checks.

SSD and flash wear leveling prevents a guarantee of complete physical erasure. Additional overwrite passes do not automatically provide greater assurance on such devices.

### File systems and partition schemes

| File system | Typical use |
| --- | --- |
| NTFS | Windows, large files and Windows file permissions |
| FAT (FAT16) | Eligible small Windows volumes, up to 2 GiB in BlackIce Core |
| FAT32 | Broad device compatibility; individual files smaller than 4 GiB |
| exFAT | Large-file exchange between operating systems |
| ext2/ext3/ext4, Btrfs, XFS | Linux, subject to available native tools |
| APFS, HFS+ | macOS, depending on the operation |

GPT is a modern partition scheme, while MBR is useful for compatibility with older systems. Selecting a target operating system changes the available options but does not execute commands belonging to another operating system. The table does not guarantee support for every operation on every listed file system.

## Drive diagnostics

The read-only surface scan reads the selected physical disk without modifying its data. The graphical map consists of **128 proportional test areas**.

| Color | Meaning |
| --- | --- |
| Green | Successfully read |
| Purple | Reading |
| Red | Read error |
| Gray | Pending |

The dialog shows progress, bytes read and a hexadecimal/ASCII sector sample. The scan can be cancelled, and the reached percentage is recorded in the operation history.

Reported drive health comes from the storage inventory. A successful read scan is not a complete SMART self-test or a guarantee of future reliability. File system checks and optimization use available operating system tools and are not data recovery functions.

## BlackIce Media

BlackIce Media manages installation and boot images. Its catalog includes official sources for Ubuntu, Debian, Fedora and Raspberry Pi OS. Windows ISO images are obtained from Microsoft's official source. Local images can also be selected.

Supported downloads display progress and transferred data and can be cancelled. Incomplete downloads must not be treated as valid images. Compressed Raspberry Pi images may require an additional extraction tool such as xz or 7-Zip.

The application distinguishes raw images containing their own partition layout from supported Windows installation ISOs. Relevant GPT/UEFI or MBR/BIOS, file system, volume label and allocation-unit options apply only to supported Windows ISO workflows. Bootability also depends on firmware and the target device.

> [!WARNING]
> Creating bootable media replaces existing data on the selected USB target. Use only suitable devices you own and back up their contents beforehand. An active image-writing operation cannot currently be safely cancelled through the interface.

## BlackIce Image Container (BIC)

**BIC** stands for **BlackIce Image Container**, a proprietary sector-based image format developed for BlackIce Core. This feature is currently available on Windows.

### Backup scope

| Image type | Contents |
| --- | --- |
| Whole-disk image | Complete selected disk, including partition layout and sectors outside partitions |
| Partition image | Sectors of the selected partition, not the entire disk partition table |

A BIC image contains the complete captured sector range rather than only allocated files. Free areas and residual data may be included. It is neither an installation ISO nor a conventional file archive. Source data may change while a live system is running; the backup does not create an application-consistent snapshot.

Full-disk images also include boot sectors and EFI/system partitions. New images record logical sector size and boot indicators; restoration rejects mismatched logical sector sizes. Firmware NVRAM is not captured. Bootability must be tested separately.

### ZIP archive structure

New backups are packaged as ZIP archives:

```text
My-backup.zip
├── image.bic
├── info.json
└── info.txt
```

- **image.bic:** Original image containing metadata, sector data and the SHA-256 payload checksum.
- **info.json:** Structured source inventory and image information.
- **info.txt:** Compact human-readable backup summary.

The JSON report includes the UTC capture time, image manifest, source device model and connection type, capacity, partition scheme, partition references, sizes, offsets, file systems, drive letters and volume labels. Used and free bytes and usage percentages are recorded when known. Unknown usage values are represented as `null`.

The report describes the inventory before backup, not measured post-restore usage. The BIC header remains authoritative for restoration. ZIP archives are not encrypted and may contain sensitive data.

### File format and integrity

Format version 1 uses the `BICORE01` identifier, a JSON header and unchanged sector data. SHA-256 provides payload integrity checking. Since 1.10.40, the payload is also verified before ZIP packaging. Version 1.10.43 revises raw-device reads and periodically flushes the output buffer. Failed reads must not be treated as a successful backup. The payload checksum is recalculated before restoration, and written data is read back for verification.

A checksum is not a digital signature and does not authenticate the origin of an archive.

### Storage requirements

The uncompressed payload size corresponds to the entire captured sector range. Compression efficiency varies with the contents; encrypted or already compressed data may shrink very little.

Since 1.10.40, backup creation writes the BIC directly to a staging location at the backup destination instead of creating a separate temporary raw payload file. The BIC and ZIP may still coexist, so sufficient free space is required. ZIP creation checks available destination space when possible and refuses to overwrite an existing archive. Restoring a ZIP requires temporary extraction of its BIC image.

### Restoration and compatibility

The BIC tab accepts new ZIP archives and legacy standalone `.bic` files. Whole-disk images can be restored to compatible destinations with at least the original image capacity in bytes. Smaller targets are rejected. The confirmation dialog displays the image size, target capacity and capacity difference graphically. The original sector contents, partition layout and file systems are restored directly; separate formatting is unnecessary. For larger GPT disks, GPT metadata is adapted to the new disk boundary. Existing partitions are not automatically enlarged, and additional capacity remains unallocated. Partition images remain subject to separate size and geometry requirements.

Existing safety protections remain active. Restoration can replace existing data and currently cannot be safely cancelled through the interface.

Maintain independent copies of important backups. Successful creation alone is not a substitute for a validated backup strategy. If packaging fails after image creation, the application may report the location of a retained original BIC.

## Operation queue and history

The Parameters panel records the target and parameters of queued operations. Entries are processed sequentially with identity revalidation and required confirmations. A failure or cancellation stops further processing. **Stop after current operation** leaves pending entries intact without interrupting the active operation.

The local operation history contains up to 100 entries including time, target, operation and outcome. Search and success/failure filters assist troubleshooting.

## Manual and settings

**Manual & Help** provides an integrated searchable offline manual containing 31 chapters in English and German, including eight dedicated BIC chapters. It covers functionality, usage, safety and troubleshooting.

Settings include the behavior of the main window when closed: exit the application or minimize to the notification area. Active operations may temporarily prevent exiting. Language preferences, window sizes and positions are stored locally.

### Free personal license

The License Manager is under Management & help. After seven trial days, overview, refresh and licensing remain available. Request a free license using first name, last name, email and hardware ID. The .bicreq request is attached to an EML draft; review and send manually. If EML is unsupported, attach the file manually. Import the signed .biclic and activate locally. Customer builds include the public verification key. Offline deactivation is local, not central revocation. Request and license files contain unencrypted personal data.

## System requirements

| Component | Requirement |
| --- | --- |
| Operating system | Windows; native subsets are implemented for Linux and macOS. Check published release packages. |
| Runtime | .NET 10 Runtime (required for the framework-dependent Windows x64 single-file installer) |
| Permissions | Administrator or root authorization for operations requiring it |
| Storage | Sufficient space for downloads, images, backups and temporary files |
| Additional tools | Platform-specific storage and file system utilities and, where required, extraction software |

BIC and the top-toolbar Quick Format function are currently Windows-specific. Native Linux and macOS functionality does not imply that tested installers for those platforms have already been published.

## Technology

BlackIce Core was developed as a desktop application using **C# and .NET 10**, with **Avalonia UI 12**, the Fluent theme and Inter typography.

The architecture separates graphical presentation from storage inventory, storage operations, image transfers, BIC backups and local settings. Windows uses native storage tools and PowerShell-based interfaces. Linux uses tools including `lsblk` and GNU Parted; macOS uses `diskutil`. Available platform utilities determine which operations are supported.

SHA-256 is used for selected integrity checks. Target identity verification, operation locks and confirmation dialogs are intended to prevent accidental or competing changes.

BlackIce Core is **closed-source software**. Its source code is not publicly available.

## Troubleshooting

| Problem | Recommended checks |
| --- | --- |
| Missing drive | Review the inventory notice and refresh the overview |
| Unavailable action | Check target selection, protection status, platform and displayed reason |
| Access denied | Check required permissions and active operations |
| BIC I/O error | Record the processing stage, byte position and error code; check the source device, connection and backup destination. Do not treat a failed backup as valid. |
| BIC or SHA-256 error | Do not treat the archive as verified; check an independent backup |
| Incorrect target size | Check image scope, actual capacity in bytes and target compatibility; a smaller whole-disk destination is not supported |
| ZIP creation failed | Check free space, destination path and any reported retained BIC file |
| Application fails to start | Check release runtime requirements and document the error and version |

Report issues through [GitHub Issues](../../issues), if enabled. Include the application version, operating system, affected feature, exact error message and reproducible observations. Do not publicly post private files, raw sector contents, confidential paths or device serial numbers.

## Safety and privacy

Boot, system, EFI, recovery and read-only areas are subject to special protection checks. A warning does not authorize bypassing those checks. Supported write operations revalidate the target before execution. No protection mechanism can eliminate all causes of data loss.

Settings and operation history are stored locally. On Windows, these are located under `%LOCALAPPDATA%/BlackIceCore`. Image downloads access external providers. BIC archives and reports may contain sensitive information and must be stored securely.

## License and terms of use

See the full [proprietary software license](LICENSE) (English and German).

**Copyright © 2026 Malte Speck. All rights reserved.**

BlackIce Core is proprietary software. Availability of an application package on GitHub does not make it open source or grant rights to its source code.

Use of the application version provided by the copyright holder is permitted exclusively for personal, private and non-commercial purposes. Sharing the official GitHub link is permitted. Business, commercial or institutional use, sale, rental, redistribution of application files and publication of modified versions require prior express permission from the copyright holder. Mandatory statutory rights remain unaffected.

The source code is not publicly available. Third-party components remain subject to their respective licenses independently of these terms. The installer retains third-party notices in ThirdPartyNotices. These notices remain applicable to bundled dependencies; the application's own license does not replace them.

The software is provided without a guarantee of fitness for a particular purpose, freedom from errors or uninterrupted availability. **Use at your own risk.** Mandatory statutory warranty and liability rights remain unaffected.

---

**BlackIce Core** · Disk Management · BlackIce Media · BIC Images

© 2026 Malte Speck
