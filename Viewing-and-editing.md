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
- **Related:** up to 12 posts that share the rarer tags or look alike. They appear once the picture above has loaded.

Big images open as a smaller copy, and switch to the original when you zoom in or choose *Show original*. *Settings* can always open originals instead.

## Editing

The crop button in the viewer opens the editor. It fills the window. On a wide screen the tools sit beside the picture, on the side you picked for your main hand; on a tall one they sit under it.

For a picture:

- **Crop:** drag any edge or corner of the box, or drag inside it to move it. It works with a finger as well as a mouse.
- **Proportions:** free, the picture's own, or 1:1, 3:4, 2:3, 4:5 and 9:16. The button after them switches between portrait and landscape. With a mouse, the wheel scrolls the list when it runs off the side. *Custom* takes any two numbers.
- **Straighten:** the ruler turns the picture up to 45° either way and zooms in just enough to hide the corners. Tap the angle to go back to 0°.
- **Turn and flip:** quarter turns left and right, and mirror left to right or top to bottom.

Undo and redo are at the top, and so are their keys: Ctrl+Z, Ctrl+Shift+Z (or Ctrl+Y) and Ctrl+S to save. Esc closes the editor.

For a video, the editor trims it: type the start and end times, or take the playing position.

Your original file is never changed. The result is saved as a new post with the same tags, and the original goes to the recycle bin. For a few seconds after saving, *Undo* brings the original back and removes the new post. To keep both, open the arrow beside *Save* and pick *Keep original*. The button then reads *Save copy*, and the editor remembers your choice.

Trimming a video needs ffmpeg on the server, which the Docker image includes. It's a lossless copy when the video's keyframes allow it, and a re-encode otherwise.

## Text and translation

When these are on, the panel shows text read from the image, with *Copy* and *Translate*, and a button on the image draws a translation over comic and manga pages. See [AI features](AI-features).
