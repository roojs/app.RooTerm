# Script Run as root — pkexec on every Run/Test

> Pointer: `docs/bug-fix-process.md` (emoji).
> Related: `docs/bugs/done/2026-11-18-FIXED-script-run-as-root.md`.

**Status:** fix applied, not verified on desktop.

**Started:** 2026-11-23

---

## Problem

- **🔷** Edit Command **Run as root** should drive PolicyKit (`pkexec /usr/bin/true`) only when saving a root script that is new, newly ticked, or changed.
- **🔷** **Run/Test** in the usual loop (same visit, host ticks kept, body unchanged) should not call `pkexec` again.
- **🔷** Actual: every **Run/Test** while the tick is on runs `pkexec`, even when the stored row already matches the form.

## Root cause

- **✔️** `Tab.Script.Edit.on_save_click` treated any active **Run as root** tick as needing `authorize`, without comparing the form to {@link row}.

## Fix

- **✔️** `needs_root_auth()` — auth when the tick is on and (`!row.run_as_root` or nickname, body, or success criteria differ from `row`).
- **✔️** `on_save_click` calls `pkexec` only when `needs_root_auth()` is true.

## Test plan

- Tick **Run as root**, Save once → PolicyKit (or cached grant).
- **Run/Test** again without edits → no `pkexec`, host picker opens, hosts show root when connection has sudo.
- Change command body, **Run/Test** → `pkexec` again.
- Untick **Run as root**, **Run/Test** → no `pkexec`.