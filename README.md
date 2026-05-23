# Stray — Legal pages

Privacy Policy and Terms & Conditions for the **Stray** Android app, as a tiny
static site for GitHub Pages. Content mirrors the Privacy and Terms screens
inside the app.

```
index.html     Landing page linking to both documents
privacy.html   Privacy Policy   (this is the URL Google Play needs)
terms.html     Terms and Conditions
style.css      Shared styling
icon.png       Stray app icon (favicon + header)
```

## Publish it on GitHub Pages

This is a **standalone repo** — it is intentionally separate from the Stray
app codebase so the app source can stay private.

1. **Move this folder out of the app project** so it isn't nested inside the
   Stray repo, e.g. to `~/Documents/Claude/Projects/stray-legal`.

2. **Create a new public repo on GitHub** named `stray-legal`
   (Public is required for free GitHub Pages).

3. **Push this folder to it:**

   ```bash
   cd stray-legal
   git init
   git add .
   git commit -m "Stray privacy policy and terms"
   git branch -M main
   git remote add origin https://github.com/<your-username>/stray-legal.git
   git push -u origin main
   ```

4. **Turn on GitHub Pages:** in the repo, go to **Settings → Pages**. Under
   "Build and deployment", set **Source** to *Deploy from a branch*, pick
   branch **`main`** and folder **`/ (root)`**, then **Save**.

5. Wait a minute or two. Your pages will be live at:

   ```
   https://<your-username>.github.io/stray-legal/
   https://<your-username>.github.io/stray-legal/privacy.html
   https://<your-username>.github.io/stray-legal/terms.html
   ```

## The URL you need for Google Play

Paste the **privacy.html** URL into Play Console →
Policy → App content → Privacy policy:

```
https://<your-username>.github.io/stray-legal/privacy.html
```

## Keeping it in sync

If you change the Privacy or Terms wording inside the app (`public/index.html`
in the Stray project), update the matching text here too, bump the
"Last updated" date in `privacy.html` / `terms.html`, and push again.
