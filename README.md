# Personal Website — Setup & Upload Checklist

Quarto site, auto-deployed to GitHub Pages by GitHub Actions on every push to `main`.

## 1. Put it live (one time, ~10 min)

1. Create a **public** repo on GitHub named exactly **`tuhinbagi.github.io`** (your username).
2. Upload the contents of this folder (not the folder itself) to the repo, **including the hidden `.github/` folder**.
   - Easiest: GitHub Desktop, or in a terminal:
     ```bash
     cd personal-website
     git init && git add . && git commit -m "Initial site"
     git branch -M main
     git remote add origin https://github.com/tuhinbagi/tuhinbagi.github.io.git
     git push -u origin main
     ```
   - The web "Upload files" button skips hidden folders, so if you use it, create
     `.github/workflows/publish.yml` manually via "Add file → Create new file" and paste its contents.
3. Repo **Settings → Pages → Build and deployment → Source: GitHub Actions**.
4. Watch the **Actions** tab. When it's green (~2 min), the site is live at `https://tuhinbagi.github.io`.

## 2. Files to upload (replace the placeholders, keep the same filenames)

| File | What it is | Size tip |
|---|---|---|
| `assets/img/headshot.jpg` | Your headshot (square crop) | ~600×600 px |
| `assets/img/favicon.png` | Browser-tab icon (initials or logo) | 64×64 px |
| `assets/research/theme1.png` | Figure: critical mineral supply chains / graphite | ~1200×800 px |
| `assets/research/theme2.png` | Map: mine-siting model | ~1200×800 px |
| `assets/research/theme3.png` | Map: EV fleet turnover (FTOM) | ~1200×800 px |
| `assets/engagement/highlight1.png` | MCV image or logo | ~800×450 px |
| `assets/engagement/highlight2.png` | RFF / policy image | ~800×450 px |
| `assets/engagement/highlight3.png` | Photo from your talk | ~800×450 px |
| `files/cv.pdf` | Academic CV | — |
| `files/resume.pdf` | 1-page industry résumé | — |
| `files/papers/*.pdf` *(optional)* | Paper PDFs you're allowed to post | — |

## 3. Text to edit (search for `PLACEHOLDER`, `XXXX`, `tuhinbagi`, `UNIQNAME`, `Bagi`)

| File | What to fill in |
|---|---|
| `_quarto.yml` | Name, GitHub username, email, Scholar, LinkedIn links |
| `index.qmd` | Name, 2–3 sentence bio, advisor/lab/MCV/RFF links, news items |
| `research.qmd` | Overview + 3 theme descriptions, paper links, funding |
| `publications.qmd` | Your papers (bold your name with `[Name]{.me}`) |
| `engagement.qmd` | 3 highlight cards, Policy, Industry, Talks, Teaching & Mentoring |
| `cv.qmd` | "Last updated" date |
| `contact.qmd` | Email, office address, profile links |

Tip: in VS Code, **Ctrl/Cmd + Shift + F → `PLACEHOLDER`** finds everything.

## 4. Preview locally (optional)

Install Quarto (https://quarto.org/docs/get-started/), then in this folder:
```bash
quarto preview
```

## 5. Updating later

Edit any `.qmd` file → commit → push. The site rebuilds automatically.

## Theming

Change the two colors at the top of `styles.scss` (`$primary`, `$secondary`) to re-theme the site.
