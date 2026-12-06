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
