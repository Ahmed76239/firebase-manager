# Firebase Manager

**Version 2.0.2v · Windows x64 · Python**

[Product website](https://get-firebase-manager.web.app/) · [GitHub releases](https://github.com/Ahmed76239/firebase-manager/releases) · [Developer](https://ahmed-hussain-cvp.web.app/)

Firebase Manager is an independent, fan-made desktop application that makes the official Firebase CLI easier to use. Manage multiple projects and Firebase accounts, preview websites locally, initialize new projects and deploy them through a graphical workspace without having to type routine terminal commands.

> **Development notice:** Firebase Manager is under active development. Back up important project files and test deployments in a non-production environment before publishing.

## What's new in 2.0.2v

- **First-launch assistant** — animated splash screen, automatic dependency checks, guided browser sign-in and project setup.
- **Account-aware projects** — switch between Firebase accounts, discover authorized cloud projects and associate them with local folders. Import or export project registrations as JSON.
- **Concurrent local previews** — select multiple Hosting projects, start independent local servers, open each site in your browser and stop or inspect individual sessions.
- **Sequential batch deployment** — select any number of eligible projects and deploy them with one click. A task window advances automatically from one deployment to the next and displays progress, successes, failures and cancellation controls. Successful batches close automatically.
- **Live activity and history** — project-labelled CLI logs, recent deployment results and individual project filters.
- **New project initialization** — choose a dedicated folder, create a new Firebase project under the active account, configure selected services, register it and queue its first deployment.
- **Advanced tools** — Hosting sites and targets, Functions, Emulator Suite, Firestore, Authentication, Cloud Storage, configuration, backups and diagnostics. Cloud administrative actions require suitable credentials and permissions.
- **Desktop experience** — dark and light themes, branded icons, animated splash, normal Windows minimize and a separate system-tray background mode.

## Downloads

| Package | Description |
| --- | --- |
| `Firebase_Manager_Setup.exe` | Recommended Windows x64 installer; includes the application and core runtimes. |
| `Firebase_Manager_2.0.2v_Source.zip` | Python application source, assets, dependency information and Windows launcher shortcut. |

Visit the [GitHub Releases page](https://github.com/Ahmed76239/firebase-manager/releases) for published downloads. The older `v1.0.1` release is a legacy build; look for the 2.0.2v assets when the new release is published.

## Requirements

- 64-bit Windows 10 or 11.
- A Firebase account with access to the projects you intend to manage.
- Internet access for Google sign-in, cloud operations, deployment and any first-use emulator downloads.
- No separate Python, Node.js, npm, Firebase CLI or Java installation is required when using the 2.0.2v installer.

The installer bundles Python 3.11, Node.js 24.22.0, npm 11.19.1, Firebase CLI 16.0.1, Microsoft OpenJDK 25.0.5.1 and Firebase Admin SDK 7.8.0. It uses private application runtimes and adds the required commands to the current user's PATH without replacing unrelated entries.

## Installation and first launch

1. Download and run `Firebase_Manager_Setup.exe` from the 2.0.2v release when available.
2. Choose an installation folder and whether to create a desktop shortcut; let setup finish verifying dependencies.
3. Launch Firebase Manager. The animated splash checks requirements in the background.
4. Use **Sign in** in the upper-right corner and complete the official Google/Firebase browser authorization. Verify access.
5. Open **Projects** to link local folders to authorized Firebase projects, import a saved JSON list, or create a new project.
6. Use **Serve** for local previews, **Deploy** to publish selected eligible projects, or **Initialize** to create, configure and deploy a new project.
7. Use **Settings** to manage accounts, appearance and background/close behavior.

**Unsigned installer:** Windows SmartScreen may warn about an unknown publisher. Only install a file obtained from a trusted release. Verify its checksum against the published release information.

## Working with projects

| Workspace | What it does |
| --- | --- |
| Overview | Readiness status, workspace summary and access to advanced tools. |
| Projects | Discover authorized projects, link and manage local folders, import/export JSON. |
| Serve | Concurrent local Hosting previews, browser links and individual controls. |
| Deploy | One-click sequential deployment queue with live output and recent history. |
| Initialize | Create and configure a new project, associate it with the account and queue deployment. |
| Advanced tools | Additional Firebase CLI, administrative, configuration and emulator workflows. |
| Settings | Account management, dependency diagnostics, appearance and exit preferences. |

Projects shown in Serve and Deploy follow the active verified account. Local folder registrations do not grant permission to a cloud project. Local previews run on loopback; reviewing the published Hosting directory and configuration before deploying is still your responsibility. Firebase security rules, billing, IAM and service provisioning remain controlled by Firebase.

## Source-code edition

Extract the source ZIP into its own folder. Install **64-bit Python 3.11** with Tcl/Tk support if it is not already installed. Open **Launch Firebase Manager.lnk** (or the accompanying `Launch Firebase Manager.cmd`). The launcher resolves files relative to the extracted directory. The program entry point is `launcher.pyw`.

The source edition includes Python dependencies for Python 3.11 x64; for other environments reinstall the pinned requirements. Node.js, npm, Firebase CLI and Java are installed separately for source development; the application's setup assistant can help detect and install required components. The packaged installer is the simpler choice for ordinary users.

To prepare a development environment manually:

```powershell
py -3.11 -m pip install --target vendor -r requirements.txt
py -3.11 launcher.pyw
```

To build the windowed executable, install PyInstaller in the selected Python interpreter and use the supplied `build.ps1` or `Firebase Manager.spec`. Keep the application distribution's `_internal` folder next to its executable.

## Troubleshooting and uninstalling

- Reopen the app if newly installed commands are not detected. Open the dependency diagnostics in Settings to see the actual checks.
- For an installed copy, rerun the same installer to repair bundled runtimes instead of removing global Node.js or Firebase packages.
- Check the Logs and deployment task details for CLI errors. Verify the selected account, project ID, local folder and configured resources.
- Use Windows **Installed apps**, Control Panel or the branded Start menu uninstaller. Uninstall removes program files, shortcuts and installer-owned PATH entries. Unrelated runtimes, registered project files and local settings are preserved.
- Settings and local diagnostics are stored under `%LOCALAPPDATA%\FirebaseManager\2`. Do not share logs or credential files without reviewing them.

## Release verification

The 2.0.2v Windows installer passed **32/32 acceptance checks** in a clean Windows Sandbox with networking disabled, including first-launch runtime detection, custom installation paths, local Hosting preview, repair, PATH preservation and uninstall. Live Google login and cloud services require network access and valid credentials; these are not claimed as offline Sandbox tests.

## Publisher's notes

Firebase Manager is a **fan-made, unofficial helper**. It is not affiliated with, endorsed by, sponsored by, or officially connected to Firebase or Google LLC. Firebase and its logo are trademarks of Google LLC. The application wraps the official Firebase CLI and uses official SDKs/APIs where appropriate; it does not replace the Firebase platform.

## Credits

**Developed by Ahmed Hussain**

- [Developer website](https://ahmed-hussain-cvp.web.app/)
- [Firebase Manager website](https://get-firebase-manager.web.app/)

Built with Python, Tkinter, PyInstaller, and the official Firebase CLI and Admin SDK. The Windows installer uses Inno Setup with native C++ support components.

[Official Firebase CLI documentation](https://firebase.google.com/docs/cli) · [Local Emulator Suite](https://firebase.google.com/docs/emulator-suite/install_and_configure)
