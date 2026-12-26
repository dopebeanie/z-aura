# Z-Aura 0.4.5 · Первый запуск и новая главная / Guided setup and a new Home

**Windows 10/11 x64 · RU / EN · `Z-Aura.exe` · 133 479 936 байт / bytes**

### Что изменилось

При первом запуске проверьте выбранные адреса и нажмите **«Начать»**. Z-Aura проверит пять сервисов, при необходимости изменит сетевые параметры Windows и попробует включить подходящий профиль. После настройки откроется **«Главная → Подключение»**. Чтобы выбрать профиль самостоятельно, нажмите **«Пропустить настройку»**. После обновления для этого есть кнопка **«Оставить мои настройки»**.

- **Адреса Windows.** По умолчанию отмечены Discord, Telegram, GitHub и Roblox. Запись в `hosts` действует для всех программ. Нажмите «Какие адреса изменятся?» для просмотра или снимите все галочки, чтобы пропустить запись. Перед изменением Z-Aura создаёт резервную копию и сохраняет записи других программ. Адреса могут устареть.
- **Помощь с подключением.** «Проверить подключение» проверяет сайт и отдельный ресурс для Discord, Roblox, GitHub, Telegram и YouTube без изменения настроек Windows. Например, вы увидите, что сайт Discord доступен, даже если картинка не загрузилась. «Всё ещё не работает?» подскажет следующий шаг.
- **Главная.** Здесь собраны выбор профиля и переключатель Telegram, «Режимы и игры», YouTube и «Фоновая работа». Повторное нажатие «Главная» открывает первую вкладку. Подробные настройки профилей и журнал доступны через «Дополнительно».
- **Меню.** Инструкция доступна сразу. Discord, Telegram-канал, пожертвования, панель управления и поиск (`Ctrl+K`) остаются на месте при сворачивании «Дополнительно». Длинные имена Discord переносятся на следующую строку.

### Как обновиться

- **0.4.1 и 0.3.3:** «Настройки → О проекте → Обновления Z-Aura». Дождитесь проверки файла и подтвердите перезапуск.
- **0.4.0:** понадобится разовая ручная замена. Эта версия отклоняет собственный EXE перед установкой. Скачайте `Z-Aura.exe`, сверьте SHA-256, выберите «Выход» в трее и сохраните старый EXE отдельно. Замените только `Z-Aura.exe` в прежней папке. Оставьте `portable.flag` и `data` на месте.

Для запуска нужен только `Z-Aura.exe`. В `START-HERE.txt` описаны запуск, проверка без изменения Windows и откат. Лицензии, уведомления и материалы сторонних проектов собраны в `Third-party-notices.zip`. Автоматические архивы GitHub содержат материалы выпуска. Исходный код Z-Aura в них не входит.

**EXE запрашивает права администратора и не подписан издателем.** Проверяйте источник загрузки и контрольную сумму. Z-Aura не является VPN и не скрывает IP.

---

### What’s new

On first launch, review the selected addresses and choose **Start**. Z-Aura checks five services, adjusts Windows network settings if needed and tries to start a suitable profile. Setup takes you to **Home → Connection**. To choose a profile yourself, select **Skip setup**, or **Keep my settings** after an upgrade.

- **Windows addresses.** Discord, Telegram, GitHub and Roblox are selected by default. The `hosts` file affects all Windows apps. Select “Which addresses will change?” for a preview, or clear all four boxes to skip the write. Z-Aura makes a backup before writing and preserves other apps’ entries. Addresses can become outdated.
- **Connection help.** **Check connection** tests the website and a separate resource for Discord, Roblox, GitHub, Telegram and YouTube without changing Windows settings. For example, you can see if the Discord site responds while its image fails to load. Choose **Still not working?** for suggestions.
- **Home.** Select a profile, control Telegram or switch to Modes and games, YouTube or Background operation. Select Home again to return to Connection. Profile editing and logs are under More options.
- **Sidebar.** Guide is in the main menu. Discord, Telegram channel, Donate, Control Panel and Search (`Ctrl+K`) remain visible when More options is collapsed. Long Discord names wrap onto multiple lines.

### How to upgrade

- **0.4.1 and 0.3.3:** open Settings → About → Z-Aura updates. Wait for verification and confirm the restart.
- **0.4.0:** replace the file manually once. This version rejects its own EXE before installation. Download `Z-Aura.exe`, verify the checksum, select Exit from the tray and save a backup of the old EXE. Replace only `Z-Aura.exe` in the original folder. Keep `portable.flag` and `data` in place.

Only `Z-Aura.exe` is required to run the app. See `START-HERE.txt` for first launch, read-only checks and rollback. `Third-party-notices.zip` contains licenses, notices and upstream materials. GitHub's automatic source archives contain release documentation and exclude the Z-Aura application source.

**The EXE requires administrator privileges and has no publisher signature.** Verify the download source and checksum. Z-Aura is not a VPN and does not hide your IP.

### SHA-256

```text
55df035e5ff6fcc6af1ae3884979c3cc8da4a2272daa23530082eb1de460cd53  Z-Aura.exe
```

### Проверки / Verification

**964** проверки интерфейса / GUI checks · **2 488** встроенных проверок / internal assertions · **83** Node.js tests. Изолированная проверка обновления охватывает метаданные, SHA-256, замену копии 0.4.1 и откат при имитации сбоя. Шесть проверок анимации прошли со второй попытки. Полный перезапуск с повышенными правами, чистая Windows, системные изменения, голос, видео и игры вживую не проверялись.

Offline upgrade checks covered metadata, SHA-256, the 0.4.1 file swap and rollback after a simulated restart failure. All six motion checks passed on retry. A full elevated restart, a clean Windows installation, live system changes, voice calls, video playback and games remain unverified.
