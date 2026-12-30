# TIA21 Wodtke Wood Oven Control

Speicherladepumpe für einen wassergeführten Wodtke-Kaminofen auf einer **Siemens S7-1511** (TIA Portal V21, SCL).
Nachbau der Funktion des Wodtke-Elektronikthermostats **ET 2**, ergänzt um eine Abschaltlogik, damit der warme
Pufferspeicher nicht durch den ausgebrannten Ofen gepumpt wird.

**Aktuelle Version:** Baustein `FB0150_WODTKE_OFEN` V1.4 (28.12.2026), siehe [CHANGELOG](CHANGELOG.md).

**Gesamtdokumentation mit Einstellungen und Regelungskurve:** [docs/FB0150_Gesamtdokumentation.md](docs/FB0150_Gesamtdokumentation.md)

## Funktionen

- Einschalten ab `Temp_Pumpe_ein` (HMI, z. B. 60 °C) und Ofen mehr als `DELTA` wärmer als der Puffer.
- Ausschalten nach 3 min unter der Einschalttemperatur (sofort bei 5 K darunter) oder durch die Abschaltlogik, danach 10 min Sperre (fällt weg, wenn der Ofen wieder kräftig heizt); nach einem Automatik-Aus Wiedereinschalten erst 3 K höher.
- Zwangslauf ab 85 °C Ofentemperatur, solange der Puffer nicht voll ist.
- Pumpe ein bei Fühlerfehler, Pumpe aus bei vollem Puffer.
- Ofen-LED für „Puffer voll“, Betrieb und Störung; Handlauf über HMI (max. 5 min).

## Ordnerstruktur

```
plc/src/        FB0150_WODTKE_OFEN.scl (Baustein und Datentyp UDT_HMI_Wodkte)
plc/examples/   Beispielaufruf
docs/           Bausteinbeschreibung
```

## Hinweise

- Mit KI-Unterstützung (Claude) erstellt, V1.4 an der Anlage im Heizbetrieb getestet (29.12.2026).
- Die SPS-Logik ersetzt nicht die thermische Ablaufsicherung des Ofens.
- Kein Produkt der wodtke GmbH.

## Lizenz

[MIT](LICENSE), Nutzung auf eigene Verantwortung, ohne Gewährleistung.
