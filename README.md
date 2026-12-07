# CrashBandicootWebsite

This repo has an unofficial fan recreation of `crashbandicoot.com`, the official Crash Bandicoot website of Universal Interactive. The recreation shows the site as it was from 2002 to 2004, in the time of *Crash Bandicoot: The Wrath of Cortex*. We rebuilt the site from captures in the Internet Archive Wayback Machine.

- **Site:** <https://crashbandicoot.pilzbros.com>
- **Original host:** `crashbandicoot.com`, from March 2002 to September 2004
- **Second host:** the Crash pages of `universalinteractive.com` (the *Wrath of Cortex* cheats and two release articles), in the folder `/universalinteractive/`

Universal Interactive and Activision do not host or endorse this site. *Crash Bandicoot* and the original site content are © Universal Interactive, Inc.

## Contents

```
.commit-identity            the allowed commit author
kit/                        pinned copy of WaybackSiteKit (do not edit)
social-preview.png          the 1280x640 repo picture, from the art of the site
sites/
  crashbandicoot/
    site.toml               settings of the site
    static/                 recovered files and query pages, at their original paths
    captures/               each distinct capture of each text page, unchanged
    versions.json           the version list of each page
    manifest.json           original address, capture time and SHA-256 of each file in static/
    cdx/                    saved capture index (CDX) of the site
    known_missing.txt       links that the link check accepts as known gaps
    MISSING.md              content that we could not recover, and why
```

## What the site shows

- Each page shows its latest real capture from the official dates (2002-01-01 to 2004-09-23).
- The home page is the original Flash page. The Ruffle player plays the original `.swf` files in the browser. The Internet Archive does not have the Flash movies that the menu opens. Thus, the contents page (`/contents/`) has a link to each recovered page. The archive notice links to it.
- Each text page has a PAGE HISTORY bar below the archive notice. The bar gives each distinct older capture of the page.
- The domain showed parked and spam pages in 2001 and after the official site closed. These captures are not pages or versions of this site.
- On 24 September 2004, the home page became a hub that only linked to the sites of other Crash games. The official dates of this site stop before that day.

## Build

You must have Python 3.11 or later and Hugo 0.131.0 or later. Do this command from the repo root:

```bash
bash kit/build.sh crashbandicoot
```

The output goes into `sites/crashbandicoot/public`. The build adds the archive notice, the PAGE HISTORY bar, the SEO tags and the sitemap. Then it does the link check, the SEO check, the file count check and the issue-reference check. When a check fails, the build stops.

> **WARNING:** Do not deploy the output of Hugo alone. That output does not have the archive notice or the PAGE HISTORY bar.

## Cloudflare Pages

| Setting | Value |
| --- | --- |
| Project name | `crashbandicoot` |
| Build command | `bash kit/build.sh crashbandicoot` |
| Build output directory | `sites/crashbandicoot/public` |
| Environment variables | `HUGO_VERSION=0.131.0`, `PYTHON_VERSION=3.11` |
| Build watch paths | `sites/crashbandicoot/*`, `kit/*` |
| Custom domain | `crashbandicoot.pilzbros.com` |

## Update the recovered data

The raw Internet Archive data is not in this repo. To get it again, use the kit tools:

1. Set `WSK_RAW_STORE` to the raw store folder.
2. Get the capture index: `bash kit/wsk.sh cdx crashbandicoot`.
3. Download the captures: `bash kit/wsk.sh download crashbandicoot --to 2006 --mime any --status 200,301,302,404`.
4. Make the page versions: `bash kit/wsk.sh make_versions crashbandicoot`.
5. Put the files and query pages into `static/`: `bash kit/wsk.sh place crashbandicoot`.
6. Build the site and examine the result.

## Repo picture

GitHub has no API for the repo picture. To set it, upload `social-preview.png` one time in the repo settings (**Settings > General > Social preview**). The same art is the share image of the site (`static/share.png`).

## Commits

Each commit must have the author and the committer in `.commit-identity`. The kit hook checks this. Install the hook one time in each clone:

```bash
bash kit/install_hooks.sh
```

## Kit

The `kit/` folder is a pinned copy of WaybackSiteKit. Do not change it here. Change the kit repo, make a new version, and then do `bash kit/sync_kit.sh <version>`.
