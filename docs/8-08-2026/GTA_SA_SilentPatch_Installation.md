# GTA San Andreas - SilentPatch Installation Record

## Problem

GTA San Andreas was having compatibility/input issues:

-   The game initially appeared stuck at the **NVIDIA startup screen**.
-   Clicking allowed the game to continue to the main menu.
-   **Mouse clicks sometimes stopped working** or behaved
    inconsistently.

## Patch Sources

Official GTA San Andreas patches/mods page:
<https://silentsblog.com/mods/gta-sa/#silentpatch>

-   **SilentPatch:** listed on the official Silent's Blog GTA San
    Andreas page as Build 34, last updated July 31, 2026.
-   **SilentPatch source code:** <https://github.com/CookiePLMonster/SilentPatch>
-   **Silent's ASI Loader:** available from the Silent's ASI Loader
    section on the same official GTA San Andreas page.

## Changes Made

### 1. Installed Silent's ASI Loader

Copied these files into the GTA San Andreas **root directory** (the
folder containing `gta_sa.exe`):

``` text
vorbisFile.dll
vorbisHooked.dll
```

These files provide the **ASI Loader**, allowing GTA San Andreas to load
`.asi` plugins.

### 2. Installed SilentPatch

Copied these files into the same GTA San Andreas root directory:

``` text
SilentPatchSA.asi
SilentPatchSA.ini
```

-   `SilentPatchSA.asi` - the SilentPatch plugin.
-   `SilentPatchSA.ini` - SilentPatch configuration file.

## Current Installation

The relevant files in the GTA San Andreas directory are now:

``` text
GTA San Andreas\
├── gta_sa.exe
├── vorbisFile.dll
├── vorbisHooked.dll
├── SilentPatchSA.asi
├── SilentPatchSA.ini
├── data\
├── models\
└── ...
```

## Purpose

This setup is intended to improve compatibility of the classic GTA San
Andreas PC version with modern Windows and help address the
**intermittent mouse/input problem**.

## Status

-   **ASI Loader:** Installed
-   **SilentPatch:** Installed
-   **Next step:** Restart GTA San Andreas and test whether mouse
    clicking remains reliable in the main menu and during gameplay.
