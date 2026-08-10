# Ansh Patel — Portfolio

Personal portfolio site built with plain HTML, CSS, and JavaScript — no build step, no framework, deploys free on GitHub Pages.

## Structure

```
Portfolio/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── main.js
├── assets/
│   ├── img/          # hero, about, avatar images
│   └── files/         # downloadable resume PDF
└── README.md
```

## Run locally

No build tools needed. Either:

- Open `index.html` directly in a browser, or
- Serve it locally for a cleaner experience:
  ```bash
  python -m http.server 8000
  # then visit http://localhost:8000
  ```

## Deploy to GitHub Pages (free)

Repo: **ap4204/ap4204.github.io** → a repo named `<username>.github.io` is
treated specially by GitHub Pages and publishes straight to the root URL:
`https://ap4204.github.io/` (no `/portfolio/` suffix).

The repo already exists on GitHub (created and renamed to `ap4204.github.io`).

### 1. Commit any pending changes
Open a terminal in this folder (`D:\Ansh\Files\Portfolio`) and check status:

```bash
git status
git add .
git commit -m "Update portfolio"
```

### 2. Push this folder to GitHub

```bash
git branch -M main
git remote add origin https://github.com/ap4204/ap4204.github.io.git
git push -u origin main
```

If a remote named `origin` already exists, use `git remote set-url origin https://github.com/ap4204/ap4204.github.io.git` instead.

### 3. Enable GitHub Pages
For a `<username>.github.io` repo, Pages is usually already on automatically once you push to `main`. If it isn't live within a few minutes:
1. On GitHub, go to the repo → **Settings** → **Pages**.
2. Under "Build and deployment", set **Source** to `Deploy from a branch`.
3. Set **Branch** to `main` and folder to `/ (root)`.
4. Click **Save**.

The site will be live at:

**https://ap4204.github.io/**

### 4. Future updates
Whenever you change the site:

```bash
git add .
git commit -m "Update portfolio"
git push
```

GitHub Pages redeploys automatically on every push to `main`.

## Notes

- All asset paths are relative, so the site works whether it's hosted at the domain root or under `/portfolio/`.
- The resume PDF is served from `assets/files/Ansh_Patel_Resume.pdf` — replace this file any time you update your resume, keeping the same filename so the "resume" link in the nav keeps working.
- To use a custom domain instead of `github.io`, add a `CNAME` file to the repo root with your domain, and configure DNS per [GitHub's custom domain docs](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site).
