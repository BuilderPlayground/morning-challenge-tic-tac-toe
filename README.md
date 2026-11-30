# Tic-Tac-Woah!

**A classic game of strategy, built with object-oriented JavaScript.**

Tic-Tac-Woah! is an interactive, two-player Tic-Tac-Toe game built with HTML, CSS, and JavaScript.

Players take turns placing X and O on a nine-square board, competing to get three marks in a row. The application tracks turns, detects wins and draws, and allows players to restart the game at any time.

## Live Demo

[Play Tic-Tac-Woah!](https://tic-tac-woah.pages.dev/)

## Application Preview

![Tic-Tac-Woah! gameplay interface](img/tic-tac-woah.png)

## Features

- **Two-Player Gameplay:** Players alternate between X and O.
- **Interactive Game Board:** Select any available square to place a mark.
- **Move Validation:** Prevent moves in occupied squares or after a game has ended.
- **Win Detection:** Identify winning combinations across rows, columns, and diagonals.
- **Draw Detection:** Recognize when all nine squares are filled without a winner.
- **Dynamic Status Updates:** Display whose turn it is or announce the game's outcome.
- **Game Reset:** Clear the board and restore the initial game state.
- **Object-Oriented Architecture:** Organize game state and functionality within a JavaScript `Game` class.

## How to Play

1. Player X takes the first turn.
2. Players alternate selecting empty squares.
3. The first player to align three marks horizontally, vertically, or diagonally wins.
4. If all squares are occupied without a winner, the game ends in a draw.
5. Select **Reset Game** to start a new round.

## Tech Stack

| Technology | Purpose |
|------------|---------|
| HTML5 | Game board structure and user interface |
| CSS3 | Styling and layout |
| JavaScript | Game logic, event handling, and state management |
| DOM API | Updating the board and displaying game results |

## Technical Highlights

### Object-Oriented Game Architecture

The application uses a JavaScript `Game` class to manage the game's state and behavior.

The class maintains the current player, board positions, active-game status, and winning combinations.

Methods handle player moves, winner detection, draw detection, turn switching, and resetting the game.

### Game State Management

A nine-element array represents the game board, with each array position corresponding to a square in the interface.

When a player selects an available square, JavaScript updates both the board array and the visible game board.

### Win and Draw Detection

The application defines eight possible winning combinations: three rows, three columns, and two diagonals.

JavaScript's `some()` method checks whether the current player occupies every position in at least one winning combination.

The `every()` method determines whether the board is full, allowing the application to detect draws when no player has won.

### DOM Manipulation and Event Handling

Event listeners respond to player selections and the reset button.

The application updates the interface dynamically to display player marks, turn information, and game outcomes without reloading the page.

## Project Roadmap

Potential enhancements include:

- **Score Tracking:** Track wins and draws across multiple rounds.
- **Single-Player Mode:** Introduce an optional computer opponent.
- **Visual Feedback:** Add animations for winning combinations and game transitions.
- **Accessibility:** Improve keyboard navigation and assistive technology support.
- **Expanded Game Modes:** Explore alternative board sizes and gameplay variations.

These are potential future enhancements rather than features currently implemented.

## Getting Started

1. Clone the repository's `answer` branch:

   ```bash
   git clone --branch answer --single-branch https://github.com/BuilderPlayground/morning-challenge-tic-tac-toe.git
   ```

2. Open the project directory:

   ```bash
   cd morning-challenge-tic-tac-toe
   ```

3. Open `index.html` in a browser, or launch it using VS Code's Live Server extension.

No installation, backend server, or API credentials are required.

## Project Structure

```text
morning-challenge-tic-tac-toe/
├── css/
│   ├── normalize.css
│   ├── reset.css
│   └── style.css
├── img/
│   └── tic-tac-woah.png
├── js/
│   └── main.js
├── index.html
└── README.md
```

## Credits & Acknowledgments

Built using the [Resilient Labs starter repository](https://github.com/Resilient-Labs/morning-challenge-tic-tac-toe).
