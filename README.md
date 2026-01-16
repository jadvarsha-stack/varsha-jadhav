
# Varsha Jadhav — Free, Easily‑Modified Website (GitHub Pages)

This is a **zero‑cost website** you can update by editing simple **Markdown (.md)** files.

## 🚀 One‑time Setup (5–10 minutes)
1. Create a GitHub account (if you don’t have one).
2. Create a new repository named `varsha-jadhav` and upload these files.
3. Go to **Settings → Pages → Build and deployment**:
   - Source: **GitHub Actions** or **Deploy from a branch**
   - Branch: `main` (root)
4. Wait 1–2 minutes, your site will be live at: `https://<your-username>.github.io/varsha-jadhav/`

## ✏️ How to Edit Content
- **Home page:** `index.md`
- **Projects page:** `projects.md`
- Top navigation links are controlled via `_config.yml` → `header_pages`.

## 🎨 Customize
- Change theme by editing `_config.yml`: `theme: minima` → other supported themes.
- Add a logo or avatar by creating an `assets` folder and referencing it in your markdown.
- To add new pages, create a new `your-page.md` with `layout: default` at the top.

## 🧰 Local Preview (optional)
If you want to preview locally, install Ruby/Jekyll and run `bundle exec jekyll serve`. Not required—GitHub Pages builds for you.

## 🔒 Privacy
Avoid committing private info. Use the email field in `_config.yml` if you want a visible contact.
