# Speicherladepumpe Kaminofen – Gesamtdokumentation

Baustein `FB0150_WODTKE_OFEN` V1.4 (S7-1500, SCL), Nachbau der Wodtke ET 2 mit zusätzlicher Abschaltlogik.
An der Anlage im Heizbetrieb getestet am 29.12.2026.

## 1. Einstellungen dieser Anlage

| Einstellung | Wert | Wo |
|---|---|---|
| Einschalttemperatur `Temp_Pumpe_ein` | **60 °C** | HMI |
| Vorlauferhöhung (Rücklaufanhebung) | **60 °C** | Thermostat, unabhängig von der SPS |

Die Schwellen des Bausteins rechnen sich aus `Temp_Pumpe_ein`. Wird der HMI-Wert geändert, wandern sie mit.
Das Thermostat muss man dabei selbst beachten: liegt der HMI-Wert unter dessen Einstellung, kann die Pumpe laufen,
ohne dass Wärme im Speicher ankommt.

## 2. Regelung

| Verhalten | Bedingung | bei 60 °C |
|---|---|---|
| Pumpe ein | Ofen ≥ `Temp_Pumpe_ein`, Ofen − Speicher > `DELTA`, Speicher nicht voll, keine Sperre | ab 60 °C |
| Wiedereinschalten nach Automatik-Aus | `Temp_Pumpe_ein` + 3 K, bis der Ofen unter 40 °C war | ab 63 °C |
| Aus nach 3 min (ohne Sperre) | Ofen unter `Temp_Pumpe_ein` | < 60 °C |
| Sofort aus (ohne Sperre) | Ofen unter `Temp_Pumpe_ein` − 5 K | < 55 °C |
| Aus mit 10 min Sperre | Ofen − Speicher < 1 K für 10 min | |
| | Ofen > 2 K unter Speicher-Maximum für 10 min | |
| | Speicher > 3 K unter Maximum und Ofen − Speicher < 5 K für 5 min | |
| | Speicher > 0,5 K wärmer als Ofen für 15 min | |
| | Speicher voll (≥ `MAX_TEMP` − 3 K) oder Taste Aus | |
| Sperre fällt weg (nicht nach Taste Aus) | Ofen ≥ `Temp_Pumpe_ein` + 5 K und Ofen − Speicher > 10 K | ab 65 °C |

Vorrang: Fühlerfehler (außerhalb 0..130 °C) schaltet die Pumpe ein, ebenso Ofen ≥ 85 °C bei nicht vollem Speicher.
Handlauf über HMI: maximal 5 min.

LED: blinkt bei Fühlerfehler; Dauerlicht ab Speicher > `MAX_TEMP` − `DELTA` − 22 K (nicht mehr nachlegen);
sonst blinkt sie, solange die Pumpe läuft.

## 3. Regelungskurve vom 29.12.2026

![Pumpenrelais, Ofen- und Speichertemperatur am 29.12.2026](bilder/Regelungskurve_2026-12-29.png)

Oben das Pumpenrelais, unten Ofen (gelb) und Speicher (blau). Zeiten ungefähr aus dem Diagramm.

| Zeit | Ablauf |
|---|---|
| ab 13:15 | Anheizen |
| ab 13:30 | Ofen über 60 °C, Pumpe läuft an, nach kurzer Unterbrechung durchgehend |
| bis 14:45 | Speicher wird von rund 51 auf 60 °C geladen |
| 14:45 | Ofen kaum noch wärmer als der Speicher, Pumpe aus |
| 15:00–15:45 | Ofen erreicht wieder mindestens 63 °C, drei kurze Pumpenläufe |
| ab 15:45 | Ofen bei 58 bis 62 °C, unter der Wiedereinschaltschwelle, Pumpe bleibt aus |
| ab 16:15 | Speichertemperatur fällt (vermutlich Zapfung), Pumpe bleibt aus, die Restwärme des Ofens geht in den Raum (so gewollt) |

## 4. Weitere Unterlagen

- [Bausteinbeschreibung](FB0150_Bausteinbeschreibung.txt): Schnittstelle, Inbetriebnahme, Versionen
- [Quellcode](../plc/src/FB0150_WODTKE_OFEN.scl)
- [Änderungsverlauf](../CHANGELOG.md)
