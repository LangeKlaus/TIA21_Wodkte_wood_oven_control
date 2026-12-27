# Änderungsverlauf

## [1.3] - 2026-12-27
### Geändert
- Zustände der Regelung sind remanent: nach Stromausfall läuft die Automatik im alten Zustand weiter.
  Handlauf und Zeiten starten neu.
- Versionslog im Baustein fortlaufend (aufsteigend) sortiert.

## [1.2] - 2026-12-27
### Behoben
- Pumpe wälzte nach dem Ausbrennen stundenlang Wasser zwischen Puffer und Ofen um. Neu: Aus, wenn der Ofen
  3 min unter `Temp_Pumpe_ein` liegt, und Aus mit Sperre, wenn Ofen − Puffer 10 min unter 1 K liegt.

## [1.1] - 2026-12-26
### Geändert
- Einheiten in den Variablenkommentaren, Bausteinbeschreibung um Namenskonvention und Versionstabelle ergänzt,
  Instanz-DB im Beispiel heißt `DB0150_WODTKE_OFEN`. Keine Logikänderung.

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
