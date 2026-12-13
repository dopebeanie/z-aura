<div align="center">
  <img src="Z-Aura-GitHub/assets/logo.png" alt="Z-Aura" width="88">
  <h1>Z-Aura</h1>
  <p><strong>Ваш поток. Ваши правила.<br>Your flow. Your rules.</strong></p>
  <p>Нативный интерфейс для zapret · Windows 10/11 x64 · Один portable EXE</p>
  <p>
    <img src="https://img.shields.io/badge/version-0.4.1-7C3AED?style=flat-square" alt="Version 0.4.1">
    <img src="https://img.shields.io/badge/.NET_10-WPF-8B5CF6?style=flat-square" alt=".NET 10 / WPF">
    <img src="https://img.shields.io/badge/Interface-RU_%2F_ENG-A78BFA?style=flat-square" alt="RU / ENG">
  </p>
  <p>
    <a href="#ru">Русский</a> · <a href="#en">English</a> ·
    <a href="https://github.com/dopebeanie/Z-Aura/releases">Скачать / Releases</a> ·
    <a href="https://t.me/zaurafork">Telegram · @zaurafork</a>
  </p>
</div>

> **Не VPN.** Z-Aura не скрывает IP, не добавляет VPN-шифрование и не гарантирует анонимность или доступность сайтов.
> **Not a VPN.** Z-Aura does not hide your IP, add VPN encryption or guarantee anonymity or connectivity.

## Z-Aura 0.4.1 · что нового / what's new

[Скачать / Download Z-Aura.exe](https://github.com/dopebeanie/Z-Aura/releases/download/v0.4.1/Z-Aura.exe) · [Релиз / Release & SHA-256](https://github.com/dopebeanie/Z-Aura/releases/tag/v0.4.1) · [Настройки / Settings](docs/SETTINGS.md)

| Изменение | Что исправили | English |
| :--- | :--- | :--- |
| Анимации · Motion | При быстром переходе между страницами и вкладками движение продолжается с текущей позиции. Скрытые вкладки настроек и фоновой работы загружаются при первом открытии. | Rapid page and tab changes preserve the current position and opacity. Hidden settings and background service tabs load on demand. |
| Фон · Background | Все 12 палитр меняют фон сразу в светлом и тёмном режимах. 16 акцентов настраиваются отдельно. | All 12 palettes update the background immediately in light and dark modes. The 16 accent colors are independent. |
| Обновления · Updates | Исправлены метаданные EXE для перехода с 0.3.3 сразу на 0.4.1. Проверка SHA-256 сохранена. | The native EXE metadata supports updating directly from 0.3.3. SHA-256 checks remain enabled. |
| Discord | Для кнопок «Telegram-канал» и «Мои настройки» не нужно привязывать аккаунт к Z-Aura. Задайте ссылку в **Настройки → Discord → Мой Alt**. По умолчанию открывается [инструкция](docs/SETTINGS.md). В режиме стримера остаётся только Telegram. | **Telegram channel** and **My settings** do not require linking your account to Z-Aura. Set **My Alt** under **Settings → Discord** or leave it empty for the [guide](docs/SETTINGS.md). Streamer Mode shows only Telegram. |
| Трей и таблицы · Tray and tables | Убрали повторный показ окна при восстановлении, лишние чтения файлов в «Списках» и анимации у галочек в таблицах. | Window restore skips a redundant call. Lists skip unrelated file previews. Read-only table checkmarks no longer run interactive animations. |

> **Переход с опубликованной 0.4.0** требует разовой ручной замены. Выберите **Выход** в трее, скачайте и проверьте новый файл, замените только `Z-Aura.exe` в прежней папке. Сохраните `portable.flag` и `data`, если они есть.
>
> **Upgrading from the published 0.4.0 build** requires a one-time manual replacement. Exit from the tray, download and verify the new file, then replace only `Z-Aura.exe` in the same folder. Keep `portable.flag` and `data` if present.

Discord может скрывать кнопки в вашем собственном профиле. Проверьте их с другого аккаунта. / Discord may hide buttons on your own profile. Check from a second account.

## Z-Aura 0.4.0 · предыдущий релиз / previous release

**Новый движок и профили.** Отдельный runtime **zapret2 / winws2** включает 24 профиля
Flowseal 2.0.0 и работает рядом с сохранёнными 22 стратегиями `winws`; наборы ресурсов
и конфигурации движков разделены.

**Интерфейс и доступность.** Добавлены 12 тем и 16 независимых цветовых акцентов,
компактная панель управления с подтабами и FAQ. Подтабы сохраняются при перерисовке;
есть режимы уменьшения движения и прозрачности, а также высокий контраст. Обновлены трей
и интерактивный мини-оверлей.

**Диагностика Windows.** Проверяются BFE, TCP timestamps и конфликты служб/драйверов.
Предлагаемые системные изменения выполняются только после согласия; предусмотрены
журналирование действий и ограниченный откат.

**Движки и Telegram Proxy.** `winws`, GoodbyeDPI, ByeDPI и sing-box остаются отдельными
вариантами запуска. Telegram Proxy (tg-ws-proxy) управляется независимо от основного
движка, в изолированном runtime.

**Игровые ограничения.** Приложение не модифицирует PUBG/BattlEye. При обнаружении игры
блокируется несовместимый режим WinDivert; отдельно доступен ByeDPI SOCKS5. Реальная
совместимость с игрой не проверялась.

**Discord Rich Presence всегда включена** и может показывать профиль, состояние и
счётчики; пользовательского переключателя нет. Скорость адаптеров — общий трафик
сетевых интерфейсов, а не отдельного приложения или сайта.

**Hot-fix 0.4.0:** подпись кнопки Telegram не переносится на вторую строку; в меню трея
показывается встроенный PNG-логотип; кнопки, переключатели и индикаторы сразу применяют
выбранный цветовой акцент. Подробнее — в [заметке hot-fix](docs/UPDATE-0.4.0-HOTFIX.md).

**English:** 0.4.0 adds a separate Flowseal 2.0.0 zapret2/winws2 runtime with 24 profiles,
while retaining 22 legacy `winws` strategies and keeping engine resources separate. The UI
adds 12 themes, 16 independent accents, a compact control center with persistent subtabs,
FAQ, accessibility modes, and updated tray/interactive mini-overlay. Windows readiness
checks cover BFE, TCP timestamps, and service/driver conflicts; suggested changes require
consent and include logging and bounded rollback. GoodbyeDPI, ByeDPI, sing-box, and the
isolated Telegram Proxy remain independently managed. PUBG/BattlEye is not modified;
detected games block incompatible WinDivert mode, with a separate ByeDPI SOCKS5 option
(real-game compatibility is untested). Discord Rich Presence is always on, with no app
toggle; adapter rates are interface-wide. The hot-fix also polishes the Telegram button,
tray logo, and live accent updates.

**Проверки 0.4.0:** 82 Node-теста, 2 287 self-test assertions и 334 GUI smoke-проверки;
158 скриншотов, записей FAILED нет. Это проверки с локальными фикстурами, не live-приёмка.
Работа на чистой Windows, elevated WinDivert/TUN и служба, реальные Discord/Telegram,
видео/voice, PUBG/BattlEye и доступность у конкретного провайдера требуют отдельных испытаний.

**Статус:** EXE и SHA-256 доступны в [GitHub Release v0.4.1](https://github.com/dopebeanie/Z-Aura/releases/tag/v0.4.1). Этот репозиторий содержит публичные материалы,
но не исходный код приложения. Telegram-пост подготовлен, публикация в канале не выполнялась.
Z-Aura — не VPN: не скрывает IP и не гарантирует анонимность или доступность сайтов.

**English:** the GitHub Release is public; this repository contains release materials, not
application source code. The Telegram announcement is a draft and has not been posted.
Clean-machine and live-network acceptance remain separate from the local fixture tests.

## Новое в Z-Aura 0.3.2 · история / Previous update

- **Проверка обновлений:** старый официальный тег `Z-Aura` с однозначной строкой `Version: x.y.z`, а также числовые/брендированные стабильные теги. EXE, SHA-256, лимиты и подтверждение установки по-прежнему обязательны.
- **Кликабельный мини-оверлей:** независимые кнопки Zapret и Telegram Proxy используют существующие start/stop-контроллеры. Занятый Zapret не блокирует управление Proxy.
- **Возврат из Discord:** восстановление того же окна из трея/свёрнутого состояния и запрос переднего плана Windows, включая открытый диалог. Не запускает второй экземпляр.
- **Статусы:** текст и точки `ZAPRET`, `MTPROTO` и локального слушателя выровнены без абзацных отступов.
- **Сайты RU/ENG + темы:** главная, локальная страница возврата и все юридические страницы. Тема публичных страниц сохраняется локально; callback работает без JavaScript.
- **Сохранённый вход Discord:** access/refresh-токены и профиль защищены Windows DPAPI CurrentUser; восстановление после перезапуска, обновление токена и удаление при выходе. Ошибка сети не удаляет сеанс.

**English:** legacy release compatibility without weakening update checks; independent clickable overlay actions;
existing-window foreground restoration; aligned status dots/text; RU/ENG + dark/light websites;
Windows-user-protected remembered Discord sessions with refresh and explicit sign-out deletion.

### Сохранено из 0.3.1 / Retained features

**Update · обновления приложения, Donate и исправления Discord Return / фокуса.**

- **Обновления Z-Aura:** проверка стабильных GitHub Releases при входе и раз в 6 часов, ручная проверка, добровольная автозагрузка, SHA-256 и подтверждение установки с перезапуском. Обновляется приложение, **не runtime Flowseal**.
- **Donate:** добровольная поддержка через карточку в приложении, README и на сайте. Все функции остаются бесплатными.
- **Название кнопки:** «Пожертвования» в RU и «Donate» в ENG — без смешанной подписи.
- **Discord Return:** исправлена политика чистой страницы, из-за которой браузер мог отправлять `Origin: null` и отклонять корректную кнопку возврата. Проверки Origin и отдельного nonce сохранены.
- **Обводка без залипания:** наведение и клавиатурный фокус различаются; фиолетовый контур сохраняется, но не остаётся после мышиного клика. Текстовые поля сохраняют индикатор ввода.
- **Визуальные детали:** спокойный орбитальный мотив, блики стеклянных кромок, анимированный маркер навигации, карточки обновлений и поддержки. Режим уменьшения движения завершает анимации сразу.
- **Чище меню:** убраны подписи `FLOWSEAL 1.10.4` и «Локально. Без телеметрии.» из левой панели; upstream и условия сети по-прежнему раскрыты в документации.

- **RU / ENG:** язык сохраняется; первый запуск на русском. Пропускаемое обучение и встроенная инструкция.
- **Работа в фоне:** восстановление окна из трея; добровольный мини-оверлей с перетаскиванием и привязкой к краям экрана.
- **Discord внизу меню:** кнопка входа над Telegram-каналом, круглый аватар, имя и `@username` после авторизации. Длинные имена сокращаются, а не переводятся.
- **Страница возврата:** после ответа Discord — локальная страница в стиле Z-Aura и кнопка **«Вернуться в приложение»**. Она восстанавливает уже запущенное окно, без нового процесса или регистрации протокола Windows.
- **Аккуратная компоновка:** исправлены обрезанные края кнопок меню, подпись под таблицей журнала и размеры вкладок «Общие» / «Внешний вид». Навигация прокручивается отдельно от нижних кнопок.
- **YouTube Focus:** обратимая экспериментальная копия профиля с узкими YouTube/CDN-блоками. Исходные 22 стратегии и runtime Flowseal 1.10.4 не заменяются.
- **Остановка zapret:** отдельный помощник проверяет PID, время создания процесса и отсутствие посторонних участников консоли. Telegram Proxy управляется независимо.

**English:** Z-Aura-only stable version checks, optional automatic downloads, SHA-256 validation,
consented restart/install and a rollback backup; optional donations; corrected browser-return
Origin policy and mouse/keyboard focus outlines; refined glass details and navigation motion.
Also: persistent RU/ENG, skippable tutorial, tray restore and optional mini overlay;
Discord profile in the lower sidebar, an offline local return page with a **Return to the app**
button, and corrected navigation/log/settings layouts. Original 22 strategies remain intact.

> **Текущий релиз / Current release:** [Z-Aura 0.4.1](https://github.com/dopebeanie/Z-Aura/releases/tag/v0.4.1).
> Живой OAuth, реальное видео, elevated driver/service и чистая Windows требуют отдельной
> проверки. `Proxy: On` означает готовый локальный слушатель, не гарантированное подключение к Telegram.

## Пожертвования / Donate

**Поддержите развитие Z-Aura / Support Z-Aura** — добровольно, без платных функций.

| Банк / Bank | Номер карты / Card number |
| :--- | :--- |
| **СберБанк / SberBank** | **`2202 2085 9236 5168`** |

Перевод выполняется только в вашем банковском приложении. Проверьте реквизиты и получателя;
Z-Aura не принимает платежи и не запрашивает CVV, PIN или коды подтверждения.
Donations are optional; all features stay free. Transfer in your banking app and verify
the details and recipient. Z-Aura never asks for your CVV, PIN or verification codes.

## Интерфейс / Interface

| Светлая тема / Light theme | Тёмная тема / Dark theme |
| :---: | :---: |
| ![Z-Aura — обзор в светлой теме](Z-Aura-GitHub/assets/screenshots/overview-light.png) | ![Z-Aura — обзор в тёмной теме](Z-Aura-GitHub/assets/screenshots/overview-dark.png) |
| **Telegram Proxy · светлая тема** | **Telegram Proxy · тёмная тема** |
| ![Telegram Proxy — светлая тема](Z-Aura-GitHub/assets/screenshots/telegram-light.png) | ![Telegram Proxy — тёмная тема](Z-Aura-GitHub/assets/screenshots/telegram-dark.png) |
| **Профили / Profiles** | **Fake-файлы / Fake files** |
| ![Встроенные стратегии и пользовательские профили](Z-Aura-GitHub/assets/screenshots/profiles-light.png) | ![Fake-файлы в тёмной теме](Z-Aura-GitHub/assets/screenshots/fake-dark.png) |
| **English UI** | **Мини-оверлей / Mini overlay** |
| ![Z-Aura — English overview](Z-Aura-GitHub/assets/screenshots/english-overview.png) | ![Мини-оверлей Z-Aura](Z-Aura-GitHub/assets/screenshots/mini-overlay.png) |
| **Журнал · минимальное окно** | **Настройки · минимальное окно** |
| ![Журнал с подписью под таблицей](Z-Aura-GitHub/assets/screenshots/journal-minimum.png) | ![Компактные вкладки настроек](Z-Aura-GitHub/assets/screenshots/settings-minimum.png) |
| **Обновления Z-Aura / Updates · RU** | **Z-Aura updates · ENG** |
| ![Обновления приложения во вкладке О проекте](Z-Aura-GitHub/assets/screenshots/updates-ru.png) | ![Z-Aura update settings in English](Z-Aura-GitHub/assets/screenshots/updates-en.png) |
| **Пожертвования · RU** | **Donate · ENG** |
| ![Добровольная поддержка Z-Aura](Z-Aura-GitHub/assets/screenshots/donate-ru.png) | ![Optional donations in English](Z-Aura-GitHub/assets/screenshots/donate-en.png) |
| **Внешний вид / Appearance** | **Панель управления · RU** |
| ![Настройки внешнего вида Z-Aura 0.4.0](Z-Aura-GitHub/assets/screenshots/appearance-light.png) | ![Панель управления Z-Aura 0.4.0 на русском](Z-Aura-GitHub/assets/screenshots/control-panel-ru.png) |
| **Control Panel · ENG** | **Остановка профиля / Stop action** |
| ![Z-Aura 0.4.0 Control Panel in English](Z-Aura-GitHub/assets/screenshots/control-panel-en.png) | ![Stop profile button in Z-Aura 0.4.0](Z-Aura-GitHub/assets/screenshots/stop-action.png) |

<sub>Скриншоты сняты с production EXE 0.4.0 в изолированном GUI smoke. Данные и состояния тестовые;
они не подтверждают живое подключение к Discord, Telegram или обход DPI.</sub>

<a id="ru"></a>
## Русский

**Z-Aura** — независимый Windows-интерфейс для управления zapret на базе
[Flowseal/zapret-discord-youtube 1.10.4](https://github.com/Flowseal/zapret-discord-youtube).
Выбирайте стратегии, редактируйте списки и создавайте профили без ручного запуска bat-файлов.

### Возможности

| Раздел | Что доступно |
| :--- | :--- |
| Профили | 22 стратегии winws + 24 zapret2/winws2; движки маршрутизируются отдельно; копирование, редактирование, импорт/экспорт JSON и привязка ресурсов к блокам. |
| Списки и fake-файлы | Домены, IP и исключения; поиск, проверка, импорт/экспорт и удаление дублей; библиотека payload-файлов с SHA-256. |
| Игры | Игровые фильтры и отдельный ByeDPI SOCKS5-режим; блокировка несовместимого перехвата при обнаружении PUBG/BattlEye. Реальная игра не тестировалась. |
| Диагностика | Состояние BFE/TCP timestamps и конфликтов; HTTPS-проверки по запросу — не тест QUIC или скорости видео. Подготовка Windows требует согласия. |
| Помощь с подключением | DNS/TLS → предпросмотр hosts → добровольное применение с копией и откатом только блока Z-Aura. |
| Telegram Proxy | Независимые ON/OFF, перезапуск, конфиг, порт, uptime и журнал; MTProto → WebSocket на базе Flowseal. |
| Discord Presence | Always-on: профиль, движок, состояния, доступные счётчики и не более двух кнопок. Пользовательского переключателя Presence нет; сведения могут отображаться другим пользователям Discord. |
| Discord-профиль | Добровольный browser OAuth с PKCE и `identify`; аватар и имя в нижнем меню, локальная страница возврата. |
| Интерфейс | RU/ENG, 12 тем, 16 акцентов, подтабы, FAQ, Ctrl+K, инструкция, обучение, трей и мини-оверлей; уменьшение движения/прозрачности и высокий контраст. |
| Служба Windows | Управление отдельной постоянной копией; служба может продолжать работу без GUI. |
| Обновления Z-Aura | Стабильные GitHub Releases, автопроверка, добровольная загрузка, SHA-256, установка с подтверждением и резервным EXE. |

### Обновления приложения

С 0.3.3 можно перейти сразу на 0.4.1. Опубликованная 0.4.0 отклоняет собственный EXE перед установкой. Для неё воспользуйтесь [инструкцией по ручной замене](docs/UPDATE-0.4.1.md).

Откройте **Настройки → О проекте → Обновления Z-Aura**. Автопроверка включена по умолчанию
и отключается здесь же; автозагрузка включается отдельно. GitHub получает обычные данные
соединения (включая IP) и версию приложения в User-Agent — не профиль Discord, настройки или журналы.
При отсутствии сети работа приложения не блокируется. Релиз без SHA-256 не устанавливается автоматически.

**Установить и перезапустить** сначала запрашивает согласие: GUI-zapret и Proxy останавливаются
штатно, а установленная служба остаётся независимой. Настройки, `portable.flag`, `data`, профили,
списки и установленный runtime службы не заменяются. Резервный EXE и результат операции остаются
в соседней папке `.zaura-update-<GUID>`; при отказе запуска выполняется откат замены.
SHA-256 из GitHub проверяет целостность, но не заменяет подпись издателя или доверие к репозиторию.
Стабильные числовые теги, варианты `Z-Aura-vMAJOR.MINOR.PATCH` / `Z-Aura-MAJOR.MINOR.PATCH`,
а также ограниченный старый тег `Z-Aura` с единственной строкой `Version: x.y.z`;
без угадывания версии из произвольного текста, downgrade и prerelease.

### Скачать и начать

1. Откройте [GitHub Release v0.4.1](https://github.com/dopebeanie/Z-Aura/releases/tag/v0.4.1), скачайте `Z-Aura.exe` и проверьте SHA-256 именно скачанного файла.
2. Поместите EXE в папку с разрешённой записью. Установщик и отдельные .NET/Python не нужны — зависимости встроены.
3. Запустите Z-Aura. Production-сборка запрашивает права администратора при запуске: они нужны для движка/службы.
4. Выберите стратегию и нажмите **«Запустить профиль»**. Если доступа нет, попробуйте другой ALT и посмотрите журнал.
5. Для Telegram отдельно включите **Telegram Proxy** и нажмите **«Подключить Telegram»**. Изменения его конфигурации применяются после перезапуска прокси.

Закрытие в трей не равно завершению приложения. Остановка zapret не выключает Telegram Proxy;
для полного выхода используйте команду выхода из приложения. Установленная служба имеет отдельный жизненный цикл.
Не отключайте антивирус, Secure Boot или проверку подписи драйверов ради запуска.

### Вход через Discord

- **Вход доступен обычным пользователям, не только автору Z-Aura.** Каждый подтверждает доступ к своему публичному профилю в браузере; доступа к Developer Portal ему не нужно.
- Кнопка находится внизу левой панели, **над Telegram-каналом**. После входа здесь показываются аватар, имя и `@username`; нажатие открывает выход из профиля.
- Z-Aura запрашивает только **`identify`**, без email, серверов, друзей и сообщений. Пароль, bot token и Client Secret в приложение не вводятся.
- После ответа Discord локальная страница предлагает вернуться в Z-Aura. Кнопка доступна 10 минут; восстанавливает то же окно и запрашивает передний план Windows. Если Windows запретила фокус, используйте значок в трее. Результат входа показывается в приложении, не объявляется страницей автоматически.
- `127.0.0.1` ведёт на компьютер самого пользователя. Страница, логотип и шрифт встроены в EXE; хостинг, аналитика и внешние ресурсы страницы не нужны.
- Access/refresh-токены, срок действия и профиль сохраняются в `discord-session.bin` с Windows DPAPI CurrentUser, не открытым текстом в настройках. Вход переживает закрытие приложения/ПК; истёкший токен обновляется через Discord. Выход удаляет локальный сеанс до попытки отзыва через сеть. Другой ПК/аккаунт Windows требует нового входа; защита не спасает от вредоносного ПО с правами текущего пользователя. Аватар остаётся только в памяти, загружается без bearer-токена и дискового кэша.

<details>
<summary><strong>Владельцу приложения: Redirect URI и ошибка «некорректный redirect_uri»</strong></summary>

В [Developer Portal](https://discord.com/developers/applications/1573957957576556685/oauth2)
для приложения **1573957957576556685** откройте **OAuth2 → Redirects**, добавьте и сохраните:

```text
http://127.0.0.1:43827/oauth/callback
```

Точный `http`, IP, порт и путь, **без `/` в конце**. Это не поле Interactions Endpoint
и не адрес Terms/Privacy. После сохранения отмените старую попытку и начните вход заново.
Один зарегистрированный URI подходит всем пользователям: listener работает у каждого локально.
S256 PKCE позволяет обмен кода без Client Secret; refresh token сохраняется защищённо и обновляется,
если Discord выдаёт его и разрешает обновление публичному клиенту. Живой lifecycle требует проверки.
Public Bot не относится к этому входу. Живой вход вторым аккаунтом ещё не проверен.

</details>

### Данные, Presence и ограничения

- По умолчанию данные находятся в **`%APPDATA%\Z-Aura`**. Для хранения рядом с EXE создайте пустой **`portable.flag` до запуска** — приложение использует соседнюю папку `data`. Смена режима не переносит данные автоматически.
- Перед обновлением закройте GUI и сохраните прежние `portable.flag` / `data`. Не удаляйте пользовательские данные вместе со старым EXE. Служба использует `%ProgramData%\Z-Aura\Service`.
- **Presence всегда работает, пока запущена Z-Aura, независимо от входа.** Для отображения нужен desktop-клиент Discord; видимость регулируется его настройками активности. Имя профиля ALT может быть опубликовано — не включайте в него личные сведения.
- Presence может показывать запуски движка/Proxy, HTTPS-проверки, скорость активных адаптеров и локальные достижения. Эти поля включены постоянно; отдельного переключателя нет. Rates являются суммой счётчиков интерфейсов и могут учитывать сторонние приложения или VPN.
- Нет автоматической отправки журналов/профилей разработчику. Это не означает отсутствие сети: Presence обращается к Discord IPC, OAuth/CDN — к Discord, прокси — к Telegram/выбранным relay, диагностика — к проверяемым сайтам.
- Автопроверка версии обращается к GitHub; загрузка EXE — к GitHub Releases и его серверу release-assets. Эти настройки не обновляют сторонний Flowseal отдельно.
- Secret Telegram Proxy хранится в локальных настройках, скрывается в логах и не попадает в Presence. CF-relay применяется по конфигурации пользователя; обновление списка доменов с GitHub отключено.
- YouTube Focus экспериментален, не переключает уже работающий движок автоматически и не гарантирует доступность видео. Hosts-мастер не обязателен, не обходит защиту Windows; его резервные копии могут содержать частные адреса.
- SHA-256 проверяет целостность, **не является цифровой подписью**. Подпись издателя, требования распространения сторонних компонентов и live/system acceptance требуют отдельной проверки перед общедоступным выпуском.

<a id="en"></a>
## English

**Z-Aura 0.4.1** is a native Windows interface to
Flowseal's legacy zapret runtime and separate zapret2/winws2 runtime. It retains 22
legacy strategies and adds 24 zapret2 strategies, 12 themes and 16 accent colors.
Windows readiness diagnostics, FAQ and compact subtabs are included.

PUBG/BattlEye is not live-tested. The app does not modify anti-cheat; a detected game
blocks an incompatible WinDivert interception mode and offers a separate ByeDPI
SOCKS5 mode. Discord Rich Presence is always enabled without an app toggle. Session
counters and adapter totals can be displayed; adapter rates are not per-app/site traffic.
The GitHub Release is public. The public repository contains release materials, not application
source code; the Telegram announcement is prepared but has not been posted.

### Getting started

1. Download `Z-Aura.exe` from [GitHub Release v0.4.1](https://github.com/dopebeanie/Z-Aura/releases/tag/v0.4.1) and verify its exact SHA-256. For 0.4.0, follow the [one-time replacement steps](docs/UPDATE-0.4.1.md).
2. Put the EXE in a writable folder. No installer, separately installed .NET/Python, WebView2 or NSSM is required.
3. Launch it and accept the production build's administrator prompt if you trust the source.
4. Select a strategy and click **Start profile**; try another ALT and check logs if needed.
5. Enable **Telegram Proxy** separately and use **Connect Telegram**. Configuration edits require a proxy restart.

Choose ENG in Welcome or Settings. The language is saved; first launch defaults to Russian.
Tray operation, a skippable tutorial, an optional draggable/snapping overlay and accessibility
modes are available. Stopping zapret does not stop Telegram Proxy; installed services have
their own lifecycle. Never disable Windows security protections to run the app.

### Discord sign-in and return

Ordinary users can authorize their own account using browser OAuth/S256 PKCE and `identify`
only; there is no owner allowlist and no password/Client Secret in the EXE. The app owner must
register **`http://127.0.0.1:43827/oauth/callback`** once in Developer Portal. Users need only
a running local Z-Aura and access to Discord, not Developer Portal permissions.

The sign-in button sits above the Telegram channel in the lower sidebar. After authorization
it shows a round avatar, display name and `@username`. The bundled RU/ENG return page offers
**Return to the app**, restoring the existing GUI without a new process or Windows URL protocol.
The button lasts 10 minutes; use the tray icon if Windows denies foreground focus or the listener has expired.
Sign-in success/failure stays in the GUI. Live OAuth with another account remains unverified.

Tokens, expiry and profile are saved in `discord-session.bin` using Windows DPAPI CurrentUser.
Sign-in is remembered across restart; refresh rotates credentials and offline errors retain the grant.
Sign-out deletes local credentials before attempting online revocation. Another Windows account/PC
requires new sign-in; malware with your user permissions is outside this protection.
CDN avatars remain memory-only, with no bearer header or disk cache. Account identity is not sent to Rich Presence.
The local page has no scripts, analytics, external assets or hosting requirement.

### Storage and privacy

**Settings → About → Z-Aura updates** provides version checks and optional automatic downloads.
Checks are enabled by default and can be disabled; downloading is a separate opt-in. Only stable
Z-Aura releases are accepted, with a GitHub SHA-256, bounded EXE size and verified version metadata.
GitHub receives normal connection metadata/IP and the application version, never your Discord
profile or local configuration. Installation requires restart consent, retains a previous EXE
and rolls back the swap if launching fails. GUI-owned zapret/Proxy stop normally; the installed
service and user data stay untouched. This does not independently update Flowseal.

Default storage: `%APPDATA%\Z-Aura`. An empty adjacent `portable.flag` selects `./data`;
switching modes does not migrate data. Preserve your settings/data when replacing an EXE.
The service uses a persistent copy under `%ProgramData%\Z-Aura\Service`.

Profiles/logs are not automatically uploaded to the developer, but Discord, proxy and
user-triggered diagnostic operations still make their required connections. Avoid sensitive
ALT profile names in Presence; redact secrets/private addresses from logs and hosts backups.
YouTube Focus and hosts samples are experimental, not universal connectivity fixes.
Publisher signing, redistribution/source obligations and clean-Windows/live driver/service
acceptance still need review.

## Материалы релиза / Release materials

Этот публичный репозиторий содержит README, сайт, скриншоты, уведомления и release-документацию;
исходный код приложения здесь намеренно не размещён. Исполняемый файл распространяется отдельно
как asset GitHub Release, а не коммитится в Git.

- [Скачать Z-Aura.exe · v0.4.1](https://github.com/dopebeanie/Z-Aura/releases/download/v0.4.1/Z-Aura.exe)
- [GitHub Release v0.4.1 и SHA-256](https://github.com/dopebeanie/Z-Aura/releases/tag/v0.4.1)
- [Настройки / Settings](docs/SETTINGS.md)
- [Release notes · 0.4.1](docs/UPDATE-0.4.1.md)
- [Черновик Telegram-поста](docs/TELEGRAM-POST-0.4.1.txt)
- [Содержимое репозитория](REPOSITORY-CONTENTS.md)

## Авторы и лицензии / Credits and licensing

**@dopebeanie / TC Studio** · [Telegram](https://t.me/zaurafork) ·
[Issues](https://github.com/dopebeanie/Z-Aura/issues) · [z-aura@internet.ru](mailto:z-aura@internet.ru)

Independent project; not an official Discord, Flowseal or zapret product.
Original Z-Aura code is [MIT](LICENSE); this does not relicense bundled third-party components.
Keep their licenses/notices and comply with applicable corresponding-source obligations:
[NOTICE.md](NOTICE.md).

[Flowseal zapret](https://github.com/Flowseal/zapret-discord-youtube) ·
[Flowseal tg-ws-proxy](https://github.com/Flowseal/tg-ws-proxy) ·
[bol-van/zapret](https://github.com/bol-van/zapret) ·
[WinDivert](https://reqrypt.org/windivert.html) · [Inter](https://rsms.me/inter/)

The existing public [Terms](https://dopebeanie.github.io/z-aura-confidentiality-policy/terms.html)
and [Privacy](https://dopebeanie.github.io/z-aura-confidentiality-policy/privacy.html) pages
describe an earlier revision and have not been redeployed for 0.4.1. See [NOTICE.md](NOTICE.md)
for third-party components, notices and applicable redistribution/source obligations.
