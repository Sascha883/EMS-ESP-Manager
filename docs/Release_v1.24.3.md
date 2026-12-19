# EMS-ESP Manager v1.24.3

Panel **2027.01.18** · Home Assistant ab 2025.2

Externe Eingänge passend zum UI 800 mit Software **47.12** (Bus-Log 12.11.2026, Compress 6800i AW / CS5800i-Familie).

## Neu
- **EVU Dimmen (§14a) an Eingang 1** – neuer Menüpunkt unter Service → Externer Eingang 1. EMS-ESP kennt die Funktion nicht (es liest 0x486 nur bis Offset 52). Der Manager liest und schreibt sie deshalb direkt bei der Wärmepumpe: **0x486 Offset 57**, 1 Byte, wie das UI 800. Übernommen gilt erst nach dem Broadcast der WP.
- **Dimm-Testprogramm: Schritt „EVU Dimmen (§14a)“** (nur Eingang 1). Ist EVU Dimmen schon eingeschaltet, bleibt es eingeschaltet. Der Schritt aktiviert den Eingang (invertieren), misst die Kompressorleistung gegen die Leistungsverringerung und wertet 0x04A2 Byte 3 aus (Vermutung: 00 aus, 01 Dimmung aktiv, 02 bereit). Wird das Programm abgebrochen, wird EVU Dimmen auf den Ausgangswert zurückgestellt.

## Geändert
- Menüpunkte je Eingang wie am UI 800 (47.12): Eingang invertiert, Zuheizer sperren, Warmwasser sperren, Heizbetrieb sperren, Überhitzungsschutz, Photovoltaikanlage – an Eingang 1 zusätzlich EVU Dimmen. Die übrigen Funktionen aus 0x486 bleiben in der Expertenansicht.
- **Eingang 4 Überhitzungsschutz = Offset 51** (vorher 50 laut EMS-ESP-Tabelle) – im Panel, in der Leistungsbegrenzung und im Anlern-Modus.
- Anlern-Modus liest 0x486 zusätzlich ab Offset 54 und benennt Offset 57.

## Hinweise
- Bestätigte Offsets (12.11.2026): E1 0/15/24/21/36/57, E2 1/16/25/22/37/40, E3 2/17/26/23/38/41, E4 42/44/47/46/51/52.
- Das UI 800 schreibt teils mehrere Bytes in einem Telegramm (z. B. Offset 17 mit 7 Byte). Der Manager wertet das schon richtig aus.
- Update: kompletten Ordner `custom_components/ems_esp_manager` ersetzen und HA neu starten.
