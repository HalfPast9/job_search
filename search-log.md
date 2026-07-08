# Search Log

Record of search queries run, so future passes extend coverage instead of repeating it.

## 2026-07-09 — continued expansion (contacts, Ottawa startups, Waterloo/Toronto/Montreal/Vancouver)

New source found and mined: **[hanzili/canada_sde_intern_position](https://github.com/hanzili/canada_sde_intern_position)** — markdown-table GitHub list, daily-updated, has pay ranges + 🔥/💤 quality tags + direct apply links. Highest-yield source alongside negarprh's list. Also has sister lists: [junior/new-grad](https://github.com/hanzili/canada_sde_junior_new_grad_position) and a finance one — **not yet mined, do these next for new-grad/full-time roles.**

New companies added this session: Waabi, Amazon Robotics, Rockwell (Robotics Research Physical AI), Clearpath/OTTO (via Jobvite→Rockwell Workday), Ross Video (Ottawa co-op), FourD Robotics (Ottawa, cold outreach + email), Fidus (Workable board), Gastronomous Technologies (Oakville kitchen-robotics startup), terminal (Toronto telematics API platform), Q-Block Computing (Ottawa quantum-HW startup), LUCID Vision, Apera AI, Coveo, Huawei Canada (AI infra), Ericsson (Open-RAN automation co-ops), Trend Micro, Collins Aerospace, Cyberworks Robotics, SAP, Autodesk, Motorola Solutions, AMD, Analog Devices, Teledyne FLIR, Sandvik, GM. Contacts added for Waabi/Sanctuary/Kepler/Ross Video.

All 6 sampled startup apply-links (Gastronomous x2, Q-Block, terminal, Apera, Tempo) returned HTTP 200 — verified live.

## 2026-07-09 (later) — browser-mined the JS-heavy aggregator boards via their hidden API

All three boards are **Getro**-powered and expose the same JSON API — no need to click pagination. Method (reusable):
1. Open board, run `window.__NEXT_DATA__.props.pageProps.network.id` in the JS console to get the network ID.
2. `POST https://api.getro.com/api/v2/collections/{networkId}/search/jobs` with headers `Content-Type: application/json` + **`Accept: application/json`** (the Accept header is required — without it you get HTTP 406), body `{"hitsPerPage":20,"page":N,"query":"<term>"}`. Caps at 20/page; loop pages. `results.count` = total; `results.jobs` = array.
3. Filter client-side by title regex + seniority for early-career.

Boards mined:
- **Invest Ottawa** (network 1546) — 281 jobs. Pulled all; surfaced ~13 net-new Ottawa startups (Twin Paradox Labs FPGA/embedded, Pleora, BluWave-ai, RedLore, Raven Connected, Zighra, Giatec, etc.) + 1 real junior role (NotaryPro). → [ottawa.md](ottawa.md)
- **MaRS Discovery District** (network 383) — 2,807 jobs. Surfaced Toronto/Montreal robotics cluster (Vention, Gatik, Haply, Xanadu, Forcen, Voltera, Mosaic, Promise Robotics, Open Ocean, Able, Pulsemedica, Cognichip) + new Kepler Systems Eng intern. → [canada-wide.md](canada-wide.md)
- **Communitech "Work In Tech"** (network 628) — 5,464 jobs. New confirmed co-ops (OTTO/Clearpath UX-Robotics R26-4218, OTTO Test Eng R26-4483, Baanto Jr. Embedded Firmware, iGuide, Audesse) + KW robotics cos (Torc, Virtek, Myant, Algolux, Mycionics, Christie). → [canada-wide.md](canada-wide.md)

All 5 sampled new confirmed-role links returned HTTP 200. **The Getro API method works for ANY Getro board** — many other accelerators (Techstars, a16z portfolio, YC-adjacent, GC/General Catalyst) use it too; reuse for future discovery.

### Gaps / ideas for the NEXT session
- Mine hanzili's **junior/new-grad** and **finance** sister lists, and negarprh's **2027** list, for full-time/new-grad roles (you graduate Apr 2027 — new-grad postings will start landing).
- US robotics startups not yet chased: YC robotics batch (workatastartup.com), Figure, Physical Intelligence, Skild AI, Bright Machines, Dexterity, Cobot, Chef Robotics — check which sponsor/offer TN.
- Contacts still missing for: MMIST, Aurrigo, QNX, Gastronomous, terminal, Q-Block, Cyberworks (go to each company's LinkedIn "People" tab; for tiny ones target the founder).
- Re-pull both GitHub lists every ~2 weeks — they're sorted by post date, so new roles appear at the top.
- Consider Communitech (Waterloo) and MaRS (Toronto) job boards + Invest Ottawa board (techjobfinder.investottawa.ca) — JS-heavy, need browser/Chrome tools rather than curl to paginate fully.

## 2026-07-08 — initial sweep (robotics + infra/platform, intern/co-op, Canada+US)

Queries run (Google-operator style via web search):
- `site:jobs.lever.co robotics intern 2026`
- `site:jobs.ashbyhq.com robotics internship 2026`
- `site:boards.greenhouse.io "robotics" intern startup 2026`
- `site:jobs.lever.co "infrastructure engineer intern" OR "platform engineer intern"`
- `site:workatastartup.com robotics internship`
- `site:jobs.ashbyhq.com "platform engineer" intern OR "infrastructure engineer" intern`
- `site:jobs.ashbyhq.com OR site:jobs.lever.co robotics intern Canada Toronto Ottawa`
- `site:ycombinator.com/companies "platform engineer" intern 2026`
- `"network automation" OR "gNMI" OR "OpenConfig" intern startup 2026`
- `site:workatastartup.com "infrastructure engineer" intern OR "platform engineer" intern`

Findings: added to [jobs.md](jobs.md). Robotics had strong coverage. Infra/platform intern postings at true early-stage startups are sparse — most infra/platform roles found were full-time/senior, since lean startups rarely carve out a dedicated infra internship req.

## 2026-07-08 — aggressive expansion (Ottawa comprehensive + Canada-wide + US)

Approach: instead of one-off dorking per company, found and mined two actively-maintained community aggregators wholesale:
- [negarprh/Canadian-Tech-Internships-2026](https://github.com/negarprh/Canadian-Tech-Internships-2026) (README.md) — plain markdown table, "Closed🔒" marked inline as text, easy to grep. Gave ~78 Ottawa + ~21 Canada-wide open roles in one pull.
- [SimplifyJobs/Summer2026-Internships](https://github.com/SimplifyJobs/Summer2026-Internships) (README.md + README-Off-Season.md) — HTML table format, closed status marked with a 🔒 emoji inside the "Apply" cell (not text), which is easy to miss. **Lesson learned: my first parser only checked for an `alt="Apply"` image and left the link blank on a miss, without checking for the lock emoji — this silently let ~15 already-closed postings (Verkada, Medra, Atomic Semi, Berkshire Grey, Tenstorrent, Astranis, Zoox, Snowflake, Etched, Geotab, Comcast, etc.) into the bank labeled "new."** Caught by writing a proper parser (`parse_intern_table3.py`, kept in scratchpad) that scans all `<td>` cells for the lock emoji or an Apply-link image regardless of column position, and manually re-verifying a handful of the dropped companies (Zipline, Shield AI, Collaborative Robotics, Tenstorrent all turned out to still be open and got restored with real links).
- **Takeaway for future passes on either list: always verify "open" status by checking for the closed marker explicitly, not by assuming any row without a caught link is open.**

Also ran targeted searches for Ottawa robotics/engineering ecosystem discovery (Invest Ottawa, Kanata North Tech Park, Area X.O, Bayview Yards/L-Spark) and individual company checks (Provectus, InDro, MMIST, Aurrigo, QNX, Solink, Solace, Kinaxis, etc.), plus LinkedIn dorks for contacts at the smaller Ottawa startups → written to contacts.md.

## Gaps / ideas for next pass

- Infra/platform: search general "software engineer intern" at infra-flavored startups (observability, networking, dev tools, cloud cost) instead of requiring "platform"/"infrastructure" in the title — better match for the Ciena gNMI/telemetry background.
- Haven't tried `site:jobs.smartrecruiters.com`, `site:jobs.workable.com`, or `site:linkedin.com/jobs` operators yet.
- Haven't searched Canadian-specific boards directly (e.g. Wellfound Canada filter, YC companies with Canada offices, RBC/Shopify-adjacent startup ecosystem in Toronto/Ottawa).
- Cobot posting had a Jan 11 application deadline mentioned in the listing text — verify if that's passed or refers to a later cycle before applying.
- Fluidstack and Zyphra listings were full-time — worth a direct email to ask about intern/co-op openings rather than assuming none exist.
