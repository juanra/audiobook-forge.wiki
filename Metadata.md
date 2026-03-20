# Metadata

Audiobook Forge extracts and manages metadata from multiple sources, with configurable priority and fallback behavior.

## Sources

### Local Sources

**ID3 Tags (MP3 files):**

| Tag | ID3 Frame | Description |
|-----|-----------|-------------|
| Title | TIT2 | Track/book title |
| Artist | TPE1 | Author |
| Album | TALB | Album/book title |
| Album Artist | TPE2 | Album artist |
| Composer | TCOM | Composer/narrator |
| Year | TDRC/TYER | Publication year |
| Genre | TCON | Genre |
| Comment | COMM | Comment |
| Track Number | TRCK | Track number |
| Cover Art | APIC | Embedded artwork |

**M4A/M4B Atoms:**

| Tag | Atom | Description |
|-----|------|-------------|
| Title | ©nam | Track/book title |
| Artist | ©ART | Author |
| Album | ©alb | Album/book title |
| Album Artist | aART | Album artist |
| Composer | ©wrt | Composer/narrator |
| Year | ©day | Publication year |
| Genre | ©gen | Genre |
| Comment | ©cmt | Comment |
| Track | trkn | Track number |
| Artwork | covr | Embedded cover |

**CUE Sheets:** Chapter markers, track titles, performer info.

**Filename Parsing:** When no embedded tags exist. Recognizes patterns like `01 - Chapter Title.mp3`, `Author - Title.mp3`, `Author_-_Title.m4b`.

**Folder Name:** Lowest priority fallback. Sanitizes and strips patterns like `[ASIN]`, `(Year)`.

### External Sources

- **Audible** via Audnexus API — comprehensive metadata from 10 regional stores
- **Interactive matching** — fuzzy search with confidence scoring

---

## Metadata Priority

### Tag Priority

1. **Audible metadata** — overrides all local tags when fetched
2. **Embedded audio tags** — ID3/M4A atoms (when `prefer_embedded: true`)
3. **Filename parsing** — when no embedded tags exist
4. **Folder name** — absolute fallback

### Cover Art Priority

1. **Standalone files** — `cover.jpg`, `folder.jpg`, etc. (configurable)
2. **Embedded art** — auto-extracted from first audio file
3. **Audible cover** — downloaded when Audible metadata is fetched
4. **None** — if no source provides artwork

---

## Cover Art

### File Detection

Searches for cover files in this order (case-insensitive): `cover.jpg`, `folder.jpg`, `cover.png`, `folder.png`.

Customize in [config](Configuration#metadata):
```yaml
metadata:
  cover_filenames:
    - "cover.jpg"
    - "folder.jpg"
    - "front.jpg"
```

### Embedded Cover Extraction

When no standalone cover file is found, Audiobook Forge extracts embedded artwork from the first audio file:

1. Checks for standalone cover files first
2. If none found, extracts from first MP3 (APIC frame) or M4A (artwork atom)
3. Saves as temporary `.extracted_cover.jpg`
4. Embeds into final M4B
5. Cleans up temp file

Disable with:
```yaml
metadata:
  auto_extract_cover: false
```

---

## Audible Integration

Fetches metadata from Audible's catalog via the [Audnexus API](https://api.audnex.us) (no authentication required).

### What's Fetched

- Title, subtitle, description
- Authors (with ASINs), narrators
- Publisher, published year
- Duration, language, abridgement status
- Series (name and sequence), genres, tags
- ASIN, ISBN
- Cover art URL, customer rating

### ASIN Detection

Automatically detects ASINs in folder/file names. Pattern: `B[0-9A-Z]{9}` (starts with `B`, 10 characters total).

**Supported formats:**
- `Book Title [B00G3L6JMS]`
- `B00G3L6JMS - Book Title`
- `The Martian - B00G3L6JMS - Andy Weir`

### Usage

```bash
# Fetch by ASIN
audiobook-forge metadata fetch --asin B00B5HZGUG

# Search by title/author
audiobook-forge metadata fetch --title "The Martian" --author "Andy Weir"

# Enrich existing M4B
audiobook-forge metadata enrich --file book.m4b --asin B00B5HZGUG

# Auto-fetch during build (requires ASIN in folder names)
audiobook-forge build --root /audiobooks --fetch-audible
```

### Regional Support

| Region | Code | Store |
|--------|------|-------|
| United States | `us` | audible.com |
| Canada | `ca` | audible.ca |
| United Kingdom | `uk` | audible.co.uk |
| Australia | `au` | audible.com.au |
| France | `fr` | audible.fr |
| Germany | `de` | audible.de |
| Japan | `jp` | audible.co.jp |
| Italy | `it` | audible.it |
| India | `in` | audible.in |
| Spain | `es` | audible.es |

```bash
audiobook-forge metadata fetch --asin B00B5HZGUG --region uk
```

### Caching

Metadata is cached at `~/.cache/audiobook-forge/audible/` as JSON files named by ASIN. Default TTL: 7 days.

```bash
# Clear cache for one ASIN
rm ~/.cache/audiobook-forge/audible/B00G3L6JMS.json

# Clear all cache
rm -rf ~/.cache/audiobook-forge/audible/
```

### Rate Limiting

Default: 100 requests/minute (token bucket algorithm). Do not exceed this — it's the Audnexus service limit.

### How Audible Metadata Maps to Tags

When Audible metadata is applied:
- **Title** → `--title` (with subtitle appended if present)
- **Primary author** → `--artist` and `--albumArtist`
- **Primary narrator** → `--composer` (audiobook convention)
- **Description** → `--longdesc` and `--comment` (truncated to 4000 chars)
- **Publisher** → custom iTunes atom
- **ASIN** → custom Audible atom (for Audiobookshelf compatibility)

See [Configuration — Audible](Configuration#audible-integration) for all settings.

---

## Interactive Matching

BEETS-inspired fuzzy matching system for M4B files.

### Scoring

| Factor | Weight | Description |
|--------|--------|-------------|
| Title | 40% | Most important identifier |
| Author | 30% | Secondary identifier |
| Duration | 20% | Validates correct edition |
| Year | 10% | Distinguishes versions |

### Confidence Levels

- **Green (>96%)** — excellent match
- **Yellow (88–96%)** — good match, review recommended
- **Red (80–88%)** — possible match, verify
- **Below 80%** — not shown

### Usage

```bash
# Interactive single file
audiobook-forge match --file "Book.m4b"

# Batch directory
audiobook-forge match --dir /path/to/audiobooks

# Auto mode (scripting)
audiobook-forge match --dir /path --auto

# Manual override
audiobook-forge match --file "Book.m4b" --title "Title" --author "Author"

# Preview without applying
audiobook-forge match --dir /path --dry-run
```

### Match Mode in Config

Controls whether matching runs automatically during `build`:

```yaml
metadata:
  match_mode: disabled  # disabled | auto | interactive
```

- `disabled` — use the `match` command manually
- `auto` — auto-select best match during build
- `interactive` — prompt during build
