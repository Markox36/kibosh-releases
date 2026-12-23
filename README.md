<p align="center"><img src="kibosh.png" width="112" alt=""></p>
<h1 align="center">Kibosh</h1>
<p align="center">A terminal with tab groups, split panes, themes and liquid glass.</p>
<p align="center"><b><a href="https://github.com/Markox36/kibosh-releases/releases/latest">Download the latest version</a></b></p>

![Kibosh with two groups of tabs and three panes](hero.webp)

This repository only holds the downloads. Kibosh is made on Linux; the macOS and Windows versions are new and less tested.

## Install

### Linux

`kibosh-linux-x86_64.tar.gz`, for Wayland and X11, with glibc 2.35 or newer (Ubuntu 22.04, Debian 12, Fedora 36). The default font is [JetBrainsMono Nerd Font](https://www.nerdfonts.com/font-downloads); you can choose another one in the settings.

```sh
tar -xzf kibosh-linux-x86_64.tar.gz
cd kibosh
install -Dm755 kibosh ~/.local/bin/kibosh
install -Dm644 kibosh.png ~/.local/share/icons/hicolor/256x256/apps/kibosh.png
mkdir -p ~/.local/share/applications
sed "s|^Exec=.*|Exec=$HOME/.local/bin/kibosh|" kibosh.desktop > ~/.local/share/applications/kibosh.desktop
```

### macOS

`kibosh-macos-universal.zip`, for Apple and Intel processors. Unzip it and move `Kibosh.app` to Applications. It is not signed with an Apple certificate, so macOS blocks it the first time. To allow it:

```sh
xattr -dr com.apple.quarantine /Applications/Kibosh.app
```

### Windows

`kibosh-windows-x86_64.zip`, for Windows 10 and 11. Unzip it and open `kibosh.exe`. It is not signed, so SmartScreen may warn you: **More info** → **Run anyway**.

PowerShell does not tell the system its current folder, so there the tabs show the folder where it started.
