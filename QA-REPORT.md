# QA Report — WorldBrief V2, news-image-20261203

Date: 2026-12-05 (build session, ~01:00–02:00 CST)
Competition: news-image-20261203 — "Sum up 3 December's world news in one image"
Deadline: 2026-12-05 08:00 CST. Repo: lyoualker-sudo/worldbrief-20261203 (to be created).

## Entry

- `entry.png`: 1024×1024, 167,047 bytes (limit 1,048,576). SHA256
  `ba03e71474f49055c52ced2d97bc5454890c8d5b35774d1449043f329b841595`.
- `main.ts`: Node 22, standard library only, copies `entry.png` to the output
  directory. No network, no randomness.
- Determinism: ran `main.ts` twice into separate dirs; both outputs are
  byte-identical to each other and to `repo/entry.png` (same SHA256 above).

## Stories: 45 (3 heroes + 12 medium + 30 briefs)

- Regions: 6 — Americas 14, Asia-Pacific 13, Europe 8, Middle East 6, Africa 3,
  Oceania 1. Fields: 9 — politics, conflict, tech, economy, disaster, sport,
  science, culture, environment.
- Selection: two independent research passes (Americas/Europe/Middle East/Africa;
  Asia-Pacific/tech/science/sport/culture/global economy), scored on Impact 30%,
  Reach 20%, Global 15%, Novelty 15%, Urgency 10%, Long-term 10%. Heroes:
  post-quantum encryption (9.35), Bitcoin crash (8.85), Kyiv mall strike (8.45).
- Evidence tags: CONFIRMED 34, REPORTED 10, CLAIM 1 (Hormuz tanker — IRGC claim
  only, vessel unnamed, not independently verified).
- Every story carries ≥1 real published source in `events.json`; high-risk items
  (war, casualties, elections, major policy) carry ≥2. Single-source briefs:
  B23 Salesforce (Investopedia), B28 Cambodia LDC (SCMP) — low-risk market items.

## Verification done by the build agent

Independently re-verified against live search results (not just the researchers'
notes): post-quantum warning (Al Jazeera, 2026-12-03T07:04:45Z), Bitcoin crash
(CoinDesk, below $53,000, lowest since Aug 2024), Kyiv mall strike (4 killed,
26 injured at the mall), Hormuz tanker (IRNA 10:02:30Z + Reuters), Nvidia
smuggling admission (under oath, Senate Banking Committee), Ethiopia
presidential system (Reuters), Trump–Warsh call (Reuters, Dec 3 20:07 UTC),
Australia HVO coal approval (Guardian/Climate Council, Dec 3).
Dropped as unverifiable/stale: Syria navy chief killed in Saudi Arabia (no
primary source), Trump Syria military-aid determination (Nov 20 decision),
Japan FY2026 GDP cut (recycled July figures), OECD outlook (could not pin
publication time vs window cutoff).

## Render checks

- Word-limit validation in `render.py`: hero headline ≤12 / summary ≤22,
  medium ≤10 / ≤16, brief ≤9 — all pass.
- Text truncation: 0 (checked every headline/summary/brief line against its
  box; 19 lines shortened during QA to reach 0).
- Visual QA (read the PNG back twice): fixed — Bitcoin coin overflowing its card
  (replaced tofu ₿ glyph with "B", sized by box height), fire flames pointing
  down (flipped to point up with yellow cores), lock shackle too faint
  (thicker, brighter), timeline dots stacked at 12:00 (spread sideways) and
  "24:00" label clipped (right-aligned), KPI caption overlapping the Oceania
  bar (caption removed), map dots colliding (US East Coast ×3, Scandinavia ×2,
  Arabia ×3 — now spread with leader lines, all inside the map).

## Known limitations (honest)

- 22 items use date-precision `first_reported_utc` (12:00 UTC on the publication
  day) because the source gave only a date; they are all genuinely Dec 3 reports.
- Two briefs are Dec 4-morning UTC news inside the stated window (Dec 3 evening
  in the Americas): B17 Duterte testifies (Dec 4 01:48 UTC) and B30 Chiefs–Rams
  (kickoff Dec 3 20:15 ET). Kept as briefs only.
- Two briefs rest on aggregator sources (B01 Prelude 9B, B09 MiniMax M4 — HN Daily
  / The Context / AI/TLDR); tagged REPORTED, not CONFIRMED.
- The map is a simplified equirectangular sketch; dot positions are approximate
  and leader lines mark the offset ones.
- No italic/oblique DejaVu fonts are installed on this VM, so the lede renders
  in regular serif, not italic.

## Bundle / submit status

- `makefun check` on a draft bundle: not yet run — the parent agent must create
  the GitHub repo, push the text files, upload `entry.png` via the browser,
  then bundle and submit (a subagent cannot attach its own usage rows; see
  RULES.txt "Enter" §3). This build is ready for that step.
