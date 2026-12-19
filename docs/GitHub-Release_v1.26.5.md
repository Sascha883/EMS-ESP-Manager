# EMS-ESP Manager v1.26.5

Panel **2027.01.23** · ESP-Bus-Adapter-Firmware **2.10.0** · Home Assistant ab 2025.2

> **Update:** immer den kompletten Ordner `custom_components/ems_esp_manager` ersetzen, **Home Assistant neu starten** und das Panel im Browser neu laden (Strg+F5 bzw. App-Cache leeren).

## Behoben
### UI 800: „Sommer/Winter Heizkreis“ zeigte „Sommer“, obwohl die Anlage auf Auto steht (#5)
- Beim **UI 800 / HMI 800 / BC400** (z. B. CS5800i/7800i) ist die Sommer-/Winterumschaltung eine Einstellung für die ganze Anlage (`thermostat_hpoperatingmode`, am Regler: Aus / Auto / Heizen).
- Der Wert „Sommer/Winter Heizkreis“ (`thermostat_hc1_summersetmode` bzw. `…_set_summer_mode`) stammt vom RC300. Das UI 800 pflegt ihn nicht, EMS-ESP 3.8.x meldet dort immer den Rohwert 0 = „Sommer“.
- Das Panel blendet diese Zeile beim UI 800 im Heizkreis-Menü jetzt aus. Gültig sind **System → Einstellungen → Sommer-/Winterumschaltung → „Betriebsart“** und **„Aktuell“** (Sommer/Winter-Status).
- RC300/RC310-Anlagen: unverändert – dort ist „Sommer/Winter Heizkreis“ weiterhin die richtige Umschaltung.

Danke an @scrdel für die Meldung mit Screenshot und Foto vom Regler.

## Enthält außerdem v1.26.4
- Firmware-Suche: EMS-ESP 3.9.x wird wieder angeboten (Recovery-Images wurden als Version „Recovery.1.0.0“ gelesen). Nach dem Update einmal **„Updates prüfen“** drücken.
- Ausführlich: `docs/GitHub-Release_v1.26.4.md`.

**Dateien:** `EMS-ESP-Manager_v1.26.5_update.zip` (zum Einspielen) · `EMS-ESP-Manager_v1.26.5.zip` (komplettes Repo mit Doku und Tests)
