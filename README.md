# flac-to-alac

Convert FLAC files to ALAC (Apple Lossless) format with metadata, artwork, and folder structure preservation.

## Features

- 🎵 Converts FLAC files to ALAC (Apple Lossless) format
- 🖼️ Preserves album artwork and embedded images
- 📝 Maintains all metadata (artist, album, track info, etc.)
- 📁 Keeps original folder structure
- ⚡ Skips already converted files (resume support)
- 📊 Detailed progress reporting with colored output
- 🔄 Batch processing with error tracking

## Requirements

- `ffmpeg` - for audio conversion
- `python3` - for path resolution

## Installation

### Via Homebrew (macOS/Linux)

```bash
brew tap fusted/tools
brew install flac-to-alac
```

### Manual Installation

```bash
curl -o /usr/local/bin/flac-to-alac https://raw.githubusercontent.com/fusted/flac-to-alac/main/flac-to-alac
chmod +x /usr/local/bin/flac-to-alac
```

## Usage

```bash
flac-to-alac -s <source> -o <output>
flac-to-alac --input <source> --output <output>
```

### Options

- `-s, --input <dir>` - Source directory with FLAC files
- `-o, --output <dir>` - Output directory for ALAC files
- `-h, --help` - Show help message
- `-v, --version` - Show version

### Examples

Convert a folder of FLAC files:

```bash
flac-to-alac -s ~/Music/FLAC -o ~/Music/ALAC
```

Using long options:

```bash
flac-to-alac --input ./source --output ./converted
```

## How It Works

1. Scans source directory for all FLAC files
2. Checks which files are already converted (allows resuming)
3. Converts pending files while preserving:
   - Audio quality (lossless ALAC encoding)
   - All metadata tags
   - Album artwork and embedded images
   - Folder structure
4. Provides detailed progress and error reporting

## Output Format

- Output files: `.m4a` (ALAC codec in MP4 container)
- Folder structure: Mirrors source directory
- Metadata: Fully preserved from FLAC files
- Artwork: Embedded in output files

## Error Handling

- Skips files that fail to convert
- Reports all errors at the end
- Continues processing remaining files
- Exit code reflects success/failure status

## License

MIT License - see [LICENSE](LICENSE) file for details.

## Author

Created by fusted

## Contributing

Issues and pull requests are welcome at [https://github.com/fusted/flac-to-alac](https://github.com/fusted/flac-to-alac)
