# EMS-ESP Manager v1.25.2

Panel **2027.01.19** · ESP-Bus-Adapter-Firmware **2.10.0** (Schreiben im Handbuch-Menü) · Home Assistant ab 2025.2

Fasst alle Änderungen seit **v1.23.0** zusammen (Zwischenstände v1.23.1 – v1.25.2). Die Neuerungen bis v1.23.0 stehen in `docs/Release_v1.23.0.md`.

> **Update:** immer den kompletten Ordner `custom_components/ems_esp_manager` ersetzen (enthält jetzt den Unterordner `vendors/`) und **Home Assistant neu starten**. Danach den Browser-Cache leeren bzw. die Seite neu laden (Panel 2027.01.19).

## Highlights
- **Geräuscharmer Betrieb** der Bosch-Wärmepumpe wie am UI 800 – und als **Software-Drossel** für die Leistungsbegrenzung.
- **EVU Dimmen (§14a)** an externem Eingang 1, Eingänge 1–4 wie am UI 800 (Software 47.12).
- **Brötje EHS: Handbuch-Menü** mit 547 Parametern, Lesen, Schreiben, Zuordnen und Anlern-Modus.
- **Hersteller sauber getrennt** – Grundlage für Viessmann und Vaillant.

## Neu

### Bosch-Wärmepumpe: Geräuscharmer Betrieb
- *Service → Anlageneinstellungen → Wärmepumpe → Geräuscharmer Betrieb* wie am UI 800: Betriebsart (Aus / Auto / Dauerhaft an), Von/Bis (bei Auto, 15-Minuten-Schritte), Abschalten unterhalb einer Außentemperatur und Leistungsreduktion Stufe 1–4 (−30 / −40 / −50 / −60 %).
- Der Manager liest und schreibt direkt bei der Wärmepumpe (Telegramm 0x484). „Übernommen“ erscheint erst nach Bestätigung der WP auf dem Bus.
- Unter „Wirkung“: Kompressorleistung, aktives Leistungslimit und Solldrehzahl (Expertenansicht).
- Ohne Log-Verbindung zu EMS-ESP wird über die EMS-ESP-Werte geschrieben (`silentmode`, `silentfrom`, `silentto`, `mintempsilent`, `powerreduction`).

### Leistungsbegrenzung: Weg C – Software-Drossel
- Dimmen = geräuscharmer Betrieb „Dauerhaft an“ mit der gewählten Stufe, Ausschalten = vorherige Einstellung zurück.
- Ohne Eingang und ohne Verdrahtung, auch mit Auslöser und automatischem Ende.
- **Dimm-Testprogramm** mit neuen Schritten „Geräuscharmer Betrieb“ (Stufe 1–4 nacheinander) und „EVU Dimmen (§14a)“. Bei Abbruch oder Neustart wird alles auf den Ausgangszustand zurückgestellt.

### Externe Eingänge wie am UI 800 (47.12)
- Menüpunkte je Eingang wie am UI 800: Eingang invertiert, Zuheizer sperren, Warmwasser sperren, Heizbetrieb sperren, Überhitzungsschutz, Photovoltaikanlage.
- **EVU Dimmen (§14a) an Eingang 1** – EMS-ESP kennt diese Funktion nicht, der Manager liest und schreibt sie direkt bei der WP.
- Die übrigen Funktionen aus 0x486 bleiben in der Expertenansicht.

### Brötje EHS (ESP-Bus-Adapter): Handbuch-Menü
- *Brötje EHS → Werte → Handbuch*: alle Parameter der Einstelltafel ISR-Plus, gegliedert in 34 Menüs / 7 Bereiche (547 Parameter), dazu Fehlercodes und Info-Taste.
- Je Parameter: **lesen & schreiben** / nur lesen / noch nicht zugeordnet. Einstellen mit Rückfrage und Zurücklesen, „Menü lesen“ liest ein ganzes Menü.
- **Zuordnen:** eine Programmnummer einer ID aus „Unbekannte Werte“ zuordnen – mit Vorschlägen anhand von ID-Bereich und Standardwert.
- **Anlern-Modus:** Wert am Bedienteil des Reglers ansehen oder ändern, der Manager schneidet mit und ordnet zu – mit Herkunftsnachweis.
- Eigene Parametertabelle von **91 auf 133 Werte** erweitert (Heizkreis 1 und Trinkwasser, am RVS43.345 selbst ermittelt). Neue Eingabe für Uhrzeiten (hh:mm).
- Schreiben über den ESPHome-Adapter braucht **Firmware 2.10.0**.

### Brötje EHS: ID-Suchlauf
- Jeder Bereich merkt sich, dass er gelesen wurde („✓ Gelesen“ mit Datum und Anzahl neuer Werte, „Erneut“).
- **„Alle Bereiche“** liest im Hintergrund (ca. 1 h, mit Fortschritt und Abbrechen), auf Wunsch **automatisch beim ersten Start** und nach einem Neustart fortgesetzt.
- Werte-Ansicht aufgeräumt: Zeitprogramme nicht mehr als Rohtext, lange Werte gekürzt.

### Samsung
- *Samsung → System* ist aufgebaut wie bei Bosch: vier Status-Kacheln (WP-Auswertung mit Arbeitszahl und Starts, Verbindung, Zuordnung, Versionen) und darunter das Ausklappmenü.

## Geändert
- **Hersteller sauber getrennt:** Jeder Hersteller (Bosch, Samsung, Brötje/ESP-Bus-Adapter, Heizstab) hat einen eigenen Speicherbereich und ist genau einmal im neuen Hersteller-Register beschrieben. Der Umzug passiert **automatisch beim ersten Start**, vorher wird der alte Stand als `.storage/ems_esp_manager.panel_vor_v1.24` gesichert.
- Die Startseite des Panels öffnet immer auf Seite 1 des Kachel-Karussells.
- Automatische Tests im Ordner `tests/`.

## Behoben
- **Samsung und Heizstab fehlten** unter „System & Panel → Installierte Geräte“ (samt Reiter und Kacheln), wenn mehrere Geräte des Managers eingerichtet sind. Ursache war ein gleichzeitiger Start beim HA-Start.
- Handbuch fehlte, wenn „Brötje EHS“ als Reiter neben Samsung läuft.
- Externer Eingang 4: Überhitzungsschutz liegt auf Offset 51 (vorher 50).

## Hinweise
- **Zurück auf v1.23.x:** Zuordnung und Einstellungen erscheinen dann leer. Lösung: HA stoppen, `ems_esp_manager.panel_vor_v1.24` nach `ems_esp_manager.panel` kopieren, alte Version starten.
- Leistungsbegrenzung, externe Eingänge, geräuscharmer Betrieb (Weg C) und Heizstab sind **experimentell** und greifen aktiv in die Regelung ein – Anlage beobachten, Nutzung auf eigene Gefahr.
- Noch zu bestätigen: Schreiben von Von/Bis im geräuscharmen Betrieb und Stufe 4. Rückmeldungen gern über die Issues.
- Die Brötje-Zuordnungen sind selbst ermittelt; es werden keine Tabellen aus anderen Projekten übernommen.
