# TASK.md — Region 19 Baseball Page: "Jump to" Redesign

> Completed before implementation (2026-11-17). The peer feedback section at the bottom is filled in after the peer test.
> Based on my AI 101 discussion post (submitted 2026-11-10).

## Audience
Any player, coach, or fan viewing the NJCAA Region 19 baseball website to check stats and schedules.

My connection: before enrolling at Alvernia I attended County College of Morris, a Region 19 school, and was on the site often to view scores and stats.

## Task
The visitor wants to check stats (for example, the strikeout leaders), standings, and upcoming events quickly, without scrolling or hunting through the menus.

Example visitor I tested with: a first-time visitor (a family member who had never used the Region 19 site) trying to find a stat leader, such as the strikeout leader, on the page.

## Goal
Make the page clearer and more efficient to access: a visitor reaches Standings, Stats, and Events in one click instead of scrolling down the page.

## Observed problem
Source page: https://www.region19.org/sports/bsb/index (screenshots taken 2026-11-09)

From my post:
- The main screen has scattered bars across the top and a somewhat cut off image/slideshow at times.
- Some font coloring is barely visible: light blue text on a gray background.
- Stats and standings are normally down the page, so a visitor has to scroll to reach them.

Also seen in my screenshots:
- The fixed bottom bar covers the last rows of the stats and standings tables.
- Standings show two unlabeled numbers per column (record and percentage).

## Two ideas (I am building both)
1. **Jump strip (main):** a "jump to" option near the top that links to Standings, Stats, and Events individually. It saves the viewer time and makes it easier to access the page and find what they are looking for.
2. **Standings cleanup (second):** clean up the standings area with better font and background color and a better overall look and layout.

The jump strip comes first because it helps every visitor on every visit; the standings cleanup is a focused styling change.

## Scope
- Will: a working "jump to" strip near the top with valid links to Standings, Stats, and Events, plus a cleaner standings area (readable font and background colors, labeled columns, better layout). Keep the essential existing content (standings, stat leaders, events, rosters, statistics links).
- Keep the scope small: the jump strip is built and tested first; the standings cleanup is a styling change, not a rebuild.
- Will not: change the real Region 19 site, or invent scores, stats, or standings.
- Prototype only. I do not have real access to the site, so this is a prototype.

## Three acceptance criteria
1. **Time and effort to reach the strikeout leaders.**
   - Baseline (original page, 2026-11-17): **10.23 seconds and 8 scrolls**, timed by me on a computer with a phone stopwatch. Caveat: I have used this site before and already knew where the leaders are, so a first-time visitor would likely take longer.
   - Target on my version: **under 5 seconds and far fewer actions than 8 scrolls.** My version takes 2 clicks: "Stat Leaders" in the Jump to strip, then the "Strikeouts" button. (Changed from "1 click" on 2026-11-18 after the build showed the strikeout card needs a second click.)
   - A first-time peer is timed on the original page and on my version, same device, and their two times are compared.
2. The Standings link in the strip takes the visitor to the standings in one click.
3. The Events link lands on the events and the visitor can tell they arrived (visible heading).

Optional extra criterion (standings cleanup): a first-time visitor can say which team has the best record and what the two numbers in a column mean, without help.

## Other required checks (log in TEST_LOG.md)
- Phone layout (about 375px wide)
- Keyboard use (Tab to each jump link, Enter works, visible focus)
- One failure/empty state (for example: a section has no data or a link target is missing, and the page says so instead of breaking)

## Limitation (from my post)
I have to create a prototype since I do not have real access to the site, so it will not use live data and I will not invent numbers. Any stats shown will be labeled as sample or copied from what the page showed on the date I captured it.

## Peer feedback and revisions
Peer test (2026-11-24): a first-time visitor took 35 seconds on the original page (with a hint from me) and 12.64 seconds on my version. She did not notice the Jump to links at first. Revision: added a "Popular stats" row with direct buttons for Strikeouts, Home Runs, Batting Average, and ERA. Retest: she found the home run leader in about 2 seconds using the new buttons (details and caveats in TEST_LOG.md).
-
