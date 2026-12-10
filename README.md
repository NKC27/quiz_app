# JavaScript Quiz

A short timed quiz on JavaScript basics. You get 30 seconds to answer ten multiple-choice questions, and you can save your score to a high score table at the end.

**Live site:** https://nkc27.github.io/quiz_app/

![A quiz question with four answer buttons and the timer above](docs/screenshots/question.png)

## What it does

- Starts from a menu where you can begin the quiz or view the high scores.
- Shows one question at a time with four answers. Picking an answer moves straight on to the next question.
- Runs a single 30-second timer for the whole quiz. When it reaches zero, the quiz ends, however many questions you've answered.
- At the end, shows your score and lets you save it under your name.
- Keeps the high scores in the browser's local storage and shows the top ten, highest first.

<p align="center">
  <img src="docs/screenshots/end.png" alt="The end screen with the score and a name field" width="48%">
  &nbsp;
  <img src="docs/screenshots/highscores.png" alt="The high score table, sorted from highest to lowest" width="48%">
</p>

On a phone the answers stack into a single column, so each one is easy to tap.

<p align="center">
  <img src="docs/screenshots/mobile-question.png" alt="The quiz on a phone, with the answers stacked" width="260">
</p>

## How it's built

It's plain HTML, CSS and JavaScript, with no framework and no build step. Everything is in three files:

```
index.html   the four screens: menu, quiz, end and high scores
script.js    the questions, the timer, scoring and the high score table
styles.css   layout and animations
```

All four screens are in the page from the start. Moving between them just hides every screen and shows the one you want. The questions are an array of objects, each holding the question, its answers and the index of the correct answer, so adding a question means adding one more object.

## Things I fixed when I came back to it

This was one of my early projects. When I came back to it, I found a few things I'd do differently now:

- **The high score table could run code.** The names were added to the page as HTML, so a name like `<img src=x onerror=alert(1)>` would have run as code when the table loaded. Each name is now set as plain text, so it shows up exactly as typed.
- **The high scores weren't sorted.** They were listed in the order they were saved. They're now sorted from highest to lowest, and only the top ten are shown.
- **The answer buttons ran into each other.** They're now laid out in a grid with space between them, two across on a computer and one per row on a phone.

## Running it locally

Download or clone the repository and open `index.html` in a browser. There's nothing to install.
