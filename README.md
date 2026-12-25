# Steam Recorder

A lightweight Windows desktop utility that records the **rendered structure** of Steam pages while you browse them. It is intended to help developers and AI tools understand Steam's UI layout when creating themes, troubleshooting interface behavior, or documenting pages.

> Steam Recorder does not extract Steam's complete original source code, bypass authentication, or access protected backend systems.

## Features

- Records visible DOM hierarchy, CSS layout/style properties, element bounds, and selected/expanded/disabled states.
- Records React event-handler names when exposed by the page.
- Captures supported screenshots after applying text masking and image blurring.
- Collects sanitized console warnings and errors.
- Groups captures by detected Steam section and creates a ZIP archive.
- Keeps recordings on your computer; the application has no upload or cloud feature.
- Includes five appearance themes: Xbox Obsidian, Midnight Purple, Cyber Blue, Crimson, and Light.

## Requirements

- Windows 10 or Windows 11
- Windows PowerShell 5.1 or newer (included with supported Windows versions)
- Steam desktop client
- Steam CEF remote debugging enabled on port `8080` (or the custom port you configure in the app)

## Enable Steam remote debugging

1. Fully exit Steam (including the system-tray process).
2. Open the properties of your Steam shortcut.
3. In **Target**, add the following argument after the closing quote, preceded by a space:

   ```text
   -cef-enable-debugging
   ```

   Example (your Steam installation path may differ):

   ```text
   "C:\Program Files (x86)\Steam\steam.exe" -cef-enable-debugging
   ```

4. Apply the change and launch Steam using that shortcut.
5. Leave Steam running while recording.

Steam Recorder connects to the local debugging endpoint at `http://127.0.0.1:8080`. The app also exposes a port setting for installations where the Steam debugging endpoint has been configured to use a different port; the app setting alone does not change Steam's listening port.

## Configure update support

The app includes a **Check updates** button and automatically checks the public release repository `Veliway/Steam-Recorder-Releases`. No repository setting is required. The updater checks the latest stable GitHub Release and looks for an asset named `SteamRecorder-Setup.exe`.

The updater downloads `SteamRecorder-Setup.exe`, waits for Steam Recorder to close, runs the installer silently into the existing install folder, and relaunches the app. Existing recordings and `%APPDATA%` settings are left untouched. The release repository must be public for users without GitHub access to download updates.

The included GitHub Actions workflow builds a Windows installer with Inno Setup and publishes `SteamRecorder-Setup.exe` to the separate public release repository. The workflow requires the `RELEASE_REPOSITORY` Actions variable and `RELEASE_TOKEN` Actions secret described below.

## Run the application

1. Download `SteamRecorder-Setup.exe` from the project's public **GitHub Releases** page.
2. Run the installer and follow the setup prompts.
3. Launch Steam Recorder from the Start menu or desktop shortcut.
4. Choose a theme and configure the debugging port, optional time limit, and output folder.
5. Click **Start recording**.
6. Browse Steam and leave each page visible briefly so it can be recorded.
7. Use **Pause**, **Resume**, or **Stop & save** as needed.
8. Review the generated capture folder and ZIP before sharing them.

Do not move or separate the `.ps1` files from the `.bat` launcher. They must remain together in the same folder.

## What is recorded

The recorder currently attempts to identify and document Steam areas such as Home, Library, individual game pages, Store, Community, Workshop, Profile, Inventory, Friends-related panels, Downloads, Themes, Settings, menus, dialogs, and notifications. Actual results depend on which pages are available in your Steam client and whether they expose inspectable content.

### Privacy and safety

- The recorder is designed to keep data local.
- Text is masked and images are blurred for supported screenshots, but masking is not a guarantee that every sensitive detail is removed.
- Chat and friends-window screenshots are intentionally skipped; pages containing password fields are skipped.
- **Always inspect `index.txt`, `errors.txt`, text captures, and screenshots before sharing a recording.** Captures can still contain identifying page structure, URLs, class names, or other information you may not want to publish.
- Only record pages and data you are authorized to inspect and share.

## Troubleshooting

### The app says it cannot reach Steam

- Confirm Steam is fully running with `-cef-enable-debugging`.
- Confirm the app's port matches the debugging port used by Steam.
- Try opening `http://127.0.0.1:8080/json` in a browser on the same PC. A JSON response indicates that the endpoint is reachable.
- If the endpoint is unavailable, fully exit Steam and relaunch it using the modified shortcut.

### The app opens and immediately stops recording

The recorder exits if it cannot reach Steam's local debugging endpoint. Check the port and launch argument above, then try again.

## Project files

- `SteamRecorder.ps1` — Windows Forms desktop interface.
- `recorder.ps1` — Steam page inspection and capture engine.
- `Start-Steam-Recorder.bat` — launcher for the desktop interface.
- `.github/workflows/release.yml` — builds `SteamRecorder-Setup.exe` with Inno Setup and publishes it to the public release repository when a version tag is pushed.

## Build and publish a GitHub Release

The application logic remains PowerShell, but GitHub Actions uses Inno Setup to build a Windows installer executable (`SteamRecorder-Setup.exe`). This is an installer, not a native-compiled PowerShell binary.

This project is designed for a **private source repository** and a separate **public release repository**.

1. Keep this source repository private. Create a separate public repository such as `Steam-Recorder-Releases` for end-user downloads.
2. In the private source repository, open **Settings → Secrets and variables → Actions**. 3. Create a fine-grained personal access token that has **Contents: Read and write** access to the public release repository. Add it as an Actions secret named `RELEASE_TOKEN` in the private source repository. Do not put the token in source code or share it.
4. Update the `VERSION` file and `CHANGELOG.md` in the private source repository, commit the changes, then push a matching version tag (for example, set `VERSION` to `1.0.0` and push tag `v1.0.0`).
5. GitHub Actions builds `SteamRecorder-Setup.exe` and publishes the release and installer asset to the public repository.
6. The app checks `Veliway/Steam-Recorder-Releases` automatically; users do not need to configure an update repository.

The public release repository should contain releases and downloadable assets; it does not need the private source code. The updater checks its latest stable release and downloads the asset named exactly `SteamRecorder-Setup.exe`.

## License

No license has been included because the original source package did not contain a license. Before publishing, confirm that you own or have permission to redistribute all included source files, then add the license you want to use. Without an explicit license, standard copyright restrictions apply.

## Disclaimer

Steam is a trademark of Valve Corporation. This is an independent community utility and is not affiliated with, endorsed by, or sponsored by Valve Corporation.
