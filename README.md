# HollyDoku

A cat placement logic puzzle written in [Hollywood](https://www.hollywood-mal.com/).

![An 8x8 HollyDoku board](screenshot.png)

## Rules

- Every row, every column and every coloured room is home to exactly one cat.
- Cats never touch, not even at the corners.
- A wrong cat costs a heart. Lose all three and the cats walk out.

Boards run from 5x5 to 9x9. Every puzzle is randomly generated and has exactly one solution.

## Controls

| Input | Action |
| --- | --- |
| Left click | Use the selected tool (Cat or Mark) |
| Right click | Mark a cell that has no cat |
| Cursor keys | Move the cell cursor |
| Return | Place a cat |
| Space | Mark a cell |

You get three hints per puzzle. Auto-mark crosses off the cells that each new cat rules out, and can be switched off. Best times only count for puzzles solved without hints.

## Running and compiling

The script is written for Hollywood 7.0 or later. It needs no plugins and no other files: the graphics are drawn in code and the sounds are synthesised at startup.

```
Hollywood HollyDoku.hws
Hollywood HollyDoku.hws -compile HollyDoku -exetype <platform>
```

## Building the snap

Hollywood can't run inside the snap build, so compile the game first and let snapcraft pack the result:

```
./build-linux.sh
snapcraft
sudo snap install --dangerous ./hollydoku_*_amd64.snap
```

Set `HOLLYWOOD=/path/to/Hollywood` if Hollywood is not at `../Hollywood`.

## License

GNU General Public License v3. See [LICENSE](LICENSE).
