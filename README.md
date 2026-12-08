<p align="center">
  <img src="./public/readme/animated-hero.svg" alt="Number Guessing Game — Java Swing Interactive Game with Hints, Best Score Persistence & Confetti Popup." width="100%">
</p>

<p align="center">
  <img alt="Java" src="https://img.shields.io/badge/Java-Swing%20Game-007BA7?style=flat-square&labelColor=050505&logo=openjdk&logoColor=F8FAFC">
  <img alt="Graphics" src="https://img.shields.io/badge/Effects-ConfettiPanel-FF2D75?style=flat-square&labelColor=050505">
  <img alt="Branch" src="https://img.shields.io/badge/Source-javacode%20branch-8B5CF6?style=flat-square&labelColor=050505">
</p>

<h3 align="center">An interactive Java Swing number-guessing game (1–100) featuring player profiles, directional hints, persistent best scores, and a custom confetti celebration panel.</h3>

<p align="center">
  <a href="#-the-problem">The problem</a> ·
  <a href="#-the-solution">The solution</a> ·
  <a href="#-how-it-works">How it works</a> ·
  <a href="#-game-loop-custom-effects">Game Loop & Custom Effects</a> ·
  <a href="#-workflow">Workflow</a> ·
  <a href="#-architecture">Architecture</a> ·
  <a href="#-local-setup--usage">Setup</a>
</p>

---

## ◆ The problem

Console guessing games quickly feel repetitive without visual state feedback, high-score memory, or rewarding win feedback.

Adding player identity, dynamic hints, and custom Swing graphics turns a classic beginner exercise into a polished mini-game:

**How do game state, file-backed high scores, and custom `Graphics` celebration panels work together in Swing?**

---

## ◆ The solution

Number Guessing Game (`random.java`) delivers a complete desktop game loop inside `JFrame`:

- Player name prompt (`askPlayerName()`) personalized in the game window
- Random target generation between `1` and `100` with live attempt counter
- Directional feedback (`Too High!` / `Too Low!`) paired with `getHint()` clues
- Persistent best-score tracking (`loadBestScore()` / `saveBestScore()`)
- Custom `ConfettiPanel extends JPanel` (`showConfettiPopup()`) celebrating every correct guess before resetting for the next round

```text
Prompt Player Name & Load Best Score
       ↓
Generate Target (1–100)
       ↓
Submit Guess -> Increment Attempts
       ↓
Compare: Too High / Too Low / Correct
       ↓
ConfettiPopup & Save Best Score -> Next Round
       ↺
```

Implemented in `random.java` on the `javacode` branch.

---

## ◆ How it works

<p align="center">
  <b>Enter Name → Guess 1–100 → Read Hint → Win Round → Confetti → New Best</b>
</p>

<table>
<tr>
<td width="33%" valign="top">

**Player Identity**

Prompts for player name on startup and displays it alongside current attempts.

</td>
<td width="33%" valign="top">

**Live Hints**

Returns `Too High!` or `Too Low!` with contextual clues from `getHint()`.

</td>
<td width="33%" valign="top">

**Best Score Persistence**

Reads and saves lowest-attempt records across sessions via `loadBestScore()` and `saveBestScore()`.

</td>
</tr>
<tr>
<td valign="top">

**Confetti Celebration**

Renders a custom `ConfettiPanel` popup on victory and resets cleanly for the next round.

</td>
</tr>
</table>

---

## ◆ Game Loop & Custom Effects

`random.java` structures UI state, persistence, and custom painting cleanly:

- `handleGuess()` validates integer input and shows `Enter a valid number!` on parse errors.
- `ConfettiPanel` overrides `paintComponent(Graphics g)` to draw celebration graphics.

<table>
<tr>
<td width="50%" valign="top"><img src="./public/readme/feature-illustrations/game-state.svg" alt="Hints & Best Score Memory" width="100%"></td>
<td width="50%" valign="top"><img src="./public/readme/feature-illustrations/confetti-panel.svg" alt="ConfettiPanel Celebration" width="100%"></td>
</tr>
</table>

---

## ◆ Workflow

<p align="center">
  <img src="./public/readme/workflow.svg" alt="Number Guessing Game Workflow" width="100%">
</p>

Once a round is won, the game saves any new record, plays the celebration popup, and regenerates a fresh number automatically.

---

## ◆ Why Number Guessing Game

Adding persistence and custom Swing graphics elevates a simple 1–100 guessing prompt into a complete replayable game.

**One window. Smart hints. Persistent high scores.**

---

## ◆ Product

### Game Window (`random`)

Manages player name, guess field, attempt counter, hints, and score persistence.

### Victory Graphics (`ConfettiPanel`)

Custom `JPanel` celebrating winning guesses.

---

## ◆ Technology

| Layer | Technology |
| --- | --- |
| Language | Java (JDK) |
| UI & Graphics | Java Swing (`JFrame`, `JPanel`, `Graphics`, `JOptionPane`) |
| I/O | `java.io.*` best-score persistence |
| Source Branch | `javacode` (`random.java`) |

---

## ◆ Architecture

<p align="center">
  <img src="./public/readme/architecture.svg" alt="Number Guessing Game System Architecture" width="100%">
</p>

- Source code (`random.java`) is stored on the `javacode` branch.

---

## ◆ Local Setup & Usage

Checkout the `javacode` branch where `random.java` resides:

```bash
git clone https://github.com/pothireddybhavyasri/random_number_guessing_game.git
cd random_number_guessing_game
git checkout javacode
javac random.java
java random
```

---

## ◆ Source

[**https://github.com/pothireddybhavyasri/random_number_guessing_game**](https://github.com/pothireddybhavyasri/random_number_guessing_game)

---

## ◆ Built with purpose

> **Small games become memorable when responsive feedback, score tracking, and playful graphics work together.**

**Pick a number. Follow the hints. Beat the best score.**
