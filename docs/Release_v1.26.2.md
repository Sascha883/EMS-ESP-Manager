# EMS-ESP Manager 1.26.2 (03.12.2026) · Panel 2027.01.22

Nur WP-Auswertung (`wpa.py`) geändert – kompletten Ordner `custom_components/ems_esp_manager` ersetzen, HA neu starten.

- **Samsung: Abtau-Erkennung korrigiert.** Bei manchen Samsung-Außengeräten ist das 4-Wege-Ventil im *Heiz*betrieb bestromt und beim Abtauen aus. Die Auswertung bestimmt die Polarität jetzt aus den Daten (beim Abtauen steht der Lüfter; ohne Lüfterwert: Abtauen ist nur ein kleiner Teil der Laufzeit) und wertet das Signal bei Bedarf umgekehrt aus. Meldet der Status Außengerät selbst „Defrost“, hat dieser Vorrang. Abtauen zählt nur bei laufendem Verdichter.
- **Folge:** Anzahl und Dauer der Abtauungen, die Abtau-Balken in den Diagrammen und die Messwerte „Heizen“ (eingeschwungener Betrieb ohne Abtauen: Sauggas, Überhitzung, ND, Lüfter, Spreizung) sind bei diesen Geräten jetzt richtig. Vorher wurden Abtau-Phasen als Heizbetrieb gemittelt.
- **Reine Abtauläufe:** Verdichterläufe, die überwiegend Abtauen sind (Samsung stoppt den Verdichter vor und nach dem Abtauen), werden als „Abtauen“ geführt, zählen nicht mehr als Kurzläufe im Heizbetrieb und werden bei den Starts pro Tag ausgewiesen („davon N reine Abtauläufe“). Entsteht mindestens die Hälfte der Starts durch Abtauen, gibt es statt „Kritisch“ einen gelben Hinweis mit Abhilfen.
- **Transparenz:** Wurde das Signal umgekehrt ausgewertet, steht das als grüner Hinweis in der Bewertung.
- Bosch und Brötje: unverändert.

- Samsung: Expansionsventil (EEV) kommt jetzt aus `inoddrcurrenteev1` statt `outdoormaineev1` (Auswertung, Panel, Namen). Der alte Wert stand fest auf 150 Schritten.
