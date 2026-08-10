# Ansh Patel — Portfolio

**Live site:** [anshpatel4204.github.io](https://anshpatel4204.github.io/)

Personal portfolio for Ansh Patel — Software Developer at Silmates Private Limited, working across database, backend, and Qt/QML frontend layers on medical-device software, and expanding into cybersecurity. Built with plain HTML, CSS, and JavaScript — no build step, no framework, no dependencies to install.

## Overview

The site covers:

- **About** — background and current focus areas
- **Skills** — programming, frontend, embedded/desktop, database, cybersecurity, tools
- **Experience** — work history and education timeline, including SSC/HSC through MCA
- **Projects** — featured company work at Silmates plus personal and academic projects, with filterable categories (Web / IoT / Academic)
- **Certifications** — verified Coursera / IBM credentials
- **Contact** — email, phone, LinkedIn, GitHub, with one-click copy

### Features

- Scroll-triggered reveal animations with staggered card entrances
- Animated stat counters in the hero section
- Scroll progress indicator
- Filterable project grid
- Subtle tilt effect on featured project cards
- Copy-to-clipboard on contact details
- Fully responsive, mobile-friendly layout
- Zero external JS frameworks — vanilla HTML/CSS/JS only

## Project structure

```
anshpatel4204.github.io/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── main.js
├── assets/
│   ├── img/            # hero, about, avatar images
│   └── files/           # downloadable resume PDF
└── README.md
```

## Running locally

No build tools required.

```bash
# Option 1 — just open it
open index.html   # or double-click the file

# Option 2 — serve it locally
python -m http.server 8000
# then visit http://localhost:8000
```

## Deployment

This repository is named `anshpatel4204.github.io` — a name GitHub Pages treats specially: any repo matching `<username>.github.io` publishes automatically to the clean root URL `https://anshpatel4204.github.io/`, with no extra configuration needed once you push to `main`.

**To publish changes:**

```bash
git add .
git commit -m "Update portfolio"
git push
```

GitHub Pages redeploys automatically within a minute or two of every push to `main`.

**If Pages isn't enabled yet:** go to the repo → **Settings** → **Pages** → set **Source** to `Deploy from a branch`, **Branch** to `main`, folder to `/ (root)` → **Save**.

**Custom domain (optional):** add a `CNAME` file to the repo root containing your domain, then configure DNS per [GitHub's custom domain docs](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site).

## Notes

- All asset paths are relative, so the site renders correctly regardless of where it's hosted.
- The résumé is served from `assets/files/Ansh_Patel_Resume.pdf` — replace this file (keeping the same name) any time it's updated, so the "resume" link in the nav keeps working.

## Contact

- Email: [anshpatel4204@gmail.com](mailto:anshpatel4204@gmail.com)
- LinkedIn: [ansh-patel-70a95122a](https://www.linkedin.com/in/ansh-patel-70a95122a/)
- GitHub: [@anshpatel4204](https://github.com/anshpatel4204)
