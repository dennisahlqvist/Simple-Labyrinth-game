# Simple Labyrinth

A terminal maze game written in C. You walk a 3×3 figure through two mazes, stand on a button to open a gate, and finish each maze by covering a block of `!` characters. Screen drawing and keyboard input go through the curses API. The project files and the checked-in executable target Windows with [PDCurses](https://pdcurses.org/) (the Win32 console port, linked as `-lcurses`).

`src/main.c` is encoded as Latin-1. The Swedish strings below are written here in Unicode; in the source, letters such as `å` are single Latin-1 bytes.

## Gameplay

There are two levels (`numlevels` is 2), played in order. Both mazes are hardcoded in `main()` as 25 rows of 80 characters. `#` is a wall. A cell containing `q` is also solid; neither maze uses `q`.

The player figure is drawn like this, with `+` at the stored player column and row:

```
/|\
-+-
\|/
```

Both levels start with that center at column 4, row 4, in the corridor at the upper left.

Arrow keys move the figure one cell. A move is allowed when the three cells along the leading edge are not `#` or `q`:

- left checks column `x - 2` on rows `y - 1`, `y`, and `y + 1`
- right checks column `x + 2` on those rows
- up checks row `y - 2` on columns `x - 1`, `x`, and `x + 1`
- down checks row `y + 2` on those columns

`x` and `y` are the figure's center. The maze is only refreshed after a key is read, and that key is handled in the same pass, so the first key of a level both shows the maze and, if it is an arrow, moves.

Each level enables one button and one gate, both at index 1.

The button is drawn over the maze, not stored in the grid, as a box whose top-left is `(button.x, button.y)`. The digit is the button index, so it reads:

```
+-+
|1|
+-+
```

The figure presses it when its center is on that digit (`player.x - 1 == button.x` and `player.y == button.y`). A press sets `gates[1].closed` to 0. The press check walks every button slot and does not look at `enabeled`. Only slot 1 is given coordinates in the level setup; the other slots are left uninitialized.

The gate, while closed, draws its index digit at `(gate.x, gate.y)` and then `range` copies of `gatechar`. Both levels use digit `1`, character `*`, direction `'r'`, and `range` 9, so the asterisks run to the right of the digit. Opening the gate stops drawing the asterisks. The digit stays. Asterisks are not written into the maze, so they are not walls; a `#` underneath still blocks.

Gate collision walks every gate slot (`numgates` is 10). For a still-closed enabled gate whose direction is `'r'`, up and down are blocked when the center column is greater than `gate.x - 2` and less than `gate.x + range + 2`:

- moving down, if `y == gate.y - 2`
- moving up, if `y == gate.y + 2`

Left and right are not tested against the gate. If the walk meets an enabled gate whose `closed` flag is 0, it returns immediately and does not test later slots. The walk starts at index 0, and only index 1 is initialized, so an uninitialized earlier slot can skip the gate-1 test.

| | Level 0 | Level 1 |
| --- | --- | --- |
| Button top-left | column 6, row 9 (digit at column 7, row 9) | column 3, row 18 (digit at column 4, row 18) |
| Gate digit | column 35, row 18 | column 68, row 17 |
| Asterisks while closed | row 18, columns 36–44 | row 17, columns 69–77 |
| Up/down block, center column | 34–45 | 67–78 |
| Up/down block, center row | row 16 moving down, row 20 moving up | row 15 moving down, row 19 moving up |

The goal is a coordinate, not a separate sprite. Both levels use goal column 47 and goal row 21, and the level ends when `player.x - 1 == 47` and `player.y == 21`. That places the center on column 48, row 21, so the 3×3 figure covers the `!` block at columns 47–49 and rows 20–22. `!` is not a wall.

On a win the maze stays up and the program prints, at row 12, column 10:

```
Grattis, Du klarade nivå 0!
```

`0` is the level index, so the second maze prints `nivå 1`. The text means "Congratulations, you completed level N". Any key continues. After nivå 0 that enters level 1. After nivå 1 the program does not load another maze.

After the second maze the code takes the address of `levels[2]` and reads its start coordinates. The array only has indices 0 and 1. The loop then ends, the screen is cleared, and this is printed at the same position:

```
Grattis, Du klarade spelet!
```

That means "Congratulations, you completed the game". Any key clears the screen and `endwin()` restores the terminal.

The bottom row of the maze (row 24) is overwritten by a debug line:

- player `x` is the figure's left column (`player.x - 1`), and `y` is the center row
- the next `x` and `y` are button 1's coordinates
- `nobtn` when the press check does not hit a button slot
- `k:` how many arrow keys have been pressed on this level (other keys are not counted)
- `time:` seconds since the level started, from `time()` and `difftime`, printed with three decimal places

`start_color()` is called. No color pairs are set, so cells use the terminal's default colors. The cursor is hidden.

Comments at the top of `main.c` still list gates, buttons, and other hazards as to-do items. Gate 1 and button 1 are implemented as described above. Nothing in the movement or win checks treats `!` as a hazard. A `q` prompt, "Vill du verkligen avsluta denna bana?(J,N)", exists only inside a comment.

## Controls

| Key | What the loop does |
| --- | --- |
| Left, right, up, down | Move one cell when the leading-edge test and the gate test both allow it. Counts toward `k`. |
| Any other key | No move. Row 0 shows `Charcter pressed is = %3d Hopefully it can be printed as '%c'` with the key code curses returned. |

After the move-or-message handling, the program waits 10 ms (`napms(10)`) and refreshes. `DELAYSIZE` (200) is unused. The win and game-complete messages wait on `getch()` with no further prompt. No quit key is active.

## File layout

```
src/main.c        Levels, input, drawing, gates, buttons, and collision
src/levels.h      gate, button, and level structs (up to 10 gates and 10 buttons, 30×80 char grids)
src/levels.c      Empty. Not listed in the Dev-C++ project
src/Lab1.dev      Dev-C++ project: C console program, compiles main.c, links -lcurses, icon Lab1.ico
src/Makefile.win  Makefile generated by Dev-C++ 4.9.9.2
src/Lab1.ico      Icon referenced by Lab1.dev (16×16 and 32×32, 16 colors)
src/Lab1.exe      Prebuilt 32-bit Windows console program
```

`levels.h` is included by `main.c`. The `.dev` project's only compiled unit is `main.c`.

## Dependencies

- A C compiler. `Lab1.dev` has `IsCpp=0`. The makefile calls `gcc.exe`.
- PDCurses, included as `<curses.h>` and linked with `-lcurses`. That is the name used by the Dev-C++ 4.9.9.2 tree under `D:/Dev-Cpp/include` and `D:/Dev-Cpp/lib`. Calls used from that API include `initscr`, `cbreak`, `noecho`, `start_color`, `keypad`, `curs_set`, `getch`, `napms`, the `KEY_LEFT` / `KEY_RIGHT` / `KEY_UP` / `KEY_DOWN` constants, `mvaddstr`, `mvaddch`, `mvprintw`, `erase`, `refresh`, and `endwin`.
- The checked-in `Lab1.exe` contains the string `PDCurses 3.2 - Public Domain 2007` and imports `ADVAPI32.DLL`, `KERNEL32.dll`, `msvcrt.dll`, and `USER32.dll` only, so that binary does not load a separate curses DLL.
- `<io.h>` is included with the comment `för _access`. `_access` is never called. The header is a Windows header.
- ncurses provides the same curses calls listed above. This repository has no Unix makefile, and `main.c` includes the Windows header `<io.h>`.

## Build and run

The build files assume Windows, MinGW, and Dev-C++ installed at `D:/Dev-Cpp`. The commands below are copied from those files and were not executed while checking this documentation.

### Run the checked-in executable

`src/Lab1.exe` is a PE32 console program (subsystem Windows CUI). PDCurses is already linked into it. From a Windows console large enough to show 80 columns and 25 rows:

```
cd src
Lab1.exe
```

### Dev-C++

Open `src/Lab1.dev`. The project compiles `main.c` as C, passes `-lcurses` to the linker, and uses `Lab1.ico`. `PrivateResource` is empty, and `UseCustomMakefile` is 0, so the IDE does not need the resource script named in the makefile. Build and run from Dev-C++ 4.9.9.2 (the version named in `Makefile.win`), with that install's PDCurses headers and `libcurses` on the include and library paths.

### Makefile.win

From `src`, with `gcc.exe` and `windres.exe` on `PATH` and Dev-C++ at `D:/Dev-Cpp`:

```
make -f Makefile.win
```

`all` builds `Lab1.exe` from `main.o` and `Lab1_private.res`. The resource rule compiles `Lab1_private.rc`, and that file is not in the repository, so this `all` target cannot finish from a clean tree. `clean` deletes `main.o`, `Lab1_private.res`, and `Lab1.exe`.

The makefile's own recipe for `main.c`, which is the part that matches `Lab1.dev` (no resource), is:

```
gcc.exe -c main.c -o main.o -I"D:/Dev-Cpp/include"
gcc.exe main.o -o Lab1.exe -L"D:/Dev-Cpp/lib" -lcurses
```

Those paths and tool names are the recipe in `Makefile.win`. This is the Windows/Dev-C++ link step without the missing resource file; it was not executed while checking this documentation.
