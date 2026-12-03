# TASKS.md

New apps to build. Each is a client-side-only SPA in its own folder (`<app-name>/index.html`), following `AGENTS.md`.

Every app uses the top-level `index.html` as its style reference: the same base styles (Helvetica, `#fefefe` background, the plain `#2e5cb8` bar with a shadow at the top, a centered `#wrapper` up to 800px wide, `#606060` links), with an `<h1>` naming the app and the app itself filling the page below it.

## morse-code

A Morse code reference and translator, organized in tabs:

- **Code** — the Morse code table itself: letters, digits, and common punctuation with their codes.
- **Translate** — type arbitrary text and see its Morse code rendering live.
- The dot and dash characters are customizable via drop-downs, defaulting to the usual `.` and `-` (offer alternatives such as `·`/`−`, `•`/`—`, `●`/`▬`). The choice applies to every tab.

## roman-numeral-explorer

Convert numbers to Roman numerals:

- An input at the top: type a number and see it converted below. Input and output are large and easy to read.
- Below that, a section explaining the rules of Roman numerals and their limits: the largest standard value (3999, MMMCMXCIX) and why, and whether they support zero, negative numbers, or fractions (with the historical notes: *nulla*/N for zero, the duodecimal fractions such as S for ½, and the vinculum for larger numbers).
- Out-of-range or invalid input gets a clear message instead of a wrong answer.

## ascii-explorer

Explore the ASCII character set, with two views:

- **Table** — the main view: all 128 ASCII characters (0–127) in a table with their decimal and hex values, showing names for control characters (NUL, LF, DEL, ...).
- **Character** — select any character to see it large, with its decimal, hex, binary, octal, Unicode code point (`U+0041`), HTML entity, and name. Include a way back to the table and to step to the previous/next character.
- Each character view should have its own URL (e.g. `#65`), so it can be linked and the back button works.
