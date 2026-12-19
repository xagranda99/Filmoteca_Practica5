# Filmoteca — Native Android Film Library

![Kotlin](https://img.shields.io/badge/Kotlin-Android-purple) ![Material Design](https://img.shields.io/badge/UI-Material%20Design-blue) ![Gradle](https://img.shields.io/badge/Build-Gradle%20KTS-green) ![Status](https://img.shields.io/badge/Status-Portfolio%20Project-success)

> A native Android app in **Kotlin** to browse, add, edit, and bulk-delete movies — with multi-selection, contextual `ActionMode`, and a Material Design interface.

## Overview

**Filmoteca** is an Android application for managing and exploring a personal movie collection. Users can view films with title, director, and artwork; add new titles; edit existing entries; and select multiple movies at once to perform bulk actions such as deletion, all through an intuitive, modern interface.

## Features

- 🎬 **Movie list** — title, director, and representative image for each film
- ☑️ **Multi-selection** — select several movies at once for bulk actions
- 🗑️ **Bulk delete** — remove selected films through a contextual action bar
- ➕ **Add & edit** — create new entries and update existing film data
- 🧭 **Intuitive navigation** — toolbar navigation back to the main screen from anywhere
- 🎨 **Material Design UI** — friendly, modern Android components

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Kotlin |
| Platform | Android (native) |
| UI | Material Design, `ListView`, Toolbar, `ActionMode` |
| Build | Gradle (Kotlin DSL), Gradle Wrapper |
| IDE | Android Studio |

## Architecture

```mermaid
flowchart TD
    A[FilmListActivity] --> B[FilmAdapter]
    B --> C[ListView - movie rows]
    A --> D[ActionMode - multi-selection]
    D --> E[Bulk actions: delete]
    A --> F[Add / Edit film screens]
    F --> G[Film model]
    G --> B
    B --> H[SparseBooleanArray - selection state]
```

The list screen owns the UI, `FilmAdapter` renders rows and tracks selection state with a `SparseBooleanArray` plus a `toggleSelection` helper, and `ActionMode` provides the contextual menu for bulk operations. Add/edit flows update the `Film` model and refresh the adapter.

## Screenshots

> 📸 **Screenshot placeholders** — replace the paths below with real captures in a `docs/screenshots/` folder.

| Movie list | Multi-selection | Add / Edit film |
|---|---|---|
| `docs/screenshots/list.png` | `docs/screenshots/selection.png` | `docs/screenshots/edit.png` |
| _Coming soon_ | _Coming soon_ | _Coming soon_ |

## Getting Started

### Prerequisites

- **Android Studio** (latest stable)
- Android SDK / an emulator or physical device

### Run locally

```bash
git clone https://github.com/xagranda99/Filmoteca_Practica5.git
cd Filmoteca_Practica5
```

Open the project in Android Studio, let Gradle sync, then run the `app` configuration on an emulator or device. From the command line you can also build with `./gradlew assembleDebug`.

## Project Structure

```text
Filmoteca_Practica5/
├── app/                    # Android application module (Kotlin source & resources)
├── gradle/                 # Gradle wrapper configuration
├── build.gradle.kts        # Root build script (Kotlin DSL)
├── settings.gradle.kts     # Project settings
└── gradlew / gradlew.bat   # Gradle wrapper scripts
```

## Engineering Notes & Troubleshooting

Key issues solved while building this project:

1. **Options menu not showing in `FilmListActivity`** — verified `menu_action_mode.xml` lived in `res/menu`, that `onCreateOptionsMenu` inflated it correctly, and implemented `ActionMode` for multi-selection actions.
2. **Multi-selection not working** — added selection logic to `FilmAdapter` using a `SparseBooleanArray`, plus a `toggleSelection` method to select/deselect items reliably.
3. **“0 selected” counter** — fixed how selected films were counted in `ActionMode` and updated its title on every selection change.
4. **Delete not removing rows** — corrected `remove(film: Film)` to remove from the adapter's internal list, with an existence check before removal.
5. **Oversized toolbar back icon** — adjusted scaling (`android:scaleType="fitCenter"`) and optimized the drawable resource size.
6. **Selection lost on back navigation** — addressed preserving the selected-movies state when using the toolbar back button.

## Roadmap

- [ ] Add real screenshots and a short demo GIF
- [ ] Persist the collection with Room
- [ ] Migrate the list to `RecyclerView` and explore Jetpack Compose
- [ ] Add unit/UI tests

## Author

**Xavier Granda Paz** — [@xagranda99](https://github.com/xagranda99)

## License

Educational / portfolio project. No license file is included; please contact the author before reuse.
