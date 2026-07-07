<div align="center">

# ⏳ ChronosSync — Age Calculator

**A beautifully designed, offline-first Android app that turns a simple birth date into a rich, glassmorphic story of time.**

![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Language](https://img.shields.io/badge/Kotlin-100%25-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![UI](https://img.shields.io/badge/Jetpack%20Compose-UI-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)
![Version](https://img.shields.io/badge/Version-2.0-00C7B7?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

</div>

---

## ✨ Overview

**ChronosSync** is a modern age calculator built entirely with **Jetpack Compose**. Enter any birth date and instantly get a beautifully animated breakdown of exact age, next birthday countdown, zodiac signs, and fun date facts — all wrapped in a **frosted glassmorphism UI** with a softly drifting animated gradient background.

Every calculation is stored locally (100% offline, no data leaves the device), so you can revisit, search, save, and manage your history at any time.

---

## 📱 Screens

| Screen | Description |
|---|---|
| 🧮 **Calculator** | Pick a birth date and instantly reveal a full, animated age breakdown |
| 🕘 **History** | A chronological log of every calculation, grouped by day (Today, Yesterday, ...) with quick search |
| 🔖 **Saved** | Bookmark meaningful calculations (birthdays, milestones, project dates) for quick access |
| 👤 **Profile** | Manage your own profile, toggle dark mode, and view app/about info |

---

## 🚀 Features

### 🎯 Precision Age Breakdown
- Exact age in **years, months, and days**
- Totals in **days, weeks, months, and hours** lived
- Day of the week you were born on

### 🎂 Birthday Intelligence
- **Next birthday countdown** — know exactly how many days remain
- Automatic handling of **leap-year birthdays** (Feb 29 → Feb 28 fallback logic)
- Leap year detection flag for birth years

### 🔮 Fun & Personal Insights
- ♈ **Western zodiac sign** with emoji
- 🐉 **Chinese zodiac sign** with emoji
- Calculate age as of **any target date**, not just today

### 🗂️ History & Organization
- Every calculation is automatically saved to a local **Room database**
- Entries grouped by date (Today / Yesterday / ...) with live record counts
- Full **search** across your calculation history
- **Save/bookmark** important entries for one-tap access from the Saved tab
- Delete individual entries or clear all history at once

### 🎨 Design & Experience
- **Glassmorphism UI** — frosted, translucent cards with soft blur and subtle glow
- **Animated gradient background** — slow-drifting colored orbs for a living, ambient feel
- Smooth **slide + fade transitions** between the input and result views
- Full **Dark Mode** support
- Custom **bottom navigation** with clear active-state highlighting
- Fully **offline** — no internet permission, no tracking, no ads

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Language | **Kotlin** |
| UI Toolkit | **Jetpack Compose** (Material 3) |
| Architecture | **MVVM** (ViewModel + UiState + unidirectional data flow) |
| Persistence | **Room** (local SQLite database) |
| Navigation | **Navigation Compose** |
| Async | **Kotlin Coroutines / StateFlow** |
| Date/Time | **java.time (LocalDate, Period, ChronoUnit)** |
| Min SDK | 26 (Android 8.0 Oreo) |
| Target SDK | 36 |

---

## 🏗️ Project Architecture

```
com.example.agecalculator
├── data/history/            # Room database, DAO, entity, type converters
├── domain/
│   ├── AgeCalculator.kt      # Core age & zodiac calculation logic
│   └── model/AgeResult.kt    # Immutable calculation result model
├── ui/
│   ├── calculator/           # Home screen — input + result flow
│   ├── history/              # Full calculation history
│   ├── saved/                # Bookmarked entries
│   ├── profile/              # User profile & app settings
│   ├── components/           # GlassCard, AnimatedBackground, BottomNavBar, etc.
│   ├── navigation/           # AppNavigation (NavHost + bottom nav routing)
│   └── theme/                # Color, Type, Theme (light/dark palettes)
└── MainActivity.kt
```

The app follows a clean **unidirectional data flow**: each screen has a dedicated `ViewModel` exposing an immutable `UiState` via `StateFlow`, with Compose screens rendering that state and forwarding user intents back up through callback lambdas.

---

## 📦 Getting Started

### Prerequisites
- Android Studio (Ladybug or newer recommended)
- JDK 17
- Android SDK 36

### Build & Run
```bash
git clone <your-repo-url>
cd AgeCalculator
./gradlew assembleDebug
```

Then open the project in Android Studio and run it on an emulator or physical device (API 26+).

---

## 🔒 Privacy

ChronosSync stores **all data locally on-device** using Room. There is no network access, no analytics, and no third-party data sharing — your calculation history stays completely private.

---

## 🗺️ Roadmap

- [ ] Widget support for home-screen birthday countdowns
- [ ] Export/import history (JSON/CSV)
- [ ] Custom notification reminders for upcoming birthdays
- [ ] Additional theming options (dynamic color / Material You)

---

## 👨‍💻 Developer

**Mustafizur Rahman**

---

<div align="center">

**v2.0** • Built with ❤️ using Kotlin & Jetpack Compose

</div>
