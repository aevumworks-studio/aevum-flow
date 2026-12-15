# Install guide — ÆVUM FLOW Founders Beta v0.1.0

Verify every download against `SHA256SUMS.txt` before installing.

## Ubuntu / Debian x86_64

Requirements: 64-bit Ubuntu/Debian with WebKitGTK 4.1 and GTK 3
(Ubuntu 22.04 LTS or newer recommended; exact minimums per release
notes). No Python or development tools required — the engine and OCR
are bundled.

### Option A — AppImage (no installation)

```bash
chmod +x AevumFlow_0.1.0_amd64.AppImage
./AevumFlow_0.1.0_amd64.AppImage
```

If FUSE is unavailable: `./AevumFlow_0.1.0_amd64.AppImage --appimage-extract`
and run `squashfs-root/AppRun`. Uninstall = delete the file. Your work
folder and documents are not touched.

### Option B — .deb

```bash
sudo apt install ./AevumFlow_0.1.0_amd64.deb
```

Uninstall (personal files preserved):

```bash
sudo apt remove aevum-flow
```

## Windows 10/11 x86_64

Not validated in this beta yet. When a Windows installer is published,
it will be a per-user installer that does not require Python; WebView2
is required (included with Windows 11 and current Windows 10).
Windows 10 general support has ended — Windows 11 recommended.
Windows 7/8 are not supported. Never disable operating-system
protections to install ÆVUM FLOW; report signature warnings instead.

## macOS (Apple Silicon / Intel)

Not validated in this beta yet. Do not disable Gatekeeper or other
system protections; signed/notarized builds are required before macOS
is declared supported.

## First run

1. Pick a work folder (results and history live there).
2. Try a synthetic example from Home — no real data needed.
3. Preview → review concrete changes → confirm. Originals stay intact.
