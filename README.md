# Ars. — downloads

*architecture modeling as a craft* — a keyboard-first desktop editor for ArchiMate® 3.2 models.

This repository only hosts the installers. The links below always point to the **latest** release.

| OS | Download |
|---|---|
| **Windows** 10/11 (x64) | [Installer (.exe)](https://github.com/sergueymarkov/ars-releases/releases/latest/download/Ars-windows-x64-setup.exe) · [MSI](https://github.com/sergueymarkov/ars-releases/releases/latest/download/Ars-windows-x64.msi) |
| **macOS** Apple Silicon | [Ars-macos-arm64.dmg](https://github.com/sergueymarkov/ars-releases/releases/latest/download/Ars-macos-arm64.dmg) |
| **macOS** Intel | [Ars-macos-x64.dmg](https://github.com/sergueymarkov/ars-releases/releases/latest/download/Ars-macos-x64.dmg) |
| **Linux** Debian / Ubuntu | [.deb](https://github.com/sergueymarkov/ars-releases/releases/latest/download/Ars-linux-amd64.deb) |
| **Linux** Fedora / openSUSE | [.rpm](https://github.com/sergueymarkov/ars-releases/releases/latest/download/Ars-linux-x86_64.rpm) |
| **Linux** any distro | [AppImage](https://github.com/sergueymarkov/ars-releases/releases/latest/download/Ars-linux-x86_64.AppImage) |

Older versions: [all releases](https://github.com/sergueymarkov/ars-releases/releases).

## First launch

The builds are not code-signed yet.

- **Windows:** SmartScreen may say "unknown publisher" → *More info → Run anyway*.
- **macOS:** right-click Ars in Applications → *Open*. If macOS says the app is damaged:
  `xattr -dr com.apple.quarantine /Applications/Ars.app`
- **Linux:** `sudo apt install ./Ars-linux-amd64.deb`, or `chmod +x Ars-linux-x86_64.AppImage` and run it.
  Needs WebKitGTK 4.1 (Ubuntu 22.04+, Debian 12+, Fedora 37+).

Ars is free software under the MIT License. ArchiMate® is a registered trademark of The Open Group;
Ars is not affiliated with or endorsed by The Open Group.
