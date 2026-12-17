# HathiTrust Downloader

> [!WARNING]
> **This project no longer works and is not maintained (December 2026).**
>
> HathiTrust's reader and download endpoints now sit behind a Cloudflare check that requires a person to tick "Verify you are human". Automated clients, including this script and headless browsers, receive `HTTP 403`, so this tool can no longer download pages. HathiTrust also states that web scraping violates its terms of use, and its access policy limits non-members to downloading Google-digitized public-domain books one page at a time.
>
> **Use HathiTrust's official options instead** ([How to Search & Access](https://www.hathitrust.org/the-collection/search-access/)):
> - **Public-domain books not digitized by Google:** anyone can download the full PDF from the book's page.
> - **Public-domain books digitized by Google:** a full PDF is available when you log in through a [member library](https://www.hathitrust.org/member-libraries/); otherwise download one page at a time.
> - **Bulk text for research:** HathiTrust provides public-domain OCR text by request through its [Research Datasets](https://www.hathitrust.org/member-libraries/resources-for-librarians/data-resources/research-datasets/) program, which requires a research proposal and a signed agreement.
>
> The rest of this README describes how the tool used to work.

Download books from HathiTrust Digital Library as PDF files.

**MAKE SURE YOU ARE COMPLYING WITH COPYRIGHT**

## Features

- Download individual pages and merge into a single PDF
- Batch download multiple books via YAML configuration
- Resume interrupted downloads automatically
- Smart rate limiting with exponential backoff
- Browser impersonation to avoid blocks (via curl_cffi)
- Graceful shutdown with CTRL+C
- Automatic retry for failed pages
- Progress tracking with ETA

## Installation

```bash
git clone https://github.com/yourusername/hathitrust_downloader.git
cd hathitrust_downloader
pip install -r requirements.txt
```

## Usage

### Single Book

```bash
# Download entire book
python hathitrust_download.py -l "uc1.$c148966" -o "my_book.pdf"

# Download specific page range
python hathitrust_download.py -l "uc1.$c148966" -b 1 -e 50 -o "partial.pdf"

# Use safe mode (longer delays) if getting blocked
python hathitrust_download.py -l "uc1.$c148966" -o "my_book.pdf" --safe
```

### Batch Download

Create a YAML file (see `books_sample.yaml`):

```yaml
books:
  - id: 'uc1.$c146800'
    start: 1
    end: 354
    output: "Volume_32.pdf"

  - id: 'uc1.$c148966'
    start: 1
    end: 240
    output: "Volume_33.pdf"
    resume: false  # Optional: set to false to always start fresh
```

**Note:** Always quote book IDs with single quotes to preserve special characters like `$`.

Then run:

```bash
python hathitrust_download.py -f books.yaml
```

### Options

| Option | Description |
|--------|-------------|
| `-l, --link` | HathiTrust URL or book ID |
| `-f, --file` | YAML file for batch processing |
| `-o, --output` | Output PDF filename |
| `-b, --begin` | First page to download (default: 1) |
| `-e, --end` | Last page to download (0 = all) |
| `-p, --pages` | Total page count if known (skips detection) |
| `-k, --keep` | Keep individual page PDFs after merging |
| `-d, --delay` | Minimum delay between requests (default: 5s) |
| `--safe` | Safe mode with longer delays (10-20s) |
| `--max-failures` | Maximum consecutive failures before giving up (default: 6) |
| `-v, --verbose` | Verbose output |

## Requirements

- Python 3.8+
- requests
- pypdf (or PyPDF2)
- pyyaml (for batch mode)
- curl_cffi

## Notes

- You are responsible for copyright or any other legal compliance
- Be respectful of HathiTrust's servers - use reasonable delays
- Some books may have access restrictions
- Downloads can be interrupted with CTRL+C and resumed later

## Troubleshooting

**Getting blocked or rate limited?**
- Use `--safe` mode for longer delays between requests
- Install `curl_cffi` for better browser impersonation: `pip install curl_cffi`
- The script automatically retries with exponential backoff

**Page count detection failing?**
- Manually specify page count with `-p` option
- Example: `python hathitrust_download.py -l "uc1.$c148966" -p 240 -o "book.pdf"`

**Resume not working?**
- Check that temp directory still exists (format: `hathitrust_temp_<bookid>_<start>-<end>`)
- Valid PDFs in temp directory are automatically detected and skipped
- Use `resume: false` in YAML to force fresh download

**Concurrent instance error?**
- Only one instance can run at a time to avoid rate limiting issues
- If you see "Another instance is already running" but know this is wrong:
  - Delete the lock file: `rm /tmp/hathitrust_downloader.lock` (Linux/Mac)
  - Or on Windows: delete `%TEMP%\hathitrust_downloader.lock`

**Disk space issues?**
- The script requires 2GB minimum free space to start
- Warns when space drops below 1GB during download
- Downloads are stored in current directory

## License

MIT License - see [LICENSE](LICENSE) for details.
