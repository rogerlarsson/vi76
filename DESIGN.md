# vi 76 — Design Document

## 1. Overview & Goals

**vi 76** is a zero-dependency, single-file `vi`-like text editor built in vanilla HTML, CSS, and JavaScript. It is designed to run directly from disk (`file://`) or on static hosting (e.g., GitHub Pages) with no build step.

### Core Goals

* **Single-File Portability:** All markup, styles, and logic reside inside one `index.html`.

* **Authentic Modal Feel:** Core `vi` modes (`NORMAL`, `INSERT`, `VISUAL`, `V-LINE`, `COMMAND`, `SEARCH`), composable motions/operators, and `ex` commands.

* **Responsive Viewport Layout:** The editor window fills the browser viewport minus a clean `16px` margin on all sides.

* **Dual Aesthetic:** Instant toggling between a **1976** green-phosphor terminal theme and a **2026** modern dark slate theme.

* **Resilient Boot & Persistence:** Inline error reporting in the command line and `localStorage` persistence for the buffer and preferences.

## 2. Architecture

The application is organized into four loosely coupled modules inside a single IIFE (`(function () { ... })()`):

1. **Buffer & State Store:** Holds document lines, cursor coordinates, mode, registers, undo/redo history, search state, and pending key sequences.

2. **Input State Machine:** Intercepts keyboard events globally and routes them by active mode.

3. **Motions, Operators & Ex Command Engine:** Computes pure cursor spans, mutates the buffer with undo snapshots, and parses `:` commands.

4. **DOM Renderer & Event Wiring:** Rebuilds the visible editor buffer using `DocumentFragment` and updates the status bar and command line.

### Why an IIFE?

An **IIFE** (**Immediately Invoked Function Expression**) is a JavaScript function that is defined and executed immediately in place:

```js
(function () {
  // state, key parser, ex commands, renderer, event listeners
})();
```

* **How It Works:** Wrapping `function () { ... }` in parentheses tells the parser it is a function *expression* rather than a declaration, and the trailing `()` invokes it as soon as the browser parses it.
* **Scope Isolation:** Keeps internal variables and helpers (`state`, `clamp()`, `doOp()`, `render()`) private instead of leaking them onto `window`.
* **Clean Initialization:** Runs setup (`loadSaved()`, `render()`, event listener wiring) once in a predictable order on page load.
* **Zero-Tooling Compatibility:** Provides module-like boundaries inside a standard inline `<script>` tag, avoiding ES module (`<script type="module">`) restrictions when opened directly over `file://`.
* **Nuances & Alternatives:** A leading semicolon (`;(function () { ... })()`) guards against accidental call-chaining when concatenating scripts. For hosted apps, `<script type="module">` is the modern equivalent with native file-level scoping and deferred execution.

## 3. State & Buffer Model

For browser-scale text editing, lines are stored as an **array of immutable strings** (without trailing newline characters). This keeps linewise operations (`dd`, `yy`, `J`, line numbering, `:s`) straightforward and fast.

```js
const state = {
  lines: ["..."],                 // Document lines
  cursor: { row: 0, col: 0 },     // Active 0-indexed cursor position
  desiredCol: 0,                  // Sticky column for vertical j/k movement
  mode: "NORMAL",                 // NORMAL | INSERT | VISUAL | VISUAL_LINE | COMMAND | SEARCH
  anchor: null,                   // Visual selection start coordinate
  reg: { type: "char", text: "" },// Unnamed register ("char" | "line")
  undoStack: [],                  // Snapshots of { lines, cursor }
  redoStack: [],                  // Redo snapshots
  nu: true,                       // Show line-number gutter
  tabstop: 4,                     // Spaces inserted on Tab in INSERT mode
  filename: "scratch.txt",        // Active buffer name
  modified: false,                // Dirty flag shown as [+] / *
  cmd: "",                        // Active ':' or '/' input buffer
  msg: "",                        // Transient status/error message
  search: { pat: "", dir: 1 },    // Last regex search pattern and direction
  pending: { count: "", op: null, key: "" } // Multi-key accumulator
};
```

### Undo / Redo Strategy

Before any mutating action (`INSERT` entry, `d`, `c`, `p`, `P`, `x`, `r`, `~`, `J`, `:s`, `:q!`), `pushUndo()` captures a shallow copy of `lines` (`state.lines.slice()`) and `cursor`. History is capped at 200 snapshots, and any new edit clears `redoStack`.

### Cursor Clamping

`clamp()` enforces valid bounds after every mutation or mode transition:

* `row` ∈ `[0, lines.length - 1]`

* `col` ∈ `[0, line.length]` in `INSERT` mode

* `col` ∈ `[0, Math.max(0, line.length - 1)]` in all other modes

## 4. Input State Machine

Keyboard events are captured on `window` so typing works immediately even if focus shifts from the scrollable editor container.

### Mode Routing

* **Help Modal Open:** Only `Escape` is handled (closes modal and restores focus).

* **`COMMAND` (`:`) / `SEARCH` (`/`):** Collects printable characters into `state.cmd`, handles `Backspace`, and commits on `Enter`.

* **`INSERT`:** Handles `Enter` (line split), `Backspace` (character delete or line merge), `Tab` (spaces per `tabstop`), arrow navigation, and printable character insertion.

* **`VISUAL` / `VISUAL_LINE`:** Extends selection from `state.anchor` to `state.cursor` on motion keys; applies `d`, `y`, or `c` across the normalized span.

* **`NORMAL`:** Evaluates the pending accumulator in order:

  1. Global `Ctrl+r` (redo).

  2. Active multi-key prefix (`r<char>`, `f<char>`, `gg`).

  3. Numeric count prefix (`1`–`9`, or `0` when a count is already active).

  4. Operator keys (`d`, `y`, `c`) — doubled operators (`dd`, `yy`, `cc`) execute immediately as linewise spans over `count` lines.

  5. Motions (`h`, `j`, `k`, `l`, arrow keys, `w`, `b`, `e`, `0`, `^`, `$`, `G`).

  6. Standalone commands (`i`, `a`, `I`, `A`, `o`, `O`, `v`, `V`, `x`, `~`, `J`, `p`, `P`, `u`, `:`, `/`, `n`, `N`).

## 5. Motions, Operators & Ex Commands

### Composable Spans

Motions return `{ row, col, mode, inc, keepCol }`. When paired with an operator, `normSpan(a, b, mode, inc)` orders `start` and `end` so backward and forward selections share identical deletion/yank logic in `doOp()`.

### Ex Command Parser

`runEx(raw)` dispatches:

* **Line Jump:** `:<number>` moves directly to that 1-indexed line.

* **File & Buffer Commands:** `:w [name]`, `:wq`, `:download [name]`, `:e`, `:q`, `:q!`.

* **Options:** `:set nu`, `:set nonu`, `:set tabstop=N` (`1`–`16`).

* **Substitution:** `:s/pattern/replacement/[flags]` (current line) and `:%s/pattern/replacement/[flags]` (whole buffer).

* **Help:** `:help` / `:h` opens the quick-reference modal.

## 6. Layout, Rendering & Theming

### Viewport Layout

* `body` fills `100vh` with `padding: 16px` and `box-sizing: border-box`.

* `.window` uses `width: 100%; height: 100%; min-height: 0; display: flex; flex-direction: column;` so the editor expands smoothly with the browser window.

* `.editor-scroll` uses `flex: 1 1 auto; min-height: 0; overflow: auto;` to guarantee independent scrolling inside Flexbox in Chromium browsers.

### DOM Rendering

On each state update, `render()` builds a `DocumentFragment` containing one `.line` per buffer entry, an optional `.gutter` line number, and character spans styled for:

* `.cur` (block cursor in `NORMAL`/`VISUAL` modes)

* `.cur-ins` (bar cursor in `INSERT` mode)

* `.vis` (visual selection highlight)

* `.srch` (regex search match highlight)

Four trailing `~` lines are appended below the buffer for classic `vi` visual continuity. All DOM updates use `textContent` and `replaceChildren()` to avoid HTML-injection or parsing quirks.

### Theme System

Themes are implemented purely with CSS custom properties on `html[data-theme="..."]`:

* **`1976`:** Deep charcoal-green terminal chrome, phosphor green text (`#39ff7a`), sharp `0px` corners.

* **`2026`:** Dark slate surfaces, sky-blue accent/cursor (`#38bdf8`), rounded `10px` corners, modern system UI/monospace fonts.

## 7. Persistence & Error Handling

* **`localStorage` Keys:**

  * `vi76_buf_v1` — Stores `{ lines, filename, nu }` when `:w` / `Save` is invoked.

  * `vi76_theme_v1` — Stores `"1976"` or `"2026"`.

* **Runtime Safety:** A global `window.addEventListener("error", ...)` listener surfaces uncaught errors directly inside `#cmdline` so failures are never silent.

