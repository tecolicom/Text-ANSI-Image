# Asking the terminal: name, graphics, files

## Why

mdee decides whether to show images from environment variables
(TERM_PROGRAM, TERM), which are not passed over ssh and can be wrong
in a terminal started from another.  With `--image-inline` as the
default for less 715, it must also know whether the terminal can read
a file by its path (`file`), or must be sent the data (`data`), which
is the case when the terminal is on another machine.

## Design (approved 2026-12-14)

One round trip to /dev/tty, sending in order:

| sent | reply | tells |
|---|---|---|
| XTVERSION `\e[>0q` | `\eP>\|NAME VERSION\e\\` | the terminal and its version |
| `\e_Gi=31,s=1,v=1,a=q,t=d,f=24;AAAA\e\\` | `\e_Gi=31;OK\e\\` | kitty graphics |
| `\e_Gi=32,s=1,v=1,a=q,t=f,f=24;PATH\e\\` | `\e_Gi=32;OK\e\\` | it reads our files |
| DA1 `\e[c` | `\e[?...c` | the end of the replies |

PATH is a file of 3 bytes made for it, removed after.  The replies are
read until that of DA1, at most a timeout (1 second).

- Images are shown when XTVERSION names kitty, Ghostty or iTerm2
  3.7.3 or later and the graphics query is OK.  `a=q` alone is not
  enough: a terminal may take kitty graphics without the Unicode
  placeholders.  With no XTVERSION reply, the environment decides as
  before.
- With no `--image-inline` given and less 715 or later, `file` when
  the file query is OK, `data` otherwise.  Otherwise as before.
- The cell size stays as it is (ioctl), which ssh carries.

## Where

- `Text::ANSI::Image->probe(OPTIONS)`: the query, returning a hash of
  `name`, `version`, `graphics`, `file` (empty when no reply).  The
  parsing is a function of its own, tested without a terminal; the
  I/O is tested with a socketpair as the terminal.
- mdee calls it once through perl, before greple, only when images
  may be shown.

## Left open

herdr, tmux and screen may answer themselves, pass the queries on, or
not answer; with no reply mdee falls back to the environment.
