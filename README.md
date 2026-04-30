# Leander MacVane, APA — Personal Website

A four-page static site for Leander MacVane, APA — retirement plan consultant and Director of Sales & Business Development at Apex Pension Strategies, Inc.

**Pages:** Home · About · Services · Contact
**Stack:** Plain HTML + CSS (no build step, no dependencies)
**Fonts:** Cormorant Garamond + Inter (loaded from Google Fonts)

---

## Deploy to GitHub Pages (5 minutes)

### 1. Create a new repository

1. Go to [github.com/new](https://github.com/new)
2. Name the repo something like `leander-macvane-site` (or, if you want the site URL to be `https://YOUR-USERNAME.github.io/`, name the repo exactly `YOUR-USERNAME.github.io`)
3. Set it to **Public** (Pages requires public on the free tier)
4. Don't add a README, .gitignore, or license — leave it empty
5. Click **Create repository**

### 2. Upload the files

You have two options:

**Option A — Drag & drop (easiest)**

1. On the new empty repo page, click **uploading an existing file**
2. Drag every file from this folder into the upload box:
   - `index.html`
   - `about.html`
   - `services.html`
   - `contact.html`
   - `style.css`
   - `README.md`
3. Scroll down, click **Commit changes**

**Option B — Command line (if you prefer)**

```bash
cd path/to/this/folder
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/leander-macvane-site.git
git push -u origin main
```

### 3. Turn on GitHub Pages

1. In the repo, go to **Settings** (top tab)
2. Scroll to **Pages** in the left sidebar
3. Under "Build and deployment":
   - **Source:** *Deploy from a branch*
   - **Branch:** `main` · `/ (root)` · **Save**
4. Wait ~1 minute. Refresh the page.
5. GitHub will display: **Your site is live at `https://YOUR-USERNAME.github.io/leander-macvane-site/`**

That URL is your live site. Share it.

---

## Custom domain (optional)

If you own a domain (e.g., `leandermacvane.com`):

1. In repo **Settings → Pages → Custom domain**, enter your domain and save.
2. At your domain registrar (GoDaddy, Namecheap, etc.) add these DNS records:
   - **A records** pointing the apex (`@`) at GitHub's IPs:
     - `185.199.108.153`
     - `185.199.109.153`
     - `185.199.110.153`
     - `185.199.111.153`
   - **CNAME** for `www` pointing at `YOUR-USERNAME.github.io`
3. Back in GitHub Pages settings, check **Enforce HTTPS** once the cert is issued (usually within an hour).

---

## Before launch — replace placeholder content

These items use reasonable defaults from public sources. Confirm with Leander before going live:

| What | Where | Current value |
|------|-------|---------------|
| Email | All footers + contact page | `lmacvane@apexpension.com` |
| Phone | All footers + CTAs | `(770) 410-5022` (Apex main line) |
| LinkedIn URL | All pages | The URL you provided |
| Bio copy | `about.html` | Drafted from public profile data |
| Headshot | `index.html`, `about.html` (`.bio-portrait` div) | Currently shows monogram "LM" placeholder |
| Scheduling link | `contact.html` (search for `href="#"` on the schedule link) | Placeholder — replace with Calendly URL |

To swap in a headshot, replace this block (in `index.html` and `about.html`):

```html
<div class="bio-portrait">
  <div class="initials">LM</div>
  <div class="credential">APA · NIPA</div>
</div>
```

…with:

```html
<img src="leander.jpg" alt="Leander MacVane, APA" class="bio-portrait" style="object-fit:cover;">
```

…and add `leander.jpg` to the same folder.

---

## Updating the site after launch

Any change to a file in the repo redeploys automatically within a minute or so. To edit copy:

1. In the repo on GitHub, click any `.html` file
2. Click the **pencil icon** (edit)
3. Make changes, scroll down, click **Commit changes**
4. Refresh your live site after a minute

---

## File structure

```
.
├── index.html       # Home page
├── about.html       # About / bio
├── services.html    # Services + process + FAQ
├── contact.html     # Contact form, info, scheduling
├── style.css        # Shared stylesheet
└── README.md        # This file
```

No build, no Jekyll, no dependencies — GitHub Pages serves the HTML directly.
