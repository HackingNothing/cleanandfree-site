# site/ — privacy and support pages

Static pages for the App Store (and later Google Play) listing, task 114d:

| File | Page |
|---|---|
| `index.html` | Short app page, links to privacy and support (App Store "Marketing URL", optional) |
| `privacy.html` | Privacy policy ("Privacy Policy URL") |
| `support.html` | Contact and FAQ ("Support URL") |
| `style.css` | The only stylesheet (light / dark from the system setting) |
| `icon.png` | The app icon, 180 px (a copy of `ios/Runner/Assets.xcassets/AppIcon.appiconset/Icon-App-60x60@3x.png`) |

Rules:
- Plain HTML and CSS only. **No JavaScript, no external scripts, fonts, CDNs, analytics or cookies.** Links are relative, `mailto:` or (once it exists) the App Store page.
- This folder is the source of truth. The public repo is only a published copy.
- **`privacy.html` has the same content as `store/privacy-policy.md`: change both together** (same "Last updated" date).
- Check before publishing (from the app repo root): the grep for script tags and web addresses in REQUIREMENTS section 8 / task 114d must find no script tag in any file, and no web address except the site's own three below (in this README).

Public addresses (GitHub Pages of the public repo `HackingNothing/cleanandfree-site`):
- https://hackingnothing.github.io/cleanandfree-site/ (index)
- https://hackingnothing.github.io/cleanandfree-site/privacy.html
- https://hackingnothing.github.io/cleanandfree-site/support.html

## Publish (the developer, by hand; Claude never runs these)

The site lives in its own public repo so the app repo stays private. Don't create a nested repo or add a remote inside the app repo: work in a copy outside it.

```bash
# 1. A fresh copy outside the app repo
rm -rf ~/cleanandfree-site
mkdir ~/cleanandfree-site
cp -R ~/Desktop/clean_free_up_kit/site/. ~/cleanandfree-site/
cd ~/cleanandfree-site
rm README.md   # optional: the publishing notes aren't needed on the public site

# 2. Its own git repo, first commit
git init -b main
git add -A
git commit -m "Privacy and support pages"

# 3. Create the public repo and push (needs `gh auth login` once)
gh repo create HackingNothing/cleanandfree-site --public --source . --push

# 4. Turn on GitHub Pages from main, root folder
gh api -X POST repos/HackingNothing/cleanandfree-site/pages \
  -f "source[branch]=main" -f "source[path]=/"
```

5. Wait a few minutes (the first Pages build can take up to ~10 minutes), then open on the phone, in light and dark mode:
   - https://hackingnothing.github.io/cleanandfree-site/privacy.html
   - https://hackingnothing.github.io/cleanandfree-site/support.html

   `gh api repos/HackingNothing/cleanandfree-site/pages` shows the Pages status (`"status": "built"`).

## Update later

Change the files here first (and `store/privacy-policy.md` for privacy changes), commit them in the app repo, then:

```bash
cd ~/cleanandfree-site
cp -R ~/Desktop/clean_free_up_kit/site/. .
rm -f README.md
git add -A
git commit -m "Update pages"
git push
```

Pages republishes on every push to `main` within a few minutes. The URLs stay the same, so App Store Connect needs no change.
