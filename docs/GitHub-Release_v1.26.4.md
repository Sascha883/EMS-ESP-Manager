# EMS-ESP Manager v1.26.4

Panel **2027.01.22** (unverändert) · ESP-Bus-Adapter-Firmware **2.10.0** · Home Assistant ab 2025.2

Fasst die Änderungen seit **v1.26.1** zusammen (v1.26.2, v1.26.3 und v1.26.4).

> **Update:** immer den kompletten Ordner `custom_components/ems_esp_manager` ersetzen und **Home Assistant neu starten** (Manager-Code geändert). Danach unter *EMS-ESP → Übersicht* einmal **„Updates prüfen“** drücken, damit EMS-ESP 3.9.x angeboten wird.

## Behoben
### Firmware-Suche: EMS-ESP 3.9.x wird wieder angeboten
- Seit EMS-ESP 3.9.0 liegen in jedem Release zusätzlich Recovery-Images (`EMS-ESP-Recovery-1_0_0-…bin`). Der Manager las daraus die Version „Recovery.1.0.0“, hielt sie für zu alt und sortierte 3.9.0/3.9.1 aus – angeboten wurde weiter 3.8.6.
- Jetzt zählen nur Dateien, deren Version mit Ziffern beginnt (`EMS-ESP-3_9_1-ESP32-16MB+.bin`). Damit zeigen auch die Download-Links je Plattform wieder auf die normale Firmware statt auf das Recovery-Image.

### WP-Auswertung Samsung: Abtauen richtig erkannt
- **Status Außengerät `OP_DEICE`** wird als Abtauen erkannt und hat Vorrang.
- Als Rückfall bestimmt die Auswertung die **Polarität des 4-Wege-Ventils aus den Daten** (beim Abtauen steht der Lüfter) und wertet das Signal bei Bedarf umgekehrt aus – bei manchen Außengeräten ist das Ventil im Heizbetrieb bestromt. Ein Hinweis zeigt, wenn umgekehrt ausgewertet wurde.
- Anzahl/Dauer der Abtauungen, Abtau-Balken und die Messwerte „Heizen“ (Sauggas, Überhitzung, ND, Lüfter, Spreizung) stimmen dadurch; vorher wurden Abtau-Phasen als Heizbetrieb gemittelt.
- **Reine Abtauläufe** zählen nicht mehr als Kurzläufe, Starts/Tag mit „davon N reine Abtauläufe“. Entsteht mindestens die Hälfte der Starts durch Abtauen, gibt es statt „Kritisch“ einen gelben Hinweis mit Abhilfen.
- Expansionsventil (EEV) kommt aus `inoddrcurrenteev1` statt `outdoormaineev1` (der alte Wert stand fest auf 150 Schritten).

## Neu (WP-Auswertung, alle Hersteller)
- **Datenlücken:** Ist ein Signal „nicht verfügbar“ oder ändert sich über 30 min kein Messwert, gilt das als Lücke. Verdichterläufe werden dort getrennt („Abschaltgrund: Datenlücke“), der Neustart danach zählt nicht als Start; Hinweis mit Anzahl und Gesamtdauer.
- **Eingefrorene Messwerte** (Expansionsventil, Durchfluss, Heizleistung, Vor-/Rücklauf, Drücke …), die sich trotz Verdichterlauf nicht ändern, werden gemeldet und nicht bewertet.
- **Arbeitszahl** ohne Wärmemengen-Daten: grüner Hinweis „nicht berechenbar“ statt „Kritisch 0,00“.
- **Neue Hinweise:** FSV 5051 (Leistungsbegrenzung) auf „Use“ und Verdichter im Heizen nie über 32 Hz · Abtauungen enden immer nach derselben Zeit (Maximalzeit → Resteis, Kältemittel/EEV prüfen) · Spreizung unter 1 K (keine Wärmeabnahme bzw. Fühler vertauscht).
- **Einstellwerte** außerhalb des gültigen Bereichs (z. B. 6.553,5 °C, −0,1 °C, −1 kW) werden als „–“ angezeigt; die Frequenz-Vorgabe (`outdoorcomp1orderhz`) erscheint nicht mehr unter „Änderungen der Einstellwerte“.

Bosch und Brötje: sonst unverändert. Geprüft mit nachgebauten Samsung-Tagen und der echten EMS-ESP-Releaseliste vom 18.12.2026.

**Dateien:** `EMS-ESP-Manager_v1.26.4_update.zip` (zum Einspielen) · `EMS-ESP-Manager_v1.26.4.zip` (komplettes Repo mit Doku und Tests)
