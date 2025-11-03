Interne Kalkulations- und Angebots-App der Creativ-Gruppe (Versandaktionen / Fulfillment).

## Features (Stand v0.1 BETA)
- Artikel / Set / Mix anlegen und als "Kalkulation" speichern
- Kartonvorschlag (mit Lagerhinweis)
- Füllmaterial-Kalkulation
- Arbeitszeit (Konfektionierung, Pick & Pack)
- Versandkosten / Spedition / Paketdienst
- Summenansicht inkl. Handlingpauschale und Marge
- Archiv zum Wiederöffnen alter Kalkulationen
- Stammdatenpflege (Kartons, Versandtarife, Füllmaterial, Arbeitsprozesse)
- CI: Creativ-Gruppe (#589d98 + Grau), Anzeige Version CF-HELPER

## Ziel
Saubere, nachvollziehbare Angebotskalkulation für Versandaktionen ohne Excel-Chaos.

## Tech Stack
- Python 3
- PySide6 (Qt GUI)
- SQLite (lokale DB über `db_helper.py`)

## Start (lokal)
```bash
python3 -m venv venv
source venv/bin/activate      # Linux / ChromeOS
# venv\\Scripts\\activate   # Windows

pip install -r requirements.txt
python gui_main.py
