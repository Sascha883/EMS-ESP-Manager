# EMS-ESP Manager 1.26.3 (06.12.2026) · Panel 2027.01.22

Nur WP-Auswertung (`wpa.py`) geändert – kompletten Ordner `custom_components/ems_esp_manager` ersetzen, HA neu starten.

- **Samsung: Abtauen auch über „OP_DEICE“.** Der Status Außengerät meldet beim Abtauen `OP_DEICE` – das wird jetzt als Abtauen erkannt und hat Vorrang vor dem 4-Wege-Ventil (Polaritätserkennung aus v1.26.2 bleibt als Rückfall).
- **Datenlücken:** Meldet ein Signal „nicht verfügbar“ oder ändert sich über 30 min kein einziger Messwert, gilt das als Lücke. Verdichterläufe werden dort getrennt („Abschaltgrund: Datenlücke“), der Neustart nach der Lücke zählt nicht als Start. Hinweis „N Datenlücke(n), zusammen X h“. Anlass: 7-Tage-Bericht mit einem „Lauf“ von 9.050 min.
- **Eingefrorene Messwerte:** Expansionsventil, Durchfluss, Heizleistung, Vor-/Rücklauf, Drücke usw., die sich trotz Verdichterlauf im ganzen Zeitraum nicht ändern, werden gemeldet („Messwerte ohne Änderung“) und nicht bewertet.
- **Arbeitszahl:** Ohne Wärmemengen-Daten (Heizleistung fehlt/0/konstant) kein „Kritisch 0,00“ mehr, sondern grüner Hinweis „nicht berechenbar“.
- **Neue Hinweise:** FSV 5051 (Leistungsbegrenzung) auf „Use“ und Verdichter im Heizen nie über 32 Hz · Abtauungen enden immer nach derselben Zeit (Maximalzeit → Resteis, Kältemittel/EEV prüfen) · Spreizung unter 1 K: keine Wärmeabnahme bzw. Fühler vertauscht statt „Pumpe reduzieren“.
- **Einstellwerte:** Werte außerhalb des gültigen Bereichs (z. B. 6.553,5 °C, −0,1 °C, −1 kW) werden als „–“ angezeigt.
- **Änderungsliste:** Frequenz-Vorgabe (`outdoorcomp1orderhz`) ist ein Live-Wert und erscheint nicht mehr unter „Änderungen der Einstellwerte“.
- Bosch und Brötje: unverändert (Datenlücken, eingefrorene Werte und Bereichsprüfung wirken für alle).

Geprüft: JS-Syntax, Auswertung mit nachgebautem Samsung-Tag (4 Abtauungen à 15 min, 6 h Lücke, EEV fest 150, Heizleistung 0) – einmal mit OP_DEICE, einmal nur mit invertiertem 4-Wege-Ventil. In HA noch nicht getestet.
