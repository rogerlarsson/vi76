# vi76
A self-contained, single-file `vi`-like editor in the browser. Co-developed with an AI. Use it directly online at [vi 76](https://rogerlarsson.github.io/vi76) 

![vi76 Screenshot](screenshot76.png)

## Features

- **Modes:** `NORMAL`, `INSERT`, `VISUAL` (character), `VISUAL_LINE` (`V`), `COMMAND` (`:`), and `SEARCH` (`/`).
- **Motions & Counts:** `h`, `j`, `k`, `l` (and arrow keys), `w`, `b`, `e`, `0`, `^`, `$`, `gg`, `G`, `f<char>`, plus numeric prefixes (`5j`, `3w`).
- **Operators & Editing:** `d`, `y`, and `c` with motions or doubled (`dd`, `yy`, `cc`), `x`, `p`, `P`, `r<char>`, `J`, `~`, and `u` / `Ctrl+r` undo/redo.
- **Search & Ex Commands:** `/pattern` with `n`/`N`, `:<line>`, `:w [file]`, `:wq`, `:download [file]`, `:e`, `:q`, `:q!`, `:s/old/new/flags`, `:%s/old/new/flags`, `:set nu` / `:set nonu`, `:set tabstop=N`, and `:help`.
- **Persistence & Themes:** Saves buffers and `set nu` preference to `localStorage` on `:w`, supports file open and text download, and toggles between `1976` and `2026` themes.
- **Responsive Viewport:** Automatically sizes to the browser window with a `16px` margin.

