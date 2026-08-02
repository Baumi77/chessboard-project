# Automated Chessboard

Ein Schachbrett, das Figuren automatisch mittels Magneten, XY-Frame und Schrittmotoren bewegt.

## Projektstruktur

```
chessboard-project/
├── firmware/     # Motorsteuerung (Arduino/ESP32/Raspberry Pi), XY-Achsen, Magnet-Steuerung
├── software/     # Schachlogik, Engine-Anbindung (z. B. Stockfish/UCI), Zugberechnung
├── interface/    # GUI / Web-Interface zur Steuerung und Anzeige
├── hardware/     # CAD-Dateien, Schaltpläne, Stücklisten
└── docs/         # Dokumentation, Notizen, Architekturentscheidungen
```

## Komponenten (Überblick)

**firmware** – Steuert die Schrittmotoren für X- und Y-Achse sowie den Elektromagneten unter dem Brett. Nimmt Zielkoordinaten entgegen und fährt sie an.

**software** – Enthält die eigentliche Schachlogik: Zugvalidierung, Spielzustand, optional Anbindung an eine Schach-Engine für Gegner-Züge oder Analyse. Übersetzt Züge (z. B. "e2e4") in Bewegungsbefehle für die Firmware.

**interface** – Bedienoberfläche, über die Züge eingegeben, das Spiel beobachtet oder das System kalibriert werden kann.

**hardware** – Alles Physische: Rahmenkonstruktion, Motor-/Magnethalterungen, Verkabelung.

## Setup

```bash
git clone <repo-url>
cd chessboard-project
```

Setup-Details pro Komponente folgen in den jeweiligen Unterordnern.

## Status

🚧 In Entwicklung
