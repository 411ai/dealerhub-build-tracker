# DealerHub AI Build Tracker

Mobile-first progress tracker for the dealerhub.ai HighLevel pilot at Land Rover Norwood. It mirrors all 71 steps in 17 phases from the master build checklist, including the decisions locked on December 27, 2026.

## Using the tracker

Open the GitHub Pages site on your phone or computer. Tap a checkbox to mark a step done, choose a status, or open Notes to edit a note. Use the filters to find steps by owner, status, or Mike Action.

Every change saves immediately in that browser. The gear icon opens GitHub Sync, Export JSON, Import JSON, and Reset Local Changes.

## Optional GitHub Sync

1. Create a [fine-grained GitHub personal access token](https://github.com/settings/personal-access-tokens/new).
2. Limit access to only the `dealerhub-build-tracker` repository.
3. Under repository permissions, set **Contents** to **Read and write**. Choose an expiration date.
4. Open the gear icon in the tracker, paste the token, and tap **Save settings and sync to GitHub**.
5. Turn on **Auto-save changes to GitHub** if you want changes to sync automatically.

The token is stored only in the browser's local storage. Never commit a token to this repository. Remove the token from the same settings panel when finished.

Sync writes statuses and notes to `progress.json`. Other devices load that file when they open the tracker. GitHub Pages can take a few minutes to publish an update. A device with a saved token reads the latest file directly from GitHub.

This is a public repository. Do not put customer information, SSNs, income, financial records, or credentials in notes.

## Files

- `index.html`: complete web app, with no build step.
- `checklist.json`: the master checklist.
- `progress.json`: shared status and note changes.
- `.github/workflows/deploy-pages.yml`: deploys the site to GitHub Pages.
