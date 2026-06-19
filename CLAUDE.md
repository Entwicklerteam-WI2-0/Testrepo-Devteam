# CLAUDE.md — Übungsrepo Devteam

Übungs-/Lernrepo des Entwicklerteams WI2. Hier wird geübt: Branches, Pull Requests,
Code-Review-Workflow. Claude reviewt PRs automatisch (siehe `.github/workflows/`).

## Sprache
- Alle Reviews, Kommentare und Artefakte auf **Deutsch**.

## Review-Schwerpunkte
Bei jedem PR achtet der Reviewer auf:
- **Korrektheit / Bugs** — tut der Code, was er soll?
- **Sicherheit** — keine hardcodierten Secrets (API-Keys, Passwörter, Tokens), Eingaben validiert.
- **Fehlerbehandlung** — Fehler werden nicht stillschweigend verschluckt.
- **Lesbarkeit & Qualität** — sprechende Namen, kleine Funktionen (< 50 Zeilen),
  fokussierte Dateien (< 800 Zeilen), keine tiefe Verschachtelung.

Findings werden mit Schweregrad (CRITICAL / HIGH / MEDIUM / LOW) und Datei/Zeile gemeldet.

## Git-Konventionen
- Keine direkten Pushes auf `main` — Änderungen laufen über **Pull Requests**.
- Commit-Format: `<typ>: <kurzbeschreibung>` (typ: feat, fix, refactor, docs, test, chore).
- Claude per **`@claude`** in einem Issue- oder PR-Kommentar ansprechen, um gezielt Hilfe/Review anzufordern.

## Hinweis
Dies ist ein Übungsrepo ohne produktive Konventionen. Bei echten Projektregeln
diese Datei erweitern (Architektur, verbotene Endpunkte, Teststrategie usw.).
