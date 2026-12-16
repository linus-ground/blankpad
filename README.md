# Blankpad

Blankpad is a simple plain text editor for macOS.

![Blankpad main window](docs/screenshots/main-light.png)

This repository is used for distribution only. It contains no source code. Installers (DMG) are published under [Releases](https://github.com/linus-ground/blankpad/releases), and the website and update feed are served from [GitHub Pages](https://linus-ground.github.io/blankpad/).

## Requirements

- macOS 26 Tahoe or later
- A Mac with Apple silicon or an Intel processor

## Installation

1. Download `Blankpad-x.y.z.dmg` from the [latest release](https://github.com/linus-ground/blankpad/releases/latest).
2. Open the disk image and drag Blankpad into the Applications folder.
3. Launch Blankpad from the Applications folder.

## Updates

Blankpad checks for updates once a day using [Sparkle](https://sparkle-project.org). When a new version is available, Blankpad shows a prompt; choosing **Install Update** downloads, verifies, and installs it, then relaunches the app. To check manually, choose **Check for Updates…** from the Blankpad menu. Automatic checks can be turned off in **Settings > General**.

Settings, open tabs and unsaved text are preserved across updates.

## Unsaved text

By default, Blankpad keeps your open tabs and unsaved text when you quit, and brings them back the next time you open it. This text is stored only on your Mac, unencrypted, in `~/Library/Application Support/Blankpad/Session`. You can turn this off in **Settings > Files**.

## License

Blankpad is distributed under the [PolyForm Perimeter License 1.0.0](LICENSE.md). You may use and share it for any purpose, including commercial use, except to provide others with a product that competes with Blankpad.

Third-party components and their licenses are listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Repository contents

| Path | Description |
|------|-------------|
| `docs/index.html` | Website (GitHub Pages) |
| `docs/screenshots/` | Screenshots for the website. They show made-up sample documents. |
| `docs/appcast.xml` | Update feed read by the app. Each release is signed with an EdDSA key, and the app installs only updates whose signature matches. |
| `LICENSE.md` | License |
| `THIRD-PARTY-NOTICES.md` | Third-party notices |
