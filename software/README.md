# Software

Schachlogik und Spielsteuerung.

## Aufgaben

- Spielzustand & Zugvalidierung (evtl. mit Bibliothek wie `python-chess`)
- Optional: Anbindung an eine Schach-Engine (z. B. Stockfish via UCI) für Gegnerzüge/Analyse
- Übersetzung eines Zuges (z. B. "e2e4", inkl. Rochade/Schlagen/En-passant) in eine Bewegungssequenz für `firmware/`
- Sonderfälle behandeln: Schlagen (Figur muss erst vom Zielfeld entfernt werden), Rochade (zwei Figuren bewegen), Bauernumwandlung

## Mögliche Struktur

```
software/
├── engine/       # Schachregeln / Engine-Anbindung
├── controller/   # Übersetzung Zug → Motorbefehle, Kommunikation mit firmware/
└── tests/
```

## TODO

- [ ] Bibliothek für Schachregeln wählen
- [ ] Kommunikationsschnittstelle zu `firmware/` definieren
- [ ] Sonderzüge (Rochade, Schlagen, En-passant, Umwandlung) planen
