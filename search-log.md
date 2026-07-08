# Search Log

Record of search queries run, so future passes extend coverage instead of repeating it.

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
