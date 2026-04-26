# Yash Somani — Portfolio

Personal portfolio site for Yash Somani (Data & Business Analyst).

Static single-page site built with React 18 + Babel Standalone (loaded via CDN). No build step — open `index.html` directly or serve as static files.

## Live

https://singhtejpreet2004.github.io/somani-yash-portfolio/

## Local preview

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Stack

- React 18 (UMD)
- Babel Standalone (in-browser JSX transform)
- Plain CSS (`tokens.css`, `site.css`)

## Structure

- `index.html` — entry, loads React + JSX scripts in order
- `app.jsx` — root component, theme + active-section hooks
- `scene-*.jsx` — Hero, About, Skills, Projects, Contact sections
- `motion.jsx`, `icons.jsx`, `tweaks-panel.jsx` — shared primitives
- `uploads/` — resume PDF
