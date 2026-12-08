# TEST_LOG.md

Mark every check as **PASSED**, **FAILED**, or **UNTESTED**. Do not mark anything passed that you did not actually run.

## Baseline (original page)
- 2026-11-17, computer: 10.23 seconds and 8 scrolls to reach the strikeout leaders (phone stopwatch). I had used the site before, so a first-time visitor would likely be slower.

## Acceptance criteria (my own manual tests, 2026-11-18)
| # | Criterion | Result | Notes / evidence |
|---|-----------|--------|------------------|
| 1 | Reach strikeout leaders: under 5 seconds on my version, far fewer actions than 8 scrolls | PASSED | 3.22 seconds (one run, phone stopwatch, on a computer) vs. 10.23 seconds baseline, about 69% faster. Route: Stat Leaders, then Strikeouts (2 clicks) vs. 8 scrolls. Caveat: I know the site, so this is an experienced-user result; the peer test is still needed. |
| 2 | Standings link takes visitor to standings in one click | PASSED | One click landed on the top of the standings, about 1.21 seconds, heading visible. |
| 3 | Events link lands on the events with a visible heading | PASSED | Scoreboard & Events is the first section, so the page barely moves and the section stays centered. Watch in the peer test whether visitors notice they arrived. |
| 4 | (Optional) First-time visitor reads the standings columns without help | UNTESTED | Needs a peer |

## Required checks (my own manual tests, 2026-11-18)
| Check | Result | Notes |
|-------|--------|-------|
| Phone layout | PASSED | Tried the published link on my own phone: all four jump buttons work and each one takes me to the right section. (I did not measure the screen width.) |
| Keyboard use (Tab, Enter, visible focus) | PASSED | Tabbed to Standings, which showed an orange highlight; pressing Enter moved to the Standings area, which also lit up orange to show where I landed. |
| Failure / empty state | PASSED | I added #missing to the end of the address (index.html#missing) and pressed Enter; a message appeared saying the section could not be found, instead of the page doing nothing. |

## Automated checks run by the AI agent (2026-11-18, headless Chrome on the built prototype)
These are the agent's results, not my own testing. They do not replace the manual tests above.
| Check | Result |
|-------|--------|
| All 14 in-page anchors have a matching target | PASSED |
| Clicking "Stat Leaders" scrolls to its heading, desktop and 375px phone, and moves keyboard focus to it | PASSED |
| Clicking "Standings" brings the Standings heading into view, desktop and phone | PASSED |
| No sideways page scrolling at desktop width or 375px phone width | PASSED |
| Tab order: Skip link, brand link, then Scoreboard, Standings, Stat Leaders, News; Enter on Standings moves focus to the Standings heading | PASSED |
| Missing target (News section removed on purpose): a visible message appears instead of failing silently | PASSED |
| Strikeouts card fully visible after ONE click on "Stat Leaders" | FAILED: it needs a second click on the "Strikeouts" button (2 clicks total), so TASK.md was changed to 2 clicks |
| Strikeouts card visible after clicking the "Strikeouts" button | PASSED |
| After the revision: "Strikeouts" in Popular stats lands with the whole strikeout card visible and focus on its heading, desktop and 375px phone (on the phone the scroll takes about 2 seconds to settle) | PASSED |
| After the revision: no sideways page scrolling, and Tab order now reaches the Popular stats buttons after the Jump to buttons | PASSED |
| Team and player links, box scores, and other links to region19.org actually load | UNTESTED (they are copied from the saved page; the agent has no network access to check them) |

## Published site checks (to run myself after publishing on GitHub Pages)
| Check | Result | Notes |
|-------|--------|-------|
| The live GitHub Pages link opens on my computer and looks like the redesign | UNTESTED | |
| The live link opens on my phone, and the Jump to and Popular stats buttons work | UNTESTED | |
| The repository holds only my own files (no saved copy of the original site) | UNTESTED | |

## Essential features preserved (side-by-side review against the original, to do myself)
| Original feature | In my version? | Notes |
|------------------|----------------|-------|
| Scoreboard / events | UNTESTED | |
| Standings (Div-II and Div-III) | UNTESTED | |
| Stat leaders (all 8 categories, with Complete Leaders links) | UNTESTED | |
| News stories | UNTESTED | |
| Top menus (Sports, About, Forms, Women In Sports, Hall of Fame / Awards) | UNTESTED | Moved into "More from Region 19" |
| Statistics, Member Institutions, Portal, Admin links | UNTESTED | Moved to the footer |
| Slideshow images, team logos, social feeds, Rosters link | NOT INCLUDED | Left out on purpose; listed under Known gaps |

## Known gaps in the prototype
- Slideshow images, team logos, and the Twitter feeds from the original page are not included.
- The "Rosters" menu item has no destination in my saved copy, so it is not included.
- Data is a snapshot from the saved page (2025-26 season); it will not update.

## Peer test (2026-11-24)
- Who: a family member who had never used the Region 19 site (first-time visitor).
- Task given: find the strikeout leader.
- Time on the original page: 35 seconds. She first clicked into the top bar menu (the Home link next to Sportsmanship Chart), so I directed her toward the bottom of the page. Caveat: my hint is included in that time, so the real unaided time on the original would likely be longer.
- Time on my version: 12.64 seconds, about 64% faster than her 35 seconds. Caveat: it was the same task a second time, so some of the speedup may be from already knowing what she was looking for.
- What they did: she did not go to the Jump to links right away, but eventually used them and found the strikeout leaders "way easier."
- What the test revealed: the Jump to strip was not the first thing she noticed, even though it worked well once she used it.
- Revision I made (2026-11-24): added a second row under "Jump to" called "Popular stats" with Strikeouts, Home Runs, Batting Average, and ERA buttons that go straight to those stat cards. I chose this from options the agent offered because my peer did not go to the Jump to links right away and the strikeout leaders took a second click.
- Retest result (2026-11-24): same person, different task (find the home run leader), on the updated version: **about 2 seconds**, using the new "Popular stats" buttons at the top. Compared with 12.64 seconds on the previous version of my site and 35 seconds on the original. Caveat: by this point she had seen the page twice and I timed it by hand, so part of the speedup is familiarity; the buttons being one click away is the main change I can point to.
