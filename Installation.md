# Installation

## Prerequisites

- **Rust 1.85+** — install via [rustup](https://rustup.rs/) (distro-packaged Rust is often too old):
  ```bash
  curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
  ```
- **FFmpeg** — audio processing
- **AtomicParsley** — metadata embedding
- **MP4Box** (from GPAC) — M4B container creation

## Install Audiobook Forge

### From crates.io (recommended)

```bash
cargo install audiobook-forge
```

### Latest development version

```bash
cargo install --git https://github.com/juanra/audiobook-forge
```

### From source

```bash
git clone https://github.com/juanra/audiobook-forge
cd audiobook-forge
cargo build --release
cargo install --path .
```

## Install Runtime Dependencies

**macOS:**
```bash
brew install ffmpeg atomicparsley gpac
```

**Ubuntu/Debian:**
```bash
sudo apt install ffmpeg atomicparsley gpac
```

**Fedora/RHEL:**
```bash
sudo dnf install ffmpeg atomicparsley gpac
```

**Windows:**
1. **FFmpeg** — download from [ffmpeg.org](https://ffmpeg.org/download.html), add to PATH
2. **AtomicParsley** — download from [releases](https://github.com/wez/atomicparsley/releases)
3. **MP4Box/GPAC** — download from [GPAC](https://gpac.wp.imt.fr/downloads/)

## Verify

```bash
audiobook-forge check
```

Expected output:

```
→ Checking system dependencies...

  ✓ FFmpeg
  ✓ AtomicParsley
  ✓ MP4Box

✓ All dependencies found
```

## Updating

```bash
cargo install audiobook-forge --force
```

## Uninstalling

```bash
cargo uninstall audiobook-forge
```

If you run into issues, see [Troubleshooting](Troubleshooting).
