<p align="center"><img src="kibosh.png" width="112" alt=""></p>
<h1 align="center">Kibosh</h1>
<p align="center">A terminal with tab groups, split panes, themes and liquid glass.</p>
<p align="center"><b><a href="https://github.com/Markox36/kibosh-releases/releases/latest">Download the latest version</a></b></p>

![Kibosh with two groups of tabs and three panes](hero.webp)

This repository only holds the downloads. Kibosh is made on Linux; the macOS and Windows versions are new and less tested.

## Install

Since version 0.1.5, Kibosh says at the bottom of the sidebar when there is a new version, and updates with a click. To go from an older version to 0.1.5, install it again as below.

### Linux

For Wayland and X11, with glibc 2.35 or newer (Ubuntu 22.04, Debian 12, Fedora 36). The default font is [JetBrainsMono Nerd Font](https://www.nerdfonts.com/font-downloads); you can choose another one in the settings.

The files with `x86_64` are for Intel and AMD processors. On ARM, take the ones with `aarch64` and change it in the commands too.

**Debian, Ubuntu and derivatives**: `kibosh-linux-x86_64.deb`. Open it with the software center, or:

```sh
sudo apt install ./kibosh-linux-x86_64.deb
```

**Any distribution, without installing**: `kibosh-linux-x86_64.AppImage`.

```sh
chmod +x kibosh-linux-x86_64.AppImage
./kibosh-linux-x86_64.AppImage
```

**Other distributions, in the applications menu**: `kibosh-linux-x86_64.tar.gz`.

```sh
tar -xzf kibosh-linux-x86_64.tar.gz
cd kibosh
install -Dm755 kibosh ~/.local/bin/kibosh
install -Dm644 kibosh.png ~/.local/share/icons/hicolor/256x256/apps/kibosh.png
mkdir -p ~/.local/share/applications
sed "s|^Exec=.*|Exec=$HOME/.local/bin/kibosh|" kibosh.desktop > ~/.local/share/applications/kibosh.desktop
```

### macOS

`kibosh-macos-universal.dmg`, for Apple and Intel processors. Open it and drag Kibosh to Applications. It is not signed with an Apple certificate, so macOS blocks it the first time. To allow it:

```sh
xattr -dr com.apple.quarantine /Applications/Kibosh.app
```

### Windows

`kibosh-windows-x86_64-setup.exe`, for Windows 10 and 11. It installs Kibosh for your user, without administrator rights, and adds it to the Start menu. It is not signed, so SmartScreen may warn you: **More info** → **Run anyway**.

PowerShell does not tell the system its current folder, so there the tabs show the folder where it started.

### Android

`kibosh-android.apk`, for Android 8 or later: an app to see and use the terminals open on your computer. Download and open it on the phone; Android asks to allow installing from the browser.

Then, in Kibosh on the computer, turn on **Settings → Mobile → Phone access**, press **Show QR** and scan it with the app. Both have to be on the same network. The connection is not encrypted: on networks you do not trust, use [Tailscale](https://tailscale.com) or a VPN.
