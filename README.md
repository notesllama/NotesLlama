# NotesLlama Releases

Official Linux builds for **NotesLlama** (AppImage and `.deb` packages).

## Formats at a Glance

| Format | Best for | Highlights |
| :--- | :--- | :--- |
| **AppImage** | Most 64-bit Linux distros (`x86_64`) | Portable single file, no install needed, runs from any folder, SHA-256 checksum available |
| **.deb package** | Debian, Ubuntu, Linux Mint, Pop!_OS (`amd64`) | Adds menu entry & file associations, managed with `apt`, SHA-256 checksum available |

> Looking for automatic updates via Snap? Check the Snap Store listing if available for your release.

---

## Run the AppImage

This build targets 64-bit Intel and AMD CPUs (`x86_64`). Check yours with `uname -m` (ARM builds are not available yet).

1. **Download** the `.AppImage` file (and `SHA256SUMS` if verifying) from the release assets.
2. **Verify** the download (optional, see below).
3. **Make it executable:**
```bash
chmod +x NotesLlama-*.AppImage
```
4. Run it by double-clicking or from a terminal:
./NotesLlama-*.AppImage

FUSE error on launch? Install libfuse2 (or libfuse2t64 on Ubuntu 24.04), or run ./NotesLlama-*.AppImage --appimage-extract-and-run.

Install the .deb Package

For Debian, Ubuntu, and derivatives on 64-bit Intel and AMD CPUs (amd64). Check yours with dpkg --print-architecture (ARM64 packages are not available yet).

1. **Download** the `.deb` file (and SHA256SUMS if verifying) from the release assets.
2. **Verify** the download (optional, see below).
3. **Install** with apt (keeps dependencies resolved; keep the ./ prefix):
```bash
sudo apt install ./notesllama_*_amd64.deb
```
4. Start it from your app menu or run notesllama in a terminal.

**To uninstall later:**
```bash
sudo apt remove notesllama
```

If you see FAILED, do not run or install the file—delete it with rm <file>, re-download, and check again.

For checksums and more information, visit [NotesLlama](https://notesllama.com/download).
