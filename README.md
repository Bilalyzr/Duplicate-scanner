<div align="center">

# CleanSweep

**An offline-first Android storage scanner, exact-duplicate finder, junk cleaner, and explainable deletion recommender for Android 10 and newer.**

[![Platform](https://img.shields.io/badge/Platform-Android%2010%2B%20(API%2029%2B)-3DDC84?logo=android&logoColor=white)](https://github.com/Bilalyzr/d-scan)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.4.21-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white)](https://developer.android.com/compose)
[![Offline First](https://img.shields.io/badge/Network-Zero%20Internet%20Permission-critical)](docs/ARCHITECTURE.md)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#-contributing)

[**Architecture Docs**](docs/ARCHITECTURE.md) · [**Report Bug**](https://github.com/Bilalyzr/d-scan/issues/new?labels=bug) · [**Request Feature**](https://github.com/Bilalyzr/d-scan/issues/new?labels=enhancement)

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Build & Environment Notes](#build--environment-notes)
- [Usage](#-usage)
- [Project Structure](#-project-structure)
- [Testing](#-testing)
- [Deployment](#-deployment)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [License](#-license)
- [Contact](#-contact)
- [Acknowledgments](#-acknowledgments)

---

## 🔍 Overview

### The Problem
Android devices accumulate hidden storage bloat over time—duplicate downloads, leftover APK installers, empty directories, stale temporary files, and redundant media copies. Most cleaner apps either operate as black boxes that risk deleting important originals or require internet access and telemetry permissions that compromise user privacy.

### The Solution
**CleanSweep** scans device storage completely on-device using a 3-stage duplicate hashing pipeline and rule-based junk detectors, pairing every deletion recommendation with explainable confidence scores and reason codes. Files are never permanently erased on first action—they move to a 30-day **Safe Trash** with full restore support and a user-managed **Whitelist**.

### Highlights & Guarantees
- 🔒 **100% Offline by Construction** — `android.permission.INTERNET` is stripped in the manifest and enforced by an automated `ManifestPrivacyTest` that fails the build if network permission is ever added.
- 🛡 **Zero-Risk Cleanup** — Original Lock heuristics protect canonical files, and Safe Trash holds deleted items for 30 days with one-tap restoration.
- 📱 **8 Complete Material 3 Screens** — Onboarding & storage disclosure, Dashboard, Scan Progress, Suggestions Hub, Duplicate Group comparison, File Preview (image, video/audio, PDF), Safe Trash, and Settings & Exclusions.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🔍 **3-Stage Duplicate Pipeline** | Incremental file walker + streaming hash stages (`Size` → `Partial Hash` → `Full Hash`) with configurable concurrency |
| 🧹 **Junk & Bloat Detectors** | Identifies empty folders, orphaned APKs, temporary/cache artifacts, and stale files with explainable `reason_codes` |
| 🔐 **Original Lock Policy** | Automatically protects primary copies using location heuristics and supports manual locking per file |
| 🗑 **Safe Trash (30-Day Bin)** | Moves files to an isolated trash manifest with automatic 30-day purge scheduling via WorkManager and instant restore |
| 🛡️ **Whitelist & Exclusions** | Exclude specific folders or path patterns from scans and suggestions |
| 👁 **Built-in File Preview** | Inspect images (Coil 3), audio/video (Media3 ExoPlayer), and PDFs before committing to deletion |
| 🎨 **Material 3 & Dynamic Color** | Adaptive UI supporting Android 12+ dynamic color palettes and user-selectable themes |
| 🕵️ **Strict Privacy Guard** | Excludes all app data from Android backups (`backup_rules.xml`, `data_extraction_rules.xml`) and forbids `INTERNET` permission |

---

## 🛠 Tech Stack

| Layer | Technologies |
|---|---|
| **UI & Navigation** | Kotlin `2.4.21`, Jetpack Compose (BOM `2026.11.01`), Material 3, Navigation Compose |
| **Media & Previews** | Coil 3 (`3.6.3`), AndroidX Media3 ExoPlayer (`1.11.1`) |
| **Architecture & DI** | Clean Architecture (`ui` → `domain` ← `data`), Hilt (`2.60.1`), Kotlin Coroutines (`1.11.0`) |
| **Persistence** | Room (`2.8.5`) with exported schemas, DataStore Preferences (`1.3.0`) |
| **Background Work** | WorkManager (`2.12.0`) with `@HiltWorker` for background scans and trash purge scheduling |
| **Build & Tooling** | Android Gradle Plugin (`9.2.1`), Gradle (`9.4.1`), KSP (`2.3.14`), JDK 17 Toolchain |
| **Testing** | JUnit 4, Robolectric (`4.18.1`), Kotlinx Coroutines Test, WorkManager Testing, Espresso |

---

## 🏗 Architecture

```mermaid
flowchart LR
    UI["UI Layer<br/>(8 Compose Screens + ViewModels)"] --> Domain["Domain Layer<br/>(Pure Kotlin: Engine, Safe Trash, Whitelist)"]
    Data["Data Layer<br/>(Room DB, DataStore, Android Adapters)"] --> Domain
    Data --> Storage["Device Storage<br/>(Scoped / All Files Access)"]
    Data --> WM["WorkManager<br/>(Background Scans & 30-Day Purge)"]
```

**Key design decisions:**
- **Pure Kotlin `domain` layer:** The scanning engine, confidence scorer, Original Lock policy, and Safe Trash rules have zero Android or Hilt dependencies. Platform capabilities reach them through repository and adapter interfaces, making core logic fast and deterministic to test on the JVM.
- **One-way dependency rule (`ui` → `domain` ← `data`):** ViewModels interact strictly with `domain.repository` interfaces, keeping Room entities and Android file APIs isolated from the UI.
- **Explainable suggestions (`reason_codes`):** Every suggested file stores the exact signals behind its confidence score so the UI can explain *why* a file is safe to delete without recomputing heuristics.
- **Manifest privacy enforcement:** Both `android.permission.INTERNET` and the default `androidx.work.WorkManagerInitializer` are explicitly removed in the manifest and verified by unit tests.

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the complete architectural breakdown.

---

## 🚀 Getting Started

### Prerequisites

- **JDK 17 or newer** (Gradle compiles with a pinned JDK 17 toolchain and downloads one if unavailable)
- **Android SDK** with accepted licenses (`compileSdk` 37.1, `targetSdk` 36, `minSdk` 29 / Android 10)
- **Android NDK** *(optional)* — needed only to strip native libraries in release builds

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/Bilalyzr/d-scan.git
cd d-scan

# 2. Configure your Android SDK path (if ANDROID_HOME is not set)
# Create or update local.properties with:
# sdk.dir=C:\\Users\\<YourUser>\\AppData\\Local\\Android\\Sdk

# 3. Build the debug APK
./gradlew assembleDebug
```

> On Windows, use `gradlew.bat` instead of `./gradlew`.

### Build & Environment Notes

| Item | Details |
|---|---|
| `compileSdk` 37.1 | Required by Compose `1.13`; AGP `9.2.1` emits a version notice (tested up to `37.0`), which is expected and safe. |
| Manifest Merger Notes | Removal notices for `INTERNET` and `WorkManagerInitializer` are intentional privacy/DI guards. |
| Windows JVM Tests | Creating symlinks in `StoragePathsTest` requires Developer Mode or an elevated shell (otherwise 2 tests are skipped, not failed). |
| Robolectric Runtime | First unit test run downloads ~200 MB of Android runtime artifacts into `~/.m2`. |

---

## 💻 Usage

### Build Variants & Common Commands

```bash
./gradlew assembleDebug                   # Build debug APK
./gradlew assembleRelease                 # Build release APK (R8 minified, unsigned)
./gradlew bundleRelease                   # Build release App Bundle (minified, unsigned)
./gradlew lintDebug                       # Run Android Lint checks
```

### App Workflow

1. **Onboarding:** Review the local-only storage disclosure and grant storage access.
2. **Dashboard & Scan:** Launch a full or selective storage scan and monitor live progress.
3. **Suggestions Hub:** Browse categorized findings (Exact Duplicates, Junk, Empty Folders) with confidence scores.
4. **Group & Preview:** Compare duplicate copies side-by-side, lock originals, or preview images, audio/video, and PDFs.
5. **Safe Trash:** Review deleted items within the 30-day retention window, restore files, or empty the bin.

---

## 📁 Project Structure

```
d-scan/
├── app/
│   ├── schemas/                          # Exported Room database schemas
│   └── src/
│       ├── main/java/com/cleansweep/app/
│       │   ├── CleanSweepApp.kt          # @HiltAndroidApp + WorkManager setup
│       │   ├── MainActivity.kt           # Single-activity Compose host
│       │   ├── di/                       # Hilt dependency injection modules
│       │   ├── domain/                   # Pure Kotlin models, repositories, scanner, trash, whitelist
│       │   ├── data/                     # Room DB, DAOs, DataStore, Android storage adapters
│       │   └── ui/                       # 8 Material 3 screens, navigation, shared clean components, theme
│       ├── test/                         # JVM unit tests (engine, ViewModels, Robolectric UI screenshots)
│       └── androidTest/                  # On-device instrumentation tests (SQLite, storage, Safe Trash)
├── docs/
│   └── ARCHITECTURE.md                   # Detailed architecture and design decisions
├── gradle/
│   └── libs.versions.toml                # Centralized dependency version catalog
├── build.gradle.kts
├── settings.gradle.kts
└── gradlew / gradlew.bat
```

---

## 🧪 Testing

```bash
./gradlew testDebugUnitTest               # Run all JVM unit tests (engine, ViewModels, Robolectric screens)
./gradlew compileDebugAndroidTestKotlin   # Compile on-device instrumentation tests
./gradlew connectedDebugAndroidTest       # Run on-device tests (requires connected device or emulator)
./gradlew lintDebug                       # Run Android Lint
```

> 📸 **Visual Snapshots:** Unit tests render screenshots of every screen via Robolectric into `app/build/screenshots/`.

**Current Verification Status:**
- All 4 implementation phases are complete and verified via JVM unit tests and Robolectric UI tests.
- On-device verification (`connectedDebugAndroidTest`, system permission flows, real SD card trash/restore, and media/PDF rendering on physical hardware) is pending a physical device or emulator run.

---

## 📦 Deployment

Release artifacts are built locally via Gradle:

```bash
./gradlew assembleRelease   # Outputs minified unsigned APK under app/build/outputs/apk/release/
./gradlew bundleRelease     # Outputs minified unsigned AAB under app/build/outputs/bundle/release/
```

Configure a signing keystore in `app/build.gradle.kts` before distributing to Google Play or sideloading release builds.

---

## 🗺 Roadmap

- [x] **Phase 1:** Project structure, Gradle setup, privacy manifest guard, Room schema & repositories
- [x] **Phase 2:** 3-stage duplicate hashing engine, incremental scanner, junk detectors, Original Lock & confidence scoring
- [x] **Phase 3:** Safe Trash manager (trash, restore, 30-day WorkManager purge, empty bin) & Whitelist manager
- [x] **Phase 4:** All 8 Material 3 Compose screens, ViewModels, and Robolectric UI test coverage
- [ ] Physical device / emulator verification (`connectedDebugAndroidTest` & media/PDF hardware testing)
- [ ] Near-duplicate documents, similar/blurry photos, old screenshots & messaging media detectors
- [ ] Smart storage alerts (low-space notifications & weekly summaries)
- [ ] Cleanup history log
- [ ] Integrated file browser and search (required for Play Console All Files Access declaration)

See [open issues](https://github.com/Bilalyzr/d-scan/issues) for the full list.

---

## 🤝 Contributing

Contributions are welcome! Here's how to get started:

1. Fork the repository
2. Create your feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes using [Conventional Commits](https://www.conventionalcommits.org/): `git commit -m "feat: add amazing feature"`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

---

## 📄 License

No license file is currently included in this repository. Contact the repository owner before redistributing or using this code in production.

---

## 📬 Contact

**Bilalyzr**

[![GitHub](https://img.shields.io/badge/GitHub-Bilalyzr-181717?style=flat&logo=github&logoColor=white)](https://github.com/Bilalyzr)
[![Email](https://img.shields.io/badge/Email-bunnyicon004%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:bunnyicon004@gmail.com)

Project Link: [https://github.com/Bilalyzr/d-scan](https://github.com/Bilalyzr/d-scan)

---

## 🙏 Acknowledgments

- [Jetpack Compose](https://developer.android.com/compose) & [Material 3](https://m3.material.io/)
- [Room](https://developer.android.com/training/data-storage/room), [Hilt](https://dagger.dev/hilt/), and [WorkManager](https://developer.android.com/topic/libraries/architecture/workmanager)
- [Coil 3](https://coil-kt.github.io/coil/) & [AndroidX Media3](https://developer.android.com/media/media3)
- [Robolectric](https://robolectric.org/) for fast JVM UI and storage testing

<div align="center">

⭐ **If you found this useful, consider giving it a star!** ⭐

</div>
