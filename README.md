# Momentum

Independent design studio site. Hand‑rolled, single‑file HTML. No framework, no build step.

![Momentum studio site hero](docs/screenshot.jpg)

> This is the original single-file version. The current studio site is [temujinkz/newmomentum](https://github.com/temujinkz/newmomentum) (Next.js).

## Run it

No build step. Open `index.html` in a browser, or serve the folder so relative paths behave exactly like production:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Design

- **Palette:** ink (`#0E0F13`), paper (`#F6F1E8`), gold accent (`#D6B06B`)
- **Type:** Fraunces for display, Inter for body
- **Layout:** fluid clamp‑based scale, ~1200 px container, generous gutters
- **Motion:** easing on `cubic-bezier(.2,.9,.2,1)`, 260 ms transitions

## Selected work shown

- Articulate AI, speech‑coaching iOS app
- Qapal, luxury modular retreat
- EcoAuto, EV service brand

## Stack

Plain HTML, CSS variables, Google Fonts. Zero JavaScript dependencies.

## Structure

```
index.html      single page
*.png / *.jpg   case‑study imagery
```
