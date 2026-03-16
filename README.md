# CALC-9X — Scientific Calculator

A sleek, dark-themed scientific calculator built as a single HTML file. No dependencies, no build step — just open in a browser.

## Features

- **Basic arithmetic** — addition, subtraction, multiplication, division
- **Trigonometry** — sin, cos, tan, asin, acos, atan (DEG / RAD modes)
- **Logarithms** — log (base 10), ln (natural log), 10ˣ
- **Powers & roots** — x², xʸ, √, ∛
- **Other functions** — |x|, 1/x, n!, %
- **Constants** — π, e
- **Memory** — MC, MR, M+, M−
- **Keyboard support** — type numbers and operators directly
- **Toggle sign** (±) and backspace (⌫)

## Usage

No installation required. Open `index.html` in any modern browser.

```
double-click index.html
```

Or serve locally:

```bash
# Python
python -m http.server 3000

# Node.js
npx serve .
```

Then visit `http://localhost:3000`.

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `0–9`, `.` | Input digits |
| `+`, `-`, `*`, `/` | Operators |
| `(`, `)` | Parentheses |
| `Enter` or `=` | Calculate |
| `Backspace` | Delete last character |
| `Escape` | Clear all |

## Tech Stack

- Plain HTML, CSS, JavaScript
- Fonts: [Orbitron](https://fonts.google.com/specimen/Orbitron) + [Share Tech Mono](https://fonts.google.com/specimen/Share+Tech+Mono) (Google Fonts)

## Author

[TayemKhorshed](https://github.com/TayemKhorshed)
