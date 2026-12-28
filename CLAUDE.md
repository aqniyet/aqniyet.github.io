# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Personal portfolio site for Akniyet Tulakbayev, hosted on GitHub Pages at aqniyet.com. Static single-page site with no build tools, bundlers, or package manager.

## Development

No build step. Open `index.html` in a browser or use any static file server (e.g., `python -m http.server`). All assets are loaded from CDN or local files.

## Architecture

`index.html` is the whole home page: a personal page in the plain style of tech founders' sites, with its styles inline and no JavaScript. The previous home page is in git history before this one; `css/` and `js/` were its files and nothing loads them now.

- One 648px column, one typeface (Space Grotesk 400/500 from Google Fonts), everything at 16px.
- Colours are three custom properties with light and dark values: `--bg`, `--ink`, `--soft`.
- Order: first-person introduction with contacts, "How I build", "Before", "Education". Jobs and education share one row shape (`.dated`).
- Prints on one A4 page.

### Resume Pages
`resume.html`, `resume_en.html`, `resume_ru.html`, `resume_systems.html` are **self-contained** with inline styles. Keep them independent for print compatibility.
