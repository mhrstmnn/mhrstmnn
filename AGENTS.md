# AGENTS.md

This is the GitHub profile repository for `mhrstmnn`. GitHub renders `README.md` at the top of https://github.com/mhrstmnn, so every push to `main` is live immediately. There is no build, lint or test step.

## Files

- `README.md` is the profile itself: a short intro (Software Developer at GAMS), a plain-text tech list and links to the personal links page (`links.hrstmnn.de`) and `GitHub_Statistics.md`.
- `GitHub_Statistics.md` holds the stat cards. They are SVGs served by third-party services: GitHub Profile Summary Cards, GitHub Readme Stats and GitHub Readme Streak Stats. Each card sits in a `<picture>` element with a `prefers-color-scheme: dark` source, so it matches GitHub's light and dark themes. Keep that pattern when adding a card. Check that a new card URL or theme name returns an SVG and not an error card before committing (`curl` the URL).

## Content rules

- Keep the profile calm: plain text, no colored badges or logo rows, and no stat cards on the profile itself. They stay on `GitHub_Statistics.md`.
- Link only to public repositories. Several of the owner's repos are private, so check with `gh repo list mhrstmnn --json name,visibility` before naming or linking a repo, and leave private repos out entirely. HTML comments don't hide them, since the raw file is public.
- Describe the GAMS job only in general terms (the GAMS optimization modeling platform, C++, Python and TypeScript), without internal components.
- Commit messages are imperative sentences in sentence case, such as "Remove featured projects section".
