# Ruiword Player

A JioHotstar-style Android streaming app for **public domain cinema**, built with
React Native (TypeScript). It streams and downloads movies, cartoons and vintage
TV straight from the **Internet Archive** — no API key, no backend, no re-hosting
of media.

- App name: **Ruiword Player**
- Package / applicationId: `com.ruiword.player`
- Builds: **APK** (`assembleRelease`) and **AAB** (`bundleRelease`)

---

## 1. What it does

| Area | Implementation |
| --- | --- |
| Catalogue | `https://archive.org/advancedsearch.php?output=json` |
| Licence filter | `licenseurl:(*publicdomain*)` on every query |
| Poster / banner | `https://archive.org/services/img/{identifier}` with a branded fallback |
| Stream + download | `https://archive.org/download/{identifier}/{mp4}` (file resolved from `/metadata/{identifier}`) |
| Player | `react-native-video` (ExoPlayer on Android): play/pause, ±10 s, seek bar, 0.5×–2× speed, landscape |
| Offline | `react-native-blob-util` streams the MP4 into app-private storage; records kept in AsyncStorage |
| UI | Dark `#0F1014` canvas, blue `#2F6BFF` + gold `#F5C518` accents |

Screens: **Home** (auto-sliding hero carousel + horizontal category rows),
**Search** (debounced real-time search + genre chips), **Details** (banner, year,
runtime, licence badge, stream/download), **Player** (custom controls),
**Downloads** (live progress bars + offline playback).

### Data flow

```
advancedsearch.php  ──► Movie[] (identifier, title, year, licence, poster)
        │
        ▼
/metadata/{identifier} ──► files[] ──► pickMp4File() ──► h.264/MPEG4 file name
        │
        ▼
/download/{identifier}/{file} ──► ExoPlayer (stream)  or  blob-util (offline)
```

---

## 2. Requirements

- Node 18+ and npm
- JDK 17 (bundled with Android Studio)
- Android SDK Platform 34, Build-Tools 34.0.0, NDK 26.1.10909125
- `ANDROID_HOME` set, plus `android/local.properties` pointing at the SDK
  (`sdk.dir=/path/to/Android/Sdk`) — created automatically by Android Studio

```bash
npm install
```

---

## 3. Run on a device or emulator

```bash
npm start                 # Metro bundler
npm run android           # debug build + install
```

---

## 4. Build the APK

```bash
cd android
./gradlew assembleRelease
# -> android/app/build/outputs/apk/release/app-release.apk
```

## 5. Build the AAB (Play Store)

```bash
cd android
./gradlew bundleRelease
# -> android/app/build/outputs/bundle/release/app-release.aab
```

Both tasks fall back to the debug signing key when no release keystore is
supplied, so you get an installable artefact immediately.

Pass `-Pruiword.minify=false` to build without R8 — useful for a fast CI build
or when tracking down a minification problem:

```bash
./gradlew assembleRelease -Pruiword.minify=false
``` **Sign with your own
upload key before publishing** — a debug-signed AAB is rejected by Google Play.

### Create and wire a release keystore

```bash
keytool -genkeypair -v -storetype PKCS12 -keystore ruiword-release.keystore \
  -alias ruiword -keyalg RSA -keysize 2048 -validity 10000
```

Then pass it to Gradle (values in `android/keystore.properties.example`):

```bash
cd android
./gradlew bundleRelease \
  -PRUIWORD_STORE_FILE=/absolute/path/ruiword-release.keystore \
  -PRUIWORD_STORE_PASSWORD=**** \
  -PRUIWORD_KEY_ALIAS=ruiword \
  -PRUIWORD_KEY_PASSWORD=****
```

Keep the keystore and passwords out of version control (`.gitignore` already
excludes `*.keystore`).

### Build both files on GitHub, with no local setup

`.github/workflows/android-release.yml` builds the APK and the AAB on a standard
GitHub runner:

1. Push this project to a GitHub repository (the workflow file must be included).
2. Open **Actions → Android release (APK + AAB) → Run workflow**.
3. When it turns green, open the run and download `ruiword-player-apk` and
   `ruiword-player-aab` from the **Artifacts** section.

To sign with your own key, add four repository secrets
(`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`); without
them the build falls back to the debug key.

---

## 6. Android configuration shipped in this repo

- `android/app/src/main/AndroidManifest.xml` — `INTERNET`,
  `ACCESS_NETWORK_STATE`, `WAKE_LOCK`, `WRITE_EXTERNAL_STORAGE`
  (`maxSdkVersion=28`), `READ_EXTERNAL_STORAGE` (`maxSdkVersion=32`),
  `READ_MEDIA_VIDEO`, `POST_NOTIFICATIONS`
- `android/app/build.gradle` — applicationId, versionCode/versionName, release
  signing, R8 + resource shrinking, ProGuard rules for ExoPlayer/blob-util
- `app.json` — display name, package, version, permission list
- Adaptive icon: `res/mipmap-anydpi-v26/ic_launcher.xml` +
  `drawable/ic_launcher_foreground.xml` + legacy PNGs in five densities
- Splash: `res/drawable/background_splash.xml` + `drawable-nodpi/splash_logo.png`
  applied through `SplashTheme`, swapped for `AppTheme` in `MainActivity.onCreate`
- Gradle 8.6 wrapper committed (`android/gradlew`, `gradle/wrapper/`)

---

## 7. Project layout

```
src/
  App.tsx                     navigation shell + download hydration
  theme.ts                    colours, spacing, radii, typography
  lib/archive.ts              API endpoints, query builder, .mp4 picker, mapping
  lib/query.ts                search-screen Lucene query builder
  lib/format.ts               duration / bytes / clock formatters
  lib/cache.ts                TTL cache on AsyncStorage (offline paint)
  downloads/DownloadManager.ts blob-util download engine + persistence
  hooks/useDownloadAction.ts  resolve MP4 then start a download
  components/                 HeroCarousel, CategoryRow, MovieCard, Poster, Scrim, buttons
  screens/                    Home, Search, Details, Player, Downloads
  navigation/                 root stack + bottom tabs + route types
  test/archive.test.ts        unit tests for the pure helpers
android/                      native Android project (APK + AAB)
```

---

## 8. Tests and type checking

```bash
npm run typecheck   # tsc --noEmit over src/
npm test            # compiles the pure helpers and runs the assertions
```

`npm test` covers URL construction (including encoding), the `.mp4` picker
(h.264 vs 512 kb derivative, private files, non-MP4 files), runtime/size
parsing, licence labelling, the Lucene query builder and the formatters.

---

## 9. Behaviour notes

- **Strict filter with a safety net.** Every query asks for
  `licenseurl:(*publicdomain*)`. A few public-domain collections have items
  without a licence tag, so if a category or a search returns zero rows the app
  retries once inside the same public-domain collections and says so on screen
  (search shows a gold notice; categories simply fall back).
- **Downloads are app-private.** Files live in
  `DocumentDir/ruiword/{identifier}.mp4`, which needs no storage permission on
  Android 10+ and is removed with the app.
- **Pause restarts the file.** The CDN does not support ranged resume through
  blob-util's fetch, so a paused download is removed and restarted on resume.
  The record, title and poster are kept.
- **Interrupted downloads** are marked paused on the next launch, and completed
  records whose file has disappeared are flagged.
- **Offline browsing** shows the last cached catalogue when the network is down.
- Only items with an h.264/MPEG-4 file are playable or downloadable; the app
  tells the user when an item has none.

---

## 10. Legal

Ruiword Player only queries collections and licences that mark items as public
domain (Public Domain Mark 1.0 / CC0). It links to the Internet Archive's own
CDN and never re-hosts media. Archive.org's terms still apply, and copyright
status varies by country — check a title's licence before redistributing it.
