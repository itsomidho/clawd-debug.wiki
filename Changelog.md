Every release of clawd-debug, newest first, as published on [GitHub](https://github.com/itsomidho/clawd-debug/releases).

## v0.7.0 · 2026-10-28

- The code card's header shows the file name whole and its folder from the project (tabdeal-wp-academy/.clawd-debug); a long folder outside the project is cut from the front, keeping its end.
- The mouse wheel scrolls the code (or the details, whichever it is over), and a scrollbar at the code's right edge shows where you are; click or drag it to jump.
- A long line no longer wraps onto a second row and pushes another line out of the window.

## v0.6.0 · 2026-10-28

- The helper starts the first time you debug in a session and stops after 10 minutes idle, so sessions that never debug run no helper.
- /dbg break file:line sets a breakpoint and shows the file without running anything (clawd-logs' Debug button uses it).
- A plugin icon, and a workflow that tags and releases each version bump on main.

## v0.5.2 · 2026-10-28

- **Clearer idle header**: with nothing running, the header reads "b: ● breakpoint on the cursor line · or click a line number", drawn like the step bar's keys, instead of a dim sentence repeating the `t` button.

## v0.5.1 · 2026-10-28

- **The pane takes clicks**: tabs and "? keys" open on a click; a click on a line number sets or clears its breakpoint, on the code moves the cursor; a value row opens or folds on a click, a test case reruns alone; each watch has a ✕, and the Watch tab a "+ Add watch". Keys work as before.

## v0.4.1 · 2026-10-28

- **Sessions open about 0.6 s sooner**: `/dbg` and the debug tools are registered without holding up the session's start; they are still in place before the first prompt. A failed registration goes to the debug log.

## v0.5.0 · 2026-10-27

- **Test cases**: Claude writes test data as cases with the results they should give; a Cases tab shows ✓/✗ with expected and actual values, and ↵ or `f` reruns a failing case alone, stopping at your breakpoints.
- **Step bar**: buttons for next, into, out, continue, stop, run, test data, rerun failing and explain. The pane takes the keys when the program stops, so no click is needed.
- **Explain**: `x` asks Claude to explain the current stop.
- **New look**, shared with clawd-git: framed cards, a status chip, pill tabs with counts, values coloured by type, and Codicons with a Nerd Font (`icons` setting).

## v0.4.0 · 2026-10-26

- **Conditional breakpoints**: `B` on a line stops there only when a condition is true (`$price > 100`, `i == 41`), drawn ◆; `B` again edits it. Python, Node and PHP evaluate the condition natively.
- **For Claude**: `debug_start` and `debug_breakpoints` take conditions too.

## v0.3.0 · 2026-10-26

- **Expand values** (`e`): select a variable and open its object or array with Enter or →; open rows stay open while you step.
- **Watch expressions** (`w`): type an expression in the pane; the new Watch tab shows its value at every stop, or its error. Watches are kept for the next run; `d` removes one.
- **For Claude**: its summary includes your watches and open rows, and a `debug_watch` tool adds or removes watches.

## v0.2.1 · 2026-10-26

- **Helper tests**: 14 tests drive the real debuggers (Node; Python with debugpy; PHP in Docker with `CLAWD_DEBUG_PHP_DIR`). Run `node --test 'helper/test/*.test.mjs'`.
- **PHP**: a breakpoint inside a test script (harness) now stops, with a WP-CLI that has `eval-file --use-include`.
- **Node**: the "Debugger ending on …" line no longer shows in the program's output.

## v0.2.0 · 2026-10-26

- **Stops on errors**: an uncaught error stops on the failing line with its variables (Python, Node, PHP), shown in red; it no longer just ends the run.
- **Loop history**: a line run more than once shows each value it set: `price = 20 → 5.5 (×2)`.
- **Lighter**: the state goes out at most ten times a second; a chatty program no longer floods the session.
- **PHP in WordPress**: `r` on a plugin or theme file loads WordPress instead of crashing it; stepping into WordPress core or `vendor/` steps back out, with the returned value on your line; errors in harness files point at the right line.

## v0.1.2 · 2026-10-26

- Node: the line before a `return` now shows what it set (`total = 27.8`). Node drops a function's block variables before its return stop; the value is now worked out while paused on that line, with V8's side-effect check on, so nothing runs twice.

## v0.1.1 · 2026-10-26

- Breakpoints hold on a file reached through a symlink: the pane and the debuggers now name it by the same real path, so the breakpoint dots no longer disappear while paused.

## v0.1.0 · 2026-10-26

- First release: a step debugger pane for Claude Code. Breakpoints, test data written by Claude (`t`), line-by-line stepping with the values each line set, for Python, Node and PHP (Xdebug, also in Docker and WordPress).
