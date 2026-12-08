# AI_USE.md — How I used an AI agent

## Tool(s) used
- Claude (chat and agent tools)

## What the agent did and what I did
The agent wrote the prototype code, generated it from the data in my saved copy of the Region 19 page, and set up my notes files. I chose the site, the audience, the ideas, ran every manual test, picked my own peer tester, and decided which changes to keep. Test results in TEST_LOG.md marked as mine are my own; the agent's automated checks are labeled separately.

## Log of agent work
| Date | What I asked the agent | What it produced | What I did with it (kept / changed / rejected) and why |
|------|------------------------|------------------|--------------------------------------------------------|
| 2026-11-09 | Help me pitch a redesign of the Region 19 baseball page for my discussion post | Two proposed fixes (a high-contrast sub-menu with added links, and a smaller banner with a quick-links row) | **Rejected** both and asked for other ideas. I then chose a "Jump to" strip and a standings cleanup, and wrote my own audience and reasoning from my experience using the site at County College of Morris |
| 2026-11-17 | Set up the lab files and fill in TASK.md | Starter TASK.md, AI_USE.md, TEST_LOG.md; the agent narrowed my plan to build only the jump strip | **Changed:** I told the agent I planned to build both the jump strip and the standings cleanup, and TASK.md was corrected. I also supplied my own baseline (10.23 seconds, 8 scrolls) |
| 2026-11-18 | Build the prototype from my saved copy of the page | A single-file site with a Jump to strip, cleaned-up standings, stat leaders cards, news, and the old menus tucked into a "More" section | **Kept.** I looked at the top bar first to see what the redesign looked like, then ran my own tests on my computer and phone. I am happy with it as a basic redesign made to save time; for a site I was selling or putting live I would spend more time on the fine details |
| 2026-11-24 | After my peer test, suggest ways to make the Jump to strip easier to notice | Three options: stat shortcuts, a more prominent strip, or both | **Chose** the stat shortcuts ("Popular stats" buttons) because it also makes strikeouts a one-click task. I did not choose the other two options |
| 2026-11-24 to 11-28 | Help me organize my screenshots and files, write a README, and publish on GitHub | A README.md, labeled screenshots, and step-by-step GitHub and GitHub Pages instructions | I followed the steps myself on GitHub. The agent advised leaving the saved copy of the original site (the `source` folder and its `_files` images) out of the repository because it is not my work; I uploaded my own files and removed the extra ones. **[CONFIRM before submitting that this is true for your repo]** |

## One suggestion I changed or rejected
- I rejected the agent's first two proposed fixes for the site (a high-contrast sub-menu with added links, and a smaller banner with a quick-links row) and asked for other ideas. Later, when the agent narrowed my plan to a single build, I corrected it, because I wanted both the jump links and the standings redesign.

## What I decided myself
- To redesign the Region 19 baseball site, and the audience: anyone viewing the site, so their web experience is less stressful.
- To build both the jump links and the standings cleanup, and to add the second row of stat shortcuts to make the process even easier.
- To take the baseline timing and to use my mom as my peer tester, since she had never used the site.
- That the prototype is good enough as a basic redesign to save time, and what I would improve if I were making it to sell or go live.
