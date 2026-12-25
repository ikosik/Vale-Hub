<p align="center"><img src="vale.svg" width="100%" alt="Vale Hub — Parties, voice and mini-games"></p>

<p align="center"><strong>Warcraft III Classic · TFT 1.26a &nbsp; / &nbsp; Vale Hub 3.06</strong></p>
<p align="center">Собери друзей, выбери карту и общайся в голосовом чате прямо в игре.</p>

<p align="center">
  <a href="https://github.com/ikosik/Vale-Hub/releases/latest/download/ValeSetup.exe"><img src="download.svg" width="460" alt="Скачать ValeSetup.exe для Windows x64"></a>
</p>

<p align="center">
  <a href="https://github.com/ikosik/Vale-Hub/releases/latest/download/ValeSetup.exe"><strong>ValeSetup.exe</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/ikosik/Vale-Hub/releases/latest">Release notes &amp; SHA-256</a> &nbsp; · &nbsp;
  <a href="#quick-start">English guide</a>
</p>

> **Понадобится своя Warcraft III TFT 1.26a (6401).** Установщик создаёт отдельную копию игры. Оригинал и твои сохранения остаются на месте.

## Как начать игру

1. **Скачай** `ValeSetup.exe` большой кнопкой выше. Закрой Warcraft и запусти установщик.
2. **Выбери язык** и нажми **«Установить и играть»**. Если игра не найдена, укажи исходный `war3.exe`. При следующем запуске используй ярлык **Vale Hub 3.06**.
3. **Собери пати.** Подключитесь с друзьями к одной доверенной сети [Tailscale](https://tailscale.com/download/windows). Запустите одинаковую версию Vale Hub и откройте вкладку **«Пати»**.

## Что внутри

| Раздел | Возможности |
| --- | --- |
| **Друзья и пати** | Приглашения, готовность игроков, выбор хоста по качеству связи и производительности. Лидер может назначить хоста вручную. |
| **Мини-игры** | Поиск по названию, избранное, очередь карт, голосование, вето и случайный выбор. |
| **Голос** | Разговор по кнопке или активация голосом. Громкость каждого игрока настраивается отдельно. |
| **Команды** | Перемешивание составов и ручной подсчёт очков за вечер. Слоты меняются в лобби игры. |
| **Управление** | Масштаб камеры колесом, раскладки клавиш, оконный режим, полный экран и окно без рамки. |
| **Производительность** | Счётчик FPS, время кадра, пинг и потери пакетов. Можно уменьшить число эффектов в больших боях. |

### Что изменилось в 3.06

- **Пять языков.** Глобус в правом верхнем углу переключает интерфейс Vale Hub без перезапуска. Выбор сохраняется. Язык самой Warcraft и карт не меняется.
- **Установка одним файлом.** Автопоиск игры, отдельная копия и ярлык на рабочем столе.

### Исправления в этой сборке

- В режиме без рамки курсор остаётся на игровом мониторе. При переключении на другое окно ограничение снимается.
- При первом открытии панель движется вместе с основным меню. Кеш первого кадра ускоряет повторный запуск.
- Звуки меню стали тише. Их громкость можно изменить в разделе «Управление».

### Горячие клавиши

| Клавиша | Действие |
| --- | --- |
| <kbd>Ctrl</kbd> + <kbd>F8</kbd> | Открыть или закрыть Vale Hub |
| <kbd>F8</kbd> | Удерживать для разговора после включения голоса |
| <kbd>Ctrl</kbd> + <kbd>Home</kbd> | Вернуть исходное расстояние камеры |
| <kbd>Ctrl</kbd> + <kbd>F11</kbd> | Вернуться в оконный режим |

## Quick start

**English · Русский · Українська · Қазақша · Español**

[Download ValeSetup.exe](https://github.com/ikosik/Vale-Hub/releases/latest/download/ValeSetup.exe), close Warcraft and select **Install and play**. If prompted, pick your original `war3.exe`. Use the desktop shortcut for future sessions. Join the same trusted Tailscale network as your friends, open **Party** and use **Ctrl+F8** to access the hub in-game.

<details>
<summary><b>Requirements, installation folder and removal</b></summary>

- Windows x64, .NET Framework 4.8, Windows Script Host and space for a second game folder.
- Your own legally installed Warcraft III TFT 1.26a, build 6401. Use only where your license permits local modifications.
- Install Tailscale separately for private network play. Use trusted devices. Avoid competitive matchmaking and anti-cheat services.
- The mod uses a separate copy in `%LOCALAPPDATA%\ValeHubMini`. Saves and replays are not imported. Back up your progress from this copy before removing the folder and shortcut.
- FPSUnlocker and the legacy graphics pack are excluded. The detached signature is separate from Windows publisher verification.

</details>

---

**Binary distribution only.** GitHub’s source archives contain this page, artwork and notices. No game files or application source code are included. [Usage terms](LICENSE.txt) · [Third-party notices](NOTICES.md) · [Verification key](release-public.xml)

Unofficial community mod. Not affiliated with or endorsed by Blizzard Entertainment or Tailscale.
