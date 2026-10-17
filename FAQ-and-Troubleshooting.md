# FAQ and Troubleshooting

## Something stopped working

**Downloads were fine and now fail (often with "HTTP Error 403").**
YouTube changed something. Updating TubeTrim fixes this almost every time. Inside the `tubetrim` folder:

```sh
git pull
docker compose pull
docker compose build --no-cache
docker compose up -d
```

If it still fails right after updating, YouTube may have made a change the tools haven't caught up with yet. Try again in a day or two.

**"Not a valid YouTube URL or video ID"**
The link isn't a YouTube video link. Check it against the [list of links that work](Using-TubeTrim#links-that-work).

**"Could not determine video duration"**
The video is a live stream that's still running, or a premiere that hasn't happened. Wait until it's finished.

**"Video unavailable", "Private video", "Sign in to confirm your age"**
TubeTrim can only reach public videos that anyone can watch without signing in.

**"Trim start is beyond video length"**
Your Start time is after the end of the video. Check the video length shown on the card.

**"Times must look like 1:30, 1:02:30, or plain seconds"**
See [accepted time formats](Formats-and-Trimming#trimming).

**"Job not found — try converting again"**
TubeTrim was restarted while you were converting. Click **Convert** again.

**It's stuck on "Queued…"**
Two conversions are already running. Yours starts as soon as one finishes. Long videos take longer to download.

**The page won't load at localhost:8000.**
Check TubeTrim is running: `docker compose ps` in the `tubetrim` folder should show the `api` service as running. If not, `docker compose up -d`. If something else is using port 8000, change the left-hand number under `ports:` in `compose.yaml` (e.g. `"8080:8000"`) and open that port instead.

## Questions

**Is it free?** Yes, it's open source.

**Does it send my data anywhere?** No. It runs on your machine and only talks to YouTube to fetch the video.

**Can it download video, not just audio?** No. TubeTrim is audio-only by design.

**Can it do whole playlists?** No, one video at a time.

**Can I use it from my phone?** Yes, if it's running on a computer or server on the same network: open `http://<that-machine's-IP>:8000` on your phone. Don't expose it to the internet without adding a password in front of it (see [Installation → Running it on a server](Installation#running-it-on-a-server)).

**Where are my files stored?** Temporarily in the `data/` folder. They're removed after 24 hours (on the next restart). Always use **Download** to keep a copy.

**Is downloading from YouTube legal?** It depends on the content and where you live. TubeTrim is meant for content you have the right to download. See [Fair use](Home#fair-use).

## Still stuck?

[Open an issue](https://github.com/CaddyDz/tubetrim/issues/new) and include the link you tried, the error message, and the output of `docker compose logs --tail 50 api`.
