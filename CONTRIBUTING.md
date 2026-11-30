# Arbeitsweise im AckerHub-Prototyp

## So arbeiten wir
1. Design in Figma bauen und Claude den Link schicken (oder die Änderung beschreiben).
2. Claude legt automatisch einen Feature-Branch in einem eigenen Worktree an, setzt um, lässt ein Code-Review laufen und prüft das Ergebnis selbst.
3. Claude meldet sich mit einer Vorschau-URL (`http://localhost:8080/.worktrees/<kurzname>/`).
4. Im Browser prüfen. Änderungswünsche einfach schreiben – sie landen im selben Branch.
5. „Passt“ / „freigegeben“ schreiben → Claude mergt in `main` und räumt auf.

## Branches
- `main` ist immer der freigegebene Stand.
- `feature/<kurzname>` für neue Funktionen und Designs, `refactor/<kurzname>` für Umbauten ohne neue Funktion.
- Worktrees liegen unter `.worktrees/<kurzname>` (nicht versioniert).

## Struktur
- `index.html` – Prototyp (vorerst eine Datei; Aufteilung folgt als `refactor/split-files`, Plan in `docs/structure-report.md`)
- `img/` – Illustrationen, Fortbildungsfotos, Partnerlogos
- `.claude/` – Claude-Code-Konfiguration: Subagenten, Vorschau-Server, Rechte
