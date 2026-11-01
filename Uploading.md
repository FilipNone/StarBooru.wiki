![The Upload page with a queue of files](https://raw.githubusercontent.com/FilipNone/StarBooru/main/docs/showcase/upload-dark.webp)

## What you can upload

| Kind | Formats |
|---|---|
| Images | JPEG, PNG, WebP, BMP, TIFF, AVIF, JPEG XL |
| Animations | GIF |
| Videos | MP4, WebM, MKV, MOV |

Files are recognised by their content, not their name, so a picture saved without an extension still works. The largest upload is 512 MiB unless your admin changed it. Files over 2 MiB go up in pieces, several at a time on a fast connection, and a piece that fails is sent again. If the app closes, the upload starts over next time.

Your original is kept exactly as it is. Big images also get a smaller copy for viewing, which is kept only if it saves a good amount of space.

## Ways to add files

- **Drop them anywhere on the gallery.** A sheet asks for tags and a rating, and the new posts appear without leaving the page.
- **Use the Upload tab.** Drop files on it, or click to choose them.
- **Choose a folder.** StarBooru takes the images and videos in it, skips everything else and tells you how many it skipped. Keep *Tag files with their folder name* on to tag them all with the folder's name.
- **Paste web addresses.** The server downloads them in the background, so this goes on even after you close the app. Only public addresses work by default.
- **Search another booru.** *Upload › Other boorus* searches Danbooru, Gelbooru-style sites, Moebooru sites, e621 and Blombooru, and imports what you pick with its tags, rating and source.

To move a whole library in one go, see [Importing a library](Importing).

## Tags and ratings

On the Upload tab, *Tags for all files* and *Rating* apply to the whole queue, and each file also has its own tag field. Then press *Upload*. You can leave the page while it runs: the Upload tab shows a count.

Ratings are safe, sensitive, questionable and explicit.

## Duplicates

The same file can't be uploaded twice, and the error names the post that already has it. If that post is in the recycle bin, the error says so: restore it from there, under *Settings › Recycle bin*.

Files that look alike without being identical are handled by *Settings › Duplicate finder*. It groups them, keeps the best copy, can merge their tags, and puts the rest in the recycle bin.

## Recycle bin

Deleting a post moves it to the recycle bin, and it stays there until someone empties the bin or deletes the post for good. An admin can also set the bin to empty itself after a number of days.
