# Athena for MediaPortal 1.39

## Original project

- Original repository: https://www.team-mediaportal.com/extensions/skins/widescreen/oneportal
- Original author(s): wizard123
- Licence: GNU GPL (stated in the original package notice).
- This repository is an unofficial MediaPortal 1.39 port maintained by the
  Mediaportal-Plugin-Team. All credit for the original work remains with its authors.

Unofficial port of the **Athena** skin (1.1.0.0 by wizard123) to MediaPortal 1.39,
x86 and x64. Athena is a clean native 1920x1080 skin with fanart, custom fonts
and plugin window skins.

## Status

| Item | Value |
|---|---|
| Package | `Athena-1.1.8.1-MP139.mpe1`, 55,056,692 bytes, 2,023 files |
| Extension GUID | `19421e6a-7963-4535-87c6-86496c6d1a92` |
| SHA-256 | `5ffbf6c025ba3ab39d83f7e2e9fe2605fa87fd86d821ced8b7a5a5cdc4a6f2a3` |
| Client test | x64 and x86: `Main: Skin is athena using theme Skin default`; Basic Home renders; baseline-only log messages; plugin sweep 56/56 windows open, 0 skin errors |

## Skin ownership of plugin layouts

Since version 1.1.1.0 the package ships the plugin layouts and media the skin
owns: 451 files that plugin packages used to install into the Athena skin
folder (VeraControl, MyPipes, Frustration, ClickfinderProgramGuide, MyFilms,
MySports, Trakt, MyHexxagon, MyVideoImporter, MP-TVSeries, MovingPictures and
37 more plugins), including the WorldPlaces layouts. `movingpictures.xml` and
`TVSeries.xml` carry the plugins' invisible compatibility stub controls; the
rest of those layouts is unchanged. 75 pre-existing Athena layouts that differ
from the plugin copies stay as they are (62 different, 4 binary, 7
controls-superset, 2 stubs-only).

Verified in the MediaPortal 1.39 x64 and x86 portable clients with the skin
package alone: 56/56 plugin windows open, 0 skin errors. Open: the older Athena
layouts of MPEIPlugin (`myextensions2.xml`) and ShowTimes (`ShowTimesGUI.xml`)
do not define every control the current plugin builds look up; those plugin
packages keep their own layouts until the Athena layouts are updated.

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
`Athena-1.1.2.0-MP139.mpe1`, then select **athena** in the skin settings.

Origin and licence: see `NOTICE.md`.

## Changes

- 1.1.2.0: MPEIPlugin compatibility stub controls added to the Extensions layouts where the skin's older layout lacked the bound control ids (myextensions2.xml 9/10/11, myextensions2settings.xml 3, myextensions2info.xml 9); P4 sweep after standalone install into both portable clients: MPEIPlugin window 801 opens on all 21 complete skins x64 and x86 with 0 missing controls, 0 skin errors.

## ShowTimes layout (1.1.3.0)

The skin now owns the ShowTimes layout: `tree/skin/athena/ShowTimesGUI.xml` carries the per-skin layout ShowTimes 1.5.19 shipped, moved into the skin package. The older skin layout lacked the controls the plugin binds (listcontrol 50, headerLabel 51, detailsText 52, statusLabel 53, posterImage 55, fanartImage 56). ShowTimes 1.5.20 no longer ships skin files.

Package 1.1.3.0 rebuilt with the new layout (same payload file set). P4 sweep after standalone install into both portable clients: ShowTimes window 7111992 opens on x64 and x86, 0 missing controls, 0 log errors, 0 skin errors (logs/sweep-showtimes-fix-x64.log, logs/sweep-showtimes-fix-x86.log).

## MyFilms layout (1.1.4.0)

The skin carries the controls the MyFilms plugin binds (MyFilmsGUI.MyFilms [SkinControl] ids): `tree/skin/athena/MyFilms.xml` now has compat stub 2080 typed animation (GUIAnimation) instead of image, which MediaPortal logged as a type conversion error on window load. The stubs are 1x1 at -10,-10, visible no; no design changes. MyFilms 6.1.5.1 no longer ships skin files.

Package 1.1.4.0 rebuilt with the replaced layout member(s) (tree/skin/athena/MyFilms.xml); bytes otherwise identical to the previous package. P4 sweep after standalone install into both portable clients: MyFilms window 7986 opens on x64 and x86, 0 missing controls, 0 skin errors; no MyFilms layout or control type errors in MediaPortal.log (logs/sweep-myfilms-final-x64.log, logs/sweep-myfilms-final-x86.log).

## WorldPlaces layout (1.1.5.0)

WorldPlaces 2.1.22 no longer installs skin files; the skin owns its WorldPlaces layouts. `tree/skin/athena/WorldPlaces.xml`, `tree/skin/athena/WorldPlacesOverlay.xml` now carry WorldPlaces 2.1.22 layouts from the plugin repository Skins/Athena: status label id 8, list facade view, map image id 51 (#WorldPlaces.LocationItemMapImage), zoom button id 5 (#WorldPlaces.TranslationZoomMap), overlay #WorldPlaces.OverlayImage/#WorldPlaces.OverlayFooter.

Package 1.1.5.0 rebuilt with the replaced layout member(s); bytes otherwise identical to the previous package. P4 sweep in both portable clients: WorldPlaces window 7981 opens on all 21 selectable skins x64 and x86, 0 missing controls, 0 skin errors (logs/sweep-wp-fix-x64.log, logs/sweep-wp-fix-x86.log).

## MyFilms detail layout compatibility (1.1.6.0)

MyFilms 6.1.5.1 no longer installs skin files; the skin owns its MyFilms layouts. `MyFilmsDetail.xml`, `MyFilmsDialogRating.xml` now carry the invisible MyFilms compatibility stubs the plugin binds ([SkinControl] fields of MyFilmsDetail / MyFilmsDialogSetRating: facadePersons 50, facadeMovieThumbs 51, ImgMovieThumbsDir 1002, dummyFacadeMovieThumbsAvailable 45, BtnMaj/BtnFirst/BtnLast 107/106/105, BtnTraktMenu 110, ImgDetFilm/ImgDetFilm2 2024/2023, ImgID2001/2002/2003/2012, ImgDD 2072, m_SearchAnimation 2080, ImgFanart/ImgFanartDir 1000/1001; rating dialog LblRating 5) and the rating heading (id 2) is a fadelabel like the plugin's own layout. Stubs are 1x1 at -10,-10 with `visible no`; no design changes. 

Package 1.1.6.0 rebuilt with the replaced layout member(s); bytes otherwise identical to the previous package. P4 sweep in both portable clients: MyFilmsDetail window 7987 and MyFilmsDialogRating window 7988 open on all 21 selectable skins x64 and x86, 0 missing controls, 0 type errors, 0 skin errors (logs/sweep-myfilms-detail-x64.log, logs/sweep-myfilms-detail-x86.log).

## MediaPortal 1.39 plugin layout fixes (1.1.7.0)

Round-2 plugin layout fixes for MediaPortal 1.39: `hbar1.png`, `hiddenmenu_tab_up.png`, `music_logo.png`. Control types in the plugin-owned [SkinControl] layouts match the classes the plugins cast to, missing textures are shipped by the skin, SleepControl (window 3360) and HTPCInfoSummary carry the controls the plugins bind.

Package 1.1.7.0 rebuilt with the replaced/added payload members; bytes otherwise identical to the previous package. Retested in both portable clients after the round-2 fixes; see mp-tools/final-verification for the per-case evidence.

## MediaPortal 1.39 REVIEW baseline fixes (1.1.8.1)

MediaPortal 1.39 skin layout fix.

* Add `SkinInfo.xml` (window 7982, MediaPortal.Plugins.mySkinInfo.GUISkinInfo) with the contract controls 0, 1, 2 and 3 (skin info page with Back control). The skin previously had no layout for window 7982, so the plugin window fell back to the missing-skin-file screen.
* Package 1.1.8.1 rebuilt with the added payload member; all other bytes unchanged.
* Retested in both portable MediaPortal 1.39 clients (x64/x86); the SkinInfo window opens with the skin info page and Escape returns to Basic Home.
