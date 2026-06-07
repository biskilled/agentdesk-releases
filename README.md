# AgentDesk — Downloads

Desktop client for **AgentDesk**. Installers are built automatically from private source — this repo holds **binaries only** (no source code).

## ⬇️ Download

Grab the latest installer from the **[Releases page](https://github.com/biskilled/agentdesk-releases/releases/latest)** and pick the file for your OS:

| OS | File |
|----|------|
| **Windows** | `AgentDesk-Setup-<version>.exe` |
| **macOS** (Apple Silicon · M1–M4) | `AgentDesk-<version>-arm64.dmg` |
| **macOS** (Intel) | `AgentDesk-<version>.dmg` |
| **Linux** | `AgentDesk-<version>.AppImage` |

The app connects to `https://api.biskilled.com` out of the box.

---

## Install

### Windows
1. Download `AgentDesk-Setup-<version>.exe`.
2. Run it. Windows SmartScreen may warn (the app isn't code-signed yet) → **More info → Run anyway**.
3. Complete the installer, then launch **AgentDesk** from the Start menu.

### macOS — Apple Silicon (M1–M4)
1. Download `AgentDesk-<version>-arm64.dmg`.
2. Open the `.dmg` and drag **AgentDesk** into **Applications**.
3. First launch (not notarized yet): **right-click the app → Open → Open**.
   If macOS still blocks it, clear the quarantine flag once:
   ```bash
   xattr -dr com.apple.quarantine /Applications/AgentDesk.app
   ```

### macOS — Intel
Same steps as Apple Silicon, but download `AgentDesk-<version>.dmg`.

### Linux (AppImage)
1. Download `AgentDesk-<version>.AppImage`.
2. Make it executable and run it:
   ```bash
   chmod +x AgentDesk-*.AppImage
   ./AgentDesk-*.AppImage
   ```
   If your system lacks FUSE:
   ```bash
   ./AgentDesk-*.AppImage --appimage-extract-and-run
   ```

---

## Updates

- **Windows & Linux** — the app updates itself: **Settings → Updates → Check for Updates → Download → Restart & Install**.
- **macOS** — automatic updates are disabled until the app is code-signed; download the newest `.dmg` from the Releases page to update.

## Notes

- Unsigned builds trigger SmartScreen (Windows) / Gatekeeper (macOS) warnings — expected, and safe to bypass as shown above.
- The `.blockmap` and `latest*.yml` files attached to each release are used by the auto-updater; you don't download them directly.
- The auto-generated "Source code (zip/tar.gz)" on each release contains only this README — **not** the AgentDesk source.
