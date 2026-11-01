The web, desktop and Android apps are the same code, so they have the same features. All of them need a [running server](Installation).

## Getting the apps

The first release isn't out yet, so for now the apps are built from source. You need Rust, the Dioxus CLI and, for each platform, the tools listed in [docs/development.md](https://github.com/FilipNone/StarBooru/blob/main/docs/development.md).

```sh
dx bundle --desktop --release -p starbooru-app
tools/brand/android-build.sh --release --target aarch64-linux-android
```

The desktop command makes the installers for the system it runs on: `.deb` and `.AppImage` on Linux, `.msi` on Windows and `.dmg` on macOS.

| Platform | State |
|---|---|
| Web | Used daily |
| Linux desktop | Used daily |
| Android | Run on Android 13, on a phone and in Waydroid |
| Windows, macOS | Same code, but not run yet. Reports are welcome. |
| iOS | No app |

## Connecting

Start the app and enter your server's address, such as `https://booru.example.com`, then sign in. The address is the same one you open in a browser. In a browser, you just open that address.

Your sign-in lasts 90 days. *Settings* lists your signed-in devices, where you can sign out any of them.

## What's different on each app

- **Desktop and Android:** thumbnails and the images you've opened are kept on disk, so they open at once. *Settings* sets the limit (512 MB by default) and can clear it. Videos and originals over 64 MiB stream from the server.
- **Android:** colours follow your wallpaper on Android 12 and newer. *Battery saver* stops videos from starting by themselves, skips loading ahead and shortens animations. By default it turns on at 20% battery when not charging, and when the system asks to save data.
- **Tablets and laptops:** *Settings › Hand* moves the side navigation and the viewer's tools to the left or right.

Not available yet: in-app updates, sync, offline use, and keeping your sign-in in the system keyring. On the desktop the token is stored in your user config folder.
