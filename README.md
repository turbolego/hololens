# hololens

Static GitHub Pages site for sideloading Turbolego apps on Microsoft HoloLens (1st gen).

Live site: https://turbolego.github.io/hololens/

The site is built for the old Edge Legacy (EdgeHTML) browser in the HoloLens 1 headset, up to Edge 18 / Windows 10 1809. It uses plain HTML, CSS and ES5 JavaScript: no frameworks, build step, web fonts, service workers, or modern JavaScript syntax. The app list is first; browser compatibility, device facts and sideload steps are in three tabs.

On load, the page calls GitHub's `/releases/latest` endpoint for each public app and updates the version, date, package link, release notes and any dependency/certificate assets included in the newer release. It caches for 5 minutes and keeps the static versions if the API is unreachable; "Check now" forces a refresh.

## Contents

- `index.html` — app catalog with direct `.appx` / `.msix` links, dependency packages, the Turbolego test certificate, and Device Portal sideload instructions.
- `assets/` — HoloLens screenshots used by the app cards.
- `.nojekyll` — serve files as-is.

## Public apps with packaged builds

| App | Latest release | Package |
| --- | --- | --- |
| HololensIKEA | v1.0.35.0 | x86 `.appx` plus .NET Native 2.2 / VCLibs dependencies and test certificate |
| HololensSatelliteViewer | v1.0.7.0 | x86 `.appx`; .NET Native 1.7 / VCLibs dependencies are in v1.0.1 |
| HololensAirplaneViewer | v1.0.19.0 | x86 `.appx`; .NET Native 1.7 / VCLibs dependencies are in HololensSatelliteViewer v1.0.1 |
| HololensHermes | v1.0.38.0 | x86 `.msix`; needs VCLibs 14 and .NET Native 2.2 dependencies; experimental prototype |

`HololensGo` has source but no GitHub Release. Private repositories are not linked from this public page.

## Notes

- HoloLens 1 has no App Installer. Use the Windows Device Portal (Apps > Deploy apps) or Visual Studio / `WinAppDeployCmd.exe` to install.
- All published apps are x86 and target `Windows.Holographic` 10.0.17763 (1809) or later.
- The Turbolego test certificate (`CN=BB1A7F2A-A87C-44C8-8C14-84C6486E7E75`) is valid from 16 Sep 2026 to 16 Sep 2027.
- Hermes is an incomplete prototype and its release is signed with a per-build certificate that CI does not publish.
- Package links and versions were checked on 15 Dec 2026.
