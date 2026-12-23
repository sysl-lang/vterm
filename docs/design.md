# vterm design

vterm is the core of a terminal emulator: everything between the bytes a program writes to a
pseudo-terminal and the grid of cells a view draws, and everything between a key, a click or a paste
and the bytes sent back. It has no UI dependency. It is the first of three stages:

1. **this package** -- the parser, the screen, link detection, input encoding, and a thin PTY host;
2. a syslui view that draws a `Terminal` and turns its events into calls on it (forgeide docks it,
   binding it through avin-lang/ui);
3. a standalone terminal program on that view.

## The oracle

The specifications decide every behaviour, never another emulator's source: ECMA-48 (5th edition)
for the control functions, the xterm *Control Sequences* document (ctlseqs) for the private modes,
OSC, mouse and key encodings, the DEC VT100/VT220 manuals for the VT behaviours, and the vttest
screens' stated expectations. The parser's state machine is the one in Paul Williams' published
description of the DEC ANSI parser (vt100.net/emu/dec_ansi_parser), which is a description of the
hardware's behaviour, not code. Tests assert the spec's stated effect, with fixtures that can tell
the settings apart (a colour test uses a different colour for every channel, a cursor test starts
away from the origin).

## Shape: sans-I/O

The parser and the screen are pure: they are fed bytes and answer state. Nothing in them reads a
clock, a file or a descriptor. So everything but the PTY is tested by feeding bytes and reading the
grid, and the view can drive the core from any event loop.

```
bytes from the PTY ──► Utf8 decoder ──► Parser ──► Action ──► Screen (grid, cursor, modes, links)
                                                                │
keys, mouse, paste ──► input encoders ──► bytes to the PTY ◄────┘ (replies: DA, DSR, CPR)
```

`Terminal` ties them together: `feed(bytes)` advances everything and collects any reply the
program asked for (device attributes, cursor position report) into `take_replies()`, which the host
writes back to the PTY.

## Module layout

All of it but the PTY host is module `sh.sysl.vterm`, one file per concern. The host is a module of
its own, `sh.sysl.vterm.pty`, because a capability is a property of a module: `@requires(posix, libc)`
on it leaves the core usable by a program with no operating system.

| file | what |
|---|---|
| `cell.sysl` | `Color`, the attribute flags, `Pen`, `Cell` |
| `utf8.sysl` | a streaming UTF-8 decoder (bytes in any split, U+FFFD for every maximal bad subsequence) |
| `width.sysl` | the display width of a code point: 0 (combining, zero-width), 1, or 2 (East Asian Wide/Fullwidth, emoji presentation), from the standard library's tables, and what a cluster starting with it takes under mode 2027 |
| `clusters.sysl` | grapheme clusters: joining them as they are printed, the table of marks, `cluster_at` |
| `parser.sysl` | the state machine; one code point in, at most one `Action` out |
| `screen.sysl` | `Row`, the scrollback ring, the saved cursor, the modes |
| `terminal.sysl` | `Terminal`: feeding, printing, the grid operations, the two screens, resize and reflow |
| `dispatch.sysl` | the control functions applied to the screen (C0, ESC, CSI, OSC, SGR, modes, replies) |
| `links.sysl` | OSC 8 link table and plain-URL detection across wrapped rows |
| `search.sysl` | finding text in the scrollback and screen, a bounded step at a time |
| `input.sysl` | key, mouse and paste encoding by the current modes |
| `pty/pty.sysl` | the hosted layer: a shell on a pseudo-terminal (see *The hosted PTY*) |

## The parser

Williams' states: `ground`, `escape`, `escape_intermediate`, `csi_entry`, `csi_param`,
`csi_intermediate`, `csi_ignore`, `dcs_entry`, `dcs_param`, `dcs_intermediate`, `dcs_passthrough`,
`dcs_ignore`, `osc_string`, `sos_pm_apc_string`. The parser is fed **code points**, not bytes, after
the UTF-8 decoder: C0 controls are their bytes, C1 controls arrive as 0x80–0x9F only when written as
code points U+0080–U+009F (xterm in UTF-8 mode does not act on raw 8-bit C1 bytes, which are
malformed UTF-8 and become U+FFFD; the decoded C1 code points are acted on, as ECMA-48 says).

The "anywhere" transitions: CAN (0x18) and SUB (0x1A) execute and go to ground; ESC (0x1B) clears
and goes to escape (inside an OSC or DCS string, ESC begins the ST `ESC \`, and the string is
dispatched when the backslash arrives). BEL (0x07) also ends an OSC string, as xterm accepts.

`advance(cp) -> Action` answers one of:

- `None` -- the code point changed only the parser's state;
- `Print(cp)` -- a graphic character for the screen;
- `Execute(c0)` -- a C0/C1 control (BS, HT, LF, VT, FF, CR, BEL, SO, SI, IND, NEL, HTS, RI);
- `Csi(final)` / `Esc(final)` -- a sequence; its parameters, sub-parameters (`:`), private marker
  (`?`, `>`, `<`, `=`) and intermediates are read from the parser by the dispatcher;
- `Osc` -- an OSC string complete; its text is read from the parser;
- `Dcs` -- a DCS string complete (unhandled for now beyond being consumed safely).

**Limits, all hostile-input proof**: at most 32 parameters (more are dropped, the sequence still
dispatches, as Williams' `param` action ignores past the limit), a parameter saturates at 65535,
at most 2 intermediates (more make the sequence ignored), an OSC string at most 4096 bytes (the
rest are dropped, the dispatch still happens).

## Cells and attributes

```
enum Color: Default | Indexed(u8) | Rgb(u8, u8, u8)
Pen { fg: Color, bg: Color, ul: Color, flags: u16, link: u32 }
Cell { cp: u32, extra: u32, width: u8, padding: bool, joined: bool, pen: Pen }
```

`flags` is one bit each for bold, dim, italic, underline, double underline, curly underline, blink,
inverse, hidden, strike, overline. `link` is 0 or an index into the OSC 8 link table.

**Wide characters** occupy two cells: the first holds the code point with `width 2`, the second is a
*spacer* with `width 0` and `cp 0`. Writing over either half of a wide character blanks both halves.
A wide character at the last column, when it does not fit, wraps first (with autowrap on) or is not
drawn at all (autowrap off), as xterm does; marks written after one that was not drawn are dropped
with it. Inserting (ICH, insert mode) at the first half moves the character whole; inserting between
the halves, and deleting or erasing either half, takes the whole character.

**Padding.** When a wide character wraps because one column was left, that column is a blank nobody
wrote: its cell has `padding` set. `Terminal.padded(a)` says whether line `a` ends in one, which asks
besides the flag that the line goes on and that a wide character still starts the next. Reflow drops
it, a URL and a match run over it, and a copy should leave it out.

**Combining characters** (width 0) attach to the character just printed or, when the cursor has moved
since, to the one before the cursor. A cell keeps its base code point in `cp` and the index of its
combining sequence in `extra` (0 = none); the terminal holds the sequences in a side table, one entry
for each different sequence, so a plain cell stays fixed-size and the table does not grow with the
output. `cell_text(cell)` answers all of it as a string. A cell holds at most 32 code points; marks
past that are dropped.

## Grapheme clusters

Two regional indicators are one flag, and U+1F469 U+200D U+1F680 one astronaut. How many **columns**
they take is an agreement with the program, which moves the cursor by its own count.

**Mode 2027 is off until a program sets it, and then a code point takes what `wcwidth` answers** --
four columns for the astronaut, two for a flag, one for U+2764 U+FE0F, two for a skin tone. zsh, bash,
tmux and most programs count so; with a terminal that counts clusters, zsh's line editor puts its
cursor, and what it erases, in the wrong column after the first such emoji. Terminals differ here.
Ghostty and foot go by `wcwidth` when the mode is off, though Ghostty sets it at the start unless
told `grapheme-width-method = legacy`, and documents the desync with shells that follows. kitty,
iTerm2, WezTerm and Contour always cluster; WezTerm heeds U+FE0F's width only when set to Unicode 14,
its default being 9 because most programs count that way. Terminal.app counts six columns for a
joined emoji. The mode's specification leaves what happens without it undefined, so that programs
that do not know of it are not changed. Hence the default: a wrong picture is a blemish, a
wrong column spoils the line being typed.

**So without the mode the cells are the program's and the drawing is the reader's.** Every code point
of width 1 or 2 keeps its own cells, and a character with no cluster boundary before it, printed
directly after the last (only SGR or an OSC between), has `joined` set.
`cluster_at(line, col) -> Cluster { col, width, text }` puts such cells together: a view draws `text`
once over `width` columns. Since each part still has its cells, a line editor that backs over the
last part and erases it leaves the first, as it means to. A part written over ends the join.

**With the mode** a cluster is one character in one cell, or a wide pair; `cell_text` is all of it.

- Its width is the first code point's, 2 if it is a regional indicator, and 2 once U+FE0F is in it:
  the same number as the standard library's `cluster_columns`. U+FE0E changes no width.
- Only what is written consecutively joins. After any cursor movement a character is written over
  the cell, as the specification says; a mark of width 0 has nowhere else to go and still joins.
- U+FE0F arriving after a one-cell character widens it over the cell after it; in the last column it
  goes to the next row and leaves padding, or stays one cell with autowrap off.
- DECSTR and RIS turn it off.

Boundaries are `sysl.unicode`'s (UAX #29). Text of Latin, Greek, Cyrillic, CJK and symbols is known
to have none to look for and is not looked at.

**DECRQM** (`CSI ? Ps $ p`, and `CSI Ps $ p` for the ANSI modes) is answered with DECRPM for every mode kept: 1 set,
2 reset, 0 not known. 1048 has no state and is answered 0.

**The widths** are the standard library's `char_columns`, made from the Unicode Character Database,
with two exceptions that `wcwidth` makes: conjoining Hangul vowels and finals are 0, and the
trigrams, hexagrams and counting rods, wide only since Unicode 16, are 1 without the mode.

## The screen

`Screen` owns two grids, *primary* and *alternate*, each a `Buf[Row]` where `Row { cells:
Buf[Cell], wrapped: bool }`. `wrapped` is true when the row's last column was written and the next
character carried onto the following row: it is what joins rows into logical lines for reflow, URL
detection and copy. **Whatever joins rows asks `continues(a)`, not the flag**: while the alternate
screen is up the newest scrollback row is followed in the view by that screen's top row, which is
not its continuation. The flag comes off when the two rows stop being neighbours -- a scroll region
moving, lines inserted or deleted, the screen erased from its top row -- so that unrelated text is
not read as one line.

**Scrollback** is a `Buf[Row]` used as a ring with a capacity in rows (default 10 000; 0 disables
it). A row scrolled off the top of the primary screen when the scroll region is the whole screen
goes to scrollback; the alternate screen never adds to scrollback, and neither does a scroll inside
a narrower region. `view_offset` is how far the view is scrolled back; the core answers
`visible_row(i)` for the view's i-th line so the view never handles the ring itself.

**What a line costs is mostly the blank row that comes in when it scrolls**, whatever is on the line,
so a flood of short lines is the dearest output there is by the byte. That row is copied in one block
from the last one, into storage of its exact size. The row dropped from a full scrollback is not used
again for it: a view knows a selected line by the row it holds, and would find that line anew.

**Modes** kept: insert (IRM), origin (DECOM), autowrap (DECAWM), cursor keys application (DECCKM),
keypad application (DECKPAM/DECKPNM), cursor visible (DECTCEM), reverse video (DECSCNM), bracketed
paste (2004), focus reporting (1004), mouse tracking (9, 1000, 1002, 1003), mouse encoding (default,
1005 UTF-8, 1006 SGR, 1015 urxvt), alternate screen (47, 1047, 1048, 1049), alternate scroll
(1007), grapheme clusters (2027), linefeed/newline (LNM).

**Alternate scroll** (1007) is off until a program sets it, which is the default of xterm's
`alternateScroll` resource. The core only keeps it (`modes.alternate_scroll`): a view whose wheel
turns while `on_alt` is set, mouse tracking is off and the mode is on sends `encode_key(Up, 0)` or
`encode_key(Down, 0)`, which follow DECCKM.

**The pending wrap** is xterm's: writing the last column leaves the cursor there with a "wrap next"
flag; the next printable character wraps first. Any cursor movement clears the flag.

## Resize and reflow

`resize(rows, cols)`. The policy:

- **The primary screen reflows** on a width change: rows joined by `wrapped` are re-split at the new
  width, so a long line typed at 80 columns reads as one line at 120. Reflow runs over scrollback and
  screen together, keeps the cursor on the same character, and trims trailing blanks of each
  logical line before re-splitting. A wide character never splits across rows (it moves down whole),
  and the padding that leaves is dropped by the next reflow. A pending wrap stays one, or becomes
  the column after the character where there is now room. When the lines below the cursor come to
  fill the screen by themselves, the cursor is left on the top row.
- **The alternate screen does not reflow**: full-screen programs redraw on `SIGWINCH`, so its rows
  are truncated or padded.
- **A height change** on the primary screen pushes rows from the top into scrollback when shrinking
  below the cursor, and pulls rows back from scrollback when growing, as xterm does; the scroll region
  resets to the full screen.
- Tab stops are reset to every 8 columns on a width change.

The host sends the new size to the PTY (`TIOCSWINSZ`, which raises `SIGWINCH` in the foreground job).

## Links

Two sources, one API.

- **OSC 8** (`ESC ] 8 ; params ; URI ST`): from the open to the close (an empty URI), every cell
  printed gets the link's index in its pen. `id=` in params groups cells of one link across rows and
  across interruptions, as the spec (egmontkoblinger's *Hyperlinks in terminal emulators*) says.
- **Plain URLs**: `http://` and `https://` followed by URL characters (RFC 3986's unreserved,
  reserved and `%`), detected over **logical lines** -- so a URL wrapped across rows by the terminal
  is one link. Trailing `.`, `,`, `;`, `:`, `!`, `?`, `'` and `"` are dropped, and a trailing `)`
  or `]` is dropped unless its opener is inside the URL (Wikipedia-style `(...)`).
- **The limit**: a URL is found only in an unbroken run of URL characters of at most `url_limit`
  (8192); a longer run holds no link at all, rather than part of an address. Looking for a row's
  links therefore reads at most that far to each side of the row, however long its logical line is
  (a hover over a 4 MB line costs what one over a paragraph does). A run cut off because its
  continuation is behind the alternate screen is not a link either.

```
struct LinkSpan { row: int, start: int, end: int, uri: string, id: u64 }
Terminal.links_on_row(view_row) -> Buf[LinkSpan]   // every span touching that view line
Terminal.link_at(view_row, col) -> Option[LinkSpan]
```

`row` is a view line, `start` and `end` columns (end exclusive). A wrapped URL answers one span per
row it covers, all with the same `id` (so a hover underlines every piece). OSC 8 links win over
detected ones where they overlap. Detection is computed on demand for the rows asked, never on every
byte, so streaming output pays nothing.

## Search

`search(needle, ignore_case)` answers a `Search`; `step(t, rows)` reads further and says whether
there is more; `ranges(t)` is what has been found, oldest first, as
`TextRange { from_line, from_col, to_line, to_col }` in `Terminal.line`'s numbering, the end column
excluded.

- **Newest first.** The first step reads the screen and the newest `rows` of scrollback, and each
  step after it goes further back, so what is wanted first is found first.
- **Bounded by rows, not logical lines.** A match belongs to the row it starts on; reading a row
  reads on into its wrapped continuation only as far as the needle is long. A step costs the same
  on a line that wraps over ten thousand rows as on short ones. At 80 columns a step of 2000 rows
  takes a few milliseconds, and 100,000 lines take 50 steps and about 0.2 s in all.
- **It keeps up with output.** Each step first reads what has arrived; rows in the scrollback are
  read once, and the screen, which the program can rewrite, every time.
- **Matches are held by line id**, `lines_dropped() + line`, which stays a line's while a full
  scrollback drops older ones; a match whose line is gone is let go. `numbering()` changes on a new
  size or a reset, and then, or when the other screen comes up, the search starts again.
- **Every place the needle starts** is a match, overlapping ones included, so that what is found
  does not depend on where one step stopped and the next began.
- **Ignoring case** compares by Unicode simple case folding, one character to one. There is no
  normalisation: a precomposed letter and the same letter with a combining mark differ.

On the alternate screen only that screen is searched: the scrollback is not its own.
`Terminal.show_line(a)` scrolls the view to a match.

## Input encoding

- **Keys**: `encode_key(key, mods) -> Buf[u8]` by xterm's rules -- printable with Alt prefixes ESC;
  Ctrl+letter gives C0; cursor keys are `CSI A` or `SS3 A` by DECCKM; modifiers give `CSI 1;m A`
  with m = 1 + (shift 1 | alt 2 | ctrl 4); Home/End/Insert/Delete/PgUp/PgDn are `CSI n ~`; F1–F4
  `SS3 P..S`, F5–F12 `CSI 15~ … 24~`; Backspace is DEL (0x7F).
- **Mouse**: `encode_mouse(event)` honours the tracking mode (press only, button-event, any-event)
  and the encoding (X10 default with its 223 limit, SGR `CSI < b;x;y M/m`).
- **Paste**: `encode_paste(text)` sends `paste_text(text)`, wrapped in `CSI 200~ … CSI 201~` when
  bracketed paste is on. In both cases:
  - every line end (LF, CR LF, CR) is **one CR**, what the Return key sends. xterm turns LF into CR;
    a CR LF, which it would send as two, is one here, so a paste from a DOS file does not press
    Return twice a line.
  - **every other control is dropped** but Tab: C0, DEL and C1. So no ESC or CSI reaches the
    program, the end marker cannot be formed, and no `^C`, `^D`, `^U` or `^Z` acts on the terminal
    or the line editor. xterm's `disallowedPasteControls` does the same for BS, DEL, ENQ, EOT, ESC,
    NUL and the tty's special characters, putting a space in each one's place; dropping covers all
    of them, whatever the tty is set to.
  - bytes that are not UTF-8 become U+FFFD.

  Without bracketed paste a CR in the text runs what is before it. Asking first is the host's to do,
  counting the CRs in `paste_text`.
- **Focus**: `CSI I` / `CSI O` when 1004 is on.

## The hosted PTY

`pty.sysl` is the only file touching the OS. It has no C and declares no `extern`; what it needs is the
standard library's, from sysl 0.23.0:

| need | library |
|---|---|
| open a controller/secondary pair | `sysl.posix.tty.open_pty` |
| set the window size | `sysl.posix.tty.set_window_size` |
| start a shell leading a session whose controlling terminal is the secondary | `sysl.process.spawn(.., session = Session.New(..))` |
| write what there is room for, without waiting | `File.non_blocking`, `File.write_some` on the controller |
| read what has arrived, without waiting for more | `sysl.io.fd_reader` on the controller, after `sysl.io.wait.ready` |
| reap the shell | `Spawned.try_wait` |

```
spawn_shell(shell, args, dir, env, size) -> Result[&Pty, IoError]

Pty.pump(t: *Terminal, timeout) -> Result[usize, IoError]     // output onto `t`, `t`'s replies back
Pty.pump(t: *Terminal, timeout, spend) -> ...                 // the same, for about `spend` of work
Pty.write(bytes) -> Result[unit, IoError]                     // typed input
Pty.resize(rows, cols) -> Result[unit, IoError]
Pty.status() / Pty.wait(t, timeout) -> Result[Option[Status], IoError]
Pty.ended() / Pty.unsent() / Pty.pid() / Pty.fd()
Pty.kill(signal) / Pty.close()
```

- **No call waits longer than it is told to**, so one thread can draw a window and host its shell.
  `pump` answers after a few hundred kilobytes even when there is more, so a flood of output cannot
  stop the drawing.
- **A frame is a time, not a number of bytes.** What a byte costs differs tenfold with the length of
  the lines, so `pump` with `spend` looks at the clock between reads of 4 KB and stops when the time is
  up. It makes one read however little time it has: a program nobody looks at is not left waiting on a
  full terminal. `spend` begins when there is output, apart from `timeout`, which is the wait for it.
- **Held input goes first**: `pump` sends what `write` had to keep before it reads anything.
- **`write` never waits.** A program that is not reading leaves the terminal's input queue full, and
  a plain write would then wait for it -- for ever, if the program is itself waiting for its output to
  be read. So the controller is non-blocking: `File.write_some` takes what there is room for, and the
  rest is kept (`unsent`) and sent by later calls. The mode belongs to the controller's open file
  description, so the program's side still waits, as a program expects of its terminal.
- **Reads do not go through the `File`.** It reads ahead into a buffer of its own when the caller's
  is nearly full, and bytes held there are invisible to `ready`: a program that wrote them and then
  fell quiet would not have them shown. An `FdReader` on the same descriptor holds nothing back.
- **The end of the output** is an empty read on macOS and `EIO` on Linux, and both are the end. The
  Linux half follows its documentation and has not been run.
- **`wait` reads while it waits.** macOS holds a program in its exit until its terminal output has
  been read, so waiting without reading would not return. A background job that keeps the terminal
  open does not hold `wait` up once the shell itself has ended.
- **Closing** hangs the terminal up, which sends the session `HUP`. Dropping the `Pty` closes it
  first and only then ends and reaps the program, for the same macOS reason.
- **`TERM` and `COLORTERM`** are `xterm-256color` and `truecolor` unless the caller's `env` names
  them: what this program inherited describes another terminal, or none.
