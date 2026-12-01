<h1 align="center">🌐 Personal Portfolio</h1>

<p align="center">
  My personal portfolio website — a single-page static site showcasing my
  projects, skills and background in AI & data science.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/GitHub%20Pages-222222?style=flat-square&logo=githubpages&logoColor=white" alt="GitHub Pages" />
  <img src="https://img.shields.io/badge/status-live-2A9D8F?style=flat-square" alt="Live" />
</p>

<p align="center">
  <a href="https://nihatgaribli.github.io/portfolio/"><b>🔗 View Live Site</b></a>
</p>

---

## ✨ About

A lightweight, dependency-free personal website built with plain HTML (and inline CSS/JS). It is served by **GitHub Pages** from the `gh-pages` branch.

## 🛠️ Tech Stack

`HTML` · `CSS` · `JavaScript` · `GitHub Pages`

## 📁 Project Structure

```
portfolio/
├── index.html              # The complete single-page site
├── 404.html                # Custom "page not found" page
├── Nihat-Garibli-CV.pdf    # CV behind the "Download CV" button
└── .github/workflows/      # Unused Actions deploy workflow (see Deployment)
```

## 🚀 Run Locally

```bash
git clone https://github.com/nihatgaribli/portfolio.git
cd portfolio

# Just open the file in your browser:
start index.html      # Windows
# open index.html     # macOS
```

## 🌍 Deployment

The live site is published from the **`gh-pages`** branch (**Settings → Pages → Deploy from a branch**). To update it, push the changes to `gh-pages`; a push to `main` does not change the live site.

The `deploy-pages.yml` workflow on `main` targets the GitHub Actions deploy method, which this repository does not use, so its runs fail and can be ignored.

---

<p align="center"><i>Designed & built by Nihat Garibli.</i></p>
