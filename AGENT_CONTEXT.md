# Agent context: profile README

Shared context for AI coding agents. Last checked against the repo: 2026-12-26.

## What it is

The special `askakhil/askakhil` repo. GitHub shows its `README.md` on the public profile page, so every change on `main` is public at once.

## Current state

- `README.md` has a header, About, Featured work, Private projects, Stack and Activity.
- `.github/workflows/snake.yml` draws the contribution snake every 12 hours, on pushes to `main` and on demand, and publishes it to the `output` branch. The README loads the SVGs from there.
- There is no build, no tests and no package manifest.

## How to check a change

1. Preview the Markdown on the branch's page on GitHub, in light and dark themes. Local previews miss some of GitHub's HTML filtering.
2. Open every link and image you touched.
3. Stats, streak, typing text and banner images come from third-party services and can be slow or down. A missing image there is not always a mistake in the README.

## Rules

- The page is public. Do not add employer, client or colleague names, email addresses, or details of private work.
- Private projects get a short description and no link.
- Keep claims factual: a project's status here must match its own repo.
- Do not edit the `output` branch by hand; the workflow overwrites it.
- Keep alt text on every image and badge.

## Next steps

- The Faraday and Tesla SoC Planner sites on Vercel return 404 (2026-12-26), so their rows link to the repos. Switch back when they are deployed again.
- The project cards, stats and activity graph were removed on 2026-12-26 because their services returned errors. The streak and snake pictures still work.
- Update project rows when a repo changes status or becomes public.
