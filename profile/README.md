<div align="center">
  <img src="https://raw.githubusercontent.com/YoMitsuApp/.github/main/assets/yomitsu-logo.png" width="116" height="116" alt="YoMiTsuApp Logo" />
  <h1>YoMiTsuApp (ヨミツ)</h1>
  <h3><em>READ • WATCH • TRACK • DISCUSS • REPORT — PURE KOTLIN</em></h3>
  <p>Founded by <b>Amit Kushwaha</b> — Privacy-first native Kotlin reading, streaming, tracking &amp; community ecosystem.</p>
  <p>
    <a href="https://github.com/YoMitsuApp/YoMiTsu/releases/download/v5.0.6/YoMiTsu-android-v5.0.6.apk"><img src="https://img.shields.io/badge/Download-YoMiTsu--android--v5.0.6.apk-8B5CF6?style=for-the-badge&logo=android&logoColor=white" alt="Download YoMiTsu-android-v5.0.6.apk" /></a>
    <a href="https://oneshadowak.github.io"><img src="https://img.shields.io/badge/Official%20Website-oneshadowak.github.io-6D28D9?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Official Website" /></a>
    <a href="https://github.com/YoMitsuApp/YoMiTsu"><img src="https://img.shields.io/badge/YoMiTsu%20App%20Repo-Kotlin-7C3AED?style=for-the-badge&logo=kotlin&logoColor=white" alt="YoMiTsu App Repo" /></a>
    <a href="https://github.com/YoMitsuApp/yomitsu-parsers"><img src="https://img.shields.io/badge/YoMiTsu%20Parsers%20Repo-1%2C200%2B-A855F7?style=for-the-badge&logo=github&logoColor=white" alt="YoMiTsu Parsers Repo" /></a>
    <a href="https://github.com/YoMitsuApp/yomitsu-parsers/issues/new"><img src="https://img.shields.io/badge/Report%20Broken%20Source-yomitsu--parsers-F5C542?style=for-the-badge&logo=github&logoColor=07060E" alt="Report Broken Source" /></a>
    <a href="https://github.com/YoMitsuApp/YoMiTsu/issues/new"><img src="https://img.shields.io/badge/Report%20App%20Bug-YoMiTsu-EF4444?style=for-the-badge&logo=github&logoColor=white" alt="Report App Bug" /></a>
    <a href="https://github.com/YoMitsuApp/YoMiTsu/releases"><img src="https://img.shields.io/badge/Releases%20%26%20Changelog-v5.0.6-10B981?style=for-the-badge&logo=github&logoColor=white" alt="Releases & Changelog" /></a>
  </p>
</div>

---

## Repository Matrix

| Repository | Purpose | Action |
| :--- | :--- | :--- |
| **`YoMitsuApp/YoMiTsu`** | Native **pure-Kotlin** Android 8-panel platform (`v5.0.6`): Detailed In-App Changelog & Update Card, 10 Cyber-Cat Splash Screens (`6–10s`), Universal In-Place Broken-Source Reporter, Media3 streaming, Matrix chat & 7-service Tracker. | <a href="https://github.com/YoMitsuApp/YoMiTsu"><img src="https://img.shields.io/badge/Open-YoMiTsu-7C3AED?style=for-the-badge&logo=github&logoColor=white" alt="Open YoMiTsu" /></a> |
| **`YoMitsuApp/yomitsu-parsers`** | Unified pure-Kotlin `MediaDomain`-isolated parser engine (Comic, Novel, Anime, Donghua & Drama) with real `<option>` server labels & automated 6h upstream sync. | <a href="https://github.com/YoMitsuApp/yomitsu-parsers"><img src="https://img.shields.io/badge/Open-yomitsu--parsers-A855F7?style=for-the-badge&logo=github&logoColor=white" alt="Open yomitsu-parsers" /></a> |
| **`YoMitsuApp/yomitsu-discussion`** | Community discussion schema & Discord bridge backing live discussions. | <a href="https://github.com/YoMitsuApp/yomitsu-discussion"><img src="https://img.shields.io/badge/Open-yomitsu--discussion-6D28D9?style=for-the-badge&logo=github&logoColor=white" alt="Open yomitsu-discussion" /></a> |
| **`YoMitsuApp/yomitsu-originals`** | Cloud catalog backing `YoMiTsu One Novel` & creator works. | <a href="https://github.com/YoMitsuApp/yomitsu-originals"><img src="https://img.shields.io/badge/Open-yomitsu--originals-8B5CF6?style=for-the-badge&logo=github&logoColor=white" alt="Open yomitsu-originals" /></a> |

---

## Core Architecture & Features (`v5.0.6`)

| Module | Summary |
| :--- | :--- |
| **8-Panel Unified Hub** | Isolated worlds for `Main`, `One Novel`, `Novel`, `Comic` (`General` / `18+`), `Anime`, `Donghua`, `Drama`, and `YoMiTsu Tracker`. |
| **10 Cyber-Cat Splash Screens** | Smooth 60–120fps obsidian-violet Canvas engine (`6–10s`, default `7s`, tap-to-skip, `0ms` parallel launch) led by the funny `Book-to-Phone Switch` story animation. |
| **Detailed Update Card & Changelog** | Pulls full Markdown release notes from GitHub Releases API (with bundled `v5.0.6`–`v3.5.5` fallback) into structured scrollable cards. |
| **Universal Auto-Screenshot Reporter** | In-place `ReportIssueBottomSheet` from every catalog error, empty source query, pagination footer, reader error, Watch player error, and Tracker empty state. |
| **Native Media3 Streaming** | HLS/MP4 playback with real website `<option>` server labels, `Lights Off`, `Auto-Play Next`, download mirror picker & ad-blocked embed fallback. |
| **3 Bottom-Nav Ambient FX** | Independent ON/OFF toggles for localized `96dp` snowfall, neon circuit border/bridge & hopping Jade Rabbit across all 8 panels. |
| **7-Service Tracker & Matrix Chat** | Sync & live discovery for `AniList`, `MyAnimeList`, `Kitsu`, `Shikimori`, `ComicK`, `MangaBaka`, and `Hardcover` + `matrix.org` live rooms. |

---

## Cross-Platform Release Naming & KMP Roadmap

| Platform | Status | Standardized Asset Name |
| :--- | :--- | :--- |
| **Android** | Live (`v5.0.6`) | `YoMiTsu-android-v<version>.apk` |
| **Windows** | Upcoming Kotlin Multiplatform | `YoMiTsu-windows-v<version>.msi` / `.exe` |
| **Linux** | Upcoming Kotlin Multiplatform | `YoMiTsu-linux-v<version>.AppImage` |
| **macOS** | Upcoming Kotlin Multiplatform | `YoMiTsu-macos-v<version>.dmg` |
| **iOS / iPadOS** | Upcoming Kotlin Multiplatform | `YoMiTsu-ios-v<version>.ipa` |

---

## Live Screenshots

| Main Panel & Nav Ambience | Portal Carousel | YoMiTsu Tracker |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/YoMitsuApp/YoMiTsu/main/docs/screenshots/main_panel.png" width="220" /> | <img src="https://raw.githubusercontent.com/YoMitsuApp/YoMiTsu/main/docs/screenshots/portal_carousel.png" width="220" /> | <img src="https://raw.githubusercontent.com/YoMitsuApp/YoMiTsu/main/docs/screenshots/tracker_home.png" width="220" /> |

| Watch Screen | Real Server Dropdown | Splash Studio |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/YoMitsuApp/YoMiTsu/main/docs/screenshots/watch_page.png" width="220" /> | <img src="https://raw.githubusercontent.com/YoMitsuApp/YoMiTsu/main/docs/screenshots/watch_servers.png" width="220" /> | <img src="https://raw.githubusercontent.com/YoMitsuApp/YoMiTsu/main/docs/screenshots/startup_studio.png" width="220" /> |

---

## Working Sources Directory

| Domain | Active Sources |
| :--- | :--- |
| **Novel (`MediaDomain.NOVEL`)** | `SonicMTL`, `ONE NOVEL`, `WTR-Lab`, `NovelHall`, `Novgo`, `NovelBuddy` |
| **Donghua (`MediaDomain.DONGHUA`)** | `AnimeXin`, `DonghuaStream`, `Donghua4K`, `AnimeKhor`, `LMAnime`, `ChikiAnimation`, `Anime4i`, `MyDonghua`, `NarulDonghua`, `WowTopix`, `DonghuaWorld`, `LuciferDonghua`, `DonghuaNation` |
| **Anime (`MediaDomain.ANIME`)** | `AniList Anime`, `HiAnime`, `AnimeCube`, `AnimeKill`, `AnimeLoads` |
| **Drama (`MediaDomain.DRAMA`)** | `KissKH`, `DramaCool`, `AsianC`, `AsianLoad`, `DramaNice`, `KissAsia`, `KissBae`, `KShow123`, `OneTouchTV`, `OnlyKDrama`, `DramaDex`, `DramaHQ`, `MKVDrama`, `DramaDay` |
| **Comic (`MediaDomain.COMIC`)** | 1,000+ upstream manga/manhwa/manhua sources split into `General` & `18+` |
| **Trackers** | `AniList`, `MyAnimeList`, `Kitsu`, `Shikimori`, `ComicK`, `MangaBaka`, `Hardcover` |

---

## Upstream Credits & Attribution

| Repository | Role & Inspiration |
| :--- | :--- |
| <a href="https://github.com/KotatsuApp/Kotatsu"><img src="https://img.shields.io/badge/Kotatsu-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="Kotatsu" /></a> | Core native Kotlin manga/comic reader architecture, library database, and UI foundation. |
| <a href="https://github.com/kotatsu-redo/Kotatsu-Redo"><img src="https://img.shields.io/badge/Kotatsu--Redo-GitHub-6D28D9?style=for-the-badge&logo=github&logoColor=white" alt="Kotatsu-Redo" /></a> | Continued community Kotlin improvements and reader/tracker architecture. |
| <a href="https://github.com/mihonapp/mihon"><img src="https://img.shields.io/badge/Mihon-GitHub-2563EB?style=for-the-badge&logo=github&logoColor=white" alt="Mihon" /></a> | Modular source catalog & modern Android manga reader paradigm. |
| <a href="https://github.com/tachiyomiorg/tachiyomi"><img src="https://img.shields.io/badge/Tachiyomi-GitHub-1E293B?style=for-the-badge&logo=github&logoColor=white" alt="Tachiyomi" /></a> | Foundational open-source extension and reader design heritage. |
| <a href="https://github.com/aniyomiorg/aniyomi"><img src="https://img.shields.io/badge/Aniyomi-GitHub-7C3AED?style=for-the-badge&logo=github&logoColor=white" alt="Aniyomi" /></a> | Multi-media episode playback and unified anime/manga experience. |
| <a href="https://github.com/recloudstream/cloudstream"><img src="https://img.shields.io/badge/CloudStream-GitHub-9333EA?style=for-the-badge&logo=github&logoColor=white" alt="CloudStream" /></a> | Multi-server video streaming and extractor concepts. |
| <a href="https://github.com/androidx/media"><img src="https://img.shields.io/badge/AndroidX%20Media3-GitHub-3DDC84?style=for-the-badge&logo=android&logoColor=07060E" alt="AndroidX Media3" /></a> | Native ExoPlayer HLS/MP4 video playback engine. |
| <a href="https://gitlab.com/trixnity/trixnity"><img src="https://img.shields.io/badge/Trixnity-GitLab-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white" alt="Trixnity" /></a> | Native Kotlin Matrix SDK design inspiration for live community chat. |

---

## Community, Security & Contact

<p>
  <a href="https://oneshadowak.github.io"><img src="https://img.shields.io/badge/Founder-Amit%20Kushwaha-8B5CF6?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Amit Kushwaha" /></a>
  <a href="https://t.me/+QL-ESawMITQ0M2I1"><img src="https://img.shields.io/badge/Telegram-YoMiTsu%20Community-2AABEE?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram Community" /></a>
  <a href="mailto:yomitsuapp@gmail.com"><img src="https://img.shields.io/badge/Email-yomitsuapp%40gmail.com-F5C542?style=for-the-badge&logo=gmail&logoColor=07060E" alt="Email" /></a>
</p>
