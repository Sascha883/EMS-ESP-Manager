# EMS-ESP Manager v1.26.1

Panel **2027.01.22** · ESP-Bus-Adapter-Firmware **2.10.0** · Home Assistant ab 2025.2

Fasst die Änderungen seit **v1.25.2** zusammen (v1.25.3, v1.26.0 und v1.26.1).

> **Update:** immer den kompletten Ordner `custom_components/ems_esp_manager` ersetzen und **Home Assistant neu starten** (Manager-Code geändert). Danach die Seite neu laden (Panel 2027.01.22).

## Neu
### Geräuscharmer Betrieb unter EMS-Regelung – mit Zeitprogramm
- *EMS-Regelung → Geräuscharmer Betrieb (Leistungsreduzierung)*: Betriebsart, Abschalten unterhalb AT, Leistungsreduktion Stufe 1–4 und „Wirkung“ wie am UI 800 (die Seite im Servicemenü bleibt).
- **Betriebsart „Auto (Zeitprogramm)“** mit Programmzeiten wie bei den Heizkreisen: je Tag bis 6 Schaltpunkte „Leise“/„Normal“, auf Mo–Fr oder alle Tage übernehmen.
- Die Wärmepumpe kennt nur ein Von/Bis-Fenster (0x484). Der Manager schreibt vor jedem Zeitraum dessen Von/Bis und stellt sie auf Auto; ist der nächste Zeitraum mehr als 24 h entfernt, auf Aus; durchgehend leise = Dauerhaft an. Geschrieben wird nur bei einer Änderung. Fällt HA aus, wiederholt die WP täglich den zuletzt geschriebenen Zeitraum.
- Vor dem Aktivieren (Auto/Zeitprogramm oder Dauerhaft an) erscheint ein Hinweis: Leistung −30 bis −60 %, bei Kälte evtl. zu wenig Heizleistung, Funktion in Erprobung, Nutzung auf eigene Verantwortung – erst nach „Verstanden – aktivieren“ wird geschrieben.
- Programmzeiten: Wochenübersicht nur als Balken (blau = leise), im Menü der aktuelle Zustand („Leise bis 08:00 Uhr“).
- Beim ersten Einschalten wird das bisherige Von/Bis der WP übernommen. Aus / Dauerhaft an (oder Von/Bis von Hand) beendet das Zeitprogramm.

### Verlauf Kompressorleistung (24 h)
- „Kompressorleistung“ unter „Wirkung“ antippen: Verlauf der letzten 24 h aus der HA-Historie.
- Stufen-Streifen: wann der geräuscharme Betrieb aktiv war und mit welcher Stufe (S1 hell … S4 dunkel), Diagramm in derselben Farbe hinterlegt; oben aktueller Zustand und Stufe.
- Ø leise / Ø normal (zeitgewichtet) / Max.

## Geändert
- *EMS-Regelung → Erweiterte Ansicht (Testmodus)* mit Leistungsbegrenzung und Heizstab ist vorerst ausgeblendet (Code und Einstellungen bleiben erhalten).
- *Service → Externer Eingang*: Bereich „Test“ (Funktionen testen, Testprotokoll) ausgeblendet – auch in den Menüs der Eingänge 1–4.
