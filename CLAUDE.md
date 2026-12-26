# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

French general knowledge documentation site built with Antora. Content is written in AsciiDoc and organized into knowledge "circles" (cercle1-4).

## Build Commands

```bash
# Generate main documentation site (from content/ directory)
cd content && antora antora-playbook.yml

# Generate docs site (from docs/ directory)
cd docs && antora antora-playbook.yml
```

Output: `content/build/culture-generale/<branch>/index.html`. `content/antora.yml` sets
`version: true`, so the version folder is the git branch being built: `main/` from `main`,
`antora/` in the GitHub Pages workflow.

## Repository Structure

- `content/` - Main knowledge content site
  - `modules/ROOT/` - Landing pages
  - `modules/cercle1-4/` - Content organized by knowledge circle
    - `pages/` - AsciiDoc files
    - `nav.adoc` - Module navigation
- `docs/` - Repository documentation (separate Antora site)

## CI/CD

- Push to `antora`: `.github/workflows/publish.yml` deploys to GitHub Pages, and
  `.github/workflows/check_broken_links.yml` checks AsciiDoc links (non-blocking).
- Push to `main` that touches `docs/` or `content/`: `.gitea/workflows/docs.yml` builds and
  deploys both sites.
