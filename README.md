# Athena for MediaPortal 1.39

Unofficial port of the **Athena** skin (1.1.0.0 by wizard123) to MediaPortal 1.39,
x86 and x64. Athena is a clean native 1920x1080 skin with fanart, custom fonts
and plugin window skins.

## Status

| Item | Value |
|---|---|
| Package | `Athena-1.1.0.999-MP139.mpe1`, 42,109,087 bytes, 1,568 files |
| Extension GUID | `19421e6a-7963-4535-87c6-86496c6d1a92` |
| SHA-256 | `e4c033a30455a880b4b5d7f309cba73c4e5dd4c18c5b182b87568b4d83de3d28` |
| Static audit | 310 XML, 0 parse errors, 0 blocking issues, 0 unknown fonts; 85 unresolved textures are plugin-provided |
| Client test | x64 and x86: `Main: Skin is athena using theme Skin default`; Basic Home renders; baseline-only log messages |

## Port changes

- Trakt window IDs updated to MediaPortal 1.39: related movies 87277 -> 87263,
  related shows 87278 -> 87262, shouts 87260 -> 87280.
- Undefined plugin-skin fonts mapped to Athena fonts (Menutitle, TitanLight*,
  fontB*, font8/12B/16bold/18bold/20, fontQU).
- Custom fonts installed to `%Fonts%` and copied to `skin/athena/MPDefaultFonts`.
- The outdated bundled 2014 process plugins (`DriveFreeSpace.dll`,
  `LatestMediaHandler.dll`) are omitted; use the MediaPortal 1.39 ports instead.
  Skin files and all original themes/media are kept.

## Install

MediaPortal Configuration -> Extensions -> **File -> Install package** ->
`Athena-1.1.0.999-MP139.mpe1`, then select **athena** in the skin settings.

Origin and licence: see `NOTICE.md`.
