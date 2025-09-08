# Mahin Ahmed — Portfolio

A fast, responsive personal portfolio built with **HTML5, CSS3, and JavaScript** (no framework).

## Live Demo
Deploy to Netlify or Vercel following the steps below.

## Features
- ⚡ Fast, framework-free static site
- 📱 Fully responsive (mobile/tablet/desktop)
- 🧭 Smooth in-page navigation
- 📬 Working **contact form** via Netlify Forms
- ♿ Accessible: labels, focus styles, aria attributes
- 🧰 Easy to customize (single CSS + JS file)

## Getting Started

### 1) Local Preview
```bash
# Any static server works; examples:
# Python 3
python -m http.server 8000

# Node (if installed)
npx serve .
```
Then open `http://localhost:8000`.

### 2) Customize
- Replace text content in `index.html` (name, summary, projects, social links)
- Swap `./assets/profile.svg` with your own photo (recommended size ~400×400)
- Update the **Projects** section links for live demos and GitHub repos

### 3) Contact Form
This site is preconfigured for **Netlify Forms**. To enable:
1. Push code to GitHub
2. Create a new site on Netlify → **Import from Git**
3. After first deploy, visit **Netlify → Forms** and you’ll see a form named `contact`

**Vercel/GitHub Pages/Firebase alternative:** Use [Formspree](https://formspree.io/) or similar. Replace the `<form>` like this:
```html
<form action="https://formspree.io/f/yourid" method="POST" class="contact-form">
  <!-- same inputs -->
</form>
```

## Deployment

### Netlify (Recommended)
1. Commit and push this folder to a new GitHub repo
2. Go to Netlify → **Add new site** → **Import an existing project**
3. Build settings: _None_ (static), Publish directory: `/` (root)
4. Deploy. Netlify Forms will auto-detect the `contact` form

### Vercel
1. Import the GitHub repo into Vercel
2. Framework preset: **Other**
3. Output directory: `/`

### GitHub Pages
1. Push to GitHub
2. Settings → Pages → **Deploy from a branch** → `main` / root
3. Wait for the URL to become active

## Performance Notes
- Fonts loaded with `preconnect`
- JS is `defer` loaded
- Images use `loading="lazy"`
- Minimal CSS; no external UI libraries

## Project Structure
```
.
├── assets/
│   └── profile.svg
├── index.html
├── style.css
├── script.js
├── README.md
└── REPORT.md
```

## AI Assistant Usage
Documented in [`REPORT.md`](./REPORT.md).

---

© 2025 Mahin Ahmed
