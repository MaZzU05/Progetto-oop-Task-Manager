English | [Italiano](README.it.md)

# Agenda++

[![C++17](https://img.shields.io/badge/C%2B%2B-17-blue.svg)](https://en.wikipedia.org/wiki/C%2B%2B17)
[![Qt](https://img.shields.io/badge/Qt-5%20%7C%206-41CD52.svg)](https://www.qt.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Desktop task manager and university academic record tracker written in C++17 with Qt Widgets.  
Developed for the Object-Oriented Programming course (*Programmazione ad Oggetti*, BSc in Computer Science, University of Padua).

## Overview

Agenda++ organizes daily activities alongside university exam tracking:

- **Activity management:** supports appointments, deadlines with subtasks, university exams, and recurring sports sessions, each with priority levels, tags, completion status, and polymorphic urgency rules.
- **Multiple views:** list view (`VistaElenco`), monthly/daily calendar view (`VistaCalendario`), activity detail and edit panels (`VistaDettaglio`, `VistaEdit`), and academic record view (`VistaLibretto`).
- **Academic record (`Libretto`):** tracks passed, failed, and upcoming exams, computing completed and remaining CFU credits, weighted average, and expected graduation score.
- **Filtering and persistence:** supports conjunctive multi-criteria filtering and JSON import/export (`data/test_agenda.json` provides a sample dataset).

## Architecture

The codebase keeps the domain model (`modello/`) independent from the presentation layer (`gui/`):

- **Activity hierarchy:** `Attivita` is the abstract base class extended by `Appuntamento` (venue, in-person flag, participants), `Scadenza` (advance notice days, checklist of `SottoTask` items), `Esame` (CFU credits, grade, honors, venue, instructors), and `Sport` (venue, start date, weekly recurrence via `Qt::DayOfWeek`).
- **Visitor pattern:** `ActivityVisitorInterface` and `ConstActivityVisitorInterface` separate type-specific operations from the domain hierarchy. They are implemented by `CardActivityVisitor` and `CardEditActivityVisitor` for dynamic widget/form creation, and by `JsonSaverVisitor` for JSON serialization.
- **Observer pattern:** `Gestore` owns the activity collection and active filter state, notifying registered `GestoreObserverInterface` views (`VistaElenco`, `VistaCalendario`, `VistaLibretto`, `BarraLateraleWidget`) whenever data changes.
- **Composite filters:** `AbstractFilter` defines the predicate interface, while `FiltroCongiuntivo` combines concrete filters (`FiltroNome`, `FiltroData`, `FiltroMeseAnno`, `FiltroAnno`, `FiltroAnnoCreazione`, `FiltroPriorita`, `FiltroTag`, `FiltroTipo`, `FiltroCompletate`, `FiltroUrgente`) under logical AND.

## Repository Structure

```text
.
├── Agenda++.pro                  # QMake project configuration
├── LICENSE                       # MIT License
├── README.md                     # Documentation (English)
├── README.it.md                  # Documentation (Italian)
├── main.cpp                      # Application entry point
├── resources.qrc                 # Qt resource manifest (icons and QSS stylesheet)
├── data/
│   └── test_agenda.json          # Sample dataset
├── docs/
│   └── Relazione_Pao_Mazzurana.pdf  # Project technical report (Italian)
├── gui/
│   ├── Card/                     # Activity display/edit cards and UI visitors
│   ├── assets/                   # Icons and stile.qss stylesheet
│   └── ...                       # MainWindow and view widgets
└── modello/
    ├── Filtri/                   # AbstractFilter, FiltroCongiuntivo, and concrete filters
    └── ...                       # Domain entities, Gestore, Libretto, Visitor interfaces
```

## Building and Running

### Prerequisites

- C++17-compatible compiler (`clang++` or `g++`)
- Qt 5 or Qt 6 (`core`, `gui`, `widgets` modules)
- `qmake` and `make`, or Qt Creator

### Qt Creator

1. Open `Agenda++.pro` in Qt Creator.
2. Select a configured Desktop Qt kit.
3. Build and run the project.

### Command Line

From the repository root:

```bash
qmake Agenda++.pro
make
```

Run the compiled binary:

- **Linux:** `./Agenda++`
- **macOS:** `open Agenda++.app`

To inspect the application with pre-populated data, load `data/test_agenda.json` from the File menu.

## Author and License

- **Author:** Francesco Mazzurana ([GitHub](https://github.com/MaZzU05))
- **License:** Distributed under the [MIT License](LICENSE).
