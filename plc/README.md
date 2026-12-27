# SPS-Seite (TIA Portal V21, S7-1511)

## Einspielen

1. *Externe Quellen* → `src/FB0150_WODTKE_OFEN.scl` hinzufügen → *Bausteine aus Quelle generieren*.
2. Bausteinaufruf aktualisieren (Instanz-DB wird neu erzeugt). Schnittstelle und `UDT_HMI_Wodkte` sind unverändert.
3. Nicht während des Ofenbetriebs einspielen.
4. Remanenz: Die Regelungszustände stehen im Baustein unter `VAR RETAIN`. Im DB der HMI-Werte die Remanenz
   setzen, damit DELTA, MAX_TEMP und Temp_Pumpe_ein einen Netzausfall überstehen.

## Voraussetzungen

- PT1000 an der Analogbaugruppe mit Messbereich **Standard** (1 Digit = 0,1 °C). „Klima“ liefert 0,01 °C und passt nicht.
- Takt 1 Hz für `Ix_Blinktakt`.
- Fühler Puffer einige Zentimeter über dem Rücklauf zum Ofen, bei Solarspeichern in der Speichermitte (Anleitung ET 2).

## Entwurfsentscheidungen

- Ausgänge und HMI-Werte werden nur in einem Block am Ende geschrieben.
- Namenskonvention: Bereich `I`/`O`/`IO`/`S`/`T` + Typ + `_` + Name; Gruppenkennung als Präfix im Kommentar.
- Feste Werte (Hysterese, 85 °C, Sperr- und Handlaufzeit) sind Bausteinkonstanten, keine HMI-Werte.
