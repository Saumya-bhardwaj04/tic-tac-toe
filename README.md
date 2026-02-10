# Tic Tac Toe (JavaScript Project)

A simple browser-based Tic Tac Toe game built with HTML, CSS, and vanilla JavaScript.

## Features
- 3x3 grid with click-to-play interaction
- Alternating turns between X and O
- Win detection across rows, columns, and diagonals
- Draw detection after 9 moves
- Restart button to reset the board

## How It Works
- The grid is a set of 9 divs with the class `box`.
- A single click handler on the board updates the selected cell.
- Win conditions are checked after each move.
- On a win, the winning cells are highlighted and input is locked.
- Restart clears the board, resets the title, and re-enables input.

## File Structure
- `tictactoe.html` - Markup for the game board and controls
- `tictactoe.css` - Styling for layout, grid, and visual state
- `tictactoe.js` - Game logic, turn handling, and win checks

## Run Locally
1. Open `tictactoe.html` in any modern web browser.
2. Click a square to place a mark.
3. Use the Restart button to play again.

## Notes
- No external libraries are used.
- The winner highlight uses the `winnerClass` CSS class.