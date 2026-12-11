<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7c5cfc,100:f472b6&height=180&section=header&text=Muse-by-meta-desktop-app&fontSize=42&fontColor=ffffff&animation=fadeIn" alt="Muse-by-meta-desktop-app banner" />
# Muse-by-meta-desktop-app

![Muse-by-meta-desktop-app](assets/hero.svg)
> Muse Desktop + fedpromptly Portfolio - a single merged project: the Electron desktop wrapper for Muse, the marketing and download site, and the fedpromptly portfolio pages.
![Muse AI](https://img.shields.io/badge/Muse%20AI-7c5cfc?style=for-the-badge)
![museai](https://img.shields.io/badge/museai-7c5cfc?style=flat-square)
![FedPromptly](https://img.shields.io/badge/FedPromptly-fedpromptly.com-ff7a59?style=flat-square)
</div>
## Screenshots

![social-image](assets/images/social-image.webp)

![social-image](landing/portfolio/assets/images/social-image.webp)


---

# Muse Desktop + fedpromptly Portfolio

This is the single merged project. It contains:

- `src/` — the Electron desktop wrapper for Muse.
- `landing/` — the Muse marketing and download site.
- `landing/portfolio/` — the fedpromptly portfolio pages, now part of the same project and deployment.

## Web routes

- `/` — Muse landing page
- `/download` — Muse download page
- `/security` — Muse security page
- `/portfolio` — fedpromptly portfolio homepage
- `/portfolio/support` — portfolio support page
- `/portfolio/404` — portfolio route error page

## Development

```bash
npm ci
npm run typecheck
npm run lint
npm run test
npm run dev
```

To preview the complete static site locally:

```bash
npm run preview:site
```

The desktop app remains an honest Electron wrapper around the Muse web app. The portfolio is a static site inside the same repository and deployment; it is no longer a separate project.