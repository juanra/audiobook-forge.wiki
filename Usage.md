# Usage

## Quick Start

```bash
# Run from inside an audiobook folder
cd "/path/to/My Audiobook"
audiobook-forge build

# Or specify the path
audiobook-forge build --root "/path/to/My Audiobook"

# Batch process with parallel workers
audiobook-forge build --root "/path/to/audiobooks" --parallel 4
```

---

## Command Reference

### `build` — Convert Audiobooks to M4B

```bash
audiobook-forge build [OPTIONS]
```

| Option | Description | Default |
|--------|-------------|---------|
| `--root <PATH>` | Root directory containing audiobook(s) | Current directory |
| `--parallel <N>` | Number of parallel workers | CPU cores / 2 |
| `--skip-existing` | Skip audiobooks that already have M4B files | `true` |
| `--quality <PRESET>` | Quality preset (see below) | `source` |
| `--output <PATH>` | Output directory | Same as source |
| `--fetch-audible` | Enable Audible metadata fetching | `false` |
| `--audible-region <REGION>` | Audible region code | `us` |
| `--audible-auto-match` | Auto-match books by folder name | `false` |
| `--merge-m4b` | Force M4B merge mode | `false` |
| `-v, --verbose` | Verbose logging | `false` |

**Quality presets:**

| Preset | Bitrate | Sample Rate | Channels |
|--------|---------|-------------|----------|
| `low` | 64kbps | 22050Hz | Mono |
| `medium` | 96kbps | 44100Hz | Stereo |
| `high` | 128kbps | 48000Hz | Stereo |
| `ultra` | 192kbps | 48000Hz | Stereo |
| `maximum` | 256kbps | 48000Hz | Stereo |
| `source` | Auto-detect from source files | Auto | Auto |

**Examples:**

```bash
# Auto-detect current directory
audiobook-forge build

# Batch with Audible metadata
audiobook-forge build --root /audiobooks --parallel 4 --fetch-audible

# Force high quality
audiobook-forge build --root /audiobooks --quality high
```

---

### `match` — Interactive Metadata Matching

Search Audible and interactively select the best metadata match for M4B files, using fuzzy scoring and confidence levels.

```bash
audiobook-forge match [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--file <PATH>` | Match single M4B file |
| `--dir <PATH>` | Match all M4B files in directory |
| `--title <TITLE>` | Manual title override |
| `--author <AUTHOR>` | Manual author override |
| `--auto` | Auto-select best match (non-interactive) |
| `--region <REGION>` | Audible region (default: `us`) |
| `--keep-cover` | Keep existing cover art |
| `--dry-run` | Show matches without applying |

**Examples:**

```bash
audiobook-forge match --file "Book.m4b"
audiobook-forge match --dir /path/to/audiobooks --auto
audiobook-forge match --file "Book.m4b" --title "Title" --author "Author"
```

See [Metadata — Interactive Matching](Metadata#interactive-matching) for details on scoring and confidence levels.

---

### `metadata` — Fetch and Manage Metadata

```bash
audiobook-forge metadata <SUBCOMMAND>
```

#### `metadata fetch`

Fetch metadata from Audible by ASIN, title, or author.

```bash
audiobook-forge metadata fetch --asin B00B5HZGUG
audiobook-forge metadata fetch --title "The Martian" --author "Andy Weir" --region us
audiobook-forge metadata fetch --asin B00B5HZGUG --output metadata.json
```

#### `metadata enrich`

Enrich an existing M4B file with Audible metadata and/or update chapters.

```bash
# Enrich with Audible metadata
audiobook-forge metadata enrich --file "Book.m4b" --asin B00B5HZGUG

# Auto-detect ASIN from filename
audiobook-forge metadata enrich --file "Book [B00B5HZGUG].m4b" --auto-detect

# Update chapters from Audnex API
audiobook-forge metadata enrich --file "Book.m4b" --chapters-asin B08V3XQ7LK

# Update chapters from text file
audiobook-forge metadata enrich --file "Book.m4b" \
  --chapters chapters.txt --merge-strategy keep-timestamps

# Update chapters from EPUB table of contents
audiobook-forge metadata enrich --file "Book.m4b" --chapters book.epub

# Update chapters only (skip metadata enrichment)
audiobook-forge metadata enrich --file "Book.m4b" \
  --chapters chapters.txt --update-chapters-only
```

**Chapter sources:** Audnex API, text files (simple/timestamped/MP4Box-style `CHAPTER1=` format), EPUB files.

**Merge strategies:** `keep-timestamps` (default for text/EPUB), `replace-all`, `skip-on-mismatch`, `interactive` (default).

See [Metadata](Metadata) for full documentation.

---

### `organize` — Organize Library

Move M4B files to an `M4B/` folder and unconverted books to `To_Convert/`.

```bash
audiobook-forge organize --root <PATH> [--dry-run] [--verbose]
```

```bash
audiobook-forge organize --root /audiobooks
audiobook-forge organize --root /audiobooks --dry-run  # Preview only
```

---

### `config` — Manage Configuration

```bash
audiobook-forge config init       # Create default config
audiobook-forge config show       # Display current settings
audiobook-forge config validate   # Check for errors
audiobook-forge config path       # Show config file location
audiobook-forge config edit       # Open in default editor
```

See [Configuration](Configuration) for all options.

---

### `check` — Verify Dependencies

```bash
audiobook-forge check
```

---

### M4B Merge

Combine multiple M4B files into one without re-encoding. Triggered automatically when the build command detects sequential M4B files.

```bash
# Auto-detect sequential parts
audiobook-forge build --root /path/to/book

# Force merge
audiobook-forge build --root /path/to/book --merge-m4b
```

**Recognized naming patterns:** `Part 1`, `Disc 1`, `CD1`, `Book 01.m4b`, etc.

Chapters are merged with adjusted timestamps. Metadata is preserved from the first source file.

---

## Supported Formats

**Input:** MP3 (`.mp3`), M4A (`.m4a`), AAC (`.aac`)

**Output:** M4B (`.m4b`) — MPEG-4 Audiobook with chapters and metadata

---

## Examples

### Single Audiobook

```
~/Downloads/My Audiobook/
├── 01 - Introduction.mp3
├── 02 - Chapter One.mp3
├── 03 - Chapter Two.mp3
└── cover.jpg
```

```bash
cd ~/Downloads/My\ Audiobook
audiobook-forge build
```

Result: `My Audiobook.m4b` created alongside the source files.

### Batch with Audible

```bash
# Name folders with ASINs
mv "The Martian" "The Martian [B00B5HZGUG]"

# Build with metadata
audiobook-forge build --root /audiobooks --fetch-audible --parallel 4

# Organize after
audiobook-forge organize --root /audiobooks
```

### Tips

- Source files are never deleted — you can always reprocess
- Use `--verbose` to debug issues
- Set up `config.yaml` once to avoid repetitive flags
- Use `--dry-run` with `organize` to preview changes
- `--auto` with `match` enables non-interactive scripting
