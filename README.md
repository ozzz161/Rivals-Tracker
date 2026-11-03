<p align="center"><img src="docs/screenshots/app-icon.png" width="112" alt="Rivals Tracker icon"></p>

<h1 align="center">Rivals Tracker</h1>
<p align="center">Know the lineup. See the stats. Prepare your picks.</p>
<p align="center">A Windows companion for Marvel Rivals by Ozzz.</p>

<p align="center"><a href="https://github.com/ozzz161/Rivals-Tracker/releases/latest"><strong>Download for Windows · v0.2.3</strong></a> · <a href="README.ru.md">Русский</a> · <a href="#how-to-use">How to use</a> · <a href="https://github.com/ozzz161/Rivals-Tracker/issues">Report an issue</a></p>

![Rivals Tracker player cards — fictional demo data](docs/screenshots/01-overview.png)

Rivals Tracker reads opponent names from the match loading screen and puts six player cards in one window. Check available current-season ranks, win rates, match counts and most-played heroes without looking up every name by hand.

**Documentation: English / [Русский](README.ru.md). Application UI: Russian. Installer: English and Russian.** Screenshots use fictional demo players, not live match statistics.

## Download and install

1. Open [the latest release](https://github.com/ozzz161/Rivals-Tracker/releases/latest).
2. Download **`RivalsTracker-0.2.3.exe`** from **Assets**. The automatically generated “Source code” archives contain only this page's documentation and images, not the application.
3. Run the installer, choose the installation folder and finish setup.
4. Launch **Rivals Tracker** from the Start menu or the optional desktop shortcut.

Requires **Windows 10 version 1809 or later / Windows 11, x64**. Installed files: approximately **2.97 GB** (2.77 GiB). Python, OCR with English/Russian models and the browser runtime are bundled. No separate Python installation or API key is needed for the default sources. The application and installer are unsigned.

## What it does

- **Six opponent cards:** available rank, matches, win rate and top three heroes sorted by games played; hero KDA when supplied by the source.
- **Automatic screen recognition:** built-in loading-screen regions and English/Russian OCR, with **F8** to read again.
- **Manual lookup:** correct a name or paste a player UID into any card.
- **Current-season statistics:** RivalsData first, RivalsTracker as fallback, and optional RivalsIsland with your own key.
- **Clear source labels:** missing, partial, cached and private-profile data are shown explicitly.
- **Match workflow:** loading/waiting sounds, return to waiting after supported result screens, and a request to bring the tracker forward after OCR completes.
- **Conditional masked-name matching:** attempts to identify a masked slot only when the current roster and player levels provide sufficient evidence; ambiguous slots remain unresolved. Private statistics are not unlocked.

## How to use

### First launch

1. Open **`Настройки` (Settings)** and select **`Игровой монитор` (Game monitor)**. Monitor numbering may differ from Windows Settings.
2. Keep **`RivalsData · автоматический резерв`** selected for normal use. The background connection starts automatically; wait for its status before expecting results.
3. Use the standard **PC 16:9 layout**, at least **960 pixels wide**, with Marvel Rivals filling the selected monitor in borderless mode. Ultrawide and arbitrary window positions are not supported.
4. Click **`Сохранить` (Save)**. Automatic tracking normally starts with the app; if you previously stopped it, click **`Запустить авто` (Start auto)**.

![Settings: monitor, capture and statistics sources](docs/screenshots/03-settings.png)

### During a match

1. Keep the game active while the loading screen is visible. The default capture option pauses screen reading while another application has focus.
2. The tracker reads the six opponent nameplates and requests available statistics. It then tries to bring its window forward; Windows may instead flash its taskbar button.
3. Check the cards and their source labels. **F8** or **`Считать ники · F8`** repeats reading while the supported loading screen is visible.
4. To fix OCR, type the exact nickname or UID in a card and click **`Найти` (Find)**. UIDs help with decorative or unsupported characters.
5. After a supported result/party screen, automatic mode waits for the next loading screen. **`Новый матч` (New match)** manually clears the roster and stops scanning; start auto again when ready.

![Empty roster before reading player names](docs/screenshots/02-empty-roster.png)

| Russian control | English meaning | Action |
| --- | --- | --- |
| Настройки | Settings | Select monitor and statistics source |
| Запустить авто / Остановить авто | Start / Stop auto | Toggle automatic screen recognition |
| Считать ники · F8 | Read names · F8 | Read the supported loading screen again |
| Новый матч | New match | Clear all cards and stop scanning |
| Найти | Find | Look up the name or UID in one card |

### Optional RivalsIsland

Free sources work without a key. To enable RivalsIsland, enter **your own** API key in Settings and allow the fallback, or select it directly. **RivalsIsland consumes credits.** The shared ceiling for identifying masked players and fetching their statistics is 200 credits per match; ordinary visible-player lookups are counted separately. No key or credits are provided with the download. The key is stored locally using Windows user-bound protection.

## Troubleshooting and limits

| Symptom | What to check |
| --- | --- |
| No names appear | Correct monitor, active game, borderless 16:9 layout and a supported loading screen. Try F8 while names are visible. |
| Wrong letters in a name | Correct the nickname or use the player's UID, then click Find. English/Russian OCR is bundled; other scripts and decorative names may require manual input. |
| Cards show errors or dashes | Check the connection/source status. A provider may be unavailable, incomplete, outdated or rate-limited; a private profile can legitimately have no public statistics. |
| Capture stops after switching apps | Expected with active-game-only capture enabled. Return focus to Marvel Rivals. |
| Changed game resolution | Stop and restart auto so screen regions are recalculated. |
| Tracker does not take focus | Windows can restrict foreground activation; check its taskbar button. |

The tracker uses screen capture and public/authorized statistics sources. It does not read game memory, inject code or control game input. This is an **independent, unofficial project**, not affiliated with Marvel, NetEase or the statistics providers. External providers determine data coverage, freshness and availability; there is no guarantee that every player or match can be resolved.

Settings, logs and cache are stored in **`%LOCALAPPDATA%\OzzzRivalsTracker`**. Uninstalling preserves these local files. `OZZZ_DATA_DIR` can select a separate data directory.

Found a problem? [Open an issue](https://github.com/ozzz161/Rivals-Tracker/issues) with the app version, Windows version, screen resolution and steps to reproduce. Remove API keys and personal data from attachments.

Made by **[Ozzz](https://github.com/ozzz161)**.
