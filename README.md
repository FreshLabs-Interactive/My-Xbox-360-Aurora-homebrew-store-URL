# Alternative-Xbox-360-Aurora-homebrew-store-URL

Created and maintained by **[FreshLabs Interactive](https://https://github.com/FreshLabs-Interactive)**.

I maintain this alternative repository URL for **Derf's Xbox 360 Homebrew Store Aurora script**, for modified Xbox 360 consoles that run homebrew.

![Screenshot](docs/images/image-1797173099594.jpg)

## Add this repo to Aurora

Enter the main index URL in the Aurora Homebrew Store:

```text
https://raw.githubusercontent.com/FreshLabs-Interactive/My-Xbox-360-Aurora-homebrew-store-URL/main/repository.ini
```

The index links to `controllers.ini`, `utilities.ini`, `trainers.ini`, `emulators.ini` and the existing ConsoleMods dashboard and scripts menus.

## Troubleshooting — applications installing in the wrong folder

If homebrew applications are being installed into `Hdd1:\Mod Menus\` or another unexpected folder instead of `Hdd1:\Apps\`, check the Script Data assignments in Aurora:

1. From Aurora's main screen, press **Start** and open **Content > Manage Paths**.
2. Select `Hdd1:\Apps\` and set **Script Data** to **Applications**.
3. Set **Script Data** to **None** for other scan paths incorrectly assigned to Applications, such as Mod Menus or a separate DashLaunch folder. Leave the scan paths and existing files intact.
4. Save the settings and reopen the Homebrew Store. Check the destination displayed before confirming a download.

On my console, this corrected the displayed installation destination for 360DiscScan to `Hdd1:\Apps\DiscScan\360DiskScan.xex`. The destination was verified in the store's confirmation dialog; this does not establish that the application itself installs or runs successfully.

Changing these settings does not move previously downloaded files. Back up existing application folders before relocating them, and check that they work in the new location before removing old copies.

## XboxInput v1.4.2 — manual installation required

XboxInput is maintained by **[bloxmaster0811](https://github.com/bloxmaster0811/XboxInput)** and its upstream contributors. See the [original project credits and GPL-3.0 licence](https://github.com/bloxmaster0811/XboxInput) and the [official v1.4.2 release](https://github.com/bloxmaster0811/XboxInput/releases/tag/v1.4.2). I did not develop XboxInput.

> **Warning:** Direct installation of XboxInput through the Aurora Homebrew Store currently fails in my testing. Use the manual installation method below instead.

1. On your PC, download [XboxInput v1.4.2](packages/controllers/XboxInput-v1.4.2-Aurora.7z) and extract the archive.
2. Transfer the extracted `XboxInput.xex` to the root of the console's internal hard drive (`Hdd1:\`) using a USB stick and Aurora's File Manager, or FTP from your PC.
3. Back up your existing `launch.ini`. In DashLaunch, open Plugins and select an unused plugin slot (for example, plugin 3 if it is free). Point it to `Hdd1:\XboxInput.xex`. Do not overwrite an occupied slot.
4. Save your DashLaunch configuration to the internal hard drive and restart the console.
5. Connect a compatible controller using a USB data cable and test it in Aurora.

I successfully tested the USB installation method; FTP is an alternative file-transfer method. I have not yet confirmed the cause of the Homebrew Store installation failure.

### Compatibility note — Xbox Series X controller

I successfully tested XboxInput v1.4.2 over USB for ordinary dashboard navigation, but I found that it was not a complete replacement for my original Xbox 360 controller. In my testing with Freestyle Dash 3, some inputs did not work as expected: I could select the avatar/profile sign-in option with my original Xbox 360 controller but not with my Series X controller. I have not confirmed reliable console power-on or DashLaunch startup shortcuts with my Series X controller.

I recommend keeping an original Xbox 360 controller available for sign-in, startup and dashboard shortcuts. These are my observations on my own console, not a confirmed limitation of every controller or dashboard. I have not fully tested gameplay compatibility or confirmed the underlying cause.

## Repository layout

- [`packages/apps/`](packages/apps/) — application archives.
- [`packages/controllers/`](packages/controllers/) — controller plugin archives.
- [`docs/`](docs/) — setup guide, credits and references.
- The main and category INI files remain in the repository root to preserve the existing store URLs.
  
Issues, Feedback and Support

If you encounter any issues, installation problems or broken download links, please report them through the "Issues tab" (https://github.com/FreshLabs-Interactive/My-Xbox-360-Aurora-homebrew-store-URL/issues).

Questions, feedback and suggestions for future improvements are welcome.

If you are an original developer, author or contributor and have not been credited correctly, or your credit is missing, please let me know through the Issues tab so I can correct it.

All original developers and contributors deserve proper recognition for their work.

## Credits and reference sources

**I did not create the featured software.** Every developer, contributor, community author, pack maintainer and original project retains full credit.

- [**CREDITS.md**](docs/CREDITS.md) — named original developer/maintainer attributions; credits for non-GitHub forums and archive compilers; unverified authors noted.
- [**REFERENCES.md**](docs/REFERENCES.md) — complete references, **including original GitHub repositories AND websites not on GitHub** (ConsoleMods, RealModScene, XPGamesaves, Digiex, GBAtemp and more).
- [**SETUP.md**](docs/SETUP.md) — installation details, compatibility warnings and licence/redistribution notes.

Community mirrors such as [the Google Drive homebrew collection](https://drive.google.com/drive/folders/1xheK3JikYmvre3bs7eFpNXEDBoWwZ1jJ) and [alex6587's RealModScene collection](https://www.realmodscene.com/index.php?/topic/11302-treners-big-collection-and-save-editors/) are preservation/discovery sources, **not evidence of authorship**. Same-name files are not necessarily byte-identical to official releases.

## Important notices

- No commercial game, DLC, or ROM downloads are included in this catalogue.
- Never remove copyright notices, `LICENSE` files or upstream credits from any package.
- Linking upstream source does not necessarily permit public redistribution of a binary; check its own licence.
- DashLaunch plugins can require manual setup. Do not overwrite an existing `launch.ini` or stealth-server plugin configuration.
- New discoveries documented in the references **are not automatically available for download** until their package format, source and installation path are checked.

## Physical console testing

- [NOVA WebUI — physical console test](docs/testing/nova/README.md)




