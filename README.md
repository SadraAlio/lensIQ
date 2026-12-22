# LensIQ 🔍
### Android Image Classification App

LensIQ is an Android app that captures camera frames with CameraX and classifies them using ML Kit image labeling and object detection. It displays a label, confidence score, category and suggested related items.

---

## Status

- Builds successfully with Gradle (`./gradlew assembleDebug`).
- Verified on an Android 14 emulator: the app launches, analyses camera frames and opens the result screen after a scan.
- Uses ML Kit's generic image-labeling and object-detection models. It does not include a custom product-recognition model or TensorFlow Lite.
- Label accuracy depends on ML Kit and the scene; the related suggestions are static data from `suggestions.json`.

---

## What It Does

- Live camera preview using CameraX.
- Scan button triggers ML Kit image labeling and object detection.
- Shows label, confidence score, category and related suggestions.
- Tries a remote suggestions endpoint through Retrofit, then falls back to the bundled `assets/suggestions.json`.

---

## Tech Stack

| Component | Technology |
|---|---|
| Language | Kotlin |
| Camera | CameraX |
| ML | ML Kit Image Labeling and Object Detection |
| UI | Material Design 3 with some Compose dependencies configured |
| Build | Gradle 8.13, Android Gradle Plugin 8.13.2 |

---

## Getting Started

```bash
git clone https://github.com/SadraAlio/lensIQ.git
```

Open in Android Studio, sync Gradle, and run on a physical device or emulator with camera support.

**Requirements:**
- Android 8.0+ (API 26+)
- Android Studio Hedgehog or later
- Android SDK 34; build-tools 35.0.0 used for verification
- JDK 17 for the command-line build

---

## About

Built by [Sadra Saraei](https://www.linkedin.com/in/sadra-saraei) as a learning and portfolio project exploring Android, CameraX and ML Kit.

Open to feedback and entry-level IT support opportunities. [Let's talk →](https://www.linkedin.com/in/sadra-saraei)
