# AckerHub-Prototyp

Klickbarer UX-Prototyp für die Lernplattform der GemüseAckerdemie (Acker e. V.): Startseite/Dashboard mit Acker-Zwilling, AckerWissen, Unterricht, Schulprofil, Mein Profil. Zielgruppe: Lehrkräfte, AckerCoaches. Sprache der Oberfläche: Deutsch.

## Stack
- Eine Datei `index.html` (CSS im `<style>`, Markup, ein klassisches `<script>` mit `"use strict"`), Bilder in `img/`.
- Kein Build-Schritt, keine Frameworks, kein Tailwind, keine npm-Abhängigkeiten. Einzige externe Ressource: Google Fonts (Source Sans 3).
- Seiten werden per `innerHTML` aus Template-Strings gerendert (`renderWissen`, `renderFach`, `renderProfil`, `renderMe` …), Seitenwechsel über `showPage(p)`.
- Interaktion ausschließlich über Event-Delegation: Elemente bekommen `data-action="…"`, der zentrale `click`-Handler verzweigt danach. Neue Aktionen dort ergänzen, keine einzelnen Listener an gerenderte Elemente hängen.
- Icons: `IC`-Objekt + `ic(name)`; neue Icons als `IC.name='<path …/>'` (16×16-ViewBox, Strichstärke 1.5).
- Nicht ausgearbeitete Funktionen zeigen einen Toast „… ist im Prototyp nicht ausgearbeitet.“ statt ins Leere zu laufen.

Ausführliche Analyse (Zeilenbereiche, Overrides, toter Code, Aufteilungsplan): `docs/structure-report.md`.

## Design-Regeln
- Tokens in `:root` (`--green`, `--line`, `--muted`, `--r-xl` …) wiederverwenden, keine neuen Grautöne erfinden.
- CTA-Farbe ist immer Dunkelrot `#55080f` (runde Pfeil-Buttons, „Zur Stunde“, aktive Navigation). Nicht pro Kategorie einfärben.
- Kartentypen:
  - `fc2` Fortbildung (weiß, Bild mit ausgeschnittenen Ecken, Kategorie-Tag oben links, Pfeil unten rechts)
  - `uc2` Unterrichtseinheit (Bildkarte mit Lasche; Stufe-Tag in Fachfarbe `fachTag()`, Zeitraum neutral; nur unter Unterricht › Fach)
  - `xc3` Übung (weiße Karte mit Lasche, gefüllter Format-Tag aus `FMT`, Klasse/Ort/Dauer; Startseite und innerhalb von Einheiten)
- Titel in Karten 16–16,5 px, Tags 12–13 px, Buttons 34 px. Bei Figma-Vorlagen auf diese Größen abgleichen.
- Fotos von Personen, Logos fremder Marken außer den Projektpartnern und urheberrechtlich geschützte Figuren nicht einbauen.
- Barrierefreiheit: echte `<button>`/`<a>`, `aria-label` für Icon-Buttons, Fokus-Stil `:focus-visible` bleibt sichtbar.

## Workflow (verbindlich, läuft automatisch)
Die Nutzerin gestaltet in Figma, schickt einen Figma-Link (oder beschreibt eine Änderung) und prüft das Ergebnis im Browser. Alles dazwischen erledigt Claude selbstständig, ohne Rückfragen zu Branches oder Befehlen:

1. **Branch anlegen:** Neues Thema → von `main` einen Branch `feature/<kurzname>` (Umbau ohne neue Funktion: `refactor/<kurzname>`) in einem eigenen Worktree: `git worktree add .worktrees/<kurzname> -b feature/<kurzname> main`. Kurzname selbst aus dem Thema ableiten. Feedback zu einem offenen Feature geht in dessen bestehenden Branch.
2. **Umsetzen:** Figma-Kontext laden (siehe „Figma“), Code-Stellen per `scout` finden, Umsetzung per `builder` oder selbst, im Worktree committen.
3. **Code-Review:** Subagent `code-reviewer` auf den Worktree ansetzen, Blocker und „Sollte“-Punkte beheben, bei Blockern erneut reviewen.
4. **Selbst prüfen:** Vorschau-Server starten, `http://localhost:8080/.worktrees/<kurzname>/` öffnen, mit dem Figma-Screenshot vergleichen, Konsole prüfen, Schmalansicht (< 860 px) ansehen. Erst dann der Nutzerin melden: Vorschau-URL + 2–4 Punkte, was sich geändert hat, und was bewusst vom Figma-Design abweicht.
5. **Warten auf Approval.** Gemergt wird nur nach ausdrücklicher Freigabe („passt“, „freigegeben“, „merge“). Bei Änderungswünschen im selben Branch nachbessern und ab Schritt 3 wiederholen.
6. **Mergen:** `git switch main`, `git merge --no-ff feature/<kurzname> -m "Merge feature/<kurzname>: <ein Satz>"`, Push falls ein Remote `origin` existiert, `git worktree remove .worktrees/<kurzname>`. Danach kurz bestätigen.

Weitere Regeln:
- Nie direkt auf `main` entwickeln. Nur Doku-Kleinigkeiten auf ausdrücklichen Wunsch.
- Mehrere Themen gleichzeitig = mehrere Worktrees; jedes wird einzeln freigegeben und gemergt.
- Merge-Konflikte nicht raten: der Nutzerin zeigen.
- Commit-Nachrichten auf Deutsch, Präsens, kurz („Footer nach Figma 327:3762“).
- Kein Force-Push, kein `reset --hard` auf `main`.

## Subagenten (günstig zuerst)
Verbindlich: Immer Subagent-getrieben arbeiten, um Tokens zu sparen. Design-Anpassungen setzt Sonnet (`builder`) um, Opus (Haupt-Session) ist nur Advisor.
- `scout` (Haiku): Suchen/Lesen in der großen `index.html`, liefert Zeilennummern und Befunde, ändert nichts.
- `builder` (Sonnet): setzt klar umrissene Änderungen in einem Feature-Worktree um.
- `code-reviewer` (Haiku): reviewt den Diff Branch vs. `main`.
Die Haupt-Session plant, verteilt, prüft das Ergebnis in der Vorschau und spricht mit der Nutzerin.

## Vorschau
- Claude-Desktop: Vorschau-Server „AckerHub“ aus `.claude/launch.json` starten (statischer Server auf Port 8080 im Projektordner). `main` liegt unter `http://localhost:8080/`, jedes Feature unter `http://localhost:8080/.worktrees/<kurzname>/`.
- Nach jeder sichtbaren Änderung: Vorschau neu laden, Konsole auf Fehler prüfen, betroffene Seite und Breite unter 860 px ansehen.

## Figma
- Figma-Datei „UX-Design“ (`CVrMCEeIGxIuYPwzs2fDXM`). Vor `get_design_context` immer den Skill `figma-design-to-code` laden.
- Assets kommen immer aus dem OneDrive-Ordner `~/Library/CloudStorage/OneDrive-HochschulefuerGestaltungSchwaebischGmuend/Acker-Assets` (Haupt-Ablage) und werden nach `img/` kopiert. Fehlt ein Asset: erst dort suchen (auch Unterordner), dann bei der Nutzerin nachfragen, ob es schon im OneDrive-Ordner liegt – keine Platzhalter oder Ersatzbilder. Keine temporären Figma-URLs im Code.
- Figma-Code ist React/Tailwind-Referenz → in dieses Projekt übersetzen (eigenes CSS, vorhandene Tokens/Komponenten).

## Offene Punkte
- `refactor/split-files`: Aufteilung in `css/` und `js/` laut `docs/structure-report.md` (vorher toten Code entfernen, Snapshot-Vergleich).
- `feature/footer` (Figma 327:3762) wartet auf visuelles Approval. Der Footer nutzt die vorhandenen Partnerlogos statt der Figma-Exporte (figma.com war in der Ursprungs-Session gesperrt) – bei Gelegenheit gegen die Figma-Assets tauschen.
