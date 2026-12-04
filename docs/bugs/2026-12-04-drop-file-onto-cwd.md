# Drop a file onto the terminal and land it in that shell's directory

> Pointer: `docs/bug-fix-process.md` (emoji).
> Related: `docs/plans/0.9-wishlist.md` (SSH path / cwd guessing).
> Code: `src/Terminal/Stream.vala` (`session.cwd`), `src/Terminal/Local.vala`, `src/Terminal/Ssh.vala`, `src/Jobs/OpenSession.vala` (`lxc-console`), `src/Jobs/Batch.vala` (`lxc-attach`).

**Status:** ⏳ design only — no upload path exists. Await which slice to build.

**Started:** 2026-12-04

---

## Problem

- **🔷** Drag a file from the desktop or a file manager and drop it on the terminal that is in front.
- **🔷** The file should end up in the directory that shell is in (its pwd), not on the machine RooTerm itself is running on unless that shell is local.
- **🔷** That directory may be inside a container, not on the SSH host.

There is no drop target on the terminal today. `Gtk.DropTarget` is only on the host tree (`src/Host/Tree.vala`). A file dragged onto the VTE is not accepted.

## Evidence

### What “the folder being looked at” already is

- **ℹ️** Every tab stores `Terminal.Base.cwd`. The label and local-path restore already use it.
- **ℹ️** Local tabs (`Terminal.Local`): after a prompt, `Stream.check_cwd` reads `/proc/<foreground pid>/cwd`. That is the real directory. OSC 7 (`Vte.TERMPROP_CURRENT_DIRECTORY_URI`) also writes `session.cwd`.
- **ℹ️** SSH tabs (`Terminal.Ssh`): same OSC 7 handler. If the remote shell does not emit OSC 7, `check_cwd` scrapes the prompt (`user@host:path$`). That scrape is already called flaky on the wishlist. The stored string is often `~` or `~/somewhere`, not an absolute path.
- **ℹ️** OSC 7’s URI host is discarded (`uri.get_path()`). The path is kept. For SSH that path is on the remote machine. It must not be opened as a local `GLib.File`.

### A second shell does not know this pwd

- **ℹ️** `ssh host pwd`, and a second `lxc-attach`, start a new process. Their cwd is the login directory (or `/` for attach), not the directory of the tab already open.
- **ℹ️** The only record of where the user has `cd`’d is `session.cwd` on that tab (OSC 7, else the prompt).

### Where the shell actually is

- **ℹ️** Local / `LOCAL_PATH`: process on this machine. `session.cwd` is a local path.
- **ℹ️** `ConnectionKind.HOST`: the VTE is `ssh -p … user@host` (`Terminal.Ssh.spawn`). `session.cwd` is a path on that host, as the shell user who is logged in.
- **ℹ️** `ConnectionKind.LXC`: the tab is still SSH to the **parent** host (`Session.Controller.create` uses `connection.parent` for the page). `OpenSession` then sends `lxc-console -n <lxc_name>` after optional `sudo -i`. Script batch sends `lxc-attach -n <lxc_name>` instead, and only when the parent has sudo. After that, `session.cwd` is a path **inside the container**. The same string on the host is a different directory, or missing.
- **ℹ️** `lxc-attach` needs root on the host. Batch already refuses an LXC row with no sudo. Interactive console uses the same sudo flag first (`OpenSession.run`).
- **ℹ️** Classic LXC (`lxc-console` / `lxc-attach`). There is no `lxc file push` (that is LXD).
- **ℹ️** The app does not remember whether the user has since left the console (`Ctrl-a q`) or typed `lxc-attach` themselves in a normal host tab. `kind == LXC` only means the tab was opened as that container.

### What a copy must not do

- **ℹ️** Feeding the drop into the PTY pastes text into whatever the user is typing (or into `lxc-console`, which has its own `Ctrl-a` prefix). The live session has to stay untouched. Upload is a side channel: local copy, or a new `scp` / `ssh`.

## How a drop would land

Target is always the focused tab’s `session.cwd`, plus the dropped file’s basename.

### Local tab

- **💩** `GLib.File.copy` into `session.cwd`.
- **💩** `/proc` cwd is often `EACCES` after `sudo su` (already logged in `Stream.check_cwd`). If `session.cwd` is empty, refuse. Do not fall back to the home directory.
- **💩** The app runs as the desktop user. A root-only directory will fail the copy. Show that failure. Do not sudo the copy unless we later decide to.

### SSH host tab (not a container)

- **💩** New `scp` (or `sftp`) with the same port, user, host, `-i` public key, and `connection.options` as `Terminal.Ssh.spawn`. Do not reuse the live PTY.
- **💩** Remote destination is `session.cwd` + `/` + basename. `scp` expands a leading `~` **as `connection.user`**. That matches the shell only while the shell is still that user.
- **💩** After `sudo -i`, the prompt’s `~` is root’s home, and a root-owned cwd is not writable by `connection.user`. `scp` as the login user writes the wrong home, or fails. Treat “shell user is not `connection.user`” as a refused drop until there is a sudo side channel.
- **💩** Password login has no ControlMaster. A second `scp` cannot see the live session and will ask for a password with no TTY. Key auth is the path that works with the spawn argv we already have. Password sessions need an explicit later choice (`SSH_ASKPASS` with the in-memory secret, or refuse).
- **💩** If `session.cwd` is empty, refuse. Uploading to the remote home because we do not know the directory is the wrong folder.

### Inside a container

- **💩** Only when `connection.kind == LXC` and `lxc_name` is set (the tab RooTerm itself sent into the container). A host tab where the user typed `lxc-attach` by hand is still a host path. We do not know the container name.
- **💩** Do not `scp` to `session.cwd` on the parent. That writes the host filesystem.
- **💩** Do not assume `/var/lib/lxc/<name>/rootfs`. Unprivileged LXC, a custom `lxcpath`, and id-shifted rootfs make that the wrong tree.
- **💩** Side channel, same SSH argv as spawn, then on the host: `lxc-attach -n <lxc_name> -- tee <absolute-path>` (or `install -D /dev/stdin`). Stdin is the dropped file. Attach needs root, same as batch: parent `sudo_after_login`, password already used for `sudo -i` on this connection.
- **💩** A parallel attach does **not** share the console’s cwd. The destination has to be the absolute path already in `session.cwd`. If that string is empty, `~`, or anything that does not start with `/`, refuse. Resolving `~` would mean injecting `pwd` into the live console.
- **💩** If the user has exited `lxc-console` and is back on the host, `kind` is still LXC and a drop would still attach. We do not track “still inside”. First slice can document that, or refuse unless the last prompt still looks like the container shell. That check is not reliable. Open.

## Proposed behaviour (not built)

- **🔷** Drop one file on the VTE of the focused tab. It is written into that tab’s pwd. The terminal contents and the cursor do not change.
- **💩** `Gtk.DropTarget` for `Gdk.FileList` on `Terminal.Base`, action `COPY`. Text drops stay as they are (VTE paste). A file drop must not become a pasted path.
- **💩** Success and failure as an in-app toast (filename + destination). No line fed to the shell.
- **💩** One file, regular file only. Several files in one drop can use the same directory later. A dropped folder is out of this slice.
- **💩** If the destination name already exists, refuse. Do not overwrite.
- **🚫** Paste the uri into the shell.
- **🚫** Copy onto the SSH host when the tab is an LXC console.
- **🚫** Guess `/var/lib/lxc/…/rootfs`.
- **🚫** Run `pwd` in a new SSH or a new `lxc-attach` and treat that as the open tab’s directory.

## Open

- **🔷** `⏳` Which slice first: local only, then SSH with a key, container after that. Container is the one that is wrong if we ship the SSH rule unchanged.
- **💩** `⏳` Password SSH: refuse, or feed the stored secret through `SSH_ASKPASS`.
- **💩** `⏳` Shell is root (`sudo -i`) on a host: refuse, or `sudo tee` on the side channel.
- **💩** `⏳` LXC tab after the user has left `lxc-console`: still push into the container, or try to notice they are back on the host.
- **💩** `⏳` Same drop on a Script sender run terminal (`Terminal.Ssh` there too). Handler on `Base` would cover it. Confirm before including it.

## Next

- **🔷** `⏳` Pick the first slice (local / SSH key / container). No Vala until that is chosen.
- **ℹ️** SSH prompt cwd stays the wishlist item. This drop depends on it: without an absolute `session.cwd`, remote and container drops should refuse rather than write the home directory.
