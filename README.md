<div align="center">
  
<img src="assets/logo.gif" alt="FakayaaTunes Animated Mascot" width="280" style="border-radius: 20px;" />  
<img width="2620" height="732" alt="Screenshot_20261230_202324" src="https://github.com/user-attachments/assets/c91a2d73-ac84-44b9-9ade-4e9e51a765e0" />


<h1>FakayaaTunes</h1>



  <p>
    <strong>A free, open-source Android music player combining your local library with YouTube Music, SoundCloud, and Audius behind a smooth Glassmorphism UI.</strong>
  </p>

  <p>
    <em>Adaptive Cover Colors + Vinyl Disc Library + Built-in Radar + Share-to-Play + AudioFX</em>
  </p>

  <p>
    <a href="https://github.com/Xtrizer/FakayaaTunes/releases"><strong>⬇ Download v3.0 APK</strong></a> •
    <a href="https://xtrizer.github.io/FakayaaTunes/">Website</a> •
    <a href="#showcase">Showcase</a> •
    <a href="#key-features">Features</a> •
    <a href="#download--installation">Install</a> •
    <a href="#architecture--tech-stack">Architecture</a> •
    <a href="#license--legal-disclaimer">Legal</a>
  </p>

  <p>
    <a href="https://github.com/Xtrizer/FakayaaTunes/releases">
      <img src="https://img.shields.io/badge/RELEASE-V3.0-8B5CF6?style=for-the-badge&logo=github&logoColor=white" alt="Release v3.0" />
    </a>
    <img src="https://img.shields.io/badge/STATUS-STABLE-22C55E?style=for-the-badge" alt="Stable" />
    <img src="https://img.shields.io/badge/LICENSE-GPLV3-A855F7?style=for-the-badge&logo=gnu&logoColor=white" alt="License GPLv3" />
    <img src="https://img.shields.io/badge/PLATFORM-ANDROID%208.0%2B-10B981?style=for-the-badge&logo=android&logoColor=white" alt="Android 8.0+" />
    <br />
    <img src="https://img.shields.io/badge/ADS%20%26%20TRACKERS-NONE-16A34A?style=for-the-badge" alt="No Ads or Trackers" />
    <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/Xtrizer/FakayaaTunes">
      <img src="https://img.shields.io/badge/GET%20IT%20ON-OBTAINIUM-5B21B6?style=for-the-badge" alt="Get it on Obtainium" />
    </a>
    <a href="https://xtrizer.github.io/FakayaaTunes/">
  <img src="https://img.shields.io/badge/WEBSITE-VISIT-0EA5E9?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Visit Website" />
</a>
  </p>

</div>

---

## ☀️ About the Project

**FakayaaTunes** is an independent, open-source Android music player that unites your local offline audio library with online music discovery and streaming from **YouTube Music**, **SoundCloud**, and **Audius** inside a single, fluid interface.

Built from the ground up with **Jetpack Compose** and **AndroidX Media3**, FakayaaTunes eliminates the need to switch between multiple music apps. Every screen dynamically adapts its color palette to the currently playing track's cover art, paired with interactive rotating vinyl discs, GPU-friendly frosted glass layers, and a low-level hardware AudioFX equalizer.

No subscriptions. No advertisements. Zero telemetry, crash reporters, or third-party trackers. All favorites, listening history, and preferences stay locally on your device, and the entire codebase is open-source under the **GNU General Public License v3.0**.

> **Current Release (`v3.0`):** Active development is ongoing. If you run into any bugs or have feature requests, please open an issue in the [Issues](../../issues) section.

---

## 📸 Showcase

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
* 🐛 **Bug fixes:** Fixed playback, UI, and stability issues reported since v2.0.

### 🎛️ Hybrid Playback Engine, Hi-Res FLAC & AudioFX
* **Dual-Engine & Lossless Routing:** Seamlessly routes local audio files, **Hi-Res FLAC** streams, SoundCloud streams, and Audius tracks through **AndroidX Media3 (`ExoPlayer`)** with chunked streaming and automatic network stall recovery, while routing YouTube Music tracks through an optimized, pre-warmed Chromium audio engine.
* **Smart Adaptive Stream Cache:** Intelligent disk caching with adaptive storage limits, stable CDN keys, and self-healing recovery for corrupt cache entries.
* **Data-Saver Network Filtering:** Switches away from lossless FLAC on metered data and blocks unnecessary images, fonts, ads, and telemetry beacons during online playback—cutting bandwidth usage by over 70%.
* **Stream URL Prefetching:** Background `N+2` stream resolution for upcoming tracks to ensure near-instant track transitions.
* **Built-in AudioFX, DSP & Playback Tools:** Hardware-backed multi-band Equalizer with presets, Bass Boost, Virtualizer (Surround Sound), custom **DSP Audio Processor**, **Loudness Normalization**, **Gapless / Crossfade**, **Speed & Pitch controls**, and a **Sleep Timer**.
* **Android Auto, Widget & Voice Control:** Full **Android Auto** media library support, a **Home Screen Widget**, Google Assistant `"Play ..."` intent support, lock-screen artwork, audio output routing (Speaker / Bluetooth), and headset button controls.

### 🌐 Multi-Source Catalog, Song Radar & Share-to-Play
* **YouTube Music, SoundCloud & Audius:** Songs-only search filtering (`WEB_REMIX`), automatic *Up-Next* continuous radio queues (`RDAMVM`), SoundCloud track/remix search (with automatic `client_id` rotation), and free independent music on Audius.
* **Share-to-Play from TikTok & Instagram:** Send any song directly from TikTok or Instagram via the Android **Share** button and start listening inside FakayaaTunes without copying links.
* **Spotify & YouTube Playlist Importer:** Import playlists directly from **Spotify** or **YouTube / YouTube Music** links with automatic track matching.
* **Song Radar & Voice Search:** Built-in microphone **Song Recognition** (`SongRecognizer`) to identify songs playing around you with live mascot reactions, plus in-app **Voice Search**.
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

### 🐛 Bug Fixes & Stability Improvements (vs v2.0)
* Fixed version reporting so v3.0 builds always display the correct version number and stop prompting to re-update.
* Fixed a crash when filtering the Library carousel with search queries (`VinylCarousel` index bounds).
* Fixed category chips overflowing over the vinyl disc area and improved two-pane alignment in landscape mode.
* Fixed soft keyboard overlap on modal frosted-glass dialogs (`Create Playlist`, `Tag Editor`, `Download Destination`).
* Hardened stream cache self-healing, network stall recovery, and release build stability.

---

## 📥 Download & Installation

<div align="center">
  <table>
    <tr>
      <th align="center">GitHub Releases</th>
      <th align="center">Obtainium (Auto-Updates)</th>
      <th align="center">GitHub Actions (CI)</th>
      <th align="center">Release Status</th>
    </tr>
    <tr>
      <td align="center">
        <a href="https://github.com/Xtrizer/FakayaaTunes/releases">
          <img src="https://img.shields.io/badge/GITHUB%20RELEASES-DOWNLOAD%20APK-6f42c1?style=for-the-badge&logo=github" alt="GitHub Releases" />
        </a>
      </td>
      <td align="center">
        <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/Xtrizer/FakayaaTunes">
          <img src="https://img.shields.io/badge/OBTAINIUM-ADD%20REPO-5B21B6?style=for-the-badge" alt="Add to Obtainium" />
        </a>
      </td>
      <td align="center">
        <a href="https://github.com/Xtrizer/FakayaaTunes/actions">
          <img src="https://img.shields.io/badge/WORKFLOW%20CI-LATEST%20BUILD-0969da?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
        </a>
      </td>
      <td align="center">
        <img src="https://img.shields.io/badge/CHANNEL-V3.0%20STABLE-16A34A?style=for-the-badge" alt="v3.0 Stable" />
      </td>
    </tr>
  </table>
</div>

### With Obtainium
Tap the **Obtainium** badge above on your Android phone, or add `https://github.com/Xtrizer/FakayaaTunes` directly inside Obtainium to receive automatic updates as soon as new releases are published.

### Verify Your Download
To verify the integrity and signing certificate of any downloaded APK locally:

```bash
apksigner verify --print-certs FakayaaTunes-v3.0.apk
```

### Building from Source

```bash
git clone [https://github.com/Xtrizer/FakayaaTunes.git](https://github.com/Xtrizer/FakayaaTunes.git)
cd FakayaaTunes
./gradlew assembleRelease
# Built APK will be located at: app/build/outputs/apk/release/
```

*Prerequisites: Android Studio, JDK 17, Android SDK 35 (`minSdk 26`, `targetSdk 35`).*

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

* **No music is hosted:** FakayaaTunes has no servers hosting copyrighted audio files. It plays local files stored on your device and connects directly to third-party sources from your phone.
* **Independent client:** FakayaaTunes is **not affiliated with, endorsed, or sponsored by Google LLC, YouTube Music, Spotify AB, SoundCloud Global Limited & Co. KG, TikTok, Instagram, or Audius Inc.** All trademarks, service marks, and content belong to their respective owners.
* **Personal use:** This application is provided free of charge under GPLv3 for personal, non-commercial use only.

---

<div align="center">

Crafted with ❤️ and attention to every frame. Enjoy the music! 🎶

</div>
