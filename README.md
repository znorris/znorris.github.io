# znorris.github.io

The user site for `znorris`, served at [znorris.github.io](https://znorris.github.io/).

Static files, no build step. GitHub Pages serves the repository root on the
default branch.

## Why this repository exists

`robots.txt` is read by crawlers only at a domain root. Project repositories
publish under a path, so a `robots.txt` in `znorris/calculators` would be served
at `/calculators/robots.txt` and ignored. This repository owns the file, which
means it governs crawling for every project page on the domain.

## Contents

| File | Purpose |
| --- | --- |
| `index.html` | Landing page linking to projects |
| `robots.txt` | Crawl rules for the whole domain, and pointers to both sitemaps |
| `sitemap.xml` | This landing page only |

Each project keeps its own sitemap next to the code that generates it. The
calculators publish one at `/calculators/sitemap.xml`, which `robots.txt` lists
alongside this one.

## Adding a project

1. Add a card to `index.html`.
2. If the project has its own sitemap, add a `Sitemap:` line to `robots.txt`.
3. If it exposes URLs that carry user data in a query string, add a `Disallow`
   for that pattern.

## Setup

GitHub Pages needs enabling once, under Settings, Pages, deploying from the
default branch root. Submit both sitemaps in Google Search Console, which does
not depend on `robots.txt` and is the faster path to being crawled.
