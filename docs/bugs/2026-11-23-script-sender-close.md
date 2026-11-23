# Script sender Close does not hide the window

> Pointer: `docs/bug-fix-process.md` (emoji).
> Related: `docs/bugs/done/2026-11-18-FIXED-script-sender-one-window.md`.

**Status:** fix applied, not verified on desktop.

**Started:** 2026-11-23

---

## Problem

- **🔷** On the Script sender list page, **Close** should Shell-hide the window (same as the old list window).
- **🔷** Actual: the window stays on screen.

## Root cause

- **✔️** Hide depends on `org.roojs.RooTerm.Shell` having a `script` Meta slot from {@link GnomeShell.register}. Only {@link MainWindow} re-registered on the Shell bus watcher; the script window registered once on map and was not registered again when the bus came up later or on reopen.
- **✔️** Close relied on `gtk_window_close()` → `close_request` → `hide` only; no re-register before hide.

## Fix

- **✔️** `close_request` stops batch children, re-`register`s, then `call_shell_async("hide", "script")` (still veto while RUN and not `done`). Close calls `gtk_window_close()`.
- **✔️** `MainWindow`: `add_window(scripts)`; Shell bus watcher re-registers `scripts` when mapped.
- **✔️** Script sender action: `register` before `show`.

## Test plan

- Open Script sender, **Close** — window minimizes under Shell.
- Open again after a session with delayed Shell bus — **Close** still works.