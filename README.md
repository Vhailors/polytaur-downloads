# Polytaur downloads

[Polytaur](https://sceneaxi.raijuna.com) (formerly SceneAxi) is an interactive engine and library for games
and web pages. This repository holds the files of its free editor, a native app for x86-64 Linux. It holds
only the downloads, not the project's source.

Download [`native-editor-0.0.0-45e9389`](https://github.com/Vhailors/polytaur-downloads/releases/tag/native-editor-0.0.0-45e9389),
the build that the [Polytaur site](https://sceneaxi.raijuna.com/engine) offers.
The [other releases](https://github.com/Vhailors/polytaur-downloads/releases) are older builds or unsigned test builds.
The older `desktop-linux` releases are the earlier Electron application.

On Windows or a Mac, use the web editor: <https://sceneaxi.raijuna.com/editor>

The editor does not tell you about a newer build yet. Follow the release feed:
<https://github.com/Vhailors/polytaur-downloads/releases.atom>

Something does not work? [Open an issue here](https://github.com/Vhailors/polytaur-downloads/issues),
or use the contact panel on <https://sceneaxi.raijuna.com/engine>.
Name the file, your Linux version and your graphics card.

## Check and run

The editor needs glibc 2.34 or newer, such as Ubuntu 24.04 or Linux Mint 22, and a Vulkan
graphics driver.

Download the AppImage or the Debian package together with `SHA256SUMS` into one folder:

```bash
sha256sum --ignore-missing -c SHA256SUMS

# The portable AppImage:
chmod +x Polytaur-Engine-Desktop-0.0.0-linux-x86_64.AppImage
./Polytaur-Engine-Desktop-0.0.0-linux-x86_64.AppImage

# Or the Debian package:
sudo apt install ./Polytaur-Engine-Desktop-0.0.0-linux-amd64.deb
```

This is an early build. It is not code-signed and does not update itself. No screen reader can
use the editor; the `sceneaxi` command in the Debian package does the same authoring from a
terminal.

## Licences

The [Polytaur Game Licence](https://sceneaxi.raijuna.com/licence) covers the native editor.
You may publish and sell what you make with it, and you may not pass on or sell the editor
itself. It does not cover the older Electron application. The third-party software inside the files
stays under its own licences. The native editor's packages carry their texts, in
`usr/share/doc/polytaur-desktop`. For the Electron application they are in
[`THIRD-PARTY-NOTICES.txt`](THIRD-PARTY-NOTICES.txt).
