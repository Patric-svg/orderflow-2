# Algorithmic Trading Academy

A single-page learning roadmap that takes a beginner from financial-market basics to running an algorithmic trading strategy live. It is organised into nine phases with time estimates, plus curated courses, books, tools, communities and datasets, and a built-in progress tracker.

**Live demo:** https://orderflow-2.vercel.app

## Features

- **9-phase roadmap**: market foundations, programming, maths and statistics, trading strategies, backtesting, your first strategy, advanced topics, production deployment and live trading
- **Curated learning material**: tutorials by level (beginner, intermediate, advanced), essential books, broker APIs, Python libraries and cloud platforms
- **Progress tracker**: tick off items, see overall progress and milestone messages, reset at any time
- **Section navigation** with smooth scrolling
- **No build step**: plain HTML, CSS and JavaScript with no dependencies

## Tech stack

HTML5 · CSS3 · JavaScript

## Run locally

```bash
git clone https://github.com/Patric-svg/orderflow-2.git
cd orderflow-2
python -m http.server 8000
```

Then open http://localhost:8000, or simply open `index.html` in your browser.

## Project structure

```
index.html   # page content and roadmap
design.css   # styles
main.js      # progress tracking and navigation
```

## Roadmap

- [ ] Save progress between visits with localStorage
- [ ] Move phases and resources into a JSON file so content is easy to update
- [ ] Add a light/dark theme toggle

## Disclaimer

This project is for education only. Nothing here is financial advice, and trading carries risk.

## License

Released under the [MIT License](LICENSE).
