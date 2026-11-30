# Mini Projects

A collection of small browser tools built with plain HTML, CSS and JavaScript, all sharing one visual style (green, brass and parchment, inspired by a Casio fx-991 calculator). No frameworks, no build step.

**Live demo:** add your GitHub Pages link here.

## Projects

| Tool | What it does | Concepts used |
|---|---|---|
| Calc 991 (`/calculator/`) | Scientific calculator with history, memory, constants, trig | Expression parser, state handling |
| Tip splitter | Split a bill by person with a tip percentage | Input validation |
| Unit converter | Length, weight, temperature, Nepali land units and tola | Lookup tables |
| Pomodoro | 25/5/15 minute timer | Timers, state |
| Password generator | Random passwords, unbiased sampling | Web Crypto API, Clipboard API |
| Expense tracker | Log spending by category with totals | localStorage, CRUD |
| BMI and age | BMI range and exact age | Date maths |
| To-do list | Add, check, delete tasks | localStorage, DOM |
| Word counter | Words, characters, sentences, reading time | Regex |
| Dice and coin | d6, d20, coin flip | Randomness |
| Countdown | Days until an event | Dates, localStorage |
| Color picker | HEX, RGB, HSL with copy | Color conversion |
| Typing test | WPM and accuracy | Timing, events |
| Rock paper scissors | Play the computer | Game logic |
| Habit tracker | Daily check-ins with streaks | Date logic, localStorage |
| Flashcards | Flip, shuffle, add cards | localStorage |
| Markdown previewer | Live preview with escaped HTML | Parsing, XSS-safe output |
| Tic-tac-toe | Play the computer (minimax) | Recursion |
| Snake | Classic game with keyboard and buttons | Canvas, game loop |
| Memory match | 16-card pair game | State, timeouts |
| Quote of the day | Daily line | Date-based selection |
| Mood playlist | Songs by mood, links to search | Arrays, shuffling |
| Digital clock | Themes and 12/24-hour | Intervals, localStorage |
| Weather | Current weather for any city | fetch, async/await, Open-Meteo API |
| Pixel art | 16 x 16 editor with PNG export | Canvas, pointer events |
| Quiz | Multiple choice with score | State, DOM |

## Run locally

Open `index.html` for the main page. The calculator lives in `calculator/`. Keep the folder structure intact: every page loads `utilities/theme.css`.

## Structure

```
index.html, style.css, script.js   Calc 991
utilities/theme.css                shared styles
utilities/<tool>/index.html        one folder per tool
```

## Notes

- Data for the to-do list, expenses, habits, flashcards and countdown is stored in your browser only.
- The weather tool needs an internet connection.
