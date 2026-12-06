> **THE POINT.** **What could be learned with from a simple lab with a $10,000 budget, maybe one farm lab, two or three or five plots, and a machine that teaches us how to look at soil.**
> About **$5,000 of that ceiling belongs to the desktop workstation build and its integration**; the rest buys ground truth with rentable compute and "standing on the shoulders of giants" who are already doing things in this area including in things like imaging discipline maximimizing the value from rentable CUDA bursts. The desktop envelope is a like an expensive toy, the $10,000 is not really a spending target -- much of the bang can be obtained for one tenth of the buck or even less.

> The deliverable we seek is a modicum of competence from practical experience, not a product to be sold or advocated ... we want better ability to gather soil images systematically, compare them, to learn what a camera can and cannot tell you, and know exactly what the next dollar would buy ... there's still noting wrong with just using a notebook and a pencil. Everything below is in service of that, and nothing here is a purchase to be proud of. The "toys" are cheap in comparison to other toys we could buy, so we are buying **bang per buck and lessons per dollar**, not some form of nerd magnet.
>
> **The constrained build is the instrument.** A tight budget is not a compromise — it is how you find the
> exact nature of the constraints. Which property, at which resolution, over how many samples, needs how much
> memory, how much storage, how many hours. That knowledge outlives the hardware.

---

## 0. What we are actually trying to learn

Not "build a soil analysis system." Three questions, each answerable in a season with a smartphone:

1. **What can a smartphone image actually tell you about soil?** Texture class (sand, silt, clay)? Organic
   matter band (low / medium / high)? Structural condition? Where does it stop?
2. **What does the same soil look like across a season, across a plot, across two plots?** Is the variation
   between two samples taken ten feet apart larger than the variation between two different soils? If you do
   not know that, you do not know what you are measuring.
3. **What is the smallest honest model that answers a question?** And at what point does adding more
   parameters, more images, or more compute stop buying anything?

**The deliverable is knowing the answers to those three questions on our own ground**, with a pipeline that
can be repeated next year, and a written account of what failed and why.

---

## 1. The system in one page

```
     two phones, two plots, four seasons
                  |
      [fixed dark box + colour card]          D1: the rig
                  |
          soil images on NVMe                 D2: the raw library
                  |
       labels from the lab (40-120)           D3: ground truth
                  |
     baseline models (public, pretrained)     D4: comparison runs
                  |
        small model, held-out by site         D5: honest scorecard
                  |
       "confident / uncertain / refuse"       D6: referral logic
                  |
     an afternoon's analysis, written down    D7: the deliverable
```

**Triage, not diagnosis.** The output is never "this soil is 3.2% organic matter." It is "loam, moderate
organic matter, no amendment needed for this crop" or "uncertain, send for a hydrometer test" or "image
unusable, retake it." The cheap tier's job is to **pick the lowest hanging fruit** and to know when it has
stopped being able to.

---

## 2. Alternatives to the desktop build — the whole point of looking

The desktop is the most expensive way to buy a lesson. It may also be the right answer eventually, but it is
the wrong answer until we have learned anything. Evaluate alternatives **on cost per usable dataset and per
finished experiment**, not on a benchmark table.

| Alternative | Cash outlay | Capability for soil-image triage | Verdict |
|---|---|---|---|
| **A1. Do nothing yet — public data, any laptop** | $0 | Download OSSL, SSURGO, public patch sets. Run baseline models on the CPU. Learn the data formats and what a soil spectrum looks like | **Start here. It is free and it teaches the vocabulary.** |
| **A2. Older Windows 11 desktop + NVIDIA RTX 3080 10 GB, WSL2** | $0–$800 for RAM, SSD or cooling if needed | WSL2 Ubuntu or Docker for CUDA experiments, with no OS or GPU purchase | **Use for trial-and-error before buying anything else.** Check WSL2 GPU passthrough first |
| **A3. New AMD ROCm desktop** | $2,000–$3,000 core, excluding the owned 7900 XTX and 1200 W PSU | Full local training of small ViTs, 24 GB, local inference, no data leaving the shop | **The canonical local lab machine once the pipeline exists; not a prerequisite for starting** |
| **A4. Rent NVIDIA/CUDA GPU hours** | ~$0.30–$1.00/hr, so $50–$400 across the season | Any model size, zero maintenance, pay only when running experiments | **For bursts and sweeps the 3080 cannot hold.** Snapshot the work and terminate the instance after each run |
| **A5. Buy a used older GPU locally** | $150–$600 | RTX 3090 / 4090 used, or an older Radeon with 16 GB+ | CUDA ecosystem if you pick NVIDIA; a real choice if you want local and cheap |
| **A6. CPU only, deliberately** | $0 extra | Fine-tune a 5–25 M parameter model on a laptop CPU overnight. Inference on the phone is free anyway | **Underrated. Most of the first year needs no GPU at all** |
| **A7. Cloud notebook (Colab Pro / RunPod spot / Vast.ai)** | ~$50–$200 | Same as A4 but with the environment prebuilt | Good for learning the tools; a real bill if you leave it running |
| **A8. No model at all — classical image analysis** | $0 | Colour histograms, texture descriptors, simple classifiers (scikit-learn) | **Required baseline. Any deep model that cannot beat this is a waste** |

**The honest order.** A1 first (free), A8 alongside (the baseline), then A2 on the existing Windows/3080 machine
for trial-and-error. A4/A7 covers bursts and larger sweeps. A3 becomes the canonical local lab machine when
local experiments are weekly and the desktop's idle hours would cost more than its parts.

**The question to ask before buying anything: what did I learn last month?** If the answer is "nothing, I was
waiting for the parts," that is the most expensive sentence in the build.

---

## 3. Two plots, one protocol, systematic image collection

The whole point is a **repeatable process**, not a big dataset. A thousand photos of random soil is noise. Two
hundred photos taken the same way on a grid is a dataset.

### 3.1 The two sites

- **Backyard (two NW Iowa lots).** Reclaimed fill: anthroposol, variable depth, variable debris, close to the
  house. 20 grid points on a fixed 4×5 layout, numbered, marked with stakes.
- **Community garden plot.** Managed soil: tilled, amended, cultivated. 12–16 grid points, numbered, with
  permission in writing from whoever runs it. This is your out-of-distribution test: if the model trained on
  reclaimed fill works on managed garden soil, something real was learned.

**Why two plots and not twenty.** Two is enough to prove whether the model generalises or just memorised the
fill. Twenty is how you end up with a beautiful image library and no usable answer.

### 3.2 The rig — the highest-value $200 in the project

A smartphone on its own is a camera that produces *unrepeatable* images. The rig is what makes them data.

| Component | Why it is not optional |
|---|---|
| Fixed dark box / collapsible hood, matte interior | kills ambient light variation, which is the dominant error source |
| Phone mount at constant height, perpendicular to the sample | geometry is a measurement, not a preference |
| Diffused LED side panels, no flash | shadows and specular highlights are what a model learns instead of soil |
| **Colour reference card in every frame** | non-negotiable; it is what lets images from two different phones be compared |
| A scoop and a 1 cm depth marker | samples must come from the same depth to be comparable |
| A matte backing board and a small levelling card | a 2° tilt is a texture artifact |

Cost: $150–$400 for two rigs, one for each site. This money beats a faster GPU every time.

### 3.3 The protocol, in twelve steps

1. Stake the grid once and number the stakes. Photograph the grid from above once.
2. Sample at the stake, 0–15 cm, five small cores in a 1 m circle, mixed in a bag.
3. Record site, stake, depth, date, weather, and one sentence about what you see.
4. Fill one lab sample bag for the reference subset; photograph the rest.
5. Spread a thin layer on the backing board, level it, place the colour card.
6. Shoot **three frames** in the rig, same sample, same light. Frame 3 is your repeatability statistic.
7. Repeat with the second phone, once.
8. Photograph the sample as-sampled (moist) and, on 20% of points, after surface drying.
9. Log the lab test for the subset: texture by hydrometer, organic matter by loss-on-ignition, pH, EC.
10. Rename files by site-point-depth-date-phone, and never by hand afterwards.
11. Write the manifest: one row per image, checksum per file.
12. Shoot 50 deliberate **failure cases**: too wet, too dark, card missing, clumped, out of focus. These are the
    examples that teach the model to refuse.

### 3.4 The sampling calendar

Four visits per year: spring thaw, post-planting, mid-summer, post-harvest. Same grid, same rig, same protocol.
Two plots × 20 + 16 points × 3 frames × 2 phones × 4 visits = **~1,700 images a year**. That is the entire
annual data budget, and it is the right size for learning rather than for pretending.

---

## 4. What data you must produce yourself, and what is free

### 4.1 Your own ground truth

| Item | Quantity | Why | Cost |
|---|---|---|---|
| Lab reference set, first batch | **40 samples** across both plots | enough to fine-tune a small model; the single largest honest expense | $35–$75/sample, so **$1,400–$3,000** |
| Lab package | texture by hydrometer, organic matter by LOI, pH, EC | the minimum for triage; skip the nutrient panel | included above |
| Second lab batch | 60 more, only where the model is uncertain | bought by the referral logic, not by habit | only if earned |
| Hand texture (jar + ribbon) | every point, every visit | free, and it catches lab-sample mix-ups | $0 |
| Slake test (aggregate stability) | 3 points per plot, twice | cheap, visual, and it is structure rather than colour | $0 |
| Gravimetric moisture | 20 samples per visit | the confounder that breaks image models | $0 |
| Bulk density rings | one per grid point, once | turns concentrations into stocks | $0 (own rings) |
| Infiltration, single ring | 3 per plot per visit | the plumbing; the camera cannot see it | $0 |
| Spectral subset (MIR or vis-NIR) | 30 of the 40 reference samples | what makes calibration transfer possible | $25–$60/sample if outsourced |

**The cheap rule: buy ground truth like a man picking fruit, not like a man stocking a pantry.** Forty samples
answers "can a camera see texture?" If the answer is no, sixty more would have bought nothing.

### 4.2 Public data, with what each one is for

| Source | Use here | Confidence |
|---|---|---|
| **USDA-NRCS SSURGO / gSSURGO** | mapped soil type, texture class, horizon data at the parcel scale — a prior for each grid point | confirmed |
| **KSSL mid-infrared spectral library** | reference spectra on characterised soils; calibration transfer target | confirmed |
| **Open Soil Spectral Library (OSSL)** | vis-NIR and MIR spectra with wet-chemistry labels and published code — the baseline your model must beat | verify |
| **SoilGrids / OpenLandMap** | global property maps at 250 m: texture, organic carbon, pH, bulk density | confirmed |
| **POLARIS** | 30 m probabilistic properties for the continental US | verify |
| **NEON** | open soil physical, chemical and microbial data, with protocols to copy | confirmed |
| **NASS Cropland Data Layer** | annual crop cover at 30 m — what was grown there | confirmed |
| **NOAA GHCN / Iowa Mesonet** | station weather: frost dates, growing-degree days, drought years **that happened** | confirmed |
| **Public soil texture patch sets (224×224)** | pretraining corpus for small CNNs — check the licence before use | verify |
| **County and NRCS records** | parcel history, drainage tile maps, aerial photos, well logs — the archaeology of reclaimed fill | confirmed |
| **MycoCosm, UNITE, SILVA** | fungal genomes and curated ITS/16S references, if the biology arm is revived | confirmed |
| **MGnify, NCBI SRA, JGI IMG/M** | public metagenomes | confirmed |

**Rule for public data: priors, never labels.** A model trained on SoilGrids learns SoilGrids. Every public
value enters the feature store stamped with source, vintage, resolution and query — and is never allowed to be
the ground truth for a sample you could have measured.

### 4.3 Public models

| Family | Role | Note |
|---|---|---|
| ConvNeXt / ViT / MobileViT / TinyViT backbones | fine-tune for texture and organic-matter bands; MobileViT for the phone | small enough to run anywhere |
| SAM 2, Cellpose, StarDist | segmentation: aggregates, roots, pore outlines | use if the structural arm earns it |
| Prithvi (NASA/IBM) | geospatial embeddings for landscape context | satellite, not soil |
| Clay, DOFA, Scale-MAE, TerraMind | alternative geospatial embeddings | compare, do not marry |
| `soilDB`, `aqp` (R) | SSURGO/NASIS queries | plumbing for the feature store |
| `prospectr`, `signal`, `specio` | spectral preprocessing and calibration transfer | D6 |
| `scikit-learn`, OpenCV | the classical baseline in §6 | free and fast |
| `llama.cpp` (HIP backend), open-weight LLMs (DeepSeek, Qwen, GLM) | local agent that drafts protocols and reads papers | runs on the 7900 XTX |

Every model used is recorded with version, weights hash, licence and pull date. A number from a model whose
version cannot be named is a rumour.

---

## 5. The machines: Ubuntu/ROCm, WSL2/CUDA, and rented CUDA

**Three execution environments, three jobs, one experiment protocol.** The AMD Ubuntu machine is the canonical
lab and data store; the older Windows 11/RTX 3080 machine is for trial-and-error through WSL2 and Ubuntu
containers; rented NVIDIA/CUDA instances handle bursts and sweeps. **ROCm belongs on the AMD Ubuntu host, CUDA
belongs on the 3080 and in the cloud. Do not try to make either stack serve the other's card.**

**Ubuntu 24.04 LTS on the AMD build, not Arch and not Omarchy.** The reason is boring and correct: ROCm targets Ubuntu and RHEL
officially, and the soil tooling (TensorFlow, PyTorch, spectral libraries, R packages) is best-documented
there. Omarchy is the desktop you use for agent work; this machine is a **measurement instrument**, and an
instrument should be boring, documented and easy to put back together after an update.

### 5.1 The base install

```bash
# OS and driver
lspci -nn | grep -i vga                 # Navi 31, the 7900 XTX
sudo apt update && sudo apt install -y \
    build-essential git curl wget python3 python3-venv python3-pip \
    python3-dev libopenblas-dev libjpeg-dev libpng-dev \
    rocm-dev rocminfo rocm-smi
# Python environment, isolated from the system
python3 -m venv ~/venvs/soil && source ~/venvs/soil/bin/activate
pip install -U pip wheel setuptools
pip install torch torchvision --index-url https://download.pytorch.org/whl/rocm6.2
pip install numpy pandas scipy scikit-learn scikit-image opencv-python-headless \
    matplotlib pillow rawpy imageio rasterio rioxarray xarray geopandas \
    shapely fiona pyproj requests pyyaml rich typer jupyterlab
# optional, if the R arm is wanted
# sudo apt install r-base r-base-dev && Rscript -e 'install.packages(c("soilDB","aqp","prospectr"))'
```

### 5.2 herdr + pi, on Ubuntu

herdr and pi are the harness the agent runs in, not part of the imaging stack. Install them once, point them
at OpenRouter, and let the agent read papers, draft protocols, write the manifest, and run the analysis.

```bash
# verify before anything else
source ~/venvs/soil/bin/activate
python3 - <<'PY'
import torch
print("torch:", torch.__version__)
print("cuda available:", torch.cuda.is_available())
if torch.cuda.is_available():
    print("device:", torch.cuda.get_device_name(0))
    x = torch.randn(4096, 4096, device="cuda", dtype=torch.float16)
    print("matmul sum:", float((x @ x).sum()))
PY
rocminfo | grep -m1 -A2 gfx1100
```

**Why a pythonic environment rather than an app.** The work is: download a dataset, inspect ten images, fit a
baseline, read a confusion matrix, change a variable, run it again. That is a REPL, a notebook and a manifest
file. It is not an application you install and then forget how to open.

### 5.3 Storage and layout

```
soil/
  raw/            # original images, never edited after capture
  labels/         # lab results, one JSON per sample, with the lab PDF id
  manifest.jsonl  # one row per image: site, stake, depth, date, phone, rig, checksum
  splits/         # train/val/test by grid point, never by image
  features/       # public-data joins, each row stamped with source and vintage
  runs/           # one directory per experiment: config, metrics, confusion matrix
  models/         # weights, model card, version
  notes/          # the deliverable: what was learned, in Markdown
  bench/          # machine measurements: tokens/s, images/s, junction temp
```

**`splits/` is the most important directory in the whole project.** A model that scores 95% on held-out
images and 61% on held-out grid points has memorised the grid point, not learned the soil. **Split by site and
by grid point, never by image.** That single rule is what separates a soil lab from a photo album.

**The canonical copy of `soil/` lives on the AMD Ubuntu machine.** `raw/`, `labels/`, `manifest.jsonl` and
`splits/` have one home there and are never edited anywhere else. Code travels in git; data and artifacts
travel with `rsync` over SSH. The WSL2 copy is a read-only cache for experiments, not a second dataset.

### 5.4 Windows 11 + WSL2 + RTX 3080: the trial-and-error node

Use the existing machine before adding another. Its job is quick experiments, small fine-tunes, data inspection
and comparisons against the AMD node — not a second source of truth.

```powershell
# in Windows PowerShell, after installing the current NVIDIA Windows driver
wsl -l -v                         # Ubuntu should be present and running version 2
wsl -d Ubuntu -- nvidia-smi       # the 3080 must appear here before installing ML packages
```

Then, inside WSL Ubuntu, keep the environment and working data in the **Linux filesystem**, not `/mnt/c`:

```bash
python3 -m venv ~/venvs/soil-cuda && source ~/venvs/soil-cuda/bin/activate
pip install -U pip wheel setuptools
pip install torch torchvision             # a CUDA build appropriate to the installed driver
python3 - <<'PY'
import torch
print(torch.__version__, torch.cuda.is_available())
if torch.cuda.is_available():
    print(torch.cuda.get_device_name(0))
    x = torch.randn(2048, 2048, device='cuda', dtype=torch.float16)
    print(float((x @ x).sum()))
PY
```

For isolated Ubuntu containers, use Docker Desktop with WSL integration and current GPU support, then verify
`docker run --rm --gpus all <current-cuda-image> nvidia-smi` before building an image. Mount `runs/`, `models/`
and `notes/` read-write, but mount `raw/` and `labels/` read-only. If WSL2 networking or driver updates become
a recurring tax, dual-boot this machine into Ubuntu rather than debugging it every month.

**What 10 GB means in practice:** use mixed precision, smaller batches and gradient accumulation. Do not buy
more system RAM to solve a VRAM limit; move the oversized run to the 24 GB AMD card or to rented CUDA.

| Node | Runs | Does not run |
|---|---|---|
| **Windows 11 + WSL2 + RTX 3080 10 GB** | E0–E5, small CNN fine-tunes, CUDA-specific checks | canonical dataset, long jobs left running, models that do not fit 10 GB |
| **AMD Ubuntu + RX 7900 XTX 24 GB** | canonical data store, E2–E8, larger local fine-tunes, local open-weight inference | CUDA-only packages, Windows-only experiments |
| **Rented NVIDIA/CUDA** | large sweeps, models that exceed either local card, reproducible container runs | always-on service, private plot coordinates or raw data that has not been approved for upload |

**Cost discipline.** Sleep the Windows node between experiments, cap the AMD card if it is idle-hot, and
terminate rented instances after saving a snapshot. Every run logs node, GPU hours, wall time and estimated
cost; the comparison is **cost per completed experiment**, not tokens per second.

---

## 6. The experiment ladder — how you actually learn

**Run the cheapest experiment first, and never skip the baseline.** Each rung is a question that costs less
than the one below it.

| Rung | Question | Method | Cost | What you learn |
|---|---|---|---|---|
| **E0** | Can I even see a difference between the two plots? | 40 images, CIELAB histograms, t-SNE/UMAP of colour vectors | $0 | whether there is structure at all |
| **E1** | Can a dumb model classify texture? | colour + texture descriptors (LBP, GLCM) → logistic regression / random forest, held out by grid point | $0 | **the baseline everything must beat** |
| **E2** | Does a pretrained CNN beat the dumb model? | MobileNetV3 fine-tune, same split, same metrics | ~$0 on CPU, $2–$20 on cloud GPU | whether deep learning buys anything here |
| **E3** | Does the model generalise across plots? | train on backyard, test on community garden | $0 extra | whether it learned soil or memorised fill |
| **E4** | Does moisture break it? | evaluate dry vs as-sampled, report per-moisture-state metrics | $0 | the confounder's actual size |
| **E5** | Do two phones disagree? | per-device metrics, with and without card normalisation | $0 | whether the rig worked |
| **E6** | Can it refuse a bad image? | 50 failure cases, measure the false-accept rate | $0 | whether it is safe to deploy at all |
| **E7** | Does referral logic save money? | simulate: cost of confident answer vs. lab referral vs. retake | a spreadsheet | whether the system pays for itself |
| **E8** | Does a spectral arm beat the camera? | 30 MIR/vis-NIR samples, compare to image-only | $1,200 if outsourced | whether to spend on spectra next year |

**The deliverable at each rung is a page in `notes/`**, with the metric, the confusion matrix, the number of
samples, and one sentence about what changed in your understanding. That is the learning record. A page that
says "no improvement, reason: moisture dominates" is worth more than a page that says "accuracy 96%."

---

## 7. Budget — $10,000 ceiling, with a $5,000 desktop envelope

**This is a ceiling, not a shopping list.** Spend against measured constraints, and leave the unneeded part of
the desktop envelope unspent.

### 7.1 Desktop build and integration — up to $5,000

| Desktop item | Allocation | What it buys |
|---|---|---|
| **AMD ROCm core build** (CPU, board, 64–96 GB RAM, 2–4 TB NVMe, cooler, mesh case; GPU and PSU owned) | **$2,000–$3,000** | the canonical Ubuntu lab, 24 GB local training and inference |
| **Windows 11/3080 upgrades** | **$300–$800** | only the RAM, SSD or cooling that WSL2 tests prove necessary |
| **Backup and power** | **$500–$800** | 4–8 TB external backup and a UPS; a lost dataset costs more than either |
| **Desktop reserve** | **$700–$1,700** | held back until D0–D4 identify the real constraint: more NVMe, cooling, replacement parts, or nothing |
| **Desktop envelope total** | **$3,500–$5,000** | use the lower end unless a measured bottleneck says otherwise |

The core build costs more than the minimum parts list because it includes **working storage, backup and
integration**, not because a faster CPU or more RAM is intrinsically valuable. The owned 7900 XTX and TUF
1200 W PSU stay out of the bill.

### 7.2 Everything else

| Line | Amount | What it buys |
|---|---|---|
| **Reference lab, first batch (40 × $50)** | **$2,000** | the ground truth that makes every other number honest |
| **Spectral subset (30 × $40)** | **$1,200** | the answer to "should we buy a spectrometer next year?" |
| **Two imaging rigs** | **$400** | repeatability, which is more valuable than resolution |
| **Probes: moisture, EC, pH; penetrometer** | **$300** | the covariate that stops the model learning the wrong thing |
| **Rentable NVIDIA/CUDA compute** | **$400** | large sweeps and containers, with instances terminated after each run |
| **Consumables** (bags, rings, stakes, cards, backing board, cables) | **$200** | |
| **Second lab-batch reserve** | **$500** | released only where E4–E7 say more ground truth would change a decision |
| **Total with the full desktop envelope** | **$10,000** | about $5,000 desktop, $5,000 data, measurement and compute |

**Recommended first-year posture:** use the Windows/3080 node and rent CUDA first, spend roughly **$3,500 on
the desktop envelope**, and leave **$1,500 of it unspent** until E4–E7 identify the actual bottleneck. That
puts likely first-year outlay near **$8,500**, without spending the ceiling for the sake of it.

**If you only have $500 this month:** rigs ($200), probes ($100), cloud GPU ($20), and the classical baseline
($0). That is enough to learn whether the camera can see texture at all, and it costs less than a single
smartphone tripod from the wrong catalogue.

---

## 8. The first ninety days, dated against deliverables

| Weeks | What exists | Test |
|---|---|---|
| 1–2 | WSL2 and 3080 verified; Ubuntu AMD machine and venv ready, `torch.cuda.is_available()` true on both, bench file | D0 recorded |
| 3–4 | Rig built; 10 repeat images of one sample, CV < 3% on CIELAB means | D1 proven |
| 5–6 | Grid staked on both plots, first 40 samples to the lab, manifest started | D2 begun |
| 7–8 | E0 colour histograms; E1 classical baseline with grid-point splits | **the baseline number exists** |
| 9–10 | E2 CNN fine-tune, same split, model card and confusion matrix | beats E1 or does not |
| 11–12 | E3 cross-plot test, E4 moisture, E5 device comparison | generalisation known |
| 13–14 | E6 refusal test, E7 referral cost model, first deliverable page | **you know whether the system works** |

If week 14 arrives without a model, the failure is upstream: the rig in week 3, the sampling in week 5, or the
splits in week 8. It is not a lack of compute.

---

## 9. What this deliberately does not attempt

- No lab-grade numeric pH, NPK or organic-matter percentage from a photograph. Classes and intervals only.
- No replacement for the lab down the road. The referral path is the honest one.
- No national or global soil model. Two plots, zones 3–5, and generalisation is a question to be tested, not
  a claim to be made.
- No spectroscopy hardware this year. The subset exists to tell you whether it is worth buying next year.
- No app store product, no subscription service, no users. The first user is the man doing the work.
- No second GPU or larger local machine unless a measured constraint requires it; no mixing ROCm and CUDA on
  the same host to solve a problem that belongs on another node.
- No claims about climate, emissions, or "sustainability." Soil as material and as life, measured on real
  ground, with weather that actually happened as the only time series.

---

## 10. Bottom line

**$10,000 is the ceiling, not the assignment: about $5,000 for the desktop and integration, and the rest for
a season of competence and a pipeline, not a product.** The order is: rig before GPU, ground
truth before capacity, classical baseline before deep model, grid-point splits before any metric, refusal logic
before deployment. The constrained build is not the short version of a bigger plan — it is the only honest way
to find where the limits are, and the limits are the findings.

If you learn one thing this year, make it this: **whether a smartphone in a fixed box can distinguish your
soil from the garden down the road, and by how much.** Everything else — the GPU, the model, the manifest, the
scorecard — is bookkeeping for that single answer.

































































































# 52 weeks of Literature Review

PREPARATION for developing [the initial ML/AI system deliverable of the project](DELIVERABLES.md)... this starts with much deeper background in topics such as mycoremediation, soil ecosystems and perennial systems

***A relatively simple annotated bibliography, developed one week at a time. Obviously FREE. Self-led on the AWESOME repository model of GitHub lists. No tools/gear required.***

---

## Block 1 · Weeks 1–4 · Soil ecosystems: foundations

**Season (Jan) and practice.** Indoors. Ground frozen in zones 3–5. Get out the camera and take tons of pictures. Possibly map the lots or exploring simple mapping software that is readily available, mostly just look at images and use AI to analyze and assist in questions and reading, look at last autumn's litter under much, much greater scrutiny.

### Week 1 · 2027-01-04 · Soil food webs and biodiversity

*Listed reading: about 12.5 hours.*

- **Resource economics of tree communities control soil food web multifunctionality in European forests.** Henneron L et al., 2025. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.1101/2025.02.19.639063>  
  From the abstract: Applying a food web energetics approach  6,7 , we show that the resource economics of dominant tree species control soil food web multifunctionality across European forests. Our findings emphasize the importance of plant functional traits related to resource economics as drivers of plant community effects on soil food web functioning  5,9 and highlight the consequences that climate-driven shifts in tree community…

- **Cascading effects of soil salinization on agricultural soil biodiversity-multifunctionality relationship.** Hu S et al., 2025. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-5835602/v1>  
  From the abstract: Here, we conducted a standardized survey of agro-ecosystems across a typical soil salinization gradient at 115 representative agricultural sites, aiming to investigate the relationships between soil biodiversity (encompassing the diversity of bacteria, fungi, archaea, protists, and metazoans) and nine soil functions as well as multifunctionality. This study highlights the cascading hazards of soil salinization in…

- **Litter quality drives the shift of soil fauna structure without changing its ecological function.** Long K et al., 2025. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-6625409/v1>  
  From the abstract: This study focused on the impact of bamboo invasion, specifically the spread of moso bamboo (Phyllostachys edulis), on soil fauna communities in subtropical forests. Understanding these dynamics provides valuable insights for ecosystem management strategies in the face of invasive plant

- **Energetic and functional development of soil food webs along secondary succession.** Zhang A et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.11.05.762856>  
  From the abstract: Here, we tested whether successional theory applies to soil food webs across size-based compartments, ranging from microfauna (nematodes) to macrofauna (soil arthropods and earthworms), along a secondary succession in southwestern China, using an energy-flux approach. Our results further suggest that tree plantations do not necessarily replicate the belowground development of natural succession, which should be…

- **Size-trophic spectrum in soil food webs across ecto- and arbuscular mycorrhiza-dominated deciduous forests.** Zhang A et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-9903376/v1>  
  From the abstract: We combined the energy flux approach with compound-specific stable isotope analysis of amino acids (CSIA-AA) of carbon and nitrogen to reconstruct soil food webs in 24 deciduous forest sites (12 AMF–EMF pairs) in Denmark and Germany. These findings show that contrasting microbial resource use can coexist with broadly similar energy channelling in soil animal food webs and reveal systematic variation in energy…

- **Soil biodiversity and function under global change.** Delgado-Baquerizo M et al., 2025. PLoS biology (open-access review; 2.5 h). <https://doi.org/10.1371/journal.pbio.3003093>  
  From the abstract: Soil organisms represent the most abundant and diverse organisms on the planet and support almost every ecosystem function we know, and thus impact our daily lives. In this Essay, we discuss the fundamental importance of soil biodiversity for supporting multiple ecosystem services and One Health, and further highlight essential knowledge gaps that need to be addressed to conserve soil biodiversity for the next…

- **Enumerating soil biodiversity.** Anthony MA et al., 2023. Proceedings of the National Academy of Sciences of the United States of America (open-access review; 2.5 h). <https://doi.org/10.1073/pnas.2304663120>  
  From the abstract: Here, we reviewed the biodiversity literature to show that soil is likely home to 59 ± 15% of the species on Earth. By using this estimate of soil biodiversity, we can more accurately and quantitatively advocate for soil organismal conservation and restoration as a central goal of the

### Week 2 · 2027-01-11 · How soil organic matter forms and persists

*Listed reading: about 12.5 hours.*

- **Manure and mineral fertilizer synergistically drive soil organic carbon recovery in reclaimed cropland through aggregate turnover and plant-derived inputs.** Xie J et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-10701492/v1>  
  From the abstract: We conducted a 10-year field experiment with four fertilization treatments, including no fertilization (CK), mineral fertilizer (NPK), manure alone (M), and combined manure and mineral fertilizer (MNPK), to investigate how fertilization regulates carbon inputs, aggregate-associated SOC, microbial transformation, and SOC recovery in reclaimed cropland. These findings highlight the importance of integrating carbon…

- **Who and how much? Quantifying the role of trophic guilds in soil organic carbon mineralization.** Dahl M et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.04.29.721540>  
  From the abstract: Here, we combined Tree-of-life sequencing (TOLseq; cross-domain profiling using ribosomal RNA) with quantitative conversion factors linking rRNA transcript abundance to biomass, to understand how soil food web changes affect SOC mineralization in an  in situ soil warming experiment. This caused an increase in SOC mineralization rate in warmed soils of 30% per-unit biomass across the

- **Gap-Size-Dependent Responses of Soil Organic Carbon Fractions in Natural Pinus koraiensis Forests of Northeast China.** Pan Y et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-11350895/v1>  
  From the abstract: In this study, we investigated the responses of SOC and its physical fractions to canopy gaps of three sizes in natural Korean pine forests of northeastern China. Therefore, integrating small-canopy-gap management into sustainable forest management practices may provide an effective approach to simultaneously enhance soil organic carbon stability and forest carbon

- **Solid phase molecular diversity enhances soil organic matter persistence.** Sun T et al., 2025. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-8104354/v1>  
  From the abstract: Here, we show the molecular diversity features of solid phase organic matter through a direct mass spectrometric scan of particulate and mineral associated organic matter. Together, these results suggest that molecular diversity may not operate as a limiting factor for carbon utilization by decomposers but as an ecosystem property that incorporates organo-mineral

- **Contribution of microbial necromass to soil organic carbon and its influencing factors under diverse ecosystems in Southwest China.** Yang T et al., 2025. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-7512345/v1>  
  From the abstract: Methods We quantified microbial necromass C (MNC) and a suite of soil properties to assess the contribution of MNC to SOC and its primary controls in conservation tillage systems(combining no-tillage and cover cropping) and planted forests, covering elevations from 1280 to 3269 m above sea level in Southwest China. Conclusion These findings offering critical insights into the microbial necromass pathways driving SOC…

- **Straw return and organic fertilization promote soil organic carbon sequestration through microbes.** Yu Y et al., 2026. Frontiers in microbiology (open-access review; 2.5 h). <https://doi.org/10.3389/fmicb.2026.1858111>  
  From the abstract: This review aims to provide a theoretical basis for addressing the microbial mechanisms underlying the synergistic effect of straw returning to the soil and organic fertilizer

- **Conceptualizing soil fauna effects on labile and stabilized soil organic matter.** Angst G et al., 2024. Nature communications (open-access review; 2.5 h). <https://doi.org/10.1038/s41467-024-49240-x>  
  From the abstract: Here, we review how the ecological strategies of a multitude of soil faunal taxa can affect the formation and persistence of labile (particulate organic matter, POM) and stabilized soil organic matter (mineral-associated organic matter, MAOM). Determining the relevance of these mechanisms to POM and MAOM formation in cross-disciplinary studies that cover individual taxa and more complex faunal communities, and…

### Week 3 · 2027-01-18 · What 'soil health' means and how it is argued

*Listed reading: about 12.5 hours.*

- **Soil Health Assessment for Crop-Specific Production: Linking Soil Microbiomes, Pathogen Risk, and Crop Nutritional and Phytochemical Quality.** Gashi N et al., 2026. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202610.1400.v1>  
  From the abstract: This review critically examines current concepts of soil quality and soil health and highlights the need to shift from generalized toward crop-specific soil health assessment. Collectively, this review proposes a crop-specific conceptual framework that integrates ecological, biological, and agronomic processes to support the interpretation of soil health measurements and provides a basis for future empirical…

- **Does Soil Health Have a Tipping Point?.** Crawford JW et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-11361432/v1>  
  From the abstract: Building on earlier research, we propose a general theory of the soil-microbe ecosystem that links soil type and management to the resilience of carbon stocks and key soil functions. These findings provide a framework for understanding degradation and recovery of the soil-microbe system, identifying carbon thresholds and evaluating the timescales required to rebuild soil resilience, pointing towards a possible…

- **Accounts of Soil Health at Varying Altitudes in Selected Agroecologies of Northwest Nigeria.** Shobayo AB et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-11523488/v1>  
  From the abstract: This study assessed the distribution of OC and related soil properties across agroecological zones in Kano, Katsina and Jigawa States, Northwest Nigeria. These findings demonstrate that altitude influences soil OC distribution, although its effects vary with agroecological and other site-specific

- **From Soil Properties to Soil Systems: A Network-Based Framework for Mapping Soil Health Dynamics Across Heterogeneous Landscapes.** Konra N et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-10100867/v1>  
  From the abstract: The network-based CSQI, derived from five PCs explaining 80.99% of the variance, showed significant spatial clustering (Moran’s I = 0.149,  P   = 0.001), with LISA identifying hotspots in the northeast and cold spots in the southwest. Environmental covariates were successfully integrated to generate spatial maps of the

- **Collembola eco-morphological indices (EMI) and Soil Biological Quality Index (QBS-c): a review and practical guidelines for soil health assessment.** Coletta M et al., 2026. EcoEvoRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.32942/x2rh44>  
  From the abstract: We reviewed 24 studies using Collembola-based QBS-c and EMI methods to evaluate their development and application over the past two decades. These recommendations aim to enhance comparability across studies and usability for non-specialists, facilitating broader integration into soil monitoring

- **Crop health management for food and nutritional security and soil health.** Lal R. et al., 2026. Crop health (open-access review; 2.5 h). <https://doi.org/10.1007/s44297-026-00083-6>  
  From the abstract: The concept of "crop health" is in accordance with the "one health" approach, which states that "health of soil, plants, animals, people, ecosystems, and the planetary processes is one and indivisible." It specifically implies vigor and growth of crop plants, resilience against biotic and abiotic stresses, and ability to produce adequate amounts of nutritious and safe food while also protecting and restoring soil…

- **Engineered carbon-based fertilizers for sustainable agriculture: physicochemical mechanisms of nutrient release, soil health improvement, and plant uptake.** Al-Dossary O et al., 2026. RSC advances (open-access review; 2.5 h). <https://doi.org/10.1039/d6ra05512e>  
  From the abstract: This review critically examines the evolution of CBFs from conventional carbon-rich soil amendments toward engineered nutrient-delivery systems with tailored physicochemical and interfacial properties. Finally, the laboratory-to-field translation gap is critically assessed, highlighting how soil heterogeneity, environmental variability, material transformation, and microbial dynamics influence CBF performance and…

### Week 4 · 2027-01-25 · Technosols, urban soils and landfill ground

*Listed reading: about 12.5 hours.*

- **Long-term compost application alters carbon stabilization and increases mineral- associated carbon throughout urban soil profiles.** Malone Z et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-11422592/v1>  
  From the abstract: To address these questions, we sampled 14 fields to one meter in recreational parks in Pleasanton, CA; eight with long-term compost application (20 and 30-years) and six that had never received compost application and characterized soil carbon changes using density fractionation, radiocarbon, and DRIFTS. We found that unamended control sites had high carbon stocks (239 Mg C ha  − 1  to 100 cm) relative to other…

- **Population density is a selective driver of urban soil microbiomes: evidence from bacteria, fungi and protozoan communities in a regional city.** Grierson J et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.09.20.752949>  
  From the abstract: Here, we investigated how soil microbial communities vary across population density bands in the regional, temperate city of Hobart, Australia. By demonstrating kingdom-specific and context-dependent responses in a regional city, this study underscores the need for multi-kingdom, multi-scale approaches to better understand how urbanisation shapes soil microbiomes and their potential implications for urban ecosystem…

- **Machine Learning-Enhanced Air Quality Management via QFIELD and QGIS: Mapping and Bio-cover Materials at Ojota Landfill.** Olopade SO et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-11369151/v1>  
  From the abstract: This study evaluates the effectiveness of a laboratory-simulated bio-cover system formulated using landfill topsoil, compost, rice husk and earthworm castings in a 6:2:1:1 mix ratio for mitigating microbial and gaseous emissions at the Ojota landfill in Lagos, Nigeria. The novelty of this study lies in integrating geospatial air quality mapping and machine learning-based prediction with microbiological and…

- **Long-read metagenomic sequencing reveals novel lineages and functional diversity in urban soil microbiome.** Duan Y et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.03.20.713087>  
  From the abstract: Here, we applied long-read metagenomic sequencing to 58 urban soil samples from two major cities in China, enabling genome-resolved reconstruction of microbial diversity at unprecedented contiguity. These findings expand our understanding of the functional diversity of urban soil microbiomes and provide new insights with implications for urban public

- **Methanotroph Dynamics at Landfill Cover Soil Methane Emission Hotspots.** Roy E et al., 2025. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.1101/2025.08.27.672573>  
  From the abstract: We sampled cover soils from four Ontario landfills with differing characteristics, including measurements of methane flux, soil methane concentration, and a suite of geochemical variables. Methanotroph dynamics across different methane exposures and geochemical conditions within landfill cover soils inform the use of designer cover soils and/or methanotroph amendments in efforts toward mitigating methane emissions…

- **A global review of factors influencing decision-making on landfill mining and composition of mined residues.** Goli VSNS et al., 2026. Waste management & research : the journal of the International Solid Wastes and Public Cleansing Association, ISWA (open-access review; 2.5 h). <https://doi.org/10.1177/0734242x261456531>  
  From the abstract: Our review shows that LFM projects and studies worldwide are primarily driven by environmental remediation and resource recovery, with these motivations accounting for 34% and 25%, respectively. Overall, these insights establish a strong empirical basis for assessing LFM feasibility and supporting informed

- **Sustainable Remediation of Landfill Leachate Through Sludge-Based Adsorbents: A Critical Review of Synthesis, Performance, and Circularity.** Râpă M et al., 2026. Molecules (Basel, Switzerland) (open-access review; 2.5 h). <https://doi.org/10.3390/molecules31162905>  
  From the abstract: This review critically evaluates the recent literature related to the transformation of sludge waste and municipal solid waste-based adsorbents into high-efficiency SBAs as a circular economy strategy for leachate remediation. Furthermore, the prospects for the application of SBAs in the closed-loop landfill leachate treatment system are

---

## Block 2 · Weeks 5–8 · Practical microscopy

**Season (Feb) and practice.** Indoors. A used 40–400× compound scope and a kitchen-sieve Baermann funnel are enough. Thaw a spoonful of soil and look.

### Week 5 · 2027-02-01 · Soil microscopy: seeing fungi and bacteria

*Listed reading: about 12.5 hours.*

- **Automated 3D Reconstruction of Mycorrhizal Fungal Structures from Bright-Field Microscopy Using Oriented Bounding Boxes and Focus Modeling.** Domínguez-Jiménez DY et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-11394217/v1>  
  From the abstract: This work presents a data-driven framework for three-dimensional reconstruction of fungal structures from bright-field microscopy, combining YOLO-based oriented bounding box (OBB) detection with continuous focus modeling for depth estimation. Conclusions  These results support the feasibility of combining orientation-aware detection and focus modeling for automated three-dimensional characterization of fungal…

- **Scanning Electron Microscopy Study of Bacterial Growth in Mycelial Extracellular Matrices.** Browner D et al., 2025. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.1101/2025.02.12.637402>  
  From the abstract: Fungi and bacteria are found living in a wide variety of environments and their interactions are important in many processes including soil health, human and animal physiology and in biotechnological applications. The bacterial biofilm components could not be ruled out as co-contributing to formation of attachment structures due to the structures being present connecting individual bacterium as well as to

- **High-resolution imaging of the rhizosphere using resin-embedded cross-sectional polishing and scanning electron microscopy for biological samples (bioCP-SEM).** Toyooka K et al., 2025. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-8226529/v1>  
  From the abstract: Here, we present bioCP-SEM, a cross-sectional polishing scanning electron microscopy technique optimized for biological specimens inhabiting unsterilized soil. These results demonstrate the versatility of bioCP-SEM for mapping microbial architecture across diverse biological and environmental

- **TU_MyCo-Vision: A Deep Learning Tool for Detection of Cell Morphologies in Fungal Microscopic Images.** Deopujari KJ et al., 2025. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.1101/2025.07.23.666349>  
  From the abstract: To address the need for a tool applicable to the polymorphic, yeast-like fungus  Aureobasidium pullulans, and with potential applicability to other taxa, we developed TU_MyCo-Vision, an Ultralytics YOLO (You Only Look Once) based object detection tool for identifying 13 fungal morphotypes in bright-field microscopic images. We hope TU_MyCo-Vision will contribute to making standardized, high-throughput phenotyping of…

- **Investigating 3D microbial community dynamics in the rhizosphere using complex-field and fluorescence microscopy.** Zhang O et al., 2024. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.1101/2024.02.13.578483>  
  From the abstract: Yet it is difficult to understand what we cannot see; amongst the limitations in rhizosphere imaging are challenges associated with rapidly and non-invasively imaging microbial cells over field depths relevant to plant roots. Together, CFAST’s attributes overcome commercial imaging platform limitations and enable new insights to be gained into microbial behavioral dynamics in experimental systems of relevance to the…

- **Live spatial validation of plant-microbe interactions in the rhizosphere with light-sheet fluorescence microscopy.** Dong X et al., 2026. Frontiers in plant science (open-access review; 2.5 h). <https://doi.org/10.3389/fpls.2026.1953583>  
  From the abstract: Rather than surveying LSFM hardware or rhizosphere imaging broadly, this review evaluates light-sheet fluorescence microscopy (LSFM) as a platform for claim-level live spatial validation. The strongest role of LSFM in rhizosphere research is therefore targeted and evidence-bounded: resolving a live spatial prediction and directing independent tests of what the interaction does and

- **Imaging of biofilms using cryo-scanning electron microscopy.** Bakker SE. et al., 2026. Essays in biochemistry (open-access review; 2.5 h). <https://doi.org/10.1042/ebc20250032>  
  From the abstract: The main advantage, compared with the more widely available room temperature SEM, is that the rapid sample preparation results in a native-like structure. The present review aims to give new potential users an overview of the workflow and give examples of the equipment available, while discussing advantages and limitations of specific steps and their suitability for the research of various

### Week 6 · 2027-02-08 · Nematodes as readable indicators

*Listed reading: about 12.5 hours.*

- **Shifting Nematode Communities and Enhancing Soil Microflora under Tricho- compost Amendment in Vegetable Fields of Bangladesh.** Datta S et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-10869216/v1>  
  From the abstract: This study evaluated the effects of Tricho-compost on culturable soil fungi and bacteria and on nematode trophic groups in tomato (  Solanum lycopersicum  L.) and eggplant (  Solanum melongena  L.) fields in Bogura and Jashore, Bangladesh. However, the observed effects should be interpreted as changes in culturable microbial abundance and nematode community structure rather than comprehensive changes in the total…

- **Modulation of Heat Shock Proteins as Rapid Bioindicators of Stress in Soil Nematode Communities.** Celi M et al., 2026. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202611.1013.v1>  
  From the abstract: In this study, we evaluated the modulation of four major stress proteins—HSP27, HSP60, HSP70, and HSP90—under different maize cropping systems (monoculture with fungicide, herbicide, or conventional combined treatment, compared to untreated controls). These findings demonstrate the potential of multi-HSP profiling as a fast, integrative screening tool for monitoring physiological stress in soil nematode

- **Investigation of Soil Quality in Lavender Cultivation Using Nematode-Based Biological Indicators.** YILMAZ A et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-10096927/v1>  
  From the abstract: Abstract    This study was conducted to determine the nematode fauna in lavender cultivation areas in the provinces of Çanakkale and Tekirdağ and to generate distribution maps of the identified species. The findings highlight that nematode-based biological indicators are effective tools for assessing soil quality in sustainable lavender cultivation

- **easynem: an R package for evaluating soil ecological functions based on soil nematode communities.** Wang K et al., 2025. Authorea Preprints (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.22541/au.175518069.95545124/v1>  
  From the abstract: To support this research, we developed the R package easynem, which enables convenient calculation of nematode ecological indices and visualization of the results, providing a theoretical basis for evaluating soil health and ecological functioning. We calculated ecological indices under different cover crop treatments and analyzed the metabolic footprints and energy structure of the nematode

- **Exploring nematode diversity in soils: comparison of extraction methods and sequencing protocols.** Fioratti Junod M et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.09.29.755246>  
  From the abstract: But to characterise them, we need reliable measurements of nematode biodiversity in soils. Our study clearly demonstrates that the choices of methods for nematode biodiversity studies using molecular tools can have a big impact on the results, and decisions should be made consciously and

- **A synergistic alliance between nematophagous fungi and organic matter against plant-parasitic nematodes: a systematic review.** Ramatsitsi N et al., 2026. Pest management science (open-access review; 2.5 h). <https://doi.org/10.1002/ps.70949>  
  From the abstract: Both NF and OM have been shown to jointly promote improved rhizosphere colonisation, enzymatic activity, and nematode management, with implications for soil health and functionality. Pest Management Science published by John Wiley & Sons Ltd on behalf of Society of Chemical

- **Advanced Genetic and Molecular Techniques for Improving Biocontrol Traits of Entomopathogenic Nematodes.** Abd-Elgawad MMM. et al., 2026. International journal of molecular sciences (open-access review; 2.5 h). <https://doi.org/10.3390/ijms27198596>  
  From the abstract: Progress to boost EPN-biocontrol traits like infectivity, virulence, survival/persistence, and co-optimization of EPNs and their symbionts is discussed herein, showing possible molecular processes as bases for further optimization. Expanding advanced molecular techniques such as metabarcoding can offer perfect EPN uses and secure the best EPN-host matching for economical and sustainable agricultural

### Week 7 · 2027-02-15 · Protists and testate amoebae

*Listed reading: about 12.5 hours.*

- **Community diversity and interaction of bacterial, cyanobacteria and protist among aquatic and soil micro-food chains.** Sun T et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.07.31.741965>  
  From the abstract: Microorganisms, found in every environment, play an important role in recycling matter and providing energy to the ecosystem. Our study provides the basis for understanding the functional ecology of microbes in the micro-food webs of different

- **Intestinal Protozoa at the Human, Animal and Environment Interface in Rural Iraq.** Salman Al-Adilee YM et al., 2025. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202505.1812.v1>  
  From the abstract: This study investigated the prevalence and genetic diversity of key protozoa, including Cryptosporidium spp., Giardia duodenalis, Blastocystis spp., Entamoeba histolytica, and Enterocytozoon bieneusi, in a rural village in Iraq. The detection of the same organisms in humans, animal and the environment, suggests zoonotic and environmental transmission pathways, which warrant further investigation using the One Health…

- **Quantitative stable isotope probing to measure  in situ  growth of protist populations.** Mau RL et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.06.04.730198>  
  From the abstract: Here, we tested whether quantitative stable isotope probing (qSIP) can provide reproducible, sequencing-resolved growth measurements for soil protists. By pairing taxonomic resolution with isotope-based growth estimates, qSIP with  18 O-H  2 O moves soil protist ecology toward quantitative population dynamics: identifying which taxa grow, how fast, and how growth responds to the

- **Bacterial, fungal and protist communities affect differentially in succession stage of karst soil.** Mao L et al., 2025. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2025.12.15.694508>  
  From the abstract: Here, we used a field experiment to investigate the loog-term consequences of changes in succession stage: rocky desertification(RD), grassland(GL), shrubs(SH), forest plantation(FP) and natural forest(NF) based on plant frequency on bacteria, protist and fungal communites. Overall, this study provides a comprehensive perspective, showing the differences in microbial communities at different successional stages in…

- **The soil protists are affected by rhizocompartment and wheat variety, and co-occur with prokaryotes.** Elberg CL et al., 2025. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-7381449/v1>  
  From the abstract: We hypothesized that rhizocompartment and wheat varieties, differing in root structure and pathogen resistance, impact protist community structure and diversity. Conclusion: Rhizocompartment and wheat variety drive protist communities, consistent with the drivers of prokaryotic communities, demonstrating the interconnectivity of protist-prokaryotic interactions in the soil

- **Microbe Profile: Plasmodiophora brassicae, the gall-forming protist behind clubroot disease.** Calcaterra M et al., 2026. Microbiology (Reading, England) (open-access review; 2.5 h). <https://doi.org/10.1099/mic.0.001774>  
  From the abstract: Plasmodiophora brassicae is a soil-borne intracellular obligate biotrophic protist and the causal agent of clubroot disease in Brassicaceae. Despite its agronomic relevance, key aspects of its biology, including the existence of sexual reproduction, host specificity determinants and effector biology, remain poorly understood, due to its unculturable nature and limited genomic

- **From parasite-induced immune activation to neuroinflammation and behavioral dysfunction: convergent mechanisms across protozoa and helminths: a review.** Sadek AM et al., 2026. Journal of neuroinflammation (open-access review; 2.5 h). <https://doi.org/10.1186/s12974-026-03804-4>  
  From the abstract: MAIN BODY: Here, we synthesize human and experimental evidence that protozoan and helminth infections can remodel the microbiota–immune–brain axis and promote neuroinflammatory states associated with behavioral dysfunction. Defining shared neuroinflammatory nodes across parasitic diseases may reveal tractable biomarkers and host-directed therapeutic strategies to mitigate long-term neuropsychiatric

### Week 8 · 2027-02-22 · Cheap optics and automated image analysis

*Listed reading: about 12.5 hours.*

- **Deep learning for microscopy without machine learning expertise.** Zhou X et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.04.03.716415>  
  From the abstract: Here we present a framework in which a researcher describes their microscopy problem to a large language model (LLM) agent in under ten minutes of conversation—specifying what they image, what they want to measure, and what success looks like—and the agent autonomously handles the rest: designing physics-based training data, implementing a neural network, training, diagnosing failures, and iterating without human…

- **Temperature dependence of pollen germination in Douglas-fir (  Pseudotsuga menziesii  ): A machine learning-based detection of pollen viability from microscopic images.** Hsu H et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.09.10.750703>  
  From the abstract: This study aimed to develop a deep learning–based approach for pollen phenotyping and to characterize the temperature dependence of pollen germination and elongation in Douglas-fir (  Pseudotsuga menziesii ). These findings improve our understanding of the thermal sensitivity of conifer reproduction and provide a scalable framework for assessing impacts of climate warming on forest

- **Automated Platelet Segmentation and Counting in Microscopic Images: A Comparative Evaluation of Deep Learning Models.** Sofina E et al., 2026. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202608.1487.v1>  
  From the abstract: Consequently, existing automated models struggle to maintain fine-grained boundary definitions without suffering from edge-blurring pitfalls or structural inefficiency in aggregated cell environments.To address these limitations, this study evaluates an improved and more effective Kolmogorov-Arnold Attention U-Net (KC-UNet) architecture. Future work will focus on structural model pruning for embedded clinical…

- **Automated Classification and Quantification of Fungal Spores in Aerobiological Sampling Using Deep Learning.** Jiménez-Uribe DA et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-9997567/v1>  
  From the abstract: Here, we developed and validated a deep learning-based approach for the automatic detection and quantification of eight fungal genera in microscopic images obtained by Hirst-type volumetric sampling in Santa Marta, Colombia. Automated and manual counts were positively and significantly correlated for all genera (Spearman’s ρ = 0.387–0.852;

- **PhytoNemaCount: An Automated Nematode Egg Counting System Based on Computer Vision and a Low-Cost 3D-Printed Microscope Adapter.** Mota JEP et al., 2026. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202606.1479.v1>  
  From the abstract: This work presents PhytoNemaCount, a system that combines a low-cost, 3D-printed adjustable smartphone-to-microscope adapter with a Convolutional Neural Network (YOLOv8 Nano) to automate the detection and counting of Meloidogyne spp. These results confirm the technical feasibility of converting conventional optical microscopes into low-cost standardized digital capture stations for computer-vision-based…

- **Deep learning applications in parasite microscopy: A scoping review.** Maniraj RM et al., 2026. PLoS neglected tropical diseases (open-access review; 2.5 h). <https://doi.org/10.1371/journal.pntd.0014774>  
  From the abstract: Among the studies included in this review, several proposed implementation strategies. Future research should prioritise external validation and implementation-focused studies to support integration into clinical and laboratory

- **Machine Learning in Single-Molecule Tracking Analysis of Superresolution Optical Microscopy Data.** Saavedra LA et al., 2026. Cells (open-access review; 2.5 h). <https://doi.org/10.3390/cells15080686>  
  From the abstract: This review examines and critically analyses the state of the art of ML techniques as applied to various levels of data supervision in the analysis of dynamic single-molecule datasets obtained using superresolution optical microscopy. It is expected that the growing use of learning-based approaches in biological microscopy data processing will dramatically increase throughput and accelerate progress in this rapidly…

---

## Block 3 · Weeks 9–12 · Micropropagation of locally thriving woody plants

**Season (Mar) and practice.** Indoors, before bud break. Take dormant cuttings of what already survives on the lots; try one clean-box culture run.

### Week 9 · 2027-03-01 · Micropropagation of woody plants: principles

*Listed reading: about 12.5 hours.*

- **Effect of Explant Type and Inoculation Date on In Vitro Propagation of Ornamental Cherry Prunus subhirtella ‘Autumnalis'.** Kunc P et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-8820928/v1>  
  From the abstract: This study evaluated the influence of explant type and collection date on the  in vitro  propagation of  Prunus subhirtella  ‘Autumnalis’, an ornamental cherry from a mature (~ 60-year-old) tree. The results highlight nodal explants and optimally timed bud collections as key factors for successful in vitro propagation, providing a foundation for clonal propagation and conservation of mature  Prunus subhirtella …

- **In Vitro Micropropagation of Rosa canina L.: From Establishment to Plant Acclimatization.** Casanovas M et al., 2026. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202602.1273.v1>  
  From the abstract: In this study, a complete and reproducible in vitro micropropagation protocol was established, from explant introduction to plantlet acclimatization. canina and offers new insights into the coordinated effects of mineral nutrition, hormones, and light conditions on adventitious rooting in woody

- **Tissue Culture And Rapid Propagation of Multi-purpose Tree Species Early Sprouting Toona sinensis.** li h et al., 2026. Authorea Preprints (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.22541/au.176909790.00361072/v1>  
  From the abstract: The results showed that MS medium promoted plant height growth in primary culture of seed embryos, the proliferation rate and multiplication coefficient of clustered shoots in proliferation culture, as well as the rooting rate, root tip number, and root length of clustered shoots in rooting culture. The optimal transplant substrate was peat soil: vermiculite (1:1,

- **Light Spectrum and Explant Type Drive Hormonal and Proteomic Reprogramming in Micropropagation of the Endangered Paubrasilia echinata.** Schueler JO et al., 2025. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-8001406/v1>  
  From the abstract: This study aimed to evaluate the effects of explant type, cytokinin, and light spectrum on in vitro shoot development, alongside changes in polyamine (PA) and plant hormone profiles, and to assess the impact of indole-3-butyric acid (IBA) on ex vitro rooting. echinata  , providing a strategic tool for the conservation of this culturally and ecologically emblematic Brazilian

- **In vitro propagation of Aegle marmelos (L.) Corrêa via nodal cultures: effects of auxin– cytokinin combinations and acclimatization substrates.** Hiep HP et al., 2025. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-7711720/v1>  
  From the abstract: We optimized an  in vitro  micropropagation protocol using nodal explants. marmelos  plantlets for cultivation and

- **Culture Media for Woody Plant Tissue Culture: From Classical Formulations to Rational Optimization.** Tanwir SE et al., 2026. Plants (Basel, Switzerland) (open-access review; 2.5 h). <https://doi.org/10.3390/plants15213366>  
  From the abstract: This review examines the development, composition, and application of tissue culture media for woody species, emphasizing how specialized formulations emerged to overcome limitations of general-purpose media such as Murashige and Skoog medium. The review further highlights applications in conservation, micropropagation, transformation, and genome editing, and discusses emerging approaches such as statistical…

- **Innovative aspects of micropropagation in olive.** Micheli M et al., 2025. Frontiers in plant science (open-access review; 2.5 h). <https://doi.org/10.3389/fpls.2025.1561350>  
  From the abstract: The olive tree is one of the most iconic species within the Mediterranean Sea Basin. Experts in this field firmly believe that all these techniques hold great practical value and have immense potential for high-quality nursery

### Week 10 · 2027-03-08 · Prunus and pome fruit in vitro

*Listed reading: about 10.5 hours.*

- **Optimization of immersion frequency in a temporary immersion bioreactor for the micropropagation of Prunus persica × Prunus amygdalus.** Delfino PM et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-9043279/v1>  
  From the abstract: The objective of this study was to evaluate the effect of different immersion frequencies on the productive, physiological, and histological performance of 'Garnem' rootstock plantlets micropropagated in a twin-vessel temporary immersion system compared to a conventional semi-solid medium system. These results demonstrate that adjusting the immersion frequency is key to improving the micropropagation efficiency of…

- **Sweet Cherry Rootstock Micropropagation Using SETIS™ Bioreactor: Evaluation, Challenges, and Biochemical Characterization of Regenerated Shoots.** Baltazar ECS et al., 2025. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-7745576/v1>  
  From the abstract: This work aimed to establish  in vitro  selected rootstocks of  Prunus avium  and Gisela 6 (  Prunus cerasus  x  Prunus canescens  ) and compare the multiplication and rooting processes of shoots obtained in different culture conditions, in semi-solid media and SETIS  TM  bioreactors a system that alternates brief liquid immersion with aeration to enhance growth and shoot quality. Overall, the results demonstrate…

- **In Vitro Anti-Inflammatory and Anti-Diabetic Activities of Methanolic Extract of Sour Plum (Xymenia caffra) Leaves.** Jacob A et al., 2026. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202603.0866.v1>  
  From the abstract: This study evaluated the in vitro anti-inflammatory and antidiabetic activities of methanolic leaf extracts of Ximenia caffra (sour plum), a medicinal plant widely used in traditional healthcare systems across tropical Africa. caffra as a promising natural source for the development of plant-based anti-inflammatory and antidiabetic therapeutic

- **An efficient and reliable protocol on in vitro propagation of ‘Colt’ (Prunus avium F 299/2 x Prunus pseudocerasus Lind) rootstock of cherry.** Mir MA et al., 2023. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-3228203/v1>  
  From the abstract: Results:  The current study was carried out using two types of explants: forced (F 1 ) and unforced (F 2 ) and five types of sterilants were used to sterilize explants: 10% sodium hypochlorite (NaOCl) for 10 minutes (S1), 0.1% mercuric chloride (HgCl2) for 5 minutes (S2), ethyl alcohol for 10 seconds (S3), (S1) + (S3) & (S2) + (S3) for sterilization. A significantly higher rooting percentage was obtained in MS…

- **Use of Light Emitting Diodes on the In Vitro Rooting of Apple Tree Rootstocks.** Scolaro AMT et al., 2024. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202410.1742.v2>  
  From the abstract: This study presents a novel investigation into the use of Light Emitting Diodes (LEDs) for the in vitro rooting of 'Marubakaido' apple tree rootstocks, marking the first time this approach has been reported in the literature. This research not only contributes to the understanding of light effects on plant tissue culture but also suggests that the combination of blue and red LEDs can serve as a viable alternative to…

- **In Vitro Anti-Inflammatory Activity of Sour Cherry (Prunus cerasus L.) Seed Oil and Computational Safety Profiling.** Aydin T et al., 2026. Chemistry & biodiversity (open-access article; 1.5 h). <https://doi.org/10.1002/cbdv.71732>  
  From the abstract: This study aimed to evaluate the in vitro anti-inflammatory activity of sour cherry seed oils, including samples obtained by Soxhlet extraction and maceration, as well as ten commercial samples. Additionally, in silico ADMET profiling and molecular docking studies of the major fatty acids revealed favorable predicted safety profiles and strong binding affinities against the target enzymes, which, alongside the…

- **Genotype-Dependent Morphological and Antioxidant Responses of Wild Cherry (Prunus avium L.) to Salinity Stress In Vitro.** Vuksanović V et al., 2026. Plants (Basel, Switzerland) (open-access article; 1.5 h). <https://doi.org/10.3390/plants15091351>  
  From the abstract: This study aimed to assess the tolerance of four wild cherry (Prunus avium L.) genotypes (8-A, F-12, F-19, F-15) to salinity stress using the in vitro culture technique. They also align with current European and global priorities focused on identifying genetically suitable reproductive material for resilient afforestation and ecosystem restoration under increased environmental

### Week 11 · 2027-03-15 · Berries in vitro: Rubus, Ribes, haskap, Vaccinium

*Listed reading: about 12.5 hours.*

- **Chemical Characterization and In Vitro Evaluation of Antioxidant and Antimicrobial Activities of Vaccinium myrtillus L. Leaves from Estonia.** Vougiouklaki D et al., 2026. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202604.0594.v1>  
  From the abstract: In this study, dried leaves collected in Estonia were extracted using five solvents of different polarity (MeOH/H₂O 80:20, EtOH, H₂O, MeOH, and acetone). myrtillus leaves and their potential application in functional

- **Microencapsulated  Vaccinium floribundum  Kunth extract promotes angiogenesis and attenuates inflammation in  in vitro  and  in vivo  models.** Antognoni F et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.03.20.713210>  
  From the abstract: Recent developments in natural product formulation, notably microencapsulation, have been shown to improve the stability, bioavailability, and controlled release of bioactive compounds. These findings support the traditional use of  Vaccinium floribundum and highlight its potential for developing nutraceutical formulations targeting vascular and inflammatory

- **Exploring the neuroprotective potential of Saskatoon berry (Amelanchier alnifolia) extracts: antioxidant activity, hemocompatibility, and protection against Aβ-induced cytotoxicity in vitro.** Bernardes LMM et al., 2025. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-7585368/v1>  
  From the abstract: This study evaluated ethanolic and acetonic extracts of Saskatoon berry with respect to their phenolic and flavonoid content, antioxidant activity, hemocompatibility, cytotoxicity in neuronal and astrocytic cells. These findings provide foundational evidence for the antioxidant and protective properties of Saskatoon berry extracts and highlight the relative safety of the acetonic preparation, while underscoring the…

- **In vitro colonic fermentation of ultrasonicated blackberry (Rubus fruticosus) residues cv. Tupy.** Zafra-Rojas QY et al., 2022. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-1443630/v1>  
  From the abstract: Results showed that ultrasonicated blackberry residues (US-BR) presented low NFR (6.30 ± 1.27 mg) and a high percentage of DOM (93.70 ± 1.27%) in comparison with blackberry residues (BR), indicating high fermentability of the sample. The use of ultrasound improves the properties of the fibrous matrix of blackberry residues available for intestinal microbiota, obtaining final products of fermentation with possible…

- **Lingonberry (Vaccinium vitis-idaea L.) Health Effects – a Review of In Vitro and In Vivo Human Studies.** Pärnänen P et al., 2024. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202407.2217.v1>  
  From the abstract: This review examines the effects of lingonberry (Vaccinium vitis-idaea L.) on general and oral health. More studies on humans are

- **Regulatory mechanisms and biosynthesis of chlorogenic acid in Lonicera japonica: insights from tissue culture and inducer treatments.** Cheng J et al., 2025. Frontiers in plant science (open-access review; 2.5 h). <https://doi.org/10.3389/fpls.2025.1567140>  
  From the abstract: This review summarizes the recent research progress on L. Eventually, the future development trends of medicinal plant biotechnology are envisioned, aiming to provide a broader perspective for the in-depth study of medicinal plants and to promote continuous development and innovation in this

- **In Vitro Techniques to Domesticate Mortiño (Vaccinium floribundum Kunth) and Other Vaccinium Species: A Review.** Coronel Montesdeoca NT et al., 2025. Plants (Basel, Switzerland) (open-access review; 2.5 h). <https://doi.org/10.3390/plants14111596>  
  From the abstract: This review uses the Prisma methodology, identifying 47 studies on the in vitro cultivation of Vaccinium, but only five studies on the domestication of V. floribundum

### Week 12 · 2027-03-22 · Hazel, rooting, acclimatization and low-cost methods

*Listed reading: about 12.5 hours.*

- **Single-cell transcriptomic atlas reveals that vascular tissues orchestrate cell fate transitions to initiate adventitious root formation in tomato.** Yang S et al., 2025. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2025.12.27.696651>  
  From the abstract: We constructed a single-cell transcriptomic atlas of tomato (  Solanum lycopersicum ) AR development comprising 7,920 cells across 12 cell types. These results reframe  Arabidopsis as a derived rather than representative model for AR biology and identify molecular targets for enhancing vegetative

- **Physiological and transcriptomic analysis reveal the regulation of IBA-induced adventitious root formation in three stone fruit rootstock cuttings.** Zhang F et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-9961111/v1>  
  From the abstract: In this study, three continuous-cropping tolerant peach clonal rootstocks, including ‘GF677’, ‘Cadaman’, and ‘Zhongtao Kangzhen No.1’, were used to explore the physiological and molecular regulatory mechanisms of exogenous IBA on ARs development. This study systematically clarifies the regulatory mechanism of IBA-induced adventitious rooting in peach rootstocks and provides a theoretical basis for the genetic…

- **Modulating Adventitious Root Morphogenesis in Eriobotrya japonica Semi- Hardwood Cutting Through the Interaction of Plant Growth Regulator Application and Substrate Composition.** kant C et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-10132570/v1>  
  From the abstract: Cocopeat was found to be the most effective rooting medium, resulting in earlier sprouting and better root development compared to soil.The interaction effect revealed that IBA (850 ppm) combined with cocopeat recorded minimum days for bud emergence and sprouting, whereas PBZ (80 ppm) with vermicompost produced superior root length and survival percentage. Overall, treatment combination of PBZ @ 80 ppm with…

- **Influence of spectral qualities on morphophysiological and biochemical parameters at the end of the in vitro period and during acclimatization of Gomesa flexuosa.** Cabral NN et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-10424798/v1>  
  From the abstract: The results demonstrated that spectral quality significantly modulated plant physiological and structural responses. It can be concluded that manipulating light spectral quality is an efficient strategy to optimize in vitro cultivation and improve ex vitro adaptation of Gomesa flexuosa, contributing to more efficient protocols for micropropagation and conservation of ornamental

- **Influence of different spectral qualities on the morphology and physiology of Cattleya crispa lindl. (Orchidaceae) during in vitro cultivation and plant acclimatization.** Seledes RM et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-10424742/v1>  
  From the abstract: Abstract    This study evaluated the influence of different spectral light qualities during  in vitro  cultivation on the morphological and physiological development of  Cattleya crispa  L. It is concluded that the blue/red combination is the most suitable for optimizing growth, vegetative development, and  ex vitro  acclimatization of  Cattleya crispa  , and is recommended for micropropagation and conservation…

- **Regulatory Pathways of the Maturation-Related Decline in Adventitious Root Formation in Forest Tree Species.** Cordeiro D et al., 2026. Plants (Basel, Switzerland) (open-access review; 2.5 h). <https://doi.org/10.3390/plants15132054>  
  From the abstract: This review describes the evolution of our understanding-from the traditional role of plant growth regulators to current findings on cellular signaling-regarding the maturation-related decline of adventitious rooting in forest species. Specific and dynamic modifications of the interactions between the cell wall and cytoskeleton could be possible targets for hormonal, developmental, environmental, and epigenetic…

- **Transcriptomic and Epigenetic Reprogramming in Solanum tuberosum L. Micropropagation: A Systematic Review of Elicitor-Driven Acclimatization and Scalable Biofactories.** Sarchi GAJ et al., 2026. International journal of molecular sciences (open-access review; 2.5 h). <https://doi.org/10.3390/ijms27209288>  
  From the abstract: Adhering to PRISMA 2020 guidelines for systematic reviews, we conducted a structured search across Scopus, Web of Science, and ScienceDirect (January 2010 to August 2026). We delineate a comprehensive translational framework to the transition from empirical micropropagation to targeted, genomics-informed biofactory

---

## Block 4 · Weeks 13–16 · Fungi: lignin, hemicellulose and wood decay

**Season (Apr) and practice.** Thaw. Inspect the chip beds and last year's buried wood; note which decay types are present.

### Week 13 · 2027-03-29 · White rot enzymology: lignin and hemicellulose

*Listed reading: about 12.5 hours.*

- **Resistance of birch wood modified with sorbitol-citric acid to white-rot decay and weathering.** Ahmed SA et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-9615371/v1>  
  From the abstract: This study evaluates the decay and outdoor weathering resistance of silver birch (  Betula pendula  ) wood modified with a sorbitol-citric acid (SorCA) system. In general, SorCA modification showed great potential to improve the durability of birch wood with enhancing the biological durability and weathering

- **Fungal Functional Differentiation in Grapevine Esca: From Pioneer Vascular Pathogens to White-Rot Basidiomycetes.** Gramaje D et al., 2026. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202604.1934.v1>  
  From the abstract: Here, we revisit grapevine esca through a fungal-biology-centred framework focused on Phaeomoniella chlamydospora, Phaeoacremonium minimumand white-rot basidiomycetes, especially Fomitiporia mediterranea. We therefore propose that “esca resistance” should be interpreted not as a unitary host trait, but as a multidimensional consequence of fungal functional differentiation, host physiology and environmental…

- **Separating the effects of brown-rot and white-rot fungi on crystalline cellulose using Raman spectroscopy.** Ahlawat A et al., 2025. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.1101/2025.10.06.680762>  
  From the abstract: To better understand these mechanisms, we developed a Raman spectroscopy-based method to study cellulose decomposition by two white-rot fungi (  Bjerkandera adusta and  Trametes versicolor ), a brown-rot fungus (  Fomitopsis pinicola ), and a  Stereaceae species of uncertain decay type. Moreover, this approach can be adapted for use with other substrates or chemical processes and could be enhanced by integrating…

- **Ecologically inspired assembly of a  Bacillales  synthetic community for lignin degradation.** Zhou Q et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.08.24.746789>  
  From the abstract: Here, we establish a framework for designing lignin-degrading synthetic microbial communities (SynComs) by integrating top-down ecological filtering with bottom-up trait-based selection. Our work highlights the potential of SynComs for lignin degradation and shows how rationally designed, functionally partitioned communities can enhance lignin

- **The FfMYB15-FfLAC9 Module Couples Mycelial Lignin Degradation to Fruiting Body Morphogenesis in Flammulina filiformis.** Liu N et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-10783605/v1>  
  From the abstract: Through genome-wide and expression profiling, we identified FfLAC9 as a key gene associated with the transitions from ligninolytic metabolism to fruiting body morphogenesis in  Flammulina filiformis  . filiformis  , even related

- **Bioremediation of Synthetic Dyes by White-Rot Fungi: Enzymatic Mechanisms, Biosorption, and Environmental Applications.** Ferreira ACB et al., 2026. Molecules (Basel, Switzerland) (open-access review; 2.5 h). <https://doi.org/10.3390/molecules31071085>  
  From the abstract: Here we review the ligninolytic capacity of white-rot fungi and their specialized enzymatic systems for environmental sustainability. The primary points are: (i) the biochemical mechanisms of the ligninolytic system of laccases and peroxidases during dye degradation; (ii) the influence of operational parameters such as pH, temperature, and nutrient availability on fungal metabolic efficiency; (iii) the diverse…

- **Lignin-Degrading Enzymes and the Potential of Pseudomonas putida as a Cell Factory for Lignin Degradation and Valorization.** Zhou Q et al., 2025. Microorganisms (open-access review; 2.5 h). <https://doi.org/10.3390/microorganisms13040935>  
  From the abstract: This review explores the various mechanisms of lignin breakdown by microorganisms, with a focus on P. putida can be engineered to efficiently convert lignin into valuable bioproducts, offering sustainable solutions for lignin valorization in industrial

### Week 14 · 2027-04-05 · Deadwood and wood-decay succession

*Listed reading: about 10.5 hours.*

- **Inoculum-to-interface distance tunes productivity in static liquid cultures of wood-decay fungi.** Dimitriadis P et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.10.13.758717>  
  From the abstract: We developed a time-lapse scanning and image analysis platform to visualise the process of pellicle formation across five white-rot fungal species, of which  Trametes versicolor formed the thickest, heaviest pellicles and completed formation fastest. By exposing the most relevant control variables, this work provides a quantitative basis for designing reliable liquid-state surface fermentations for emerging…

- **Prediction of Lignocellulose Degradation Potential of Wood Decay Fungi using Comparative Genomic Analysis.** Tantry S et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.06.15.732456>  
  From the abstract: Here, we sequenced and annotated the genome of the agaricomycete  Crepidotus cesatii CBS 511.95 and explored its genome and predicted enzymatic content in a comparative context. cesatii is another representation of the continuum of wood decaying modes between white and brown rot fungi combining genetic features of both types of

- **A Natural Hybrid Zone Between Divergent Ecotypes of a Wood-Decay Fungus in Fennoscandia.** Ekeberg IM et al., 2026. Authorea Preprints (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.22541/au.177499249.99631154/v1>  
  From the abstract: In Fennoscandia, two distinct ecotypes of the wood-decay fungus   Meruliopsis taxicola  co-occur: a Coastal lineage associated with southern arid habitats and a Continental lineage found in inland old-growth forests. Given the postglacial migration routes into Fennoscandia of many organisms, we hypothesize that similar patterns may be common in other fungal species in the

- **Phenotypic Variation Reveals Contrasting Ecological Strategies in Wood-Decay Fungal Ecotypes Across a Hybrid Zone.** Ekeberg IM et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.04.09.717513>  
  From the abstract: Wood decay fungi are adapted to growth and decay under different environmental conditions, but we have limited insight into the intraspecific variability in fungal growth and decay. taxicola ecotypes consistent with contrasting life-history

- **Pomegranate Woody Mycobiota Associated with Wood Decay.** Bergamaschi V et al., 2025. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202502.1300.v1>  
  From the abstract: This study investigates the fungal microbiota associated with symptomatic pomegranate wood using a combined approach of traditional fungal isolation and ITS2 metabarcoding analysis. This study highlights the value of integrative approaches for understanding and managing fungal-associated wood diseases in pomegranate

- **Differential inhibition of bark endophytes and a wood-decay fungus by inner bark of Sorbus commixta.** Koyama M et al., 2026. Scientific reports (open-access article; 1.5 h). <https://doi.org/10.1038/s41598-026-51474-2>  
  From the abstract: In addition, we examined the antifungal activity (AFA) of S. commixta provides a habitat for endophytic fungi in the outer bark, but little or no habitat in the inner bark, likely due to the selective pressure of hydrogen cyanide from cyanogenic glycosides in the inner

- **Differences in mycelial turnover and persistence of wood-decay fungi at the microscale.** van Bokhoven RIJ et al., 2026. The New phytologist (open-access article; 1.5 h). <https://doi.org/10.1111/nph.70957>  
  From the abstract: In this study, we compared microscale persistence of fungal hyphae using microfluidic chip technology and visual quantification of hyphal degradation and turnover across six different wood-decay Basidiomycete species. Our results suggest that hyphal turnover has a genetic basis linked to species ecology yet is also shaped by environmental factors such as carbon availability, highlighting the dynamic nature of fungal…

### Week 15 · 2027-04-12 · Litter saprotrophs and decomposition in soil

*Listed reading: about 12.5 hours.*

- **From shared genes to staged decay: ecosystem-specific genomic potential for litter decomposition in soils.** Küsel K et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-9962094/v1>  
  From the abstract: We paired standardized green and rooibos tea-bag decomposition assays across 3–24 months with 295 soil metagenomes from 264 global sites. By showing that ecosystem differences in decomposition arise from the stage-specific distribution of shared enzymatic functions rather than their presence alone, this work shifts microbial trait inference beyond gene inventories and provides a mechanistic genomic framework for…

- **Functional Roles of Microbial Communities in Litter Decomposition Across Pure and Mixed Forest Types.** Lili Z et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-8987759/v1>  
  From the abstract: In this study, we examined litter decomposition in three forest stand types—pure  Robinia pseudoacacia  , pure  Platycladus orientalis  , and mixed  R. Conclusions  These findings demonstrate that mixed plantations enhance microbial-mediated litter decomposition and nutrient restoration, highlighting their role as effective strategies for improving soil fertility and ecosystem functioning in temperate

- **Land-type conversion reshapes microbial engines: decoding litter decomposition dynamics in the Yellow River wetland soils.** Lin Q et al., 2025. Authorea Preprints (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.22541/au.175612522.25426259/v1>  
  From the abstract: Results indicated that land-use conversion significantly modulates the facilitative role of soil microbiota in wetland litter decomposition processes Agricultural reclamation on wetland changed microbial habitat and accelerated the litter decomposition 35.7-38.05% and the net release of total carbon 4.15-9.78%. Conclusively, land-type conversion in the Yellow River wetland soil reshapes the microbial engines,…

- **Latitudinal Patterns of First-Order Root and Leaf Litter Decomposition: Soil Microbial Networks Mediate Decomposition Dynamics of Coniferous Plantations.** Pan L et al., 2025. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-6788364/v1>  
  From the abstract: Methods  We conducted a three-year litter decomposition experiment using two dominant coniferous species in northeastern China, across four locations within their natural distribution range. Our study highlights the distinct and seasonally dependent effects of bacterial and fungal interactions within their respective networks on litter

- **Saprotrophic soil fungus dissolves lithium lepidolite through inositol rescue metabolism.** LaBonte S et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.07.28.741394>  
  From the abstract: In this study, we investigated the metabolic response of a model fungus during growth on lithium (Li) ore to elucidate the mechanisms underpinning biologically mediated mineral weathering and subsequent metal mobilization. These findings provide a foundation for sustainable biomining and bio-based recovery of lithium and other critical metals, offering a lower-impact alternative to conventional extraction

- **Endophytes Across the Plant Life Cycle: Potential Roles in Plant Protection, Litter Decomposition, and Nutrient Cycling.** Sun Y et al., 2026. Plants (Basel, Switzerland) (open-access review; 2.5 h). <https://doi.org/10.3390/plants15162536>  
  From the abstract: This review examines how a subset of endophytes helps maintain ecosystem function in living plants, senescent tissues, litter, and associated microbial environments. In the future, longitudinal, strain-resolved, multi-omics, and synthetic-community studies will be conducted to verify the cross-stage connections and offer a microbial framework for plant protection, litter management, and ecological

- **Pelodera: cosmopolitan phoretic saprotrophs and neglected models for origins of nematode parasitism.** Airs PM. et al., 2025. Parasites & vectors (open-access review; 2.5 h). <https://doi.org/10.1186/s13071-025-07041-1>  
  From the abstract: To renew appreciation for these neglected model organisms, this review collates available literature to detail Pelodera associations across mammalian and invertebrate hosts and discusses traits that drive host association such as dauer formation, waving (nictation), phoresy, and tissue invasion. elegans and obligate nematode parasites with similar niches such as hookworms, lungworms, Strongyloides, and…

### Week 16 · 2027-04-19 · Fungal-bacterial interactions and the hyphosphere

*Listed reading: about 12.5 hours.*

- **Hyphosphere Hunting Grounds: Fungal Hyphae Guide a Protist Predator to its Bacterial Prey.** Abeysinghe G et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.11.22.768452>  
  From the abstract: Here, we show that the hyphae of a plant pathogen guide bacterivorous protists into bacterial habitats, transforming a fungal dispersal route into a potential hunting ground. Together, these findings extend the fungal-highway concept beyond microbial transport, identifying pathogenic fungal hyphae as multi-kingdom ecological corridors where physical guidance, community assembly and predator-associated effects on…

- **Cytokine-Based Diagnostic Accuracy for Postoperative Endophthalmitis: Implications for Bacterial–Fungal Differentiation.** Escarião P et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-11053079/v1>  
  From the abstract: We reanalyzed a previously described cohort to determine the diagnostic accuracy of vitreous cytokines for distinguishing infectious endophthalmitis from non-infectious controls and for predicting culture positivity, and explored optical coherence tomography (OCT) central macular thickness as an additional biomarker correlate. Affected eyes showed greater central macular thickness than fellow eyes, a structural…

- **Reconstructing the hyphosphere using a hyphal release-capture soil microcosm.** Abeysinghe G et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.05.26.727979>  
  From the abstract: Here, we present a soil-mimetic microcosm that enables controlled reconstruction and recovery of hyphosphere bacterial communities embedded within plant-associated soil. Together, these findings establish the novel hyphal release-and-capture microcosm as a reproducible, ecologically grounded platform for studying hyphosphere-associated bacterial communities in plant-associated

- **Fungal-bacterial interactions enhance bacterial but constrain fungal resistance and recovery to extreme heat across soil moisture levels.** Shi J et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.11.09.765442>  
  From the abstract: Here, we conducted a soil microcosm experiment with a bacterial species (  Pseudomonas putida KT2440) paired with one of four  Trichoderma species (  T. Together, our findings reveal that fungal-bacterial interactions can stabilize one microbial partner while increasing the vulnerability of the other, highlighting the contrasting consequences of biotic interactions under climate

- **Fungal-bacterial interaction unaffected by heatwave conditions.** Moreno-Druet M et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.04.29.721557>  
  From the abstract: We investigated whether heatwave temperature influence BFIs and the mechanism supporting the interaction. Understanding these mechanisms is crucial for improving predictions of microbial community dynamics and ecosystem functioning in warming

- **Bacterial-fungal interactions: connections and consequences.** Hall RA et al., 2026. Essays in biochemistry (open-access review; 2.5 h). <https://doi.org/10.1042/ebc20250037>  
  From the abstract: With recent advances in BFI analysis now providing increasingly detailed resolution of BFIs and their function in the dialogue between interkingdom microbial communities and their growth environment, we can now gain better insight into these fundamental processes. Finally, we endorse the perspective that interkingdom microbial communities should be considered as structured, interdependent networks with analogy to…

- **Fungal-bacterial interactions in the respiratory tract: from microbial interplay to clinical implications.** Pauls LG et al., 2026. mBio (open-access review; 2.5 h). <https://doi.org/10.1128/mbio.02330-25>  
  From the abstract: The respiratory tract harbors complex, dynamic microbial communities during infection, including bacteria (e.g., Pseudomonas aeruginosa and Staphylococcus aureus), fungi (e.g., Aspergillus fumigatus and Cryptococcus neoformans), and the resident respiratory microbiota. This minireview summarizes recent advances in understanding these complex microbial interactions and highlights key knowledge gaps and future…

---

## Block 5 · Weeks 17–20 · Mycoremediation

**Season (May) and practice.** Planting season. Establish or refresh the shaded chip bed; hole-per-day resumes when soil crumbles.

### Week 17 · 2027-04-26 · Mycoremediation of organic pollutants

*Listed reading: about 12.5 hours.*

- **Coconut filters woven using Native Hawaiian techniques capture coastal microplastic and sunscreen pollution and support fungal bioremediation.** Wang VH et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.09.05.749617>  
  From the abstract: Here we evaluate coconut husk, an abundant and biodegradable agricultural byproduct, as a dual-function platform for physical pollutant capture and microbial bioremediation applications. Overall, this work introduces a form of natural innovation for pollution clean-up, building on coconut-based materials, traditional techniques, and microbial resilience to create a sustainable and cost-effective

- **Biochar-immobilized Fungal Consortia for Enhanced Soil Bioremediation.** Siqueira AH et al., 2025. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-7545057/v1>  
  From the abstract: This study investigates the potential of a fungal consortium—including  Clonostachys rosea  CCMIBA_R018,  Purpureocillium lilacinum  CCMIBA_R014, and  Bjerkandera  sp. This strategy is particularly novel, as most bioinoculants do not directly address pollutant

- **Mapping of levels of oxidative enzymes in the fruiting bodies of the fungus, Pleurotus ostreatus to different substrates for use as an agent in bioremediation.** Kuufam A et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-8720860/v1>  
  From the abstract: The results of this study have demonstrated that SD has the highest biological efficiency followed by CC and trailed by CF. Additionally, the mapping of enzyme activity can contribute to the selection or genetic improvement of fungal strains with higher bioremediation

- **Filamentous Fungi as Bioremediation Agents of Industrial Effluents: A Systematic Review.** Rosa FM et al., 2024. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202402.0618.v1>  
  From the abstract: This study aimed to assess the collective body of research on using white and brown rot fungi to remove phenolic compounds from industrial effluents. Geographically, Italy, Spain, Greece, India, and Brazil emerged as the most prominent countries in publications related to this area during the evaluated

- **Application of fungal biomass of the genus Pleurotus in the bioremediation of Doce River waters after the crime disaster in Mariana/MG: an analysis between the years 2015 and 2018.** Santos MPO et al., 2024. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-4335579/v1>  
  From the abstract: This study thus proposes to investigate the bioremediation potential of three Pleurotusspp. Therefore, the findings suggest that the genus Pleurotusholds significant biotechnological promise for the bioremediation of contaminated or deteriorated

- **Multi-omics insights into bacterial and fungal bioremediation of Potentially Toxic Elements (PTEs): a critical overview of their applications.** Gatto MC et al., 2026. World journal of microbiology & biotechnology (open-access review; 2.5 h). <https://doi.org/10.1007/s11274-026-05253-w>  
  From the abstract: This review examines the major advances of the last decade in the application of genomics, transcriptomics, proteomics, and metabolomics and their integration, to investigate molecular mechanisms of microbial adaptation to PTE contamination, supporting the selection of suitable microorganisms or microbial communities and the development of more effective bioremediation strategies. Finally, the review also addresses…

- **The Life Cycle Assessment of Filamentous Fungi in Pharmaceutical Bioremediation and Wastewater Management: A Critical Review.** Dejus B et al., 2026. ACS ES&T water (open-access review; 2.5 h). <https://doi.org/10.1021/acsestwater.5c01343>  
  From the abstract: The effluent from wastewater treatment plants (WWTPs) is a primary source of pharmaceuticals in aquatic systems. This critical review aims to provide insights into optimizing fungal-based treatment systems and identify future research directions to enhance the integration of fungal-based methods into existing wastewater treatment plants for pharmaceutical

### Week 18 · 2027-05-03 · Fungi and pesticides

*Listed reading: about 12.5 hours.*

- **Enhancing chlorpyrifos degradation and plant growth through biochar-assisted microbial remediation.** M K et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-9504971/v1>  
  From the abstract: This study evaluated an integrated plant–microbe–biochar system for the remediation of CPF-contaminated soils. and biochar amendment constitutes a promising, eco‑compatible strategy for enhancing CPF degradation and restoring the productivity of contaminated agricultural

- **Degradation of chlorpyrifos and other pesticides by isolated bacteria under aerobic and anaerobic conditions.** Duc H et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-8476655/v1>  
  From the abstract: Abstract    Chlorpyrifos is a widely used pesticide worldwide, and its residues are commonly found in water, soil, sediments, and fruits. This study elucidates the mechanism of chlorpyrifos degradation by two bacterial mixtures, and the differences between in vitro and ex situ

- **Optimization of Sulfonylurea Herbicide Degradation by Composite Microbial Agents and Their Application in Soil.** Li X et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-9071993/v1>  
  From the abstract: In this study, the degradation capacity of a composite microbial agent toward 12 sulfonylurea herbicides was systematically evaluated, and four representative herbicides were selected for environmental factor analysis. Microbial community analysis further revealed that the dominant bacterial genera in the composite inoculum mainly included  Pseudomonas  ,  Achromobacter  , and  Variovorax  , and the community…

- **Microbial Communication Drives Division of Labor in SynComs for Herbicides Degradation.** Chu H et al., 2025. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-8076029/v1>  
  From the abstract: To address this issue, we employed a “top-down” strategy to construct two synthetic microbial communities (SynComs YKB and HKB) that significantly enhanced the co-degradation of multiple herbicides under both laboratory and soil conditions. This study presents an efficient bioaugmentation strategy to alleviate herbicide residues in black soil ecosystems, while simultaneously offering new insights into the…

- **Short-Term Pesticide Exposure Reshapes Soil Fungal Communities in a Soil-Dependent Manner.** Řezáčová V et al., 2026. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202606.1987.v1>  
  From the abstract: We assessed the short-term direct effects of eight pesticides on fungal abundance, alpha diversity, community composition, and trophic structure across three agricultural soils. These findings support soil-specific risk assessment of pesticide impacts on soil

- **Microbial consortia for pesticide biodegradation: mechanisms, cross-class pathways, and translational challenges.** Lavanya E et al., 2026. Biodegradation (open-access review; 2.5 h). <https://doi.org/10.1007/s10532-026-10368-w>  
  From the abstract: Because pesticide degradation in natural environments is rarely achieved by single microbial species, this review critically synthesizes evidence on multi-species microbial consortia-natural, synthetic, and genetically engineered for the biodegradation of six major pesticide classes: organophosphates, carbamates, pyrethroids, neonicotinoids, organochlorines, and triazines. To date, this is the review to integrate…

- **Bioremediation of Environmental Neonicotinoids Thiamethoxam and Clothianidin Contamination: Ecological Toxicity, Microbial Resources, Degradation Pathways, and Associated Enzymes.** Sun S. et al., 2026. Microorganisms (open-access review; 2.5 h). <https://doi.org/10.3390/microorganisms14102190>  
  From the abstract: However, their frequent application results in inevitable contamination of soil and water environments, posing potential ecological risks and threats to human health. This review deepens our understanding on microbial degradation mechanisms of THX and CLO, and provides theoretical and practical bases for the bioremediation of environmental THX and CLO

### Week 19 · 2027-05-10 · Spent mushroom substrate, Pleurotus, Stropharia in real soil

*Listed reading: about 12.5 hours.*

- **Spent mushroom substrate adsorbs fusaric acid, stabilises the cucumber rhizosphere microbiome, and alleviates Fusarium wilt.** Qu Y et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-8677187/v1>  
  From the abstract: Here we show that spent mushroom substrate (SMS) derived from  Lentinula edodes  reduces FA bioavailability through adsorption and thereby alleviates FA-driven rhizosphere dysbiosis and disease aggravation. Together, our results support an adsorption-centred, microbiome-dependent mechanism whereby SMS immobilises FA, protects sensitive beneficial bacteria, stabilises the rhizosphere microbiome and suppresses…

- **Spent Mushroom Substrate Adsorbs Fusaric Acid to Protect the Cucumber Rhizosphere Microbiome and Alleviates Fusarium Wilt.** Qu Y et al., 2025. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2025.12.31.697147>  
  From the abstract: Herein, we investigated the relationship between SMS and this virulence factor. This highlights the potential of SMS as a sustainable and microbiome-friendly strategy for managing soil-borne

- **Control of Meloidogyne javanica with Pleurotus djamor spent mushroom substrate.** Lopes AD et al., 2022. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-2114638/v1>  
  From the abstract: For this reason, this study aimed to evaluate the potential of spent mushroom substrate (SMS) from Pleurotus djamor cultivation in the control of Meloidogyne javanica in lettuce and assess its effects on plant resistance enzymes and soil biological activity. javanica in

- **Mycelium of Pleurotus ostreatus Effectively Reduces the Population of the Sugar Beet Cyst Nematode Heterodera schachtii.** Nelke R et al., 2025. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202510.1672.v1>  
  From the abstract: Mycelia of this edible mushroom were tested in a pot laboratory test, showing a high protective potential. schachtii population was observed, and its reduction was

- **Spent Mushroom Substrate (SMS) as a Potential Casing Material for Commercial Cultivation of Calocybe indica: Improved Mineral Profile and Microbial Advantages.** Basir R et al., 2024. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-5011964/v1>  
  From the abstract: We examined the physio-chemical properties, and microbial flora especially bacterial composition using MALDI-TOF in both LS and SMS, along with the total yield, biological efficiency, mineral content, and total phenolic and flavonoid contents of mushrooms grown on these substrates. In conclusion, LS proved more effective in maximizing yield, while SMS emerged as a sustainable alternative with the enhanced…

- **From waste to resource: circular valorization of spent mushroom substrate into biochar and advanced materials.** Sunil A et al., 2026. Frontiers in chemistry (open-access review; 2.5 h). <https://doi.org/10.3389/fchem.2026.1768384>  
  From the abstract: In biofuel production, SMS has shown that it is valuable in fermentation into bioethanol with enzyme action. This review examines the diverse uses of SMS, focusing on its potential as a biochar, biofuel and material precursor, and highlights the technological challenges and opportunities for optimizing the conversion

- **Valorisation of spent mushroom substrate by secondary microbial fermentation.** Baker PW et al., 2026. Applied microbiology and biotechnology (open-access review; 2.5 h). <https://doi.org/10.1007/s00253-025-13696-8>  
  From the abstract: Secondary fermentation has found uses in the production of biofuels, as a preserved ruminant feed, for enzyme production, in the formation of microbial compounds, and as an amended fertiliser. This review article has shown that research into secondary fermentation of SMS has been a relatively new field occurring over the past

### Week 20 · 2027-05-17 · Fungi and metals: immobilise, accumulate, never destroy

*Listed reading: about 12.5 hours.*

- **Cadmium and Lead Tolerance of Filamentous Fungi Isolated from Contaminated Mining Soils.** Ramos Suarez DE et al., 2025. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202505.0940.v1>  
  From the abstract: In this work, six filamentous fungi tolerant to high concentrations of these metals were identified by macroscopic and microscopic morphological characteristics, as well as molecularly, through conserved regions of internal transcribed spacers (ITS). This study lays the groundwork for exploring tolerance mechanisms and evaluating the efficacy of native fungal isolates in mitigating heavy metal

- **Lead (Pb) tolerance in the ectomycorrhizal fungi Suillus brevipes and S. tomentosus.** Leary W et al., 2024. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-4876672/v1>  
  From the abstract: Here we investigate Pb tolerance in Suillus brevipes and S. Our research contributes for understanding fungal metal tolerance and paves the way for future work addressing the mechanisms of Pb tolerance and the potential for using Suillus in the recovery of contaminated

- **A survey of Bacterial and Fungal Community Structure and Functions in Two Long-term Metalliferous Soil Habitats.** Chauhan A et al., 2025. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-6414247/v1>  
  From the abstract: Abstract    This study investigated the bacterial and fungal communities, along with their functional gene profiles, in two long-term heavy metal-contaminated sites in the United States: the Savannah River Site (SRS) and the Oak Ridge Reservation (ORR). These findings highlight the adaptive strategies of soil microbiomes in mercury-contaminated environments, emphasizing their potential role in bioremediation and…

- **Metals Transfer in Mushroom Tricholoma matsutake from Regional High Geochemical Background Areas: Environmental Influences and Human Health Risk.** Wang C et al., 2024. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202407.2402.v1>  
  From the abstract: matsutake grows on acidified soils (pH=3.95–6.56) and metals showed strong heterogeneity with Fe, Mn, Zn and Cu ranged at 16–201, 0.046–8.58 g kg–1 and 22.6–215, 3.7–155 mg kg–1. matsutake consumption from geochemical high background

- **Inter- and intra-specific metal tolerance variation in ectomycorrhizal fungal Suillus species.** Fletcher J et al., 2024. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-4031065/v1>  
  From the abstract: Here we investigate cadmium (Cd) and zinc (Zn) tolerance in S. Our study sets the groundwork for further investigation into the genetic basis of Suillus metal tolerance and whether and how it impacts pine mycorrhizal

- **Fungal fuel cells: an environmentally friendly approach to addressing heavy metal pollution and electricity production.** Altaf MT et al., 2026. Frontiers in microbiology (open-access review; 2.5 h). <https://doi.org/10.3389/fmicb.2026.1825368>  
  From the abstract: This review aims to provide a general overview of the fungal fuel cells as a method of bioremediation to remove toxic heavy metals and while simultaneously generating electricity. By exploring the potential of fungal fuel cells, the review provides insight into a future where heavy metal pollution is effectively curtailed while contributing to sustainable energy production, thereby fostering a cleaner and healthier…

- **Arbuscular mycorrhizal fungi as integrative modulators of plant tolerance to drought, salinity, and heavy metal stress: mechanistic insights and future directions.** Abdallah MM et al., 2026. Journal, genetic engineering & biotechnology (open-access review; 2.5 h). <https://doi.org/10.1016/j.jgeb.2025.100636>  
  From the abstract: This review synthesizes recent advances in understanding the physiological, biochemical, and molecular mechanisms by which AMF confer stress tolerance. By integrating mechanistic insights across drought, salinity, and heavy metal stress, it emphasizes the convergence of AMF-mediated signaling pathways and cross-tolerance mechanisms that underpin plant

---

## Block 6 · Weeks 21–24 · Earthworms and soil fauna

**Season (Jun) and practice.** Spadeful counts after rain; set up the worm feeding trench. No purchased worms on open ground.

### Week 21 · 2027-05-24 · Earthworms as ecosystem engineers

*Listed reading: about 12.5 hours.*

- **Earthworm Burrows in Glacial Till: Spatial Distribution and Hydrological Function.** Krogh PH et al., 2025. Authorea Preprints (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.22541/au.175429651.13248014/v1>  
  From the abstract: This study maps the spatial structure of earthworm macropores in a Danish field under winter wheat and annual crop rotation from 2011 to 2014. These findings highlight the functioning of earthworm burrows in structured glacial till soils, with important implications for groundwater recharge and solute

- **Statistical optimization and ecotoxicological validation of a hydrolytic detoxification pathway for carbofuran using earthworm gut-associated Bacillus paralicheniformis PPH2.** Shit P et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-9253134/v1>  
  From the abstract: This study investigated the bioremediation potential of  Bacillus paralicheniformis  PPH2, a specialized symbiont isolated from a unique ecological niche, the gastrointestinal tract of the indigenous paddy field earthworm  Glyphidrilus  sp. This study offers a scientifically sound mechanism of restoring soil health and safeguarding terrestrial ecosystems against pesticide degradation by enhancing the gap between…

- **Altered surface behaviour in earthworms (Lumbricus terrestris) under artificial light at night.** Cai J et al., 2025. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-5610069/v1>  
  From the abstract: Here, we examined these for the earthworm Lumbricus terrestris L., an ecosystem engineer that frequently surfaces at night. terrestris nighttime surface behaviour, but this may have limited impacts on the short-term C

- **Earthworm extract uncouples turbidity from colony recovery in a salt-stressed Bacillus-like isolate.** Liu W et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-9570797/v1>  
  From the abstract: This study examined whether earthworm extract promotes growth of saline-soil-derived  Bacillus  -like bacteria under NaCl stress or instead changes the bacterial stress state. The findings indicate that OD-based growth estimates should be paired with colony counts or cell-state assays when evaluating organic amendments for microbial salt-stress

- **Synergism is not the primary aspect of microbe-earthworm interactions in warm temperate forest soil food webs.** Yoshikawa Y et al., 2025. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-6689570/v1>  
  From the abstract: This study aims to empirically verify this hypothesis.Methods In a warm temperate region, the six components of decomposer food webs, annual litterfall mass, fine root mass, forest floor turnover rate, soil organic matter content, CO2 emission rate from the soil, and endogeic earthworm biomass were assessed in each four stands of two forest types—labile litter-producing deciduous and recalcitrant litter-producing…

- **Earthworm Coelomocytes and Coelomic Fluid: Innate Immunity, Toxicological Responses, and Research Applications.** Bjedov D et al., 2026. Animals : an open access journal from MDPI (open-access review; 2.5 h). <https://doi.org/10.3390/ani16121921>  
  From the abstract: This review summarises current knowledge regarding the classification, characteristics, immune functions, toxicological responses, and applied significance of earthworm coelomocytes and coelomic fluid, with particular emphasis on their role in environmental monitoring and potential biomedical

- **A Bibliometric Analysis on Research Progress of Earthworms in Soil Ecosystems.** Chen J et al., 2024. Biology (open-access review; 2.5 h). <https://doi.org/10.3390/biology13060385>  
  From the abstract: Therefore, we conducted a bibliometric analysis of the literature published during 1900-2022, which was collected from the Web of Science Core Collection (WoS). This study can help us to better understand the relevant subject categories, journals, countries, institutions, authors and articles and identify the research hotspots and emerging trends in the field of soil earthworm

### Week 22 · 2027-05-31 · Earthworms, fungi, guts and vermicompost

*Listed reading: about 12.5 hours.*

- **A meta-analysis on the effects of pollutants on the earthworm microbiota.** Raassina TM et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.09.14.751390>  
  From the abstract: Here, we aim to synthesize data from across 159 articles to identify consistent global patterns and gaps in the study of earthworms’ microbial communities. We suspect the microbiota response to pollution to be host-species specific, but the lack of data severely limited our ability to further elucidate the effect of pollution on earthworm

- **Toxicokinetics of a Pesticide Mixture in Earthworms Reveal Concentration-Dependent Bioaccumulation and Limited Interactions.** Gollot L et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.09.03.749139>  
  From the abstract: We investigated the toxicokinetics of a binary mixture of imidacloprid and epoxiconazole in the earthworm  Aporrectodea caliginosa . This finding questions the use of single, concentration-independent bioaccumulation factors for hazard assessment and highlights the value of integrated TKTD

- **No mate, no problem: molecular mechanisms involved in parthenogenesis in the cosmopolitan earthworm Aporrectodea trapezoides (Annelida, Clitellata).** SOSA ID et al., 2024. Authorea Preprints (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.22541/au.173349237.75610341/v1>  
  From the abstract: We analyse 30 individuals from four localities where both forms appear in order to understand the evolutionary mechanisms related to parthenogenesis. trapezoides, but also present insights into the origin and persistence of parthenogenesis in

- **Shewanella  is a putative producer of polyunsaturated fatty acids in the gut soil of the composting earthworm  Eisenia fetida.** Wittlinger J et al., 2024. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.1101/2024.03.31.587473>  
  From the abstract: This study unveiled a distinct gut soil ecosystem from input compost and output castings in fatty acid profile as well as type and abundance of organisms. This study suggests that earthworms accumulate PUFAs produced from bacteria, especially  Shewanella, activated through the gut

- **Microbial and enzymatic dynamics during kitchen waste vermicomposting with contrasting carbon-rich substrates: Implications for biodegradation and quality.** Liégui GS et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-10371197/v1>  
  From the abstract: This study evaluated the microbial and enzymatic profile during vermicomposting of organic kitchen waste (OKW) using the African earthworm  Eudrilus eugeniae  , specifically testing the impact of three carbon-rich amendments: grass clippings, sawdust, and cardboard waste. The total coliform counts fell below WHO safety thresholds

- **Deciphering the nitrogen-promoting effect of vermicompost: from a complex organic matrix to synthetic microbial communities.** Li Y et al., 2026. Frontiers in plant science (open-access review; 2.5 h). <https://doi.org/10.3389/fpls.2026.1946342>  
  From the abstract: This review focuses on the central theme of synergy between the substrate and microbial modules, including the overall effects of vermicompost on nitrogen, mechanisms analyzed at the omics level, the mining of functional microbial resources and the design of synthetic microbial communities, as well as field-based targeted regulation and validation of effects, to clarify the core principles of synergistic nitrogen…

- **Ecological and evolutionary responses of earthworm holobionts to environmental changes.** Adomako MO et al., 2025. The ISME journal (open-access review; 2.5 h). <https://doi.org/10.1093/ismejo/wraf044>  
  From the abstract: Here, we provide a conceptual framework to elaborate on the complex network of earthworm host-microbiota interactions that modify their traits in response to global environmental change, jointly shaping their ecology and evolution. Therefore, advancing knowledge of the intricate animal-microorganism interactions is crucial for belowground biodiversity management in a changing global

### Week 23 · 2027-06-07 · Invasive earthworms and jumping worms

*Listed reading: about 10.5 hours.*

- **Genomic insights into rapid diversification and adaptive introgression in the earthworm  Amynthas aspergillum.** Qin Y et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.02.13.704776>  
  From the abstract: The megascolecid earthworm  Amynthas aspergillum exemplifies this paradox, showing deeply divergent mitochondrial lineages despite extensive nuclear gene flow across southern China. Notably, several introgressed regions showed strong signatures of positive selection, including genes involved in mitochondrial function and metabolism.Together, these results demonstrate that gene flow can simultaneously mitigate the…

- **Soil microaggregate bacterial communities following  Amynthas tokioensis  and  Amynthas agrestis  earthworm co-invasion.** West JR et al., 2023. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.1101/2023.05.19.541528>  
  From the abstract: We aimed to determine the effects of  A. activity support previous work indicating enhanced decomposition and incorporation of soil litter, but future work could focus on long-term fate of microaggregate-protected

- **Length-wright relationships of invasive exotic earthworms in the Huron Mountains forests, Michigan.** CHEN X et al., 2025. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-5620138/v1>  
  From the abstract: In this study, an earthworm survey was conducted in the Huron Mountains of Michigan's Upper Peninsula. This study provided valuable insights into the biological characteristics of invasive exotic earthworms and their potential impacts on North American forest

- **Invasive earthworms modulate native plant trait expression and competition.** Schwarz R et al., 2023. Authorea Preprints (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.22541/au.167473983.31411497/v1>  
  From the abstract: While past work has shown that plant communities in earthworm-invaded areas change towards a lower diversity mainly dominated by grasses, the underlying mechanisms related to changes in the biotic interactions of the plants are not well understood. Our results suggest that invasive earthworms can alter competitive and multitrophic interactions of plants, shedding light on some of the mechanisms behind invasive…

- **Evaluating the environmental preferences and spread of the invasive Asian Jumping Worm ( Amynthas spp.) in southwestern Virginia.** Gaudet A et al., 2026. microPublication biology (open-access article; 1.5 h). <https://doi.org/10.17912/micropub.biology.002000>  
  From the abstract: This study investigated AJW environmental preferences, movement over time, and overwintering ability in Virginia, USA. These findings increase our understanding of AJW environmental patterns, which may help stop their

- **Exposure to an Invasive Plant Ageratina adenophora Extract Disrupts Detoxification and Metabolism in Earthworms.** Zhang X et al., 2026. Toxics (open-access article; 1.5 h). <https://doi.org/10.3390/toxics14111012>  
  From the abstract: This study investigated the toxicity of A. Further studies are required to identify the responsible chemical constituents and establish causal mechanisms and environmental

### Week 24 · 2027-06-14 · Earthworms and contaminants

*Listed reading: about 12.5 hours.*

- **Earthworm-Driven Vertical Redistribution of Mixed Microplastics in Vermicompost-Amended Soil.** Khan MF et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-9628000/v1>  
  From the abstract: This study investigates the movement of mixed microplastics in vermicompost-amended soil using the earthworm Eisenia fetida as a biological driver. The smallest particles (polystyrene and PTFE) reached the deepest layers, with

- **Analysis of pesticide and heavy metal bioaccumulation in earthworms from Central plain zone of Punjab.** Devika D et al., 2024. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-4719879/v1>  
  From the abstract: Monitoring of four locations of Punjab showed the concentrations of heavy metals in the soil and earthworm tissue followed similar trend, and were in the order of Mn > Zn > Cr > Cu > Pb > Co > As > Cd. Damaged DNA was observed in earthworm samples of Jassian and Bhogiwal villages, providing insights to the genotoxic effects of pesticide and heavy metal

- **Behavior and survival of earthworm (  Eisenia andrei  ) to exposure to glyphosate-contaminated weed compost.** Vazquez MLV et al., 2024. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.1101/2024.12.30.630776>  
  From the abstract: The objective of this study was to evaluate the behavior and survival of the earthworm  Eisenia andrei upon exposure to a glyphosate-contaminated weed compost. andrei in the decomposition of the weed and the degradation of the

- **Metal Pollution Influences Habitat Preference in Three Endogeic Earthworms.** CHATELAIN M. et al., 2023. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202305.1484.v1>  
  From the abstract: In response to long-lasting high levels of Metallic Trace Elements (MTEs) in urban soils, we expect soil invertebrates inhabiting urban environments to have evolved detection and avoidance and/or tolerance mechanisms to MTE pollution. As a consequence, MTE pollution is expected to significantly shape earthworm spatial distribution in both urban and rural environments and, as a consequence, affect ecosystem…

- **Biological monitoring of Soil pollution caused by two different Zinc species using earthworms.** Singh K et al., 2024. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-3807507/v1>  
  From the abstract: Instead, the study found that the toxicity of ZnCl2 was higher than that of ZnO-NPs. The study is valuable for ensuring the secure and sustainable application of

- **Ecological adaptation of earthworms for coping with plant polyphenols, heavy metals, and microplastics in the soil: A review.** Gudeta K et al., 2023. Heliyon (open-access review; 2.5 h). <https://doi.org/10.1016/j.heliyon.2023.e14572>  
  From the abstract: This review paper aimed to compile scientific facts on how earthworms cope with the effect of HMs, microplastics, and plant polyphenols so that vermiremediation could be widely applied for well-being of the soil ecosystem by environmentalists. As a potential organism for application in ecotoxicology, it is recommended to propagate earthworms in agricultural fields; isolate, and culture enormously in industry, and…

---

## Block 7 · Weeks 25–28 · Water, drought and organic matter

**Season (Jul) and practice.** The hard months. Mulch top-ups, pour test if wanted, no new holes without a water plan.

### Week 25 · 2027-06-21 · Organic matter and water holding

*Listed reading: about 10.5 hours.*

- **Soil Structure and Water Retention Responses due to Contrasting Tillage Systems.** Bastola D et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-10046198/v1>  
  From the abstract: This study assessed tillage-induced variability in soil structural integrity and water retention capacity across contrasting management systems at Pullen Farm, Murray State University, Calloway County, Kentucky. These findings demonstrate that no-till management significantly enhances soil physical quality and water retention relative to conventional tillage, supporting conservation tillage adoption for improved…

- **Structural characteristics of the moss (bryophyte) layer and its underlying soil structure and water retention characteristics.** Hu X. et al., 2023. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-2614630/v1>  
  From the abstract: Therefore, this study aims to investigate the changes in soil structure and soil water retention under moss layer and to reveal the influencing factors of these changes. The moss layer had a positive ecohydrological effect on soil water retention and even water conservation in forest

- **Biochar-Clay-Compost Composite Materials for Sustainable Soil Management: Effects on Soil Biochemical Activity, Pore Architecture, and Water Retention.** Gondek K et al., 2026. Materials (Basel, Switzerland) (open-access article; 1.5 h). <https://doi.org/10.3390/ma19183916>  
  From the abstract: The results indicate that biochar-, clay-, and compost-based amendment materials have potential for improving soil quality and supporting sustainable land

- **Synergistic Effect of Compost and Subsurface Water Retention Technology on Optimizing Soil Properties and Argan (Argania spinosa L. Skeels) Performances Under Field Conditions.** Fassih B et al., 2026. Plants (Basel, Switzerland) (open-access article; 1.5 h). <https://doi.org/10.3390/plants15030365>  
  From the abstract: This study investigates the effect of the combined application of compost (C) and subsurface water retention technology (SWRT) on field performances of one-(1Y) and two-year-old (2Y) argan seedlings. In summary, the C + SWRT application significantly improved argan plant performances, with a particularly marked effect on 1Y seedlings, which makes this combination an alternative solution to enhance the resilience of…

- **Marine Bacterial Biopolymers, Cyanobacteria and Seaweed Biomasses as Soil Amendments to Enhance Soil Wetting Properties and Water Retention.** Ali W et al., 2026. Polymers (open-access article; 1.5 h). <https://doi.org/10.3390/polym18131585>  
  From the abstract: Here, novel biopolymers derived from thermophilic bacteria, including six exopolysaccharides (EPS1-EPS6) and four biosurfactants (BS1-BS4), and biomasses from seaweed (BM1-BM4) and marine cyanobacteria (BC1-BC2), were investigated for their wetting properties and soil water retention. These findings highlight the potential of these materials as nature-based solutions to improve soil-mediated ecosystem resilience to…

- **Secondary Forest Conversion Into Betel Nut Plantations Reduces Soil Water Retention by Altering Soil Properties.** Fu R et al., 2026. Ecology and evolution (open-access article; 1.5 h). <https://doi.org/10.1002/ece3.72924>  
  From the abstract: In this study, soil samples from secondary forests (SF) and betel nut plantations (BP) were collected to assess soil physicochemical and hydrological properties. These findings provide important insights for the management of agroecological systems in tropical

- **Biodegradable composites from organic waste as a circular solution for improving soil fertility, water retention, and plant productivity.** Marczak D et al., 2026. Scientific reports (open-access article; 1.5 h). <https://doi.org/10.1038/s41598-026-43468-x>  
  From the abstract: This study presents a sustainable approach to improving soil properties and plant growth conditions through the use of innovative biodegradable soil additives made from organic waste with the addition of biochar and Trichoderma. The research provides new insights into the dynamics of natural fiber biodegradation and the functional role of biochar in improving soil

### Week 26 · 2027-06-28 · Mulch, wood chips and soil

*Listed reading: about 7 hours · *thin*.*

- **Organic Residue Mulching Enhances Soil Biological Activity and Hydrothermal Regime, Improving Water Productivity and Ginger (Zingiber officinale Roscoe) Yield in Sub-Mountainous Northwestern India.** Dhillon BS et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-10848544/v1>  
  From the abstract: Abstract    This three-year field study (2021–2023) investigated how vegetative mulch materials influence soil biological activity, hydrothermal regulation, resource-use efficiency, and crop performance in ginger (  Zingiber officinale  Roscoe) cultivation in the sub-mountainous  Kandi  region of Punjab, India. Sugarcane trash mulch is the most effective option for sustaining ginger productivity in…

- **Active carbon fractions mediate microbial responses to long-term organic–inorganic fertilization and full-film mulching in a Loess Plateau wheat system.** Liu Q et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-10914084/v1>  
  From the abstract: Results  MNPK × FM + SC produced the greatest gains in LFOC (+ 73.5%) and HAC (+ 61.7%), while M × FM + SC maximized FAC (+ 58.1%) relative to CK × CT. Active carbon fractions, particularly LFOC, predicted culturable microbial abundances (R² = 0.593–0.872) and carbon-cycling enzyme activities (R² = 0.661–0.818), whereas total SOC was unrelated to any biological parameter

- **Mechanisms of Bio-Based Paper Mulch and Calcium Sulfonate Water-Soluble Fertilizer in Ameliorating Saline-Alkali Soils.** Liu H et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-9457087/v1>  
  From the abstract: Results  M4 showed the best performance. Conclusions  The combined application of bio-based paper film and calcium sulfonate improved soil quality and reshaped microbial communities, thereby enhancing ecosystem functioning in saline-alkali

- **Lignin-Based Composite Film and Its Application for Agricultural Mulching.** Huang Z et al., 2024. Polymers (open-access review; 2.5 h). <https://doi.org/10.3390/polym16172488>  
  From the abstract: Lignin-based composite film materials are green, biodegradable, and show good prospects for development in the field of agricultural mulch. This paper introduces the types, structure, and application status of lignin, summarizes the preparation of lignin-based composite film materials and its latest research progress, focuses on the types, preparation methods, and application examples of lignin-based agricultural…

### Week 27 · 2027-07-05 · Biochar in coarse and droughty soil

*Listed reading: about 12.5 hours.*

- **Synergistic effects of biochar and poultry manure improve soil water availability and drought tolerance in Ananas comosus.** Querino GMV et al., 2025. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-7529519/v1>  
  From the abstract: This study aimed to evaluate the effects of charcoal fines and poultry litter on pineapple (  Ananas comosus  ) water status, comparing a process-based, flux-based model (FBM) with the traditional FAO-56 method for a mechanistic assessment. We conclude that for industrial byproducts like charcoal fines, co-application with an organic source is a necessary strategy to improve soil water retention and mitigate crop…

- **High doses of fine biochar in sandy subsoils increase water retention, but also cause first-year yield depressions for drought-stressed barley.** Bruun EW et al., 2025. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.1101/2025.10.09.681326>  
  From the abstract: Methods  A two-year mesocosm study (2022-2023) using soil columns containing subsoil layers of ground biochar (Key results  Ground biochar increased available water capacity while intact pellets showed no measurable effect. Highlights  Fine-grained biochar can increase the  in-situ water retention in coarse sandy subsoils  In the first season (2022), biochar reduced barley growth and yield, likely due to initial…

- **Effects of biochar on plant growth and physiological responses under drought stress: a meta-analysis.** Shi W et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-11545796/v1>  
  From the abstract: Methods      In this study, a meta-analysis was conducted to investigate the effects of biochar on plant growth and physiological responses under drought stress. Conclusion    In summary, biochar application promoted plant growth and significantly alleviated drought stress, providing a theoretical basis for the scientific application of biochar in arid and semi-arid

- **Ozonation as a Scalable Method to Tune Biochar Cation Exchange Capacity and pH for Amending Alkaline Sandy Soils.** Albar B et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-8691776/v1>  
  From the abstract: Here, we investigate ozonation as a scalable post-treatment strategy to tune the CEC and pH of biochar produced from date palm fronds, a major organic waste stream in the Middle East. Therefore, these results establish ozonation as a sustainable method for tuning biochar properties for amending alkaline sandy soils, with implications for desert rehabilitation, urban greening, food production, and carbon…

- **Applications and mechanisms of biochar-mycorrhizal synergies in agriculture based on systematic review.** Setyawan HY et al., 2026. PeerJ (open-access review; 2.5 h). <https://doi.org/10.7717/peerj.21336>  
  From the abstract: Their combined application has shown synergistic effects; however, key gaps in our understanding remain. Collaboration among stakeholders is essential to ensure the scalability and adoption of these technologies, positioning BC-AMF systems as ecologically sustainable alternatives that can support resilient agricultural production while reducing dependence on conventional chemical

### Week 28 · 2027-07-12 · Drought, mycorrhiza and the soil microbiome

*Listed reading: about 12.5 hours.*

- **Differential drought sensitivity of total and active wheat rhizosphere microbiome during rainfall reduction.** Samad A et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.07.08.735272>  
  From the abstract: We assessed the effect of reduced rainfall on two wheat genotypes, drought-tolerant (DT) and drought-sensitive (DS), using rainout shelters that allowed 100%, 75%, 50%, and 25% of natural precipitation to reach the crop. Overall, pronounced drought-induced shifts in active microbial functions and VOC emissions indicate high sensitivity and functional plasticity of the active microbiome, whereas the total microbiome…

- **Successive cultivation under drought selects for specific microbiome members in the wheat rhizosphere.** Pioppi A et al., 2025. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.1101/2025.09.18.677050>  
  From the abstract: We used such a successive cultivation approach for wheat (  Triticum aestivum ) microbiome under drought conditions and selected lineages for drought resilience and susceptibility, with and without enriching the starting community with a wheat isolate library. Successive cultivation remains a valuable approach for observing rhizosphere microbiome changes under different

- **Drought duration does not impact soil microbiome resilience.** Bandopadhyay S et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.07.22.740089>  
  From the abstract: Microbial communities generally show resilience and return to pre-drought conditions when short-term droughted soils are rewet; soils exposed to long-term drought, however, often show a lag upon rewetting, after which microbial communities may or may not return to their pre-stressed conditions. These results provide important insights into soil biological and chemical functions that remain sensitive to change under…

- **Foliar pathogen and drought impose reproducible but community-dependent influence on the root microbiome.** Francomano E et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.09.02.748968>  
  From the abstract: We tested the generality of root microbiome responses to stress by growing three tomato (  Solanum lycopersicum ) genotypes in 20 independently sourced microbial communities under controlled abiotic and biotic stress. This provides a basis for identifying transferable microbial targets for microbiome-based crop stress management, while also managing the local microbiome to maximize their beneficial

- **Drought-tolerant phenotypes associated with patterns of deterministic microbiome assembly across peanut genotypes.** Little ZJ et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.07.20.739698>  
  From the abstract: Here, we investigated whether drought-response phenotypes are associated with reproducible patterns of microbiome assembly across peanut genotypes under field conditions. Highlight  This study investigates the potential for host phenotype-associated drivers of microbiome assembly in drought-tolerant peanut cultivars that represented different physiological mechanisms for drought

- **Microbial Biostimulants for Drought Resilience in Plants: Mechanisms, Plant-Microbiome Interactions, and Sustainable Agricultural Applications.** Rezaee Danesh Y et al., 2026. Plants (Basel, Switzerland) (open-access review; 2.5 h). <https://doi.org/10.3390/plants15193022>  
  From the abstract: This review explores the mechanisms by which microbial biostimulants, including beneficial bacteria and fungi, confer drought tolerance in plants. This review aims to provide a comprehensive understanding of the interactions between microbial biostimulants and plants under drought stress, and to highlight future research directions for optimizing their use in sustainable

---

## Block 8 · Weeks 29–32 · Living populations as the measurement system

**Season (Aug) and practice.** Peak bloom and peak insects. Five-minute pollinator counts; worm counts after storms.

### Week 29 · 2027-07-19 · Bioindicators: the idea and its limits

*Listed reading: about 12.5 hours.*

- **A new biological indicator of extremely degraded habitats in areas of agricultural industry in Poland.** Kupiec JM. et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-8580416/v1>  
  From the abstract: This study proposes Haematococcus pluvialis as a novel bioindicator of pollution from industrial farms. pluvialis occurred exclusively in surface and precipitation waters within specific thresholds: pH 7.5-8.5, conductivity 1.0-1.5 mS/cm-1, phosphates 0.5-2.0 mg/L-1, and ammonium

- **Linking bacterial community structure and abundance to soil properties: a way towards identifying candidate bioindicators of soil nutrient status.** Kumar SC et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-10892334/v1>  
  From the abstract: This study examines bacterial community dynamics and identifies candidate bacterial bio-indicators influenced by soil nutrient availability in bulk soil samples collected from two distinct agricultural regions. Our results provide insights into bacterial composition and diversity studies and highlight specific bacterial genera as potential bioindicators of soil

- **Quantifying the hydrological niche of swamp vegetation communities using indicator species.** Deane DC et al., 2025. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.1101/2025.05.18.653618>  
  From the abstract: Here we use indicator species to quantify the hydrological niche of their corresponding vegetation communities within Coastal Upland Swamps of the Sydney Basin Bioregion, Australia. Results suggest indicator species can provide a reliable basis for determining the hydrological niche of wetland plant communities, which can in turn predict community-level impacts of hydrological

- **An Independent Post-Publication Bioindicator Study Supplementing the Environmental-Safety Discussion of Fiber-Based Perovskite Solar Cells.** Ziang X. et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-11411695/v1>  
  From the abstract: In this independent post-publication study, we examine whether polyolefin elastomer (POE) encapsulation suppresses Pb transfer from Ti-fiber-based MAPbI  3  devices into a simplified soil-plant system. Finally, we outline opportunities to improve the photovoltaic efficiency, bending durability and Pb containment of fb-PSCs through coordinated materials and interface

- **Soil Toxicity Assessment of Fungicide Containing Thiram 80% WP Using Eisenia fetida and Allium cepa as Indicator Species.** Arachchige HDR et al., 2024. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-3939891/v1>  
  From the abstract: Overall results indicate LC 50 value of 12.636 mg/L and 140.138 mg/kg respectively in solution and artificial soil. According to overall data, tested fungicide Thiram 80% WP can be toxic to non-target organisms when exposed in concentrations below LC 50 and EC 50 but further chronic and genotoxic evaluations must be

- **Molecular bioindicators for assessing environmental impacts of emerging contaminants.** Cui HL et al., 2026. Fundamental research (open-access review; 2.5 h). <https://doi.org/10.1016/j.fmre.2026.03.011>  
  From the abstract: This review synthesizes current methodologies for molecular bioindicator discovery, spanning culture-dependent functional assays, strain-level genomics, and community-scale omics integration, and highlights how combining mechanistic verification with data-driven approaches can enhance interpretability and transferability. By linking molecular responses to contaminant stress with measurable ecological outcomes,…

- **What Is a Biosensor?-A Terminological Guide From Biomolecular Recognition to Bioindicators.** Weber TE et al., 2026. Engineering in life sciences (open-access review; 2.5 h). <https://doi.org/10.1002/elsc.70068>  
  From the abstract: This paper attempts to give an overview of the sensing approaches, with their physical, chemical, biochemical, and biological principles, and an overview of the fields of application, including nonliving systems and living systems. This leads to a comprehensive overview and a reappreciation of the term biosensor, including not only devices with a molecular biorecognition element and physico-chemical readout but also…

### Week 30 · 2027-07-26 · Pollinators in gardens and towns

*Listed reading: about 12.5 hours.*

- **Pollinator Plant Network Interactions of Bees (Hymenoptera: Anthophila) in a California Urban Garden.** Navarro I et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.05.13.724999>  
  From the abstract: This study focuses on a recently established local campus pollinator garden in California. To better steward native bees that possess a range of floral specializations, managers may consider increasing plant species diversity rather than relying on a few but highly abundant flowering

- **Ecology of Urban Bees: Preference for Native Plants in the Green Spaces of Quito.** Poveda-Proaño E et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-9246974/v1>  
  From the abstract: We reviewed the reported diversity and interactions inside citizen science platform iNaturalist and in local entomological collections, and we also conducted direct observations on 5 native and 3 exotic plant species inside a city park during a four-month period, of which 6 species produced sufficient flowering for analysis, all in order to answer: 1) What is the diversity and spatial distribution of bee species and…

- **Computer Vision for Monitoring Wild Bees and Wasps: A Systematic Literature Review.** Liu C et al., 2026. Authorea Preprints (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.22541/au.177132613.38030725/v1>  
  From the abstract: This review systematically surveys state-of-the-art literature (2020-2025) on computer-vision-based monitoring of wild bees and wasps. We eventually propose the design of building more comprehensive and efficient automatic monitoring systems for wild bees and

- **BeeMonitor: Automated IoT video surveillance and an AI-powered video processing system for monitoring the foraging and nesting behavior of cavity-nesting solitary bees.** Amoah E et al., 2026. Authorea Preprints (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.22541/authorea.15006208/v1>  
  From the abstract: We developed BeeMonitor, an integrated hardware and computer-vision pipeline that detects nest entry and exit events in cavity-nesting solitary bees from continuous video, using Osmia cornifrons (the horn-faced mason bee) as a model system. Its modular design supports adaptation to other species and monitoring

- **From pollen to pollinator: species-specific sterol assimilation by wild bees in urban landscapes.** Yang Y et al., 2025. Authorea Preprints (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.22541/au.174653941.15467401/v1>  
  From the abstract: To fill the gap, we analyzed 22 sterols in 274 nest pollen samples and 1,267 individuals from four wild bee species, ranging from specialists to generalists, in five European cities. Our findings highlight species-specific nutritional strategies and the importance of integrating nutritional traits into urban bee

- **Pollinator-Promoting Interventions in European Urban Habitats-A Synthesis.** Süle G et al., 2025. Ecology letters (open-access review; 2.5 h). <https://doi.org/10.1111/ele.70189>  
  From the abstract: To fill this gap, we compared pollinator-promoting interventions (treatment) with conventionally managed (control) sites regarding vegetation, floral resources, and pollinators. Further collaborative studies from around the world could help cities bring people, plants, and pollinators together by creating resilient, multi-functional urban

- **Bees in the city: Findings from a scoping review and recommendations for urban planning.** Remmers R et al., 2024. Ambio (open-access review; 2.5 h). <https://doi.org/10.1007/s13280-024-02028-1>  
  From the abstract: For making cities bee friendly and bee inclusive, we recommend to maintain natural areas, connect natural areas to urban ecosystems, encourage floral abundance and diversity and increasing the size of urban green areas

### Week 31 · 2027-08-02 · eDNA and metabarcoding of soil life

*Listed reading: about 12.5 hours.*

- **Polymerase and primer biases in eukaryote ultra-long-read metabarcoding.** Tedersoo L et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.11.04.764338>  
  From the abstract: Using PacBio sequencing, we assessed the performance of five commercial high-processivity DNA polymerases and three ultra-long marker primer pairs relative to a commonly used full-ITS primer pair on producing artefacts and recovering biodiversity in two mock communities and 10 soil samples. Compared with a previous study using the same DNA samples, the ultra-long amplicons revealed substantially lower biodiversity…

- **Full-length COI barcodes improve eDNA metabarcoding data denoising relative to mini-barcodes.** Eisele MH et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.07.03.736260>  
  From the abstract: In this study, we compared three COI amplicon sets — 313 bp, 660 bp, and 1,256 bp — amplified from soil eDNA samples and sequenced using Illumina and PacBio platforms to evaluate their overall concurrence, the effectiveness of identifying nuclear mitochondrial DNA segments (NUMTs) and chimeras, as well as their respective taxonomic resolution. As COI eDNA metabarcoding becomes increasingly used in biodiversity…

- **Simple soil eDNA sampling reveals terrestrial mammal diversity in the Central Kalahari and highlights waterholes as sampling hotspots.** Schenekar T et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.10.09.758017>  
  From the abstract: Here we demonstrate that a low-effort approach of sampling soil across the reserve is an efficient way to rapidly assess the terrestrial mammal biodiversity using eDNA metabarcoding. We propose that simple soil collection for eDNA metabarcoding, particularly close to animal congregation points such as savanna waterholes, offers a practical, scalable and cost-effective strategy for DNA-based biomonitoring in large,…

- **Environmental DNA substrates capture complementary dimensions of insect biodiversity.** Zhao B et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.09.13.750568>  
  From the abstract: Here we addressed this question by comparing insect assemblages recovered from Malaise traps and six environmental substrates (water, sediment, soil, spiderwebs, deadwood, and anthills) across 45 forest locations using a standardized COI metabarcoding workflow. Our study identifies substrate complementarity as a key consideration for interpreting terrestrial eDNA observations and for designing future biodiversity…

- **Detecting an endangered legless lizard from Environmental DNA using species-specific and generic primers.** Gaur K et al., 2026. Authorea Preprints (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.22541/authorea.15004881/v1>  
  From the abstract: In this study, we developed eDNA sampling protocols for an endangered, fossorial lizard Aprasia parapulchella which is difficult to detect in the field. This study offers a promising avenue for eDNA-based biodiversity monitoring, particularly for hard-to-survey, rare and data-deficient

- **Soil eDNA Metabarcoding of Vascular Plants: Global Patterns in Marker Use and Reference Database Coverage.** Hiiesalu I et al., 2026. Ecology and evolution (open-access review; 2.5 h). <https://doi.org/10.1002/ece3.74740>  
  From the abstract: Here, we present a global review of soil eDNA metabarcoding studies targeting vascular plants, focusing on marker choice, primer selection, and reference database coverage, with particular attention to underrepresented regions such as Africa. Addressing these challenges will be particularly important in biodiversity-rich but underrepresented regions such as Africa, where eDNA metabarcoding has considerable potential…

- **Environmental DNA (eDNA) Technology in Biodiversity and Ecosystem Health Research: Advances and Prospects.** Wu S et al., 2026. Ecology and evolution (open-access review; 2.5 h). <https://doi.org/10.1002/ece3.72891>  
  From the abstract: By systematically synthesizing multi-environment case studies, this review evaluates optimized eDNA workflows, including sampling (0.22-0.45 μm filtration for aquatic systems, PCI/DNeasy methods for soils, and MD8 samplers for air), DNA extraction, and bioinformatic analysis, integrating standardized guidelines to enhance research reproducibility and comparability. Future advancements in sequencing technologies,…

### Week 32 · 2027-08-09 · Cheap field assays: tea bags, bait lamina, respiration, citizen science

*Listed reading: about 12.5 hours.*

- **Enhancing European soil monitoring with citizen science data.** Laurent C et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-10276372/v1>  
  From the abstract: Here, we assessed CS measurements by comparing them with laboratory measurements and LUCAS Soil 2018 data for soil pH, soil organic carbon (SOC) and texture. Together, our results show that citizen science can complement European soil monitoring when integrated

- **Citizen Science for Soil Monitoring and Protection.** Charvát K et al., 2025. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202504.2122.v1>  
  From the abstract: This review synthesizes findings from (i) a systematic analysis of peer-reviewed literature and grey sources, (ii) a database of 96 CS initiatives compiled by the PrepSoil project, and (iii) questionnaire surveys and workshops conducted in five European Living Labs. CS can meaningfully support sustainable land management and evidence-based policymaking by aligning public-generated observations with established…

- **Unearthing New Learning Opportunities: Adapting and Innovating through the “Antibiotics Under Our Feet” Citizen Science Project in Scotland during COVID-19.** Cornwell RM et al., 2024. Access Microbiology (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.1099/acmi.0.000710.v2>  
  From the abstract: We describe how we adapted our project to enable remote participation from primary schools and youth groups, utilising COVID-19 response initiatives as opportunities for multi-level co-creation of resources with learners in primary, secondary, and higher education. Our strategies and insights are applicable post-pandemic for educators to develop STEM skills using soil, microbes, and antibiotics as a

- **Rank-based deep learning from citizen-science data to model plant communities.** Brun P et al., 2023. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.1101/2023.05.30.542843>  
  From the abstract: We show that recasting multispecies distribution modeling as a ranking problem allows analyzing ubiquitous citizen-science observations with unprecedented efficiency. Given their skill and their versatility, multispecies DNNs can refine our understanding of the distribution of plants and well-sampled taxa in

- **Citizen science powers wetland restoration.** Cui S et al., 2026. Environmental science and ecotechnology (open-access review; 2.5 h). <https://doi.org/10.1016/j.ese.2026.100656>  
  From the abstract: In this Perspective, we assess 120 restoration project sites worldwide and find that citizen science is currently integrated into fewer than 20 % of projects even in high-activity regions like Europe, leaving significant social and geographic potential untapped. Systematically integrating public participation into restoration practice is therefore essential for closing critical monitoring gaps and ensuring the…

- **A Scoping Review of Health-Related Citizen Science Projects Involving Indigenous Peoples in Australia and Internationally.** Chau JY et al., 2025. Health promotion journal of Australia : official journal of Australian Association of Health Promotion Professionals (open-access review; 2.5 h). <https://doi.org/10.1002/hpja.70086>  
  From the abstract: While current health promotion in Indigenous communities is already strongly embedded in participatory approaches, we sought to examine whether citizen science methodologies have been used in health promotion and see what it could add.MethodsWe searched three databases for self-identified citizen science studies on health-related topics in the peer-reviewed literature using the term 'citizen science' combined with…

---

## Block 9 · Weeks 33–36 · Perennial agroforestry and long-term bioremediation

**Season (Sep) and practice.** Best planting weeks in zones 3–5. Transplant, divide, take hardwood cuttings later in the block.

### Week 33 · 2027-08-16 · Temperate agroforestry and soil carbon

*Listed reading: about 12.5 hours.*

- **Cropping practices modulate tree-driven benefits of temperate agroforestry on soil organic carbon, nutrient availability and enzyme activities.** Fournier A et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-9705253/v1>  
  From the abstract: Here, the main objective was to explore how trees modify the cycling and availability of soil nutrients in relation to various agricultural practices at 15 on-farm alley-cropping sites (11–17 years old) in the Nouvelle-Aquitaine region (France). These findings could ultimately enable us to maximize agroforestry benefits for sustainable agriculture by examining potential fertilization adjustments consequently to…

- **Six years after initial input of manure: Stabilized carbon gains and soil structure in a temperate syntropic agroforestry system.** Büks F et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-10189207/v1>  
  From the abstract: This study investigates an organic syntropic alley cropping system, established in 2019 on sandy loam soil in Brandenburg, Germany. In contrast, no effects were detected in the adjacent forage crop alleys, which show no systematic differences compared to the

- **Agroforestry enhances soil quality and carbon storage with carbon-credit potential across contrasting land-use systems in the Western Ghats.** Saha K et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-10949862/v1>  
  From the abstract: This study evaluated forest, coffee agroforestry (Coffee AF), rubber agroforestry (Rubber AF), mango agroforestry (Mango AF), and sole-cropping systems for soil quality, soil organic carbon (SOC) storage, biomass carbon accumulation, and indicative carbon-finance potential in the Western Ghats of Karnataka, India. Overall, agroforestry provides combined soil, carbon-storage and economic benefits, with Rubber AF…

- **Classification of agroforestry systems by photo-interpretation of satellite imagery and application to quantify above-ground carbon density.** Tahiri O et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-7961411/v1>  
  From the abstract: We propose a photo-interpretation-based classification method to identify three agroforestry types—hedgerows, alley cropping, and scattered agroforestry—and two non-agroforestry categories: woody monocrops and unmanaged trees outside forest (TOF)/forest trees (FT). These results demonstrate that the proposed classification method, combined with photo-interpretation, can effectively generate large-scale georeferenced…

- **Linking Biodiversity and Carbon Stocks in Homegarden Agroforestry Systems Across an Elevation Gradient in Nagaland, Northeast India.** Bhutia PL et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-9810438/v1>  
  From the abstract: This study evaluated species diversity, structural characteristics, vegetation biomass, and carbon stocks of homegardens across three elevation zones (E1: 500 m amsl) in subtropical Nagaland. Mean homegarden area declined significantly from 988.17 ± 181.63 m² at lower elevations (E1) to 291.46 ± 35.70 m² at higher elevations (E3)

- **Ecological Mechanisms Underlying the Effects of Forest-Medicinal Plant Agroforestry Systems on Soil Quality and the Understory Environment.** Shi Y et al., 2026. Plants (Basel, Switzerland) (open-access review; 2.5 h). <https://doi.org/10.3390/plants15192908>  
  From the abstract: Using the framework "plant functional traits-soil processes-ecosystem functions," this paper examines how forest-medicinal plant agroforestry systems affect soil quality and the understory environment. Finally, the paper outlines future research directions and proposes a core "context-dependency" hypothesis, emphasizing that effect direction and intensity are nonlinearly modulated by forest type, medicinal species,…

- **Abundance, Diversity, and Function of Soil Microorganisms in Temperate Alley-Cropping Agroforestry Systems: A Review.** Beule L et al., 2022. Microorganisms (open-access review; 2.5 h). <https://doi.org/10.3390/microorganisms10030616>  
  From the abstract: Here, we review the available literature on the abundance, diversity, and functionality of soil microorganisms in temperate alley-cropping systems. Overall, we found that temperate alley-cropping systems increase soil microbial abundance, diversity, and functions as compared to cropland monocultures, which is expected to contribute to enhanced biological soil fertility in these

### Week 34 · 2027-08-23 · Willow, poplar and tree-based phytoremediation

*Listed reading: about 12.5 hours.*

- **The Multifunctional Role of Salix spp.: Linking Phytoremediation, Forest Therapy, and Phytomedicine for Environmental and Human Benefits.** Roviello GN. et al., 2025. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202511.2277.v1>  
  From the abstract: This review synthesizes recent literature on the established role of Salix spp. Future studies should explore standardized methods to evaluate the combined ecological and therapeutic performance of Salix spp., integrating long-term field monitoring with mechanistic analyses of BVOC emissions under varying environmental

- **Assessment of phytoremediation potentials of native economically-valuable tree species in a lead-zinc abandoned mining site in Enyigba, Nigeria.** Magaji JY et al., 2025. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-6641746/v1>  
  From the abstract: Abstract  This study investigated heavy metal contamination in soils from an abandoned minefield and assessed the phytoremediation potential of Spondias mombin, Cola gigantea, and Ceiba pentandra tree species. The study suggests alternative methods like soil amendments and microbial-assisted techniques for better metal stabilization and risk

- **The potential of four legume trees for mercury phytoremediation and the role of arbuscular mycorrhizal fungi.** Sommer N et al., 2025. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-5336359/v1>  
  From the abstract: Therefore, this study evaluates the potential of four legume species typically found in Ghana, the world's second largest gold exporter -  Acacia mangium  ,  Gliricidia sepium  ,  Leucaena leucocephala  and  Senna siamea  - for the removal of mercury from contaminated soils, as well as potential trade-offs related to eco-physiological processes. mangium  may be a suitable starting point for phytoremediation of…

- **Ten Years of Aided Phytostabilization in a Former Cu Mine: Evaluating Soil Recovery Under Different Amendment and Vegetation Strategies.** Romero-Estonllo M et al., 2026. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202610.0566.v1>  
  From the abstract: This study evaluates the 10-year evolution of an undergoing (aided) phytostabilization field trial at a former Cu mine in Touro (NW Spain), comparing different strategies for soil recovery and PTE immobilization. Aided phytostabilization effectively restored mine soil functionality for over a decade, but amendment choice should be aligned with site-specific recovery objectives and monitoring

- **Effect of electric field frequency on phytoremediation efficiency and properties of Cd-contaminated soil.** Xu X et al., 2025. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-5523577/v1>  
  From the abstract: This study investigated the influence of alternating electric current (AC) at frequencies of 50 Hz and 300 Hz on Cd accumulation in willow (Salix spp.), soil Cd availability, and soil microbial properties. In particular, 50 Hz AC exhibited greater impacts on plant Cd

- **Urban Phytoremediation: A Nature-Based Solution for Environmental Reclamation and Sustainability.** Di Stasio L et al., 2025. Plants (Basel, Switzerland) (open-access review; 2.5 h). <https://doi.org/10.3390/plants14132057>  
  From the abstract: In this review, we explore its main applications in urban settings. This nature-based solution offers a practical path toward more sustainable and resilient urban environments, especially in regard to the climate change

- **Current Assessment and Future Perspectives on Phytoremediation of Heavy Metals.** Acharya A et al., 2025. Plants (Basel, Switzerland) (open-access review; 2.5 h). <https://doi.org/10.3390/plants14182847>  
  From the abstract: However, recently, several field studies have shown promising results that can propel the large-scale implementation of this technology at industrial sites and in urban agriculture. This may assist in policy development for the management of heavy metals while accelerating the development of transgenic plants or other tools that might be more efficient in

### Week 35 · 2027-08-30 · Revegetating landfills, brownfields and spoil

*Listed reading: about 11.5 hours.*

- **Restoration Potential of Vegetation: Soil Nutrient Responses and Heavy Metal Distribution in Coal Mine Tailings.** Popescu G et al., 2025. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202510.1091.v1>  
  From the abstract: This study investigates the restoration potential of vegetation on coal mine tailings in the Jiu Valley, Romania, focusing on soil nutrient dynamics and heavy metal distribution. These findings underscore the role of targeted revegetation in improving soil quality and mitigating ecological risks in post-mining

- **Plants and sludge synergistically improve soil structure and immobilize heavy metal in rare earth tailings soil.** Huang J et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-10098444/v1>  
  From the abstract: This study examined whether plant–sludge co-application can balance soil structure improvement with HM risk mitigation. Conclusion  Co-applying sludge with suitable plant species can enhance soil aggregation while mitigating HM risks, providing a feasible strategy for REE mine soil

- **Early ecological succession and functional persistence of chemolithoautotrophic bacterial communities of mine tailings.** Vazquez-Hernandez L et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-8991199/v1>  
  From the abstract: This study compared the bacterial community diversity in mine tailings of different ages (1.5 and 5 years) from Durango, Mexico. Early ecological succession at the bacterial genus level was evident, primarily involving  Sulfurifustis  ,  Nocardioides  , and  Kribella 

- **Resilience Beyond Extraction: A Critical Review of Post-Mining Land Use and Restoration Policies in Zimbabwe.** Gwatidzo KT. et al., 2025. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-7816566/v1>  
  From the abstract: This paper critically reviews the legal, policy, and institutional frameworks governing post-mining land use and rehabilitation in Zimbabwe, with a focus on their effectiveness, inclusivity, and enforcement. Ultimately, restoring ecological integrity and socio-economic utility to post-mining landscapes is not just an environmental imperative but a test of Zimbabwe’s commitment to inclusive and sustainable…

- **Bacillus Strains as Increased Soil Fertility and Biomass Yield Tactics in a Reclaimed Tidal Flat, Saemangeum, Korea.** Jang J. et al., 2025. Current microbiology (open-access review; 2.5 h). <https://doi.org/10.1007/s00284-025-04446-0>  
  From the abstract: This review paper documented and evaluated the potential of ECs by discussing the evidence for interactions between PGPR and crops where representative species have grown on Korean reclaimed land during the recent decade. In this respect, this scoping review highlighted that short-rotation plantation management through PGPR in reclaimed tidal land may be more sustainable than chemical fertilizer treatment in the…

- **Ecological Responses of Cyanotis arachnoidea C.B. Clarke and Its Rhizosphere Microbiome in Zinc Mine Tailings: Insights for Post-Mining Restoration.** Kutrasaeng N et al., 2026. International journal of molecular sciences (open-access article; 1.5 h). <https://doi.org/10.3390/ijms27219684>  
  From the abstract: This study evaluated the phytoremediation potential and rhizosphere microbial dynamics of Cyanotis arachnoidea C.B. arachnoidea a promising candidate for the ecological restoration of multi-metal-contaminated

### Week 36 · 2027-09-06 · Nitrogen-fixing shrubs and actinorhizal symbiosis

*Listed reading: about 12.5 hours.*

- **Genomic signals of local adaptation in UK black alder populations (  Alnus glutinosa  ).** Swift P et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.10.15.759341>  
  From the abstract: We present whole genome sequence data for 324 alder seedlings grown from seed collected from 44 populations across the UK. Our results suggest that similarity of source-site temperature variables should be prioritised when choosing seed sources for new planting, and northern populations could benefit from assisted gene flow from the

- **Regulation of metabolite production during the encounter between the actinobacterium Frankia and its host Alnus glutinosa.** HAY A et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-8733022/v1>  
  From the abstract: Our results reveal a change in metabolism (primary and secondary) in both partners in the co-culture condition. The root biomarkers appear to be more stable over time, as several of them are common to all three sampling

- **Fruit Quality Trade-Offs in Organic Versus Conventional Sea Buckthorn Cultivation - A Case Study on Agri-Food Policy and Market Implications for a High-Value Niche Crop in Romania.** Scedei DN et al., 2026. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202610.0243.v1>  
  From the abstract: Public policies such as the EU Common Agricultural Policy (CAP) support organic conversion to advance agri-food security, market-price competitiveness and trade positioning, yet cultivar-matched fruit-quality evidence for high-value niche crops remains scarce. This trade-off between fruit size/polyphenol content and sugar/antioxidant quality only partly aligns with CAP payments, indicating that market-price premiums…

- **Multi-omics analyses unveil the molecular mechanism involving significant bioactive substances of sea buckthorn at various growth years.** He L et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-9752587/v1>  
  From the abstract: Results indicated that with the increasing of tree age, a significant “two-stage” functional remodeling was undergone by the branches (the source). In conclusion, the critical role of the branches as a key factor driving fruit quality development was elucidated in this study, thereby providing a solid research foundation for the age-appropriate harvesting and source-sink theory-based directional cultivation of sea…

- **Pasteurization-assisted solid-state bioconversion of Caragana korshinskii residues by Irpex lacteus n6.** Liu x et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-11126330/v1>  
  From the abstract: In this study, eleven wild  Irpex lacteus  isolates collected from  C. korshinskii  residues and provide a basis for their forage-oriented

- **Bioactive Components and Functional Applications of Sea Buckthorn: A Review.** Guo X et al., 2026. Food science & nutrition (open-access review; 2.5 h). <https://doi.org/10.1002/fsn3.72289>  
  From the abstract: This review evaluates sea buckthorn as a food-derived functional resource by integrating evidence on its bioactive compounds, biological mechanisms, processing technologies, safety considerations, and food applications. Current evidence suggests promising application potential, although standardized preparations, quality markers, and clinically relevant studies are still needed to support evidence-based

- **Sea Buckthorn in Cardiovascular and Metabolic Health: Evidence for the Role of the Leaves.** Kordas A et al., 2026. Nutrients (open-access review; 2.5 h). <https://doi.org/10.3390/nu18183009>  
  From the abstract: Most research on sea buckthorn (Hippophae rhamnoides L.) has focused on the berries and oils. Current evidence supports this sequence but does not justify therapeutic use of sea buckthorn

---

## Block 10 · Weeks 37–40 · Soil microbiomes

**Season (Oct) and practice.** Leaf harvest. Inoculate chip beds while soil is warm and moist; mulch everything before freeze-up.

### Week 37 · 2027-09-13 · Rhizosphere assembly in perennials

*Listed reading: about 12.5 hours.*

- **Combinatorial community coalescence in early tomato assembly reveals a rhizosphere attractor in composition and abundance architecture.** Chaboy-Cansado R et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.07.05.736546>  
  From the abstract: Here, we investigated early rhizosphere community assembly in tomato using a replicated combinatorial community coalescence framework, in which seven distinct natural bacterial communities were inoculated individually and in all possible pairwise and triplet combinations. Together, these results are consistent with the existence of a canonical rhizosphere attractor in composition and abundance architecture, with…

- **Root resource acquisition strategies mediate rhizosphere microbiome responses and network complexity under long-term nitrogen addition.** Pan L et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-9231645/v1>  
  From the abstract: Methods  Based on a 22-year N addition experiment, this study investigated two tree species with contrasting strategies:  Larix gmelinii  (larch), exhibiting a conservative "low-investment, slow-return" strategy, and  Fraxinus mandshurica  (ash), which adopts an acquisitive "high-investment, fast-return" strategy. N addition disproportionately benefits the rhizosphere ecosystems of species with inherently…

- **Effect of Rhizosphere Microbiome on Nutrients Composition of Soil and Fruits Metabolites of Highbush Blueberry (Vaccinium corymbosum L.) Grown in Open Ground Conditions and Greenhouses.** Wang M et al., 2026. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202602.0875.v1>  
  From the abstract: This study revealed that highbush blueberry (Vaccinium corymbosum L.) plants cultivated in distinct cultivation systems (greenhouse vs. This work provides an integrative correlative framework for understanding how agricultural practices manipulate the soil-plant-microbe continuum to direct crop quality in perennial systems and proposes testable hypotheses for future mechanistic

- **Seasonal Restructuring of the Rhizosphere Microbiome by Root Rot Pathogen and Identification of Antagonistic Microbes in Cunninghamia lanceolata.** dai x et al., 2025. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-8094410/v1>  
  From the abstract: This study aimed to elucidate how  Fusarium solani  infection and seasonal variation jointly shape bacterial and fungal community structure. lanceolata  and provide ecological insights for developing sustainable, microbiome-based strategies for managing root rot

- **Patching the Leak or Rebuilding the Boat? Evaluating Targeted Probiotic Cyanobacteria and Microbiome Transplants to Counteract Antibiotic‑Driven Rhizosphere Dysbiosis in Tomato under  Xanthomonas perforans  Pressure.** Ketehouli T et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.05.20.726701>  
  From the abstract: Building on previous findings that application of streptomycin to the roots decreases cyanobacteria and increases tomato plant susceptibility to foliar  Xanthomonas infection, this study aimed to determine whether this relationship reflects causation or correlation. This work highlights a shift in microbiome management: from the complex ‘rebuilding’ of communities to the strategic ‘repair’ of specific functional…

- **Microbiome-guided rhizosphere engineering for sustainable remediation of agricultural soil contaminants.** Arunkumar P. et al., 2026. Frontiers in microbiology (open-access review; 2.5 h). <https://doi.org/10.3389/fmicb.2026.1994433>  
  From the abstract: Rhizosphere engineering, the deliberate manipulation of root-associated microbial communities, is widely proposed as the alternative, but the literature reports laboratory, pot and field results in a single register, so a reader cannot easily tell which approaches are deployable. We identify the measurements that would move an approach from one tier to the next, and argue that the principal deficit in this field is…

### Week 38 · 2027-09-20 · Mycorrhizal fungi and networks

*Listed reading: about 12.5 hours.*

- **Community composition of arbuscular mycorrhizal fungi in Ontario tallgrass prairies of differing disturbance histories.** Jarosch AC et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-9149922/v1>  
  From the abstract: The objective of this study was to investigate differences in the community composition of arbuscular mycorrhizal fungi between disturbed and undisturbed TGP at five locations across southwestern Ontario. These finding have implications for success of TGP restoration and should be considered in future

- **Arbuscular mycorrhizal symbiosis increases drought resistance in the xerophytic argan tree (  Sideroxylon spinosum  ).** Essahibi A et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.06.20.733516>  
  From the abstract: We assess drought resistance traits of argan and test the potential of arbuscular mycorrhizal (AM) symbiosis to promote its growth and mitigate the consequences of drought. Argan is highly AM-responsive, both at the phenotypic and transcriptomic level, suggesting that AM has great potential to promote argan growth under drought

- **Ectomycorrhizal fungi as a reservoir of salmon-derived nitrogen in riparian forests.** Polyakov AY et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-10865786/v1>  
  From the abstract: We investigated MDN incorporation into fungi, trees, and soils along three salmon streams in southwest Alaska, including Hansen Creek, the site of a 21-year salmon carcass manipulation. Together, these findings demonstrate that EMF incorporate and retain salmon-derived N and may represent an important biological reservoir and pathway for MDN in salmon-bearing riparian

- **Compared effects on Metrosideros laurifolia of arbuscular mycorrhizal fungal communities from restored lateritic subsoil and reference ultramafic soil.** Amir H et al., 2026. Authorea Preprints (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.22541/au.176826796.62402425/v1>  
  From the abstract: In a greenhouse experiment using the endemic shrub Metrosideros laurifolia, we compared the functional effects of AMF community extracted from a lateritic subsoil restored 20 years ago with that extracted from a reference soil corresponding to a bordering dense shrubby maquis. All these results suggest that the AMF community that evolved in the restored substrate was less efficient at promoting plant development…

- **Soil nutrient gradients drive phylogenetic clustering of arbuscular mycorrhizal fungi associated with Malva sylvestris across Moroccan drylands.** Basiru S et al., 2025. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-7474160/v1>  
  From the abstract: Here, we investigated the distribution pattern and phylogenetic structure of AMF community associated with  Malva sylvestris  L. Overall, this study advances our understanding of AMF ecology in dryland ecosystems and highlights the central role of soil nutrient gradients in shaping AMF phylogenetic structure and assembly processes across spatially heterogeneous

- **Functional Roles of Arbuscular Mycorrhizal Fungi and Plant Growth-Promoting Rhizobacteria in Pistachio: Implications for Stress Tolerance, Nutrient Acquisition and Disease Suppression.** Vera L et al., 2026. Plants (Basel, Switzerland) (open-access review; 2.5 h). <https://doi.org/10.3390/plants15172575>  
  From the abstract: This review critically examines the current knowledge on the functional roles of arbuscular mycorrhizal fungi (AMF) and plant growth-promoting rhizobacteria (PGPR) in pistachio production. We identified the key knowledge gaps and research priorities required to improve the consistency, scalability, and field validation of microbiome-based approaches for sustainable pistachio production under increasingly challenging…

- **Arbuscular mycorrhizal fungi as a hub for soil carbon transformation in intercropping systems: a review of microbial mechanisms and ecological significance.** Zhang R et al., 2026. Frontiers in microbiology (open-access review; 2.5 h). <https://doi.org/10.3389/fmicb.2026.1929217>  
  From the abstract: This review synthesizes current evidence for a conceptual framework centered on AMF life-history strategies, proposing that trade-offs between plant growth promotion and SOC storage are context dependent and modulated by fungal functional traits and community composition. Such knowledge not only supports yield improvement, soil structural reinforcement, and ecological restoration but also provides a theoretical…

### Week 39 · 2027-09-27 · Microbiomes of contaminated and urban soil

*Listed reading: about 12.5 hours.*

- **Vegetation–soil microbiome linkages in urban green spaces: global patterns, methodological biases, and implications for urban ecosystem management.** Hiwase R et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-9086407/v2>  
  From the abstract: In this study, we conducted a systematic review of 148 studies published between 1990 and 2025 to evaluate how vegetation characteristics are associated with soil microbial communities in urban green spaces. We discovered a lack of studies across parts of Asia and Africa which may skew a global analysis and make representation uneven.More than 60% of the studies were conducted in temperate transition zones,

- **A citywide metagenomic analysis reveals surface-specific microbiome and resistome patterns in outdoor urban environments across Liverpool, UK.** Ackers-Johnson G et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.02.18.706585>  
  From the abstract: Where previous studies have targeted individual urban niches, we used shotgun metagenomic sequencing to assess microbial community composition and antimicrobial resistance genes (ARGs) across five outdoor surface types at a citywide level: Touchpoints, Pathways, Soil, Refuse and Watersides. Source code and data for reproducing figures are available at:  https://github.com/gaj-bio/Liverpool_microbiome_metagenomics

- **Temporal dynamics of microbiome communities within urban compost piles undergoing the heat process.** Montes A et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.02.10.705224>  
  From the abstract: Here, we profiled temporal microbiome dynamics across a 6-week heat compost cycle from the urban compost piles using paired physicochemical panels and long-read metagenomics. Together, these results support thermophilic composting as a key mitigation step for microbiological hazards in urban-adjacent systems and identify compost piles as a promising reservoir for discovering candidate lytic phages for downstream…

- **The effect of above-ground vegetation on soil microbiome in urban green spaces: A systematic evidence map.** Sudhir A et al., 2025. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.1101/2025.03.19.643203>  
  From the abstract: In this study, we are conducting a systematic evidence mapping to consolidate this research and identify global trends and gaps. This evidence mapping contributes to the scientific understanding of urban green spaces and offers practical guidance for rapidly urbanizing countries, emphasizing the integration of soil microbial communities in designing and restoring urban green spaces across different geographical…

- **Anionic Intercalated CaMgFe-Layered Double Hydroxides for Synchronous Passivation of Heavy Metals Contaminated Farmland Soils with Soil Fertility Enhancement and Microbial Community Reconstruction.** Jiang L et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-9020364/v1>  
  From the abstract: Batch experiments showed that As (V), Cd (II), and Pb (II) adsorption followed Langmuir isotherms and pseudo-second-order kinetics, with higher adsorption performance in mixed systems. CaMgFe/SiO  3  /H  2  PO  4  -LDH had engineering potential for heavy metals immobilization and simultaneous fertility enhancement in contaminated farmland

- **Priority research questions in microbiome-integrated urban design.** Beckett R et al., 2025. mSphere (open-access review; 2.5 h). <https://doi.org/10.1128/msphere.00619-25>  
  From the abstract: This paper discusses the top-ranked priority research questions and their broader implications for microbiome science, urban health, and sustainable development. By focusing on these priorities, researchers, policymakers, and practitioners can foster a transformative agenda to integrate microbiomes into urban design, advancing resilient and equitable cities for the

- **Towards Understanding the Factors Shaping the Composition and Function of the Noccaea Microbiome in Metal-Contaminated Environments.** Regvar M et al., 2025. International journal of molecular sciences (open-access review; 2.5 h). <https://doi.org/10.3390/ijms26178748>  
  From the abstract: Here, we synthesise the current findings on how genome size, metal hyperaccumulation, structural adaptations, and glucosinolate diversity affect microbial communities in Noccaea roots and leaves. Understanding these dynamics offers new perspectives on plant-microbe co-adaptation, ecological resilience, and the optimisation of microbiome-assisted strategies for sustainable

### Week 40 · 2027-10-04 · Inoculants, compost teas and whether they establish

*Listed reading: about 12.5 hours.*

- **Intraspecific variation outweighs inoculation timing in determining inoculant success.** Tayaban K et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-11640089/v1>  
  From the abstract: We tested how inoculation timing and inter-isolate variation affected inoculant establishment, host responses, and resident AMF communities using a greenhouse experiment with three conspecific isolates of  Rhizophagus irregularis  . Together, our results show that AMF inoculation outcomes can be affected by both inoculation timing and inter-isolate variation, making biofertilizer performance difficult to predict in…

- **Inoculation timing affects inoculant performance and resident arbuscular mycorrhizal community.** Tayaban K et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-9717525/v1>  
  From the abstract: We tested how inoculation timing and inter-isolate variation affected inoculant establishment, host responses, and resident AMF communities using a greenhouse experiment with three conspecific isolates of  Rhizophagus irregularis  . Together, our results show that AMF inoculation outcomes can be affected by both inoculation timing and inter-isolate variation, making biofertilizer performance difficult to predict in…

- **Resident soil microbial diversity and urea amendment legacy interact to shape the composition and expression of a surface film-forming soil inoculant.** Trexler RV et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.06.08.730853>  
  From the abstract: Here, we introduced the SSC "DG1," dominated by the diazotrophic cyanobacterium Nostoc linckia, into soil microcosms differing in resident microbiome diversity (low vs. These results show that inoculant outcomes depend not only on establishment, but also how soil conditions and biology shape post-establishment

- **A Locally Produced Bioinoculant (H-Start) Increases Field Pea (  Pisum sativum  ) Yield Using Reduced Fertilizer: A Pilot Study with Implications for Low-Input Agriculture.** Done E et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.10.19.760320>  
  From the abstract: Due to the lack of literature on H-Start, we aim to present a pilot study to identify potential effects of interest (α = 0.10) to inform future experimental designs. This is important because CBBs can be produced locally, which may make them increasingly relevant where conventional inputs are costly or difficult to

- **Effects of zeolite and microbial inoculants on vegetables and soil under continuous cropping in protected cultivation.** Du J et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-11389605/v1>  
  From the abstract: This study tested whether zeolite combined with microbial agents could synergistically improve soil quality and increase crop yield and quality. By improving soil properties and restoring microbial community structure, this combination alleviates continuous cropping obstacles and offers a practical option for protected vegetable

- **Rebuilding the Arbuscular Mycorrhizal Inoculant Pipeline: Integrating Quality-by-Design and Trait-Environment Matching.** Gagou E et al., 2026. Microorganisms (open-access review; 2.5 h). <https://doi.org/10.3390/microorganisms14112501>  
  From the abstract: We distinguish six performance endpoints and five development bottlenecks, separating documented constraints from hypothesised cultivation-associated trait change. Verified product quality is necessary but insufficient: the selected function must be expressed where its benefit justifies

- **Microbial inoculants for soil restoration: a risk-proportional stewardship framework integrating strain-resolved genomics and adaptive governance.** Edlund A et al., 2026. Sustainable microbiology (open-access review; 2.5 h). <https://doi.org/10.1093/sumbio/qvag036>  
  From the abstract: Here, we propose a risk-proportional framework for the responsible deployment of microbial inoculants grounded in release-based stewardship. Together, this approach provides a scalable and scientifically grounded pathway to balance innovation and safety, enabling microbial technologies to contribute to soil restoration and climate-resilient

---

## Block 11 · Weeks 41–44 · Human gut microbiome

**Season (Nov) and practice.** Ground freezing. Indoor block; fermenting the garden surplus is the practical.

### Week 41 · 2027-10-11 · Gut microbiome, diet and fibre

*Listed reading: about 12.5 hours.*

- **Dietary fibre hierarchical structure determines gut microbiota responses to apple (poly)phenols through metabolite-associated microbial guilds.** Lopez-Rodulfo IM et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.11.25.769217>  
  From the abstract: Here, we investigated how dietary fibre hierarchical structural assembly and vacuole-derived (poly)phenols interact to shape gut microbial community composition and metabolite output. Results revealed a hierarchical framework of microbial fermentation in which fibre composition defines metabolic potential, physical assembly governs substrate accessibility and fermentation dynamics, and (poly)phenols unlock…

- **Dietary fibre combinations modulate gut microbiome composition and metabolic responses in zebrafish, with lasting effects on intestinal barrier gene expression.** Abi Assaf J et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.11.06.764917>  
  From the abstract: This study uses an integrated microbiome-metabolome analytical approach that combines 16S rRNA gene sequencing with metabolomic profiling of the intestine, brain and liver. Graphical Abstract  Created in 

- **Integrating dietary assessment and shotgun metagenomics to characterise diet–gut microbiome associations (GUTDIET-PT): Protocol for a multicentre cross-sectional study.** Moreira M et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-9169337/v2>  
  From the abstract: Results:  Recruitment for GUTBIOME-PT began in November 2023 and is ongoing. Trial Registration: 

- **Exercise, Diet, and the Human Gut Microbiome: Evidence on Training, Intestinal Barrier Function, and Performance.** Sakaguchi CA et al., 2026. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202611.1896.v1>  
  From the abstract: Exercise and the gut microbiome interact through diet, intestinal physiology, microbial metabolism, and host immune responses. Repeated sam-pling over long time periods, dietary assessment, and functional measurements remain necessary before recommending precision microbiome interventions for

- **Indigenous Yanomami gut microbiota protects against diet-induced metabolic dysfunction.** Thorp M et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.10.28.762182>  
  From the abstract: We compared the gut microbiota of Indigenous Brazilian Yanomami and urban Belgian donors and transplanted these into germ-free (GF) mice subjected to high-fat diet (HFD). Our findings demonstrate that the microbiota from low-urbanization populations confer protection against diet-induced metabolic disease, highlighting ecological resilience and specific microbial functions as potential targets for…

- **Dietary Fiber Structural Diversity Shapes Gut Microbiome Function: A Glycocentric Perspective.** Vilaplana F. et al., 2026. JACS Au (open-access review; 2.5 h). <https://doi.org/10.1021/jacsau.6c01032>  
  From the abstract: We further propose structural metrics for dietary fiber reporting in microbiome and intervention studies to enable mechanistic and reproducible investigations of fiber-microbiome interactions. Realizing this potential will require a mechanistic understanding of dietary fiber utilization in situ across spatial and temporal

- **Dietary fiber, gut microbiota, and host immunity: the immunomodulatory roles of short-chain fatty acids.** Hou X et al., 2026. Frontiers in nutrition (open-access review; 2.5 h). <https://doi.org/10.3389/fnut.2026.1941474>  
  From the abstract: This review summarizes the production and characteristics of SCFAs. It also discusses the current challenges in this field and outlines future directions, with the aim of providing new insights for the prevention and treatment of immune-related

### Week 42 · 2027-10-18 · Soil, gardening, biodiversity and the human microbiome

*Listed reading: about 12.5 hours.*

- **Who Pays for Missing Selenium? An Actor-Resolved Cost Cascade from Soil to Human Health and the Break-Even Case for Selenium-Enriched Fertilisation in Austria.** Osada D. et al., 2026. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202611.1470.v1>  
  From the abstract: A co-limitation framework shows where low Se can limit the benefit of iodine, iron, copper, zinc, manganese and vitamin

- **Physicochemical properties and ecological and human-health risk assessment of soil-like material excavated from a stabilised municipal solid waste landfill on the Xizang Plateau.** Zhou P et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-11307850/v1>  
  From the abstract: We characterised SLM excavated at 0–5 m depths from the stabilised Lhasa municipal solid waste landfill (Xizang, 3,670 m a.s.l.) and assessed heavy metal contamination, ecological risk and human-health risk using contamination factors, geoaccumulation indices, Hakanson's potential ecological risk index and the USEPA exposure model, with 20,000 Monte Carlo iterations. SLM is therefore unsuitable for direct…

- **Potentially toxic elements in per urban agricultural soils and vegetables with soil to plant transfer pollution assessment and human health risks in Wudil Kano State Nigeria.** Bernard E et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-10564288/v1>  
  From the abstract: Abstract  This study investigated agricultural soil contamination and associated human health risks from consuming vegetables in Wudil, Nigeria. Recommendations include routine monitoring of potentially toxic elements (especially Cd, Cr), improved irrigation, responsible agrochemical use, and periodic food safety assessments to support sustainable peri-urban agriculture and safeguard public

- **Heavy Metals in Park Surface Dust and Soil: Pollution Characteristics, Ecological Risk, and Human Health Risks Across 40 Chinese Cities.** Yang B et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-10000272/v1>  
  From the abstract: Abstract    Purpose  This study presents the first national-scale assessment of heavy metal contamination, ecological risks, and human health implications in paired park surface dust and soil across 40 Chinese cities over a 15 years period (2007–2022). Conclusions  these findings emphasize the necessity of establishing targeted dust and soil management policies in urban parks, particularly in areas with high child…

- **Ecological and Human Health Risks of Construction Chemicals: Impacts on Indoor Air, Soil, and Water Quality 2	and Sustainable Management Approaches—A Comprehensive Review.** M JV et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-10093577/v1>  
  From the abstract: Abstract  Rapid acceptance of Construction Chemicals have revolutionized construction industry, regardless of these advantages the environmental impact by these Chemicals remains a serious challenge to be addressed. Adopting sustainable formulations, regulated application practices, and eco-friendly alternatives like molasses, calcined clays, hydrophobic natural oils, and geopolymer binders are

- **Viral biodiversity and human health: the potential role of environmental bacteriophages in training the human immune system.** Romantschuk M et al., 2026. FEMS microbiology ecology (open-access review; 2.5 h). <https://doi.org/10.1093/femsec/fiag122>  
  From the abstract: We hence hypothesize that phages, through their influence on bacterial communities and their own direct effects, may influence the 'training' of the immune system. However, direct causal evidence is still lacking, and therefore more data are required to test this

- **Species Extinction, Biodiversity, Human Health, and Inevitable Role of Lifestyle Medicine: A Narrative Review.** Stevens J. et al., 2026. American journal of lifestyle medicine (open-access review; 2.5 h). <https://doi.org/10.1177/15598276261464949>  
  From the abstract: Human health and the health of our planet are inextricably linked. The review argues that lifestyle medicine must evolve from individual-focused clinical practice to also explicitly address structural drivers of ecological degradation, including food systems, transport, and urban design, thereby operationalizing planetary health principles in clinical

### Week 43 · 2027-10-25 · Fermented foods

*Listed reading: about 12.5 hours.*

- **Mapping Fermented Food Prevalence and Intake Across European Regions: Results from the PIMENTO Study.** Syrpas M et al., 2025. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202511.2200.v1>  
  From the abstract: This study aimed to char-acterise fermented food intake across four European regions and examine demographic influences on consumption behaviour. Future research should integrate microbiome and other approaches to elucidate their combined health implications

- **Modulation of gut microbiota through  in vitro  exposure to a traditional fermented food in the context of pathogen invasion.** Nyati M et al., 2025. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.1101/2025.03.25.645194>  
  From the abstract: This study examined the potential protective properties of Mabisi, a widely consumed traditional fermented dairy product in Zambia, against pathogen invasion in the gut. These findings highlight the potential of traditional fermented foods as affordable, accessible dietary interventions for improving gut health and preventing infections, particularly in low-resource settings like

- **Distinct modulatory effects of high-fiber and fermented-food diets on gut microbiota, immune function, transit time, and sleep quality in a citizen science randomized controlled trial.** van den Belt M et al., 2025. medRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.1101/2025.08.05.25332853>  
  From the abstract: Compared to CG, HFF showed no difference in microbial diversity, whereas the HDF group showed a significant decrease. The HFF intervention significantly increased blood immune markers including CD5, CD6 and CD8A (T-cell activation), IL-18R1 (inflammatory signaling) and SIRT2, a longevity-associated deacetylase (Q Graphical

- **Probiotic Fermented Food Inhibits Viral Infection; a Concept of Modern Era.** Khan A et al., 2024. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202401.0203.v1>  
  From the abstract: In this review, we focus on the bioactive compounds and probiotic stability in food fermented with probiotic bacterial strains. Clinical and pre-clinical investigations are warranted to explore the dose-response and duration efficacy of probiotic fermented foods against viral

- **Enabling predictive modeling of molecular connections between fermented foods and human inflammation through a paired dataset of cell-based models and multi-omics approaches.** McDaniel EA et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.09.22.753573>  
  From the abstract: Here, we systematically profiled over 100 commercially available fermented foods for their potential to prevent inflammation using a human cell-based model. Raw sequencing data  available on NCBI , species profiling table  available on Zenodo Untargeted metabolomics of fermented foods catalog through partnership with the Periodic Table of Foods Initiative  available on

- **Fermented-Food-Associated Functional Microbes for Healthy Gut Aging: Mechanistic Insights, Food-Matrix Effects, and Emerging Technologies.** Zhang J et al., 2026. Foods (Basel, Switzerland) (open-access review; 2.5 h). <https://doi.org/10.3390/foods15224096>  
  From the abstract: This review critically evaluates fermented-food-derived and fermented-food-associated functional microbes for healthy gut aging using an evidence-weighted framework that distinguishes direct gut-aging evidence, age-relevant evidence, and mechanistic surrogate evidence. Future studies should integrate microbial provenance, food-matrix context, strain-level functional potential, metabolite output, and aging-specific…

- **Smart Chemical Sensors for Monitoring and Detection of Spoilage in Fermented and Non-Fermented Food Products.** Marques-Gomes C et al., 2026. Sensors (Basel, Switzerland) (open-access review; 2.5 h). <https://doi.org/10.3390/s26165186>  
  From the abstract: Smart chemical sensors have emerged as promising tools for real-time monitoring of food spoilage in both fermented and non-fermented products. This article provides an overview of the topic, drawing on the available bibliography from the last five years and the most-cited scientific

### Week 44 · 2027-11-01 · Meat-heavy diets, exercise and the aging gut

*Listed reading: about 12.5 hours.*

- **Herbivore and carnivore microbial signatures indicate diet and health variation in human gut microbiota.** Miura H et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.11.10.765789>  
  From the abstract: We compared gut microbiota profiles of 858 samples from 109 mammalian species and constructed a Herbivore-Carnivore (HC) index based on bacterial groups characteristic of each diet. We demonstrated that the HC balance of gut microbiota captures a conserved diet-related gradient across mammals and provides an interpretable framework linking human diet, microbial function, and

- **Gut Microbiota Fuel Aging Induced by Mitochondrial Dysfunction.** Solagna F et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.10.02.756159>  
  From the abstract: Here, we investigate the bi-directional communication between gut microbiota and host mitochondria in the context of immune regulation, healthspan and lifespan. HIGHLIGHTS  Host-microbiota homeostasis imposes an energetic cost that accelerates aging Dysbiosis and immune myeloid reprogramming are hallmarks of both natural and accelerated aging Microbiota diminish OXPHOS subunit expression and activity systemically…

- **Mechanical unloading and exercise volume differentially modulate the gut microbiome and intestinal gene expression in mice.** Hundam S et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.11.11.765836>  
  From the abstract: This study investigated how hindlimb suspension, different exercise volumes, and exercise following hindlimb suspension affect gut microbial composition and intestinal gene expression in mice. These findings highlight the context-dependent effects of mechanical unloading and exercise on gut microbial composition and intestinal gene

- **Enhancing Quercetin Bioavailability Attenuates Aging Phenotypes via the Gut Microbiota–Intestinal Barrier Axis in Aged Mice.** Naito Y et al., 2026. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202604.0607.v1>  
  From the abstract: In this study, we investigated whether enhancing quercetin bioavailability using EubioQuercetin (EQN) improves aging phenotypes by modulating the gut microbiota–intestinal axis. Therefore, targeting the gut microbiota–intestinal axis via bioavailable dietary polyphenols represents a promising strategy for promoting healthy

- **Effect of long-term ketogenic diet on mouse body weight, adipose tissue, and gut microbiota.** Smolensky I et al., 2025. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-7573540/v1>  
  From the abstract: Here we used 4-month KD in male and female C57Bl/6J mice to describe sex-specific changes in body weight, fat mass, liver metabolism, and gut microbiota composition. This shows that sex differences in metabolic effects of KD are not connected with gut microbiota, reflecting that gut microbiota contributes only partially to the nutritional changes in body weight and fat

- **The gut microbiota-inflammageing axis in cardiometabolic health of older adults and dietary intervention strategies.** Liu X et al., 2026. Frontiers in nutrition (open-access review; 2.5 h). <https://doi.org/10.3389/fnut.2026.1931405>  
  From the abstract: This review systematically synthesises current mechanistic and clinical evidence on the gut microbiota-inflammageing axis and its contribution to cardiometabolic deterioration during ageing, and critically appraises dietary intervention strategies as the most direct and actionable entry point into this feedback loop. By integrating mechanistic insight with translational evidence, this review provides a theoretical…

- **Modulatory effects of exercise interventions on the gut microbiota in older adults: a systematic review and meta-analysis.** Liu J et al., 2026. The journal of nutrition, health & aging (open-access review; 2.5 h). <https://doi.org/10.1016/j.jnha.2026.100885>  
  From the abstract: Subgroup analyses, meta-regression, and restricted cubic spline dose-response analyses were performed.ResultsSixteen studies were included. No significant changes were found in the two dominant phyla or Bifidobacterium; however, Akkermansia increased (g = 0.60, 95% CI: 0.29-0.92, P ConclusionExercise enhances α-diversity and modulates specific genera while maintaining core GM stability in older adults, with…

---

## Block 12 · Weeks 45–48 · Supplemental soil lab tests

**Season (Dec) and practice.** Indoors. Decide what, if anything, is worth sending to a lab next year, and why.

### Week 45 · 2027-11-08 · Soil health tests and what they measure

*Listed reading: about 12.5 hours.*

- **The Impact of the Farming System and Forecrops on Selected Soil Quality Indicators and Oat Yield.** Kwiatkowski CA et al., 2026. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202610.0134.v1>  
  From the abstract: A field experiment was conducted in 2020–2022 at the Czesławice Experimental Farm (Lublin Voivodeship, Poland) to investigate the chemical properties and enzymatic activity of loess soil under oat cultivation, as well as crop productivity (grain yield and grain protein content). Organic oat cultivation resulted in a significantly higher grain protein

- **Peanut-based Rotation Systems Improve Soil Quality by Enhancing Carbon Sequestration and Aggregate Stability.** Li J et al., 2025. Authorea Preprints (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.22541/au.174404500.03126510/v1>  
  From the abstract: This study investigated the effects of peanut-based rotations—winter fallow–spring peanut (CP), winter wheat–summer peanut (WP), winter wheat–summer maize→winter fallow–spring peanut (WMP), and winter wheat–summer maize→winter wheat–summer peanut (WMWP)—on soil aggregates and carbon sequestration, compared to conventional winter wheat–summer maize rotation (WM) in Huang-Huai-Hai Plain of China. This study highlights…

- **The Positive Influence of Compost and Cover Crops on Key Soil Health Indicators in Nut Orchards.** Cooper A et al., 2026. EcoEvoRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.32942/x2tq1p>  
  From the abstract: Over three years, this study evaluated the effects of stacked soil health practices in five nut orchards (almonds and walnuts) in California. The increase in SOC storage highlights the potential of orchard soils to serve as a significant carbon sink while supporting agricultural sustainability and resilience to climate

- **Influence of Irrigation Water Quality on Soil Health Indicators in a Semi-Arid Irrigation Scheme: Evidence from Kagitumba, Rwanda.** Ikundabayo S et al., 2026. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202605.0600.v1>  
  From the abstract: This study evaluated the influence of irrigation water quality on soil physical and chemical properties within the Kagitumba Irrigation Scheme in Eastern Rwanda. These results underscore the critical role of irrigation water quality in shaping soil health and emphasize the need for improved water filtration and integrated nutrient management to enhance long-term

- **Sensitivity variations on soil health indicators related to arbuscular mycorrhizae in a highly disturbed urban basin of Buenos Aires, Argentina.** Moreno MG et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-9107710/v1>  
  From the abstract: In this work, we explore the potential of arbuscular mycorrhizal fungi (AMF) diversity, plant mycorrhizal status, and glomalin-related soil proteins (GRSP) concentration as bioindicators of soil health. Both AMF species richness and GRSP concentrations were reliable biological indicators of soil health; while GRSP increases with soil toxicity, AMF richness decreases with soil

- **A review on effective soil health bio-indicators for ecosystem restoration and sustainability.** Bhaduri D et al., 2022. Frontiers in microbiology (open-access review; 2.5 h). <https://doi.org/10.3389/fmicb.2022.938481>  
  From the abstract: The objective of this review is to compile a set of effective bio-indicators for developing a better understanding of ecosystem restoration capabilities. This review identifies key management strategies that can help in ecosystem restoration and maintain ecosystem

- **Farmers' indicators of soil health in the African highlands.** Eze S et al., 2021. Catena (open-access review; 2.5 h). <https://doi.org/10.1016/j.catena.2021.105336>  
  From the abstract: This study aims to collate and evaluate case study analyses of farmers' awareness and use of soil health indicators in African Highlands. Integration of farmers' observation techniques and conventional soil testing in a hybrid approach is recommended for a more targeted assessment of soil health to inform appropriate and sustainable land management

### Week 46 · 2027-11-15 · Metals in garden and urban soil

*Listed reading: about 12.5 hours.*

- **Disentangling spatial patterns and driving factor interactions of urban soil heavy metals using machine learning with multi-source heterogeneous data: A case study in Nanjing, China.** Yue H et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-11163484/v1>  
  From the abstract: Abstract  To elucidate the spatial differentiation characteristics and driving mechanisms of heavy metals in soils across the Nanjing urban area, this study integrated four machine-learning (ML) algorithms combined with ordinary kriging (OK), local indicators of spatial association (LISA), SHapley Additive exPlanations (SHAP), and structural equation modeling (SEM). The explained spatial variance based on SEM of the…

- **Pathways to circular and regenerative urban agriculture through stakeholder-informed approaches.** Untereiner E et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-8710625/v1>  
  From the abstract: This study identifies systemic barriers, stakeholder actions, and transformation pathways to healthy soil and sustainable urban agriculture through carbon and nutrient circularity. By integrating stakeholder perspectives into transformation design, the results demonstrate how a transformation to healthy soils for sustainable urban agriculture can be positioned as foundational infrastructure for regenerative urban…

- **Growing local and circular: The potential of peri-urban agriculture in reducing imports and environmental impacts.** Arosemena JD et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-10546230/v1>  
  From the abstract: We explore these circular nutrient strategies (CNS) —compost, struvite and ammonium salts from wastewater, and pruning residues —using a cradle-to-market-gate life cycle assessment to compare local and conventionally imported crops and assess their contribution to lowering the environmental footprint of meeting annual urban crop demand. UA must therefore pair CNS with crops that intrinsically outperform imported…

- **Urban soil microbiomes exhibit taxonomic and functional potential for enhanced contaminant cycling.** Stohel IL et al., 2024. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.1101/2024.05.09.592449>  
  From the abstract: Although all urban soil microbiomes are influenced by common anthropogenic processes, we lack generalizable patterns in how urbanization impacts the composition and functional potential of the global soil microbiome. Overall, our work aids in deriving testable hypotheses and in modeling the feedbacks between growing metropolitan areas and the processes impacting global environmental

- **Calculating the effect of intensive use of urban organic waste on soil concentrations of potentially toxic elements in a peri-urban agriculture context in Norway.** Løes A et al., 2024. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-5225181/v1>  
  From the abstract: For a rough answer to this question, we used soil data from ten case farms near Oslo and Bergen (Norway) to estimate how PTE concentrations increased when the demand for nitrogen (N), phosphorus (P) and potassium (K) in a theoretical carrot crop produced every year was covered by compost or digestate from source-separated food waste, or composted garden waste, compared with manure from horses and poultry which are…

- **Beyond the green myth: a scoping review of spatial justice and structural barriers to therapeutic urban agriculture for vulnerable communities.** Ye X et al., 2026. Frontiers in public health (open-access review; 2.5 h). <https://doi.org/10.3389/fpubh.2026.1907463>  
  From the abstract: To address this gap, we systematically mapped the physical, economic, and institutional mechanisms impeding therapeutic UA for vulnerable communities.MethodsAdhering to JBI and PRISMA-ScR methodologies, we executed a systematic retrieval across Web of Science and Scopus from database inception to March 2026, yielding 304 records. As its primary contribution, this review proposes a multidimensional "healing justice"…

- **Participatory science in urban soil research: A framework for overcoming challenges and expanding public engagement.** Paltseva AA. et al., 2025. iScience (open-access review; 2.5 h). <https://doi.org/10.1016/j.isci.2025.112361>  
  From the abstract: Urban soils play a crucial role in supporting city sustainability, including green infrastructure, food production, water regulation, and climate resilience. The broader significance lies in the framework's ability to foster reciprocal relationships between scientists and communities, where shared knowledge, action, and responsibility strengthen urban soil

### Week 47 · 2027-11-22 · Spectroscopy, pXRF and low-cost sensing

*Listed reading: about 12.5 hours.*

- **Characterization of organic carbon composition in coastal soils by mid-infrared attenuated total reflectance spectroscopy.** Janik LJ et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-10493994/v1>  
  From the abstract: This study used mid-infrared attenuated total reflectance (MIR-ATR) in the field for characterization of OM in coastal vegetated sites. Conclusions  It was concluded that the type of vegetation affected the soil chemistry and that MIR-ATR can be used to track changes in soil organic matter under different coastal vegetation

- **Comparative Assessment of Portable X-ray Fluorescence and Atomic Absorption Spectrophotometry for Metal Analysis in Urban Dumpsite Soils of Ibadan, Nigeria.** Olalekan OO et al., 2025. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-7919172/v1>  
  From the abstract: This study compares the analytical performance of p-XRF and AAS in quantifying trace and major metals in urban dumpsite soils from Ibadan, Oyo State, Nigeria. Pearson correlation analysis revealed a very strong positive correlation for Ca (r = 0.950,

- **Validation-Aware VNIR Spectroscopy Reveals Target-Specific Transferability of SOC, SIC, and Gypsum Predictions in Dryland Agricultural Soils.** Allagui W et al., 2026. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202609.0396.v2>  
  From the abstract: We evaluated visible–near infrared (VNIR) spectroscopy for predicting these three properties in 216 samples from 18 plots, nested within six oasis sites spanning two oasis management systems, three topographic positions, and six soil depths, with particular emphasis on how validation design affects apparent model accuracy. Validation design, together with the spatial scale at which independence is imposed,…

- **Soil provenance using ATR-FTIR spectroscopy augmented with chemometrics–A pilot study.** Yadav PK et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-10693333/v1>  
  From the abstract: The spectral data obtained from ATR-FTIR were further processed using multivariate statistical techniques such as Principal Component Analysis (PCA) and Partial Least Squares Discriminant Analysis (PLS-DA) to interpret the results and classify the samples. The present study effectively highlights the potential of ATR-FTIR spectroscopy combined with chemometric analysis as a reliable, rapid, and non-destructive…

- **Quantification of soil carbon and moisture content in varying-moisture soils withLaser-Induced Breakdown Spectroscopy and machine learning.** Heikkilä P et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-10160249/v1>  
  From the abstract: Abstract  We combined laser-induced breakdown spectroscopy (LIBS) with LED-based vis-NIR reflectance and multivariate machine learning to predict total carbon (TC) concentration and gravimetric moisture content (MC) in variably processed soils under varying humidity. These results show that LIBS with auxiliary reflectance and machine learning can deliver useful TC and MC predictions from varying moisture soils with…

- **Dynamic Nature of Soil Iron Minerals: Recent Advances Using Iron Isotope Tracers and Mössbauer Spectroscopy.** Notini L et al., 2026. Environmental science & technology (open-access review; 2.5 h). <https://doi.org/10.1021/acs.est.6c07339>  
  From the abstract: Here, we provide a perspective on the application of iron isotopic tracers to the development of atomic-scale mechanistic understanding of Fe mineral dynamics. Iron isotopes are increasingly used in Fe biogeochemistry research, and our analysis will point out unique opportunities offered by 57Fe tracers to unravel important questions in soil biogeochemistry

- **Synchrotron X-Ray Imaging and Spectroscopy in Soil Improvement and Remediation: A Review and Perspective.** Chen C et al., 2026. Nanomaterials (Basel, Switzerland) (open-access review; 2.5 h). <https://doi.org/10.3390/nano16080456>  
  From the abstract: This review systematically explores recent advances in soil research that deepen our knowledge on the chemical states, spatial distribution, and dynamic interactions of heavy metals and organic contaminants via synchrotron-based techniques (e.g., micro-XRF imaging, FTIR, SR-μCT). We hope this work emphasizes the role of synchrotron science in field-scale soil applications and inspires future, mechanism-driven,…

### Week 48 · 2027-11-29 · Measuring soil carbon honestly: sampling and uncertainty

*Listed reading: about 11.5 hours.*

- **UAV Hyperspectral Mapping of Soil Organic Carbon: A Quality-Controlled Workflow from Field Sampling to Spatial Prediction.** Ampas H et al., 2026. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202610.0251.v1>  
  From the abstract: This study presents a quality-controlled workflow in which radiometric calibration, harmonisation against proximal spectroradiometer measurements, pixel-level screening, spectral support definition and model validation are treated as interdependent components of a single procedure. These results indicate that the spectral support should be defined to match the field sampling support, and that this correspondence…

- **High-Resolution Soil Organic Carbon Mapping with Interpretability and Uncertainty Quantification in Hungarian Croplands.** Liu J et al., 2026. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202606.1587.v1>  
  From the abstract: Focusing on croplands in Hungary, this study developed a region‑specific framework that produces a 30 m resolution SOC content map from multi-temporal bare-soil composite images and DEM derivatives, with SHAP‑based interpretability and pixel‑wise uncertainty quantification. This study produced a 30 m resolution SOC content prediction map for Hungary cropland, offering a transferable methodology for accurate SOC…

- **Measurement noise limits soil carbon forecasting and crediting across European monitoring points.** Hasan MR et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-11493951/v1>  
  From the abstract: Here, threesurveys of 8,275 European points show that measurement noise makes up at least 94% of themeasured six-year change. Crediting should therefore rest on measurement error estimated fromrepeated samples, a mean-reversion benchmark and enrolment rules that ignore single

- **Prediction of Soil Organic Carbon Using Machine Learning Algorithm in Long-Term Ecological Monitoring Plots of Southern Dry Mixed Deciduous Forests, Telangana, India.** Patel R et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-10665919/v1>  
  From the abstract: Results  Soil pH was near neutral. Conclusion  The findings highlight the importance of soil moisture and available nutrients (N, P and K) as key covariates for accurate SOC prediction in dry deciduous forest soils, with the random forest model performing best, while the support vector machine model requires further

- **Response of soil organic carbon to revegetation, engineering measures and extreme rainfall-triggered erosion in an agricultural watershed in the loess tableland–gully region of China.** Li J et al., 2025. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-7505603/v1>  
  From the abstract: We aim to study the effects of revegetation, engineering measures and heavy rainstorm–induced erosion on SOC in the different topography. Conclusions Engineering measures and vegetation measures can increase organic carbon, while erosion leads to a decrease in organic

- **Productivity-based sampling for field-scale soil organic carbon mapping: from regional models to carbon farming needs.** Pejović M et al., 2026. Environmental monitoring and assessment (open-access article; 1.5 h). <https://doi.org/10.1007/s10661-026-15793-1>  
  From the abstract: This study evaluates an innovative field-scale targeted sampling strategy within a regional hybrid spatial prediction model that combines machine learning and geostatistics. The results demonstrate that integrating regional models with productivity-based targeted sampling can substantially improve field-scale SOC prediction while avoiding the risks of misleading assessments associated with unfavorable sampling…

---

## Block 13 · Weeks 49–52 · Permaculture, cold-climate perennials and synthesis

**Season (Dec) and practice.** Indoors. Rewrite this syllabus for the following year from what the lots actually did.

### Week 49 · 2027-12-06 · Permaculture, food forests and the evidence

*Listed reading: about 12.5 hours.*

- **Operationalising the context in regenerative agriculture: decision-making and farm variability.** Mattila TJ et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.09.28.748194>  
  From the abstract: Here we demonstrate that a workable farm context can be created based on a value survey, open satellite and soil data, and published models for vegetation gross primary productivity and soil erosion. This facilitates benchmarking and co-learning as well as enables land managers and advisors to identify the farm context for planning effective responses to soil

- **Regenerative Agriculture and Planetary Health: A Framework for Understanding Co- benefits Across Environmental, Human, and Animal Health.** Sadzewicz A et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-10503432/v1>  
  From the abstract: This paper synthesizes the peer-reviewed literature across five benefit categories: carbon sequestration, soil health, water quality, animal welfare, and reduction of human exposures to hazardous agricultural chemicals and biological agents. Empirical research comparing health outcomes in communities adjacent to regenerative versus conventional farms, economic modeling of reduced agricultural chemical exposures, and…

- **Does Regenerative Agriculture Strengthen Rural Resilience? Gender-Differentiated Evidence on Productivity and Food–Nutrition Security in Rural Nigeria.** Omotoso AB. et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-10598777/v1>  
  From the abstract: This study examines the determinants of RA adoption and estimates its gender-differentiated effects on agricultural productivity and FNS among rural households in Nigeria. Such interventions can enhance equitable participation in RA and ensure that its productivity, food-security, and nutrition benefits are broadly

- **GLEANING FROM NATURE'S WISDOM: AN INTEGRATED FRAMEWORK OF BIOMIMICRY, PERMACULTURE, AND AGROECOLOGY FOR SUSTAINABLE AND TRANSFORMATIVE KNOWLEDGE MANAGEMENT AND LIBRARIANSHIP.** AJAYI B. et al., 2026. ScienceOpen Preprints (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.14293/pr2199.004177.v1>  
  From the abstract: This study advances a conceptual framework that integrates ecological wisdom from biomimicry, permaculture, and agroecology to reimagine sustainable and transformative practices in knowledge management and librarianship. The study contributes to theory by bridging ecological design principles with information science, and to practice by offering librarians and knowledge managers a roadmap for cultivating…

- **Evaluating the application of biochar on sweet corn production, soil health, and its role in regenerative agriculture.** Rodriguez G et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-9290933/v1>  
  From the abstract: Abstract    Biochar, which is a carbon-based organic material that can be used as a soil amendment, has been found to improve many aspects of crop production and soil health. These results show that the application of biochar improves the overall crop production of sweet corn and soil health in Hawaiʻi and would be a beneficial amendment for regenerative agricultural

- **Regenerative agriculture-a definition and philosophy.** Congreves KA. et al., 2025. NPJ sustainable agriculture (open-access review; 2.5 h). <https://doi.org/10.1038/s44264-025-00097-7>  
  From the abstract: Here, I discuss the processes of degradation and regeneration as applied to agriculture, and how regenerative agriculture converges and diverges from related concepts. Conceptualized this way, regenerative agriculture has the potential to support broader agroecological transitions towards more sustainable

- **Integrated single cell transcriptomics analysis for unraveling heterogeneity and plasticity of root cells for sustainable and regenerative agriculture.** Yasmeen E et al., 2026. Frontiers in plant science (open-access review; 2.5 h). <https://doi.org/10.3389/fpls.2026.1881910>  
  From the abstract: This review examines what scRNA-seq, spatial transcriptomics and machine learning have so far established about root cellular heterogeneity and regulatory architecture. This delimits the technical constraints that presently bound their application to crop improvement including protoplasting bias, transcript dropout and incomplete state of crop reference atlases to support sustainable and regenerative

### Week 50 · 2027-12-13 · No-till, cover and living mulch

*Listed reading: about 12.5 hours.*

- **Metagenome-assembled genomes (MAGs) revealed a functionally stratified microbiome in Jeevamrit, enabling co-operative nutrient cycling and rhizospheric growth promotion in the natural farming practices.** Agwan D et al., 2026. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.64898/2026.04.21.719941>  
  From the abstract: In this study, we reconstructed 16 high-quality metagenome-assembled genomes (MAGs) from Jeevamrit under two critical mixing regimes to elucidate the contributions of key taxa affiliated with Pseudomonadota, Bacillota, and Bacteroidota to nutrient cycling and plant growth promotion. By uncovering the roles of key microbes and their cooperative metabolic interactions, this work provides a scientific basis for…

- **Decoupling the effects of environment and management on cover crop biomass production across temperate cropping systems.** De Paepe J et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-9716011/v1>  
  From the abstract: This study decouples the relative influence of management decisions versus biophysical conditions on CC above-ground biomass (AGB) across four botanical compositions: gramineous, leguminous, cruciferous, and mixtures. Conclusions  These findings move beyond general reporting by providing a scalable framework to tailor CC management to family-specific ecological strategies, ultimately maximizing carbon sequestration…

- **Poultry Litter and Freeze Event Implications for Cover Crop Composition and Nitrogen Cycling in a Subsequent Organic Kale System.** Pulliam JJ et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-8694476/v1>  
  From the abstract: In this study, four rates of poultry litter (0, 1.8, 3.6, and 7.2 Mt ha  − 1  ) were applied to white oat (  Avena satvia L. Oats with poultry litter application and freeze treatments had significantly less inorganic N recovery compared to unfrozen oats with poultry litter application recovering, 1.7% and 9.2% of oat-derived total N,

- **Nitrogen Mineralization of Cover Crop Residue Depends on Carbon to Nitrogen Ratio and Soil Temperature.** Gomes A et al., 2025. Authorea Preprints (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.22541/au.175925383.38202422/v1>  
  From the abstract: We conducted a 112-d laboratory soil incubation experiment using ‘Merced’ rye (Secale cereale) cover crop shoot biomass, with four carbon to nitrogen (C/N) ratios (10, 14, 19, and 30), at three temperatures (10°C, 15°C, and 20°C). These results provide useful information to help farmers and policymakers understand mineralization dynamics from fall-, winter-, or spring-terminated cereal cover

- **Korean Natural Farming practices are dominated by a limited number of microbes and decrease fungal diversity.** Thompson C et al., 2025. bioRxiv (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.1101/2025.09.26.678907>  
  From the abstract: We investigated whether IMO cultivation can propagate unique microbiomes and maintain microbial diversity through successive IMO stages for restoration of flood contaminated soils. Additional relevant SDGs include: SDG 13 (Climate Action), SDG 11 (Sustainable Cities and Communities), SDG 2 (Zero Hunger), and SDG 3 (Good Health and

- **The functional role of ants in no-till cropping systems.** Fajemisin AO et al., 2026. Pest management science (open-access review; 2.5 h). <https://doi.org/10.1002/ps.71152>  
  From the abstract: This review examines how no-till farming practices create opportunities for ants to establish and contribute to pest suppression, weed-seed removal, and soil improvement in temperate row crops. Pest Management Science published by John Wiley & Sons Ltd on behalf of Society of Chemical

- **Inoculation is more effective for main crops than for preceding cover crops and does not affect the arbuscular mycorrhizal community in no-till vegetable systems.** Facco CC et al., 2026. Mycorrhiza (open-access review; 2.5 h). <https://doi.org/10.1007/s00572-026-01255-6>  
  From the abstract: We evaluated the use of Rhizophagus irregularis-based inoculants in cover crops and subsequent commercial crops in a no-till system and assessed their effects on soil biological attributes and crop yield. The results of the experiments in locations with different soils revealed that, overall, direct crop inoculation increased the yields of bean, okra, and corn by 30%, 33%, and 19%, respectively, and intensified soil…

### Week 51 · 2027-12-20 · Cold-hardy perennial fruit and nuts

*Listed reading: about 12.5 hours.*

- **Stage-Dependent Effects of Abscisic Acid and Seaweed Extract on Cold Hardiness and Protective Metabolism in Grapevine (Vitis vinifera L. cv).** KANDİLLİ GG et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-11468022/v1>  
  From the abstract: This study evaluated the effects of foliar ABA and SW applications on bud cold hardiness and associated biochemical responses in three  Vitis vinifera  cultivars over two consecutive growing seasons. PCA further demonstrated clear associations between freezing tolerance and biochemical traits and confirmed that treatment responses were strongly genotype and stage dependent.The results provide physiological evidence…

- **Antibacterial characteristics of black currant fruit extracts.** Kranz S et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-9009320/v1>  
  From the abstract: Results  : AFJ was most efficient, causing total suppression of F.n., P.g. Further research should aim on investigating the function of blackcurrant fruit extracts in controlling oral biofilm

- **Effect of Blue and Red Light-Emitting Diodes on Haskap (Lonicera caerulea L.) Postharvest Storage.** Wang Z et al., 2025. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-6221609/v1>  
  From the abstract: The results indicated that red and blue LEDs significantly increased weight loss in haskap compared to the dark treatment. However, the weight loss under LEDs needs to be addressed with adjustments of irradiation intensity or duration in the

- **The Influence of Storage Technologies on the Quality and Storability of Blackcurrant (Ribes nigrum) Tihope cv.** Skorupińska A et al., 2025. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202510.0720.v1>  
  From the abstract: The objective of this study was to evaluate the changes in the fruit quality of blackcurrant ‘Tihope’ cv. After storage, vitamin C, polyphenols, sugars, and antioxidant activity remained at a high level similar to the harvest

- **A Reproducible HPLC Method for Phenolic and Carbohydrate Analysis in Juneberry (Amelanchier alnifolia Nutt.).** Smith G et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-9520495/v1>  
  From the abstract: This study describes the development of a high-performance liquid chromatography (HPLC) method for the extraction and quantification of phenolic compounds and carbohydrates within freeze-dried  A  . This method provides a way to reproduce chromatographic separation, extraction, and quantification of high enough quality for comparative biochemical characterization of juneberry cultivars that can be applied to a broad…

- **Cold hardiness mechanisms and modeling: existing approaches and future avenues.** Charrier G et al., 2026. The New phytologist (open-access review; 2.5 h). <https://doi.org/10.1111/nph.70863>  
  From the abstract: We describe the main paradigms driving the different types of cold hardiness models (empirical to process-based), their similarities and differences. To increase the realism of cold hardiness models, we describe the potential of a fourth approach, based on the perception of environmental signals, how it translates into cold acclimation/deacclimation and provide recommendations to develop this

- **Saskatoon berry (Amelanchier alnifolia): nutritional composition, phytochemical, health benefits, shelf-life extension and utilization.** Li D et al., 2026. Food science and biotechnology (open-access review; 2.5 h). <https://doi.org/10.1007/s10068-025-01997-7>  
  From the abstract: In this review, we summarize the current developments in STB as a potential source of bioactive compounds. Recommendations for maximizing the potential of STB in promoting their development as functional food materials/ingredients are also

### Week 52 · 2027-12-27 · Succession, novel ecosystems and restoration

*Listed reading: about 12.5 hours.*

- **Informal green spaces as a strategic opportunity for urban rewilding in densely built environments.** Tan L et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-11440823/v1>  
  From the abstract: In this study, the potential of Informal Green Spaces (IGS) is investigated as strategic rewilding opportunities. These findings open new avenues for urban rewilding in densely built environments, with the potential to support urban regeneration while making cities wilder and more

- **Trajectory and global trends in two decades of scientific research on ecological restoration, natural regenerations, and forest recovery: a bibliometric synthesis.** Rafael NV et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-11078303/v1>  
  From the abstract: This study conducted a longitudinal bibliometric analysis (2005–2025) of 18,582 documents from the Web of Science Core Collection to assess the intellectual structure and project the frontiers of ecosystem restoration globally. This study clarifies the state of the art in the field and provides strategic guidelines to align academic research with global goals for climate resilience and the conservation of…

- **Altitudinal gradient drives significant changes in soil physico-chemical properties and microbial community after ecological restoration on Qinghai-Tibetan plateau.** Wang B et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-10200579/v1>  
  From the abstract: This study investigated soil characteristics, soil microbial composition, soil metagenomics, and environmental factors across high-altitude gradients. Overall, the results highlight that spatial distance and soil nutrients are the key factors determining the differences in soil microbial community

- **Life-form composition of spontaneous vegetation drives root biomass patterns in southeastern Amazonian agroforestry systems.** Souza TG et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-9210890/v1>  
  From the abstract: This study evaluated five AFS modules in southeastern Pará, Brazil, to assess how vegetation richness, density, and life-form composition influence fine- and coarse-root biomass. Richness and density of spontaneous vegetation were negatively correlated with root biomass

- **Multidimensional synergistic adaptive mechanisms of Betula luminifera and its implications for ecological restoration in karst habitats.** Tang D et al., 2026. Frontiers in plant science (open-access review; 2.5 h). <https://doi.org/10.3389/fpls.2026.1963491>  
  From the abstract: To address this gap, this review systematically synthesizes the existing evidence and proposes a carbon-driven synergistic adaptation framework, in which photosynthetic carbon serves as the universal currency, dynamically allocated among growth, resource acquisition, and defense to optimize fitness under compound stress.

- **Review: roles of mycorrhizal symbioses and associated soil microbiomes in ecological restoration.** Lethielleux-Juge C. et al., 2025. Frontiers in microbiology (open-access review; 2.5 h). <https://doi.org/10.3389/fmicb.2025.1456041>  
  From the abstract: The ecological roles of Arbuscular Mycorrhizal Fungi (AMF) are diverse, providing essential nutrients to host plants, tolerance to stress, and regulation of metabolic pathways, greatly involved in soil C dynamics, unlocking minerals and promoting reactive Fe minerals. New quality indicators to compare rehabilitation studies are

---

The reading lists were assembled by automated search of Europe PMC (preprint servers first: bioRxiv, Research Square, Preprints.org, EcoEvoRxiv, arXiv and others; then open-access reviews and articles) on 2026-11-29, with a keyword filter. **They were not hand-curated, and nobody has read these papers for you.** Each annotation is one or two sentences taken from the paper's own abstract. Expect some off-topic or weak entries, especially papers from climates unlike zones 3–5; strike them and substitute. Preprints are not peer reviewed. Week zero is the usual one: read the whole list, then rewrite it to make it yours.

**Hours, and how much of them to actually use.** Preprints and articles are budgeted at 1.5 h each (read, notes, one paragraph in your own words), reviews at 2.5 h. Weeks marked *thin* fall short of ten hours from the list alone; the block practice and a search of your own make up the difference.

**Calendar.** Week 1 begins Monday 2027-01-04. Blocks follow the zone 3–5 year: indoor subjects (microscopy, tissue culture, gut, lab tests) sit in the frozen months; fungi, worms, water and planting sit where the ground allows.

---

## Where it falls short, and where to look next

Read this before week one. The list is honest about being a machine's first pass.

**1. Nothing is hand-selected.** The readings came from one automated Europe PMC search on 2026-11-29 with a keyword filter, not from anyone's judgment about what is good, relevant, or right for zones 3–5. Expect ten to twenty percent of entries to be off-topic or weak, and expect the off-topic ones to look plausible from the title. *Where to look next:* start from two or three good open-access reviews in a block, read their reference lists, and substitute what they cite — a review's bibliography is a curated list that already cost someone months.

**2. The annotations are not annotations.** Each line after a paper is one or two sentences lifted from that paper's own abstract by a script; some are cut off mid-sentence, and none reflect whether the paper is any good. *Where to look next:* skim the abstract yourself before committing an hour (the DOI link goes straight there), and delete anything whose abstract does not name a mechanism, a site, or a number.

**3. Climate and zone fit is in the structure, not in the papers.** Filtering removed obvious tropical and arid studies, but plenty of survivors are from other climates: maize, wheat, orchard and greenhouse systems mostly. *Where to look next:* add geography to the search — Iowa, Minnesota, Wisconsin, Ontario, Quebec, the Nordics, "boreal", "temperate", "cold climate" — and prefer papers with field sites in zones 3–5 over pot studies anywhere.

**4. The literature is skewed toward what is trendy and preprint-friendly.** Microbiomes and eDNA are over-represented; practical craft is under-represented. There is almost nothing here on **how to actually do it**: microscope technique, culture media, rooting protocols, mulch depths, sawdust spawn rates. *Where to look next:* protocol repositories rather than journals — protocols.io, OpenWetWare, and open-access methods journals such as *Plant Methods*; university extension bulletins for zone-specific practice; and for microscopy the classic soil-ecology method papers (dilution plates, Baermann funnels, the line-intercept method for fungal hyphae), which are old, cheap, and not on preprint servers.

**5. Nothing paywalled, which means the field's standard references are missing.** *Where to look next:* the works that anchors any soil-fungi reading list — Kirk and Farrell (1987) on the ligninolytic system, Hatakka's white rot reviews, the *Phanocerochaete chrysosporium* genome paper (Martinez et al. 2004) — plus the practitioner books: Fukuoka, *The One-Straw Revolution*; Stamets, *Mycelium Running*; Holzer on hugelkultur. Find them in a library, a used bookshop, or a colleague's shelf, and treat them as the spine the papers hang on.

**6. Weeks that are specifically weak.** Go straight to the fix:

- **Week 13, white rot enzymology** came back with wood preservation and grapevine disease papers. Search instead for *selective delignification*, *Ceriporiopsis subvermispora*, *manganese peroxidase regulation*, *versatile peroxidase*, and *ligninolytic gene expression*; the enzymology is well covered in journals like *Applied and Environmental Microbiology* and *Fungal Genetics and Biology*.
- **Week 26, mulch and wood chips** is the only thin week, and the search filled up with plastic-film papers. Search *arboricultural woodchip mulch*, *ramial chipped wood* (there is a whole French-language literature on *bois raméal fragmenté*), *municipal tree residue compost*, and the open archive of *Arboriculture and Urban Forestry*.
- **Week 36, nitrogen-fixing shrubs** returned sea buckthorn nutrition and alder genomes, not symbiosis. Search *actinorhizal symbiosis*, *Frankia* infection, *Elaeagnus* and *Shepherdia* nitrogen fixation, *Ceanothus*, and *Alnus* nodulation.
- **Week 42, soil and the human microbiome** returned contaminant risk assessments. Search the actual hypothesis names: *biodiversity hypothesis*, *Old Friends hypothesis*, *environmental microbiome exposure and immune regulation*, *farm dust and asthma*, *gardening and gut microbiota*.
- **Week 51, cold-hardy fruit and nuts** returned fruit chemistry. For hardiness and cultivar performance, search *haskap cultivar evaluation*, *Ribes breeding*, *cold hardiness deacclimation*, *winter injury orchard*, and then step outside the journals: breeding program reports, USDA GRIN germplasm notes, and state extension variety trials are where the zone 3–4 answers actually live.

**7. The workload is about double what is needed.** 361 items at 1.5 hours each is roughly 540 hours, which is a third of a year of full-time study. **Cut it to three items a week (about 160 items, roughly 9 hours with notes), and use the spare time on the lots.** If a block feels thin, add one review rather than three papers.

**8. Prompting for a cheaper run.** To get this at about half the cost next time, say something like:

> Build the 52-week syllabus again, at half cost: 13 four-week blocks, **three annotated items per week (about 160 total)**, preprints first then open-access reviews. Fetch **six candidates per week, one query per week, using the lite result type**; do not print candidate lists in the transcript; fetch abstracts only for the items you keep. Skip the top-up and fix passes. Do not chase ten hours a week — budget three items and state the hours honestly. Stop at the first usable set and say where it is weak.

That halves it three ways: fewer items written out (the expensive part), fewer and lighter API calls, and no candidate dumps in the conversation.

---

## Struck at Mark's instruction, 2026-11-30: the anthropogenic-warming frame

Removed from the week lists because the framing, not the subject, was the warming hypothesis:
greenhouse-gas mitigation, climate-smart positioning, climate scenarios and projections,
"climate-driven" attribution, and atmospheric carbon removal. Listed rather than deleted so the
count stays visible.

- **Climate-driven distribution shifts of invasive earthworm species in a river basin affected by mining tailings.** Mota FMM et al., 2025. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-6056861/v1>
- **Potential Impacts of Climate Change on the Toxicity of Pesticides towards Earthworms.** Kaka H et al., 2021. Journal of toxicology (open-access review; 2.5 h). <https://doi.org/10.1155/2021/8527991>
- **Silicon-Modified Biochar in Sustainable and Climate-Resilient Agroecosystems.** Dziągwa-Becker M et al., 2026. Preprints.org (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.20944/preprints202611.1726.v1>
- **Biochar: A Sustainable Solution for Mitigating Greenhouse Gas Emissions and Enhancing Soil Productivity-A Review.** Adekiya AO et al., 2026. Scientifica (open-access review; 2.5 h). <https://doi.org/10.1155/sci5/5690423>
- **A systematic review on soil microbial shifts under drought stress: a climate-smart agriculture perspective.** Ramatsitsi N et al., 2026. FEMS microbiology ecology (open-access review; 2.5 h). <https://doi.org/10.1093/femsec/fiag044>
- **Effects of Plant Decomposition and Soil Respiration on CO2 in the Atmosphere via Global Temperature Changes.** Nishioka M. et al., 2024. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-3873594/v1>
- **Climate refugia and tailings-impacted areas: a spatial framework for prioritizing conservation and restoration of native bees in the Rio Doce watershed.** Dickinson B et al., 2026. Research Square (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.21203/rs.3.rs-9818070/v1>
- **Rhizosphere microbiome engineering with PGPR to combat soil-mediated climate change.** Longhinos NB et al., 2026. Frontiers in microbiology (open-access review; 2.5 h). <https://doi.org/10.3389/fmicb.2026.1880722>
- **How to measure, report and verify soil carbon change to realize the potential of soil carbon sequestration for atmospheric greenhouse gas removal.** Smith P et al., 2020. Global change biology (open-access review; 2.5 h). <https://doi.org/10.1111/gcb.14815>
- **Projecting potential distribution patterns of five Poaceae species for ecological restoration under climate change scenarios using Biomod2.** Chen M et al., 2026. Authorea Preprints (preprint, not peer reviewed; 1.5 h). <https://doi.org/10.22541/authorea.15008107/v1>
