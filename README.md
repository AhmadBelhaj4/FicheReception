<div align="center">
  <img src="assets/images/icon.png" alt="Fiche Topo Icon" width="110" />
  <h1>Fiche Topo — Fiche de Réception Topographique</h1>
  <p>
    <strong>Mobile field application for topographic leveling, elevation control, multi-project management, and official A4 PDF reception sheet generation.</strong>
  </p>

  <p>
    <a href="https://github.com/AhmadBelhaj4/FicheReception/releases">
      <img src="https://img.shields.io/badge/Android-Download%20APK-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Download Android APK" />
    </a>
    <img src="https://img.shields.io/badge/Expo-SDK%2058-000020?style=for-the-badge&logo=expo&logoColor=white" alt="Expo SDK 58" />
    <img src="https://img.shields.io/badge/React%20Native-0.88-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React Native 0.88" />
    <img src="https://img.shields.io/badge/TypeScript-6.0-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
    <a href="LICENSE">
      <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge" alt="MIT License" />
    </a>
  </p>
</div>

---

## Overview

**Fiche Topo** is an offline-first Expo / React Native mobile app built for surveyors, site engineers, and civil works teams. It replaces paper field books with a guided 4-step workflow that computes leveling elevations in real time, flags out-of-tolerance deviations, and exports pixel-faithful **A4 portrait PDF** *Fiches de Réception Topographique* ready to share from the job site.

---

## Download Android APK

> **Latest Build:** `v1.0.0` (Android APK — `com.ahmadbelhaj.fichetopo`)

- **GitHub Releases (recommended):** [Download `Fiche-Topo-v1.0.0.apk`](https://github.com/AhmadBelhaj4/FicheReception/releases/latest/download/Fiche-Topo-v1.0.0.apk) · [All Releases](https://github.com/AhmadBelhaj4/FicheReception/releases)
- **EAS Build Artifact (temporary, expires Dec 17, 2026):** [Direct EAS APK](https://expo.dev/artifacts/eas/_4XjO06f4d0rvFXTw31F6fpFM4l5HpR6DYCeJ7rVHRQ.apk)

### Install on Android
1. Download the `.apk` file on your Android device.
2. Open the downloaded file and allow installation from unknown sources if prompted.
3. Launch **Fiche Topo** — all project data is stored locally on your device.

---

## Key Features

### 4-Step Field Survey Workflow
1. **Header (`En-tête`)** — Configure institutional header lines, reception number, `V` number, date picker, and intervention type.
2. **Reference (`Référence`)** — Enter the benchmark (`Repère`), altitude (`ALT`), and back-sight reading (`Lecture arrière`) to automatically compute the Height of Instrument (`P.C. = ALT + Lecture arrière`).
3. **Profiles (`Profils`)** — Add, edit, duplicate, or delete cross-section profiles with up to 5 staff readings (`D1`, `D2`, `Axe`, `G1`, `G2`), theoretical project elevation (`Cote Projet`), distance, cross-slope (`Dévers`), and observations:
   - Automatic computation of `Cote Pratique = P.C. − Lecture Avant` and `Différence = Cote Projet − Cote Pratique` (rounded to the millimetre).
   - Live sanity checks for negative or implausible readings/differences.
   - Real-time conformity indicator (`✓` / `⚠`) against your configured tolerance threshold.
4. **Preview & PDF Export (`Aperçu & Export`)** — Attach custom logos (*Maître d'Ouvrage*, *Entreprise*, *Bureau de Contrôle*), inspect the rendered document in an in-app preview, and export/share a crisp **A4 portrait PDF** (5 profiles per page with embedded *Liberation Serif* and *Carlito* fonts).

### Multi-Project Management & Backups
- **Mes Chantiers Dashboard** — Create, open, rename, archive/unarchive, and delete construction projects (`En cours`, `Validé`, `Archivé`).
- **JSON Backup & Restore** — Export all projects at once (`Exporter tout`), export a single project directly from its card (`📤`), and re-import `.json` backups (`Importer`).

### Customization & Appearance
- **Adaptive Themes** — Switch between **System**, **Light**, and **Dark** modes.
- **Configurable Tolerance** — Adjust the acceptance tolerance threshold (default `±2 cm` / `0.02 m`).

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Framework** | Expo SDK 58, Expo Router, React Native 0.88, React 19, TypeScript |
| **UI & Styling** | HeroUI Native, Tailwind CSS v4, Uniwind, React Native Reanimated |
| **State & Storage** | Zustand v5 (`persist`), AsyncStorage (debounced persistence + foreground flush) |
| **PDF & File I/O** | `expo-print`, `expo-sharing`, `expo-file-system`, `expo-document-picker`, `expo-image-picker`, `react-native-webview` |
| **Testing & QA** | Node native test runner (`node --test`), TypeScript (`tsc --noEmit`), Expo ESLint |

---

## Getting Started (Development)

### Prerequisites
- Node.js 20+ (with `--experimental-strip-types` support for running TypeScript unit tests directly, e.g. Node 22.6+)
- npm
- Expo Go or an Android/iOS development build

### Installation & Run
```bash
# 1. Clone the repository
git clone https://github.com/AhmadBelhaj4/FicheReception.git
cd FicheReception

# 2. Install dependencies
npm install

# 3. Start the Expo development server
npx expo start
```

### Quality Checks
```bash
# Typecheck
npx tsc --noEmit

# Lint
npx expo lint

# Unit tests (survey calculation & tolerance logic)
npm test
```

### Building an Android APK with EAS
```bash
npx eas-cli@latest build --platform android --profile preview
```

---

## Project Structure

```text
FicheReception/
├── app/                      # Expo Router screens
│   ├── (tabs)/               # Main tab navigator (Step 1: Header)
│   ├── reference.tsx         # Step 2: Benchmark & P.C. calculation
│   ├── profiles.tsx          # Step 3: Profile list
│   ├── profile-edit.tsx      # Step 3: Profile readings & conformity editor
│   ├── preview.tsx           # Step 4: Logos, summary & PDF generation
│   ├── pdf-preview.tsx       # In-app WebView A4 preview
│   ├── projects.tsx          # "Mes Chantiers" multi-project & backup dashboard
│   └── settings.tsx          # Theme & tolerance settings
├── components/               # Reusable UI components & intro splash
├── src/
│   ├── assets/               # Embedded PDF fonts, glyph metrics & default logos
│   ├── hooks/                # Theme hook
│   ├── store/                # Zustand stores (active project, projects list, settings)
│   ├── theme/                # Light/dark color palettes
│   ├── types/                # TypeScript domain models
│   └── utils/                # Leveling calculations, PDF HTML builder, date/HTML helpers & tests
├── assets/                   # App icons, splash screens & fonts
├── scripts/                  # Font subsetting & PDF asset generator (build-fiche-assets.py)
├── app.json                  # Expo app configuration
└── eas.json                  # EAS Build profiles (preview APK)
```

---

## License

This project is licensed under the [MIT License](LICENSE).
