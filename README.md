# HighFleet Media Loader

Standalone HighFleet Modloader asset loader for Steam 1.163.

Scans **only** `<game>/Modloader/assets/` recursively for `*.res` manifest files, and appends
each missing `Include Modloader/assets/...` line to `<game>/Media/media.res` (backing it up to
`Media/media.res.before-assets` first). Other folders such as `Modloader/ext_ed`,
`Modloader/hf_extended_editor` and `Modloader/manual` are ignored.

On the first launch after adding or changing a `.res` file under `Modloader/assets/`, the loader
updates `Media/media.res`, intentionally freezes every other game thread and parks its Modloader
worker thread with a console/log notice. Close the game manually and launch it again so the engine
parses the new media. When every asset `.res` is already included it does nothing.

**HighFleet Steam 1.163 only · Requires [Modloader v4.2.0-preview.1](https://github.com/logdot/Highfleet-Modloader/releases/tag/v4.2.0-preview.1)**

[Report an issue](https://github.com/Duumvir-hf/hf_media_loader/issues) · [Releases](https://github.com/Duumvir-hf/hf_media_loader/releases)

## Install

1. Close the game and install Modloader.
2. Copy `hf_media_loader.dll` from `release/Modloader/mods/` into the game's `Modloader/mods/`.
3. Put each mod's asset files (`.res` manifests, textures, locale files) under the game's
   `Modloader/assets/` (subfolders are scanned recursively).

## Plug-n-play part modules

This DLL also writes cut-out part modules from `Modloader/assets/modules/**/*.seria` into the on-disk `Libraries/parts.seria` and/or `Libraries/OL.seria` files at startup, before the game loads its libraries (not a runtime-only overlay).
A module file contains a `Body` cut-out from `parts.seria` (copy the block including its `m_children=15` line) and/or a `Stats` cut-out from `OL.seria` (including its `m_stats=2051` line); full library exports work too.
Every module file is validated first: bad braces, non-UTF-8 files and `Body`/`Stats` blocks without `m_oid` are logged and skipped without touching the libraries.
Existing OIDs always win; duplicate module OIDs are ignored with a warning.
Writes go through a synced temp file, a backup to `Libraries/parts.seria.exted_modules.bak` / `Libraries/OL.seria.exted_modules.bak`, and an atomic rename.
Injected OIDs are recorded in `Modloader/assets/.exted_modules_manifest.tsv`; deleting a module file and launching again removes its injected entries (entries you added yourself are left alone), and relaunching unchanged is a no-op with no duplicates.
The module merge runs before the `media.res` check, so it still happens on a launch that intentionally freezes for a new `.res` Include; check the Modloader log for merged/removed/skipped OIDs.

## Development

```sh
cargo test --locked
cargo build --release --locked
```

The build outputs `target/x86_64-pc-windows-msvc/release/hf_media_loader.dll`
(also copied to `release/Modloader/mods/hf_media_loader.dll` for packaging).

## Credits

Media-include protocol code is adapted from `hf_manual` v0.1.0 (MIT, Copyright (c) 2026 Duumvir-hf);
see `LICENSE.hf_manual`. Built on logdot's
[Highfleet-Modloader](https://github.com/logdot/Highfleet-Modloader).
