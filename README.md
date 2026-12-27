<p align="center">
  <img src="assets/logo.gif" alt="FakayaaTunes logo" width="280" />
</p>

<div align="center">

  <img width="2616" height="748" alt="Screenshot_20261227_182029" src="https://github.com/user-attachments/assets/20a87710-9176-4614-86ce-bf3730eca2f9" />

  <h1>FakayaaTunes</h1>

  <p>
    <strong>A hybrid music client for Android focused on clean Glassmorphism aesthetics, tactile vinyl physics, and seamless multi-source streaming.</strong>
  </p>

  <p>
    <em>Adaptive Cover Colors + Vinyl Disc Library + YouTube Music + SoundCloud + Audius + Built-in AudioFX</em>
  </p>

  <p>
    <a href="#showcase">Showcase</a> •
    <a href="#key-features">Features</a> •
    <a href="#download--installation">Download</a> •
    <a href="#architecture--tech-stack">Architecture</a> •
    <a href="#open-source-credits">Open-Source</a> •
    <a href="#license--legal-disclaimer">License</a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/RELEASE-V0.1.0--BETA.1-5865F2?style=for-the-badge&logo=github&logoColor=white" alt="Release" />
    <img src="https://img.shields.io/badge/STATUS-PUBLIC%20BETA%201-F59E0B?style=for-the-badge" alt="Status" />
    <img src="https://img.shields.io/badge/LICENSE-GPLV3-A855F7?style=for-the-badge&logo=gnu&logoColor=white" alt="License" />
    <img src="https://img.shields.io/badge/PLATFORM-ANDROID%208.0%2B-10B981?style=for-the-badge&logo=android&logoColor=white" alt="Platform" />
    <br />
    <img src="https://img.shields.io/badge/SOURCE-OPEN%20SOURCE-22C55E?style=for-the-badge" alt="Open Source" />
  </p>

</div>

<!-- ======================================================================= -->
<!-- APP LOGO: Replace the src path below with your logo (e.g. assets/logo.png) -->
<!-- ======================================================================= -->

  # FakayaaTunes

**A hybrid music client for Android focused on clean Glassmorphism aesthetics, tactile vinyl physics, and seamless multi-source streaming.**

*Adaptive Cover Colors + Vinyl Disc Library + YouTube Music + SoundCloud + Audius + Built-in AudioFX*

[Showcase](#-showcase) • [Features](#-key-features) • [Download](#-download--installation) • [Architecture](#-architecture--tech-stack) • [Open-Source](#-acknowledgments-open-source-credits) • [License](#-license--legal-disclaimer)

<p>
  <img src="https://img.shields.io/badge/RELEASE-v0.1.0--Beta.1-blueviolet?style=for-the-badge&logo=github" alt="Release Beta 1" />
  <img src="https://img.shields.io/badge/STATUS-PUBLIC%20BETA%201-orange?style=for-the-badge" alt="Public Beta 1" />
  <img src="https://img.shields.io/badge/LICENSE-GPLv3-blue?style=for-the-badge&logo=gnu" alt="License GPLv3" />
  <img src="https://img.shields.io/badge/PLATFORM-ANDROID%208.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android 8.0+" />
  <img src="https://img.shields.io/badge/SOURCE-OPEN%20SOURCE-success?style=for-the-badge&logo=opensourceinitiative&logoColor=white" alt="Open Source" />
</p>

</div>

---

## ☀️ About the Project

**FakayaaTunes** is an independent, open-source Android music player that unites your local offline audio library with online music discovery and streaming from **YouTube Music**, **SoundCloud**, and **Audius** inside a single, fluid interface.

Built from the ground up with **Jetpack Compose** and **AndroidX Media3**, FakayaaTunes eliminates the need to switch between multiple music apps. Every screen dynamically adapts its color palette to the currently playing track's cover art, paired with interactive rotating vinyl discs, GPU-friendly frosted glass layers, and a low-level hardware AudioFX equalizer.

No subscriptions. No advertisements. Zero telemetry, crash reporters, or third-party trackers. All favorites, listening history, and preferences stay locally on your device, and the entire codebase is open-source under the **GNU General Public License v3.0**.

> ⚠️ **Public Beta Notice (`Beta 1`):** This is the first public beta release of FakayaaTunes. Active development is ongoing; please report any bugs or share suggestions in the [Issues](https://www.google.com/search?q=..%2F..%2Fissues) section.

---

## 📸 Showcase

<!-- ======================================================================= -->
<!-- SCREENSHOTS: Add your screenshot paths inside the src="" attributes below -->
<!-- ======================================================================= -->

<div align="center">
  <table>
    <tr>
      <td width="33%" align="center"><img src="assets/screenshots/jpg1.jpg" alt="Screen 1" width="100%" style="border-radius: 16px;" /></td>
      <td width="33%" align="center"><img src="assets/screenshots/jpg2.jpg" alt="Screen 2" width="100%" style="border-radius: 16px;" /></td>
      <td width="33%" align="center"><img src="assets/screenshots/jpg3.jpg" alt="Screen 3" width="100%" style="border-radius: 16px;" /></td>
    </tr>
    <tr>
      <td width="33%" align="center"><img src="assets/screenshots/jpg4.jpg" alt="Screen 4" width="100%" style="border-radius: 16px;" /></td>
      <td width="33%" align="center"><img src="assets/screenshots/jpg5.jpg" alt="Screen 5" width="100%" style="border-radius: 16px;" /></td>
      <td width="33%" align="center"><img src="assets/screenshots/jpg6.jpg" alt="Screen 6" width="100%" style="border-radius: 16px;" /></td>
    </tr>
    <tr>
      <td width="33%" align="center"><img src="assets/screenshots/jpg7.jpg" alt="Screen 7" width="100%" style="border-radius: 16px;" /></td>
      <td width="33%" align="center"><img src="assets/screenshots/jpg8.jpg" alt="Screen 8" width="100%" style="border-radius: 16px;" /></td>
      <td width="33%" align="center"><img src="assets/screenshots/jpg9.jpg" alt="Screen 9" width="100%" style="border-radius: 16px;" /></td>
    </tr>
  </table>
</div>

---

<div align="center">
  <img src="assets/FakayaaTunes_Mascot_Animation.gif" alt="FakayaaTunes Animated Mascot" width="280" style="border-radius: 20px;" />
</div>

---

## ✨ Key Features

### 🚀 What's New in v3.0
* ⚡ **Faster streaming:** Songs now start playing much faster, especially on slow Wi-Fi and mobile connections.
* 🎨 **Improved Splash animation:** Refreshed the launch screen mascot animation so it displays cleanly on all screen sizes.
* 📡 **Interactive Radar reactions:** The mascot inside Radar now reacts live while identifying songs — celebrating when a track is found and reacting when a match isn't found.
* 🔋 **Smoother performance:** Reduced background battery and CPU usage for a lighter, smoother experience.
* 🎧 **Cleaner audio transitions:** Improved crossfade transitions and caching so playback stays uninterrupted.
* 🐛 **Bug fixes:** Fixed several playback, UI, and stability issues reported since v2.0.

### 🎛️ Hybrid Playback Engine, Hi-Res FLAC & AudioFX
* **Dual-Engine & Lossless Routing:** Seamlessly routes local audio files, **Hi-Res FLAC** streams, SoundCloud streams, and Audius tracks through **AndroidX Media3 (`ExoPlayer`)** with chunked streaming and automatic network stall recovery, while routing YouTube Music tracks through an optimized, pre-warmed Chromium audio engine.
* **Smart Adaptive Stream Cache:** Intelligent disk caching with adaptive storage limits, stable CDN keys, and self-healing recovery for corrupt cache entries.
* **Data-Saver Network Filtering:** Switches away from lossless FLAC on metered data and blocks unnecessary images, fonts, ads, and telemetry beacons during online playback—cutting bandwidth usage by over 70%.
* **Stream URL Prefetching:** Background `N+2` stream resolution for upcoming tracks to ensure near-instant track transitions.
* **Built-in AudioFX, DSP & Playback Tools:** Hardware-backed multi-band Equalizer with presets, Bass Boost, Virtualizer (Surround Sound), custom **DSP Audio Processor**, **Loudness Normalization**, **Gapless / Crossfade**, **Speed & Pitch controls**, and a **Sleep Timer**.
* **Android Auto, Widget & Voice Control:** Full **Android Auto** media library support, a **Home Screen Widget**, Google Assistant `"Play ..."` intent support, lock-screen artwork, audio output routing (Speaker / Bluetooth), and headset button controls.

### 🌐 Multi-Source Catalog, Song Radar & Lyrics
* **YouTube Music, SoundCloud & Audius:** Songs-only search filtering (`WEB_REMIX`), automatic *Up-Next* continuous radio queues (`RDAMVM`), SoundCloud track/remix search (with automatic `client_id` rotation), and free independent music on Audius.
* **Spotify & YouTube Playlist Importer:** Import playlists directly from **Spotify** or **YouTube / YouTube Music** links with automatic track matching.
* **Song Radar & Voice Search:** Built-in microphone **Song Recognition** (`SongRecognizer`) to identify songs playing around you, plus in-app **Voice Search**.
* **Synchronized Lyrics & Lyric Cards:** Real-time synced lyrics (`LRC` & `TTML`) with a built-in **Lyric Card Sharer** to export stylized quote cards.
* **Daily-Seeded Feeds & Your Mix:** Personalized *Your Mix*, *Trending Now*, *Artists* (with album & track browsing), *More to Explore*, *New Releases*, and curated *Mood & Genre Categories* that refresh daily.

### 📻 Sharing Wall & Nearby Drop
* **Decentralized Community Wall:** Discover and share rare, unreleased, live, remix, classic, and acoustic tracks via Nostr relays with tag filtering, slim capsule search, one-tap play/shuffle, downloading, and author deletion (NIP-09).
* **Nearby Drop & Private Sharing:** Transfer songs directly to nearby phones over Bluetooth/Wi-Fi or share audio files privately with a clean frosted-glass chooser.

### 💿 Tactile Vinyl Library, Playlists & Tag Editor
* **Interactive Vinyl Carousel:** Browse your device's music library through spinning vinyl records synced to playback state.
* **Custom Playlists & Download Destination:** Create and manage local playlists mixing phone songs and FakayaaTunes downloads, with a frosted-glass **Download Destination** picker (FakayaaTunes folder, custom folder, or playlist).
* **Custom Album Art & Tag Editor:** Edit song title, artist, album, and pick custom album cover art for both phone songs and downloaded tracks.
* **In-Library Search & Smart Sorting:** Instant slim capsule search bar (and inline header search in landscape) plus smart natural sorting by *Time Added*, *Date Added (Oldest)*, *Name*, *File Size*, *Duration*, or *Custom* drag-and-drop reordering.
* **Offline Cache, Listening Recap & Backup:** Manage cached offline audio, view your **Listening Recap** stats, connect **Last.fm Scrobbler** (`Now Playing` + `Scrobble`), share/restore Favorites & Downloads lists, export/restore full JSON backups, and check for **In-App Updates** directly from GitHub Releases.

### 🎨 Adaptive Glassmorphism, 120Hz & Customization
* **4 Theme Modes & Tinted Frosted Glass:** Switch between **Cover** (dynamic artwork palette), **Dark**, **AMOLED**, and **Solid Color** (with a custom color picker), plus **3 Glass Styles** (*Flat*, *Soft*, *Frosted*)—with the Bottom Bar, Mini Player, and glass dropdown menus dynamically tinted to match your active theme.
* **4 Player SeekBar Styles & Custom Colors:** Choose between **Classic**, **Google Wave** (animated zigzag wave + ball), **Spotify**, and **Apple Music** sliders, colored by your Accent or any custom color.
* **Full Landscape Support & 120Hz Smoothness:** Dedicated two-pane split layouts for Player, Library, Search, and Wall, paired with native **120Hz / high refresh rate** display mode locking and GPU-cached backdrop blur.
* **5 Custom App Icons:** Switch between *Classic*, *Ocean*, *Sunset*, *Violet*, and *Light* launcher icons.

### 🐛 Bug Fixes & Stability Improvements (vs v1.1)
* Fixed a crash when filtering the Library carousel with search queries (`VinylCarousel` index bounds).
* Fixed category chips overflowing over the vinyl disc area and improved two-pane alignment in landscape mode.
* Fixed soft keyboard overlap on modal frosted-glass dialogs (`Create Playlist`, `Tag Editor`, `Download Destination`).
* Removed accidental long-press menu triggers on drag-to-reorder song rows while keeping the `⋮` options button.
* Hardened stream cache self-healing, network stall recovery, and release build stability.

---

## 📥 Download & Installation

<div align="center">
  <table>
    <tr>
      <th align="center">GitHub Releases</th>
      <th align="center">GitHub Actions (CI Builds)</th>
      <th align="center">Release Status</th>
    </tr>
    <tr>
      <td align="center">
        <a href="../../releases">
          <img src="https://img.shields.io/badge/GITHUB%20RELEASES-DOWNLOAD%20APK-6f42c1?style=for-the-badge&logo=github" alt="GitHub Releases" />
        </a>
      </td>
      <td align="center">
        <a href="../../actions">
          <img src="https://img.shields.io/badge/WORKFLOW%20CI-LATEST%20BUILD-0969da?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
        </a>
      </td>
      <td align="center">
        <img src="https://img.shields.io/badge/CHANNEL-BETA%201-d97706?style=for-the-badge" alt="Beta 1 Channel" />
      </td>
    </tr>
  </table>
</div>

### Building from Source

```bash
git clone https://github.com/Xtrizer/Fakayaa-Tunes.git
cd Fakayaa-Tunes/FakayaaTunes
./gradlew assembleRelease
# Built APK will be located at: app/build/outputs/apk/release/
```

*Prerequisites: Android Studio, JDK 17, Android SDK 34+ (`minSdk 26`, `targetSdk 34`).*

---

## 🏛️ Architecture & Tech Stack

**FakayaaTunes** follows a clean, reactive MVVM architecture built entirely in Kotlin:

* **UI & Presentation:** Jetpack Compose, Material 3, Custom Glassmorphism Modifiers, Marquee & Gesture Physics.
* **Audio & Media:** AndroidX Media3 (`ExoPlayer`, `MediaSessionService`, `ForwardingPlayer`), Android `AudioEffect` (`Equalizer`, `BassBoost`, `Virtualizer`), Audio Output Device Routing (Speaker / Bluetooth).
* **Online Resolvers:** Custom lightweight HTTP client (`HttpURLConnection` + Kotlin Coroutines) for YouTube Music (`WEB_REMIX`), SoundCloud (`api-v2` + hydration fallback), and Audius REST API.
* **Image Loading & Color Extraction:** Coil + custom artwork palette extractor.
* **Local Persistence:** Android `MediaStore` scanner + JSON-backed `SharedPreferences` stores for Favorites, Recents, and custom queue ordering.

---

## 🤝 Acknowledgments (Open-Source Credits)

**FakayaaTunes** is proud to be free and open-source software, built on top of open technologies and inspired by the Android open-source music community:

* **[AndroidX Media3](https://github.com/androidx/media)** — for the core `ExoPlayer` and `MediaSession` playback architecture.
* **[Jetpack Compose](https://developer.android.com/jetpack/compose)** — for declarative UI, fluid animations, and gesture handling.
* **[Coil](https://github.com/coil-kt/coil)** — for fast asynchronous image loading and artwork caching.
* **[Audius Open API](https://docs.audius.org/)** — for open, decentralized music streaming access.
* **The Open-Source Android Music Community** — for continuous inspiration in hybrid music clients and adaptive design systems.

---

## ⚖️ License & Legal Disclaimer

### License

**FakayaaTunes** is free and open-source software licensed under the **GNU General Public License v3.0 (GPLv3)**.
You may freely copy, modify, and distribute the source code provided that you retain copyright notices and distribute derivative works under the same GPLv3 license.

See the [LICENSE](https://www.google.com/search?q=LICENSE) file for full details.

### Disclaimer

**FakayaaTunes** is an independent, open-source third-party client. It is **not affiliated with, endorsed, or sponsored by Google LLC, YouTube Music, SoundCloud Global Limited & Co. KG, or Audius Inc.** All trademarks, service marks, and content belong to their respective owners. This application is intended for personal, non-commercial use only.

---

<div align="center">

Crafted with ❤️ and attention to every frame. Enjoy the music! 🎶

</div>
