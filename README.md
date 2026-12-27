# VEX V5RC Override — YouTube research

Research into YouTube coverage of the **Override** season (V5RC 2026–2027): robot design,
skills runs and competition footage published **since 1 August 2026**. First collected
14 November 2026, refreshed **24 December 2026**.

## Files

| File | What it is |
|---|---|
| `override-game-room.html` | **VEX/RECF 2026-2027 Game Room — Override/Pinnacle** — the full write-up as a standalone page. Five views, each opening in its own window: the season 50, the recent 20, the 20 from 14 Oct – 14 Nov, a skills-runs list of all 30 skills runs found in the season window, each linked to its route analysis, and the channels. Each list has a summary per video; the season view also carries trends, an events table and the below-cut sections. Open it in a browser. |
| `index.html` | Entry point for GitHub Pages — forwards to the page above so the root URL works. Not used locally. |
| `videos-top50.csv` | The ranked 50 since 1 Aug: rank, title, channel, category, publish date, duration, views, URL. |
| `videos-top20-last30days.csv` | The ranked 20 published 24 Nov – 24 Dec 2026, same columns (22 rows: the top 20 plus the two just outside). |
| `videos-top20-oct14-nov14.csv` | The ranked 20 published 14 Oct – 14 Nov 2026 — the November edition's "last 30 days" window, re-ranked on 24 Dec views and the wider pool. Same columns, 22 rows (the top 20 plus two just outside). |
| `reviews/` | **Exists only in this repo.** Design and skills reviews: 32 robot design pages with 743 close-ups, the skills review, and per-run skills pages with route maps, served at <https://miayumengli.github.io/vex-override-game-references/reviews/>. Copied unchanged from the generated folders in the research tree on 2026-12-27. Every frame comes from a team's or channel's own public video; team members' faces appear in many design frames and were not blurred. |
| `videos-below-cut.csv` | Ranks 51–68 in the August window, plus seven videos deliberately excluded (with the reason). |

**Live on the web:** <https://miayumengli.github.io/vex-override-game-references/>
Public, no sign-in. Served by GitHub Pages from `main` in
[miayumengli/vex-override-game-references](https://github.com/miayumengli/vex-override-game-references).

> **This is a clone.** Copied with its full history from
> [miayumengli/vex-override-game-room](https://github.com/miayumengli/vex-override-game-room)
> on 2026-12-05, to be taken in a different direction as reference material.
>
> That repo remains the source of truth for the page and for the private Claude artifact
> that publishes from it. Edits made **here** reach neither of them. The two were brought
> back into step by hand on 2026-12-24 and will drift again the moment either one changes,
> because nothing syncs them. Decide which repo owns a change before making it.

## How the list was built

1. Candidate ids harvested two ways: from YouTube searches, and from the uploads pages of
   every channel found publishing Override content. The second route matters — see below.
2. For every candidate, the **exact** publish date, duration and view count read from the
   video's own watch page rather than from YouTube's rounded search labels ("3 mo ago").
3. Two windows, same method:
   - **Season list** — top 50 of the 183 Override videos found published on or after 1 Aug.
   - **Recent list** — top 20 published 24 Nov – 24 Dec 2026.

2,511 candidate ids were screened in the December refresh, against 198 in November.

**The two lists now overlap**, by three videos. In November they did not, and the page said
so as though it were a property of the data. It was not: the season sweep drew on
view-count-sorted searches, which bury recent uploads, so the newest video it found had
published 13 October. That was a sampling gap, recorded at the time in the research log's
caveats. The season window is open-ended, so a strong recent video belongs in both lists.

**YouTube Shorts are excluded.** November excluded them too but never said so. The exclusion
is deliberate — the survey is about videos that explain or record the game — and it matters,
because several Override Shorts outdraw everything ranked here. A five-second match-loading
clip has over 115,000 views, three times the season's most-watched skills run.

## What changed between 14 November and 24 December

Eighteen videos entered the fifty and eighteen left. **Only five of the eighteen are new
material.**

| Why a video entered the fifty | Count |
|---|---|
| Published since 14 November | 5 |
| Known in November, held out only because the lists were kept disjoint | 7 |
| Known in November, below the old cut, risen on views | **0** |
| Missed by the November sweep entirely | 6 |

**The zero is the finding.** The cut line nearly doubled — rank 50 went from 6,215 views to
11,542 — and not one video that sat at 51–68 in November crossed it. The November edition
warned that ranks 50 and 51 were 51 views apart and that the order would drift. It was
watching the wrong risk: in six weeks, view drift reordered nothing that mattered. Everything
that moved came from method, not from time.

So: **the season has been quiet.** Five genuinely new videos in six weeks is a slow stretch,
and most of the apparent churn is this refresh correcting its own earlier coverage.

## Category breakdown of the 50

| Category | Nov | Now | What it means |
|---|---|---|---|
| `reveal` | 24 | 20 | 35–100 second team robot reveals |
| `build` | 8 | 12 | Pit walkthroughs, robot explanations and mechanism guides |
| `skills` | 4 | 9 | Driver and autonomous skills runs |
| `match` | 9 | 5 | Elimination and qualification footage |
| `analysis` | 5 | 4 | Design and strategy breakdowns |

Build and skills roughly doubled; reveals and match footage fell. Most of that shift is the
wider sweep rather than a change in what teams publish.

## Findings

- **The page now has a skills tab.** *Skills runs* lists all 30 skills runs found in the season window, most-watched first, with each run's ladder and official status, and a table of the highest score posted on each ladder. Read scores within a ladder, never across.
- **The combined skills ceiling stopped at 256.** Combined scores reached 226 on 22 September
  and 256 on 12 October; 66799T matched it on 25 October and 63780D on 14 November. Nothing
  higher has been posted since: ten weeks flat, after three weeks to get there from 226.
  Driver and autonomous runs are separate ladders, not steps on the same climb.
- **Mechanism explainers are the season's growth format.** Joseph973 went from two entries to
  five, four of them inside the fifty, teaching one mechanism per video with reference photos
  linked off-site. In November, two of those four sat in the recent list and two had not been found at all.
- **`Luke does robotics` is now the most-represented channel**, with seven entries across both
  lists, overtaking FUN Robotics Network's six.
- **The VEX Analyst has dropped out of both lists**, from four entries in November to none. Its
  videos did not lose views; the cut line moved past them.
- **Pits & Parts remains the best source for design depth.** Three teams now have both a pit
  walkthrough and their own robot explanation — 471B, 11101B and 1698Z.
- **Several teams publish watt-by-watt power budgets** in their descriptions — 11101B, 471B
  and CAUTION among the videos in these lists.

## Channels worth following

Counts are distinct videos across both ranked lists; subscriber figures from 24 Dec 2026.

| Channel | Entries | Subscribers | What they do |
|---|---|---|---|
| [Luke does robotics](https://www.youtube.com/@lukedoesrobotics) | 7 | 17.7K | Signature-finals strategy breakdowns and a *Robot Ratings* series on viewer builds |
| [FUN Robotics Network](https://www.youtube.com/@FUNRoboticsNetwork) | 6 | 49.2K | *Pits & Parts* — pit walkthroughs explained by the builders |
| [Joseph973](https://www.youtube.com/@Joseph973) | 5 | 5.15K | One mechanism per video, close up, with linked reference photos |
| [2011 Robotics](https://www.youtube.com/@2011-Robotics) | 3 | 1.09K | Host channel for the LAUNCH signature; streams and a blooper reel |

## Caveats

- **The pool is a floor, not a census.** Every widening of the search method has found videos
  the previous one missed — six of the current fifty were published before 14 November and
  were simply not found then. A third sweep would probably find more.
- **Two distinct failure modes produced those misses.** Most Override videos that get missed
  do not carry the word "Override" in the title — skills runs in particular are often just a
  score and a team number. Separately, a channel with no prior entry is reachable only through
  search, and at least one correctly-titled reveal was still not surfaced by any query.
- View counts are a 24 December 2026 snapshot. Rank 50 and rank 51 are 117 views apart.
- Summaries come from each video's own title, description and chapter list. **Nobody watched
  these videos**, with one exception: the page's note on 169A's 128 driver run comes from a
  frame-by-frame reading of its footage, which finds it worth 18 as filmed. Where a team posted no description, the summary says only what the title and
  series format establish.
- **Scope vs. title.** The page is titled "Override/Pinnacle", but every search targeted
  Override. RECF Pinnacle appears only where a team labelled its own Override video that way,
  and Pinnacle-only material is excluded — including one `Luke does robotics` video with
  15,740 views that would otherwise rank. No Pinnacle-specific sweep has been run. This
  remains the largest known gap.
- **Event winners are incomplete and partly inferred.** Four of the thirteen events show no
  winning alliance, and five more show only the alliance a finals video lists first — the red
  alliance, not necessarily the winner. Those five are marked on the page.
