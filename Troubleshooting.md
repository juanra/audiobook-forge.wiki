# Troubleshooting

## Dependencies

### FFmpeg / AtomicParsley / MP4Box Not Found

```
✗ FFmpeg not found in PATH
```

Install the missing tool for your platform:

```bash
# macOS
brew install ffmpeg atomicparsley gpac

# Ubuntu/Debian
sudo apt install ffmpeg atomicparsley gpac

# Fedora/RHEL
sudo dnf install ffmpeg atomicparsley gpac
```

Verify with `audiobook-forge check`.

---

## File and Permission Issues

### Permission Denied

```
Error: Permission denied (os error 13)
```

```bash
chmod -R u+rw /path/to/audiobooks
```

### Disk Space

```
Error: No space left on device (os error 28)
```

```bash
# Use a different output directory
audiobook-forge build --root /path --output /path/to/larger/disk

# Clean up temp files from interrupted runs
rm -rf /tmp/audiobook-forge-*
```

---

## Processing Issues

### Out of Memory

```bash
# Reduce parallelism
audiobook-forge build --root /path --parallel 1
```

Or in config:
```yaml
processing:
  parallel_workers: 1
performance:
  max_concurrent_encodes: 2
```

### Processing Hangs

```bash
# Run with verbose logging to identify where it stops
audiobook-forge build --root /path --verbose

# Try single worker
audiobook-forge build --root /path --parallel 1
```

If the issue persists, disable parallel encoding:
```yaml
performance:
  enable_parallel_encoding: false
```

### High CPU Usage

This is expected during parallel encoding. To reduce:
```bash
audiobook-forge build --root /path --parallel 1
```

Or set `max_concurrent_encodes: 2` in config.

---

## Quality Issues

### Output Sounds Worse Than Source

The default `source` quality preset preserves the source bitrate. If your source is already low quality (e.g., 64kbps), encoding at a higher bitrate won't improve it — it just creates a larger file.

```bash
# Check source quality
ffprobe /path/to/source.mp3

# Verify you're using source preset (default)
audiobook-forge build --root /path --quality source
```

---

## Metadata Issues

### No Audible Results

```bash
# Try partial titles
audiobook-forge metadata fetch --title "Hail Mary" --author "Weir"

# Use ASIN directly (most reliable)
audiobook-forge metadata fetch --asin B00G3L6JMS

# Try a different region
audiobook-forge metadata fetch --title "Book" --region uk
```

### ASIN Not Detected

Ensure the format is correct:
- `Book Title [B00G3L6JMS]` ✓
- `B00G3L6JMS - Book Title` ✓
- `book-B00G3L6JMS` ✗ (missing brackets/separation)

### API Rate Limiting

Reduce rate in config or process in smaller batches:
```yaml
metadata:
  audible:
    rate_limit_per_minute: 50
```

### Cache Issues

```bash
# Clear cache for one ASIN
rm ~/.cache/audiobook-forge/audible/B00G3L6JMS.json

# Clear all
rm -rf ~/.cache/audiobook-forge/audible/
```

---

## Cover Art Issues

### No Cover Embedded

Check in order:
1. Does a cover file exist? (`cover.jpg`, `folder.jpg`, etc.)
2. Is auto-extraction enabled? (`auto_extract_cover: true` in config)
3. Does the source audio have embedded art? (`ffprobe -v error -show_entries stream=codec_name,codec_type file.mp3`)
4. Is your cover filename in the config list? Add it if custom.

---

## Configuration Issues

### Invalid Config File

```bash
audiobook-forge config validate
```

Common YAML errors: tabs instead of spaces, missing colons, unquoted special characters.

### Reset to Defaults

```bash
cp ~/.config/audiobook-forge/config.yaml ~/.config/audiobook-forge/config.yaml.backup
audiobook-forge config init --force
```

---

## FAQ

**Can I keep the original files?**
Yes — source files are never deleted.

**Copy mode vs transcode mode?**
Copy mode does lossless concatenation (fast, M4A/AAC input). Transcode re-encodes to AAC (necessary for MP3 input, preserves source quality).

**Can I cancel safely?**
Yes, press Ctrl+C. Temp files at `/tmp/audiobook-forge-*` can be deleted.

**Windows support?**
Yes, but dependencies must be installed manually. See [Installation](Installation).

**Where are temp files?**
`/tmp/audiobook-forge-<book-name>` (Linux/macOS) or `%TEMP%\audiobook-forge-<book-name>` (Windows). Auto-cleaned unless `--keep-temp` is used.

**Scripting/automation?**
All commands support non-interactive mode. Use `--auto` with the `match` command.

---

## Getting Help

1. Run with `--verbose` for detailed logs
2. Check [GitHub Issues](https://github.com/juanra/audiobook-forge/issues) for similar problems
3. Ask in [GitHub Discussions](https://github.com/juanra/audiobook-forge/discussions)

**When reporting a bug, include:**
- `audiobook-forge --version`
- OS and version
- Full error message
- Steps to reproduce
