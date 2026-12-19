# EMS-ESP Manager 1.25.0 (enthält 1.24.5)

- Brötje EHS → Werte → Adapter: „Zeitprogramm Heizkreis 1/2/3“, „Zeitprogramm Trinkwasser“ und die Regler-Uhr-Werte werden nicht mehr als Rohtext angezeigt (die Zeiten stehen unter Zeitprogramme). Zähler „Adapter · n“ zählt nur noch die angezeigten Werte.
- Lange Werte in Zeilen werden mit „…“ gekürzt statt über den Namen zu laufen.
- ID-Suchlauf: jeder Bereich merkt sich, dass er gelesen wurde – „✓ Gelesen“ mit Datum und Anzahl neuer Werte, Knopf „Erneut“. Abgebrochene Bereiche zeigen „nur teilweise gelesen (x %)“.
- Neu „Alle Bereiche“: liest alle noch nicht gelesenen Bereiche nacheinander im Hintergrund (Fortschritt, Abbrechen); „Alle neu lesen“ liest alles erneut.
- Neu „Automatisch beim ersten Start“ (Standard: an): ca. 3 min nach dem Start bzw. sobald Adapter und Regler bereit sind, werden alle Bereiche einmal gelesen (ca. 2½ h). Unterbrochen (Neustart, Abbruch) → beim nächsten Mal geht es mit den offenen Bereichen weiter. Neuer Adapter → wieder offen.
- Während „Alle Bereiche“ läuft, fragt die Bus-Abfrage die Favoriten weiter ab.
- ID-Suchlauf: Zeitangaben nach Messung am RVS43.325 korrigiert (ca. 0,35 s je ID statt 0,9 s – alle Bereiche ≈ 1 h). Bei Zeitüberschreitung einmal nachgefragt (Antworten gingen sonst verloren). Schon bekannte unbekannte Werte werden nicht erneut als „neu“ gezählt.
- Neu: Brötje EHS → Werte → **Handbuch** – Einstelltafel des Brötje-Programmierhandbuchs ISR-Plus (59-274 079.4, 06/2008): 547 Parameter in 34 Menüs, gegliedert in 7 Bereiche (Zeit & Bedienung, Zeitprogramme & Ferien, Heiz-/Kühlkreise, Trinkwasser, Erzeuger/Speicher/Solar, Anlage & Service, Status & Diagnose). Je Parameter Prog.-Nr., Einstellebene, Standardwert, Auswahlwerte, Hinweise, Reglertyp und Seite der Erklärung im Handbuch; aktueller Wert, sobald gelesen (Neu abfragen, Favorit). Filter Endbenutzer/Inbetriebsetzung, „Nur mit Wert“, Suche.
- Neu: Fehlercodes (94) mit Beschreibung und Info-Tasten-Anzeigen (27).
- Daten: custom_components/ems_esp_manager/bsb_handbuch_isr.json (erzeugt mit 06_BSB-Adapter/03_Dokumente/Handbuch_ISR/handbuch_parse.py + handbuch_post.py).
- Neu: Handbuch **bedienen** – je Parameter Lesen, Einstellen (Auswahl bzw. Zahl mit −/+) und „Übernehmen“ mit Rückfrage; danach wird zurückgelesen. „Menü lesen“ liest alle bedienbaren Werte eines Menüs. Kennzeichnung je Parameter: lesen & schreiben / lesen / nicht zugeordnet.
- Neu: **Zuordnen** – Prog.-Nr. ohne bekannte Befehls-ID einem Wert aus „Unbekannte Werte“ (ID-Suchlauf) zuordnen; Vorschläge nach passendem ID-Bereich und Wert = Standardwert; Auswahlwerte aus dem Handbuch werden übernommen. „Zuordnung lösen“ macht es rückgängig.
- Schreiben über den ESPHome-Adapter braucht **Adapter-Firmware 2.10.0** (Aktion bsb_set); mit BSB-LAN geht Lesen/Schreiben aller Prog.-Nr. direkt.
- Technik: bsb_proto.encode (Kennbyte 0x01 + Wert), BsbAdapter.esp_set/_esp_write, async_learn(line, opts), Snapshot „catalog“ + „can_write“.
- Neu: **Anlern-Modus** (Werte → Handbuch → Anlernen) – Bedienung am Bedienteil wird mitgeschnitten. „Jetzt am Bedienteil“ zeigt die ID, die das Bedienteil gerade abfragt; Prog.-Nr. vom Display eintragen → Zuordnen (Name, Datentyp, Auswahl aus dem Handbuch). Am Bedienteil geänderte Werte (SET) sind als „eindeutig“ markiert, zyklische Abfragen (z. B. Außentemperatur) und schon bekannte IDs werden erkannt.
- Jede Zuordnung speichert ihre Herkunft als Nachweis (Zeitpunkt, Regler, „am Bedienteil angezeigt/geändert“, beobachtete Nutzdaten) und steht im BSB-Log.
