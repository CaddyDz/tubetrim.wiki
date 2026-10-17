# Formats and Trimming

## Which format should I pick?

| Format | Quality | File size (per minute, roughly) | Best for |
|---|---|---|---|
| **mp3** *(default)* | High, variable bitrate (~190 kbps) | ~1.5 MB | Plays everywhere: phones, cars, old players |
| **m4a** | High, 192 kbps AAC | ~1.4 MB | Apple devices, podcasts apps, slightly better quality per MB |
| **wav** | Uncompressed (16-bit) | ~10 MB | Editing in a DAW or audio editor, sampling |

**Not sure? Use mp3.**

Note: TubeTrim can't make audio *better* than what YouTube serves. Choosing wav gives you an uncompressed copy that's convenient for editing, not higher fidelity than the source.

## Trimming

Use **Start** and **End** to keep only part of the video.

| You type | Means |
|---|---|
| `90` | 90 seconds |
| `1:30` | 1 minute 30 seconds |
| `1:02:30` | 1 hour 2 minutes 30 seconds |
| *(blank)* | Start: the beginning. End: the end of the video. |

Rules:

- **Start must be before End.**
- You can fill in just one: only **Start** means "from here to the end"; only **End** means "from the beginning to here".
- An **End** later than the video's length is fine. It just stops at the end of the video.
- A **Start** at or after the video's length gives the error *"Trim start is beyond video length"*.

### Precision

Cuts are accurate to well under a second, which is right for clips, ringtones, and samples. If you need sample-exact edits, convert to **wav** with a little extra on each side and fine-tune in an audio editor.

### Tip: finding timestamps

On YouTube, pause where you want to cut and read the time under the player. Or right-click the video → *Copy video URL at current time*; the `t=` value is the time in seconds.

Next: **[FAQ and Troubleshooting](FAQ-and-Troubleshooting)**
