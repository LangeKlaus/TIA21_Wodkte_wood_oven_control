# Änderungsverlauf

## [1.0] - 2026-12-26
Erste Version im Repository, überarbeitet aus dem bisherigen Projektstand (0.1).

### Geändert
- Fühlerfehler schaltet die Pumpe ein (zuvor aus).
- Ausschalten erst 5 K unter der Einschalttemperatur (zuvor ohne Hysterese).
- Nach Abschaltung durch die Abschaltlogik 10 min Sperre (zuvor sofortiger Wiederanlauf möglich).
- Handlauf über HMI wirkt auch bei kaltem Ofen, maximal 5 min.
- Hysterese für „Puffer voll“ und LED; Namenskonvention; ein Schreibblock am Ende.

### Hinzugefügt
- Zwangslauf ab 85 °C Ofentemperatur.
