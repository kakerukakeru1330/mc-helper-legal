# Legal site (GitHub Pages)

Static pages for the Discord app's required **Privacy Policy URL** and **Terms of Service URL**.
These are SAFE to make public (no secrets). Do **not** put the helper-service code or `.env` here.

Files: `index.html`, `privacy.html`, `terms.html` (self-contained, no build step).

## Publish with GitHub Pages

```bash
# 1. Make a NEW public repo on github.com — e.g. "mc-helper-legal"

# 2. Copy ONLY these three files into it and push:
#    (run from this legal-site/ folder)
git init
git add index.html privacy.html terms.html README.md
git commit -m "Add privacy policy and terms"
git branch -M main
git remote add origin https://github.com/<YOUR_USER>/mc-helper-legal.git
git push -u origin main

# 3. On GitHub: Settings -> Pages -> Build and deployment
#    Source: "Deploy from a branch"  |  Branch: main / (root)  -> Save
#    Wait ~1 minute.
```

## URLs to paste into the Discord Developer Portal

(General Information → Privacy Policy URL / Terms of Service URL)

```
https://<YOUR_USER>.github.io/mc-helper-legal/privacy.html
https://<YOUR_USER>.github.io/mc-helper-legal/terms.html
```

Editing later: change the `.html` files (or re-edit ../PRIVACY.md / ../TERMS.md and mirror the change),
commit, push — Pages redeploys automatically. The contact address shown is **1330kakeru@gmail.com**.
