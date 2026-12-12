<h1 align="center">Oxygen Forensic Detective - Mobile and Cloud Forensics Toolkit on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-0a7ea4?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Oxygen Forensic Detective - mobile extraction, cloud data analysis, forensic imaging, SQLite parsing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Oxygen Forensic Detective on Windows, reference page banner" width="100%"></p>

<h2 align="center">🔧 Download and Install</h2>

<p align="center">
  <a href="https://jeremys20.github.io/oxygen-forensic-detective/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Oxygen Forensic Detective

Oxygen Forensic Detective is a Windows digital forensics suite by Oxygen Forensics for extracting and analyzing data from mobile devices, app backups, and cloud services. Examiners use it to parse communication logs, location artifacts, and media into reviewable case data.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Quad-core 2.0 GHz | 8-core 3.0 GHz or faster |
| RAM | 8 GB | 32 GB |
| Network | Internet access for cloud acquisition | Wired connection, isolated forensic VLAN |
| Storage | 20 GB free | 500 GB SSD plus external evidence drive |
| Device access | USB 2.0 port | USB 3.0 port with write-blocking cable |

## Recipes

### Recipe 1: Acquire a logical extraction from an Android phone

Pull contacts, call logs, and app data over ADB without rooting the handset.

1. Connect the device over USB and enable USB debugging in Developer options.
2. Open the Data Extraction wizard and pick the Android logical extraction method.
3. Tick the app data sets to collect, then start the extraction and monitor progress.
4. Save the resulting .ofd case file to your evidence drive.

**Gotcha:** If the phone prompts for backup authorization mid-run, unlock the screen and tap Allow or extraction stalls silently.

### Recipe 2: Import a cloud app token and pull cloud records

Use an authorization token from the device to collect cloud service data.

1. Extract the target app from the device using the Cloud acquisition method in the wizard.
2. Sign in with the account credentials when the embedded browser opens.
3. Select the cloud service to pull and confirm two-factor codes on the source phone.
4. Let the download finish and review the imported cloud section in the case tree.

**Gotcha:** Expired tokens return empty results without an error, so re-authenticate before assuming the account is cleared.
​
### Recipe 3: Browse and filter chat conversations in a parsed case

Narrow a messaging dataset down to one contact or date range for review.

1. Expand the Messaging section in the case explorer and open the app profile.
2. Apply a date range filter in the timeline bar above the conversation list.
3. Search by contact name or phone number in the filter field.
4. Export the filtered thread to PDF for the case report.

**Gotcha:** Some apps store deleted messages recoverable only from the SQLite WAL or journal files, so enable deleted data recovery before filtering.

### Recipe 4: Parse a standalone SQLite database from an app backup

Load a raw database file and map its tables to readable artifacts.

1. Open the SQLite viewer from the tools menu and add the .db file from the backup folder.
2. Pick the table holding the messages or contacts and preview rows.
3. Assign column meanings in the parser dialog to convert raw fields into readable records.
4. Save the parsed set back into the open case.
​
**Gotcha:** Databases copied while the app was running may be inconsistent, so request a fresh extraction rather than chasing corrupt rows.

### Recipe 5: Build a timeline of location and communication events

Combine GPS, cell, and message artifacts into a single chronological view.
​
1. Open the Timeline view from the case toolbar.
2. Add layers for location, calls, and messaging from the artefact selector.
3. Set the start and end date range of interest.
4. Export the timeline to XLSX for the analyst review package.

**Gotcha:** Timestamps stored in UTC are adjusted by device timezone settings, so confirm the offset before comparing events across sources.

### Recipe 6: Generate an export package for court submission

Produce a reviewable bundle with the artefacts and hashes intact.

1. Select the sections to include in the case tree, right-click, and choose Export.
2. Pick the output format, such as PDF, XLSX, or a native case bundle.
3. Enable the hash manifest option to record integrity values.
4. Write the package to the evidence drive and record its hash in your chain-of-custody log.

**Gotcha:** Exports placed on the same drive as the working case can be overwritten by later re-parses, so always target a separate volume.

## FAQ

### Does Oxygen Forensic Detective support iOS backups without jailbreak?

Yes, it imports iTunes and Finder backups and performs logical acquisition from locked or unlocked iOS devices depending on the OS version and available credentials.

### Which cloud services can Oxygen Forensic Detective collect from?

It supports major services including Google, iCloud, Microsoft, WhatsApp, and several social apps, depending on token availability and account access.

### Can I open an .ofd case file on a different workstation?

Yes, the case file is portable, but you need the same or newer product version installed, and dependent license modules must be activated on the target machine.

### How does Oxygen Forensic Detective handle deleted data recovery?

It scans SQLite free blocks, WAL files, and file system unallocated space during extraction, and recovered items are flagged in the parsed views for examiner review.

## Notes
​
Oxygen Forensic Detective is a commercial product of Oxygen Forensics, Inc. Windows, Android, iOS, and third-party app names are trademarks of their respective owners. Feature availability depends on the licensed edition and the firmware or app version under examination.

<!-- m:6ee93b1c06 -->
