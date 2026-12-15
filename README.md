<h1 align="center">Heavyocity Forzo Modern Brass - Cinematic Brass Ensemble Plugin for Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-06b6d4?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Heavyocity Forzo Modern Brass - cinematic brass ensemble, dynamic articulations, ensemble effects, brass plugin</i></p>

<p align="center"><img src="./assets/cover.png" alt="Heavyocity Forzo Modern Brass on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 Windows Installer</h2>

<p align="center">
  <a href="https://josesethi23.github.io/heavyocity-forzo-modern-brass/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release
​
* Added a per-articulation dynamics curve editor to the Articulation page, with curves saved inside the preset file.
* Fixed an issue where ensemble effect tails were cut short when switching articulations under sustain pedal.
* Improved streaming performance for the 6-layer brass stacks, cutting first-note latency on cold preset loads.
* Removed the legacy 32-bit VST2 build; the installer now registers VST3 and AAX only.
* Updated the preset browser to sort by articulation set and to show patch size before loading.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-11 | Dynamics curve editor, tail fix, faster patch streaming |
| 2026.1 | 2025-11-04 | New ensemble effect presets, browser sorting, AAX fixes |
| 2025.4 | 2025-08-19 | Layer balance macros, memory reduction, installer cleanup |
| 2025.3 | 2025-05-27 | Articulation keyswitch remap, VST3 stability fixes |
| 2025.2 | 2025-03-06 | Round-robin brass sustains, preset backup export |

## Core features

* Layers multiple cinematic brass ensembles with independent dynamics per layer.
* Provides dynamic articulations including sustains, staccatos, swells, and rips.
* Includes ensemble effects such as room blending, width control, and saturation stages.
* Maps articulations to keyswitches with a remappable keyswitch editor.
* Stores articulation, effects, and mix settings in a single preset file.
* Supports VST3 and AAX plugin formats on Windows 10 and Windows 11.
* Runs round-robin sample playback for repeated sustain notes to reduce machine-gun repetition.
* Exports preset backups to a single archive for moving between machines.

## Migration from previous versions

Version 2026.2 changes the preset file format to include dynamics curve data, so presets saved in 2025.x open with default curves until you save them again. The legacy 32-bit VST2 build is gone, and projects that referenced it will need the VST3 plugin reloaded on the affected tracks. User settings moved from the Documents folder to the AppData Roaming location.

Before upgrading, open the plugin and use Export Preset Backup to write a single archive of your current presets and settings. Run the 2026.2 installer, then use Import Preset Backup in the browser to restore your library; re-save any presets you want to carry the new curve data.

## FAQ

### Do my 2025.x presets still load in 2026.2?

Yes. They open with default dynamics curves, and saving the preset once writes the new curve data into the file.

### Why did my DAW report a missing plugin after updating?

The 32-bit VST2 build was removed. Reload the VST3 version on tracks that referenced the old plugin.
​
### Where are my settings stored now?

Settings live under AppData Roaming. Use Export Preset Backup before upgrading if you want a portable copy.

### Can I run the 2026.x and 2025.x installers side by side?

No. The installer replaces the previous version in place, so back up presets before upgrading.

## Notes

Heavyocity and Forzo Modern Brass are trademarks of Heavyocity Media, Inc. Windows is a trademark of Microsoft Corporation. This page describes the Windows plugin release and is not affiliated with or endorsed by Heavyocity.

<!-- m:fea747c6d2 -->

