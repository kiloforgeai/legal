# sidequest-legal

Static GitHub Pages site that hosts SideQuest's legal pages. The iOS app
links directly into these URLs from the paywall, account view, and
onboarding consent copy.

## Pages

- `/privacy/` — Privacy Policy
- `/terms/` — Terms of Use
- `/community-guidelines/` — Community Guidelines

## Editing

Edit the `index.html` in the relevant subdirectory. Update the effective
date in the `<p class="effective">` line whenever a material change ships.
Push to `main` — GitHub Pages rebuilds in about a minute.

## Why a separate repo

The SideQuest iOS app repo is private. GitHub Pages requires a public
repo on the free plan, so the legal site lives here.
