[English](README.md) | Italiano

# Agenda++

[![C++17](https://img.shields.io/badge/C%2B%2B-17-blue.svg)](https://en.wikipedia.org/wiki/C%2B%2B17)
[![Qt](https://img.shields.io/badge/Qt-5%20%7C%206-41CD52.svg)](https://www.qt.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Applicazione desktop per la gestione delle attività quotidiane e del libretto universitario, sviluppata in C++17 con Qt Widgets.  
Progetto realizzato per il corso di **Programmazione ad Oggetti** (Corso di Laurea in Informatica, Università degli Studi di Padova).

## Panoramica

Agenda++ integra la pianificazione degli impegni personali con il monitoraggio della carriera universitaria:

- **Gestione delle attività:** supporta appuntamenti, scadenze con sotto-attività, esami universitari e sessioni sportive ricorrenti, ciascuno dotato di priorità, tag, stato di completamento e regole polimorfe di urgenza.
- **Viste multiple:** vista a elenco (`VistaElenco`), calendario (`VistaCalendario`), pannelli di dettaglio e modifica (`VistaDettaglio`, `VistaEdit`) e vista del libretto (`VistaLibretto`).
- **Libretto universitario (`Libretto`):** tiene traccia degli esami superati, non superati e futuri, calcolando CFU conseguiti e mancanti, media ponderata e voto di laurea atteso.
- **Ricerca e persistenza:** supporta filtri combinabili e salvataggio/caricamento in formato JSON (`data/test_agenda.json` contiene un dataset di esempio).

## Architettura

Il progetto separa il modello di dominio (`modello/`) dall'interfaccia grafica (`gui/`):

- **Gerarchia delle attività:** `Attivita` è la classe base astratta da cui derivano `Appuntamento` (luogo, modalità in presenza, partecipanti), `Scadenza` (giorni di preavviso, checklist di `SottoTask`), `Esame` (CFU, voto, lode, sede, docenti) e `Sport` (luogo, data di inizio, ricorrenza settimanale tramite `Qt::DayOfWeek`).
- **Visitor Pattern:** `ActivityVisitorInterface` e `ConstActivityVisitorInterface` disaccoppiano le operazioni specifiche per tipo dalla gerarchia di dominio. Sono implementati da `CardActivityVisitor` e `CardEditActivityVisitor` per la costruzione dinamica di card e form, e da `JsonSaverVisitor` per la serializzazione JSON.
- **Observer Pattern:** `Gestore` mantiene la collezione delle attività e il filtro attivo, notificando le viste registrate tramite `GestoreObserverInterface` (`VistaElenco`, `VistaCalendario`, `VistaLibretto`, `BarraLateraleWidget`) a ogni variazione di stato.
- **Filtri compositi:** `AbstractFilter` definisce l'interfaccia del predicato; `FiltroCongiuntivo` combina più filtri concreti (`FiltroNome`, `FiltroData`, `FiltroMeseAnno`, `FiltroAnno`, `FiltroAnnoCreazione`, `FiltroPriorita`, `FiltroTag`, `FiltroTipo`, `FiltroCompletate`, `FiltroUrgente`) in AND logico.

## Struttura del Repository

```text
.
├── Agenda++.pro                  # Configurazione QMake del progetto
├── LICENSE                       # Licenza MIT
├── README.md                     # Documentazione (inglese)
├── README.it.md                  # Documentazione (italiano)
├── main.cpp                      # Entry point dell'applicazione
├── resources.qrc                 # File di risorse Qt (icone e foglio di stile QSS)
├── data/
│   └── test_agenda.json          # Dataset di esempio
├── docs/
│   └── Relazione_Pao_Mazzurana.pdf  # Relazione tecnica di progetto
├── gui/
│   ├── Card/                     # Card di visualizzazione/modifica e visitor grafici
│   ├── assets/                   # Icone e foglio di stile stile.qss
│   └── ...                       # MainWindow e viste dell'interfaccia
└── modello/
    ├── Filtri/                   # AbstractFilter, FiltroCongiuntivo e filtri concreti
    └── ...                       # Entità di dominio, Gestore, Libretto, interfacce Visitor
```

## Compilazione ed Esecuzione

### Prerequisiti

- Compilatore compatibile con **C++17** (`clang++` o `g++`)
- **Qt 5** o **Qt 6** (moduli `core`, `gui`, `widgets`)
- `qmake` e `make`, oppure **Qt Creator**

### Qt Creator

1. Aprire `Agenda++.pro` in Qt Creator.
2. Selezionare un kit Desktop Qt configurato.
3. Compilare ed eseguire il progetto.

### Da Terminale

Dalla root del repository:

```bash
qmake Agenda++.pro
make
```

Avvio dell'applicazione:

- **Linux:** `./Agenda++`
- **macOS:** `open Agenda++.app`

Per provare l'applicazione con dati di esempio, caricare `data/test_agenda.json` dal menu File.

## Autore e Licenza

- **Autore:** Francesco Mazzurana ([GitHub](https://github.com/MaZzU05))
- **Licenza:** Distribuito sotto [Licenza MIT](LICENSE).
