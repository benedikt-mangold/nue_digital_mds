# Wie wahrscheinlich ist wahrscheinlich

![nuernberg.digital Logo](slides/nue_logo.png)

Interaktives Projekt zu der Frage, wie Menschen sprachliche Wahrscheinlichkeitsbegriffe (z. B. "wahrscheinlich", "unwahrscheinlich", "fast sicher") in Prozentwerte uebersetzen.

## Event

Dieses Repository enthaelt Code und Daten zum Live-Coding-Track:

**[Social Data Science - Live Coding: Sprache vs. Statistik](https://nuernberg.digital/de/events/2026/social-data-science-live-coding-sprache-vs-statistik)**
30.06.2026, 13:00-14:00 Uhr, TH Nuernberg / Erdgeschoss, Raum KA.013, Kesslerplatz 12, 90489 Nuernberg (nuernberg.digital Festival 2026)

Live-Coding mit Python: Wir vermessen den Raum! Warum 30 % Ueberlebenschance nach "fast nichts" klingen und wie Data Science uns hilft, bessere Worte zu finden. Am Beispiel einer onkologischen Diagnose zeigen wir, wie Statistik und menschliche Sprache oft aneinander vorbeireden, und bauen mit Live-Daten aus dem Publikum und Multidimensional Scaling (MDS) eine semantische Landkarte.

## Inhalt und Ziel

Im Zentrum steht die Diskrepanz zwischen:

- formalen Skalen (z. B. IPCC, Sherman Kent/CIA, EMA)
- subjektiver Interpretation durch ein Publikum

## Projektstruktur

```text
.
├── README.md
├── requirements.txt
├── nue_digital.ipynb
├── data/
│   ├── export_nue_di.csv
│   └── export_nue_di_mds.csv
└── slides/
    ├── nue_logo.png
    └── slides.html
```

- `nue_digital.ipynb`: Analyse-Notebook fuer den Talk (Datenimport, Statistik, Boxplot, MDS-Landkarte).
- `requirements.txt`: Python-Abhaengigkeiten fuer das Notebook.
- `data/export_nue_di.csv`: Live-Antworten "Wort -> Prozentwert" (Slido-Export).
- `data/export_nue_di_mds.csv`: Live-Antworten aus Paarvergleichen ("welches Wort ist wahrscheinlicher?") fuer die MDS-Analyse.
- `slides/slides.html`: Exportierte Praesentationsfolien fuer den Talk.
- `slides/nue_logo.png`: Logo, referenziert von den Folien und diesem README.

## Setup

Voraussetzungen:

- Python 3.10+
- Jupyter

Python-Pakete (siehe `requirements.txt`):

- pandas
- numpy
- matplotlib
- scipy
- scikit-learn

## Abhaengigkeiten (requirements.txt)

Alle benoetigten Pakete stehen auch in `requirements.txt`. Installation in einer virtuellen Umgebung:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Falls mehrere Python-Versionen verwaltet werden (z. B. mit `pyenv`), zuerst die passende Version setzen und dann die venv damit erstellen:

```bash
pyenv install 3.12
pyenv local 3.12
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Workflow

1. Interaktive Antworten als CSV exportieren (z. B. aus Slido) und in `data/` ablegen.
2. `nue_digital.ipynb` oeffnen und der Reihe nach ausfuehren.
3. Boxplot der Prozentwerte je Begriff sowie die semantische MDS-Landkarte pruefen.

## Datenhinweise

- Wortbegriffe werden auf numerische Werte (0-100) abgebildet.
- Auswertungen umfassen Median, Mittelwert, Streuung/IQR sowie semantische Abstaende (MDS).
