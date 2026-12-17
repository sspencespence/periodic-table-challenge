# ⚛️ Periodic Table Challenge

A single-file, offline-capable web game for learning the periodic table. Type element names to reveal them on a neon-styled table, in one of three game modes.

No build step, no dependencies, no network access required: open the HTML file in a browser and play.

## Features

- **Three game modes** (see below): user-led, sequential and random
- **No timer**: learn at your own pace
- **UK / US spelling** for the displayed names (both spellings are always accepted as answers)
- **Dark and light themes**; dark neon is the default
- **Optional helpers**: accept chemical symbols as answers, show atomic numbers on hidden tiles, show or hide names on revealed tiles, hints, skip
- **Saved state**: settings and per-mode progress persist in the browser
- **Fully self-contained**: one HTML file with inline CSS and JavaScript, works offline
- Responsive layout: the table scrolls sideways on narrow screens while the input panel stays fixed

## Getting started

Open `periodic-table-game.html` in any modern browser (double-click it, or drag it into a browser window).


## How to play

Type the name of an element into the large text box and press **Enter** or click **Submit**. Correct answers reveal the element on the table; incorrect answers shake the input box and let you try again.

### Game modes

| Mode | Behaviour |
|------|-----------|
| **User-led** | The table starts blank. Name any element, in any order, to reveal it. |
| **Sequential** | Name the elements in order of atomic number, starting from hydrogen. The next element is highlighted with a bold border. |
| **Random** | A random unrevealed element is highlighted with only its atomic number shown. Name it to reveal it and move on. **Skip** passes on the current element (it returns later). |

In Sequential and Random modes, the **Hint** button shows the first letter and length of the answer.

### Settings (⚙ cog, top right)

| Setting | Description |
|---------|-------------|
| Game mode | Switch between user-led, sequential and random |
| Spelling | UK (aluminium, caesium) or US (aluminum, cesium) display names |
| Theme | Dark or light |
| Accept chemical symbols | Allows answers such as `Fe` as well as `Iron` |
| Show atomic numbers on hidden elements | Applies to User-led and Sequential modes (never in Random, where only the target's number is shown) |
| Show element names on revealed tiles | Hide names to test symbol recall |
| Reset progress | Clears progress for the current mode only (asks for confirmation) |

Answers ignore case, spaces and hyphens. `Sulphur` is accepted as well as `Sulfur`.

## Data persistence

State is stored in the browser's `localStorage` under two keys:

| Key | Contents |
|-----|----------|
| `ptc-cfg` | Settings: `mode`, `lang`, `theme`, `sym`, `nums`, `names` |
| `ptc-prog` | Progress: `user` (array of atomic numbers found), `seq` (count completed), `rand` (array found), `target` (current random element) |

All reads and writes are wrapped in `try/catch`, so the game still works (without saving) if storage is unavailable, for example in some private-browsing modes. Storage is per browser and per origin, so progress does not carry across browsers, devices or different URLs. To clear everything manually, delete those two keys in your browser's developer tools.

## Project structure

```
.
├── periodic-table-game.html   # the entire game (HTML + CSS + JS)
└── README.md
```

## Code overview

Everything lives in `periodic-table-game.html`, in three sections: `<style>`, the markup, and a single `<script>`.

### Element data

| Constant | Purpose |
|----------|---------|
| `S` | Array of 118 symbols, indexed by atomic number − 1 |
| `N` | Array of 118 names (UK spelling) |
| `USN` | US display-name overrides (`{13: "Aluminum", 55: "Cesium"}`) |
| `ALT` | Extra accepted answers (`{13: ["aluminum"], 55: ["cesium"], 16: ["sulphur"]}`) |
| `SETS` / `cat(z)` | Category membership; anything not listed falls back to lanthanide, actinide or transition metal |
| `CATS` | Category display names, also used for the legend |
| `pos(z)` | Maps an atomic number to a `[row, column]` position on the CSS grid |

### Layout

The table is an 18-column CSS grid. Rows 1-7 are the main table, row 8 is a spacer, and rows 9-10 hold the lanthanides and actinides. Sizes use container query units (`cqw`) so the whole table scales with its width. On screens 1000px or wider, the input panel is absolutely positioned over the empty area at the top of the table; below that it flows above the table.

### Game logic

| Function | Role |
|----------|------|
| `isFound(z)` / `done()` | Whether an element is revealed, and the progress count, per mode |
| `target()` / `pick()` | The element to highlight in sequential/random modes |
| `submit()` | Normalises input, validates it against the current mode, updates progress |
| `render()` | Redraws all 118 tiles, the prompt, the counter and the settings controls from current state |
| `save()` | Writes `cfg` and `prog` to `localStorage` |

The pattern is simple: mutate `cfg` / `prog`, call `save()`, then `render()`.

### Theming

Colours are CSS custom properties on `:root`, with overrides under `:root[data-theme=light]`. Category colours are the `--alk`, `--ae`, `--tm`, `--basic`, `--semi`, `--nm`, `--hal`, `--noble`, `--lan` and `--act` variables.

## Common changes

**Add a new setting**
1. Add a default to the `cfg` object near the top of the script.
2. Add a `.seg` button group, or an `<input type="checkbox" data-k="yourKey">`, to the settings modal. The existing handlers pick up `data-k` automatically.
3. Use `cfg.yourKey` in `render()` or `submit()`.

**Add another accepted spelling**: add an entry to `ALT` (lowercase, no spaces or hyphens).

**Add another language**: add a names array, extend the `lang` segmented control, and have `dname(z)` return from the chosen array.

**Change colours**: edit the CSS variables at the top of the stylesheet.

## Browser support

Any modern evergreen browser (Chrome, Edge, Firefox, Safari). The page relies on CSS container queries and `color-mix()`, so very old browsers are not supported.

## Ideas for future work

- Additional languages
- Study modes by group or category (for example, only the alkali metals)
- Symbol-to-name and name-to-symbol quiz variants
- Stats such as accuracy and streaks
- Export and import of progress

