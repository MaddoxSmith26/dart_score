# dart_score

A dart scoreboard that runs in the browser. One file, no install.

## What it does

- Games: 301, 501, 701 (optional double out), Cricket, Cut-throat Cricket, Around the Clock, High Score and Shanghai
- Individuals or teams, with team members rotating turns
- Tap each dart on the keypad. Busts, cricket marks, checkout hints and winners are handled automatically
- Live camera view of the board, with the current scores shown over the video
- Automatic scoring from the camera: line the board up once, then each dart is scored as it lands
- Win tally and a log of recent games, saved in the browser

## Using it

Open `index.html` over https (GitHub Pages works). The camera only opens on an https page, and the browser will ask for permission the first time.

To host it with GitHub Pages: Settings, Pages, deploy from the `main` branch, root folder.

## Automatic scoring

1. Put the phone on a stand where it sees the whole board. It must not move during the game.
2. Start a game, turn on the camera and tap "Set up auto scoring".
3. The app looks for the board by its red and green rings and places four dots on it. Check that the yellow lines sit on the wires and the yellow numbers match the numbers on the board. Use the Numbers arrows if they are turned, or drag a dot to fine tune. If the board is not found, drag the dots to the outside edge of the double ring at 20, 6, 3 and 11.
4. With no darts in the board, tap "Board is empty, start".

The app compares each still picture of the board with the one before it, finds the new dart, and works out where its tip is. Pull the darts after each turn. A dart that misses the board is not seen, so tap Miss for it. If a dart is read wrong, tap Undo and enter it by hand.
