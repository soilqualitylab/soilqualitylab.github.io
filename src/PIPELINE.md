# The Pipeline — how an amateur turns reading, sampling and imaging into a referral

*This page used to be an assignment about building an RSS reader. It is now the operating manual for the only
thing this project really produces: **a repeatable way for a serious amateur to find out what is unknown about a
piece of ground, and who should be paid to find out the rest.***

**The premise.** You are not a laboratory and you will not become one. You are an **amateur specialist** with a
phone, a fixed box, a notebook, two plots, and a budget. Your value is not precision; it is **triage** — deciding
quickly and honestly what you already know, what you can measure yourself, what nobody knows, and what deserves
a laboratory's time and your money. A good amateur is the person a lab wishes had sent the sample.

**The objective, in one line.** *Given a question about this ground, produce a claim with its source, its
method, its uncertainty and its price — or produce a ticket that says who could answer it and what it would
cost.*

---

## 1. What the pipeline is for

Four jobs. Everything below serves one of them.

1. **Ingest what is already known.** The literature, the public maps, the spectral libraries, the extension
   bulletins, the neighbour who has farmed it for forty years.
2. **Produce what only you can produce.** Images from your own rig, samples from your own grid, notes from your
   own boots, across your own seasons.
3. **Reconcile the two.** Where the map and the ground disagree, the disagreement is the finding — and it is
   usually the most valuable thing you will discover.
4. **Delegate what you cannot do.** Every unknown becomes a **ticket**: what is unknown, why it matters, what
   measurement would settle it, who can make that measurement, and what it costs.

**Triage, not diagnosis, is the product.** The pipeline never says "3.2% organic matter." It says *"loam,
moderate organic matter, no amendment indicated for this crop, confidence moderate, method photograph plus one
lab sample at this point, cost so far $18."* Or it says *"unknown — send this to a lab; here is the test, the
price, and the question it answers."*

---

## 2. The seven stages

```
P0 CAPTURE      paper, map, bulletin, lab PDF, image, sensor row, conversation
P1 NORMALISE    markdown + frontmatter: source, date, vintage, method, units, site, cost
P2 CLAIM        one sentence, one source span, one confidence, one kill condition
P3 RECONCILE    duplicates merged, contradictions paired, supersession recorded
P4 FILE         PARA: 1.Projects → 2.Areas → 3.Resources → 4.Archives
P5 VIEW         dashboard tiles over frontmatter and claims.jsonl
P6 REFER        unknowns become tickets with a price and a named expert
```

| Stage | What enters | What leaves | Cheapest tool that works |
|---|---|---|---|
| **P0** | a URL, a PDF, a photo, a bag | raw files, timestamped | a web clipper, a phone camera, a folder |
| **P1** | raw files | one markdown note per item, frontmatter filled | `pandoc`, `markdownify`, `exiftool`, a script |
| **P2** | notes | `claims.jsonl` rows | a human first; a local model later, gated |
| **P3** | claims | `contradictions.md`, dedupe list | TF-IDF cosine and a threshold |
| **P4** | claims, notes | a filed book | git and the PARA folders |
| **P5** | frontmatter, claims | a static dashboard | a pre-build script and `mdbook build` |
| **P6** | unknowns | `tickets/` with price and contact | a text file and an email |

**Do not build stage N+1 until stage N has run for two weeks.** The pipeline that exists in outline is worth
nothing; the one that filed forty rows is worth everything.

---

## 3. Reuse: what you are allowed to stand on

An amateur's chief failure is re-deriving what is already settled. The rule is blunt: **if a standard method, a
curated library or a published implementation exists, use it, cite the version, and spend your time on your own
ground instead.**

| What you need | What already exists | How you use it |
|---|---|---|
| Soil maps for your parcel | **USDA-NRCS SSURGO / gSSURGO**, via Web Soil Survey or Soil Data Access | prior for every grid point; the disagreement with your samples is a finding |
| Global property surfaces | **SoilGrids**, **OpenLandMap**, **POLARIS** (US) | coarse prior; never a label |
| Spectra and their chemistry | **KSSL mid-infrared library**, **Open Soil Spectral Library (OSSL)** | calibration transfer, and the baseline your own model must beat |
| Methods, verbatim | USDA-NRCS Soil Survey Handbook, hydrometer and loss-on-ignition standards, FAO soil description guidelines | follow the published procedure; report your deviation |
| Microbial context | **NEON**, **MGnify**, **NCBI SRA**, **JGI IMG/M**, **UNITE**, **SILVA**, **MycoCosm** | reference data and protocols; not your ground |
| Crop and land-use history | **NASS Cropland Data Layer**, county records, tile maps, old aerial photos | the archaeology of a parcel |
| Weather that happened | **NOAA GHCN**, state mesonets | frost dates, growing-degree days, drought years — no projections |
| Models and weights | ImageNet backbones via `timm`, Prithvi and Clay for landscape context, published distillation and quantisation recipes | fine-tune, distil, calibrate; never pre-train |
| Analysis code | `soilDB`/`aqp` (R), `prospectr`/`specio`, `scikit-learn`, OpenCV | the baseline and the pipeline |
| Expert eyes | county extension offices, NRCS field staff, university soil labs, the state soil survey, local agronomists | a conversation costs less than a wrong season |

**What you may not reuse:** other people's conclusions as your labels. A model trained on SoilGrids learns
SoilGrids. Every public number enters the pipeline as a **claim with a source**, never as a measurement of your
ground.

---

## 4. Connecting to professionals without wasting their time

The amateur's second failure is asking a busy scientist an unanswerable question. The pipeline exists to make
the question answerable before it is asked.

**What a researcher or lab actually needs from you**, in this order:

1. **Coordinates and design.** Where, how many, how deep, how selected. Preferential sampling is the first
   reason a dataset is discarded.
2. **Methods with versions.** Which hydrometer procedure, which loss-on-ignition temperature and duration,
   which instrument. A method without a citation is a rumour.
3. **Units and detection limits.** Including how censored values were reported.
4. **The raw data plus the derived numbers**, and the checksums.
5. **The images, with their rig protocol and a colour card in every frame.**
6. **The question you want answered**, stated as a test, not as a hope.

**What you get back, if you have done the above:** an answer that costs them ten minutes instead of a day. That
is the exchange rate of citizen science, and it is entirely under your control.

**Where to look, in descending order of usefulness:**

- your **county extension office** and the regional **NRCS soil scientist** — free, local, and used to farmers;
- a **state university soil lab** — paid tests plus a person who will read your design if it is tidy;
- **professional societies** and their local meetings — the cheapest expert conversation in existence;
- **open-science communities** around OSSL, NEON and the soil biodiversity groups — they want your data if it is
  well documented;
- **published authors**, by email, with one specific question and your methods attached.

**The etiquette, written down because it is part of the pipeline:** one question, one page, methods attached,
offer the data, accept "no", and never send a dataset you have not checked yourself.

---

## 5. Tiers: what capability each budget actually buys

The same pipeline, four sizes. **Capability per dollar, not features per dollar.**

| Tier | Spend | What you get | What you cannot do |
|---|---|---|---|
| **T0 · Curious** | **under $500** | Public maps and libraries, your phone, a home-made box, hand texture, ten samples to a lab if you stretch. E0 and E1 only | Cross-plot generalisation; spectral work; anything needing a second season |
| **T1 · Amateur** | **~$2,000** | A proper rig, 12–20 lab samples, cheap probes, cloud GPU by the hour. A baseline with intervals, a first triage model, a refusal test | A defensible learning curve; spectral transfer; four-season drift |
| **T2 · Serious amateur** | **~$5,000** | 40 lab samples, two rigs, four seasonal visits, spectral subset, rented GPU, a dashboard that answers questions | Large sweeps; on-plot spectrometry; anything needing a second site |
| **T3 · Farm lab** | **~$10,000** | Everything in T2 plus a local ROCm machine or equivalent compute, backup and power, a second site or a deeper spectral arm, and money left for the second lab batch | Laboratory-grade precision; multi-year trials; anything needing staff |

**The honest ordering, at every tier.** Rig before GPU. Ground truth before capacity. Classical baseline before
deep model. Splits by grid point before any metric. Refusal logic before deployment. **A $2,000 amateur who has
sampled properly will out-learn a $10,000 amateur who has not.**

---

## 6. The unknown registry: how triage becomes a referral

Every honest system produces a list of things it cannot answer. That list is the most valuable artifact in this
project, because it is the shopping list for science.

**`tickets/` — one file per unknown.** Each ticket has seven fields, and a ticket without all seven is not a
ticket:

```
unknown:        what we do not know, as a sentence
why it matters: the decision it blocks, and what a wrong guess costs
best current:   the best available answer, with its source and its confidence
to settle:      the measurement, the method, the precision required
who can do it:  a lab, a university group, a company, a cheaper field method
price and time: what it costs, and how long it takes
kill condition: what result would make us stop caring
```

**A worked example, for the garden plot:**

> **unknown:** is the garden plot compacted below 20 cm, or is the resistance from stones and moisture?
> **why it matters:** if compacted, deep tillage or daikon radish this autumn; if not, doing nothing is correct and cheaper.
> **best current:** penetrometer profiles, 5 per plot, twice, at two moisture states — suggestive, not decisive.
> **to settle:** bulk density by core at 20–30 cm on 12 points, plus a profile description by a soil scientist.
> **who can do it:** the state university soil lab (or a hired soil scientist for one afternoon).
> **price and time:** $260–$600 and about three weeks.
> **kill condition:** if bulk density at 20–30 cm is within the normal range for the texture class, the compaction story is dead.

**Five good tickets beat fifty measurements.** They are also what you send when you write to a researcher: not a
data dump and a hope, but a specific unknown with a method, a price, and a reason.

---

## 7. What the pipeline deliberately is not

- **Not a social-media reader.** The original assignment — RSS, clippers, inboxes — survives as P0, the least
  interesting stage. The value is in P2 through P6.
- **Not a platform.** One machine, one static site, one operator. No users, no accounts, no service.
- **Not a replacement for a laboratory.** The last stage exists because it is not.
- **Not a claim of expertise.** The pipeline's honesty is what makes an amateur credible: every claim carries
  its source, its method, its uncertainty, and the name of the test that would kill it.
- **Not finished.** The pipeline is pruned every year; a stage that costs more than it returns is deleted, and
  the deletion is recorded.

**The measure of the pipeline is not how much it collects. It is how often it produces a claim a stranger can
check, or a ticket a scientist can answer.**
