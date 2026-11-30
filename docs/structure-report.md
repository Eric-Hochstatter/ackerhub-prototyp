# Strukturbericht: AckerCockpit Darstellungsvarianten (Copy)

Quelle: Artefakt `c9f090c4-59b0-4ede-89a1-d8448eb7fd37`, Datei `index.html`, 2643 Zeilen, Version `1796052182-e731`. Das Artefakt wurde nur gelesen und nicht verändert.

## Hinweis zu Zeilenangaben

Die Zeilenangaben sind Näherungswerte (ca. ±20 Zeilen). Sichere Anker aus dem Lesen: Zeile 401 beginnt mit `.wk-rcard .go`, Zeile 801 mit `.app.collapsed .search-mini`, Zeile 1201 mit dem Kommentar zu den Steckbrief-Texten, Zeile 1601 mitten in `plant()`, Zeile 2001 mitten in `ganttSvg()`, Zeile 2401 mitten in `renderFach()`. Vor einem Refactor mit `grep -n` prüfen.

## 1. Überblick

| Abschnitt | ca. Zeilen | Inhalt |
|---|---|---|
| Kopf | 1–7 | DOCTYPE, Meta, Google-Fonts-Link (externe Abhängigkeit) |
| `<style>` | 8–885 | ca. 875 Zeilen CSS in einem Block |
| Markup | 886–1010 | Inline-SVG-`<defs>` (Filter, Muster, Verläufe), App-Shell mit Sidebar, Topbar, Seitencontainern (`pageStart`, `pageWissen`, `pageUnterricht`, `pageProfil`, `pageMe`), Footer, Modal, Toast |
| `<script>` | 1011–2640 | ca. 1630 Zeilen, ein klassisches Script mit `"use strict"` |

Die Seiten entstehen per `innerHTML` aus Template-Strings. Ereignisse laufen über Delegation auf `document` über `data-action`. Es gibt keine Module und keinen Build-Schritt.

## 2. CSS

### 2.1 Gruppen in Dateireihenfolge (ca. Zeilen)

- Basis und Tokens (`:root`, Reset, Typografie, `.ic`, `.sr`, Fokus): 8–22
- Layout, Sidebar, Topbar (Ebene 1): 23–75
- Startseite (Recap, Zeitleiste, Grid, Karten, Chips, Phasen): 76–140
- Acker/Beete (Twin, Varianten A–D, Marker, Beet-Panel): 141–260
- Steckbrief-Grundform (`.infobox`, `.acc`): 255–275
- AckerWissen (`.page`, `.wk-*`, Grundform): 360–425
- Unterricht (`.fach*`, `.ulay`, `.uplan`, `.ublock`, `.umats`): 411–435
- Footer (`.foot`, `.partners`, `.flinks`): 436–446
- Fortbildungskarten alt (`.xcard`, `.fcard`, `.fpic`, `.fk`): 447–480
- Steckbrief-Stufen (`.sb`, `.stages`, `.stline`, `.facts`): 481–496
- Aufgaben (`.task`, `.asg`, `.who`, `.addbtn`): 497–530
- Übungskarten alt (`.ex`, `.exi`, `.news`, `.ntile`): 531–552
- Wetter und Toast: 553–563
- Breakpoints (verstreut, 520/760/860/900/1100/1240/1200 px): 564–580 sowie in den Blöcken
- Neue Kartenlayouts (`.gridb`, `.ex2`, `.xcard2`, `.fcards.fcols`, `.nv-*`): 581–625
- Navigation Ebene 2 (ab 861 px, beige Sidebar): 626–640
- Schulprofil (`.pf-*`, `.prow`, `.pcard`): 641–690
- Mein Profil (`.me-*`, `.kb*`): 691–705
- Navigation Ebene 3 (ab 861 px, schwebende Karte, einklappbar): 706–800
- Fortbildungskarten fc2: 801–815
- Unterrichtseinheiten uc2: 816–845
- Übungskarten xc3: 846–870
- Zusatz (`.ex2 { gap }`) und `</style>`: 871–885

### 2.2 Überschreibungen (wirksam ist jeweils die letzte Regel)

1. Sidebar in drei Ebenen (`.app`, `.side`, `.hub`, `.search`, `.nav a`, `.progbox`). `.app` ist 232 px breit (Basis), 272 px (Ebene 2) und 300 px bzw. 104 px eingeklappt (Ebene 3). Ab 861 px greift Ebene 2 nur dort, wo Ebene 3 nichts setzt (z. B. die Formatierung des Stufen-Badges). Ebene 2 kann gelöscht werden, wenn das Verhalten gleich bleiben soll.
2. `.fk` und die Stufenfarben `.fk.k0` bis `.fk.k5` existieren in drei Paletten (Grün-Töne um Zeile 470, Orange und Lila um Zeile 590, Pastell im fc2-Block ab Zeile 801). Wirksam ist nur `.fc2 .fk.kN`, weil jede Fortbildungskarte die Klassen `fcard fc2` trägt.
3. `.ugrid` ist dreimal definiert (Unterricht ca. 300 px/12 px, uc2-Block 260 px/16 px, `.xgrid` 340 px). Für Übungskarten in der Unterrichtsansicht gewinnt `.xgrid`.
4. `.ex2` hat 2 Spalten, dann `gap:16px`, dann `.ex2.xrow3` (horizontal scrollend, `grid-template-columns:none`). Die 760-px-Regel greift nur für `.ex2` ohne `xrow3`.
5. `.grid3` und `.grid3b` haben Breakpoints bei 1240, 1100 und 860 px. Im JS werden sie nicht verwendet.
6. Doppelt definiert sind `.smenu`, `.pfbtn` (border-radius), `.grid` (margin-top) und `.wk-top>section:first-child` (display und grid-column in getrennten Regeln). `.card` wird bei 520 px auf padding 16 px gesetzt. `.bgrid` hat 4 Spalten, bei 1100 px 2 und bei 520 px 1.
7. `.head-ctrl` setzt `align-items:center!important` und überschreibt damit `flex-end`.
8. `.card-h h2` ist 21 px, `#right .card-h h2` 19 px mit `nowrap`.
9. `.nav a` hat den Radius 12 px (Basis), `10px 0 0 10px` (Ebene 2) und 999 px (Ebene 3).
10. `.bpanel.tasksfirst .bp-veg` hat `order:2`, ab 1100 px `order:0`.
11. `.fachgrid` hat 3 bzw. 4 Spalten, ab 1100 px beide 2.

### 2.3 Ungenutzte CSS-Klassen

Geprüft gegen die Template-Strings in Markup und JS. Keine Verwendung gefunden:

- Alte Übungs- und Fortbildungskarten: `.xcard`, `.xpic`, `.xb`, `.xtag`, `.xm`, `.xgo`, `.xcard2`, `.xtag2`, `.xrow`, `.xgo2`, `.xm2` (ersetzt durch `.xc3` und `.fc2`)
- Alte Unterrichtskarten: `.ucard`, `.uimg`, `.ubody`, `.utags`, `.uadd`, `.ubm`. Außerdem `.uc2-bm` und `button.uc2-go`, die nur in der toten Funktion `matCardBildVariante` vorkommen
- Alte Fortbildungsteile: `.fpic`, `.fbody`, `.fmeta`, `.fcards.row .fpic`, `.fcards.row .fk`, `.fcols .fpic`, `.fcols .fbody`, `.fcols .fmeta`
- Stufenfarben ohne Verwendung: `.nk`, `.nk.k0` bis `.nk.k4`
- Meldungen alt: `.news`, `.newsi`, `.ntile`, `.ntiles`, `.newscol`
- Layout-Reste: `.grid2`, `.grid3`, `.grid3b`, `.grid3>.wcard`, `.grid3>.newscol`, `.exi`, `.ex`, `.why`, `.facts`, `.fact`, `.sbtn2`, `.sp-stp`, `.proto-tag`, `.byline`, `.logo`, `.seg`, `.chip.muted`, `.ib-top .w2`, `.hub svg`, `.tl-now strong`

## 3. JavaScript

### 3.1 Datenkonstanten (nach Themen)

- Kalender und Zeitachse: `W0`, `W1`, `TODAY` (KW 9 bis 46, heute KW 26), `YEAR_PHASES`, `EVENTS` (Pflanztermine KW 17, 22, 34), `HOLIDAYS`, `SUMMER`, `MON1`, `MONTHS`, `MONTHS_L`, `DAY`, `TL` (Geometrie der Zeitleiste)
- Pflanzen und Beete: `SP` (21 Kulturen), `BEDS` (8 Beete mit `inst`-Einträgen), `IMG` (21 Bilddateien mit Maßen und Bodenlinie) und `SEED`. Direkt nach `IMG` läuft eine Schleife, die `SP[id].H`, `.D` und `.Wd` setzt. Außerdem `SCI`, `INFO` (21 Steckbrief-Texte, nur Kartoffel ist als Originaltext markiert), `ACC_ORDER`, `PH` (8 Phasen von geplant bis abgeerntet)
- Farben: `G1`, `G2`, `G4`, `FMT`, `ORT_BY_FMT`, `FACH_TAG`, `FACH_KEY`
- Übungen und Unterricht: `EX` (21 Übungen für die Startseite), `MAT` (25 Materialien), `UNITS` (8 Unterrichtseinheiten), `FAECHER` (7 Fächer)
- Fortbildung und Meldungen: `FB` (11), `FK_LABEL`, `NEWS` (11)
- AckerWissen: `WK_CATS` (5 Kategorien)
- Darstellungsvarianten: `VARIANTS` (A bis D), `CMP` (Vergleichsmatrix mit 7 Kriterien)
- Personen und Profil: `PEOPLE`, `PEOPLE_ORDER`, `ROLE` (4 Rollen), `SCHOOL`, `TEAM` (5), `COACH`, `MYPROF` (4), `KB` (4 Bereiche). Die Einträge sind Platzhalter, enthalten aber Kontaktdaten-Muster
- Icons: `IC` mit Grundbestand und späten Ergänzungen (`search`, `list`, `hist`, `image`, `pin`, `mail`, `phone`, `logout`, `bm`)
- Zustand: `state` (ein Objekt, dazu dynamisch `assignOpen`, `anim`, `zooming`), `TIP` (Tooltip-Zustand)

### 3.2 Funktionen nach Bereich

- Hilfsfunktionen: `f`, `o0`, `rnd`, `hx`, `shade`, `ic`, `TX`, `hm`, `weekStart`, `weekRange`, `dayDate`, `yearPhase`, `holiday`, `season`, `planTimes`, `fachTag`, `toast`, `keepFocus`, `findInst`, `speciesLoc`
- Logik und Berechnung (Erwartung statt Messung): `calc`, `bedState`, `markers`, `estText`, `vegMarks`, `stProg`, `tasks`, `exercises`, `trainings`, `news`, `weather`, `wkRelevant`, `matScore`, `tipData`, `setWeek`
- Illustrationen: `imgTag`, `seedling`, `plantImg`, `vbox`, `leaf`, `fibr`, `heart`, `bigLeaf`, `strokesOn`, `roundBody`, `plant` (ca. 200 Zeilen), `placeholder`, `ghost`, `drawR`, `thumb`, `soilBlock`, `mound`, `mkDot`, `vegMarksSvg`, `section`, `catArt`
- Render Startseite: `renderNav`, `renderHead`, `renderTwin`, `renderRight` (Aufgaben, Coach-Karte, Wetter), `renderBottom` (Übungen, Fortbildungen, Meldungen), `renderDynamic`, `renderTimeline`, `updateMarker`, `showTip`, `hideTip`, `openInfo`, `closeInfo`, `taskLi`, `exItem`, `exCard`, `fbCard`, `unitCard`, `unitCardU`, `unitArt`
- Render Acker: `viewA`, `viewB`, `viewC` (Wrapper um `ganttSvg(BEDS,false)`), `viewD`, `ganttSvg`, `ring`, `dTile`, `detailA`, `detailB`, `detailC`, `detailVisual`, `bedPanel`, `vegRow`, `vegCard`, `vegView`, `infoBox`
- Render AckerWissen: `renderWissen`
- Render Unterricht: `renderUnterricht`, `renderFach`, `matCard`, `matCardBildVariante` (tot), `matArt` (tot), `renderFachAlt` (tot)
- Render Profil: `renderProfil`, `pCard`, `renderMe`, `kbRing`
- Seitensteuerung: `showPage`, `renderAll`
- Interaktion: ein `click`-Handler mit rund 45 `data-action`-Zweigen (u. a. `nav`, `wk`, `bed`, `veg`, `back`, `task`, `ok`, `later`, `prob`, `probpick`, `resolve`, `uadd`, `usave`, `smenu`, `taskinfo`). Dazu ein `keydown` (Enter und Leertaste für `role=button`, Escape), `change`-Listener für `#demo`, `#tlstyle`, `#variant`, `#role`, Popover-IIFEs für `#sbtn`/`#spop` und `#pbtn`/`#ppop`, ein Pointer-IIFE für die Zeitleiste `#tl` (Drag, Tooltip, Pfeiltasten), ein Collapse-IIFE für die Sidebar (localStorage `ackerNavCollapsed`), `fromHash` und `hashchange`, der Enter-Toast in `#q`.

## 4. Toter Code

| Name | Befund | Begründung |
|---|---|---|
| `renderFachAlt` | tot | Kein Aufruf. `renderUnterricht` ruft nur `renderFach`. Die alte Fassung hat Format-, Jahreszeit- und Dauerfilter für Materialien. In `renderFach` fehlen diese, und `fmt`/`dur` im State werden nur noch im Fach-Handler zurückgesetzt. Vor dem Löschen klären, ob die Filter zurückkommen sollen |
| `matCardBildVariante` | tot | Kein Aufruf. `matCard` ist aktiv. Die Funktion ist die einzige Stelle für `button.uc2-go`, `.uc2-bm` und `IC.hist` |
| `matArt` | tot | Kein Aufruf |
| `ring` | nicht tot | Wird in `dTile` aufgerufen, `dTile` in `viewD` (Variante D) |
| `viewA` bis `viewD` | aktiv | Alle über die Map in `renderTwin` erreichbar. Variante A und C sind Produktentscheidungen, im Dropdown wählbar. `viewC` ist nur ein Wrapper |
| `INFO_ORDER`, `NEWS_K` | tot | Nie referenziert |
| `IC.indoor`, `IC.expand` | tot | Nie referenziert |
| `wprev`, `wnext` | ohne Markup | Im DOM gibt es nur `data-action="wtoday"` |
| `variant` (Action) | ohne Markup | Der Varianten-Wechsel läuft über den `change`-Listener |
| Guard in `detailB` | unerreichbar | `if(state.view.level==='bed')return ''`. `detailVisual` wird nur bei `level 'bed'` aufgerufen |
| `.fcard` (Basisregel) | nicht tot | Die Karte trägt `fcard fc2`, die Basisregel bleibt aktiv |

Auffällig, aber nicht Teil des Löschens: `NEWS` enthält die Meldung „Ferienbetreuung: So klappt die Übergabe an AckerBuddies“ zweimal mit unterschiedlichen KW. `state.assignOpen` und `state.unt.unit` fehlen im Initialobjekt. In Variante D zeigt das Beet-Detail keine Illustration, weil `detailVisual` für D eine leere Zeichenfläche liefert.

## 5. Aufteilungsvorschlag für Branch `refactor/split-files`

Vorgehen: zuerst CSS-Kaskade und toten Code bereinigen, dann mechanisch schneiden. Jeder Schritt wird mit einem Snapshot-Vergleich abgesichert. Diese Session hat kein Git-Repository. Der Branch muss in dem Repo angelegt werden, in dem die Datei gepflegt wird.

### 5.1 CSS (`<link>`-Reihenfolge = bisherige Kaskade)

1. `css/base.css`: Tokens, Reset, Typografie, `.ic`, `.sr`, Fokus, `.card`, `.card-h`, `.chip`, `.sbtn`, `.linkbtn`, `.avatar`, `.mk`, `.pill`, `.bar`, `.prog`, `.hint`, `.log`, `.note`, `.ferien`, `.toast`, `.modal`, `.crumbs`, `.legend`, `.search`, `.wk-h`, `.wk-h2`, `.wk-sub`
2. `css/layout.css`: `.app`, `main`, `.topbar`, `.pmenu`, `.ppop`, `.smenu`, `.spop`, `.head`, Grund-Breakpoints
3. `css/components/nav.css`: nur Ebene 3 (Ebene 1 und 2 für ab 861 px entfernen), `.hub`, `.progbox`, `.collapse`
4. `css/components/start.css`: `.recap`, `.tl*`, `.grid`, `.gridb`, `.rscroll`, `.task*`, `.asg*`, `.who*`, `.addbtn`, `.nv*`, `.wnow`, `.impact`, `.fc`, `.planlink`
5. `css/components/acker.css`: `.twin*`, `.vinfo`, `.cmp`, `.bedg`, `.bcard`, `.bgrid`, `.gantt*`, `.dsec`, `.dtile`, `.dveg`, `.vcols`, `.vcard`, `.vplant`, `.bpanel`, `.vrow`, `.sec`, `.probmenu`, `.stages`, `.stline`, `.stp`, `.sb`, `.infobox`, `.acc*`, `.ib-*`, `.zoom*`, `.soil`, `.ghost`, `.wc`
6. `css/components/wissen.css`: `.wk-cat*`, `.wk-veg`, `.wk-vcard`, `.wk-catHead`, `.wk-list`, `.wk-item`, `.wk-rel`, `.wk-rcard`, `.wk-top`, `.wk-sb`
7. `css/components/unterricht.css`: `.fach*`, `.ulay`, `.uplan`, `.ublock`, `.ut*`, `.uhead`, `.ugrid`, `.xgrid`, `.uc2*`, `.xc3*`, `.ex2`, `.ufilters`, `.usel`, `.umats`, `.uback`
8. `css/components/profil.css`: `.pf-*`, `.prow`, `.pcard`, `.pav`, `.pcont`, `.pchips`, `.padd`, `.pchat`, `.me-*`, `.kb*`, `.kbgo`
9. `css/components/fortbildung.css`: `.fcards`, `.fcard.fc2`, `.fc2*`, `.fk` (nur fc2-Variante)
10. `css/components/footer.css`: `.foot`, `.partners`, `.pgroup`, `.plogos`, `.flinks`

### 5.2 JavaScript (klassische Scripts am Body-Ende, in dieser Reihenfolge)

1. `js/data/schedule.js`: `W0`, `W1`, `TODAY`, `YEAR_PHASES`, `EVENTS`, `HOLIDAYS`, `SUMMER`, `MON1`, `MONTHS`, `MONTHS_L`, `DAY`, `G1`, `G2`, `G4`, `PH`, `TL` (`TL.cw` braucht `W0`/`W1` beim Laden)
2. `js/data/plants.js`: `SP`, `BEDS`, `IMG`, `SEED`, `SCI`, `INFO`, `ACC_ORDER`, danach die Schleife über `IMG` (braucht `SP` und `IMG`). `INFO_ORDER` entfernen
3. `js/data/content.js`: `EX`, `FB`, `FK_LABEL`, `NEWS`, `MAT`, `UNITS`, `FAECHER`, `FMT`, `ORT_BY_FMT`, `FACH_TAG`, `FACH_KEY`, `WK_CATS`, `VARIANTS`, `CMP`, `SCHOOL`, `TEAM`, `COACH`, `MYPROF`, `KB`, `PEOPLE`, `PEOPLE_ORDER`, `ROLE`
4. `js/util.js`: `f`, `o0`, `rnd`, `hx`, `shade`, `hm`, `weekStart`, `weekRange`, `dayDate`, `yearPhase`, `holiday`, `season`
5. `js/icons.js`: `IC`, alle Ergänzungen (`IC.search` usw.), `ic()`. Die Ergänzungen sind Anweisungen auf Modulebene und müssen nach `const IC` stehen
6. `js/state.js`: `state` (mit `assignOpen`, `anim`, `zooming` im Initialobjekt), `TIP`
7. `js/logic/calc.js`: `calc`, `bedState`, `markers`, `estText`, `vegMarks`, `speciesLoc`, `stProg`, `setWeek`
8. `js/logic/tasks.js`: `tasks`, `exercises`, `trainings`, `news`, `weather`, `wkRelevant`, `matScore`, `tipData`
9. `js/illustrations/plant.js`: `imgTag`, `seedling`, `plantImg`, `vbox`, `leaf`, `fibr`, `heart`, `bigLeaf`, `strokesOn`, `roundBody`, `plant`, `placeholder`, `ghost`, `drawR`, `thumb`
10. `js/illustrations/soil.js`: `soilBlock`, `mound`, `mkDot`, `vegMarksSvg`, `section`, `catArt`
11. `js/render/timeline.js`: `renderTimeline`, `updateMarker`, `showTip`, `hideTip`, `openInfo`, `closeInfo`, `TX`
12. `js/render/acker.js`: `viewA` bis `viewD`, `ganttSvg`, `ring`, `dTile`, `detailA` bis `detailC`, `detailVisual`, `bedPanel`, `vegRow`, `vegCard`, `vegView`, `infoBox`
13. `js/render/home.js`: `renderNav`, `renderHead`, `renderTwin`, `renderRight`, `renderBottom`, `renderDynamic`, `taskLi`, `exItem`, `exCard`, `fbCard`, `unitCard`, `unitCardU`, `unitArt`
14. `js/render/wissen.js`: `renderWissen`
15. `js/render/unterricht.js`: `renderUnterricht`, `renderFach`, `matCard`, `planTimes`, `hm`. `renderFachAlt`, `matCardBildVariante`, `matArt` nach Entscheidung entfernen
16. `js/render/profil.js`: `renderProfil`, `pCard`, `renderMe`, `kbRing`
17. `js/main.js`: `showPage`, `renderAll`, `toast`, `keepFocus`, `findInst`, Click- und Keydown-Delegation, Change-Listener, Popover-IIFEs, Zeitleisten-Pointer, Collapse, `fromHash`. Der Aufruf `renderNav(); renderAll(); fromHash();` steht als letzter Befehl

### 5.3 Risiken

1. CSS-Kaskade: Overrides (`.side`, `.app`, `.fk`, `.ugrid`, `.ex2`, `.nav a`, `.grid3`) hängen von Reihenfolge und Medienregeln ab. Ein Split ist nur mit identischer Reihenfolge sicher oder nach vorheriger Bereinigung mit Snapshot. Größtes Risiko.
2. Ladezeit-Seiteneffekte: `TL.cw` braucht `W0`/`W1`. Die Schleife über `IMG` braucht `SP` und `IMG`. `IC`-Ergänzungen brauchen `const IC`. Diese Zeilen dürfen nicht vor ihre Abhängigkeiten rutschen.
3. Globale `const`-Namen liegen über alle klassischen Scripts gemeinsam. Eine doppelte Deklaration (z. B. `f`, `G1`, `IC`, `state`) bricht das ganze Script mit einem Syntaxfehler. Die Seite bleibt dann leer.
4. `"use strict"` gilt pro Script und muss in jede neue Datei.
5. SVG-IDs (`#wc`, `#wcSoil`, `#hatch`, `#soilg` u. a.) werden über CSS `url(#…)` und JS referenziert. Die `<defs>` bleiben im HTML oder müssen vor dem Rendern geladen sein. Die dynamischen `clipPath`-IDs (`cp${bed}-${i}`) sind schon heute doppelungsanfällig.
6. Ein einziger `click`-Handler in `main.js`. Die Vorprüfungen (Aufgabenzuweisung schließen, angeheftete Tooltips schließen) müssen vor der Dispatch-Logik bleiben.
7. Inline-Styles in den JS-Templates (z. B. `style="justify-content:center"`) bleiben beim Split erhalten. Das ist ein späterer Refactor-Kandidat.
8. Externer Google-Fonts-Link. Pfade `img/`, `js/`, `css/` sind relativ. Der Publish-Weg muss Unterordner unterstützen.
9. Platzhalter-Stammdaten in `TEAM`, `COACH`, `MYPROF`, `SCHOOL` enthalten Namen und Kontakt-Muster. Vor einer Weitergabe der aufgeteilten Dateien prüfen.
10. Es gibt keine Tests. Empfehlung: vor und nach dem Split einen HTML-Snapshot (`outerHTML` der Seiten) für jede Kombination aus Variante (A bis D), Rolle (4), Demo-Szenario (4) und mehreren KW (z. B. 9, 17, 26, 36, 46) erstellen und vergleichen. Zusätzlich manuell: Ansicht unter 860 px, Sidebar einklappen, Zeitleisten-Tooltips.

## Fazit in 5 Zeilen

1. Das Artefakt (2643 Zeilen, eine HTML-Datei) wurde nur gelesen, nichts geändert. Der Bericht liegt unter `/home/claude/structure-report.md`.
2. Das CSS (ca. 875 Zeilen) hat drei Sidebar-Ebenen und drei Stufenfarben-Paletten, die sich gegenseitig überschreiben.
3. Das JS (ca. 1630 Zeilen) ist ein Script mit rund 45 `data-action`-Zweigen in einem Click-Handler sowie großen Datenkonstanten für Pflanzen, Übungen und Fortbildungen.
4. Tot sind `renderFachAlt`, `matCardBildVariante`, `matArt`, `INFO_ORDER`, `NEWS_K` und viele alte CSS-Klassen (`.xcard*`, `.ucard`, `.fpic`, `.news*`, `.grid2`, `.grid3*`). `ring` und `viewA` bis `viewD` sind aktiv.
5. Für den Split sind 10 CSS- und 17 JS-Dateien vorgesehen. Die Hauptrisiken sind die CSS-Kaskade, Ladezeit-Abhängigkeiten und globale `const`-Namen. Ein Snapshot-Vergleich ist Pflicht.
