# The Dashboard — the nine tiles an amateur actually looks at

*This page used to be an assignment about imitating Obsidian's Dataview plugin in mdBook. It is now the design
for the screen that answers the only question that matters on a given morning: **what do I not know, what should
I pay to find out, and who should I ask?***

**What the dashboard is.** A static page, rebuilt on `make dashboard`, generated from the frontmatter of every
note and from `claims.jsonl`. No server, no database, no login, no JavaScript required. It works offline on a
phone in a field, which is the only place it is ever needed.

**What it is not.** Not a research platform, not a monitoring console, not a product, and not pretty. Nine
tiles, each answering one question, each linked to the notes behind it.

---

## 1. The nine tiles

| Tile | The question it answers | Built from | The decision it drives |
|---|---|---|---|
| **D-UNKNOWN** | What can this system not tell me? | `tickets/*.md` | what to study next, or what to pay someone to settle |
| **D-REFER** | What should go to a lab, this month? | triage output + ticket prices | spend the sample budget |
| **D-CONTACT** | Who could answer this? | ticket `who can do it`, your contacts log | one email, one question, one page |
| **D-CLAIM** | What do I believe, on whose authority? | `claims.jsonl` | which claim to test, which to stop quoting |
| **D-CONTRADICTION** | What cannot both be true? | `contradictions.md` | the cheapest experiment worth running |
| **D-PROVENANCE** | Where did this number come from? | frontmatter: method, vintage, units, instrument | whether to trust a number at all |
| **D-COST** | What has this cost, per answered question? | run logs, hours, GPU and dollar ledger | whether to keep a datastream, a model, or a habit |
| **D-STALE** | What has aged past its usefulness? | `vintage` + half-life per property | re-sample, re-read, or retire |
| **D-CAPABILITY** | What can I do now that I could not do in January? | one line per month | whether the year bought capability or apparatus |

**Nine is the ceiling.** A tenth tile has to displace one, and the displacement is recorded. Dashboards die of
accretion far more often than of neglect.

---

## 2. What each tile looks like, and why it is a table and not a chart

### D-UNKNOWN — the most important screen in the project

| Unknown | Blocks which decision | Best current answer | To settle | Who | Price | Age |
|---|---|---|---|---|---|---|
| compaction below 20 cm in the garden | till or do nothing this autumn | penetrometer, suggestive | core bulk density, 12 points | state soil lab | $260–600 | 34 d |
| does colour track organic matter across the two plots | whether the phone model can stand in for a lab test | one season, r | 20 more samples at the low end of the range | own lab batch 2 | $1,000 | 12 d |
| what the tile drains actually do | where to put the next mound | county record plus one walk | dye test, two points | self, one afternoon | $14 | 5 d |

Built from `tickets/`. Every row is a decision that is currently being guessed.

### D-REFER — the sample budget, spent deliberately

| This month | Sample | Test | Price | Question it settles |
|---|---|---|---|---|
| proposed | B3 20–30 cm | bulk density + texture | $70 | the compaction ticket |
| proposed | G7 0–15 cm | LOI + pH | $45 | the low-organic-matter edge |
| deferred | G1–G16 | full nutrient panel | $720 | nothing this quarter — no decision depends on it |

The deferred row is the point. **A referral list that never defers anything is a shopping list.**

### D-CLAIM — what you believe, and on what authority

| Claim | Source | Method | Confidence | Last checked |
|---|---|---|---|---|
| the garden plot is finer textured than the backyard lots | own samples, 40 points | hydrometer | high | 2027-05 |
| colour predicts organic-matter band within one band | own samples, 40 points | LOI + images | moderate | 2027-05 |
| the backyard fill is heterogeneous below 30 cm | three profiles | description | low, n=3 | 2027-04 |

### D-CONTRADICTION — the cheapest experiment in the pipeline

| Claim A | Claim B | Why both cannot hold | Cost to settle | Who depends on it |
|---|---|---|---|---|
| SSURGO: loam | own samples: clay loam at 6 of 20 points | texture class is not point-variable | $70 | the whole map prior |
| the fill is uniform | three profiles say otherwise | uniformity is testable | $0, more profiles | the sampling design |

### D-PROVENANCE — printed on every number, without exception

| Number | Value | Method | Instrument | Vintage | Units |
|---|---|---|---|---|---|
| organic matter, B3 | 3.1 | loss-on-ignition, 360 °C, 2 h | lab furnace | 2027-05 | % by mass |
| texture, B3 | clay loam | hydrometer, 24 h | lab | 2027-05 | USDA class |
| moisture, B3 | 18.2 | gravimetric, 105 °C, 24 h | kitchen scale | 2027-05-14 | % dry mass |

### D-COST — per answered question, not per token

| Item | This season | Per answered question |
|---|---|---|
| lab samples (40) | $2,000 | $50 |
| rigs and consumables | $550 | $14 |
| rented GPU | $90 | $2 |
| machine time and electricity | $60 | $1.50 |
| **your hours** (valued at the rate you actually charge) | 180 h | 4.5 h |

The last row is the one everyone omits and the only one that is really scarce.

### D-STALE — nothing disappears, everything ages

| Claim or dataset | Vintage | Half-life | State |
|---|---|---|---|
| organic matter, both plots | 2027-05 | 3 years | fresh |
| texture, backyard | 2027-05 | 20 years | fresh |
| probe calibration | 2027-03 | 1 year | re-do in March |
| public map prior | SSURGO 2026 | survey cycle | note the vintage, re-check after updates |

### D-CAPABILITY — the only tile that justifies the year

| Month | Something I could not do in January |
|---|---|
| February | take a repeatable photograph of soil and prove it repeats |
| April | write a claim with a span and a kill condition |
| June | tell a lab what I want and why, in one page |
| August | say "I do not know" to a farmer and hand him a ticket instead |

**If this tile is empty in December, the year bought apparatus.**

---

## 3. How it is built, without a framework

Three approaches were considered and one is chosen. **Do the boring one first.**

1. **Pre-build script, static output** *(chosen)*. `tools/dashboard.py` reads `notes/**/*.md` frontmatter,
   `claims.jsonl` and `tickets/*.md`, and writes markdown tables into this page between two markers, then
   `mdbook build`. It works offline, it is diffable in git, and it needs nothing but Python.
2. **Client-side JSON.** A pre-generated `data.json` plus a little JavaScript, for sortable tables. Adopt only if
   you actually sort tables by hand more than once a week.
3. **mdBook preprocessor in Rust.** Correct, elegant, and premature. It exists to solve the problem you do not
   have yet: live queries at build time with a query language. Park it.

**The generator contract**, so the tiles stay honest:

```
every note has:  source, date, vintage, method, units, topic, claim_status
every claim has:  sentence, source_span, confidence, kill_condition, tested_by
every ticket has: the seven fields in PIPELINE.md §6
make dashboard    regenerates tables, fails on a missing field
```

**A missing field fails the build.** That single rule is what keeps a dashboard from becoming a decoration: if
the data is not there, the page does not compile.

---

## 4. The morning routine, and the Sunday routine

**Morning, five minutes.** Open `D-UNKNOWN` and `D-REFER`. Two questions: *is there anything I could settle
today with an hour and no money?*, and *is anything in the referral list earning its place?*

**Sunday, one hour.** Regenerate, then read four tiles in this order: **D-CONTRADICTION** (what cannot both be
true), **D-STALE** (what has aged), **D-COST** (what this is costing per answer), **D-CAPABILITY** (what I can do
that I could not). Then write three lines in the weekly note: what arrived, what I will test, what I will delete.

**Quarterly, one afternoon.** Re-read the ticket list. Retire the unknowns that no longer block a decision. Add
the ones the season exposed.

---

## 5. The dashboard at each budget tier

| Tier | What the dashboard can honestly show | What it must refuse to show |
|---|---|---|
| **T0 · under $500** | D-UNKNOWN, D-CLAIM (few), D-PROVENANCE, D-CAPABILITY; public data priors | any accuracy figure; any model comparison; any seasonal claim |
| **T1 · ~$2,000** | adds D-COST, D-STALE, D-REFER with one lab batch | cross-plot generalisation; learning curves |
| **T2 · ~$5,000** | adds D-CONTRADICTION with live pairs, seasonal drift, four visits | claims about other people's ground |
| **T3 · ~$10,000** | adds D-CONTACT with a working expert list, and second-site comparison | laboratory-grade precision; anything a peer reviewer would call a trial |

The refusal column matters more than the capability column. **A dashboard that shows a number it cannot defend
is worse than no dashboard**, because it will be believed.

---

## 6. What this page refuses

- **No Dataview clone.** No query language, no plugin, no runtime. Tables generated at build time are enough.
- **No live monitoring.** This is not SCADA; nothing is streaming and nothing needs to be watched at 3 a.m.
- **No vanity charts.** A line chart of accuracy over time with n=3 is a mood, not evidence.
- **No numbers without provenance.** If the method and vintage are not in the frontmatter, the number does not
  render.
- **No growth.** No shares, no subscribers, no analytics. The dashboard has one reader, and he is standing in
  the plot.

**The test of the whole page:** on a Tuesday morning with coffee, does this screen tell you *what you do not know
and what it would cost to find out*? If it tells you instead how hard you have been working, it has failed.
