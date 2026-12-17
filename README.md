# Jouzu Desktop releases

Jouzu Desktop is a desktop app for [Jouzu](https://www.npmjs.com/package/jouzu), an AI work
agent: chat with it in your own folders, approve what it does, and see which files it changed.
It runs on Windows, macOS and Linux.

This repository holds the installers, the update feeds the app reads, and bug reports. It
contains no source code.

## Download

Get the installer from the
[latest release](https://github.com/shisa-ai/jouzu-desktop-releases/releases/latest).

| System | File |
| --- | --- |
| Windows 10 and 11 (x64) | `JouzuDesktop_<version>_x64-setup.exe` |
| macOS (Apple Silicon) | `JouzuDesktop_<version>_aarch64.dmg` |
| Linux (x64) | `JouzuDesktop_<version>_amd64.AppImage` |
| Debian, Ubuntu (x64) | `JouzuDesktop_<version>_amd64.deb` |

If that page has no release yet, the first one has not been published here. Versions ending in
`-rc.N` are test builds; find them under
[all releases](https://github.com/shisa-ai/jouzu-desktop-releases/releases).

The app checks for updates itself. The `desktop-update` and `desktop-update-qa` releases are
the feeds it reads, not downloads.

## Report a bug

[Open a bug report](https://github.com/shisa-ai/jouzu-desktop-releases/issues/new?template=bug_report.md)
with the app version, your operating system and the steps to reproduce. Reports are public:
never include API keys, sign-in details or private files.
