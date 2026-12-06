---
name: senangwebs
description: Entry-point skill for the SenangWebs family of 26 vanilla JavaScript UI libraries (senangwebs-animations through senangwebs-zero, globals SWA–SWZ, data-swa-* through data-swz-* attributes). Use it whenever you build with, debug, or change any senangwebs-* package. It tells you which library fits a task and links to that library's own SKILLS.md.
---

# SenangWebs Skills

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Diese Übersetzung wurde maschinell unterstützt. Das [englische README](README.md) ist die maßgebliche Referenz. Codebeispiele und API-Bezeichner bleiben unverändert.

Dies ist die Hauptkompetenz für alle SenangWebs Bibliotheken. Es wiederholt die API-Details nicht. Es hilft Ihnen, die richtige Bibliothek zu wählen, und schickt Sie dann zur eigenen `SKILLS.md` dieser Bibliothek, die die autoritäre Referenz ist.

<a id="how-to-use-this-skill"></a>
## Wie man diese Fähigkeit nutzt

1. **Finden Sie die Bibliothek.** Verwenden Sie die Packungsbezeichnung (`senangwebs-*`), die globale (`SWM`, `SWN`, ...), das Attributpräfix (`data-swm-*`), oder das CSS-Präfix (`swm-`). Wenn Sie stattdessen mit einer Aufgabe beginnen, [Wählen Sie nach Aufgabe](#choose-by-task).
2. **Öffnen Sie `SKILLS.md`** von der [Katalog](#library-catalog). Lade nur die Fähigkeiten ein, die du brauchst.
3. **Verfolgen Sie diese Fähigkeit.** Bei Unterschieden zwischen [gemeinsame Konventionen](#shared-conventions) Und hier unten ist die Bibliothek. `SKILLS.md` Sie gewinnt.

<a id="naming-scheme"></a>
## Namensregelung

Es gibt eine Bibliothek für jeden Buchstaben des Alphabets, und jedes Präfix ist `sw` plus der erste Buchstabe des Namen der Bibliothek:

| Stück | Muster | Beispiel (Modelle) |
|---|---|---|
| Paket / Repo | `senangwebs-<name>` | `senangwebs-modals` |
| Kurzname / globale | `SW` + Erster Buchstabe | `SWM` |
| HTML-Attribute | `data-sw<letter>-*` | `data-swm-btn` |
| CSS-Klassen | `sw<letter>-*` | `.swm-overlay` |
| DOM-Veranstaltungen | `sw<letter>:<event>` | `swn:open`, `swe:tick`, `swf:change` |
| Dist-Dateien | `dist/sw<letter>.js`, `.min.js`, `.css` | `dist/swm.js` |

Die Ausnahmen sind unter [bekannte Unregelmäßigkeiten](#known-quirks) aufgeführt.

<a id="library-catalog"></a>
## Bibliothekskatalog

Jede **Skill**-Zelle verlinkt mit dem `SKILLS.md` dieser Bibliothek auf GitHub.

| Schlüssel | Bibliothek | Eintritt / globale | Verwenden Sie es für | Fähigkeiten |
|---|---|---|---|---|
| A | Animationen | `SWA.init()` | Animierung von Elementen, wenn sie in die Sicht scrollen, mit Datenattributen | [SKILLS.md](https://github.com/a-hakim/senangwebs-animations/blob/main/SKILLS.md) |
| B | Kaufen | `SWB.refresh()` | Ein WhatsApp-Shop: Produktkatalog, Warenwagen, Filterung, mehrere Geschäfte, Kasse | [SKILLS.md](https://github.com/a-hakim/senangwebs-buy/blob/main/SKILLS.md) |
| C | Chatbot | `new SWC.SenangWebsChatbot()` | Ein Web-Chatbot, der mit einem Schlüsselwort antwortet, über eine OpenRouter-kompatible KI oder beides | [SKILLS.md](https://github.com/a-hakim/senangwebs-chatbot/blob/main/SKILLS.md) |
| D | Deck | `new SWD()` | Slide-Präsentationen aus HTML, Markdown oder JSON mit Themen, Übergängen und Export | [SKILLS.md](https://github.com/a-hakim/senangwebs-deck/blob/master/SKILLS.md) |
| E | Epoche | `new SWE()` | Rückzählung bis zu einem Datum, Dauerzeitpunkten und Live-Uhren | [SKILLS.md](https://github.com/a-hakim/senangwebs-epoch/blob/main/SKILLS.md) |
| F | Rahmen | `new SWF()` | Eine berührungsfreundliche carousel/slider mit Autoplay und Breakpoints | [SKILLS.md](https://github.com/a-hakim/senangwebs-frame/blob/main/SKILLS.md) |
| G | Galerie | `new SWG()` | Eine zugängliche Bild-Lichtbox mit Untertiteln und keyboard/swipe Navigation | [SKILLS.md](https://github.com/a-hakim/senangwebs-gallery/blob/main/SKILLS.md) |
| H | Herd | `new SWH()` | Ein Tab-Manager , der auf Wunsch Seiten in Iframes lädt und sich offene Tabs erinnert | [SKILLS.md](https://github.com/a-hakim/senangwebs-herd/blob/master/SKILLS.md) |
| I | Index | `new SWI()` | Durchsuchbare, paginierte HTML-Listen aus JSON | [SKILLS.md](https://github.com/a-hakim/senangwebs-index/blob/master/SKILLS.md) |
| J | - Schritt | `SWJ.init()` | Klick-zu-Kopie-Taste mit copied/failed Rückmeldung | [SKILLS.md](https://github.com/a-hakim/senangwebs-jot/blob/main/SKILLS.md) |
| K | Kühne | `new SWK()` | Ein 3D-Modellierungseditor auf Three.js (Formen, Transformationen, Export zu GLTF/GLB/STL) | [SKILLS.md](https://github.com/a-hakim/senangwebs-kiln/blob/master/SKILLS.md) |
| L | Verladung | nur automatisch eingeschaltet | Ein Vollseiten-Ladebildschirm (Pulse oder Bild) | [SKILLS.md](https://github.com/a-hakim/senangwebs_loading/blob/main/SKILLS.md) |
| M | Modale | `SWM.createModal()` | Modal-Dialogs mit eigenen Inhalten, definiert in Markup oder JS | [SKILLS.md](https://github.com/a-hakim/senangwebs-modals/blob/main/SKILLS.md) |
| N | Bekanntmachungen | `new SWN()` | Auf Versprechen basierende Warnungen, Bestätigungen und Anfragen | [SKILLS.md](https://github.com/a-hakim/senangwebs-notices/blob/main/SKILLS.md) |
| O | Einer | `new SWO()` | Ein Live-Spiel HTML/CSS/JS Redakteur mit Sandbox-Vorsicht und Konsole | [SKILLS.md](https://github.com/a-hakim/senangwebs-one/blob/master/SKILLS.md) |
| P | Fotobooth | `new SWP()` | Ein Browserbildrediger mit Schichten, Mischmodus, Werkzeugen und Filtern | [SKILLS.md](https://github.com/a-hakim/senangwebs-photobooth/blob/master/SKILLS.md) |
| Q | Quiz | `SWQ.init()` | Quiz mit 5 Fragen, 3 Feedback-Modus und Timer | [SKILLS.md](https://github.com/a-hakim/senangwebs-quiz/blob/main/SKILLS.md) |
| R | Rollen | `new SWR()` | Ein vertikaler, drehbarer Medienfeed im Stil von Walzen oder Shorts | [SKILLS.md](https://github.com/a-hakim/senangwebs-roll/blob/master/SKILLS.md) |
| S | Geschichte | `new SWS()` | Bildromanen: Szenen, Charaktere und Schreibmaschinen-Dialog | [SKILLS.md](https://github.com/a-hakim/senangwebs-story/blob/master/SKILLS.md) |
| T | Tour | `new SWT.Tour()` | 360° virtuelle Touren (A-Frame) sowie ein visueller Code-Editor | [SKILLS.md](https://github.com/a-hakim/senangwebs-tour/blob/master/SKILLS.md) |
| U | Entfaltet | `new SWU()` | Ein JSON-Flowchart-Viewer und -Editor, der mit dem Rohtext synchron bleibt | [SKILLS.md](https://github.com/a-hakim/senangwebs-unfold/blob/master/SKILLS.md) |
| V | Vers | `data-swv-player` (A-Frame-Komponente) | 3. Personen-Spieler-Kontrolle in A-Frame/WebXR Szenen | [SKILLS.md](https://github.com/a-hakim/senangwebs-verse/blob/main/SKILLS.md) |
| W | Weißbrett | `SWW.init()` | Ein digitales Whiteboard für Vektorzeichnungen mit Schichten und Export | [SKILLS.md](https://github.com/a-hakim/senangwebs-whiteboard/blob/master/SKILLS.md) |
| X | Erfahrungen | `new SWX()` | Gridbasierte Spiele, Tutorials und Puzzles im Sokoban-Stil | [SKILLS.md](https://github.com/a-hakim/senangwebs-xperience/blob/master/SKILLS.md) |
| Y | Ertrag | `SWY.initBarChart()` … | Tabellen, Tabellen und Tabellen ohne Abhängigkeiten | [SKILLS.md](https://github.com/a-hakim/senangwebs-yield/blob/main/SKILLS.md) |
| Z | Null | `new SWZ()` | Einbettungs-Walkthroughs, die Teile der Seite Schritt für Schritt hervorheben | [SKILLS.md](https://github.com/a-hakim/senangwebs-zero/blob/master/SKILLS.md) |

<a id="extra-skill-files"></a>
### Zusätzliche Fähigkeitsdateien

Die Senangwebs-Tour bietet auch detailliertere Agentenführer:

- [Überblick über die Architektur](https://github.com/a-hakim/senangwebs-tour/blob/master/.agent/skills/architecture.md): wie der Betrachter (`SWT.Tour`) und der Redakteur passen zusammen
- [Tour Erstellung & Konfiguration](https://github.com/a-hakim/senangwebs-tour/blob/master/.agent/skills/tour_creation.md): das JSON-Format für Touren
- [Editorentwicklung](https://github.com/a-hakim/senangwebs-tour/blob/master/.agent/skills/editor_development.md): Wie man den visuellen Editor ändert oder erweitert

<a id="choose-by-task"></a>
## Wählen Sie nach Aufgabe

| Du brauchst... | Verwendung |
|---|---|
| Ein Dialog, der Ihre eigene Markierung oder Inhalt zeigt | **Modale** (M) |
| `alert` / `confirm` / `prompt` Ersatz, Toast oder erwartete Ergebnisse | **Bekanntmachungen** (N) |
| Ein Vollseitenladen, der bis zum Laden der Seite bleibt | **Verladung** (L) |
| Elemente, die sich beim Scrollen animieren | **Animationen** (A) |
| Eine Kopie-zu-Clipboard-Taste | **- Schritt** (J) |
| Ein Schritt-für-Schritt Durchgang durch Ihre eigene Benutzeroberfläche | **Null** (Z). Das ist nicht Tour. |
| Eine 360° Panorama-Tour eines Ortes | **Tour** (T). Das ist nicht Null. |
| Ein horizontales Karussell von Folien | **Rahmen** (F) |
| Ein Bild-Lichtbox mit einem Klick auf das Vergrößern | **Galerie** (G) |
| Vollbildschirm-Vertikal-Swipe-Feed | **Rollen** (R) |
| Eine Präsentation der Slideshow | **Deck** (D) |
| Eine interaktive Geschichte mit einem verzweigten Dialog | **Geschichte** (S) |
| Eine durchsuchbare, paginierte Liste aus JSON | **Index** (I) |
| Grafiken | **Ertrag** (Y) |
| Eine Art, eine JSON-Struktur als Grafik zu sehen oder zu bearbeiten | **Entfaltet** (U) |
| Rückzählung, Timer oder Uhren | **Epoche** (E) |
| Ein Shop, der über WhatsApp abruft | **Kaufen** (B) |
| Ein Chat-Widget, mit Drehbuch oder KI unterstützt | **Chatbot** (C) |
| Ein Quiz oder eine Bewertung | **Quiz** (Q) |
| Mehrere Seiten in Tabs innerhalb einer Schale | **Herd** (H) |
| Ein Live-Code-Spielplatz | **Einer** (O) |
| Bildbearbeitung | **Fotobooth** (P) |
| Freihandzeichnungen, Diagramme oder Whiteboard | **Weißbrett** (W) |
| 3D-Modellierung | **Kühne** (K) |
| Ein Laufzeug 3D/WebXR Avatar | **Vers** (V) |
| A 2D tile/grid Spiel oder Puzzle | **Erfahrungen** (X) |

<a id="shared-conventions"></a>
## Gemeinsame Kongresse

Diese Regeln gelten für jede Bibliothek, es sei denn, die eigene `SKILLS.md` sagt etwas anderes.

<a id="workflow"></a>
### Arbeitsablauf

- Jede Bibliothek hat ihr eigenes Git-Repository (`github.com/a-hakim/senangwebs-<name>`). Arbeiten, Befehle ausführen und sich in diesem Repository einsetzen, ein Repository nach dem anderen.
- Lesen Sie vor der Bearbeitung `README.md`, `package.json` und die Quelldateien, die Sie berühren. Passt dem bestehenden Stil. Die Bibliotheken verwenden keine Rahmenbedingungen. Die meisten sind in Vanille JS geschrieben; Zero und One sind in TypeScript geschrieben.
- Standardzweige unterscheiden sich: Einige Repositories verwenden `main` und andere verwenden `master`. Die GitHub-Verbindungen in dem Katalogpunkt rechts.

<a id="compatibility"></a>
### Kompatibilität

- Halten Sie die dokumentierte API rückwärtskompatibel: HTML-Attribute, Methodensignaturen, Exportnamen, Ereignisnamen, CSS-Klassen und Dist-Dateinamen.
- Wenn sich die öffentliche API oder das Verhalten ändert, aktualisieren Sie `README.md` und auch das `SKILLS.md` dieser Bibliothek und halten Sie die Beispiele kopierbar.

<a id="build-and-release"></a>
### Aufbau und Freisetzung

- `dist/` ist das veröffentlichte Artefakt. Führen Sie `npm run build` nach einer Quelle- oder CSS-Änderung aus.
- Einige Bibliotheken haben auch Paketkontrollen wie `check:package`, `verify:package`, `test:package` oder `npm pack --dry-run`. Führen Sie sie durch, wenn Sie Eingangspunkte berühren oder `package.json`.
- Veröffentlichen Sie niemals automatisch auf npm.

<a id="testing"></a>
### Prüfungen

- **Fragen Sie, bevor Sie Einheitstests durchführen** in jeder Bibliothek, es sei denn, der Nutzer hat dies bereits in dieser Sitzung gestattet. Dazu gehören Skripte, die die Tests anrufen, wie z.B. `prepublishOnly`, `check` oder `release`. Jeder `SKILLS.md` Endet mit dieser Regel.
- Führen Sie die Befehle im Abschnitt **Validation** der Bibliothek `SKILLS.md` aus.
- Überprüfen Sie die Rendering-Bibliotheken im Browser, da ein passierendes Build nicht beweist, dass sie etwas zeichnen:
  - Ofen (WebGL-Leinwand)
  - Fotobooth und Whiteboard (2D-Bild)
  - Tour und Vers (A-Frame-Szenen)
  - Einer (iframe Vorschau und Konsole)
  - Roll (Video-Aufspiel und Berührung)

<a id="security"></a>
### Sicherheit

- Erstellen Sie dynamische DOM mit `createElement` / `textContent` und verwenden Sie delegierte Hörer statt Inline-Handlers.
- Optionen, die HTML akzeptieren`html: true`, `data-swm-content-mode="html"`, `data-swz-tour`, Jot-Status-Attribute usw.) nur vertrauenswürdige Inhalte einnehmen. Klartext ist die sichere Standardlösung.
- Deck und Chatbot sanitieren HTML mit DOMPurify. Halten Sie das an Ort und Stelle.
- Nur `http`/`https`-URLs gestatten, in denen Benutzerdaten zu einem Link werden (siehe Buy's `isSafeUrl()`).
- Halten Sie echte API-Schlüssel auf dem Server (Chatbot).

<a id="lifecycle"></a>
### Lebenszyklus

- Die meisten Bibliotheken initialisieren sich automatisch von ihren `data-sw*` Container auf DOM bereit. Für spätere Inhalte verwenden `refresh()` / `init()` / `autoInit()` um die Seite neu zu scannen.
- `destroy()` muss jeden Hörer, Timer, Beobachter, Animationsrahmen und WebGL-Ressource entfernen, den die Instance erstellt hat. Wenn die Bibliothek sie dokumentiert, ist `destroy()` idempotent und das Element kann später erneut initialisiert werden.

<a id="shared-dependency"></a>
### Gemeinsame Abhängigkeit

- Die Icons stammen von `@bookklik/senangstart-icons`. Buy and Gallery kopieren die wenigen Ikonen, die sie verwenden, in ihre eigene Quelle, und Kiln, One, Photobooth, Tour und Whiteboard hängen vom Paket ab oder bündeln es. Bewahren Sie die Attribution, wenn Sie Symbole hinzufügen.

<a id="known-quirks"></a>
## Bekannte Eigenheiten

Nehmen Sie diese nicht weg. Sie sind dokumentiertes Verhalten, und einige existieren nur so, dass älterer Code funktioniert.

- **Erfahrungen** Liest seine Grid- und Positionierungsattribute als `data-swx-cols`, `data-swx-rows`, `data-swx-unit`, `data-swx-position` und `data-swx-size` von 1.0.4. Die älteren `data-swc-*` Die Schreibweise (Chatbots Präfix) wird immer noch für die Rückwärtskompatibilität gelesen. Schreiben `data-swx-*` in neuen Markup, und lesen Sie den Kontext, bevor Sie eine alte `data-swc-*` Das Attribut gehört Chatbot.
- **Weißbrett** beginnt mit `SWW.init()`. Die Kleingriffe Global `sww` ist ein Alias von `SWW` für ältere Codes gehalten.
- **Null** definiert die globale `SWZ` (der Hersteller) ab 0,9.4 und Ausfuhren `SWZ` als Alias von `SenangWebsZero`. Der ältere Namenspace global `swz` (`new swz.SenangWebsZero()`) noch funktioniert. Seine letzte Datei ist `swz.umd.js`.
- **Kaufen** erstellt automatisch eine gemeinsame Instanz. Ab 1.4.1 werden ihre Methoden durch die `SWB` (`SWB.refresh()`, `SWB.addToCart()`, ...), und die Instanz selbst mit `SWB.getInstance()`. Der Fall wird auch als `window.swb`, so älter `window.swb.refresh()` Der Code funktioniert immer noch.
- **Verse** registriert die A-Frame-Komponente `data-swv-player`, die Sie mit der Syntax der A-Freme-Eigenschaft konfigurieren und nicht mit separaten Datenattributen.
- **Tour** und **Chatbot** Benutzen Sie Namenspaßige Konstruktoren: `SWT.Tour` und `SWC.SenangWebsChatbot`.

<a id="skillsmd-format"></a>
## Format SKILLS.md

Die `SKILLS.md` jeder Bibliothek folgt demselben Layout, so dass Agenten die gleichen Informationen am selben Ort finden können.

1. **Vormaterialien** mit exakt `name` (`senangwebs-<name>`), `description` (ein Satz), `version` (muss gleich sein) `package.json`) und `package`.
2. **Title**: `# SenangWebs <Name> (SW<Letter>)`.
3. **`## Quick Reference`**Die Kugeln . `Purpose`, `Entry` (Quelle → veröffentlichte Dateien), `Global`, `Types` (nur wenn die Erklärungen übertragen werden), `Dependencies` (Laufzeit) und `Scripts` (jedes Drehbuch in `package.json`, in Reihenfolge). Eine Wahl `Node.js (development)` Die Kugel geht zuletzt.
4. **`## Workflow`**: beginnt mit "Work from the repository root. " Es benennt das CSS-Präfix und in Fettdruck jede visuelle Überprüfung, die die Bibliothek benötigt. Es enthält nie lokale Dateiwege.
5. **`## HTML Data Attributes`**: nur wenn die Bibliothek liest `data-sw<letter>-*` Eigenschaften.
6. **`## JavaScript API`**, mit `###` Unterabschnitte wie Methoden, Ereignisse, Optionen oder Lebenszyklus.
7. Optionelle Bibliotheksspezifische Abschnitte wie Steuerungen oder ein Datenmodell, hier platziert.
8. **`## Focus Areas`**, dann **`## Implementation Guidance`**.
9. **`## Validation`** zuletzt: ein Kommandoblock `bash`, Notizen, auf denen die Schriften die Einheitstests ausführen, und diese Abschlusszeile:
   > Fragen Sie den Benutzer, bevor Sie Einheitstests ausführen, einschließlich der Skripte, die sie ausführen, es sei denn, er hat dies bereits in dieser Sitzung gestattet.

<a id="maintaining-this-index"></a>
## Aufrechterhaltung dieses Index

Wenn Sie eine Bibliothek hinzufügen, umbenennen oder zurückziehen:

1. Hinzufügen oder aktualisieren [Katalog](#library-catalog), mit der richtigen GitHub-Niederlassung, und in [Wählen Sie nach Aufgabe](#choose-by-task).
2. Stellen Sie sicher, dass die Bibliothek eine `SKILLS.md` an der Wurzel hat, die dem [SKILLS.md Format](#skillsmd-format) folgt.
3. Halten Sie die Versionennummern in der eigenen `SKILLS.md` jeder Bibliothek, nicht hier, damit dieser Index nicht veraltet wird.
