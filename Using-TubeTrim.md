# Using TubeTrim

## Convert a video in four steps

1. **Paste a link.** Copy a YouTube URL and paste it into the box. After a moment TubeTrim shows the video's thumbnail, title, channel, and length, so you can check it's the right one.
2. **Trim (optional).** Fill in **Start** and/or **End** to keep only part of the video. Leave both blank for the whole thing. See [Formats and Trimming](Formats-and-Trimming#trimming) for accepted time formats.
3. **Pick a format.** mp3 is the default and works everywhere. See [which format to choose](Formats-and-Trimming#which-format-should-i-pick).
4. **Click Convert, then Download.** A progress bar shows each stage: *Queued → Fetching info → Downloading → Converting → Done*. When it finishes, a **Download** button appears.

Want another clip from the same video? Change the times or format and click **Convert** again.

## Links that work

You can paste any of these:

| Kind | Example |
|---|---|
| Normal video | `https://www.youtube.com/watch?v=dQw4w9WgXcQ` |
| Share link | `https://youtu.be/dQw4w9WgXcQ` |
| Short | `https://www.youtube.com/shorts/…` |
| Embed | `https://www.youtube.com/embed/…` |
| Finished live stream | `https://www.youtube.com/live/…` |
| Mobile link | `https://m.youtube.com/watch?v=…` |
| Just the video ID | `dQw4w9WgXcQ` |

Extra bits like `&t=42s` or `&list=…` are ignored. TubeTrim always converts the **single video**, never a whole playlist.

## What doesn't work

- **Playlists and channels**: one video at a time.
- **Live streams that are still running, and upcoming premieres**: wait until they've finished.
- **Private, members-only, or age-restricted videos**: TubeTrim isn't signed in to YouTube.
- **Other sites** (Vimeo, SoundCloud, …): YouTube only.

## Good to know

- TubeTrim converts **two videos at a time**. Extra conversions wait in the queue and start automatically.
- Keep the page open while converting. If you reload, the progress is lost from view (the conversion still finishes on the server, but you'd need to start it again to get a download button).
- The downloaded file is named after the video title.

Next: **[Formats and Trimming](Formats-and-Trimming)**
