# Annahmen, Vereinfachungen und Grenzen

Entwurf für die Abschlusspräsentation – im Team abstimmen.

## Annahmen

- **Tausenderpunkt im Gewicht** ist eine Formatfrage, keine inhaltliche Änderung. Der Bot entfernt
  ihn (`1.234,5` → `1234,5`). Andere Formatabweichungen (z. B. zwei Nachkommastellen) werden
  nicht gerundet, sondern von CargoLine abgelehnt.
- **Flugdaten** (Ursprung, Landezeit) stehen in jeder Zeile gleich; der Bot nimmt die erste Zeile.
- **Datei mit abgelehnten Sendungen gilt als vollständig verarbeitet** und wird verschoben;
  die abgelehnten Sendungen stehen im Protokoll zur manuellen Nachbearbeitung. Andernfalls würden
  die gültigen Sendungen beim nächsten Lauf als Duplikate abgelehnt.
- Der Bot prüft nicht selbst, sondern nutzt die **Plausibilitätsprüfung von CargoLine**
  und übernimmt deren Fehlermeldung ins Protokoll.
- Verarbeitungsreihenfolge alphabetisch; damit läuft ein `_Nachtrag` nach dem Hauptmanifest.

- **Browser:** Entwickelt und getestet mit **Microsoft Edge** (Chromium, UiPath-Erweiterung, Zugriff auf
  Datei-URLs erlaubt), da auf dem Testrechner kein Chrome verfügbar war. Für Chrome genügt es, im
  Browser-Block den Browser auf Chrome umzustellen (Selektoren arbeiten nur mit festen IDs).
- **Startzustand:** Vor dem Lauf ist kein CargoLine-Tab geöffnet; der Roboter öffnet CargoLine selbst und meldet sich an.
- **Nachträge** (`_Nachtrag`) werden immer nach den Hauptmanifesten verarbeitet.

## Vereinfachungen (PoC, nicht produktionsreif)

- Zugangsdaten als Argument statt sicher im Orchestrator (Credential Asset).
- Kein Orchestrator, keine Queues, keine Wiederaufnahme nach Abbruch auf Sendungsebene.
- Protokoll als CSV im Ordner `Daten`, keine E-Mail-Benachrichtigung.
- PDF-Manifeste werden nicht verarbeitet (Vorgabe).

## Grenzen

- Abhängig von der Oberfläche: Änderungen an CargoLine (IDs, Texte im Dropdown) erfordern
  Anpassung der Selektoren.
- Läuft nur attended, mit Chrome + Erweiterung; nicht auf Intel-Macs.
- Inhaltliche Fehler, die CargoLine nicht erkennt (z. B. falscher, aber formal gültiger Empfänger),
  erkennt auch der Bot nicht.
- Wird ein Lauf mitten in einer Datei technisch abgebrochen, sind Teile der Datei schon erfasst;
  beim erneuten Lauf werden diese als Duplikate abgelehnt (im Protokoll erkennbar).
