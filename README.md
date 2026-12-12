# Z-Aura 0.4.0 hot-fix release

Z-Aura 0.4.0 is a Windows x64 release build for the zapret family of tools. This public repository contains release documentation, the project website, screenshots, licenses, notices and checksums. **Z-Aura application source code is intentionally not included in this repository.**

> Z-Aura is not a VPN. It does not hide your IP, add VPN encryption or guarantee anonymity or connectivity.

## Release highlights

- 22 retained winws strategies and 24 separate zapret2/winws2 profiles.
- 12 themes and 16 accent colors, FAQ, Windows diagnostics, tray and mini-overlay updates.
- Telegram sidebar button keeps its label on one line and trims only when needed.
- Tray menu header uses the embedded Z-Aura PNG logo.
- Primary controls update gradients and outlines when the selected accent changes.

## Download

- [Z-Aura.exe — GitHub Release 0.4.0](https://github.com/dopebeanie/Z-Aura/releases/download/v0.4.0/Z-Aura.exe)
- [All releases](https://github.com/dopebeanie/Z-Aura/releases)
- SHA-256: e710ba0fe19dbade6db89c113488dbe3b22f1e07cf19047dddd164d9a4708e13  Z-Aura.exe

The EXE is self-contained and does not require separately installed .NET or Python. It is not digitally signed; SHA-256 verifies file integrity, not publisher identity.

## Documentation

- [Start here](docs/START-HERE-0.4.0.txt)
- [Release notes](docs/UPDATE-0.4.0-HOTFIX.md)
- [Telegram announcement](docs/TELEGRAM-POST-0.4.0-HOTFIX.txt)
- [Repository contents](REPOSITORY-CONTENTS.md)
- [Third-party notices](NOTICE.md)
- [Project website](index.html)

## Verification

82 Node tests, 2287 self-test assertions and 334 GUI smoke checks passed locally; 158 screenshots were saved. These checks do not establish live PUBG/BattlEye compatibility, clean-Windows installation, elevated WinDivert/TUN or service behavior, live Discord/Telegram connectivity, reboot behavior or ISP-specific reachability. Z-Aura does not modify anti-cheat.

## Licensing

Original Z-Aura code is MIT, but the application source is intentionally not published here. Third-party components retain their own licenses and notices; see [NOTICE.md](NOTICE.md).
