# What is missing, and why

This file tells which parts of `crashbandicoot.com` (2002 to 2004) and of the two Crash pages on `universalinteractive.com` this site does not have. `known_missing.txt` lists each missing link that the link check accepts. All gaps below have the same cause, unless the text tells a different cause: the Internet Archive has no capture of the file from the official dates.

## Flash movies of the home page

The home page (`/`, `home.html`, `home.jsp`) is a Flash movie, `home.swf`. We have `home.swf` and it plays with Ruffle. The menu and the sign-up button show.

`home.swf` loads more Flash movies into its panels. The Internet Archive has no capture of these movies. Thus, the panels of the home page stay empty. When you select an item of the menu, the panel shows "0 of 0k" and then stays black:

- `home1.swf`, `home2.swf`, `home3.swf`
- `feature1.swf`, `feature2.swf`, `feature3.swf`, `museum1.swf`, `museum2.swf`, `museum3.swf`, `download1.swf`, `download2.swf`, `download3.swf`, `ecard1.swf`, `ecard2.swf`, `ecard3.swf` (the menu items)
- `wrath2.swf`, `wrath_ps2_features.swf`, `wrath_ps2_strategy.swf`, `wrath_ps2_bts.swf`, `wrath_ps2_press.swf`, `wrath_x_features.swf`, `wrath_x_bts.swf`, `wrath_x_press.swf`
- `huge2.swf`, `huge_features.swf`, `huge_bts.swf`, `huge_press.swf`
- `ntranc2.swf`, `ntranc_features.swf`, `ntranc_bts.swf`, `ntranc_press.swf`
- `nitro2.swf` (only the 2003 home page uses it)

We looked for each name in the full capture index of the domain. The only captures are from 2011 and 2024. They are redirects or pages of the later owner, not Flash movies.

On the old site, these movies opened the gallery windows. To open the recovered galleries and other pages, use the contents page (`/contents/`). The archive notice at the top of each page links to it.

## Gallery pages

The galleries open in small windows. The Internet Archive has most gallery pages, but not all of their pictures.

- **Behind the scenes (`/gallery/bts/`):** the pictures `01.jpg`, `04.jpg`, `05.jpg`, `07.jpg`, `08.jpg` and `10.jpg`, the page `09.html`, the frame parts `images/index_04.gif`, `images/index_11.gif` and `images/spacer.gif`, and the script `javascripts/imagerollover.js`.
- **Museum (`/gallery/museum/`):** the pictures `crash_1b.jpg`, `crash_2c.jpg`, `crash_2d.jpg`, `crash_team_a.jpg` and `crash_team_c.jpg`, and the frame part `images/index_12.gif`.
- **PS2 screenshots (`/gallery/ps2_screenshots/`):** the pictures `10.jpg`, `12.jpg`, `17.jpg` and `18.jpg`, and 12 frame parts in `images/`.
- **Screenshots (`/gallery/screenshots/`):** the pictures `01.jpg` and `08.jpg`, the pages `02.html` and `05.html`, and 4 frame parts in `images/`.
- **N-Tranced screenshots (`/gallery/ntranc_screenshots/`):** all pictures (`19.jpg` to `27.jpg`), the page `21.html` and all frame parts in `images/`.
- **PS2 clips (`/gallery/ps2_clips/`):** the video `mech_03.mov`.

## Other pages of crashbandicoot.com

- **Screen grabs (`/screengrabs/`, 2002):** all pictures and frame parts in `images/`. The Internet Archive saved them as "404 Not Found".
- **Newsletter (`newsletter.html`, `thankyou.html`):** the pictures `images/newsheader.gif`, `images/esrb.gif` and `images/spacer.gif`, and the style sheet `css/newsletter.css`.
- **Flash page (`installFlash.html`):** the picture `images/spacer.gif`.
- **`home.php?playNitro=1` (May 2003):** this page is at `home.php__playNitro-1.html`. Its movie address `home.swf?playNitro=1` gets the normal `home.swf`. The May 2003 capture of that movie is in the raw store, but not on the site.

## Pages from universalinteractive.com

The site has these Crash pages of the publisher site, in the folder `/universalinteractive/`:

- `cheats_crash1.phtml`, `cheats_crash2.phtml`, `cheats_crash3.phtml`: the *Wrath of Cortex* moves and tips, in three pages.
- `news_article.phtml?news=crash_xbox`: the release article of *The Wrath of Cortex* for Xbox (January 2002).
- `games_article.phtml?news=crash_release`: the release article of *Crash Bandicoot: The Huge Adventure* for Game Boy Advance (August 2001). The first survey listed it as a *Wrath of Cortex* article. It is a different Crash game, but we keep it.

These parts of the pages are missing:

- **The other pages of the publisher site** (`about.phtml`, `games.phtml`, `support.phtml`, `shop.phtml`, `jobs.phtml`, `links.phtml`, `index_body.phtml`, `news.phtml`): they are not Crash pages and are not in the scope of this site.
- **The pictures `images/back_to_games.gif`, `images/games_text_top.gif` and `images/esrb_privacy.gif`**.

Three files have no capture on `www.universalinteractive.com`. We took them from `dev.universalinteractive.com`, the second server of the same publisher site, with captures from the same time:

- `images/crash_hints_1.gif` (the first cheats page), captured 2002-01-12 to 2003-02-04
- `images/about_box_left.gif`, captured 2002 to 2003
- `flash_elements/gamenav.swf`, captured 2003-05-30

## Content that is not in this site

- **The parked and spam pages** of the domain from 2001 and from after the official site closed.
- **The hub page from 2004-09-24.** On that day the home page became a page that only linked to the sites of other Crash games. The official dates of this site stop on 2004-09-23.
- **The subdomains** `nitrokart.crashbandicoot.com`, `twinsanity.crashbandicoot.com`, `purple.crashbandicoot.com` and the later Crash sites. They are about other games.
- **The 2005 and 2006 sites on this host** (*Crash Tag Team Racing*, the language sites in `/us/`, `/uk/`, `/fr/`, `/es/`). They are about other games.

## Downloads that failed

18 downloads failed. Each one is a file from 2004 to 2006 that is outside the official dates: 14 pictures of the later pages on this host and 4 `robots.txt` files. For the pictures, the Internet Archive sent bytes that do not agree with its own index. The raw store keeps each response that we received.
