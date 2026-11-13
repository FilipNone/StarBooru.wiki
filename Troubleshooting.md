## Uploading

**"This file is already post #N."** The same file is already on the server, so nothing was lost. The post is usually in the gallery. Search for it, or open `/post/N`.

**"This file is post #N, in the recycle bin."** You deleted it earlier. Restore it from *Settings › Recycle bin*.

**A folder uploaded fewer files than it holds.** Only images and videos in [supported formats](Uploading#what-you-can-upload) are taken, and the notice counts what was skipped. A dropped folder adds nothing: use *Choose a folder* instead.

**Big uploads fail.** Check `STARBOORU_MAX_UPLOAD_MB`. The apps send big files in pieces, so a proxy's limit on request size only matters for other tools that send a whole file at once.

**Uploads crawl behind Cloudflare, in a browser.** Turn off *Speed › Protocol Optimization › HTTP/3 (with QUIC)* in Cloudflare's dashboard, then restart the browser, which remembers HTTP/3 for up to a day.

**"This upload stopped."** The server restarted during the upload, or it sat idle for an hour. Upload the file again.

**Uploads are refused for being over your storage limit.** An admin can raise the limit. Posts in the recycle bin count towards it, so emptying yours can also help.

## Thumbnails and media

**Videos, AVIF or JPEG XL show a placeholder.** The server can't find ffmpeg. The Docker image includes it. Elsewhere, install it and restart: each start retries posts without a thumbnail.

**Media links stopped working.** Changing `STARBOORU_SECRET` invalidates them. Reload the app to get new ones, and keep the secret the same from then on.

**A sideways photo can't be cropped.** Posts uploaded before EXIF orientation was supported keep their old size and thumbnail. Turning the picture still works.

## Speed

**Scrolling or opening a post stutters.** Set *Settings › Appearance › Effects* to *Reduced*. The frosted glass, the entrance of new thumbnails and the glow behind a picture are what a small or old device pays most for. *Automatic* does this by itself after the gallery has stuttered a few times, so a device that only struggles now and then may still be on full effects.

## Signing in

**"Too many attempts."** After 10 failed sign-ins in 15 minutes, an account has to wait, even with the right password.

**"This password is easy to guess."** A new account needs a password that is hard to guess. While you type, the box turns from red through orange to green. Common passwords, keyboard runs like `qwerty`, `1234` sequences, repeated letters, years and your username all count against it. A few words that don't go together, or a longer password, gets it to green.

**Create account is missing.** Registration closes after the first account. Turn it on in *Administration › Server*, or set `STARBOORU_ALLOW_REGISTRATION=true`.

**Everyone hits the sign-in limit at once.** Behind a proxy, set `STARBOORU_TRUST_PROXY=true` so the limits see real client addresses. Turn it on only if the proxy sets `X-Forwarded-For`.

## Importing

**Web addresses or a library on your network are refused.** Only public addresses are allowed by default. See [Importing a library](Importing#if-something-fails).

## Backups

**Backups fail after a database upgrade.** `pg_dump` must be at least as new as the database, so update the image too.

## Desktop and Android

**The Linux desktop window stays blank.** Try `STARBOORU_DMABUF=0`.

**Android goes back to the launcher when the system theme changes.** This is a known bug: open the app again.

## Docker

**The volume can't be written to.** The container runs as uid 10001. A named volume gets this by itself, but a bind-mounted folder needs `chown 10001:10001`.

**Checking the server's health.** `GET /healthz` answers `ok` when the database responds.

## Still stuck?

Check the [known gaps](https://github.com/FilipNone/StarBooru/blob/main/docs/roadmap.md#known-gaps-and-risks), then [open an issue](https://github.com/FilipNone/StarBooru/issues/new/choose). Remove tokens and passwords from any logs you paste.
