# softshell-studios.github.io

Public website for Softshell Studios: app pages and privacy policies, served by GitHub Pages.

| URL | File |
|---|---|
| `/` | `index.html` |
| `/remora/` | `remora/index.html` |
| `/remora/privacy/` | `remora/privacy/index.html` (Play Console privacy URL for Remora) |
| `/remora/terms/` | `remora/terms/index.html` (Play Console terms URL for Remora) |
| `/remora/compatibility/` | `remora/compatibility/index.html` (model × feature list; linked from the Play description) |
| `/remora-check/` | `remora-check/index.html` (says the check is now part of Remora; kept so old links work) |
| `/remora-check/privacy/` | `remora-check/privacy/index.html` (Play Console privacy URL for Remora Check) |

Plain HTML plus one stylesheet (`assets/site.css`). No build step, and no third-party scripts or fonts.
`.nojekyll` tells Pages to serve the files as they are.

## Publishing

1. Push to `main` in the `Softshell-Studios/softshell-studios.github.io` repo (live at https://softshell-studios.github.io/).
2. Repo **Settings → Pages**: source = deploy from branch, `main`, folder `/ (root)`.
3. Custom domain, once bought: enter it under **Settings → Pages → Custom domain**. That creates the `CNAME`
   file. Then tick **Enforce HTTPS**.

Commits here use the studio identity, set locally in this repo. A fresh clone on another computer
doesn't carry it, so set it again there before the first commit:

```
git config user.name "Softshell Studios"
git config user.email softshellstudios@proton.me
```

## Updating a privacy policy

Change the page and bump its "Effective" date. If what an app collects changes, update its Play Console
Data safety form to match.
