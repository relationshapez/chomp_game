# Relationshapez: Chomp Game

This project contains a single-file HTML version of the game **Chomp** for classroom exploration and mobile-friendly play.

The remote version will be available at:

https://relationshapez.github.io/chomp_game/

## Files

- `index.html` — the complete Chomp Game app
- `README.md` — this documentation file

## How to Play

Chomp is played on a rectangular chocolate bar. The red square in the lower-left corner is poison.

Players take turns choosing one remaining square. When a player chooses a square, that square and every remaining square above it and to its right are removed from the board.

The player who chooses the red poison square loses. When the poison square is selected, the game displays:

```text
You lose.
```

Player 1 moves first. During the game, the upper-right corner shows whose turn it is. Once a player loses, the player display disappears.

## Game Controls

The app has two views: **Game** and **Settings**. The app opens in the Game view with a default game already started.

### Game View

- **Undo** goes back one move. Pressing it repeatedly steps backward through the game history all the way to the starting board.
- **Reset** returns the current game to its starting board size and starts again with Player 1.
- The board is active only while a game is running.

### Settings View

Use **Stop** before changing settings. When a game is stopped, the board becomes inactive and the settings become editable. Use **Start** to begin a new game with the selected settings.

Settings options:

- **Columns** sets the number of columns in the board, from 1 to 10.
- **Rows** sets the number of rows in the board, from 1 to 10.
- **Random size** chooses a random number of columns and rows and disables the row and column inputs while selected. A new random size is chosen each time a new game is started with this option selected.
- **Show coordinates** labels each square as `(x,y)`, with the poison square at `(0,0)`. The `x` coordinate increases to the right, and the `y` coordinate increases upward.
- **Show safe moves** highlights moves that leave the next player in a losing position. These highlighted moves are winning moves for the current player when they exist.

## Notes for Classroom Use

The game is designed to be minimal on the screen so it works well on phones and tablets. Explanations and teaching notes should be kept outside the HTML interface when possible.

## License

Copyright (c) 2026 Alan Miller.

This project is released under the **MIT License**.

See the [`LICENSE`](LICENSE) file for the full license text.
