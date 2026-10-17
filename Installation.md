# Installation

TubeTrim runs in Docker, so everything it needs (ffmpeg, yt-dlp and friends) comes bundled. You don't have to install any of them yourself.

## What you need

- **Docker Desktop** (macOS / Windows) or **Docker Engine with the Compose plugin** (Linux). [Get Docker](https://docs.docker.com/get-docker/).
- About 1 GB of free disk space for the images, plus room for your audio files.

## Install and start

```sh
git clone https://github.com/CaddyDz/tubetrim.git
cd tubetrim
docker compose up --build -d
```

The first build takes a few minutes. When it's done, open **<http://localhost:8000>** in your browser.

> No git? Download the source zip from the [latest release](https://github.com/CaddyDz/tubetrim/releases/latest), unzip it, and run the `docker compose` command inside the folder.

## Stop, start, update

| To… | Run (inside the `tubetrim` folder) |
|---|---|
| Stop | `docker compose down` |
| Start again | `docker compose up -d` |
| Update to the latest version | `git pull && docker compose pull && docker compose build --no-cache && docker compose up -d` |

**Update regularly.** YouTube changes often, and updating is the fix for most download problems.

## Running it on a server

You can run TubeTrim on a home server or VPS the same way. It has **no login or password protection**, so:

- keep it on your private network or behind a VPN, **or**
- put it behind a reverse proxy that adds authentication.

Don't expose port 8000 directly to the internet.

## Where files go

Converted files are kept temporarily in the `data/` folder next to the app. Files older than 24 hours are deleted the next time TubeTrim starts. Always use the **Download** button to keep a copy.

Next: **[Using TubeTrim](Using-TubeTrim)**
