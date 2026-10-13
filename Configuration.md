# Configuration

Audiobook Forge uses a YAML config file with CLI flag overrides. CLI flags always take precedence.

## Config File

**Location:** `~/.config/audiobook-forge/config.yaml`

```bash
audiobook-forge config init       # Create with defaults
audiobook-forge config show       # View current settings
audiobook-forge config validate   # Check for errors
audiobook-forge config edit       # Open in editor
audiobook-forge config path       # Show file path
```

---

## Settings Reference

### Performance

| Setting | Default | Description |
|---------|---------|-------------|
| `enable_parallel_encoding` | `true` | Encode files concurrently (3.8x faster) |
| `max_concurrent_encodes` | `"auto"` | Number of parallel encodes: `"auto"` or `1`–`16` |
| `encoding_preset` | `"balanced"` | Speed/quality tradeoff: `fast`, `balanced`, `high` |

```yaml
performance:
  enable_parallel_encoding: true
  max_concurrent_encodes: "auto"
  encoding_preset: "balanced"
```

### Processing

| Setting | Default | Description |
|---------|---------|-------------|
| `parallel_workers` | `4` | Concurrent audiobooks to process |
| `skip_existing` | `true` | Skip if M4B already exists |
| `max_retries` | `3` | Retry attempts for failed operations |
| `retry_delay` | `1` | Seconds between retries |
| `keep_temp_files` | `false` | Keep temp files for debugging |

```yaml
processing:
  parallel_workers: 4
  skip_existing: true
  max_retries: 3
  retry_delay: 1
  keep_temp_files: false
```

### Quality

| Setting | Default | Options | Description |
|---------|---------|---------|-------------|
| `chapter_source` | `"auto"` | `auto`, `files`, `cue`, `none` | How to generate chapters |
| `default_bitrate` | `"auto"` | `"auto"`, `"128k"`, `"192k"`, etc. | Audio bitrate |
| `default_sample_rate` | `"auto"` | `"auto"`, `"44100"`, `"48000"` | Sample rate in Hz |
| `prefer_stereo` | `false` | `true`, `false` | Convert mono to stereo |

```yaml
quality:
  chapter_source: "auto"
  default_bitrate: "auto"
  default_sample_rate: "auto"
  prefer_stereo: false
```

> Higher bitrate does not improve quality beyond what exists in the source files.

### Metadata

| Setting | Default | Description |
|---------|---------|-------------|
| `extract_from_files` | `true` | Extract from ID3/M4A tags |
| `prefer_embedded` | `true` | Prefer embedded tags over filenames |
| `fallback_to_folder_name` | `true` | Use folder name as fallback |
| `default_language` | `"en"` | ISO 639-1 language code |
| `cover_filenames` | `["cover.jpg", "folder.jpg", "cover.png", "folder.png"]` | Cover art filenames to search for |
| `auto_extract_cover` | `true` | Extract embedded cover art as fallback |
| `match_mode` | `disabled` | `disabled`, `auto`, `interactive` — matching during build |

```yaml
metadata:
  extract_from_files: true
  prefer_embedded: true
  fallback_to_folder_name: true
  default_language: "en"
  cover_filenames:
    - "cover.jpg"
    - "folder.jpg"
    - "cover.png"
    - "folder.png"
  auto_extract_cover: true
  match_mode: disabled
```

### Audible Integration

| Setting | Default | Description |
|---------|---------|-------------|
| `enabled` | `false` | Auto-fetch during build |
| `region` | `"us"` | Region: `us`, `ca`, `uk`, `au`, `fr`, `de`, `jp`, `it`, `in`, `es` |
| `auto_match` | `false` | Match by folder name (may have false positives) |
| `download_covers` | `true` | Download cover art from Audible |
| `cache_duration_hours` | `168` | Cache TTL in hours (0 = disabled) |
| `rate_limit_per_minute` | `100` | API rate limit (do not exceed 100) |

```yaml
metadata:
  audible:
    enabled: false
    region: "us"
    auto_match: false
    download_covers: true
    cache_duration_hours: 168
    rate_limit_per_minute: 100
```

See [Metadata — Audible Integration](Metadata#audible-integration) for full documentation.

### Advanced

| Setting | Default | Options | Description |
|---------|---------|---------|-------------|
| `aac_encoder` | `"auto"` | `auto`, `aac_at`, `libfdk_aac`, `aac`, `aac_mf` | AAC encoder selection |

- `auto` — detect best available
- `aac_at` — Apple hardware-accelerated (macOS only)
- `libfdk_aac` — Fraunhofer FDK AAC (if compiled into FFmpeg)
- `aac` — FFmpeg built-in (fallback)
- `aac_mf`: Windows Media Foundation. Never picked by `auto` yet; select it explicitly. Supports only 44.1/48 kHz and 96 to 192 kbps.

```yaml
advanced:
  aac_encoder: "auto"
```

---

## CLI Overrides

CLI flags take precedence over the config file:

```bash
audiobook-forge build --root /path --parallel 8        # Override parallel_workers
audiobook-forge build --root /path --quality high       # Override quality
audiobook-forge build --root /path --force              # Override skip_existing
audiobook-forge build --root /path --keep-temp          # Override keep_temp_files
audiobook-forge build --root /path --fetch-audible      # Enable Audible
audiobook-forge build --root /path --verbose            # Enable verbose logging
```

---

## Example Configurations

### Fast Processing

```yaml
performance:
  enable_parallel_encoding: true
  max_concurrent_encodes: "auto"

processing:
  parallel_workers: 8
  skip_existing: true
```

### High Quality Archival

```yaml
performance:
  encoding_preset: "high"

quality:
  default_bitrate: "192k"
  default_sample_rate: "48000"
  chapter_source: "cue"
```

### Audible-Integrated

```yaml
metadata:
  match_mode: interactive
  audible:
    enabled: true
    region: "us"
    auto_match: false
    download_covers: true
```

---

## Reset Configuration

```bash
cp ~/.config/audiobook-forge/config.yaml ~/.config/audiobook-forge/config.yaml.backup
audiobook-forge config init --force
```
