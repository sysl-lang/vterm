# vterm

A terminal emulator core for [sysl](https://sysl.sh): an xterm-compatible parser, a screen with
scrollback and reflow on resize, clickable links (OSC 8 hyperlinks and plain `http`/`https` URLs,
including ones wrapped across lines), and key, mouse, focus and paste encoding.

The parser and the screen are pure -- fed bytes, answering cells -- so a view can drive them from any
event loop, and nothing in them touches the OS. `sh.sysl.vterm.pty`, a module of its own, runs a
shell on a pseudo-terminal and connects the two. It is the core of the terminal panel in forgeide.

```
dependencies {
  vterm { git = "github.com/sysl-lang/vterm", version = "0.1.4" }
}
```

```sysl
import sh.sysl.vterm.{terminal}

var t = terminal(24, 80)

t.feed_str("\x1b[1;31mhello\x1b[0m https://sysl.sh")
println(t.text(0))                 // hello https://sysl.sh
println(t.links_on_row(0)[0].uri)  // https://sysl.sh
```

With a shell behind it:

```sysl
import sh.sysl.vterm.terminal
import sh.sysl.vterm.pty.spawn_shell
import sysl.posix.tty.WindowSize
import sysl.time.{millis, seconds}

var t = terminal(24, 80)
val shell = spawn_shell("sh", ["-c", "read name; echo hello $name"], size = WindowSize(24, 80)).unwrap()

shell.write("world\r".bytes).unwrap()     // typed; `t.encode_key` makes the bytes of a key

while !shell.ended()
    shell.pump(&t, millis(16)).unwrap()   // what the program wrote, onto the grid

println(t.text(1))                        // hello world
println(shell.wait(&t, seconds(1)))       // how it ended
```

No call waits longer than it is told to, so the thread that draws the terminal can host its shell. One
that has a frame to draw says how long the reading may take as well, since a program can write faster
than it can be shown: `shell.pump(&t, millis(0), millis(8))`.

Finding text, a bounded piece at a time, newest first, across wrapped lines:

```sysl
var q = search("error", ignore_case = true)

while q.step(&t)                          // about 2000 rows a call; one call a frame will do
    ()

for r in q.ranges(&t)                     // oldest first, in the lines' numbers as they are now
    println(t.row_text(t.line(r.from_line)))
```

Drawing a line, an emoji sequence or a flag as one character whichever way the program counts it:

```sysl
var x = 0

while x < t.cols
    val c = t.cluster_at(t.view_line(0), x)   // its column, its width, its text

    // draw `c.text` over `c.width` columns, with the pen of the cell at `c.col`
    x += c.width
```

A program that measures by grapheme cluster asks for mode 2027 (`CSI ? 2027 h`); without it the cursor
moves as `wcwidth` says, which is what a shell expects.

The design -- the parser's state machine, the cell model, scrollback, wide and combining characters,
the reflow policy, the link API and the PTY layer -- is in [docs/design.md](docs/design.md).

## Status

The parser, screen, links, input encoding and the PTY host are written and tested. **It needs sysl 0.23.0
or newer**, whose standard library is the first that opens a pseudo-terminal and starts a program on
one. The PTY host has been run on macOS only; Linux is handled by its documented behaviour and has not
been tried.

## Licence

ISC.
