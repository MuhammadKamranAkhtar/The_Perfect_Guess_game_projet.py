# The_Perfect_Guess_game_projet.py# The Perfect Guess Game

A simple, fun, and interactive command-line number guessing game built with Python. The computer picks a random number, and your goal is to guess it in as few attempts as possible!

## How It Works

1. The game generates a random secret number (typically between `1` and `100`).
2. You enter your guess in the terminal.
3. After each guess, the game gives you a hint:
   - **"Higher number please!"** if your guess is too low.
   - **"Lower number please!"** if your guess is too high.
4. Once you guess the exact number, the game congratulates you and displays the total number of attempts it took.

## Features

- **Random Number Generation:** Uses Python's built-in `random` module for a unique number every round.
- **Attempt Counter:** Tracks how many guesses you take to find the right number.
- **Instant Feedback:** Guides you closer to the target after every input.
- *(Optional)* **High Score Tracker:** Saves your best score (lowest guesses) to a local file (`highscore.txt`).

## Prerequisites

- **Python 3.x** installed on your system.
- No external libraries required (uses standard library modules only).

## How to Run

1. **Clone or download** this repository to your local machine.
2. Open your terminal or command prompt and navigate to the project folder:
   ```bash
   cd path/to/project
   ```
3. Run the Python script:
   ```bash
   python The_Perfect_Guess_game_projet.py
   ```

## Example Gameplay

```text
Guess the number (1-100): 50
Lower number please!
Guess the number (1-100): 25
Higher number please!
Guess the number (1-100): 37
You have guessed the number 37 correctly in 3 attempts!
```

## Contributing

Feel free to fork this repository, add new features (like difficulty levels, a limited number of lives, or a GUI), and submit a pull request!

## License

This project is open-source and available under the [MIT License](LICENSE).
