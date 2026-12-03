# Chanakaloi Island Resort

Single-page site for Chanakaloi Island Resort, Hatimuria, Mayong, Morigaon, Assam - 782411.
Plain HTML, CSS and JS. No build step, no backend, no database.

## Files

- `index.html`: the whole app (logo, menu, estimator, admin panel)
- `site-data.json`: default menu, prices and text. Export a new one from Admin and commit it to publish edits for everyone.

## Push to GitHub

```bash
cd chanakaloi-resort
git init
git add .
git commit -m "Chanakaloi Island Resort site"
git branch -M main
git remote add origin https://github.com/<your-user>/chanakaloi-resort.git
git push -u origin main
```

## Deploy on Render (free Static Site)

1. In Render, choose **New > Static Site** and connect the repo.
2. Build Command: leave empty (or `echo ok`).
3. Publish Directory: `.`
4. Create the site. Every push to `main` redeploys.

No rewrite rules are needed because this is one page with `#` anchors.

## Admin panel

- Open with the **Admin** link in the footer, or `Ctrl + Shift + E` (`Cmd + Shift + E` on Mac).
- Default passcode: `chanakaloi2026`. Change it in Admin > Settings.
- The passcode is a convenience lock only. On a static site it is readable in the page code. Do not treat it as real security.
- Edit info, menu items (name, price, quantity, availability), experience cards, FAQ and photos. Menu and estimator update instantly.
- Photos are resized to 1200px wide and saved as WebP/JPEG (quality 0.8) in your browser's `localStorage`. Storage use is shown in Settings.

### Publishing edits for everyone

Edits live in the editor's browser until you publish them:

1. Admin > Settings > **Download site-data.json**.
2. Replace `site-data.json` in the repo, commit and push.
3. Visitors without local edits load that file on start.

Keep photo counts modest, since photos are embedded in the JSON. For many photos, host them as files in an `images/` folder and set paths by hand.

To see committed data in your own browser, use **Reset to default** first, because local edits take priority.
