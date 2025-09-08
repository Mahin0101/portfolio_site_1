# Brief Report: AI-Assisted Portfolio Website

**Author:** Mahin Ahmed  
**Date:** 2025-09-06

## AI Tool Chosen and Why
I used **ChatGPT (GPT‑5 Thinking)** as my primary AI coding assistant. I chose it for:
- High-quality code generation for vanilla HTML/CSS/JS
- Ability to create all assignment deliverables (code, README, report) in one session
- Quick iteration on copy, accessibility, and responsiveness

## How AI Helped
- **Scaffolding & Boilerplate:** Generated a clean, responsive layout with semantic HTML and accessible labels.
- **Design System:** Suggested a minimal, modern theme (brand gradient, soft borders, rounded corners) optimized for readability and speed.
- **Contact Form:** Configured Netlify Forms and provided alternatives (Formspree) for other hosts.
- **Performance Hints:** Ensured lazy-loading images, deferred JS, and limited external assets.
- **Content Drafting:** Wrote concise hero/about/project copy tailored to my EEE/HVAC profile.

## Challenges & Solutions
1. **Working Form on Static Hosting**  
   - *Challenge:* Need a “working” form without a custom backend.  
   - *Solution:* Use **Netlify Forms** (data attributes + hidden input). Alternative: Formspree for non‑Netlify hosts.

2. **Mobile Navigation & Smooth UX**  
   - *Challenge:* Keep UI clean on phones.  
   - *Solution:* Small, accessible hamburger menu with `aria-expanded` state and smooth scroll.

3. **Fast Loading Without Frameworks**  
   - *Challenge:* Professional look while staying fast.  
   - *Solution:* Vanilla CSS with a small design system; defer JS; no large libraries.

4. **Responsiveness Across Breakpoints**  
   - *Challenge:* Keep the grid readable from 320px to large desktops.  
   - *Solution:* CSS grid with clear breakpoints (900px, 560px); test in browser dev tools.

## What’s Next
- Replace placeholder links in **Projects** with real demos/repos.
- Swap `assets/profile.svg` with a professional headshot.
- Add simple analytics (e.g., Netlify Analytics) and an email alias.
- Optional: Add a blog section (Markdown → static).

## Assignment Mapping
- **Header / Hero / About / Projects / Contact / Footer:** Implemented in `index.html`
- **Responsive & Modern Design:** `style.css` grids, breakpoints, buttons, and theming
- **Working Contact Form:** Netlify Forms (ready after deploy to Netlify)
- **Smooth Navigation:** JS scroll and mobile menu
- **Fast Loading:** Minimal assets, deferred JS, lazy images
- **AI Integration:** Documented above and in the Git history/this report
- **Deliverables:** Code + README + this Report; deploy to Netlify/Vercel/GitHub Pages

---

*End of report*
