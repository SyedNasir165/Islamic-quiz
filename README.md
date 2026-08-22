# Islamic Quiz

An interactive quiz application built as a single self-contained HTML file — no dependencies, no build step, no server required.

## What it does

A browser-based quiz on Islamic knowledge. Questions are presented one at a time, answers are checked instantly, and a score is tracked through the session.

The whole application lives in one file: `islamic_quiz_app.html` holds the markup, the styling, and the quiz logic together. That makes it genuinely portable — you can email it, open it offline, or host it anywhere static, and it just works.

## Tech stack

| Layer | Technology |
|---|---|
| Markup | HTML5 |
| Styling | CSS (embedded) |
| Logic | Vanilla JavaScript (embedded) |

No frameworks, no packages, no internet connection needed.

## Project structure

```
└── islamic_quiz_app.html    # The entire application — markup, styles, and logic
```

## Running it

Download the file and double-click it. That's the whole setup.

Or clone the repo:

```bash
git clone https://github.com/SyedNasir165/Islamic-quiz.git
cd Islamic-quiz
```

Then open `islamic_quiz_app.html` in any browser.

## Why a single file

Most quiz apps reach for a framework immediately. For something this size, that adds a build step and a dependency tree for no real benefit. Keeping it to one file meant the constraint was doing the work: state handling, answer validation, and score tracking all written directly in plain JavaScript.

## Author

**Syed Nasir** — [GitHub](https://github.com/SyedNasir165) · [LinkedIn](https://www.linkedin.com/in/syednasir21/)
