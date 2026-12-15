<h1 align="center">Scirra Construct Classic - Event-Driven 2D Game Builder for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-6366f1?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Scirra Construct Classic - 2D game prototyping, event sheet logic, scene editor, sprite animation</i></p>

<p align="center"><img src="./assets/cover.png" alt="Scirra Construct Classic on Windows, reference page banner" width="100%"></p>

<h2 align="center">🛠️ Download for Windows 10/11</h2>
​
<p align="center">
  <a href="https://khaleddev187.github.io/scirra-construct-classic/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a layout preview pane to the Event Sheet editor so changes to object positions can be checked without switching tabs.
* Fixed a crash when importing sprite strips with more than 240 frames into the Animation Editor.
* Improved project save times by roughly 30 percent on layouts containing more than 500 objects.
* Removed the legacy DirectX 8 renderer from the Export dialog, leaving DirectX 9 and Direct3D 11 as the only runtime options.
* Updated the bundled Lua scripting runtime to 5.4.7, which resolves string library edge cases in behavior scripts.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 15.2.1 | 2026-02-18 | Event sheet preview pane, sprite import crash fix, faster saves |
| 15.2 | 2026-01-27 | DirectX 8 renderer removed, Lua 5.4.7, new tiling behavior |
| 15.1.3 | 2025-12-09 | Pathfinding fix, object picker sorting, export dialog cleanup |
| 15.1 | 2025-11-04 | Object pool behavior, timeline scrubbing, .capxml import fixes |
| 15.0.2 | 2025-09-30 | Sprite editor zoom fix, audio buffer overflow patch, German UI strings |

## Core features

* Event sheets that bind conditions and actions to objects without code.
* Layout editor with layers, parallax values, and grid snapping.
* Sprite and animation editor supporting strips, grids, and per-frame collision masks.
* Behaviors library covering platformer movement, physics, pathfinding, and object pooling.
* DirectX 9 and Direct3D 11 runtimes for exporting Windows executables.
* Lua scripting hooks for custom behaviors and runtime extensions.
* Project files in the .cap and .capxml formats with XML based import and export.
* Debugger with object watch list, breakpoint stepping, and frame timing readout.
​
## Migration from previous versions

Projects saved in the 14.x series open in 15.2 without conversion, but the legacy DirectX 8 renderer, the swf export target, and the old particle object are gone. Layout and event sheet data now lives in the .capxml format only, and runtime settings moved from the project properties panel into the new Export options dialog. If your projects referenced the particle object, replace it with the sprite based particle behavior before upgrading.

Back up your Construct folder under `%USERPROFILE%\Documents\Construct` and your installed settings under `%APPDATA%\Scirra\Construct Classic` before installing 15.2.1 over an existing 14.x install. Run the installer, let it import project settings when prompted, then open each .cap project once and re-save it as .capxml. Keep the backup until exports and behaviors have been verified on a test build.

## FAQ

### Can I open .cap projects created in version 12 or earlier?
Yes. Import them through File, Import, Construct Project, and choose the upgrade option when the format notice appears. The project is rewritten as .capxml.

### Why is the DirectX 8 renderer missing from the Export dialog?
It was retired in 15.2 because the runtime no longer ships the required redistributables. Any project set to DirectX 8 falls back to DirectX 9 on first export.

### Where are application settings stored after the 15.x update?
Per-user settings moved to `%APPDATA%\Scirra\Construct Classic\settings.ini`. The installer copies the old registry values into this file during the upgrade.

### Do behaviors created with the old SDK still load?
Behaviors compiled against the 14.x SDK need a rebuild with the 15.x headers. Source-level behaviors written in Lua continue to load without changes.

## Notes

Construct Classic is a product of Scirra Ltd. Construct, Construct Classic, and the Scirra name are trademarks of Scirra Ltd. Windows is a trademark of Microsoft Corporation. Release dates and version numbers listed here refer to the Construct Classic 15.x line for Windows 10 and Windows 11.

<!-- m:b8874f34e4 -->

