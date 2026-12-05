# ML/AI System Deliverables

> **THE POINT, in four lines. If you read nothing else, read this.**
>
> 1. **This is a farm lab, not a university lab.** One man, two lots, a used GPU, a bench in a spare room.
>    Success is a tool a farmer could afford and act on — not a paper, not a grant, not a product.
> 2. **Everything here is triage.** Three properties a camera can plausibly see, and an honest refusal where
>    it cannot. We are picking the lowest hanging fruit, because the tree is enormous and the season is short.
> 3. **The small build is deliberate.** A generous machine hides where the limits are; a tight one makes them
>    announce themselves. The purpose of the constraint is to find **the exact nature of the constraints**,
>    which is the finding that outlives the hardware.
> 4. **Bang per buck, not nerd magnet.** Every part, model and dependency must justify itself by the decision
>    it changes. If it is in the box to be admired, it comes out of the box.

*What this lab promises to produce, what it must measure to prove it, what data it has to produce itself,
what data and models already exist in the world, and the machine it runs on.*

**What this is.** A **home lab, and a farm lab.** One man, two lots, a used GPU and a bench that fits in a
spare room or a shop corner. Not a university lab, not a grant program, not a publication mill, and not a
business plan. The measure of success is not a paper. It is this: **the tools a farmer or a household could
actually use, at a price they could actually pay, giving answers honest enough to act on.** If a thing here
needs a grant to exist, it is out of scope; if it needs a $50 sample and a Saturday, it is in scope.

**Two ways to build a lab, and this is the cheap one on purpose.** The strategy here is bang per buck: every
dollar has to return more capability than the next dollar would, and the build stays small because small is
faster to learn from. The other strategy — the one that builds the most impressive thing in the room and
lets the impressive thing become the point, cost as credential and complexity as moat — is what a nerd
magnet is — a machine built to attract admiration and dependents, where the cost is the proof and the output
is a screenshot — and it is the opposite of a farm lab. If a part, a dependency, a model or a GPU cannot justify
itself by the decision it changes, it does not go in the box.

**Scope note.** This book is about soil as material and as life: carbon as substrate, structure, water,
food and capital, measured on real ground. Carbon sequestered as life is worth more than carbon sequestered
as accounting. No page in this book argues a warming case, projects a future weather scenario, or dresses soil
work in policy language. Weather that happened — frost dates, growing-degree days, drought years, station
records — is agriculture, and it stays.

---

## 1. What a deliverable is here, and what it is not

**A deliverable is a thing that exists on a date, passes a stated test, and can be rerun by a stranger
from what was published.** Not a plan, not a promise, not a slide. If it cannot be opened, measured and
reproduced, it is not a deliverable, it is a hope with a filename.

**Is not** a paper. A paper would be a by-product we do not need. The artifact is the pipeline, the
dataset, the model card, the scorecard and the log — file formats that survive on a shop computer.

**Is not** novel science for its own sake. The novelty budget is spent on one thing: a repeatable
measurement loop for **this ground**, cheap enough to run four times a year, honest enough to publish.

**Definition of done, in one line.** Someone with the repository, the hardware list and the published
protocol can reproduce the number in the scorecard without talking to us.

**The constraint is the instrument.** This build is deliberately underpowered, and that is not a
compromise to apologise for. A generous machine hides where the limits actually are; a tight one makes them
announce themselves. The purpose of the practice cap is to find the **exact nature of the constraints** —
which property, at which image resolution, over how many samples, needs how much memory, how much storage
and how many hours. That knowledge is the deliverable that outlives the hardware, because it tells the next
person the smallest machine that would do.

---

## 2. The deliverable stack

Twelve deliverables. Each has an owner-date, an acceptance test, and an artifact. D0 through D3 are the
foundation and cannot be skipped or reordered. D4 through D8 are the measurement loop. D9 through D11 are
what separate a farm lab from a man with opinions and a camera.

**Every one of these is triage.** The deliverable is never the most complete answer available; it is the
**cheapest test that changes a decision**. Texture class and an organic-matter band are the lowest fruit on
the tree, and the tree is enormous. Pick the fruit you can reach, weigh it, and let the lab do the rest.

| ID | Deliverable | Artifact | Acceptance test (pass/fail, no adjectives) | Due |
|---|---|---|---|---|
| **D0** | **Base machine, built and verified** | build log, `bench/` results | `rocminfo` reports `gfx1100`; `torch.cuda.is_available()` is `True`; a 10-minute mixed load runs without thermal throttle past 95 °C junction; tokens/s and images/s recorded | week 2 |
| **D1** | **Capture rig and imaging protocol v1** | `rig/` drawings, `PROTOCOL-IMAGING.md` | 10 repeat images of one homogenised sample give < 3% coefficient of variation on mean CIELAB per channel; colour card recovered in every frame; same sample shot on 2 phones normalises to < 5% | week 4 |
| **D2** | **Local reference set, lot A** | `data/ref/`, checksums, lab PDFs | N ≥ 80 samples, 3 images each, every row has: site, depth, date, moisture state, lab values, image ids, checksums; zero blank cells | week 8 |
| **D3** | **Dataset v1 published** | `DATASET.md`, schema, `manifest.jsonl`, archive + DOI | A stranger downloads it, runs `make verify`, and gets our checksum; licence and provenance complete | week 10 |
| **D4** | **Triage model v1** (texture class + organic-matter band) | model card, calibration plot, confusion matrix | Macro-F1 ≥ 0.80 on held-out **sites** (not held-out images); calibration error < 0.10; OOD detector flags > 90% of deliberately bad inputs | week 14 |
| **D5** | **Referral logic and cost model** | `REFERRAL.md`, decision table | Expected cost per correct decision beats "always send to lab" and "never send to lab" on the week-12 holdout; every refusal states why | week 16 |
| **D6** | **Spectral arm** (MIR and/or vis-NIR) | `spectra/`, `MODEL-SPECTRA.md` | Local model beats the public-library transfer baseline on our own loss-on-ignition; RMSE and bias reported | week 22 |
| **D7** | **Feature store from public sources** | `features/`, point-query script | Any coordinate in the two lots returns a documented record from each public source, with the source vintage and the query logged | week 12 |
| **D8** | **Reproducibility harness** | `Makefile`, container, `make check` | Third party reproduces D4's headline number from D3 and the container, one command | week 18 |
| **D9** | **Field validation, lot B** | field log, scorecard | Model from lot A degrades less than the stated tolerance on lot B; degradation quantified, not excused | week 28 |
| **D10** | **Seasonal repeat** (4 visits) | `seasonal/` scorecard | Same protocol, four dates, drift reported per property | week 40 |
| **D11** | **Handoff** | `RUNBOOK.md`, 1-page scorecard | A stranger runs one full cycle from the runbook, unaided, in a day | week 44 |

**The one rule.** No deliverable is accepted on the strength of a photograph, a chart or a paragraph. Each
one has a test that a suspicious neighbour can run, because the point of the test is that you will have
forgotten what you meant next March and the notebook will not defend you.

---

## 3. What "the system" is, in one page

Three tiers of question, three tiers of cost, and the cheap tier earns the right to answer by knowing when
it cannot.

**Tier 1 — triage, pennies per sample.** A smartphone image in a fixed rig, colour card in frame, one
model that returns a texture class and an organic-matter band with a confidence, plus a moisture covariate.
Output is a decision, not a number: *"loam, moderate organic matter, fit for the intended crop without
amendment"*, or *"uncertain — send for texture"*.

Tier 1 exists to pick the lowest hanging fruit and nothing else: three properties a camera can plausibly
see, and a refusal where it cannot. Intelligence gathering is not a sweep of everything knowable; it is
three questions answered cheaply enough to be asked again next season.

**Tier 2 — targeted lab referral, tens of dollars.** Only the test the decision needs. The model's job is
to make the referral surgical: texture only, or loss-on-ignition only, or the full panel because the sample
is out of distribution.

**Tier 3 — spectral and physical ground truth, hundreds of dollars.** Mid-infrared or vis-NIR on a
calibration subset, plus the physical tests the two lots need anyway (aggregate stability, infiltration,
bulk density, penetration resistance). This is what makes Tier 1 honest and is also the data the whole
book is really about.

**What it deliberately does not do.** No numeric pH or NPK to two decimals from a photograph. No
replacement for the lab down the road. No claim to generality beyond USDA zones 3–5 until it is tested
somewhere else, by somebody else, with their own soil.
Classes and intervals, with a refusal path.

---

## 4. Data you must obtain yourself — the part nobody can hand you

This is the irreducible half. Public data tells you what is typical; only your own ground tells you what
is true there. Everything below is measured on **two lots in NW Iowa**, coordinates recorded once and
never published in full.

### 4.1 The soil sampling design

| Item | Quantity | Why this and not more | Unit cost (check today) |
|---|---|---|---|
| Sampling points per lot | 20, on a fixed 4×5 grid with a jitter recorded in the log | 20 gives spatial spread and is still doable in one morning per lot | labour |
| Depth increments | 0–15 cm and 15–30 cm | Topsoil is where the model works; the second increment tests whether it is reading depth or light | labour |
| Composite per point | 5 cores in a 1 m circle, bagged as one | Cores average away a stone; a single core is a lottery ticket | labour |
| Visits per year | 4 (spring thaw, post-plant, mid-summer, post-harvest) | Only repetition separates property from weather | labour |
| Hand texture, in-field | every point, jar test + ribbon | Free, and it catches lab-sample mix-ups | ~$0 |
| **Reference lab set** | **80–120 samples** | Enough to fine-tune a small model; the plan's expensive line | **$35–$75 per sample** |
| Lab package (reference set) | texture by hydrometer, organic matter by loss-on-ignition, pH, EC, Mehlich-3 P and K, CEC | The minimum that supports triage and later spectral calibration | included above |
| **Spectral set** | 40–60 of the reference samples, MIR or vis-NIR | Calibration transfer needs ground truth, not volume | **$25–$60 per sample** |
| Bulk density | one per point, once | Turns concentrations into stocks, which is the only form land value takes | ~$0, own rings |
| Aggregate stability | slake test, every point, twice a year | Cheap, visual, and the best proxy for structure we can afford | ~$0 |
| Infiltration | single-ring, 3 sites per lot per visit | The soil's plumbing; tells you what the camera cannot | ~$0 |
| Moisture | gravimetric on 20 samples per visit, plus a cheap probe | The confounder that breaks image models | ~$0 |
| Penetration resistance | 5 profiles per lot, twice | Compaction is the most common own goal | $0–$200 if buying a penetrometer |

**January spend if you do the lazy version:** 100 samples × $50 = **$5,000**, which is the whole budget for
a number you cannot use yet. **The disciplined version:** 40 samples in the first batch ($2,000), model
trained, then 60 more only where the model is uncertain — which is how the referral logic pays for itself
in its first season.

**Buy ground truth like a man picking fruit, not like a man stocking a pantry.** The first forty samples
are the ones hanging lowest: they answer whether the camera can see texture at all. If it cannot, sixty more
samples would have bought nothing. The constraint — forty samples, one season, one camera — is what forces
the question to be asked in that order.### 4.2 Images

| Item | Quantity | Notes |
|---|---|---|
| Reference sample set | 3 images per sample, two phones, one rig | Third image is for the repeatability statistic; the second phone is for device invariance |
| Moisture states | dry and as-sampled, on 20 samples | Trains the moisture covariate instead of hiding it |
| Colour card | every frame | Non-negotiable; without it, cross-device error eats the model |
| Labelled failure cases | ≥ 50 deliberate bad frames | Wet, shadowed, clumped, card missing — the model must learn to refuse |
| Field photos | 20 per visit, unlabelled | Self-supervised pretraining corpus, free |

### 4.3 Records that make it science

One row per sample, immutable after the visit: site, grid point, depth, date, sampler, moisture state,
image ids, lab submission id, lab result id, checksum, and a free-text note about anything odd. One row
per image: camera, rig height, card position, exposure, and whether it passed the quality gate. A missing
cell is a failed visit, not a rounding error.

---

## 5. What already exists, publicly — data

Confidence column is honest: **confirmed** means a URL was checked at the time of writing; **verify**
means the source is known to exist but the details must be re-checked before building on them.

| Source | What it holds | Use here | Access | Confidence |
|---|---|---|---|---|
| **USDA-NRCS Soil Survey (SSURGO / gSSURGO)** | mapped soil types, texture class, drainage, horizon data at parcel scale | prior for what should be under each grid point; sanity check on lab results | Web Soil Survey, Soil Data Access, `soilDB` R package | confirmed |
| **KSSL (Kellogg Soil Survey Laboratory) library** | reference lab methods and a large mid-infrared spectral library on characterised soils | calibration transfer target for D6 | NRCS lab data pages; bulk via request | confirmed |
| **Open Soil Spectral Library (OSSL)** | thousands of vis-NIR and MIR spectra with wet-chemistry labels, plus published modelling code | the honest baseline your own spectral model must beat | soilspectroscopy.org | verify |
| **ISRIC SoilGrids / OpenLandMap** | global 250 m and finer property maps (texture, organic carbon, pH, bulk density) | coarse prior and a test of whether your two lots look like the map says | maps.isric.org, WCS | confirmed |
| **POLARIS** | 30 m probabilistic soil properties for the continental US | better-grained prior than SoilGrids for Iowa | public release | verify |
| **NEON** | open soil physical, chemical and microbial data from instrumented sites, with protocols | methods to copy; microbial reference | data.neoninc.org | confirmed |
| **USDA-NASS Cropland Data Layer** | annual crop cover at 30 m | what was grown where, and thus what management history to expect | nass.usda.gov | confirmed |
| **NOAA GHCN / Iowa Mesonet** | daily station weather, decades deep | frost dates, growing-degree days, drought years **that happened** | ncei.noaa.gov, mesonet.agron.iastate.edu | confirmed |
| **MGnify, NCBI SRA, JGI IMG/M** | public metagenomes and amplicon runs | microbiome reference and pipelines if the molecular arm is revived | ebi.ac.uk/metagenomics | confirmed |
| **UNITE, SILVA** | curated ITS and 16S reference databases | taxonomic assignment | unite.ut.ee, arb-silva.de | confirmed |
| **MycoCosm** | fungal genomes | white-rot and mycorrhizal reference | mycocosm.jgi.doe.gov | confirmed |
| **Open soil image patch sets** (texture patches, 224×224) | labelled texture patches for pretraining | pretraining only; your own ground provides truth | check licence before use | verify |
| **County and state records** | parcel history, drainage tile maps, old aerial photos, well logs | the archaeology of a reclaimed lot; often the only record of what was dumped there | county recorder, NRCS field office | confirmed |

**How to use public data without fooling yourself.** Public maps are priors, not measurements. Every
public value that enters the feature store is stamped with source, vintage, resolution and the query that
produced it, and none of them is allowed into the training set as a label. A model trained on SoilGrids
learns SoilGrids.

---

**Most of the intelligence you need is already lying on the ground.** You are not going to out-collect the
USDA, and you should not try; the county soil survey, the KSSL spectra and the public maps are fruit that
somebody else already picked, and the cheap move is to use them as priors and spend your own money only on
what is true of *your* two lots.## 6. What already exists, publicly — models

| Model | What it is | Use here | Confidence |
|---|---|---|---|
| **ConvNeXt / ViT / MobileViT / TinyViT backbones** | ImageNet weights, mature, small | fine-tune for texture and organic-matter bands; MobileViT for the phone | confirmed |
| **SAM 2 and Cellpose / StarDist** | segmentation, general and microscopy | aggregates, roots, pore outlines; micro-CT if it comes | confirmed |
| **Prithvi (NASA/IBM geospatial foundation model)** | pretrained on multi-temporal satellite imagery, 100M-class variants and larger 2.0 releases | embeddings for landscape context; fine-tuning examples published | confirmed |
| **Clay foundation model** | open geospatial embeddings model | alternative embedding source; compare, do not marry | verify |
| **DOFA / Scale-MAE / SatMAE** | remote-sensing pretraining families | only if the satellite arm earns its keep | verify |
| **TerraMind (ESA/IBM, 2025)** | multimodal Earth-observation foundation model | watch, do not depend on | verify |
| **`soilDB`, `aqp`, `sharpshootR` (R)** | SSURGO/NASIS queries and soil analysis | D7's plumbing; use what exists | confirmed |
| **`prospectr`, `signal`, `mdatools` (R), `pybaselines`, `specio` (Python)** | spectral preprocessing, calibration transfer | D6 | confirmed |
| **`soiltexture` (R)** | texture triangle and class conversion | keeps class definitions consistent | confirmed |
| **llama.cpp / vLLM (ROCm builds)** | local inference | agent work on the machine without cloud | confirmed |
| **Open-weight LLMs (DeepSeek, Qwen, GLM families)** | local reasoning engine | the agent that drafts protocols and reads papers | confirmed |

**The rule for models.** Every model used is recorded with version, weights hash, licence and the date
pulled. A number produced by a model whose version cannot be named is a rumour.

---

## 7. ROCm: the machine, configured and provable

**The card.** A Radeon RX 7900 XTX, `gfx1100`, RDNA3, 24 GB, officially supported by ROCm. It has no
matrix cores: expect roughly a third of a comparable NVIDIA card on FP16 matmul, which is irrelevant here
because the models are small and the bottleneck is data collection. It is also not an NVIDIA RTX card —
ROCm is AMD's stack, and this section is written for the AMD path. If a CUDA card is ever added, the
Python stays the same but the toolchain forks.

**Distribution reality.** ROCm officially targets Ubuntu and RHEL. Arch is not supported, which does not
mean it does not work; it means you own the breakage. Two routes:

1. **Arch packages (preferred on this machine).** `rocm-hip-sdk`, `rocm-opencl-runtime`, `rocminfo`,
   `rocm-smi-lib`, `hipblas`, `miopen-hip`, plus a ROCm build of PyTorch from the AUR or the wheels
   below. Fast, integrates with the rest of the system, breaks on ROCm major bumps.
2. **Container (preferred for reproducibility).** AMD's ROCm PyTorch images, datasets and code mounted
   from the host. The host only needs the kernel driver and `render`/`video` group membership. This is
   the route D8's `make check` should use, because a container is the only way "it worked in March" is
   still true in November.

**Sequence, in order, each step verified before the next.**

```bash
# 1. the driver sees it
lspci -nn | grep -i vga          # expect AMD Navi 31 [Radeon RX 7900 XT/XTX]
dmesg | grep -i amdgpu | tail   # amdgpu loaded, no ring timeouts

# 2. membership (log out and back in afterwards)
sudo usermod -aG render,video "$USER"

# 3. the ROCm stack answers
rocminfo | grep -m1 -A2 gfx      # must print gfx1100
rocm-smi                         # junction temp, power, clocks
clinfo | grep -i "device name"  # OpenCL path (Mesa vs ROCm conflict is the usual failure)

# 4. the framework agrees
python3 -c "import torch; print(torch.__version__, torch.cuda.is_available(), torch.cuda.get_device_name(0))"
python3 -c "import torch; x=torch.randn(4096,4096,device='cuda',dtype=torch.float16); print((x@x).sum().item())"

# 5. watch it under load
watch -n1 'rocm-smi --showtemp --showpower --showuse'
```

**PyTorch at a pinned ROCm.** Wheels: `pip install torch torchvision --index-url
https://download.pytorch.org/whl/rocm6.2` (substitute the current ROCm the host ships). Do not mix a host
ROCm from one major version with wheels built for another; that mismatch produces silent numerical
nonsense or a loader error, and it is the single most common ROCm complaint.

**Do not set `HSA_OVERRIDE_GFX_VERSION`.** It is the workaround for unsupported cards; `gfx1100` is
supported, and the override is how people end up with wrong results and no error.

**Local inference.** `llama.cpp` with the HIP backend (`-DGGML_HIPBLAS=ON -DAMDGPU_TARGETS=gfx1100`), then
record tokens/s in `bench/`. This is the number that tells you whether agent work stays local.

**The stack is chosen for cost per useful hour, not for a benchmark table.** A container that works in
November is worth more than a hand-tuned host that is 6% faster in March and broken after the next ROCm
bump.**Monitoring and power.** `rocm-smi`, `amdgpu_top`, and the kernel's hwmon. Enable a temperature-aware
watchdog: if junction temperature exceeds 100 °C or the GPU disappears from `rocm-smi` during a run, the
job stops rather than cooking. Record idle and load wattage once, because a machine that costs $40 a month
in electricity is part of the budget.

**Known failure modes, with the fix.**

| Symptom | Cause | Fix |
|---|---|---|
| `rocminfo` fine, PyTorch `False` | wheel/ROCm version mismatch | match wheels to host ROCm, or use the container |
| First training step takes minutes | MIOpen compiling kernels | warm the cache; `MIOPEN_FIND_MODE=FAST` for development only |
| Random wrong results | `HSA_OVERRIDE_GFX_VERSION` set, or FP16 on an unstable clock | unset it; cap clocks; verify against CPU for one batch |
| GPU drops under load | cabling, not capacity — 1,200 W is ample | two separate 8-pin cables, no adapters, reseat the card |
| Mesa OpenCL shadows ROCm | both installed | pick one path; ROCm's runtime first in `OCL_ICD_VENDORS` |

---

## 8. The build: what to buy, and why that and not the other thing

**Already owned and settled:** the **RX 7900 XTX** (335–355 W, 2× 8-pin, triple-slot in most partner
cards) and an **ASUS TUF Gaming 1200 W 80+ Gold** power supply with the full cable set. Nothing below is
contingent on buying a PSU.

**The PSU is not the constraint, and that is worth saying plainly.** 1,200 W against a 355 W GPU and a
120–170 W CPU leaves roughly 600 W of headroom, which covers the transient spikes that make a 7900 XTX
misbehave on smaller units. Two rules only: **feed the card from two separate 8-pin cables, never one
daisy-chained pair**, and **do not use adapters** — the cables that came in the box are the cables to use.
If a run ever drops the GPU under load, the cause to suspect is a shared rail or a loose connector, not
capacity.

*Caveat on the record:* ASUS ships more than one 1,200 W TUF unit, and the 12V-2x6 inventory differs
between them. Nothing in this plan needs that connector — the 7900 XTX takes 8-pin — so the only thing to
confirm on the box is that two 8-pin PCIe cables are present, which is the standard case at this wattage.

### 8.1 The core, and why

| Part | Pick | Bang-for-buck reasoning | Alternatives | Street price, 2026-12-05 (verify) |
|---|---|---|---|---|
| **CPU** | Ryzen 9 9900X (12C/24T, 120 W) or 7950X (16C/32T) if the price is right | Training feeds a GPU from CPU-side decoding and augmentation; 12 fast cores is the knee of the curve. X3D parts cost more for cache that a training loop does not use | 9950X for the last 15%; 9700X if budget-bound | $400–$520 (9900X); $450–$600 (7950X) |
| **Motherboard** | B650E or X670E, ATX, one PCIe 5.0/4.0 x16 slot wired from the CPU, 2+ M.2 slots, **Above 4G Decoding and Resizable BAR exposed in BIOS** | The GPU needs x16 from the CPU, not a chipset lane. Two NVMe slots keeps data and OS apart. Exposed 4G/RBAR matters for ROCm stability | ASUS ProArt X670E-Creator (IO), ASRock B650E Taichi, MSI MAG X670E Tomahawk | $220–$340 (B650E); $450–$520 (ProArt X670E) |
| **RAM** | 2 × 32 GB DDR5-6000 CL30 (64 GB) | Two sticks, not four: AM5 is far more stable at 6000 with two DIMMs. 64 GB holds a spectral pipeline and the OS comfortably | 2 × 48 GB (96 GB) is the sweet spot for headroom — see §8.1a | $220–$380 for 2×32 GB — rising; 2×48 GB $380–$600 |
| **Storage** | 1 TB NVMe Gen4 (OS) + 2–4 TB NVMe Gen4 (data/scratch) | Random-read of image patches saturates before the GPU does. Datasets are small; scratch and checkpoints are not | single 4 TB if slots are scarce | $80–$130 (1 TB Gen4); $260–$420 (4 TB Gen4) |
| **Cooling (CPU)** | 360 mm AIO (Arctic Liquid Freezer III class) **or** a large dual-tower air cooler | A 7900 XTX dumps 355 W into the case; a CPU air cooler that recirculates that is a space heater. Air is fine only with strong case airflow | Peerless Assassin-class air if the case is a mesh tower | $110–$150 (360 AIO); $45–$70 (dual-tower air) |
| **Case** | Mesh front, 3 × 140 mm intake, room for a 360 rad, ≥ 400 mm GPU clearance | The GPU is the thermal problem, not the CPU. Mesh and three intakes solve it for $100 | Fractal Meshify/Torrent class, Lian Li Lancool class | $100–$170 (mesh mid-tower) |
| **PSU** | **owned: ASUS TUF Gaming 1200 W Gold, full cabling** | 655+ W of headroom against a 355 W card; two separate 8-pin cables cover the transients that smaller units choke on | buy nothing | $0 — owned |
| **Extras** | 2.5 GbE (usually on board), a cheap UPS if the grid is rural | One bad outage during a 6-hour training run costs more than the UPS | — | $0–$120 (UPS, if wanted) |

> **REVIEW THE BUILD BEFORE YOU ORDER ANYTHING.** The numbers in the fifth column are approximate and
> roughly current, not quotes — and the parts below are a starting configuration, not a shopping list. Walk
> the checklist in §8.1b before a single box arrives, because returns cost more time than reviews, and one
> wrong part turns a weekend build into a month of waiting.

**The ranges are approximate on purpose.** Retailers answer this machine with `403` and the search engines
serve challenge pages, so nothing here is a live quote; memory and flash prices have been climbing, and a
64 GB kit that was $200 two years ago is not $200 now. Treat every figure as ±20% and price the build the
same week you buy it. If the total lands above the top of the range, buy less storage rather than slower
silicon.

### 8.1a Memory: capacity, sticks, and the honest ceiling

**Is 64 GB enough? Yes, for everything in §2.** The models are small (5–25 M parameters, 224–384 px
patches), the datasets are tens of thousands of images, not millions, and the GPU holds the working set.
Sixty-four gigabytes holds the operating system, a spectral matrix, a cached image set and six DataLoader
workers without swapping.

**What actually eats RAM, in order:** cached decoded images across workers; mid-infrared spectra once you
start doing calibration transfer on thousands of rows; micro-CT volumes if that arm is ever revived (a
512³ volume is a quarter gigabyte each, and augmentation multiplies it); and a local language model, where a
30 B model at 4-bit wants about 20 GB before anything else runs. None of those four is in the first year.

**Why two sticks and not four.** AM5 is dual channel. Four DIMMs means two per channel, which loads the
memory controller, forces lower speeds and makes memory training fragile — the classic "fine for a week,
then a random crash under load." Two sticks at 6000 CL30 is the configuration the platform was designed
for. This is one of the few places where less is faster.

**Why not two 96 GB sticks.** Because there is no such consumer part. 96 GB on AM5 is reached as
**2 × 48 GB**; 96 GB modules are registered or multiplexed server DIMMs and do not go in a desktop board.
Anyone quoting a 2 × 96 GB desktop build is quoting a different platform.

**Why not two 64 GB sticks (128 GB).** Three reasons, in order of importance:

1. **Support is conditional.** 64 GB unbuffered DIMMs need a recent AGESA and a board whose QVL lists
   them. It works on many current AM5 boards and fails on others, and the failure is not a clean no-boot —
   it is instability under load, which is the worst kind.
2. **Cost per gigabyte is worse.** The high-density sticks carry a premium for capacity this work does not
   use in year one.
3. **Speed falls.** Large-capacity dual-rank kits commonly settle at 5200–5600 rather than 6000, and memory
   bandwidth is what feeds the CPU-side augmentation loop.

**If you want headroom, buy 2 × 48 GB.** Same two-stick discipline, better price per gigabyte, inside the
platform's supported envelope, and 96 GB covers the spectral pipeline and a local model at the same time.
The money not spent on 128 GB buys the second NVMe, which is the bottleneck you will actually hit.

**ECC: not for this machine, and here is the honest reasoning.** Error-correcting memory matters when a
flipped bit silently corrupts a result someone else will rely on. This is a farm lab: the numbers get
checked against a jar of soil and a lab invoice, they are repeated next season, and a wrong answer shows up
as a bad crop decision long before it shows up as a retraction. The cost of ECC here is a workstation
platform, registered DIMMs and a case of its own. That money buys more ground truth, and better ground truth
buys more accuracy than ECC ever will. Recorded as a decision, not an oversight — and if this ever starts
producing numbers that other people depend on, the decision reverses.

### 8.1b Before you order: the six checks

| Check | Why it bites if you skip it |
|---|---|
| **Board BIOS supports the CPU out of the box** | A board flashed for an older AGESA will not post a newer chip, and many boards cannot flash without a CPU |
| **RAM kit is on the board's QVL at the speed you intend** | 6000 CL30 on a 2-DIMM kit is usually fine; "usually" is not a guarantee, and the failure is instability under load, not a won't-boot |
| **GPU length and slot thickness fit the case** | 7900 XTX partner cards run 320–345 mm and three slots; a mid-tower that "supports 360 mm" often means with the front fans removed |
| **Cooler clears the RAM and the GPU backplate** | A 360 rad in the top is the safe answer; a 170 mm air cooler over tall DIMMs is not |
| **PSU cables reach, separately** | Two separate 8-pin PCIe cables, no daisy-chain, no adapters; measure the run in the case you actually buy |
| **M.2 slots are not shared with the x16 slot** | On some boards populating the second M.2 drops the GPU to x8, which halves memory bandwidth to the card |

**Only then order**, in one go if you can: the build is a system, and a machine assembled over three months is
a machine whose D0 date keeps moving.

**Rough money, excluding GPU and PSU (both owned):** CPU $350–$550, board $200–$350, RAM $180–$260, storage $180–$320,
cooler $60–$130, case $90–$150. **Total $1,060–$1,760.** Prices move; the *criteria* are the deliverable,
the numbers are today's.

### 8.2 BIOS settings that matter, in order

1. **Above 4G Decoding: Enabled. Resizable BAR: Enabled.** ROCm allocates large buffers; without these the
   driver falls back or fails.
2. **EXPO off until the machine is proven.** Run at JEDEC for the first week, then enable EXPO and re-test.
   Half of all "random crash under load" stories are memory training.
3. **IOMMU: Auto/Enabled**, and leave SVM alone unless running VMs.
4. **Fan curve: aggressive above 70 °C**, because the GPU's heat is the case's problem.
5. **No overclocking of anything, ever, on a machine that produces numbers.** A 3% faster run is not worth
   a corrupted result.

### 8.3 First-boot verification, in the order that catches failures

```bash
# thermal
sensors | grep -E "Tctl|edge|junction"
# memory, 1 hour before trusting anything
command -v memtester && sudo memtester 48G 1
# storage
sudo smartctl -a /dev/nvme0 | head -20
# GPU stability, 10 minutes
python3 - <<'PY'
import torch, time
a = torch.randn(8192, 8192, device="cuda", dtype=torch.float16)
t = time.time()
for _ in range(200): b = a @ a
torch.cuda.synchronize()
print(f"{200/(time.time()-t):.1f} matmuls/s")
PY
# and record it
mkdir -p bench && date > bench/D0-first-boot.txt
```

**Write the numbers down.** D0 is not "the machine boots." D0 is a file with a date, a kernel version, a
PyTorch version, a matmul rate, a tokens/s figure and a junction temperature in it.

**And record the ceiling while you are at it.** The bench file should say where this machine stops: the
largest image batch that fits in 24 GB, the biggest model that trains overnight, the dataset that no longer
fits. That paragraph is the most valuable page in the build section, because it is the only honest answer to
"what would the next machine have to be?

---

## 9. Budget, with the GPU already in hand

| Line | Lean | Notes |
|---|---|---|
| Core build (CPU, board, RAM, storage, cooler, case) | $1,060–$1,760 | §8.1 |
| Imaging rig (hood, LED panel, colour cards, mounts) | $200–$400 | two rigs; the highest-ROI money in the project |
| Reference lab, first batch (40 samples × $50) | $2,000 | trains the first model; later batches only where uncertain |
| Spectral subset (30 samples × $40) | $1,200 | the honest route to D6 |
| Probes (moisture, EC, pH) + penetrometer | $200–$400 | moisture is the covariate that saves the model |
| Lab consumables, bags, rings, stakes, ladder | $100–$200 | |
| **Total, year one** | **$4,760–$5,960** | excluding GPU and PSU, both already owned |

**What to spend last, not first.****The budget is the instrument, not an apology.** A number of this size forces the order of work: ground
truth before capacity, rig before GPU, one lot before two. Bang per buck is not a slogan about being cheap;
it is a method for finding out which dollar was actually doing the work. A bigger GPU. The 7900 XTX is already more than the data justifies.
Money goes into the rig and the ground truth, which is where a cheap camera gets its accuracy.

---

## 10. Risks, and what would tell you early

| Risk | Early signal | Response |
|---|---|---|
| Moisture confound dominates the model | class confusions track the wet/dry labels | add moisture output, restrict to a state, or add the probe |
| Two lots are not enough to generalise | lot B degrades past tolerance at D9 | publish the limit; do not pretend; add a third site |
| Lab cost runs away | first batch exceeds $60/sample at n=40 | cut to texture + organic matter only; skip the nutrient panel |
| ROCm breaks on an update | `torch.cuda.is_available()` false after upgrade | container route; pin versions; never upgrade mid-experiment |
| The card throttles | junction > 95 °C under load | case airflow, undervolt, cap power 10% |
| The build never finishes | parts arriving over months | buy the whole core at once, or borrow a machine for D1–D3 |
| Deliverables become documentation | no artifact with a date | the D-table is the schedule; a deliverable without a test is deleted |

---

## 11. The first ninety days, dated

| Weeks | What exists at the end |
|---|---|
| 1–2 | Core build complete on the owned PSU, cable routing checked, D0 bench file written |
| 3–4 | Rig built, protocol written, D1 repeatability proven on one sample |
| 5–8 | 20 grid points on lot A sampled, 40 samples at the lab, D2 complete |
| 9–10 | D3 published with checksums and a stranger's verification |
| 11–12 | D7 feature store querying both lots from SSURGO and SoilGrids |
| 13–14 | D4 triage model, macro-F1 and calibration reported honestly |
| 15–16 | D5 referral logic; the first season's lab spend, cut |

If week 14 arrives with no model, the failure is upstream and the answer is not a bigger model. It is
week 5's sampling sheet, or week 3's rig, or week 1's build log.

---

## 12. Bottom line

*If a skimmer reads one paragraph of this document, it should be this one.*

**A farm lab picks the lowest hanging fruit with the cheapest machine that can reach it, writes down where
that machine stopped, and hands the next person a smaller bill.** The three questions are texture, organic
matter and structure, and the fourth answer is "I do not know, send it to the lab." The GPU is already more
compute than the data justifies, which is the correct amount: enough to stop thinking about compute, not
enough to stop thinking about the constraint. Nothing enters the box because it is impressive. That is the
whole method, and everything above is bookkeeping for it.

**Build the machine once, to spec, and write its numbers down. Photograph soil in a box with a colour card,
every time, forever. Buy ground truth where it decides something, and never anywhere else. Publish the
dataset so a stranger can check it, and publish the model card so a stranger can break it.**

**Bang per buck is the discipline, and triage is the product.** Six properties would be a research
programme; three, plus a refusal, is a tool a farmer can run in a season. The constrained machine is not the
short version of a bigger plan; it is the only honest way to learn where the limits are — and the limits are
the findings.The card you already own is enough. What is scarce is not compute; it is the sample you did not take, the
card you did not put in frame, and the checksum you did not write down.
