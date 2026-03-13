# TikTok Downloader

![TikTok](assets/TikTok.png)

Downloads TikTok videos from a URL list as `.mp4` files. Spoofs browser headers (User-Agent + Referer) to bypass restrictions and grab the best available quality.

## Requirements

- Python 3.10+
- [yt-dlp](https://github.com/yt-dlp/yt-dlp)
- [ffmpeg](https://ffmpeg.org/) — required for video+audio merging

## Setup

```bash
# 1. Clone
git clone https://github.com/Jordan-Hymas/TikTokSpoofer.git
cd TikTokSpoofer

# 2. Install dependencies
pip install yt-dlp

# macOS (recommended ffmpeg install)
brew install ffmpeg

# 3. Export TikTok cookies (recommended)
yt-dlp --cookies-from-browser chrome --cookies cookies.txt "https://www.tiktok.com"
```

> **Why cookies?** TikTok rate-limits anonymous requests. Exporting your session cookies bypasses this. Re-run if downloads start failing.
>
> Replace `chrome` with `firefox` or `safari` if needed.

## Usage

Add TikTok URLs to `urls.txt` (one per line) then run:

```bash
python3 main.py
```

Downloaded files are saved to `media/output/`.

```bash
# Optional: pass a custom URL file
python3 main.py /path/to/my-urls.txt
```

**How it works:**
- Reads URLs from `urls.txt`
- Downloads up to 10 videos per run
- Successfully downloaded URLs are removed from `urls.txt` automatically
- Failed URLs stay in `urls.txt` so the next run retries them

## Configuration

Edit the constants at the top of `main.py`:

| Variable | Default | Description |
|---|---|---|
| `MAX_DOWNLOADS` | `10` | Max videos per run |
| `COOKIES_FILE` | `cookies.txt` | Path to exported cookies file (preferred) |
| `COOKIES_BROWSER` | `"firefox"` | Browser to extract cookies from if `cookies.txt` not found |
| `DOWNLOAD_DIR` | `media/downloads` | Staging directory |
| `OUTPUT_DIR` | `media/output` | Final output directory |
| `URL_FILE` | `urls.txt` | Default URL list |

## Refreshing Cookies

If downloads start failing, your cookies have expired. Re-export:

```bash
yt-dlp --cookies-from-browser chrome --cookies cookies.txt "https://www.tiktok.com"
```

## Notes

- **`urls.txt` is gitignored** — create it manually and paste TikTok URLs in one per line. It is not included in the repo.
- **`COOKIES_BROWSER`** defaults to `firefox`. If you use Chrome or Safari, change it to `"chrome"` or `"safari"` in `main.py`, or just drop an exported `cookies.txt` in the project folder and it will be used automatically.
- **`yt-dlp` and `ffmpeg` must be installed** before running — `pip install yt-dlp` and `brew install ffmpeg` (macOS).
