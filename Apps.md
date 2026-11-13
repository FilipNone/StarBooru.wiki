The web, desktop and Android apps are the same code, so they have the same features. All of them need a [running server](Installation).

## Getting the apps

Download the app for your system from [Releases](https://github.com/FilipNone/StarBooru/releases):

| System | File |
|---|---|
| Windows | `.msi` |
| macOS (Apple silicon) | `.dmg` |
| Linux (Debian, Ubuntu) | `.deb` |
| Android (64-bit ARM) | `.apk` |

There is no iOS app. On other Linux distributions, build the app yourself as shown below.

The Windows and macOS builds aren't code-signed, so the system warns you before opening them:

- **Windows:** on the SmartScreen prompt, choose **More info**, then **Run anyway**.
- **macOS:** after the first attempt to open the app, go to **System Settings**, **Privacy & Security**, and choose **Open Anyway**.

On Android, allow your browser or file manager to install apps when it asks. A release can't replace a build you made yourself, so uninstall that one first.

To build the apps yourself you need Rust, the Dioxus CLI and, for each platform, the tools listed in [docs/development.md](https://github.com/FilipNone/StarBooru/blob/main/docs/development.md):

```sh
dx bundle --desktop --release -p starbooru-app
tools/brand/android-build.sh --release --target aarch64-linux-android
```

The desktop command makes the installers for the system it runs on.

## Connecting

Start the app and enter your server's address, such as `https://booru.example.com`, then sign in. The address is the same one you open in a browser. In a browser, you just open that address.

Your sign-in lasts 90 days. *Settings* lists your signed-in devices, where you can sign out any of them.

## What's different on each app

- **Desktop and Android:** thumbnails and the images you've opened are kept on disk, so they open at once. *Settings* sets the limit (512 MB by default) and can clear it. Videos and originals over 64 MiB stream from the server.
- **Android:** colours follow your wallpaper on Android 12 and newer. *Battery saver* stops videos from starting by themselves, skips loading ahead and shortens animations. By default it turns on at 20% battery when not charging, and when the system asks to save data.
- **Tablets and laptops:** *Settings › Hand* moves the side navigation and the viewer's tools to the left or right.
- **Phones:** the arrow that takes the gallery back to its top sits above the bottom bar, on the side *Settings › Hand* picks: the right, unless you choose the left. On bigger screens it sits in the middle.

Not available yet: in-app updates, sync, offline use, and keeping your sign-in in the system keyring. On the desktop the token is stored in your user config folder.
