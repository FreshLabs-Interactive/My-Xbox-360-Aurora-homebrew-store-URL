# NOVA WebUI — physical console test

Test date: 13 December 2026.

I tested the built-in Aurora NOVA WebUI on my own modified Xbox 360 Slim (Trinity). This is documentation of my test, not a claim that I developed Aurora or NOVA. Original credit goes to Team Phoenix and contributors.

## Test environment

| Component | Observed value |
| --- | --- |
| Motherboard | Trinity Retail |
| Dashboard/kernel | 2.0.17559.0 |
| Aurora | 0.7b r1655 |
| NOVA plugin | 0.7.1622 Beta |
| WebUI API | 3 |
| DashLaunch | 3.21 (601) |

## Observations

- NOVA initially failed its loading verification. I later successfully signed into the WebUI from my phone and viewed the console information. The exact cause of the initial loading failure is unconfirmed.
- The WebUI displayed live memory use and temperatures, hardware information, plugin feature status and the DashLaunch configuration.
- The screen capture interface opened successfully; I have not confirmed actual capture functionality.
- System LiNK was displayed as enabled; successful multiplayer connectivity was not established by this test.
- SmartGlass Reborn was not installed or tested as part of this successful NOVA connection.

## Example readings

| Sensor | Observed reading | Configured target | Configured shutdown |
| --- | ---: | ---: | ---: |
| CPU | 78.49 °C | 82 °C | 89 °C |
| GPU | 74.92 °C | 78 °C | 82 °C |
| Memory | 69.73 °C | 76 °C | 82 °C |
| Case | 40.89 °C | — | — |

RAM: 203.83 MiB used, 308.17 MiB free, 512 MiB total. These readings are a snapshot, not a stress test or recommended temperature settings.

## Screenshot privacy

Only permanently redacted copies should be published. Console keys, account credentials, console serial and ID, and local network identifiers must not appear. No original screenshots or private configuration files are included in this documentation.

## Test screenshots

[Download redacted NOVA WebUI screenshots](NOVA-redacted-screenshots.zip)

