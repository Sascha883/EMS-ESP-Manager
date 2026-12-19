# EMS-ESP Manager 1.25.2 (19.11.2026)

- **Eigene Parametertabelle um 42 Werte erweitert** (91 → 133): selbst ermittelt am Brötje RVS43.345/100 mit dem Anlern-Modus (Bedienteil-Mitschnitt 19.11.2026, Nachweis im BSB-Log). Heizkreis 1: 726, 742, 744, 760, 770, 780, 790, 791, 800, 801, 810, 820, 830, 834, 850, 851, 856, 857, 861, 870, 872, 880, 882, 883, 888, 890, 899, 900. Trinkwasser: 1601, 1614, 1616, 1630, 1641, 1642, 1644, 1646, 1647, 1648, 1660, 1661, 1663, 1680. Damit sind sie bei jeder Anlage sofort im Handbuch bedienbar.
- Datentypen korrigiert gegenüber dem Anlernen: 1614/1616/742/1648 Temperatur (statt Zahl), 1642 Wochentag (Regler zählt 1 = Montag … 7 = Sonntag), 1644 Uhrzeit hh:mm (neu), Auswahltexte für 780, 850, 861, 870, 872, 899, 900, 1630, 1660.
- Angelernte Werte mit derselben Prog.-Nr. werden ignoriert – die eigene Tabelle gilt.
- Mit „?“ markierte Einträge in bsb_params.py: Datentyp aus Länge/Name geschlossen – Wert am Bedienteil vergleichen.
