# AirFreight4You – PoC RPA „Manifestdaten-Bot“

GPM-Projekt WS 2026/27, TH Köln (Prof. Zapp), Phase 3: Proof of Concept mit UiPath.

Ein attended Softwareroboter überträgt die CSV-Frachtmanifeste aus `Daten/Eingang` über die
Benutzeroberfläche in das Cargo Management System **CargoLine** (Testsystem im Browser),
erkennt fehlerhafte Datensätze und legt verarbeitete Manifeste in `Daten/Verarbeitet` ab.

## Inhalt des Repos

| Pfad | Inhalt |
|---|---|
| `docs/Workflow-Entwurf.md` | Aufbau des Roboters: Workflows, Argumente, Ablauf, Selektoren, Ausnahmebehandlung |
| `docs/Testmatrix.md` | Alle 27 Testsendungen mit erwartetem Ergebnis (21 erfolgreich, 6 Ausnahmen) |
| `docs/Annahmen-und-Grenzen.md` | Annahmen, Vereinfachungen, Grenzen (für die Abschlusspräsentation) |
| `solution/` | UiPath-Lösung aus Studio Web (entpackte `.uis`), Projekt in `solution/RPA Workflow/` |

## Einrichtung (Kurzfassung)

1. Testumgebung `K1_Testumgebung.zip` in einen Ordner **ohne** Cloud-Synchronisierung entpacken,
   z. B. `C:\RPA\K1_Testumgebung`.
2. Chrome mit UiPath-Erweiterung; unter `chrome://extensions` → UiPath → Details →
   **„Zugriff auf Datei-URLs zulassen“** aktivieren.
3. In UiPath ein **plattformübergreifendes Projekt** (RPA Workflow, Crossplatform) anlegen.
4. Argument `in_BasisOrdner` auf den Ordner aus Schritt 1 setzen.
5. Vor jedem vollständigen Testlauf: CargoLine → Einstellungen → Daten zurücksetzen und
   Manifeste aus `Daten/Verarbeitet` zurück nach `Daten/Eingang` legen.

## Bot starten

1. UiPath Studio öffnen → **Lokales Projekt öffnen** → `solution/RPA Workflow/project.json`.
2. Im Reiter **Argumente** den Standardwert von `in_BasisOrdner` auf den eigenen Ordner setzen.
3. CargoLine zurücksetzen und **alle CargoLine-Tabs schließen** (der Bot öffnet selbst einen).
4. **Ausführen**. Protokoll: `Daten/Protokolle/Protokoll_<Datum>.csv` (Zusammenfassung oben).

**Browser:** Entwickelt mit **Microsoft Edge**. Für Chrome im Block „Edge CargoLine – Testsystem“
den Browser auf Chrome umstellen und die Anwendung einmal neu anzeigen (Indicate).

**Hinweis:** Auf einem Intel-Mac läuft UiPath nicht. Bauen in Studio Web geht, ausführen und
testen auf einem Windows-Rechner (Team oder Rechnerpool) bzw. einem Mac mit Apple-Chip.
