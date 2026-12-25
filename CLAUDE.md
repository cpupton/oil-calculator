# Oil Calculator

Web app that tracks oil and filter stock, vehicles and oil change history. Each page is one HTML file with its CSS and JS inline. `index.html` loads its vehicle pictures from `images/vehicles/`; `index_backup.html` and `redesign3.html` have theirs embedded as base64. There is no build step or package manager.

## Files
- `index.html`: the live app (the former redesign).
- `index_backup.html`: the live app as it was before the redesign replaced it on 2026-12-25. Leave alone unless asked.
- `redesign.html`: only forwards old links and home-screen icons to the live app.
- `images/vehicles/`: the default vehicle pictures used by `index.html`, one PNG per body type (car, truck, hatch, suv, wagon). Keep the file names in step with the `IMG` list in `index.html`.
- `redesign2.html`, `redesign3.html`, `index_archive.html`: older versions. Leave alone unless asked.
- `.github/workflows/keepalive.yml`: scheduled job that keeps the backend awake. Leave alone unless asked.

In pages with embedded images, the lines holding them are huge. Search with `grep -n` and `cut -c1-300`, and read line ranges, not whole files.

## Starting new work
Before starting a new task, update `main` from GitHub (`git switch main && git pull --ff-only`), then create a new branch from it. If there are uncommitted changes or the update fails, stop and tell the user instead of discarding or overwriting anything.

## Publishing
This repository is public, and GitHub Pages publishes `main` as the live site. Pushing or merging to `main` is a production release, so do it only when the user asks. Never commit passwords, private keys or personal data.

## Data safety
Every page, including local copies and branches, connects to the live backend. Never test by signing in to the real app. Test with a fake backend and sample data.

Be especially careful with code that saves, loads or syncs data, because a mistake there can affect real user data. Test failed loads and failed saves before calling it done.
