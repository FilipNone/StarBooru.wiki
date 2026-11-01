![The viewer with a picture, its tags and its details](https://raw.githubusercontent.com/FilipNone/StarBooru/main/docs/showcase/viewer-dark.webp)

## Keyboard and mouse

| Input | Action |
|---|---|
| `←` `→` | Previous or next post, in the order of your search |
| `E` | Edit tags and rating |
| `F` | Full screen |
| `+` `−` | Zoom in or out |
| `0` | Fit to the screen |
| `Esc` | Reset the zoom, leave full screen, then go back to the gallery |
| Double click | Zoom in on a point, and again to fit |
| Mouse wheel | Zoom. At the top of the page, rolling up zooms and rolling down moves down the page. |
| Shift + click | Select a range, in the gallery's selection mode |

On a phone, swipe for the previous or next post and pinch to zoom.

## Under the picture

- **Votes:** thumbs up or down. `order:score` sorts by them.
- **Download:** saves the original file.
- **Share:** makes a link. See [Sharing](Sharing).
- **Related:** up to 12 posts that share the rarer tags or look alike.

Big images open as a smaller copy, and switch to the original when you zoom in or choose *Show original*. *Settings* can always open originals instead.

## Editing

*Edit image* turns, flips and crops a picture, or trims a video by typing times or taking the playing position.

Your original is never changed. The result is saved as a new post with the same tags, and you can choose to send the original to the recycle bin.

Trimming a video needs ffmpeg on the server, which the Docker image includes. It's a lossless copy when the video's keyframes allow it, and a re-encode otherwise.

## Text and translation

When these are on, the panel shows text read from the image, with *Copy* and *Translate*, and a button on the image draws a translation over comic and manga pages. See [AI features](AI-features).
