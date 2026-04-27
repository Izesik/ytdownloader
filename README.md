# yt

A minimal CLI to download YouTube videos in HD to `~/youtube/`.

## Requirements

```bash
pip3 install yt-dlp
brew install ffmpeg
```

## Install

```bash
git clone https://github.com/isaacnunez2002/ytdownloader.git
cd ytdownloader
chmod +x yt
ln -s "$PWD/yt" /opt/homebrew/bin/yt
```

## Usage

```bash
yt -d <url>                  # Download HD video (up to 1080p)
yt -d <url> --quality 720    # Cap at 720p
yt -d <url> --audio          # Download as MP3
yt --help
```

Videos are saved to `~/youtube/` named after the video title.
