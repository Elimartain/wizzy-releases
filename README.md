# Wizzy — releases

Installable builds of **Wizzy**, a multiplayer IDE with a shared memory bank.

The source lives in a private repository. Only the binaries are here, so a
teammate can download and install without needing access to the code — and so
the in-app updater can check for new versions without shipping a credential
inside the app.

## Install

Grab the newest build from [Releases](../../releases).

| Platform | File |
|---|---|
| macOS (Apple silicon) | `Wizzy-<version>-mac-arm64.dmg` |
| macOS (Intel) | `Wizzy-<version>-mac-x64.dmg` |
| Windows | `Wizzy-<version>-win-x64.exe` |
| Linux | `Wizzy-<version>-linux-x64.AppImage` |

Wizzy checks here for a newer version on launch. Nothing downloads or installs
itself; you are asked first.

### macOS

Signed and notarized by Kindrnest Essentials Private Limited, so it opens
normally — no right-click-to-open, no security dialog to talk your way past.

### Windows

**Not signed yet.** SmartScreen will warn on first run: choose **More info**,
then **Run anyway**. A Windows code-signing certificate is a separate annual
cost and has not been bought.

## Reporting something

Issues are tracked in the source repository. If you cannot reach it, tell
whoever gave you the link.
