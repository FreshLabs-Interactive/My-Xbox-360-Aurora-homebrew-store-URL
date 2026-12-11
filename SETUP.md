# Alternative Xbox 360 Aurora Homebrew Store

A starter custom repository for Derf's Xbox 360 Homebrew Store Aurora script.

## Add to Aurora

In Aurora Homebrew Store, add this main repository INI URL:

```text
https://raw.githubusercontent.com/mfuery786/Alternative-Xbox-360-Aurora-homebrew-store-URL/main/repository.ini
```

Only enter **repository.ini**. The other INI files open automatically as categories.

You do not need GitHub Pages for this raw.githubusercontent.com address. If you later rename this GitHub repository, the URL and submenu URLs must be changed.

## Included

- Controllers: XboxInput v1.4.2 XEX (downloads a file, **does not** auto-enable the plugin).
- Applications: GamePad 36ster, FFPlay, TimeFixer.
- Offline trainers: XPG Chameleon (not a complete game-by-game trainer archive).
- Emulators: XeBoyAdvance, SNES360 patched, RetroArch 360.
- Dashboards and Aurora scripts: links to the existing ConsoleMods menus, rather than repackaging them.

## Safety and compatibility

- **Do not overwrite `launch.ini` or the existing Nfinite Live plugin setup.** Back up `launch.ini` before changing DashLaunch plugins.
- XboxInput is incompatible with HidDriver360. Check its developer instructions before enabling it.
- The listed third-party downloads are linked to their original distributors. This repository does not host console binaries, commercial games, DLC or ROM files.
- Download URLs were checked against published catalogues and GitHub release metadata, but **their operation from a real Xbox 360 has not been tested**; the XboxInput GitHub Releases link redirects and might not be followed by all script versions.
- Use homebrew emulators with homebrew/public-domain or otherwise lawfully obtained game files.
- Do not use trainer modifications in online multiplayer.

## References and attribution

- [ConsoleMods Homebrew Store documentation](https://consolemods.org/wiki/Xbox_360:Homebrew_Store)
- [ConsoleMods project catalogues](https://consolemods.org/wiki/File:ConsoleModsRepo.ini)
- [XboxInput developer](https://github.com/bloxmaster0811/XboxInput)

This is an initial curated collection. Additional trainers, emulators, skins, themes and plugins can be added after their direct download links and installation paths are checked.
