<div align="center">

  <img width="670" height="162" alt="FakayaaTunes Logo" src="https://github.com/user-attachments/assets/f462b98d-c77e-4e5f-a600-f243e8757b71" />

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
  <img src="https://img.shields.io/badge/LICENSE-GPLv3-blue?style=for-the-badge" alt="License GPLv3" />
  <img src="https://img.shields.io/badge/PLATFORM-ANDROID%208.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android 8.0+" />
  <img src="https://img.shields.io/badge/SOURCE-OPEN%20SOURCE-success?style=for-the-badge&logo=opensourceinitiative&logoColor=white" alt="Open Source" />
</p>

</div>

---

## ☀️ About the Project

**FakayaaTunes** is an independent, open-source Android music player that unites your local offline audio library with online music discovery and streaming from **YouTube Music**, **SoundCloud**, and **Audius** inside a single, fluid interface.

Built from the ground up with **Jetpack Compose** and **AndroidX Media3**, FakayaaTunes eliminates the need to switch between multiple music apps. Every screen dynamically adapts its color palette to the currently playing track's cover art, paired with interactive rotating vinyl discs, GPU-friendly frosted glass layers, and a low-level hardware AudioFX equalizer.

No subscriptions. No advertisements. Zero telemetry, crash reporters, or third-party trackers. All favorites, listening history, and preferences stay locally on your device, and the entire codebase is open-source under the **GNU General Public License v3.0**.

> ⚠️ **Public Beta Notice (`Beta 1`):** This is the first public beta release of FakayaaTunes. Active development is ongoing; please report any bugs or share suggestions in the [Issues](../../issues) section.

---

## 📸 Showcase

<!-- ======================================================================= -->
<!-- SCREENSHOTS: Add your screenshot paths inside the src="" attributes below -->
<!-- ======================================================================= -->

<div align="center">
  <table>
    <tr>
      <td width="33%" align="center">
        <img src="assets/screenshots/jpg1.jpg" alt="Screen 1" width="100%" style="border-radius: 16px;" /><br />
        <sub><b>Library</b></sub>
      </td>
      <td width="33%" align="center">
        <img src="assets/screenshots/jpg2.jpg" alt="Screen 2" width="100%" style="border-radius: 16px;" /><br />
        <sub><b>Player</b></sub>
      </td>
      <td width="33%" align="center">
        <img src="assets/screenshots/jpg3.jpg" alt="Screen 3" width="100%" style="border-radius: 16px;" /><br />
        <sub><b>Home</b></sub>
      </td>
    </tr>
    <tr>
      <td width="33%" align="center">
        <img src="assets/screenshots/jpg4.jpg" alt="Screen 4" width="100%" style="border-radius: 16px;" /><br />
        <sub><b>Search</b></sub>
      </td>
      <td width="33%" align="center">
        <img src="assets/screenshots/jpg5.jpg" alt="Screen 5" width="100%" style="border-radius: 16px;" /><br />
        <sub><b>Equalizer</b></sub>
      </td>
      <td width="33%" align="center">
        <img src="assets/screenshots/jpg6.jpg" alt="Screen 6" width="100%" style="border-radius: 16px;" /><br />
        <sub><b>Settings</b></sub>
      </td>
    </tr>
  </table>
</div>
---

## ✨ Key Features

### 🎛️ Hybrid Playback Engine & AudioFX
* **Dual-Engine Routing:** Seamlessly routes local audio files, SoundCloud streams, and Audius tracks through **AndroidX Media3 (`ExoPlayer`)**, while routing YouTube Music tracks through an optimized, pre-warmed Chromium audio engine.
* **Data-Saver Network Filtering:** Intercepts and blocks unnecessary images, fonts, ads, and telemetry beacons during online playback—cutting bandwidth usage by over 70%.
* **Stream URL Prefetching:** Background `N+2` stream resolution for upcoming SoundCloud tracks to ensure near-instant track transitions.
* **Built-in AudioFX Suite:** Hardware-backed multi-band Equalizer with presets, dedicated Bass Boost, and Virtualizer (Surround Sound) applied across both local and online playback.
* **Unified MediaSession (`HybridSessionPlayer`):** Full lock-screen artwork, notification controls, audio focus handling, and Bluetooth headset button support across all sources.

### 🌐 Multi-Source Catalog & Daily Discovery
* **YouTube Music Integration:** Songs-only search filtering (`WEB_REMIX`), automatic *Up-Next* continuous radio queues (`RDAMVM`), and direct YouTube/YouTube Music URL playback.
* **SoundCloud & Audius Support:** Dedicated search tabs for SoundCloud tracks/remixes (with automatic `client_id` rotation) and free independent music on Audius.
* **Daily-Seeded Feeds:** *Trending Now*, *More to Explore*, *New Releases*, and 9 curated *Mood & Genre Categories* (Focus, Gaming, Party, Romance, Sad, Sleep, Workout, Chill, Arabic) refresh automatically every day without requiring app updates.

### 💿 Tactile Vinyl Library & Local Audio
* **Interactive Vinyl Carousel:** Browse your device's music library through spinning vinyl records synced to playback state.
* **Drag-and-Drop Queue Reordering:** Reorder both your local library and active online playback queues with persistent ordering.
* **Smart Library Filtering:** Toggle individual storage folders on/off and automatically hide short audio clips (ringtones & voice notes).
* **Persistent Favorites:** Save both local and online tracks into a permanent Favorites collection that remains accessible even if source folders change.

### 🎨 Adaptive Glassmorphism & Fluid Motion
* **Dynamic Cover Palette:** Real-time color extraction from the active track's artwork dynamically themes backgrounds, buttons, and highlights—or switch to a custom accent color or a pure Dark theme.
* **Gesture-Driven Player:** Swipe up to expand the translucent glass queue sheet, or swipe down anywhere to smoothly dismiss the player.
* **Zero-Cost Blur Opening:** Lightweight frosted-glass splash transition and optimized Compose state reads for smooth 60/120fps performance.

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

See the [LICENSE](LICENSE) file for full details.

### Disclaimer

**FakayaaTunes** is an independent, open-source third-party client. It is **not affiliated with, endorsed, or sponsored by Google LLC, YouTube Music, SoundCloud Global Limited & Co. KG, or Audius Inc.** All trademarks, service marks, and content belong to their respective owners. This application is intended for personal, non-commercial use only.

---

<div align="center">

Crafted with ❤️ and attention to every frame. Enjoy the music! 🎶

</div>
