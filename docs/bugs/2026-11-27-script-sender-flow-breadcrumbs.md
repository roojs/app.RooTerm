# Script sender flow, icons, and step breadcrumbs

> Pointer: `docs/bug-fix-process.md` (emoji).
> Related: `docs/bugs/done/2026-11-18-FIXED-script-sender-one-window.md`, `docs/plans/done/0.23-DONE-script-sender.md`.

**Status:** ⏳ header breadcrumbs + run strip selection implemented — await desktop verify.

**Started:** 2026-11-27

---

## Problem

- **🔷** When a run finishes (`done`) and **Cancel** hides, there is no **Close** on the top right, and **Back** jumps straight to **Edit Command** instead of **Select target**.
- **🔷** Play on a command row should jump to **Select target**, not **Edit command**.
- **🔷** Header **Back** / **Close** should use standard icons; **Close** is a window **×** on the far right (not a labelled chip on the left).
- **🔷** Breadcrumbs belong **in the header**, not on a second toolbar row.
- **🔷** You must **not** see steps beyond the **next** one (progressive disclosure).
- **🔷** While **Execute** is running (`Page.RUN` and `!done`), **no breadcrumbs** — header shows run progress and **Cancel** only.
- **🔷** After run completes or cancel, breadcrumbs return with **`_Execute_`** as current (not `*Execute*`); earlier steps are clickable again.
- **🔷** Bottom host chips on **Execute** do not show which terminal tab is active (no selected styling).

## Design

### Breadcrumb bar (header left)

- **🔷** Step **buttons** with `›` arrows; bar is **left-aligned** in the header (not centred).
- **🔷** Earlier steps stay plain and **clickable** (no accent). **`_step_`** (`.current`) = page you are on (bold). **`*step*`** (`.forward`) = advance action (bold accent); replaces **Run/Test**, **Run**, etc.
- **🔷** Four steps when fully revealed: **Select command** › **Edit command** › **Select target** › **Execute**.
- **🔷** Future steps beyond “next” are **hidden**, not merely disabled.
- **🔷** Visibility by page:
  - **Select command**: only **Select command** (current).
  - **Edit command**: **Select command** › **Edit command** › **Select target** (next). **Execute** hidden.
  - **Select target**: full trail through **Execute** (next). **Execute** is visible; sensitive only if this visit already has a completed run (`has_run`).
  - **Execute** while running: breadcrumb bar **hidden**; window title shows `starting` / `about to run` / `running`.
  - **Execute** when `done`: full trail; **`_Execute_`** only (current, not forward), **insensitive**; other steps clickable.

### Header chrome

- **🔷** **Close** — `window-close-symbolic` only, **far right** (list, edit, plan, finished run). No **Back** arrow — go back via crumb buttons.
- **🔷** **Add command** — on the list page only, to the **right of** the search entry (not in the header).
- **🔷** **Execute** running: **Cancel** only (no breadcrumbs; `close_request` vetoes while `!done`).

### Execute host strip

- **🔷** Chips use `.script-run-chip` with `.selected` when their `Adw.TabPage` matches `tabs.selected_page` (same affordance as main window `.host-tab.selected`).

### Pages (ASCII)

Legend: `_step_` = current page (bold). `*step*` = forward action (accent). plain `step` = earlier, clickable. `[===]` = selected host chip.

#### Select command (`Page.LIST`)

Play `[>]` jumps to **Select target**. Double-click opens **Edit command**.

```
+--------------------------------------------------------------+
| _Select command_                                        [x]  |
+--------------------------------------------------------------+
| [ Search commands                    ] [Add command]         |
|                                                              |
| Command Nickname      Command                             >  |
| apt upgrade           apt upgrade -y && echo "OK"        [>] |
+--------------------------------------------------------------+
```

#### Edit command (`Page.EDIT`)

**Select target** is the forward action (save + host picker). No **Run/Test** in the header.

```
+--------------------------------------------------------------+
| Select command > _Edit command_ > *Select target*         [x]  |
+--------------------------------------------------------------+
| nickname   [ apt upgrade                   ] [ ] Run as root |
| Command to Run                                               |
| +----------------------------------------------------------+ |
| | apt update && apt upgrade -y && echo "OK UPDATED"        | |
| +----------------------------------------------------------+ |
| Success criteria [ OK UPDATED                              ] |
| [Delete]                                              [Save] |
+--------------------------------------------------------------+
```

(No `Execute` in the header trail.)

#### Select target (`Page.PLAN`)

**Execute** is the forward action (starts run). No **Run** in the header.

```
+--------------------------------------------------------------+
| Select command > Edit command > _Select target_ > *Execute* [x]  |
+--------------------------------------------------------------+
| [ Search machines ] [Hosts|Hosts+containers|...] [Select all]|
|  [x] web-release64                                           |
|  [ ] sgap1                                                   |
+--------------------------------------------------------------+
```

`Execute` in the trail is visible as the next step; crumb inactive until `has_run`.

#### Execute — while running (`Page.RUN`, `!done`)

No breadcrumb row — progress is the window title. **Cancel** only.

```
+--------------------------------------------------------------+
|                    starting 2/3                    [Cancel]  |
+--------------------------------------------------------------+
|  root@web-release64:~#                                       |
|                                                              |
+--------------------------------------------------------------+
| [[===web-release64===]] [bee] [sgap1]                          |
+--------------------------------------------------------------+
```

#### Execute — finished or cancelled (`Page.RUN`, `done`)

`_Execute_` is the current step (not forward); not clickable; other crumbs navigate.

```
+--------------------------------------------------------------+
| Select command > Edit command > Select target > _Execute_ [x]|
+--------------------------------------------------------------+
|  ...terminals stay on screen...                              |
+--------------------------------------------------------------+
| [web-release64] [[===bee===]] [sgap1]                          |
+--------------------------------------------------------------+
```

## Fix

- **✔️** `src/Dialog/Script.vala`: crumbs `pack_start` left; `.forward` on advance step; no **Back** / **Run/Test** / **Run** in header; **Add command** reparented on list; **Execute** crumb runs batch from **Select target**.
- **✔️** `src/Tab/Script/Run.vala`: `sync_strip_selection()` on `selected-page`; chips class `script-run-chip`.
- **✔️** `resources/style.css`: header crumb padding; `.script-run-chip.selected` strip highlight.
- **✔️** `src/Tab/Script/List.vala`: play → **Select target** (unchanged from prior pass).

## Test plan

- **Select command**: `_Select command_` only; **×** right; **Add command** after search.
- **Edit command**: `_Edit command_` + `*Select target*`; **×** right.
- **Select target**: `_Select target_` + `*Execute*` (starts run); **×** right.
- **Execute** active: no breadcrumbs; title progresses; **Cancel** only.
- **Execute** done: **`_Execute_`** current only; **×**; jump to list/edit/plan via crumbs.
- Bottom chips: clicking a host highlights that chip; switching `Adw.TabView` tab updates highlight.

## Next

- **🔷** **⏳** Desktop verify with `./build/rooterm --debug` (installed `/usr/bin/rooterm` may lack these changes).