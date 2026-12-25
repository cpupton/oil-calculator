# Oil Calculator

Web app that tracks oil and filter stock, vehicles and oil change history. Each page is one self-contained HTML file (CSS, JS and base64 images inline). There is no build step or package manager.

## Files
- `index.html`: the live app.
- `redesign.html`: the current redesign. It has its own copy of all the logic, so a logic fix in `index.html` must be repeated here.
- `redesign2.html`, `redesign3.html`, `index_archive.html`: older versions. Leave alone unless asked.
- `.github/workflows/keepalive.yml`: scheduled job that keeps the backend awake. Leave alone unless asked.

Lines holding base64 images are huge. Search with `grep -n` and `cut -c1-300`, and read line ranges, not whole files.

## Starting new work
Before starting a new task, update `main` from GitHub (`git switch main && git pull --ff-only`), then create a new branch from it. If there are uncommitted changes or the update fails, stop and tell the user instead of discarding or overwriting anything.

## Publishing
This repository is public, and GitHub Pages publishes `main` as the live site. Pushing or merging to `main` is a production release, so do it only when the user asks. Never commit passwords, private keys or personal data.

## Data safety
Every page, including local copies and branches, connects to the live backend. Never test by signing in to the real app. Test with a fake backend and sample data.

Be especially careful with code that saves, loads or syncs data, because a mistake there can affect real user data. Test failed loads and failed saves before calling it done.
