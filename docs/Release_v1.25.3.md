# EMS-ESP Manager 1.25.3 (22.11.2026) · Panel 2027.01.20

- **Verlauf Kompressorleistung (24 h)**: Im Servicemenü „Geräuscharmer Betrieb“ öffnet ein Tippen auf „Kompressorleistung“ (unter „Wirkung“) den Verlauf der letzten 24 Stunden aus der Home-Assistant-Historie (`sensor.boiler_hpcurrpower`, bei Samsung die zugeordnete Leistungs-Entität).
  - Stufendiagramm mit Min / Max / Ø (zeitgewichtet) und aktuellem Wert (frisch vom Manager gelesen), Ø als gestrichelte Linie.
  - Blau hinterlegt: Zeitfenster des geräuscharmen Betriebs (Auto: Von/Bis, Dauerhaft an: durchgehend) – so ist die Wirkung der Leistungsreduktion direkt sichtbar.
  - ↻ lädt den Verlauf neu. Demo-Modus mit Beispielverlauf.
