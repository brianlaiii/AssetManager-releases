# Release Notes

## 0.1.10

- **Media Player > Export as mp4** now defaults to the clip's saved footage FPS (for example, 24 FPS for 24 FPS footage) instead of temporary review playback speed changes. An optional **Custom export FPS** toggle lets you override export speed when needed and previews the output frame count and duration.
- **Media > Import Images** now includes an **FPS** setting that defaults to `1` FPS and accepts any custom positive frame rate.
- Added **Edit FPS** to the Media Player **Edit** menu and Media tab context menu so saved clip frame rates can be updated without re-importing.
- Fixed FFmpeg MP4 export frame timing and mixed-format image handling (such as mixed PNG and JPEG imports) so every frame exports with accurate speed and length, and added drop-frame Maya time-unit parsing (`29.97df`, `59.94df`).

Download the ZIP for your computer:

- [Download for Mac](https://github.com/brianlaiii/AssetManager-releases/releases/download/v0.1.10/asset-manager-0.1.10-macos.zip)
- [Download for Windows](https://github.com/brianlaiii/AssetManager-releases/releases/download/v0.1.10/asset-manager-0.1.10-windows.zip)
- [Installation guide](https://github.com/brianlaiii/AssetManager-releases#install-on-windows)

Export options, Import Images FPS, Edit FPS, and FFmpeg/macOS MP4 outputs were checked in Mac Maya 2024, 2026, and 2027. Windows Media Foundation MP4 timing across multiple frame rates and package/updater checks run in Windows CI; Windows Maya UI and interactive Windows playback remain unverified.

## 0.1.9

- The Media Player opens Arnold clips in **Auto** and repairs missing or damaged JPEGs from existing EXRs in the background. It prioritizes the current frame and reuses repaired JPEGs on reopen.
- Repaired previews are saved with writable temporary jobs. Published or locked clips use the local disk cache. The Media List updates JPEG counts and labels local previews.
- Completed EXRs stay available for playback and publish when JPEG generation fails. Render identity and settings are saved before capture.
- **View > Image Source** offers Auto, JPEG Preview, and Original EXR with the saved render view.

Download the ZIP for your computer:

- [Download for Mac](https://github.com/brianlaiii/AssetManager-releases/releases/download/v0.1.9/asset-manager-0.1.9-macos.zip)
- [Download for Windows](https://github.com/brianlaiii/AssetManager-releases/releases/download/v0.1.9/asset-manager-0.1.9-windows.zip)
- [Installation guide](https://github.com/brianlaiii/AssetManager-releases#install-on-windows)

Auto repair and cache reuse were checked in Mac Maya 2024. Windows Maya, OneDrive rendering, and Windows playback speed remain unverified. The first conversion with Maya's built-in worker can take time.

## 0.1.8

- Arnold JPEG previews use the Python and image tools supplied with Maya, without a separate package setup.
- MP4 export uses macOS or Windows system encoding when FFmpeg is unavailable. Existing FFmpeg installations continue to use the previous encoder.
- Native MP4 exports retain frame timing, annotations and available timing metadata. System encoders can differ in quality from FFmpeg.

Download the ZIP for your computer:

- [Download for Mac](https://github.com/brianlaiii/AssetManager-releases/releases/download/v0.1.8/asset-manager-0.1.8-macos.zip)
- [Download for Windows](https://github.com/brianlaiii/AssetManager-releases/releases/download/v0.1.8/asset-manager-0.1.8-windows.zip)
- [Installation guide](https://github.com/brianlaiii/AssetManager-releases#install-on-windows)

Windows Maya interaction, Arnold rendering and native MP4 export in Maya remain unverified. The Windows system encoder is checked separately in CI.

## 0.1.7

- Improved automatic Python discovery for Arnold JPEG previews, including standard Mac/Windows installation locations and Windows Python launchers.
- Preview checks now validate Python, required packages, and the saved color transform before the first Arnold frame. Missing setup gives clear instructions instead of failing after rendering.
- Preview workers keep Maya's Python libraries separate and stop cleanly if startup fails.
- The Arnold dialog now shows the selected frame range, count, and step. Inactive Frame List fields are hidden, and invalid lists cannot start rendering.
- Retrying JPEG previews uses existing EXRs and clears the earlier preview error after success.

Download the ZIP for your computer:

- [Download for Mac](https://github.com/brianlaiii/AssetManager-releases/releases/download/v0.1.7/asset-manager-0.1.7-macos.zip)
- [Download for Windows](https://github.com/brianlaiii/AssetManager-releases/releases/download/v0.1.7/asset-manager-0.1.7-windows.zip)
- [Installation guide](https://github.com/brianlaiii/AssetManager-releases#install-on-windows)

Arnold preview conversion and dialog interaction were checked in Mac Maya 2024. Frame-mode checks pass with Qt5 and Qt6 runtimes.
Native Mac and Windows package/updater checks pass on Python 3.10, 3.11, and 3.13, including activation, rollback, retained settings, and anonymous Windows downloads.
The Windows Maya interface, asset operations, and rendering remain untested. JPEG previews still require the one-time setup described in the installation guide.

## 0.1.6

- Fixed Manage and Media refresh errors when published clips mix timezone formats or have missing publish dates.
- Clip numbering keeps chronological order without changing existing media manifests.
- Fixed the standalone output helper error that stopped local development builds at startup.

Download the ZIP for your computer:

- [Download for Mac](https://github.com/brianlaiii/AssetManager-releases/releases/download/v0.1.6/asset-manager-0.1.6-macos.zip)
- [Download for Windows](https://github.com/brianlaiii/AssetManager-releases/releases/download/v0.1.6/asset-manager-0.1.6-windows.zip)
- [Installation guide](https://github.com/brianlaiii/AssetManager-releases#install-on-windows)

Media ordering and Manage refresh checks pass with the Mac Maya 2024, 2026, and 2027 Qt runtimes. A complete local Mac development build also passes.
Automated CI was unavailable for this release. Native Windows package and updater checks have not been run for this version.
The Windows Maya interface, asset operations, and rendering remain untested. The original Windows Media Player titlebar X failure remains unverified on Windows Maya.

## 0.1.5

- Improved Media Player close handling and added **File > Close** as another way to close the player.
- Escape and other close paths now share annotation confirmation and cleanup. Save, Discard, and Cancel protect unsaved annotations, including text still being edited. Escape inside the text editor continues to cancel that edit.
- Closing stops playback and cache timers. Delayed frame and gamma work cannot restart a closed player's caches.
- Closing during an MP4 export stops the export, releases its temporary files after the process exits, and avoids a completion popup for the closed player.
- Added Windows native close-command handling while retaining the normal tool window.
- Problem reports now distinguish observed Windows close-button input, native close commands, dialog close requests, annotation cancellation, and cleanup stages.

Download the ZIP for your computer:

- [Download for Mac](https://github.com/brianlaiii/AssetManager-releases/releases/download/v0.1.5/asset-manager-0.1.5-macos.zip)
- [Download for Windows](https://github.com/brianlaiii/AssetManager-releases/releases/download/v0.1.5/asset-manager-0.1.5-windows.zip)
- [Installation guide](https://github.com/brianlaiii/AssetManager-releases#install-on-windows)

Player close checks pass with the Mac Maya 2024, 2026, and 2027 Qt runtimes. Actual File > Close, titlebar close, Escape, annotation Cancel/Discard, and continued main-window use were checked in Mac Maya 2024.
Automated CI was unavailable for this release. Native Windows package and updater checks have not been run for this version.
The original Windows titlebar X failure has not been reproduced or verified as fixed on Windows Maya. The Windows Maya interface, asset operations, and rendering remain untested in Maya.

## 0.1.4

- Added Settings > Problem Reports and Help > Report a Problem.
- Describe a problem, preview the report, and export one ZIP to send privately to the person helping you. No account or automatic upload is required.
- Reports include app, Maya, Qt, and system versions, recent retained Asset Manager actions, and observed errors.
- Common credentials, email addresses, and absolute paths are filtered. Review the text before sharing. Scene files, textures, settings files, and screenshots are not attached.
- Activity logs stay local and have a size limit. Recording starts when this version opens; older actions cannot be recovered.
- Added Media Player close diagnostics to help investigate failures. This release does not claim to fix the reported Windows player close issue.
- Settings scrolls to keep the report panel reachable in smaller windows.

Download the ZIP for your computer:

- [Download for Mac](https://github.com/brianlaiii/AssetManager-releases/releases/download/v0.1.4/asset-manager-0.1.4-macos.zip)
- [Download for Windows](https://github.com/brianlaiii/AssetManager-releases/releases/download/v0.1.4/asset-manager-0.1.4-windows.zip)
- [Installation guide](https://github.com/brianlaiii/AssetManager-releases#install-on-windows)

The report flow has been checked in Mac Maya 2024 and with Qt5 and Qt6 runtimes.
Automated CI was unavailable for this release. Native Windows package, diagnostics, and updater checks were not run for this version.
The Windows Maya interface, asset operations, and rendering have not yet been tested in Maya.

## 0.1.3

- Publish saves native Maya geometry without rerunning validation checks.
- Missing map1 and non-manifold geometry no longer block item, pack, or cache geometry saves.
- Alembic caches, proxies, previews, and geometry sidecars are optional. Full import can use the saved Maya geometry when these extras fail.
- Added a separate map1 check and Fix. The Fix preserves existing UV sets.
- Browse, search, and Manage ignore folders whose names start with an underscore or dot.
- Includes Settings > Updates and Help > Check for Updates. Public installations receive compatible stable releases from this repository after a Maya restart.
- Arnold media keeps raw ACEScg EXRs separately from JPEG previews and preserves incomplete jobs for retry. JPEG previews require an optional configured Python runtime.
- One release with installation ZIPs for Mac and Windows. Copy the complete asset_manager folder into the shared Maya scripts folder.

Download the ZIP for your computer:

- [Download for Mac](https://github.com/brianlaiii/AssetManager-releases/releases/download/v0.1.3/asset-manager-0.1.3-macos.zip)
- [Download for Windows](https://github.com/brianlaiii/AssetManager-releases/releases/download/v0.1.3/asset-manager-0.1.3-windows.zip)
- [Installation guide](https://github.com/brianlaiii/AssetManager-releases#install-on-windows)

Mac Maya operation checks are run before publication. Windows package and updater checks are run on Windows before publication.
The Windows Maya interface, asset operations, and rendering have not yet been tested in Maya.

## 0.1.2

- One release with installation ZIPs for Mac and Windows.
- Mac: Maya 2024, 2026, and 2027. Windows: Maya 2024, 2025, 2026, and 2027.
- Browse, publish, and reuse versioned Maya assets.
- Check for updates in Settings or Help. Install updates after restarting Maya.
- Keep local settings, project assets, and the previous installation separate.
- Includes the MIT License and simple installation steps for artists.

Download the ZIP for your computer:

- [Download for Mac](https://github.com/brianlaiii/AssetManager-releases/releases/download/v0.1.2/asset-manager-0.1.2-macos.zip)
- [Download for Windows](https://github.com/brianlaiii/AssetManager-releases/releases/download/v0.1.2/asset-manager-0.1.2-windows.zip)
- [Installation guide](https://github.com/brianlaiii/AssetManager-releases#install-on-windows)

Mac has been tested in Maya. Windows package and updater checks have passed.
The Windows Maya interface, asset operations, and rendering have not yet been tested in Maya.
