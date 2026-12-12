# Alternative Xbox 360 Aurora Homebrew Store

My custom repository for Derf's Xbox 360 Homebrew Store Aurora script.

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
- The listed third-party downloads are linked to their original distributors. I host selected homebrew archives in the [packages folder](../packages/), but no commercial games, DLC or ROM files.
- The download URLs were checked against published catalogues and GitHub release metadata, but **I have not tested every download on my Xbox 360**. GitHub Releases links may redirect and might not be followed by all script versions.
- Use homebrew emulators with homebrew/public-domain or otherwise lawfully obtained game files.
- Do not use trainer modifications in online multiplayer.

## Credits and independent source references

- [CREDITS.md](CREDITS.md) — original authors and project contributors, including community websites **outside GitHub**.
- [REFERENCES.md](REFERENCES.md) — **all investigated GitHub repositories**, official releases, ConsoleMods, RealModScene, XPGamesaves, Digiex, GBAtemp, mirrors, and unresolved source attributions.
- The [supplied 23-file collection on Google Drive](https://drive.google.com/drive/folders/1xheK3JikYmvre3bs7eFpNXEDBoWwZ1jJ) is an inventory/reference, **not the official developer release source**; individual files must be verified.
- **Forum posters / archive collectors are credited as posters / collectors**, while the trainer's actual developer is credited independently where identifiable.
- Do not remove original `LICENSE`, `COPYING`, `NOTICE` or project credits, and check redistribution permission before rehosting third-party binaries.
- The references catalogue is documentation; it does **not** automatically add untested .xex or ZIP files to the Aurora install menu.

## References and attribution

- [ConsoleMods Homebrew Store documentation](https://consolemods.org/wiki/Xbox_360:Homebrew_Store)
- [ConsoleMods project catalogues](https://consolemods.org/wiki/File:ConsoleModsRepo.ini)
- [XboxInput developer](https://github.com/bloxmaster0811/XboxInput)

I maintain this curated collection. I may add further trainers, emulators, skins, themes and plugins once their direct download links and installation paths have been checked.
