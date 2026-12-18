# Workflow-Entwurf Manifestdaten-Bot

Projekttyp: **RPA Workflow, plattformübergreifend (Crossplatform)**. Nur moderne Activities
verwenden (Use Application/Browser, Type Into, Click, Get Attribute, Select Item, Read CSV …).

**Unser Projekt nutzt VB** (`"expressionLanguage": "VisualBasic"` in `project.json`).
Die Tabellen unten zeigen C#; die VB-Fassung aller wichtigen Ausdrücke steht direkt hier:

| Zweck | VB-Ausdruck |
|---|---|
| `strEingang` | `Path.Combine(in_BasisOrdner, "Daten", "Eingang")` |
| `strVerarbeitet` | `Path.Combine(in_BasisOrdner, "Daten", "Verarbeitet")` |
| `strCargoLineUrl` | `New Uri(Path.Combine(in_BasisOrdner, "CargoLine", "cargoline.html")).AbsoluteUri` |
| `strProtokoll` | `Path.Combine(in_BasisOrdner, "Daten", "Protokoll_" & Now.ToString("yyyyMMdd_HHmmss") & ".csv")` |
| `arrManifeste` | `Directory.GetFiles(strEingang, "*.csv").OrderBy(Function(f) f).ToArray()` |
| `strAwb` | `in_Zeile("AWB").ToString.Trim` |
| `strPraefix` | `If(strAwb.Contains("-"), strAwb.Split("-"c)(0), strAwb)` |
| `strNummer` | `If(strAwb.Contains("-"), strAwb.Split("-"c)(1), "")` |
| `strGewicht` | `in_Zeile("Gewicht_kg").ToString.Trim.Replace(".", "")` |
| Sonderfracht | `If(code = "", "keine", If(code = "DGR", "DGR – Gefahrgut", If(code = "PER", "PER – Kühlgut (verderblich)", If(code = "VAL", "VAL – Wertfracht", "UNBEKANNT"))))` |
| Endstatus erreicht | `{"erfolg", "fehler"}.Contains(strStatus)` |
| Ergebnis | `If(strStatus = "erfolg", "erfasst", "abgelehnt")` |

---

## 1. Workflow-Struktur

```
Main.xaml
├── Initialisieren          Pfade bilden, Protokoll anlegen
├── CargoLine_Anmelden.xaml Browser öffnen, anmelden
├── For Each Manifest (*.csv in Daten/Eingang, alphabetisch sortiert)
│   ├── Read CSV
│   ├── Flug_SuchenOderAnlegen.xaml
│   ├── For Each Row → Sendung_Erfassen.xaml → Protokollzeile schreiben
│   └── Datei nach Daten/Verarbeitet verschieben
└── Abschluss               Zusammenfassung loggen, (Browser offen lassen)
```

## 2. Argumente und Variablen

### Main.xaml

| Name | Richtung / Typ | Wert / Ausdruck |
|---|---|---|
| `in_BasisOrdner` | In, String | z. B. `C:\RPA\K1_Testumgebung` (**einzige** Stelle mit Pfad) |
| `in_Benutzer` | In, String | `import01` |
| `in_Passwort` | In, String | `Cargo2026` (Testsystem; produktiv: Orchestrator-Asset/Credential) |
| `strEingang` | String | `Path.Combine(in_BasisOrdner, "Daten", "Eingang")` |
| `strVerarbeitet` | String | `Path.Combine(in_BasisOrdner, "Daten", "Verarbeitet")` |
| `strCargoLineUrl` | String | `new Uri(Path.Combine(in_BasisOrdner, "CargoLine", "cargoline.html")).AbsoluteUri` |
| `strProtokoll` | String | `Path.Combine(in_BasisOrdner, "Daten", "Protokoll_" + DateTime.Now.ToString("yyyyMMdd_HHmmss") + ".csv")` |
| `arrManifeste` | String[] | `Directory.GetFiles(strEingang, "*.csv").OrderBy(f => f).ToArray()` |

`new Uri(...).AbsoluteUri` erzeugt unter Windows und macOS eine gültige `file:///`-URL.
Das Protokoll liegt bewusst **nicht** in `Eingang`, damit es im nächsten Lauf nicht als Manifest gilt.

Sortierung: `Manifest_KST233_2026-12-14.csv` kommt vor `…_Nachtrag.csv` („.“ < „_“),
der Nachtrag wird also nach dem Hauptmanifest verarbeitet.

## 3. Ablauf im Detail

### 3.1 Initialisieren
1. **Assign** der Pfad-Variablen (s. o.).
2. **Write Text File** `strProtokoll` mit Kopfzeile `Datei;AWB;Ergebnis;Meldung` + Zeilenumbruch.

### 3.2 CargoLine_Anmelden.xaml
1. **Use Browser** (Chrome), URL `strCargoLineUrl`, Open: *Always* / *IfNotOpen*.
2. **Check App State**: erscheint `#benutzer` innerhalb 3 s?
   - ja → **Type Into** `#benutzer`, **Type Into** `#passwort`, **Click** `#btn-anmelden`
   - nein → bereits angemeldet, weiter.
3. **Check App State**: erscheint `#navigation` (sichtbar)? Sonst **Throw** „Anmeldung fehlgeschlagen“.

### 3.3 Pro Manifest
1. **Read CSV**: Pfad = aktuelle Datei, Delimiter **Semicolon**, *Has headers* = true,
   Encoding **UTF-8**. Ergebnis `dtManifest`. (Alle Spalten als String behandeln!)
2. Leere Datei (`dtManifest.Rows.Count == 0`) → protokollieren, verschieben, weiter.
3. Flugdaten aus der **ersten Zeile**: `Flugnummer`, `Flugdatum`, `Ursprung`, `Landung_geplant`.
4. **Invoke** `Flug_SuchenOderAnlegen.xaml`.
5. **For Each Row** → **Invoke** `Sendung_Erfassen.xaml` → Protokollzeile anhängen
   (**Append Line** / Append to CSV).
6. **Move File** nach `strVerarbeitet`, *Overwrite* = true.

Eine einzelne fehlerhafte Sendung bricht die Datei **nicht** ab: sie wird protokolliert, die
übrigen Sendungen werden erfasst, die Datei gilt danach als vollständig verarbeitet.
Nur ein technischer Fehler (Element nicht gefunden, Timeout) bricht die Datei ab; sie bleibt
dann in `Eingang` (siehe Abschnitt 5).

### 3.4 Flug_SuchenOderAnlegen.xaml

Argumente: `in_Flugnummer`, `in_Flugdatum`, `in_Ursprung`, `in_Landung`.

1. **Click** `#nav-flug` (bringt die Flugsuche immer in einen definierten Zustand).
2. **Type Into** `#such-flugnummer` und `#such-flugdatum` – jeweils *Empty field before typing*.
3. **Click** `#btn-flug-suchen`.
4. **Auf Ergebnis warten** (Muster aus Abschnitt 4): `#flug-ergebnis`, Attribut `data-status`,
   bis Wert ∈ {`gefunden`, `nicht-gefunden`, `fehler`}.
5. **Switch** auf den Status:
   - `gefunden` → weiter mit Schritt 6.
   - `nicht-gefunden` → **Type Into** `#neu-ursprung`, `#neu-landung`, **Click** `#btn-flug-anlegen`,
     warten bis Status ∈ {`angelegt`, `fehler`}; bei `fehler` → **Throw** mit Meldungstext.
   - `fehler` → **Throw** (Flugdaten im Manifest ungültig).
6. **Click** `#btn-zur-erfassung`.

### 3.5 Sendung_Erfassen.xaml

Argumente: `in_Zeile` (DataRow), `out_Ergebnis` (String: `erfasst`/`abgelehnt`), `out_Meldung` (String).

1. **Click** `#btn-leeren` – Pflicht! Nach einem Fehler bleiben die Eingaben sonst stehen.
2. Werte aufbereiten (nur Format, **keine** inhaltliche Änderung):

| Feld | Ausdruck (C#) | Bemerkung |
|---|---|---|
| `strAwb` | `in_Zeile["AWB"].ToString().Trim()` | |
| `strPraefix` | `strAwb.Contains("-") ? strAwb.Split('-')[0] : strAwb` | VB: `If(strAwb.Contains("-"), strAwb.Split("-"c)(0), strAwb)` |
| `strNummer` | `strAwb.Contains("-") ? strAwb.Split('-')[1] : ""` | fehlt „-“ → CargoLine meldet Pflichtfeld |
| `strGewicht` | `in_Zeile["Gewicht_kg"].ToString().Trim().Replace(".", "")` | Tausenderpunkt entfernen (`1.234,5` → `1234,5`) |
| `strSonderfracht` | Mapping, s. u. | |
| übrige Felder | `in_Zeile["<Spalte>"].ToString()` | unverändert übernehmen |

Mapping Sonderfracht → Text im Dropdown (**mit Halbgeviertstrich „–“**):

| CSV | Select Item |
|---|---|
| leer | `keine` |
| `DGR` | `DGR – Gefahrgut` |
| `PER` | `PER – Kühlgut (verderblich)` |
| `VAL` | `VAL – Wertfracht` |

Unbekannter Code → nicht raten: `out_Ergebnis = "abgelehnt"`, Meldung „Unbekannte Sonderfracht“, Return.

3. **Type Into** (jeweils *Empty field*, leere Werte einfach leer lassen):
   `#awb-praefix`, `#awb-nummer`, `#stueck`, `#gewicht`, `#beschreibung`,
   `#versender`, `#empfaenger`, `#email`, `#bemerkung`.
   **Select Item** `#sonderfracht`.
4. **Click** `#btn-speichern`.
5. **Auf Ergebnis warten**: `#meldung`, `data-status` ∈ {`erfolg`, `fehler`}.
6. **Get Text** `#meldung` → `out_Meldung`; `out_Ergebnis = status == "erfolg" ? "erfasst" : "abgelehnt"`.

Die Prüfung der Daten übernimmt CargoLine selbst; der Bot erkennt fehlerhafte Datensätze an
der Fehlermeldung und protokolliert sie mit Originaltext. So werden die Regeln aus Tabelle 3
nicht doppelt gepflegt.

## 4. Warten auf CargoLine (Ladezeiten 0,5–1,5 s)

**Keine festen Delays.** Stattdessen pollen, bis die Meldung einen Endstatus hat:

```
Do While (Bedingung: !endstatus.Contains(strStatus) && sw.Elapsed.TotalSeconds < 15)
    Get Attribute   Element: #meldung   Attribut: data-status   → strStatus
    Delay 00:00:00.3
Nach der Schleife: wenn kein Endstatus → Throw new TimeoutException("CargoLine antwortet nicht")
```

`endstatus` z. B. `new[] {"erfolg","fehler"}`; `sw` = `System.Diagnostics.Stopwatch.StartNew()`.

Alternative: **Check App State** mit Ziel-Selektor inkl. Attribut `data-status='erfolg'`
bzw. `'fehler'` (zwei Ziele, Timeout 15 s). Wichtig ist nur: auf den **Endstatus** warten, nicht
auf das Erscheinen der Meldung – „Wird gespeichert …“ (`laeuft`) steht im selben Element.

Vor jedem Test einmal **mit** Ladezeiten (Einstellung an) laufen lassen – das ist der Normalfall.

## 5. Ausnahmebehandlung

| Situation | Behandlung |
|---|---|
| Sendung von CargoLine abgelehnt | kein Abbruch; Protokoll `abgelehnt` + Meldung; nächste Sendung |
| Unbekannter Sonderfracht-Code | wie oben, ohne Speichern |
| Flug nicht anlegbar (ungültige Daten) | **Try/Catch** um das Manifest: alle Zeilen der Datei als `nicht verarbeitet` protokollieren, Datei bleibt in `Eingang` |
| Element nicht gefunden / Timeout | Catch pro Manifest: protokollieren, Datei bleibt in `Eingang`, **Click** `#nav-flug`, nächstes Manifest |
| Anmeldung fehlgeschlagen | Abbruch des gesamten Laufs (ohne Login sinnlos) |
| PDF / andere Dateien | werden durch Filter `*.csv` gar nicht angefasst |

## 6. Selektoren (aus cargoline.html)

Alle relevanten Elemente haben eine feste `id` – im Selektor nur auf `id` (und `tag`) gehen,
keine Texte oder Positionen. Titel des Tabs: `CargoLine – Testsystem`.

| Bereich | IDs |
|---|---|
| Login | `benutzer`, `passwort`, `btn-anmelden`, `login-meldung` |
| Navigation | `nav-flug`, `nav-uebersicht`, `nav-einstellungen`, `btn-abmelden` |
| Flug | `such-flugnummer`, `such-flugdatum`, `btn-flug-suchen`, `flug-ergebnis`, `neu-ursprung`, `neu-landung`, `btn-flug-anlegen`, `btn-zur-erfassung` |
| Sendung | `awb-praefix`, `awb-nummer`, `sonderfracht`, `stueck`, `gewicht`, `beschreibung`, `versender`, `empfaenger`, `email`, `bemerkung`, `btn-speichern`, `btn-leeren`, `btn-anderer-flug`, `meldung` |

Statuswerte `data-status`: Flug `gefunden` / `nicht-gefunden` / `angelegt` / `fehler` / `laeuft`;
Sendung `erfolg` / `fehler` / `laeuft`.

## 7. Reihenfolge zum Bauen (Vorschlag)

1. Leeres Crossplatform-Projekt, Argument `in_BasisOrdner`, Browser öffnen + Login → testen.
2. Eine CSV lesen und Zeilen loggen (**Log Message**) → testen.
3. Flug suchen/anlegen mit einem festen Flug → testen.
4. Eine Sendung erfassen inkl. Warten → testen (mit Ladezeiten).
5. Schleifen über Dateien und Zeilen, Protokoll, Move File.
6. Vollständiger Lauf gegen `docs/Testmatrix.md` prüfen (Sendungsübersicht / CSV-Export).
