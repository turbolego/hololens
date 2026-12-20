# hololens

Static GitHub Pages site for sideloading Turbolego apps on Microsoft HoloLens (1st gen).

Live site: https://turbolego.github.io/hololens/

The site is built for the old Edge Legacy (EdgeHTML) browser in the HoloLens 1 headset, up to Edge 18 / Windows 10 1809. It uses plain HTML, CSS and ES5 JavaScript: no frameworks, build step, web fonts, service workers, or modern JavaScript syntax. The app list is first; browser compatibility, device facts and sideload steps are in three tabs.

On load, the page calls GitHub's `/releases/latest` endpoint for each public app and updates the version, date, package link, release notes and any dependency/certificate assets included in the newer release. It caches for 5 minutes and keeps the static versions if the API is unreachable; "Check now" forces a refresh.

## Contents

- `index.html` — app catalog with direct `.appx` / `.msix` links, dependency packages, the Turbolego test certificate, and Device Portal sideload instructions.
- `assets/` — HoloLens screenshots, store listing images and app icons used in the expandable app details.
- `.nojekyll` — serve files as-is.

## Public apps with packaged builds

| App | Latest release | Package |
| --- | --- | --- |
| HololensIKEA | v1.0.35.0 | x86 `.appx` plus .NET Native 2.2 / VCLibs dependencies and test certificate |
| HololensSatelliteViewer | v1.0.7.0 | x86 `.appx`; .NET Native 1.7 / VCLibs dependencies are in v1.0.1 |
| HololensAirplaneViewer | v1.0.19.0 | x86 `.appx`; .NET Native 1.7 / VCLibs dependencies are in HololensSatelliteViewer v1.0.1 |
| HololensHermes | v1.0.38.0 | x86 `.msix`; needs VCLibs 14 and .NET Native 2.2 dependencies; experimental prototype |
| HololensGo | v1.0.0.0 | x86 `.appx`; .NET Native 1.3 Framework/Runtime and VCLibs 14.00 dependencies; per-build test certificate included |

`HololensEmulatorPatch` is a tool for the HoloLens emulator (not HoloLens 1 hardware) and is listed below. Private repositories are not linked from this public page.

## Other HoloLens repositories

| Repository | Status |
| --- | --- |
| HoloLensEmulatorPatch | Emulator control patch/tools; publishes `.msix` releases for the emulator (latest v1.5.0.0). Not a HoloLens 1 hardware app. |

## Notes

- HoloLens 1 has no App Installer. Use the Windows Device Portal (Apps > Deploy apps) or Visual Studio / `WinAppDeployCmd.exe` to install.
- All published apps are x86 and target `Windows.Holographic` 10.0.17763 (1809) or later.
- The shared Turbolego test certificate (`CN=BB1A7F2A-A87C-44C8-8C14-84C6486E7E75`) is valid from 16 Sep 2026 to 16 Sep 2027. HololensGo uses a separate per-build certificate (`HololensGo_TemporaryKey.cer`) valid from 29 Oct 2026 to 29 Oct 2027.
- HololensGo is a hobby/test build signed with that per-build certificate; rebuilding the app changes the certificate. It is not a Store product.
- Hermes is an incomplete prototype and its release is signed with a per-build certificate that CI does not publish.
- Package links and versions were checked on 20 Dec 2026.
