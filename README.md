<p align="center"><img src="docs/screenshots/banner.png" width="100%" alt="Rivals Tracker by Ozzz · Marvel Rivals · Windows x64"></p>

<p align="center"><b>See both teams and their most-played heroes as soon as the lineup goes live.</b><br>Compare the current ranked season with the last ten games right from the match board.</p>

<p align="center"><a href="https://github.com/ozzz161/Rivals-Tracker/releases/download/v0.3.2/RivalsTracker-0.3.2.exe"><img src="docs/screenshots/download-en.png" width="340" alt="Download Rivals Tracker 0.3.2 for Windows"></a></p>

<p align="center"><strong>English</strong>　·　<a href="README.ru.md">Русский</a>　·　<a href="https://github.com/ozzz161/Rivals-Tracker/releases/latest">Release notes</a>　·　<a href="https://github.com/ozzz161/Rivals-Tracker/issues">Report an issue</a></p>

![Season view with six allies, six opponents and three heroes per player](docs/screenshots/01-overview.png)

<p align="center"><sub>Demo players and match records · Russian interface · English and Russian installer</sub></p>

## Read the board

Look at **NightShift** on the first enemy card. Psylocke leads with **74/174** ranked games. Switch the period to see which heroes they’ve played most recently.

| View | What the numbers mean |
| --- | --- |
| **Рейтинг · текущий сезон** | Games on a hero out of all ranked games in the current season. Play time breaks ties. Hover for the percentage and data source. |
| **Последние 10 игр** | Hero appearances in up to ten available Live results. These can include other modes. |

An asterisk next to the win rate marks a partial hero breakdown. If the providers disagree on the ranked total, the tracker rejects the mismatched result. A hidden name without a public profile link has no season lookup.

<details>
<summary><b>Compare the same lineup over the last ten games</b></summary>

![Recent view for the same demo players](docs/screenshots/04-recent.png)

</details>

## Get started

1. Download [RivalsTracker-0.3.2.exe](https://github.com/ozzz161/Rivals-Tracker/releases/download/v0.3.2/RivalsTracker-0.3.2.exe) and run it. Choose English or Russian during setup.
2. Open **Ввести UID**, enter the numeric UID from your Marvel Rivals profile and press **Сохранить**. No account password or API key is required.
3. Start the game. The tracker waits for the lineup in Rivals Vision. For manual tracking, click **Запустить**. If the site needs your input, open **Сайт** and close the site window when finished.

<p align="center">
  <a href="docs/screenshots/02-empty-roster.png"><img src="docs/screenshots/02-empty-roster.png" width="61%" alt="First run and manual UID entry"></a>
  <a href="docs/screenshots/03-settings.png"><img src="docs/screenshots/03-settings.png" width="36%" alt="Settings including automatic updates"></a>
</p>

| Control | Action |
| --- | --- |
| <kbd>Alt</kbd> + <kbd>R</kbd> | Minimize or restore the tracker. Use borderless mode for always-on-top. |
| <kbd>F8</kbd> | Request a refresh, subject to the site's cooldown. |
| **Настройки** | Change UID, opacity, automatic tracking and startup updates. |

## Updates

**Install 0.3.2 once, including if you have 0.3.1.** On startup the tracker checks for a newer stable release, verifies the signed update manifest and the installer’s SHA-256, installs it and reopens automatically. Your settings stay on this PC. Closing the tracker does not trigger an update.

If GitHub is unreachable, the current version continues to work. Use **Проверить обновления** at the bottom right to retry. Automatic updates can be disabled in **Настройки**.

<details>
<summary><b>Requirements, privacy and downloads</b></summary>

- Windows 10 version 1809 or later or Windows 11, x64, internet access and [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). Python is bundled.
- The [Windows installer](https://github.com/ozzz161/Rivals-Tracker/releases/latest) has no Authenticode signature. [Verify its SHA-256](https://github.com/ozzz161/Rivals-Tracker/releases/download/v0.3.2/SHA256SUMS.txt) if needed. GitHub’s “Source code” archives contain the public guides and artwork.
- Your manually entered UID opens [Rivals Vision](https://rivalsvision.com/). [RivalsMeta](https://rivalsmeta.com/) can supply fallback statistics for public profiles. Data availability and freshness depend on the sites.
- Settings and WebView2 site data stay under `%LOCALAPPDATA%\OzzzRivalsTracker`. Keep that folder private. Live tracking uses no screen capture or game memory access.

</details>

---

<sub>Rivals Tracker by Ozzz is an independent companion for Marvel Rivals. It is not affiliated with Marvel, NetEase or the statistics providers.</sub>
