<div align="center">
  <img src="https://raw.githubusercontent.com/YoMitsuApp/.github/main/assets/yomitsu_logo.png" width="116" height="116" alt="YoMiTsuApp Logo" />
  <h1>YoMiTsuApp (ヨミツ)</h1>
  <h3><em>READ • WATCH • TRACK • DISCUSS — PURE KOTLIN</em></h3>
  <p>
    <a href="https://github.com/YoMitsuApp/YoMiTsu/releases/download/v5.0.5/YoMiTsu-android-v5.0.5.apk"><img src="https://img.shields.io/badge/Download-YoMiTsu--android--v5.0.5.apk-22D3EE?style=for-the-badge&logo=android&logoColor=05060B" alt="Download Android APK" /></a>
    <a href="https://oneshadowak.github.io"><img src="https://img.shields.io/badge/Official%20Website-oneshadowak.github.io-8B5CF6?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Official Website" /></a>
    <a href="https://github.com/YoMitsuApp/YoMiTsu"><img src="https://img.shields.io/badge/Android%20App-YoMiTsu-10B981?style=for-the-badge&logo=kotlin&logoColor=white" alt="Android App Repo" /></a>
    <a href="https://github.com/YoMitsuApp/yomitsu-parsers"><img src="https://img.shields.io/badge/Parsers-yomitsu--parsers-F5C542?style=for-the-badge&logo=github&logoColor=05060B" alt="Parsers Repo" /></a>
    <a href="https://github.com/YoMitsuApp/YoMiTsu/issues/new"><img src="https://img.shields.io/badge/Report%20Bug-Issues-EF4444?style=for-the-badge&logo=github&logoColor=white" alt="Report Bug" /></a>
    <a href="https://github.com/YoMitsuApp/yomitsu-parsers/issues/new"><img src="https://img.shields.io/badge/Report%20Broken%20Source-Parsers-F97316?style=for-the-badge&logo=github&logoColor=white" alt="Report Broken Source" /></a>
  </p>
</div>

---

## 📦 Repository Matrix

| Repository | Purpose | Quick Link |
| :--- | :--- | :--- |
| **[`YoMitsuApp/YoMiTsu`](https://github.com/YoMitsuApp/YoMiTsu)** | Native **pure-Kotlin** Android 8-panel platform (`v5.0.5`): Comics, Novels, Anime, Donghua, Dramas, Tracker, 37 icon animations, nav ambient FX, Media3 streaming, Matrix chat & auto-screenshot GitHub issue reporter | [Releases & Changelog](https://github.com/YoMitsuApp/YoMiTsu/releases/latest) |
| **[`YoMitsuApp/yomitsu-parsers`](https://github.com/YoMitsuApp/yomitsu-parsers)** | Unified pure-Kotlin parser engine (`MediaDomain`-isolated Comic, Novel, Anime, Donghua & Drama extractors) with real `<option>` server labels & automated upstream sync | [Sources Repo](https://github.com/YoMitsuApp/yomitsu-parsers) |
| **[`YoMitsuApp/yomitsu-discussion`](https://github.com/YoMitsuApp/yomitsu-discussion)** | Community discussion schema & Discord bridge backing live discussions | [Discussion Repo](https://github.com/YoMitsuApp/yomitsu-discussion) |
| **[`YoMitsuApp/yomitsu-originals`](https://github.com/YoMitsuApp/yomitsu-originals)** | Cloud catalog backing `YoMiTsu One Novel` & creator works | [Catalog](https://github.com/YoMitsuApp/yomitsu-originals) |

---

## 🚀 Cross-Platform Release Naming & KMP Roadmap

| Platform | Status | Standardized Asset Name |
| :--- | :--- | :--- |
| **Android** | ✅ Live (`v5.0.5`) | `YoMiTsu-android-v<version>.apk` |
| **Windows** | 🚧 Upcoming Kotlin Multiplatform | `YoMiTsu-windows-v<version>.msi` / `.exe` |
| **Linux** | 🚧 Upcoming Kotlin Multiplatform | `YoMiTsu-linux-v<version>.AppImage` |
| **macOS** | 🚧 Upcoming Kotlin Multiplatform | `YoMiTsu-macos-v<version>.dmg` |
| **iOS / iPadOS** | 🚧 Upcoming Kotlin Multiplatform | `YoMiTsu-ios-v<version>.ipa` |

---

## ✨ Architecture & Features (`v5.0.5`)

- **8-Panel Isolated Architecture:** `YoMiTsu Main Panel`, `One Novel`, `Novel`, `Comic` (`General` / `18+`), `Anime`, `Donghua`, `Drama`, and `YoMiTsu Tracker`.
- **Native Streaming & Reading:** `Media3 (ExoPlayer)` HLS/MP4 playback with real website `<option>` server labels, `Lights Off`, `Auto-Play Next Episode`, download mirror picker, ad-blocked embed fallback, tile-decoded comic reader, CBZ offline downloads, and continuous novel reader with TTS.
- **Independent Bottom-Nav Ambient Animations:** Localized `96dp` snowfall & scalloped snow caps, left-to-right neon circuit border/bridge, and hopping White Jade Rabbit — each independently toggleable across all 8 panels.
- **37 Static-Square Icon Startup Animations:** 1-to-1 paired launch animations inside a stationary rounded-square frame (`0.76s–0.86s`, tap-to-skip, zero double static-logo flash).
- **Direct In-App GitHub Issue Reporter:** Auto-captures screenshots (`PixelCopy`), masks sensitive tokens/cookies, checks for duplicate open issues (`+1` comment), uploads screenshots inline, and smart-routes broken sources to `yomitsu-parsers` and app bugs to `YoMiTsu`.
- **7-Service Tracker Sync:** Live public discovery + OAuth sync for `AniList`, `MyAnimeList`, `Kitsu`, `Shikimori`, `ComicK`, `MangaBaka` (1-decimal ratings), and `Hardcover`.

---

## 🌐 Working Sources Directory

| Domain | Active Sources |
| :--- | :--- |
| **Novel (`MediaDomain.NOVEL`)** | `SonicMTL`, `ONE NOVEL`, `WTR-Lab`, `NovelHall`, `Novgo`, `NovelBuddy` |
| **Donghua (`MediaDomain.DONGHUA`)** | `AnimeXin`, `DonghuaStream`, `Donghua4K`, `AnimeKhor`, `LMAnime`, `ChikiAnimation`, `Anime4i`, `MyDonghua`, `NarulDonghua`, `WowTopix`, `DonghuaWorld`, `LuciferDonghua`, `DonghuaNation` |
| **Anime (`MediaDomain.ANIME`)** | `AniList Anime`, `HiAnime`, `AnimeCube`, `AnimeKill`, `AnimeLoads` |
| **Drama (`MediaDomain.DRAMA`)** | `KissKH`, `DramaCool`, `AsianC`, `AsianLoad`, `DramaNice`, `KissAsia`, `KissBae`, `KShow123`, `OneTouchTV`, `OnlyKDrama`, `DramaDex`, `DramaHQ`, `MKVDrama`, `DramaDay` |
| **Comic (`MediaDomain.COMIC`)** | 1,000+ upstream manga/manhwa/manhua sources split into `General` & `18+` |
| **Trackers** | `AniList`, `MyAnimeList`, `Kitsu`, `Shikimori`, `ComicK`, `MangaBaka`, `Hardcover` |

---

## 📸 Live Screenshots (`v5.0.5`)

| Main Panel & Nav Ambience | Portal Carousel | YoMiTsu Tracker |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/YoMitsuApp/YoMiTsu/main/docs/screenshots/main_panel.png" width="220" /> | <img src="https://raw.githubusercontent.com/YoMitsuApp/YoMiTsu/main/docs/screenshots/portal_carousel.png" width="220" /> | <img src="https://raw.githubusercontent.com/YoMitsuApp/YoMiTsu/main/docs/screenshots/tracker_home.png" width="220" /> |

| Watch Screen | Real Server Dropdown | 37 Icon Startup Studio |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/YoMitsuApp/YoMiTsu/main/docs/screenshots/watch_page.png" width="220" /> | <img src="https://raw.githubusercontent.com/YoMitsuApp/YoMiTsu/main/docs/screenshots/watch_servers.png" width="220" /> | <img src="https://raw.githubusercontent.com/YoMitsuApp/YoMiTsu/main/docs/screenshots/startup_studio.png" width="220" /> |

---

## 🙏 Upstream Credits & Attribution

YoMiTsu builds upon and draws inspiration from these outstanding open-source projects:
- **[Kotatsu](https://github.com/KotatsuApp/Kotatsu) & [Kotatsu-Redo](https://github.com/kotatsu-redo/Kotatsu-Redo)** — Core native Kotlin manga/comic reader architecture, library database, and UI foundation.
- **[Mihon](https://github.com/mihonapp/mihon) & [Tachiyomi](https://github.com/tachiyomiorg/tachiyomi)** — Modular source catalog & reader paradigm.
- **[Aniyomi](https://github.com/aniyomiorg/aniyomi) & [CloudStream](https://github.com/recloudstream/cloudstream)** — Multi-server video streaming & extractor concepts.
- **[AndroidX Media3 (ExoPlayer)](https://github.com/androidx/media)** — Native HLS/MP4 playback engine.
- **[Trixnity](https://gitlab.com/trixnity/trixnity)** — Native Kotlin Matrix SDK design inspiration for live community chat.

---

## 📬 Community, Security & Contact
- **Founder / Developer:** **Amit Kushwaha** ([`oneshadowak.github.io`](https://oneshadowak.github.io))
- **Telegram Community:** [Join YoMiTsu Telegram](https://t.me/+QL-ESawMITQ0M2I1)
- **Support / Security / Takedowns:** [`yomitsuapp@gmail.com`](mailto:yomitsuapp@gmail.com)
