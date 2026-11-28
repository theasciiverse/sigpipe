# SIGPIPE

**THE DATA IS COMING. LAY PIPE. FAST.**

A process is about to start writing, and its data has nowhere to go. Grab
pieces from the queue and lay pipe across the grid before the countdown runs
out, then stay ahead of the green data as it creeps along, a note higher with
every segment. Loop it through crossovers, split it with tees, slow it with
buffers, sink it in `nul`. Let it reach an open end and that's the signal:
`cat: write error: Broken pipe`, `[exit 141]`. Endless levels, each one
tighter, and versus on the local network or across the internet.

## Play

With [av](https://asciiverse.sh), the Asciiverse client:

```
av install sigpipe
av play sigpipe
```

To build it yourself: `cargo run --release`.

Fits an 80x24 terminal.

## Keys

| Key | |
|---|---|
| Arrows, W A S D, H J K L | move the cursor |
| Enter, Space, mouse click | lay the next piece (or replace one) |
| F | fast flow, double points |
| P | pause |
| M | sound on or off |
| Esc / Q | back / quit |
| V / C (title) | host / join a versus match |
| T (joining) | join by the host's invite ticket instead of the local network |
| Y (hosting) | copy the invite ticket to the clipboard |

## Versus

Press V to host. Anyone on your local network presses C and picks your
match from the list. Anyone else, anywhere, needs your invite ticket: the
host's screen shows it a few seconds after V (it is also saved as
`ticket.txt` beside the hi score), Y copies it where the terminal allows,
and you send it to them however you like. They press C, then T, paste it
and press Enter. `sigpipe --host` and `sigpipe --join TICKET` do the same
from the command line.

Gamepad: d-pad moves, bottom button lays, left or top button or right
trigger for fast flow, Start pauses. On the title, left and right pick
run, host, join or quit and the bottom button presses it; in the lobby the
d-pad picks a match on the local network and the bottom button joins, so a
match on the local network needs no keyboard at all.

## Options

`--level N` starts at level N, `--mute` starts silent, `--host` hosts a
versus match, `--join TICKET` joins one by its ticket.

Session log for bug reports: `RUST_LOG=debug sigpipe 2>sigpipe.log`

## Credits

The mechanics are those of the late-1980s pipe-laying puzzle games;
everything else is new. Sound is synthesised in the game. Networking uses
[iroh](https://iroh.computer).

## Licence

MIT; see [LICENSE](LICENSE).
