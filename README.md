# 🌐 Portfolio Site

My personal portfolio: all my projects in one place, filterable by category (AI & agents, Full-Stack, Frontend, Backend), with a light/dark theme.

**Live:** https://leahlevovitz.github.io

## 🏗️ How it's built
Plain HTML, CSS and JavaScript, with no framework and no build step.

```
index.html    # page layout
style.css     # styles + light/dark theme
projects.js   # the data: profile and project list
app.js        # renders the profile, filters and project cards from projects.js
img/          # project screenshots
```

To add a project I only edit `projects.js`; the page renders it automatically.

## 🚀 Run locally
```bash
python -m http.server 8000
```
Then open http://localhost:8000.

## 💡 What I learned
- Keeping the content in one data file, separate from the rendering code, makes the site easy to update.
- A small site doesn't need a framework: about 200 lines of plain JavaScript and GitHub Pages are enough.

---
👩‍💻 Built by **Leah Levovitz** · [GitHub](https://github.com/leahlevovitz)
