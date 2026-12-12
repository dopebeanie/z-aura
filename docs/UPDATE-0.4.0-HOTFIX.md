# Z-Aura 0.4.0 hot-fix release

This is the public release note for the Windows x64 hot-fix build. The Z-Aura application source code is intentionally not included in this repository.

## Fixes

- Telegram channel button keeps its label on one line and trims only when space is insufficient.
- Tray menu header uses the embedded Z-Aura PNG logo.
- Primary controls update their accent gradient and hover outline when the selected accent changes.

## Included

- 22 retained winws strategies and 24 separate zapret2/winws2 profiles.
- 12 themes, 16 accent colors, compact subtabs, FAQ, Windows diagnostics, tray and mini-overlay updates.

## Verification

- 82 Node tests passed.
- 2287 self-test assertions passed.
- 334 GUI smoke checks passed with 158 screenshots and no FAILED records.

These checks do not establish live PUBG/BattlEye compatibility, clean-Windows installation, elevated WinDivert/TUN or service behavior, live Discord/Telegram connectivity, reboot behavior or ISP-specific reachability. Z-Aura does not modify anti-cheat and is not a VPN.
