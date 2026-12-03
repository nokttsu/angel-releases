<p align="center">
  <img src="media/angel-logo.png" alt="" width="96" height="96" />
</p>

<h1 align="center">Angel DPS Meter for AION 2</h1>
<p align="center">Live damage and healing meters, PvP history, and a combat overlay for Windows</p>

<p align="center">
  <a href="https://github.com/nokttsu/angel-releases/releases/latest/download/Angel.exe"><img src="https://img.shields.io/github/v/release/nokttsu/angel-releases?label=Download&amp;style=for-the-badge&amp;color=8b5cf6&amp;logo=windows&amp;logoColor=white" alt="Download Angel" /></a>
  <a href="https://github.com/nokttsu/angel-releases/releases"><img src="https://img.shields.io/github/downloads/nokttsu/angel-releases/total?label=Downloads&amp;style=for-the-badge&amp;color=27272a" alt="Downloads" /></a>
  <a href="https://nokttsu.github.io/angel/"><img src="https://img.shields.io/badge/Website-nokttsu.github.io%2Fangel-27272a?style=for-the-badge" alt="Website" /></a>
</p>

<p align="center"><b>English</b> · <a href="#русский">Русский</a></p>

Angel DPS Meter tracks party damage, healing, and damage per second (DPS) in AION 2. Use the desktop app to review boss fights and skill breakdowns, or keep the overlay open while you play. Angel also includes training-dummy tests, character profiles, event timers, pet and cube tools, and Abyss tracking.

[Download Angel DPS Meter from GitHub Releases](https://github.com/nokttsu/angel-releases/releases/latest) for Windows 10 or 11. Angel comes as a single portable executable.

<p align="center"><img src="media/overlay.webp" alt="The overlay above the game: a boss fight, only your row, and a PvP opponent" width="100%" /></p>

## What it does

- **Meter.** Damage, DPS, healing, HPS, critical hits and party share for players identified in the captured traffic, with second-by-second graphs and skill breakdowns. Ordinary fights and dungeon bosses can be saved. The **Only bosses** filter limits saved history to bosses and DPS tests.
- **Dungeon records.** For dungeon bosses, Angel can show the run time and, when earlier data is available, a comparison with your best clear time.
- **Overlay.** A transparent, always-on-top window that does not take window focus from the game, even when clicked. It can show the whole party or only your row, your PvP opponent, pet farming and notifications.
- **DPS tests.** Training-dummy fights are kept as tests. Timed tests last **30, 60 or 120 seconds**. Results compare your DPS with your best DPS against the same enemy and show DPS marks at 30-second intervals.
- **PvP.** Encounters that end in a death are saved with a kill, assist or death outcome, opponent history, both sides' damage by second and by skill, and key moments. Angel compares the players' combat power and saves the values for the encounter when both profiles are available.
- **Profiles and rankings.** View public gear, skills, combat power and other profile data from the official AION 2 Global / PlayNC website. Rankings are loaded separately from the third-party **shugo.gg** service.
- **Events and bosses.** Schedules for events and world bosses, field-boss respawn timers, and optional notifications for the events you select. Notifications appear in the overlay while it is open.
- **Pets and cubes.** Your pet collection is read when you enter the world, with the monsters and maps where souls can be obtained and optional notifications. The hidden-cube radar shows distance, direction and height difference, and can open automatically.
- **Abyss.** Current-session progress, history and targets for Abyss points, rank points and bound kina.
- **16 languages.** English, Russian, German, French, Spanish, Italian, Portuguese, Polish, Dutch, Czech, Swedish, Turkish, Korean, Japanese, and Simplified and Traditional Chinese.
- **Diagnostics.** Save the last two minutes of captured game packets when something goes wrong, or create a local ZIP report. The report can include the log, settings, saved fights and PvP encounters, other local data, packets, and build and window information. Angel opens it in Explorer but does not send it anywhere; you decide whether and where to share it.

<p align="center"><img src="media/meter.webp" alt="The meter: a boss fight, detected players' damage and DPS, and the party's damage by the second" width="100%" /></p>

## Install

1. Download [**Angel.exe**](https://github.com/nokttsu/angel-releases/releases/latest/download/Angel.exe) from the latest release.
2. Run it. The release build asks Windows for administrator rights so that packet capture can also work through raw sockets when Npcap is unavailable.
3. If Npcap is not installed, Angel offers its built-in Npcap installer. Npcap is recommended: raw sockets are only a fallback, require administrator rights, and cannot capture loopback or IPv6 traffic. Start Angel before logging in to the game.

If Windows SmartScreen stops the file, choose **More info → Run anyway** if you trust this release. The exe does not have an Authenticode code-signing certificate; the separate update signature described below does not remove SmartScreen warnings.

## Updates

Automatic update checks are enabled by default: Angel checks this repository's latest GitHub release at startup, every five minutes, and when its window is shown or focused, no more than once a minute in the latter case. You can turn automatic checks off. A new version is downloaded and installed only after you click the update button.

Before replacing itself, Angel verifies the downloaded exe against the expected SHA-256 hash and an Ed25519 signature using the public key built into Angel. This is Angel's own update-signing mechanism, not Authenticode. Changes are listed on the [releases page](https://github.com/nokttsu/angel-releases/releases) and in Angel after an update.

## How it works and what accesses the network

Angel passively captures network packets and parses AION 2 traffic on your PC. It does not read or write the game's memory, inject code, or send packets to the game.

Some features make external HTTPS requests:

- **GitHub:** update checks and downloads from this repository. If local name tables are unavailable, Angel also downloads skill and NPC names from a pinned revision of `taengu/A2Tools-DPS-Meter`; bundled copies are used as a fallback.
- **Official AION 2 Global / PlayNC website:** public character profiles. Profile lookup and automatic PvP combat power comparisons can send character names and server information.
- **shugo.gg:** third-party rankings. These requests can also include your character's name and server.

Combat history, packet captures and diagnostic reports are stored locally. Angel does not upload packet captures or diagnostic reports itself. Profile and ranking features need internet access, and the external services can change or become unavailable independently of Angel.

A game update can also change the network format and break damage parsing or other packet-based features until Angel is updated.

<p align="center"><img src="media/pvp.webp" alt="PvP: one card per opponent with saved encounters, key moments and damage in both directions" width="100%" /></p>

---

## Русский

Angel — DPS-метр и оверлей для AION 2. В бою он показывает урон и лечение группы, после боя — график и разбивку по скиллам. В приложении также есть тесты на манекене, история PvP, профили персонажей, таймеры событий, инструменты для питомцев и кубов и учёт фарма в Бездне.

[Скачать Angel DPS Meter на GitHub](https://github.com/nokttsu/angel-releases/releases/latest) для Windows 10 или 11. Angel запускается из одного файла.

### Что умеет

- **Метр.** Урон, DPS, лечение, HPS, критические удары и доля в общем уроне для игроков, которых Angel смог определить по перехваченному трафику. Есть посекундные графики и раскладка по умениям. Можно сохранять обычные бои и бои с боссами подземелий. Фильтр **«Только боссы»** оставляет в сохраняемой истории только боссов и тесты DPS.
- **Рекорды подземелий.** Для боссов подземелий Angel может показывать время прохождения и, если есть предыдущие данные, сравнение с вашим лучшим временем.
- **Оверлей.** Прозрачное окно поверх игры, которое не забирает у неё оконный фокус даже при клике. Можно показывать всю группу или только свою строку, PvP-противника, фарм петов и уведомления.
- **Тесты DPS.** Бои с тренировочной куклой сохраняются как тесты. Для тестов на время доступны длительности **30, 60 и 120 секунд**. Результат сравнивает ваш DPS с лучшим DPS на том же противнике и показывает отметки DPS с интервалом 30 секунд.
- **PvP.** В историю попадают встречи с убийством, помощью или смертью. В карточке боя видны ключевые моменты и сравнение боевой мощи. Если доступны оба профиля, Angel сохраняет значения вместе с боем.
- **Профили и рейтинги.** Публичные данные о снаряжении, умениях, боевой мощи и другие сведения загружаются с официального сайта AION 2 Global / PlayNC. Рейтинги отдельно загружаются со стороннего сервиса **shugo.gg**.
- **События и боссы.** Расписание событий и мировых боссов, таймеры возрождения полевых боссов и необязательные уведомления только для выбранных событий. Уведомления появляются в открытом оверлее.
- **Петы и кубы.** Коллекция петов считывается при входе в мир; для душ показываются монстры и карты, где их можно получить, а также доступны необязательные уведомления. Радар скрытых кубов показывает расстояние, направление и перепад высоты и может открываться автоматически.
- **Бездна.** Прогресс за текущую сессию, история и цели для очков Бездны, рейтинговых очков и связанной кины.
- **16 языков.** Английский, русский, немецкий, французский, испанский, итальянский, португальский, польский, нидерландский, чешский, шведский, турецкий, корейский, японский, упрощённый и традиционный китайский.
- **Диагностика.** При проблеме можно сохранить последние две минуты перехваченных игровых пакетов или создать локальный ZIP-отчёт. В него могут входить журнал, настройки, сохранённые бои и PvP-встречи, другие локальные данные, пакеты и сведения о сборке и окне. Angel открывает отчёт в Проводнике, но никуда его не отправляет: вы сами решаете, делиться им и с кем.

### Установка

1. Скачайте [**Angel.exe**](https://github.com/nokttsu/angel-releases/releases/latest/download/Angel.exe) из последнего релиза.
2. Запустите его. Релизная сборка запрашивает у Windows права администратора, чтобы захват пакетов мог работать через raw sockets, даже если Npcap недоступен.
3. Если Npcap не установлен, Angel предложит встроенный установщик Npcap. Npcap рекомендуется: raw sockets — это резервный вариант, которому нужны права администратора и который не видит loopback- и IPv6-трафик. Запускайте Angel до входа в игру.

Если Windows SmartScreen остановит запуск и вы доверяете этому релизу, нажмите **«Подробнее» → «Выполнить в любом случае»**. У exe нет сертификата подписи кода Authenticode; отдельная подпись обновлений, описанная ниже, не убирает предупреждения SmartScreen.

### Обновления

Автоматическая проверка обновлений включена по умолчанию: Angel проверяет последний релиз этого репозитория на GitHub при запуске, каждые пять минут, а также при показе или получении фокуса окном — в последнем случае не чаще раза в минуту. Автоматическую проверку можно отключить. Новая версия скачивается и устанавливается только после нажатия кнопки обновления.

Перед заменой себя Angel проверяет SHA-256 скачанного exe и подпись Ed25519 с помощью встроенного открытого ключа. Это собственный механизм подписи обновлений Angel, а не Authenticode. Изменения перечислены на [странице релизов](https://github.com/nokttsu/angel-releases/releases) и в самом Angel после обновления.

### Как это работает и что обращается к сети

Angel пассивно перехватывает сетевые пакеты и разбирает трафик AION 2 на вашем компьютере. Он не читает и не изменяет память игры, не внедряет код и не отправляет пакеты в игру.

Для некоторых функций выполняются внешние HTTPS-запросы:

- **GitHub:** проверка и загрузка обновлений из этого репозитория. Если локальные таблицы имён недоступны, Angel также скачивает названия умений и NPC из закреплённой ревизии `taengu/A2Tools-DPS-Meter`; встроенные копии используются как резервный вариант.
- **Официальный сайт AION 2 Global / PlayNC:** публичные профили персонажей. При поиске профиля и автоматическом сравнении БМ в PvP могут передаваться имена персонажей и сведения об их серверах.
- **shugo.gg:** сторонние рейтинги. Эти запросы также могут содержать имя и сервер вашего персонажа.

История боёв, захваты пакетов и диагностические отчёты хранятся локально. Angel сам не загружает захваты пакетов и диагностические отчёты на внешние серверы. Для профилей и рейтингов нужен интернет; внешние сервисы могут измениться или стать недоступными независимо от Angel.

Обновление игры также может изменить сетевой формат и нарушить разбор урона или другие функции, зависящие от пакетов, пока Angel не будет обновлён.
