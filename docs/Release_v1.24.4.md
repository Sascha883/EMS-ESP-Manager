# EMS-ESP Manager v1.24.4

Panel **2027.01.19** · Home Assistant ab 2025.2

Geräuscharmer Betrieb wie am UI 800 – und als Software-Drossel für die Leistungsbegrenzung (Bus-Log + Fotos 12./13.11.2026, UI 800 47.12, CS5800i/CS6800i).

## Neu
- **Service → Anlageneinstellungen → Wärmepumpe → Geräuscharmer Betrieb** wie am UI 800: Betriebsart (Aus / Auto / Dauerhaft an), Von/Bis (nur bei Auto, 15-Minuten-Schritte), Abschalten unterhalb Außentemperatur (Inaktiv / Begrenzt −30 … +20 °C) und Leistungsreduktion Stufe 1–4 (−30/−40/−50/−60 %). Der Manager liest und schreibt direkt bei der Wärmepumpe: **Telegramm 0x484**, je Einstellung 1 Byte (Offset 10, 11, 52, 53, 64). Übernommen gilt erst nach dem Broadcast der WP. Unter „Wirkung“: Kompressorleistung, aktives Limit (**0x048D Offset 18**) und Solldrehzahl (0x04AA Offset 8, Expertenansicht).
- **Leistungsbegrenzung: Weg C – Software-Drossel.** Dimmen = geräuscharmer Betrieb „Dauerhaft an“ mit der gewählten Stufe, Ausschalten = vorherige Betriebsart und Stufe zurück. Funktioniert ohne Eingang und ohne Verdrahtung, auch mit Auslöser und automatischem Ende. Mindestabstand gilt wie bei Weg A.
- **Dimm-Testprogramm: Schritt „Geräuscharmer Betrieb“** (ohne Eingang). Grundlast mit Betriebsart Aus, dann Stufe 1–4 nacheinander je „Aktiv je Schritt“, gemessen werden Leistung, Limit 0x048D und Drehzahl 0x04AA. Danach Betriebsart und Stufe zurück; bei Abbruch oder Neustart stellt der Manager sie nach.

## Hinweise
- Ohne Log-Verbindung zu EMS-ESP schreibt der Manager über EMS-ESP (silentmode, silentfrom, silentto, mintempsilent, powerreduction) – dann ohne Bestätigung der WP; „Inaktiv“ und Weg C gehen nur direkt über den Bus.
- Offset 64 ist dieselbe Einstellung wie „Leistungsverringerung“ (powerreduction). Sie wirkt nur, solange der geräuscharme Betrieb aktiv ist.
- Noch zu bestätigen: Schreiben von Von/Bis (Offset 52/53, gelesen 58 = 22:00, 18 = 06:00) und Stufe 4 = Byte 06. Einmal am Panel verstellen und am UI 800 vergleichen.
- Update: kompletten Ordner `custom_components/ems_esp_manager` ersetzen und HA neu starten.
