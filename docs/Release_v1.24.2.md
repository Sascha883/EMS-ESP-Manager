# EMS-ESP Manager v1.24.2

Panel **2027.01.17** · Home Assistant ab 2025.2

## Geändert
- **Startseite immer in der Grundansicht:** Beim Aufrufen des Dashboards (Bosch, Samsung und BSB) steht die Startseite jetzt immer auf der ersten Seite (Heizen/Raum). Die zuletzt angesehene Seite des Kachel-Karussells wird nicht mehr im Browser gespeichert. Blättern mit Pfeilen bzw. Wischen funktioniert wie bisher, gilt aber nur bis zum nächsten Aufruf.

## Hinweise
- Update: kompletten Ordner `custom_components/ems_esp_manager` ersetzen und HA neu starten (Browser-Cache ggf. leeren).
- Geändert: `ems-panel.html` (Panel 2027.01.17), `manifest.json`. JS-Syntax geprüft – in HA noch nicht getestet.
