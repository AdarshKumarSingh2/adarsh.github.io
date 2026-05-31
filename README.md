# Adarsh — Portfolio Website

A terminal/hacker-aesthetic portfolio for embedded systems & electronics projects.  
Built with **vanilla HTML, CSS, and JS** — zero dependencies, zero build tools.  
Hosted on **GitHub Pages** — free, fast, auto-deploys on every push.

---

## File Structure

```
portfolio/
├── index.html                        ← Main page (hero, about, projects, skills, contact)
├── .github/
│   └── workflows/
│       └── deploy.yml                ← GitHub Actions — auto-deploys on push to main
├── .gitignore
├── css/
│   └── style.css                     ← All styles
├── js/
│   └── main.js                       ← Animations, filter, scroll effects
└── projects/
    └── sepic-psu.html                ← Project detail page (duplicate for new projects)
```

---

## 🚀 Deploy to GitHub Pages — Step by Step

### Step 1 — Create a GitHub repository

Go to https://github.com/new and create a new repository.

**Important naming rule:**
| What you want | Repo name to use |
|---|---|
| `yourusername.github.io` (cleanest URL) | `yourusername.github.io` |
| `yourusername.github.io/portfolio` | any name, e.g. `portfolio` |

For the cleanest URL, name it exactly `yourusername.github.io`.

---

### Step 2 — Push your code

Open a terminal in your portfolio folder and run:

```bash
git init
git add .
git commit -m "initial portfolio"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git push -u origin main
```

---

### Step 3 — Enable GitHub Pages

1. Go to your repo on GitHub
2. Click **Settings** → scroll to **Pages** (left sidebar)
3. Under **Source**, select **GitHub Actions**
4. That's it — the workflow in `.github/workflows/deploy.yml` handles everything

GitHub will show you your live URL:  
`https://YOUR_USERNAME.github.io` or `https://YOUR_USERNAME.github.io/REPO_NAME`

First deploy takes ~1 minute. Every future push to `main` redeploys automatically.

---

### Step 4 (optional) — Custom domain

If you have a domain like `adarsh.dev`:

1. In your repo: **Settings → Pages → Custom domain** → type your domain → Save
2. At your domain registrar (Namecheap, Google Domains, etc.), add these DNS records:

```
Type    Host    Value
A       @       185.199.108.153
A       @       185.199.109.153
A       @       185.199.110.153
A       @       185.199.111.153
CNAME   www     YOUR_USERNAME.github.io
```

3. Check **Enforce HTTPS** in GitHub Pages settings (free SSL)
4. DNS propagation takes up to 24 hours

---

## Updating your site

```bash
# Make changes to your files, then:
git add .
git commit -m "add new project / update about section"
git push
```

GitHub Actions deploys the update in ~30 seconds.

---

## How to add a project

1. **Add a card in `index.html`** inside `<div id="projects-grid">`:

```html
<article class="project-card" data-category="hardware firmware">
  <div class="project-header">
    <span class="project-tag">hardware</span>
    <span class="project-tag">firmware</span>
  </div>
  <h3 class="project-title">Your Project Name</h3>
  <p class="project-desc">Short description of what it does.</p>
  <div class="project-tech">
    <code>ESP32</code><code>C</code><code>SPI</code>
  </div>
  <div class="project-footer">
    <a href="projects/your-project.html" class="project-link">view project →</a>
    <a href="https://github.com/you/repo" class="project-link" target="_blank">github →</a>
  </div>
</article>
```

`data-category` values: `hardware`, `firmware`, `software` (space-separated for multiple)

2. **Duplicate `projects/sepic-psu.html`** → rename → fill in your content.

---

## Tips

- Compress images to under 300 KB before adding them: https://squoosh.app
- Add a `favicon.ico` to the root folder for a browser-tab icon
- `.dev` domains cost ~$12/year on Namecheap or Cloudflare Registrar
