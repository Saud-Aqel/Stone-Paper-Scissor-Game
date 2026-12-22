# 🪨📄✂️ Stone-Paper-Scissor Game (C++)

## 📖 Overview

This project — **Stone-Paper-Scissor Game** — is an interactive C++ console game where the player competes against the computer over a chosen number of rounds.  

Each round evaluates choices, updates win/draw counters, changes console colors based on the round winner, and finishes with a complete **Game Over** summary.

---

## 🎯 Learning Purpose

This project was built to strengthen foundational C++ logic and modular thinking (inspired by **Dr. Abu Hadhoud** at [ProgrammingAdvices.com](https://www.programmingadvices.com)).

Key concepts practiced:
- Modeling game entities and match outcomes using `enum` (`enGameChoice`, `enWinner`) and `struct` (`strRoundInfo`, `strGameResult`).
- Implementing clean game-loop control and input validation.
- Writing readable helper functions for winner determination, choice formatting, and score aggregation.
- Providing dynamic console feedback per round and at the end of the match.

---

## 🎮 How to Play

1. Choose how many rounds to play (**1 to 10 rounds**).
2. In each round, pick your move:
   - `[1] Stone`
   - `[2] Paper`
   - `[3] Scissors`
3. The computer randomly picks its move, and the round winner is announced immediately.
4. At the end of all rounds, the **Game Over** screen displays the match statistics and overall winner, then asks if you want to play again.

---

## ✨ Key Features

- **Configurable Match Length:** Play anywhere from 1 to 10 rounds per session.
- **Round-by-Round Breakdown:** Shows Player1's choice, Computer's choice, and the round winner.
- **Dynamic Console Colors:**
  - 🟩 **Green:** Player1 wins
  - 🟥 **Red:** Computer wins
  - 🟨 **Yellow:** Draw
- **Final Game Summary:** Displays total rounds, Player1 wins, Computer wins, Draw count, and the Final Winner.
- **Play Again Support:** Resets the screen and starts a fresh match on confirmation (`Y/N`).

---

## 🔧 Technologies

- 💻 **C++ (Procedural / Functional Programming)**
- 🎲 Random Computer Choice (`<cstdlib>`, `<ctime>`)
- 🧩 `struct` & `enum` for round and game state
- 🎨 Windows Console Color Feedback

---

## 🏗️ Project Structure

```text
📂 Stone-Paper-Scissor-Game
┣ 📄 Stone-Paper-Scissor-Game.cpp
┣ 📄 Stone-Paper-Scissor-Game.slnx
┣ 📄 Stone-Paper-Scissor-Game.vcxproj
┣ 📄 Stone-Paper-Scissor-Game.vcxproj.filters
┗ 📄 README.md
```

---

## 💻 GitHub Repository
🔗 [github.com/Saud-Aqel/Stone-Paper-Scissor-Game](https://github.com/Saud-Aqel/Stone-Paper-Scissor-Game)
