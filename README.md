# vterm

A terminal emulator core for [sysl](https://sysl.sh): an xterm-compatible parser, a screen with
scrollback and reflow on resize, clickable links (OSC 8 hyperlinks and plain `http`/`https` URLs,
including ones wrapped across lines), and key, mouse, focus and paste encoding.

The parser and the screen are pure -- fed bytes, answering cells -- so a view can drive them from any
event loop, and nothing in them touches the OS. It is the core of the terminal panel in forgeide.

```
dependencies {
  vterm { git = "github.com/sysl-lang/vterm", version = "0.1.0" }
}
```

```sysl
import sh.sysl.vterm.{terminal}

var t = terminal(24, 80)

t.feed_str("\x1b[1;31mhello\x1b[0m https://sysl.sh")
println(t.text(0))                 // hello https://sysl.sh
println(t.links_on_row(0)[0].uri)  // https://sysl.sh
```

The design -- the parser's state machine, the cell model, scrollback, wide and combining characters,
the reflow policy, the link API and the PTY layer -- is in [docs/design.md](docs/design.md).

## Status

The parser, screen, links and input encoding are written and tested. The hosted PTY layer waits on
the standard library: opening a pseudo-terminal, setting its window size, and starting a shell with
it as the controlling terminal are not in `sysl.posix.tty` / `sysl.process` yet.

## Licence

ISC.
