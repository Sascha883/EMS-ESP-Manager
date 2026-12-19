# EMS-ESP Manager 1.26.4 (18.12.2026) · Panel 2027.01.22

Nur Firmware-Suche (`api.py`) geändert – kompletten Ordner `custom_components/ems_esp_manager` ersetzen, HA neu starten, danach einmal **„Updates prüfen“** drücken.

- **EMS-ESP 3.9.x wurde nicht angeboten.** Seit 3.9.0 liegen in jedem GitHub-Release zusätzlich Recovery-Images (`EMS-ESP-Recovery-1_0_0-ESP32-….bin`). Der Manager las daraus die Version „Recovery.1.0.0“, hielt sie für älter als 3.7.0 und warf 3.9.0/3.9.1 aus der Liste – angeboten wurde weiter 3.8.6.
- **Download-Links:** Dieselben Recovery-Dateien hätten die Firmware-Links je Plattform überschrieben. Jetzt zählen nur Dateien, deren Version mit Ziffern beginnt (`EMS-ESP-3_9_1-ESP32-16MB+.bin`).

Geprüft: Erkennung mit der echten GitHub-Releaseliste vom 18.12.2026 → 3.9.1, 3.9.0, 3.8.6 … und Dev 3.10.0-dev.30, Links zeigen auf die normalen Firmware-Dateien. In HA noch nicht getestet.
