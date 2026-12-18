# Stone Plateau

Stone Plateau is a platformer with Double Jump movement, Swooping Bats as hazards and Flag Dash rules. It gets harder as you play, keeps your best score and has sound synthesized in code. Python, native desktop window (tkinter); covered by tests, no extra dependencies.

**Works on:** macOS only. **Edition:** Python, native desktop window (tkinter).

## How it plays

| Part | Choice | What it does |
| --- | --- | --- |
| Movement | Double Jump | Jump again in mid-air to reach high platforms |
| Rules | Flag Dash | Reach the flag at the end of every level |
| Hazards | Swooping Bats | Flying enemies that bob through the air |
| Look | Blueprint | Thin technical line drawing |
| Theme | Amber CRT | Accent colour #FA7600 |

Run right, jump the pits and stomp enemies. Reach the flag to finish the level. The field is 32 by 12 cells. The game gets faster with every
level, your best score is saved, and a game ends when you lose or after at most 923 ticks.
Games are deterministic: the same `--seed` always plays out the same way.
All sounds and the music are synthesized by the program; no audio files are shipped.

## Play

You need [Python](https://www.python.org/downloads/) 3.9 or newer with tkinter, which is included in the
standard installers for Windows and macOS. On Linux install it with `sudo apt install python3-tk`.
Nothing else is needed. In this folder:

```bash
python3 main.py
```

A window opens. Left and Right to run, Up or W to jump. Hold a direction while jumping to leap forward. Press `Space` to pause and `M` to mute.
Options: `--seed N` replays a game, `--no-sound` plays silently, `--smoke` runs a quick self check.

## Development

```bash
python3 -m unittest discover -s tests
python3 main.py --smoke
```

## License

MIT, see [LICENSE](LICENSE).
