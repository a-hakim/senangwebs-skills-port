---
name: senangwebs
description: Entry-point skill for the SenangWebs family of 26 vanilla JavaScript UI libraries (senangwebs-animations through senangwebs-zero, globals SWA–SWZ, data-swa-* through data-swz-* attributes). Use it whenever you build with, debug, or change any senangwebs-* package. It tells you which library fits a task and links to that library's own SKILLS.md.
---

# SenangWebs Skills

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

This is the main skill for all SenangWebs libraries. It does not repeat the API details. It helps you pick the right library, then sends you to that library's own `SKILLS.md`, which is the authoritative reference.

## How to use this skill

1. **Find the library.** Use the package name (`senangwebs-*`), the global (`SWM`, `SWN`, …), the attribute prefix (`data-swm-*`), or the CSS prefix (`swm-`). If you are starting from a task instead, see [Choose by task](#choose-by-task).
2. **Open its `SKILLS.md`** from the [catalog](#library-catalog). Load only the skills you need.
3. **Follow that skill.** Where it differs from the [shared conventions](#shared-conventions) below, the library's `SKILLS.md` wins.

## Naming scheme

There is one library for each letter of the alphabet, and each prefix is `sw` plus the first letter of the library name:

| Piece | Pattern | Example (Modals) |
|---|---|---|
| Package / repo | `senangwebs-<name>` | `senangwebs-modals` |
| Short name / global | `SW` + first letter | `SWM` |
| HTML attributes | `data-sw<letter>-*` | `data-swm-btn` |
| CSS classes | `sw<letter>-*` | `.swm-overlay` |
| DOM events | `sw<letter>:<event>` | `swn:open`, `swe:tick`, `swf:change` |
| Dist files | `dist/sw<letter>.js`, `.min.js`, `.css` | `dist/swm.js` |

Exceptions are listed under [Known quirks](#known-quirks).

## Library catalog

Each **Skill** cell links to that library's `SKILLS.md` on GitHub.

| Key | Library | Entry / global | Use it for | Skill |
|---|---|---|---|---|
| A | Animations | `SWA.init()` | Animating elements as they scroll into view, using data attributes | [SKILLS.md](https://github.com/a-hakim/senangwebs-animations/blob/main/SKILLS.md) |
| B | Buy | `SWB.refresh()` | A WhatsApp shop: product catalogs, carts, filtering, several stores, checkout | [SKILLS.md](https://github.com/a-hakim/senangwebs-buy/blob/main/SKILLS.md) |
| C | Chatbot | `new SWC.SenangWebsChatbot()` | A website chatbot that replies by keyword, through an OpenRouter-compatible AI, or both | [SKILLS.md](https://github.com/a-hakim/senangwebs-chatbot/blob/main/SKILLS.md) |
| D | Deck | `new SWD()` | Slide presentations from HTML, Markdown or JSON, with themes, transitions and export | [SKILLS.md](https://github.com/a-hakim/senangwebs-deck/blob/master/SKILLS.md) |
| E | Epoch | `new SWE()` | Countdowns to a date, duration timers and live clocks | [SKILLS.md](https://github.com/a-hakim/senangwebs-epoch/blob/main/SKILLS.md) |
| F | Frame | `new SWF()` | A touch-friendly carousel/slider with autoplay and breakpoints | [SKILLS.md](https://github.com/a-hakim/senangwebs-frame/blob/main/SKILLS.md) |
| G | Gallery | `new SWG()` | An accessible image lightbox with captions and keyboard/swipe navigation | [SKILLS.md](https://github.com/a-hakim/senangwebs-gallery/blob/main/SKILLS.md) |
| H | Herd | `new SWH()` | A tab manager that loads pages in iframes on demand and remembers open tabs | [SKILLS.md](https://github.com/a-hakim/senangwebs-herd/blob/master/SKILLS.md) |
| I | Index | `new SWI()` | Searchable, paginated HTML lists built from JSON | [SKILLS.md](https://github.com/a-hakim/senangwebs-index/blob/master/SKILLS.md) |
| J | Jot | `SWJ.init()` | Click-to-copy buttons with copied/failed feedback | [SKILLS.md](https://github.com/a-hakim/senangwebs-jot/blob/main/SKILLS.md) |
| K | Kiln | `new SWK()` | A 3D modeling editor built on Three.js (shapes, transforms, export to GLTF/GLB/STL) | [SKILLS.md](https://github.com/a-hakim/senangwebs-kiln/blob/master/SKILLS.md) |
| L | Loading | auto-init only | A full-page loading screen (spinner, pulse or image) | [SKILLS.md](https://github.com/a-hakim/senangwebs_loading/blob/main/SKILLS.md) |
| M | Modals | `SWM.createModal()` | Modal dialogs with your own content, defined in markup or JS | [SKILLS.md](https://github.com/a-hakim/senangwebs-modals/blob/main/SKILLS.md) |
| N | Notices | `new SWN()` | Promise-based alert, confirm and prompt dialogs, toasts and queues | [SKILLS.md](https://github.com/a-hakim/senangwebs-notices/blob/main/SKILLS.md) |
| O | One | `new SWO()` | An embeddable live HTML/CSS/JS editor with a sandboxed preview and a console | [SKILLS.md](https://github.com/a-hakim/senangwebs-one/blob/master/SKILLS.md) |
| P | Photobooth | `new SWP()` | A browser image editor with layers, blend modes, tools and filters | [SKILLS.md](https://github.com/a-hakim/senangwebs-photobooth/blob/master/SKILLS.md) |
| Q | Quiz | `SWQ.init()` | Quizzes with 5 question types, 3 feedback modes and timers | [SKILLS.md](https://github.com/a-hakim/senangwebs-quiz/blob/main/SKILLS.md) |
| R | Roll | `new SWR()` | A vertical, swipeable media feed in the style of Reels or Shorts | [SKILLS.md](https://github.com/a-hakim/senangwebs-roll/blob/master/SKILLS.md) |
| S | Story | `new SWS()` | Visual novels: scenes, characters and typewriter dialogue | [SKILLS.md](https://github.com/a-hakim/senangwebs-story/blob/master/SKILLS.md) |
| T | Tour | `new SWT.Tour()` | 360° virtual tours (A-Frame), plus a visual no-code editor | [SKILLS.md](https://github.com/a-hakim/senangwebs-tour/blob/master/SKILLS.md) |
| U | Unfold | `new SWU()` | A JSON flowchart viewer and editor that stays in sync with the raw text | [SKILLS.md](https://github.com/a-hakim/senangwebs-unfold/blob/master/SKILLS.md) |
| V | Verse | `data-swv-player` (A-Frame component) | Third-person player controls in A-Frame/WebXR scenes | [SKILLS.md](https://github.com/a-hakim/senangwebs-verse/blob/main/SKILLS.md) |
| W | Whiteboard | `SWW.init()` | A digital whiteboard for vector drawing, with layers and export | [SKILLS.md](https://github.com/a-hakim/senangwebs-whiteboard/blob/master/SKILLS.md) |
| X | Xperience | `new SWX()` | Grid-based games, tutorials and Sokoban-style puzzles | [SKILLS.md](https://github.com/a-hakim/senangwebs-xperience/blob/master/SKILLS.md) |
| Y | Yield | `SWY.initBarChart()` … | Bar, pie and line charts with no dependencies | [SKILLS.md](https://github.com/a-hakim/senangwebs-yield/blob/main/SKILLS.md) |
| Z | Zero | `new SWZ()` | Onboarding walkthroughs that highlight parts of the page step by step | [SKILLS.md](https://github.com/a-hakim/senangwebs-zero/blob/master/SKILLS.md) |

### Extra skill files

Senangwebs-tour also has more detailed agent guides:

- [Architecture overview](https://github.com/a-hakim/senangwebs-tour/blob/master/.agent/skills/architecture.md): how the viewer (`SWT.Tour`) and the editor fit together
- [Tour creation & configuration](https://github.com/a-hakim/senangwebs-tour/blob/master/.agent/skills/tour_creation.md): the JSON format for tours
- [Editor development](https://github.com/a-hakim/senangwebs-tour/blob/master/.agent/skills/editor_development.md): how to change or extend the visual editor

## Choose by task

| You need… | Use |
|---|---|
| A dialog that shows your own markup or content | **Modals** (M) |
| `alert` / `confirm` / `prompt` replacements, toasts, or awaited results | **Notices** (N) |
| A full-page loader that stays until the page has loaded | **Loading** (L) |
| Elements that animate in as you scroll | **Animations** (A) |
| A copy-to-clipboard button | **Jot** (J) |
| A step-by-step walkthrough of your own UI | **Zero** (Z). This is *not* Tour. |
| A 360° panorama tour of a place | **Tour** (T). This is *not* Zero. |
| A horizontal carousel of slides | **Frame** (F) |
| A click-to-enlarge image lightbox | **Gallery** (G) |
| A full-screen vertical swipe feed | **Roll** (R) |
| A slideshow presentation | **Deck** (D) |
| An interactive story with branching dialogue | **Story** (S) |
| A searchable, paginated list from JSON | **Index** (I) |
| Charts | **Yield** (Y) |
| A way to view or edit a JSON structure as a graph | **Unfold** (U) |
| Countdowns, timers or clocks | **Epoch** (E) |
| A shop that checks out over WhatsApp | **Buy** (B) |
| A chat widget, scripted or AI-backed | **Chatbot** (C) |
| A quiz or assessment | **Quiz** (Q) |
| Several pages in tabs inside one shell | **Herd** (H) |
| A live code playground | **One** (O) |
| Image editing | **Photobooth** (P) |
| Freehand drawing, diagramming or a whiteboard | **Whiteboard** (W) |
| 3D modeling | **Kiln** (K) |
| A walkable 3D/WebXR avatar | **Verse** (V) |
| A 2D tile/grid game or puzzle | **Xperience** (X) |

## Shared conventions

These rules apply to every library unless its own `SKILLS.md` says otherwise.

### Workflow

- Each library is its own Git repository (`github.com/a-hakim/senangwebs-<name>`). Work, run commands and commit inside that repository, one repository at a time.
- Before editing, read `README.md`, `package.json` and the source files you will touch. Match the existing style. The libraries use no framework. Most are written in vanilla JS; Zero and One are written in TypeScript.
- Default branches differ: some repositories use `main` and others use `master`. The GitHub links in the catalog point at the right one.

### Compatibility

- Keep the documented API backward compatible: HTML attributes, method signatures, export names, event names, CSS classes and dist filenames.
- When the public API or behavior changes, update `README.md` and that library's `SKILLS.md` too, and keep the examples copy-pasteable.

### Build and release

- `dist/` is the published artifact. Run `npm run build` after any source or CSS change.
- Some libraries also have package checks such as `check:package`, `verify:package`, `test:package` or `npm pack --dry-run`. Run them when you touch entry points or `package.json`.
- Never publish to npm automatically.

### Testing

- **Ask before running unit tests** in any library, unless the user has already allowed it in this session. This includes scripts that call the tests, such as `prepublishOnly`, `check` or `release`. Every `SKILLS.md` ends with this rule.
- Run the commands in the **Validation** section of the library's `SKILLS.md`.
- Check rendering libraries by eye in a browser, because a passing build does not prove they draw anything:
  - Kiln (WebGL canvas)
  - Photobooth and Whiteboard (2D canvas)
  - Tour and Verse (A-Frame scenes)
  - One (iframe preview and console)
  - Roll (video playback and touch)

### Security

- Build dynamic DOM with `createElement` / `textContent`, and use delegated listeners rather than inline handlers.
- Options that accept HTML (`html: true`, `data-swm-content-mode="html"`, `data-swz-tour`, Jot state attributes, and so on) take trusted content only. Plain text is the safe default.
- Deck and Chatbot sanitize HTML with DOMPurify. Keep that in place.
- Only allow `http`/`https` URLs where user data becomes a link (see Buy's `isSafeUrl()`).
- Keep real API keys on the server (Chatbot).

### Lifecycle

- Most libraries auto-initialize from their `data-sw*` container on DOM ready. For content added later, use `refresh()` / `init()` / `autoInit()` to re-scan the page.
- `destroy()` must remove every listener, timer, observer, animation frame and WebGL resource the instance created. Where the library documents it, `destroy()` is idempotent and the element can be initialized again afterwards.

### Shared dependency

- Icons come from `@bookklik/senangstart-icons`. Buy and Gallery copy the few icons they use into their own source, and Kiln, One, Photobooth, Tour and Whiteboard depend on the package or bundle it. Keep the attribution when you add icons.

## Known quirks

Don't remove these. They are documented behavior, and some exist only so older code keeps working.

- **Xperience** reads its grid and positioning attributes as `data-swx-cols`, `data-swx-rows`, `data-swx-unit`, `data-swx-position` and `data-swx-size` from 1.0.4. The older `data-swc-*` spellings (Chatbot's prefix) are still read for backward compatibility. Write `data-swx-*` in new markup, and read the context before you assume an old `data-swc-*` attribute belongs to Chatbot.
- **Whiteboard** starts with `SWW.init()`. The lowercase global `sww` is an alias of `SWW` kept for older code.
- **Zero** defines the global `SWZ` (the constructor) from 0.9.4, and exports `SWZ` as an alias of `SenangWebsZero`. The older namespace global `swz` (`new swz.SenangWebsZero()`) still works. Its dist file is `swz.umd.js`.
- **Buy** creates one shared instance automatically. From 1.4.1, call its methods through the `SWB` global (`SWB.refresh()`, `SWB.addToCart()`, …), and get the instance itself with `SWB.getInstance()`. The instance is also exposed as `window.swb`, so older `window.swb.refresh()` code still works.
- **Verse** registers the A-Frame component `data-swv-player`, which you configure with A-Frame property syntax, not separate data attributes.
- **Tour** and **Chatbot** use namespaced constructors: `SWT.Tour` and `SWC.SenangWebsChatbot`.

## SKILLS.md format

Every library's `SKILLS.md` follows the same layout, so agents can find the same information in the same place.

1. **Frontmatter** with exactly `name` (`senangwebs-<name>`), `description` (one sentence), `version` (must equal `package.json`) and `package`.
2. **Title**: `# SenangWebs <Name> (SW<Letter>)`.
3. **`## Quick Reference`**: the bullets `Purpose`, `Entry` (source → published files), `Global`, `Types` (only when declarations ship), `Dependencies` (runtime) and `Scripts` (every script in `package.json`, in order). An optional `Node.js (development)` bullet goes last.
4. **`## Workflow`**: starts with "Work from the repository root." It names the CSS prefix and, in bold, any visual check the library needs. It never contains local file paths.
5. **`## HTML Data Attributes`**: only when the library reads `data-sw<letter>-*` attributes.
6. **`## JavaScript API`**, with `###` subsections such as Methods, Events, Options or Lifecycle.
7. Optional library-specific sections such as Controls or a data model, placed here.
8. **`## Focus Areas`**, then **`## Implementation Guidance`**.
9. **`## Validation`** last: a `bash` block of commands, notes on which scripts run the unit tests, and this closing line:
   > Ask the user before running any unit tests, including scripts that run them, unless they have already allowed it in this session.

## Maintaining this index

When you add, rename or retire a library:

1. Add or update its row in the [catalog](#library-catalog), with the correct GitHub branch, and in [Choose by task](#choose-by-task).
2. Make sure the library has a `SKILLS.md` at its root that follows the [SKILLS.md format](#skillsmd-format).
3. Keep version numbers in each library's own `SKILLS.md`, not here, so this index doesn't drift out of date.
