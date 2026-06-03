# ReplyCheck Site

Public-facing website for the ReplyCheck iOS app — Privacy Policy, Terms of Use, Support. Designed to be hosted on GitHub Pages for free, with clean URLs for App Store Connect submission.

## Pages

- `index.html` — landing
- `privacy.html` — Privacy Policy (App Store required)
- `terms.html` — Terms of Use
- `support.html` — Support / FAQ (App Store required as Support URL)
- `style.css` — shared styling, supports light/dark mode

## Deploy to GitHub Pages (5 minutes, free)

1. Go to https://github.com/new and create a new public repo named `replycheck-site`. Leave it empty (no README, no .gitignore).
2. In a terminal:

   ```bash
   cd "/Users/taylan/Desktop/replycheck-site"
   git init
   git add .
   git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/replycheck-site.git
   git push -u origin main
   ```

3. On GitHub: open the repo → **Settings → Pages**.
4. Under **Build and deployment**:
   - **Source:** Deploy from a branch
   - **Branch:** `main` / `(root)` → Save
5. Wait ~1 minute. A green box at the top will show the live URL, e.g.:

   ```
   https://<your-username>.github.io/replycheck-site/
   ```

## URLs you'll paste into App Store Connect

| ASC field | URL |
|-----------|-----|
| Privacy Policy URL | `https://<your-username>.github.io/replycheck-site/privacy.html` |
| Support URL | `https://<your-username>.github.io/replycheck-site/support.html` |
| Marketing URL (optional) | `https://<your-username>.github.io/replycheck-site/` |

## Updating

After the site is live, any push to `main` republishes automatically (~30 seconds).

```bash
cd "/Users/taylan/Desktop/replycheck-site"
# edit any file
git add -A && git commit -m "Update support FAQ" && git push
```

## Customization to-dos before/after launch

- [ ] Replace `replycheckapp@gmail.com` everywhere with a dedicated support address (`support@replycheck.app`) once you own the domain.
- [ ] Replace the effective date (currently May 30, 2026) on any future material updates.
- [ ] Optional: buy `replycheck.app` and point a `CNAME` file at it to get clean URLs (e.g. `replycheck.app/privacy`).
