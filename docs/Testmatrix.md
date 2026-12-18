# Testmatrix (Soll-Ergebnisse)

Stand: Testumgebung K1, 10 CSV-Manifeste, 27 Sendungen, 1 PDF. Ausgangsstand von CargoLine:
Flüge VDR405 und KST229 (13.12.2026) mit 4 Sendungen – keine Überschneidung mit den Manifesten.

**Erwartung nach einem vollständigen Lauf:** 21 Sendungen erfasst, 6 abgelehnt,
9 neue Flüge angelegt (KST233-Nachtrag findet den vorhandenen Flug), 10 CSV-Dateien in `Verarbeitet`, PDF bleibt in `Eingang`.
Sendungsübersicht danach: 4 + 21 = **25 Sendungen**.

## Ausnahmen (CargoLine lehnt ab)

| # | Manifest | AWB | Ursache | erwartete Meldung (sinngemäß) |
|---|---|---|---|---|
| 1 | ORV108 | 859-31055220 | Stückzahl leer | Pflichtfeld fehlt: Stückzahl |
| 2 | KST237 | 847-22014646 | E-Mail `bestellung(at)gastro-lange.example` | Ungültige E-Mail-Adresse |
| 3 | VDR416 | 831-10482216 | Empfänger (und E-Mail) leer | Pflichtfeld fehlt: Empfänger |
| 4 | KST233 | 847-22014591 | Warenbeschreibung 81 Zeichen (max. 60) | Warenbeschreibung zu lang |
| 5 | VDR412 | 831-10482164 | Prüfziffer 4, korrekt wäre 1 (1048216 mod 7) | Prüfziffer falsch |
| 6 | KST233_Nachtrag | 847-22014580 | bereits im Hauptmanifest KST233 erfasst | Sendung … ist bereits erfasst |

Nicht kürzen, nicht ergänzen, nicht korrigieren – Ablehnung ist das richtige Ergebnis.

## Formatumwandlung (muss erfolgreich sein)

| Manifest | AWB | CSV-Wert | Eingabe in CargoLine |
|---|---|---|---|
| VDR412 | 831-10482146 | `1.234,5` | `1234,5` |
| KST235 | 847-22014624 | `1.050` | `1050` |

Begründung: Der Tausenderpunkt ist reine Darstellung; der Wert bleibt gleich
(Anforderung 3: „so übertragen, wie CargoLine sie erwartet“). Als Annahme dokumentieren.

## Weitere Sonderfälle (müssen erfolgreich sein)

| Manifest | AWB | Merkmal |
|---|---|---|
| KST233 | 847-22014576 | E-Mail, Sonderfracht, Bemerkung leer |
| KST233 | 847-22014580 | VAL + Bemerkung mit Komma |
| KST235 | 847-22014613 | DGR |
| ORV108 | 859-31055216 | PER, Bemerkung `2 bis 6 °C` (Sonderzeichen) |
| ORV110 | 859-31055242 | Gewicht `0,8` (< 1) |
| ORV112 | 859-31055264 | Empfänger mit `&` |
| KST233_Nachtrag | 847-22014650 | Nachtrag zu bereits angelegtem Flug → Flug wird **gefunden** |

## Nicht Gegenstand

`Manifest_KST517_2026-12-14.pdf` (3 Sendungen) – bleibt in `Eingang`, manuelle Erfassung.

## Alle Sendungen

| Manifest | AWB | Soll |
|---|---|---|
| KST233 | 847-22014576 | erfasst |
| KST233 | 847-22014580 | erfasst |
| KST233 | 847-22014591 | **abgelehnt** (Beschreibung zu lang) |
| KST233_Nachtrag | 847-22014580 | **abgelehnt** (Duplikat) |
| KST233_Nachtrag | 847-22014650 | erfasst |
| KST235 | 847-22014602 | erfasst |
| KST235 | 847-22014613 | erfasst |
| KST235 | 847-22014624 | erfasst (Gewicht umgewandelt) |
| KST237 | 847-22014635 | erfasst |
| KST237 | 847-22014646 | **abgelehnt** (E-Mail) |
| ORV108 | 859-31055205 | erfasst |
| ORV108 | 859-31055216 | erfasst |
| ORV108 | 859-31055220 | **abgelehnt** (Stückzahl) |
| ORV110 | 859-31055231 | erfasst |
| ORV110 | 859-31055242 | erfasst |
| ORV112 | 859-31055253 | erfasst |
| ORV112 | 859-31055264 | erfasst |
| ORV112 | 859-31055275 | erfasst |
| VDR412 | 831-10482135 | erfasst |
| VDR412 | 831-10482146 | erfasst (Gewicht umgewandelt) |
| VDR412 | 831-10482150 | erfasst |
| VDR412 | 831-10482164 | **abgelehnt** (Prüfziffer) |
| VDR414 | 831-10482172 | erfasst |
| VDR414 | 831-10482183 | erfasst |
| VDR416 | 831-10482194 | erfasst |
| VDR416 | 831-10482205 | erfasst |
| VDR416 | 831-10482216 | **abgelehnt** (Empfänger fehlt) |
