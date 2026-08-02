# Firmware

Steuerung von Schrittmotoren (X/Y) und Elektromagnet.

## Aufgaben

- Ansteuerung der Schrittmotoren über Motortreiber (z. B. A4988, DRV8825, TMC2209)
- Homing / Kalibrierung der Achsen (Endschalter)
- Umrechnung Schachfeld (z. B. "e4") → XY-Koordinaten
- Magnet ein/aus zum Aufnehmen/Ablegen der Figur
- Kommunikation mit `software/` (z. B. via Serial/USB, WLAN/MQTT, oder REST)

## Mögliche Plattform

- Arduino / ESP32 (z. B. mit PlatformIO) oder
- Raspberry Pi mit GPIO-Ansteuerung (z. B. über RPi.GPIO oder pigpio)

## TODO

- [ ] Hardware-Verdrahtung festlegen (siehe `hardware/`)
- [ ] Kommunikationsprotokoll mit `software/` definieren
- [ ] Kalibrierroutine implementieren
