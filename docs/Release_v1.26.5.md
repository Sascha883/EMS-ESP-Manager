# EMS-ESP Manager 1.26.5 (19.12.2026) · Panel 2027.01.23

Nur Panel (`ems-panel.html`) geändert – kompletten Ordner `custom_components/ems_esp_manager` ersetzen, HA neu starten, Panel im Browser neu laden.

- **So/Wi-Umschaltung zeigte „Sommer“, obwohl die Anlage auf Auto steht (UI800/RT800, Issue #5).** Beim UI 800 ist die Sommer-/Winterumschaltung die anlagenweite Betriebsart (`thermostat_hpoperatingmode`). Der Wert „Sommer/Winter Heizkreis“ (`hc1_summersetmode`) stammt vom RC300; das UI 800 pflegt ihn nicht, EMS-ESP 3.8.x meldet dort den Rohwert 0 = „Sommer“. Beim UI 800 / BC400 / HMI 800 wird er im Heizkreis-Menü nicht mehr angezeigt. Gültig sind System → Einstellungen → Sommer-/Winterumschaltung → **Betriebsart** und **Aktuell** (Sommer/Winter-Status).
- RC300/RC310-Anlagen ohne anlagenweite Betriebsart: unverändert.

Geprüft: JavaScript-Syntax. In HA noch nicht getestet.
