# Z-Aura 0.4.1 · Windows 10/11 x64

## Как обновиться

**С 0.3.3** откройте **Настройки → О проекте → Обновления Z-Aura** и проверьте обновления. Можно переходить сразу на 0.4.1.

**С опубликованной 0.4.0** один раз замените EXE вручную. Перед установкой эта сборка проверяет собственный файл и отклоняет его из-за ошибки в метаданных.

1. Скачайте `Z-Aura.exe` и `Z-Aura.sha256.txt` из [релиза 0.4.1](https://github.com/dopebeanie/Z-Aura/releases/tag/v0.4.1). Сверьте SHA-256 командой `Get-FileHash .\Z-Aura.exe -Algorithm SHA256` в PowerShell из папки загрузки.
2. В меню Z-Aura в трее выберите **Выход**. Крестик может просто скрыть окно.
3. В прежней папке замените только `Z-Aura.exe`. Оставьте `portable.flag` и папку `data` на месте, если они есть. Запустите приложение.

## Что исправлено

- **Анимации.** При быстрых переходах страницы и вкладки сохраняют текущие положение и прозрачность. Перенаведение на кнопки больше не сбрасывает масштаб между кадрами. Скрытые вкладки настроек и фоновой работы создаются при первом открытии.
- **Трей и таблицы.** Меню трея начинает анимацию с первого кадра. При возврате уже активного окна убрали повторный вызов показа. «Списки» больше не читают файлы для предпросмотра другого раздела. Галочки в таблицах профилей и списков отображают состояние без обработчиков мыши и анимаций.
- **Оформление.** Все 12 палитр сразу меняют фон и стеклянные панели в обоих режимах. Смена одного из 16 акцентов больше не пересоздаёт фон. Для градиентов используется уменьшенная текстура. Текст и элементы управления отрисовываются отдельно.
- **Обновления.** Восстановлена сборка через нативный загрузчик с исходным именем `Z-Aura.exe` и версией файла `0.4.1.0`. Сохранены проверки размера, версии, источника и SHA-256.
- **Discord.** В активность передаются «Telegram-канал» и «Мои настройки». Публичную ссылку можно задать в **Настройки → Discord → Мой Alt**. Пустое поле возвращает [инструкцию](https://github.com/dopebeanie/Z-Aura/blob/main/docs/SETTINGS.md). Вход в Discord через Z-Aura не меняет ссылку. В режиме стримера остаётся только Telegram. Обновлены предпросмотр и подсказки на русском и английском.

Discord может скрывать кнопки в вашем собственном профиле. Их отображение с другого аккаунта пока не проверено.

## Проверки

Прошли 82 теста Node, 2 288 встроенных проверок и 403 проверки интерфейса. На тестовой сборке без повышения прав проверили 24 сочетания палитры и режима, а также восемь сценариев отрисовки WPF. При навигации число интервалов длиннее 33,4 мс сократилось с восьми до пяти. Самый длинный интервал составил 77,92 мс против 88,57 мс в 0.4.0. При этом 95-й процентиль вырос с 18,18 до 20,71 мс. На этом ПК отдельные задержки сохранились.

Обновляторы из опубликованных 0.3.3 и 0.4.0 приняли новый EXE при проверке загрузки, SHA-256 и метаданных. Полный цикл замены и перезапуска с правами администратора не проверялся.

## English

**From 0.3.3**, check for updates in **Settings → About** and update directly to 0.4.1. **From the published 0.4.0 build**, replace the EXE once by hand. Its updater rejects its own file metadata before installation. Verify the download against `Z-Aura.sha256.txt`, exit Z-Aura from the tray and replace only `Z-Aura.exe` in its original folder. Keep `portable.flag` and `data` if present.

- Interrupted transitions preserve position, opacity and button scale. Hidden settings and background service tabs load on demand.
- The tray menu animates from its first frame. Restoring an active window skips a redundant call. Lists skip unrelated file previews, and read-only table checkmarks no longer run interactive animations.
- All 12 palettes update the backdrop immediately in light and dark modes. Accent changes reuse the backdrop. Only the gradient texture is downsampled.
- The native launcher restores the expected EXE name and version. Size, source, version and SHA-256 checks remain in place.
- Discord activity includes **Telegram channel** and **My settings**. Set the public link under **Settings → Discord → My Alt** or clear it to use the [guide](https://github.com/dopebeanie/Z-Aura/blob/main/docs/SETTINGS.md). Streamer Mode keeps only Telegram. The preview and help text support both languages. Discord may hide buttons on your own profile. Visibility from a second account has not been verified.

All 82 Node tests, 2,288 self-test assertions and 403 GUI checks passed. In a local WPF test, navigation gaps above 33.4 ms fell from eight to five. The maximum fell from 88.57 to 77.92 ms while the 95th percentile rose from 18.18 to 20.71 ms. Occasional stalls remain. The original updaters accepted the release file in download and metadata tests. A full elevated replacement and restart remains unverified.

**SHA-256** · `4866ea6714ae209dde5106b59abea5c4869484c77457fb726e68faa2b8fce7c0`
