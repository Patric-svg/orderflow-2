<div align="center">

# 🎓 Algorithmic Trading Academy

**A nine-phase roadmap from market basics to live algorithmic trading**

[![Live demo](https://img.shields.io/badge/demo-orderflow--2.vercel.app-success?logo=vercel&logoColor=white)](https://orderflow-2.vercel.app)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/license-MIT-blue)

![Algorithmic Trading Academy screenshot](docs/screenshot.png)

</div>

A single-page learning roadmap organised into nine phases with time estimates, plus curated courses, books, tools, communities and datasets, and a built-in progress tracker.

## ✨ Features

- 🗺️ **9-phase roadmap**: market foundations, programming, maths and statistics, trading strategies, backtesting, your first strategy, advanced topics, production deployment and live trading
- 📚 **Curated material**: tutorials by level, essential books, broker APIs, Python libraries, cloud platforms, communities and datasets
- ✅ **Progress tracker**: phases, tutorials and books completed, with milestone messages, a reset button, and progress saved in your browser between visits
- 🧭 **Section navigation** with smooth scrolling
- ⚡ **No build step**: plain HTML, CSS and JavaScript

## 🧩 How it works

```mermaid
flowchart LR
    U[Learner] -->|ticks a checkbox| JS[main.js]
    JS --> C[Update counters and progress bar]
    JS --> M{Milestone reached? 25/50/75/100%}
    M -->|yes| A[Show milestone message]
    JS --> V[Highlight completed phases, tutorials and books]
```

## 🚀 Run locally

```bash
git clone https://github.com/Patric-svg/orderflow-2.git
cd orderflow-2
python -m http.server 8000
```

Then open http://localhost:8000, or double-click `index.html`.

## ☁️ Deploy

Import the repo in Vercel with framework preset **Other** and the root directory left blank. `index.html` is served at `/`.

## 📁 Project structure

```text
index.html   # page content and roadmap
design.css   # styles
main.js      # progress tracking and navigation
docs/        # screenshot
```

## 🛠️ Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| Live site shows **404 NOT_FOUND** at the root | The Vercel project still points at the old repository, where the page sat in `Desktop/algorithim.fx/` | In Vercel open the project → **Settings → Git**, connect it to `Patric-svg/orderflow-2`, set **Root Directory** to blank and redeploy |
| A "reset all progress?" box appears on every page load | Older `main.js` called `resetProgress()` at load | Fixed in this repo; redeploy to pick up the change |
| Progress disappears after a reload | Browser storage blocked (private window or strict privacy settings), or site data was cleared | Use a normal window and allow site data for the site |
| Page has no styling | `design.css` renamed or moved | Keep `index.html`, `design.css` and `main.js` in the same folder |
| Buttons and checkboxes do nothing | `main.js` didn't load | Open the browser console (F12) and look for a 404 or script error |

## 🗺️ Roadmap

- [x] Save progress between visits with `localStorage`
- [ ] Move phases and resources into a JSON file so content is easy to update
- [ ] Light / dark theme toggle

## ⚠️ Disclaimer

This project is for education only. Nothing here is financial advice, and trading carries risk.

## 📄 License

Released under the [MIT License](LICENSE).
