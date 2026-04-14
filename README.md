# BLACK SWAN FLOCK — Site Deployment Guide

Complete instructions for deploying blackswanflock.com.
Last updated: April 2026.

---

## Prerequisites

- Hugo installed (v0.124.0 or later)
- Git installed
- GitHub account
- Netlify account (free tier is sufficient)
- Mailchimp account (free tier is sufficient)

Install Hugo:
```bash
# macOS
brew install hugo

# Windows (PowerShell as admin)
choco install hugo-extended

# Ubuntu/Debian
sudo apt install hugo

# Verify
hugo version
```

---

## Step 1 — Add Cover Images

Copy your cover JPEGs into `static/images/`:

```
static/images/
  cover-1.jpg     ← Book 1 The Signal front cover
  cover-2.jpg     ← Book 2 The Algorithm front cover
  cover-3.jpg     ← Book 3 The Sequence front cover
  cover-4.jpg     ← Book 4 The Grid front cover
  cover-5.jpg     ← Book 5 The Convergence front cover
  og-image.jpg    ← Any cover, used for Open Graph / social previews
```

The book cards on the homepage and series page display these images. If a cover file is missing, the SVG flock placeholder renders automatically — the site will not break.

---

## Step 2 — Configure Parameters

Open `hugo.toml` and update:

```toml
[params]
  mailchimp        = "https://yourdomain.us1.list-manage.com/subscribe/post?u=XXX&id=XXX"
  amazon_series    = "https://www.amazon.com/your-series-page"
  github_translation = "https://github.com/YOUR_USERNAME/bsf-bulgarian"
```

Open `layouts/partials/subscribe-form.html` and replace:
```
b_REPLACE_WITH_YOUR_MAILCHIMP_U_PARAM
```
with your actual Mailchimp hidden field `b_` value (found in your Mailchimp Audience → Signup forms → Embedded forms code).

---

## Step 3 — Update Placeholder Links

In `layouts/series/single.html`, replace all `href="#"` placeholders on the KINDLE and PAPERBACK buttons with your actual Amazon ASIN links:
```html
<a href="https://amazon.com/dp/YOUR_ASIN" class="btn btn--primary" target="_blank">KINDLE ↗</a>
```

In `content/the-science.md`, replace `YOUR_DOI_LINK_1` through `YOUR_DOI_LINK_4` with your actual IEEE DOI URLs.

In `content/about.md` and `content/the-science.md`, replace `YOUR_GOOGLE_SCHOLAR_URL` with your Google Scholar profile URL.

In `hugo.toml`, replace `YOUR_USERNAME` in the GitHub translation URL once the repository is created.

---

## Step 4 — Test Locally

```bash
cd blackswanflock
hugo server

# Open http://localhost:1313 in your browser
# Hugo hot-reloads on every file save
```

Expected: no Hugo errors in terminal, all five pages render, cover images display, mobile nav works on narrow viewport.

---

## Step 5 — Push to GitHub

```bash
cd blackswanflock
git init
git add .
git commit -m "Initial site build"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/blackswanflock-site.git
git push -u origin main
```

---

## Step 6 — Deploy on Netlify

1. Log into netlify.com
2. New site → Import from GitHub → select your repository
3. Build settings are read automatically from `netlify.toml` — no manual configuration needed
4. Click Deploy
5. Site is live at a Netlify subdomain (e.g. `something.netlify.app`) within ~60 seconds

---

## Step 7 — Connect Custom Domain

1. In Netlify: Site settings → Domain management → Add custom domain → `blackswanflock.com`
2. In Namecheap (or your registrar): set nameservers to Netlify's DNS:
   ```
   dns1.p01.nsone.net
   dns2.p01.nsone.net
   dns3.p01.nsone.net
   dns4.p01.nsone.net
   ```
3. Wait for DNS propagation (15 minutes to 48 hours)
4. Netlify provisions HTTPS automatically via Let's Encrypt

---

## Step 8 — Mailchimp Setup

1. Create a free Mailchimp account
2. Audience → Manage Audience → Signup forms → Embedded forms
3. Copy the `action` URL (looks like `https://yourdomain.us1.list-manage.com/subscribe/post?u=XXXXX&id=XXXXX`)
4. Copy the hidden field `b_` param name
5. Paste both into the config locations in Step 2
6. Optionally set up a welcome automation: Automations → Welcome new subscribers

---

## Step 9 — Bulgarian Translation GitHub Repository

1. Create a new public GitHub repository named `bsf-bulgarian`
2. Update `hugo.toml` param `github_translation` to point to it
3. Add the parallel bilingual Markdown file as `THE-SIGNAL-bilingual.md`
4. Add a `README.md` explaining the project, the CC BY-NC-SA license, and the contribution workflow
5. Add a `CONTRIBUTING.md` with the pull request process
6. Update `netlify.toml` redirect `/bg` → `/bulgarian` is already in place

---

## Future Updates

Any push to GitHub triggers an automatic Netlify redeploy (~30 seconds).

```bash
# Edit any file, then:
git add .
git commit -m "Update Amazon links"
git push
```

**Adding a blog post:**
```bash
hugo new posts/your-post-title.md
# Edit content/posts/your-post-title.md
# Set draft: false when ready to publish
```

---

## Pre-Launch Checklist

- [ ] Cover images in `static/images/`
- [ ] Mailchimp form action URL configured in `hugo.toml`
- [ ] Mailchimp `b_` hidden param updated in `layouts/partials/subscribe-form.html`
- [ ] Amazon ASIN links updated in `layouts/series/single.html`
- [ ] IEEE DOI links updated in `content/the-science.md`
- [ ] Google Scholar URL updated in `content/about.md` and `content/the-science.md`
- [ ] Contact email confirmed in `content/about.md`
- [ ] GitHub translation repository created and URL updated in `hugo.toml`
- [ ] `hugo server` tested locally — no errors, all pages render
- [ ] GitHub repository created and code pushed
- [ ] Netlify deployment successful — live on Netlify subdomain
- [ ] Custom domain connected and HTTPS confirmed active
- [ ] Mailchimp welcome email tested end-to-end

---

## File Structure Reference

```
blackswanflock/
├── hugo.toml                          ← Site config, menus, params
├── netlify.toml                       ← Netlify build config + redirects
├── README.md                          ← This file
├── content/
│   ├── _index.md                      ← Homepage meta
│   ├── about.md                       ← About page
│   ├── bulgarian.md                   ← Bulgarian translation page stub
│   ├── series.md                      ← Series page stub
│   ├── subscribe.md                   ← Subscribe page
│   ├── the-science.md                 ← The Science page
│   └── posts/
│       └── _index.md                  ← Blog index
├── layouts/
│   ├── index.html                     ← Homepage (hero + book grid + teaser)
│   ├── _default/
│   │   ├── baseof.html                ← Master template
│   │   ├── single.html                ← Default single page
│   │   └── list.html                  ← Blog list
│   ├── bulgarian/
│   │   └── single.html                ← Bulgarian translation page
│   ├── series/
│   │   └── single.html                ← Full series entries
│   ├── subscribe/
│   │   └── single.html                ← Subscribe with form
│   └── partials/
│       ├── header.html
│       ├── footer.html
│       └── subscribe-form.html        ← Mailchimp embed
└── static/
    ├── css/
    │   └── main.css
    ├── js/
    │   └── main.js
    └── images/
        └── (add cover images here)
```

---

*The network is doing something right now.*
*The record is still being assembled.*
