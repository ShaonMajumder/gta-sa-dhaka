# AGENTS.md — GTA San Andreas Dhaka Mod

## Project Goal

This repository contains development files for a non-destructive GTA San Andreas Bangladesh/Dhaka mod.

The original GTA San Andreas installation must remain untouched wherever possible.

All Bangladesh/Dhaka-specific assets, configuration, scripts, models, textures, and map changes should live inside dedicated mod-development directories, primarily:

```text
modloader/Dhaka/
```

The game installation itself is only the runtime/development environment. It is not part of the source repository.

---

## Core Rule

**Never modify original GTA San Andreas files directly unless explicitly instructed.**

Do not directly overwrite files in directories such as:

```text
models/
data/
audio/
anim/
text/
movies/
```

Do not modify archives such as:

```text
models/gta3.img
models/player.img
models/gta_int.img
```

If an original asset needs to be changed:

1. Copy or extract the required asset.
2. Place the modified version under `modloader/Dhaka/`.
3. Make the modification there.
4. Leave the original game asset unchanged.

The desired behavior is:

```text
Dhaka mod enabled
    -> modified Bangladesh/Dhaka content appears

Dhaka mod disabled
    -> original GTA San Andreas content appears
```

---

## Repository Scope

Git should contain only files created or modified specifically for this project.

Examples of files that SHOULD be committed:

```text
modloader/Dhaka/
tools/
docs/
AGENTS.md
.gitignore
README.md
```

Possible project content includes:

```text
modloader/Dhaka/textures/
modloader/Dhaka/models/
modloader/Dhaka/data/
modloader/Dhaka/maps/
modloader/Dhaka/scripts/
modloader/Dhaka/config/
```

Development utilities belong in:

```text
tools/
```

Documentation belongs in:

```text
docs/
```

---

## Files That Must Not Be Committed

Do not commit:

- GTA San Andreas executables
- original Rockstar game assets
- original IMG archives
- audio files from the base game
- game saves
- logs
- crash dumps
- screenshots
- generated cache files
- temporary exports
- third-party modding tools
- ASI loaders
- CLEO binaries
- MoonLoader binaries
- fastman92 Limit Adjuster binaries
- Mod Loader binaries
- other downloaded dependencies unless explicitly vendored
- files copied from the original GTA installation without modification

---

## Texture Workflow

For texture replacements:

```text
Original GTA asset
        |
        | extract/copy
        v
modloader/Dhaka/
        |
        | modify
        v
Dhaka replacement
```

Example:

```text
modloader/Dhaka/textures/billboards/
```

or whatever Mod Loader-compatible structure is required for that particular asset.

Never edit the original TXD inside `gta3.img`.

---

## Model Workflow

When replacing a GTA model:

1. Extract the original model only as a working reference.
2. Create the modified model.
3. Put the modified model in `modloader/Dhaka/`.
4. Do not overwrite the original GTA archive.
5. Remove temporary extracted originals once they are no longer needed.

If a model must exist in the repository, it should be a modified Dhaka project asset rather than an untouched Rockstar asset.

---

## Scripts

Project-created scripts should be kept under:

```text
modloader/Dhaka/scripts/
```

or:

```text
scripts/
```

depending on the scripting environment.

Examples may include:

```text
teleport.lua
dhaka_main.lua
traffic.lua
cng.lua
bus.lua
developer_tools.lua
```

Scripts should avoid hard-coded machine-specific absolute paths.

Prefer project-relative paths and configuration files.

---

## Development Tools

Custom utilities written for this project should go under:

```text
tools/
```

Examples:

```text
tools/clone_ipl.py
tools/find_texture.py
tools/validate_mod.py
tools/backup_asset.py
```

Generated output should normally go into the appropriate `modloader/Dhaka/` directory.

Temporary output should go into:

```text
tmp/
```

which must remain ignored by Git.

---

## Git Safety

Before committing, inspect:

```bash
git status
```

Only Dhaka-specific project files should appear.

If files such as these appear:

```text
gta_sa.exe
gta3.img
player.img
audio/
vorbisFile.dll
cleo.asi
fastman92limitAdjuster.asi
```

stop and correct `.gitignore` before committing.

Never use:

```bash
git add .
```

without first checking:

```bash
git status
```

Prefer:

```bash
git add modloader/Dhaka
git add tools
git add docs
git add AGENTS.md .gitignore README.md
```

---

## Non-Destructive Requirement

Every project change should ideally satisfy this test:

1. Launch GTA with the Dhaka mod enabled.
2. Confirm the modification appears.
3. Disable or temporarily rename `modloader/Dhaka/`.
4. Launch GTA again.
5. Confirm the original game behavior/assets return.

If disabling the Dhaka folder does not restore the original game, document any files installed outside the folder.

---

## External Dependencies

Some infrastructure may need to live outside `modloader/Dhaka/`, including:

- ASI Loader
- Mod Loader
- CLEO
- MoonLoader
- fastman92 Limit Adjuster

These are runtime dependencies, not project source.

Do not commit their binaries.

If configuration changes are required specifically for Dhaka, store a clean reference copy or documented patch under:

```text
config/
```

or:

```text
docs/
```

rather than committing an entire third-party installation.

---

## Backup Rule

Before modifying any file outside `modloader/Dhaka/`:

1. Determine whether the change can instead be implemented through Mod Loader.
2. If yes, use Mod Loader.
3. If not, make a backup.
4. Document exactly what changed.

Direct modifications to the vanilla installation are a last resort.

---

## Naming

Use descriptive Dhaka-specific names for new assets.

Prefer:

```text
dhaka_billboard_01.txd
dhaka_bus_01.dff
dhaka_police_01.txd
dhaka_teastall_01.dff
```

Avoid ambiguous names such as:

```text
new.txd
test2.dff
final_final.txd
```

---

## Initial Development Priority

The initial project should focus on low-risk reversible modifications:

```text
billboard textures
shop signs
posters
vehicle textures
player clothing
road signs
developer teleport scripts
```

Do not begin by modifying the full GTA map or cloning Los Santos unless explicitly requested.

---

## Agent Behavior

When working on this repository:

- preserve the original game
- prefer Mod Loader overrides
- make minimal changes
- keep changes reversible
- do not reorganize vanilla GTA files
- do not delete original files
- do not commit third-party binaries
- do not commit unmodified Rockstar assets
- explain any required change outside `modloader/Dhaka/`
- keep project-generated files clearly separated from runtime files
- inspect Git status before proposing a commit