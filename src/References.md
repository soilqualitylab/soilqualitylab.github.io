# References — an annotated bibliography for a serious amateur

*The reading behind the [pipeline](PIPELINE.md) and the [dashboard](RESEARCH_DASHBOARD.md). Not a citation
list for a paper nobody will write: **the shelf an amateur builds** to become genuinely capable on two plots.*

**How to use it.** Three columns of judgement, every entry:

- **What** — the thing itself, in one line.
- **Why** — what it changes in how you work. If an entry has no answer here, it is not on the shelf.
- **Level** — *(start)* read first, *(working)* you will return to it, *(deep)* full study, an autumn's evenings.

**Access.** *open* means free PDF, open journal or preprint server. *paid* means buy it, borrow it, or ask a
library. *mixed* means some of it is open. Prices and access change; check before you buy.

**Honesty note.** This bibliography is assembled from working knowledge, not from a live database. Entries
marked **verify** are ones you should confirm before citing. Titles and years are the parts most likely to be
slightly wrong; the *why* is the part that matters here.

---

## 1. Read this first, if you have one hour

| Where to start | What | Why | Level |
|---|---|---|---|
| **USDA-NRCS, *Soil Survey Manual* (Handbook 18)** — open | The American field manual: horizons, texture, structure, colour, description vocabulary | It is the controlled vocabulary your notes should use, and it is free. Start at chapter 3 | *start* |
| **Brady & Weil, *The Nature and Properties of Soils*** — paid | The standard undergraduate text, updated for decades | The one book that covers everything from texture to microbiology, at a level an autodidact can actually read | *start* |
| **Lehmann & Kleber (2015), "The contentious nature of soil organic matter", *Nature*** — mixed | The argument over what soil organic matter actually is | Teaches the habit this whole project needs: contested ≠ settled, and the map is not the ground | *start* |
| **Roberts et al. (2017), "Cross-validation strategies for data with temporal, spatial, hierarchical or phylogenetic structure", *Ecography*** — open | Why random k-fold lies about soil data | The single most useful statistics paper for this project. It is the reason splits are by grid point | *start* |
| **Viscarra Rossel et al. (2016), "A global spectral library to characterize the world's soil", *Earth-Science Reviews*** — paid | The case for spectral libraries, with methods | What "stand on shoulders" means in practice, including what a library cannot give you | *working* |

---

## 2. Soil science foundations

| Entry | What | Why | Level |
|---|---|---|---|
| **Schaetzl & Anderson, *Soils: Genesis and Geomorphology*** — paid | Landscape-scale soil formation; parent material, topography, time | Explains why your two lots differ before you measure anything. Read the chapters on anthroposols and fill | *working* |
| **Soil Survey Staff, *Keys to Soil Taxonomy*** — open | The classification keys | Use the vocabulary, and the "not classified" honesty it forces on disturbed ground | *working* |
| **Jenny (1941), *Factors of Soil Formation*** — paid | The state-factor framework | A century old and still the clearest statement of what controls soil. Cheap secondhand | *deep* |
| **Tisdall & Oades (1982), "Organic matter and water-stable aggregates in soils", *Journal of Soil Science*** — paid | The aggregate hierarchy | Why structure is the thing your slake test is a cheap proxy for | *working* |
| **Six et al. (2002–2004), aggregate-size class papers in *SSSAJ*** — paid (**verify titles**) | How to measure aggregation reproducibly | Read before designing any stability comparison, or you will compare methods, not soils | *deep* |
| **FAO, *Guidelines for Soil Description*, 4th ed.** — open | Global field-description standard | The vocabulary for your pit notes, compatible with the US manual | *start* |
| **Paul (ed.), *Soil Microbiology, Ecology and Biochemistry*** — paid | Microbial ecology from a soil-science angle | The bridge between the biology and the chemistry you are measuring | *deep* |
| **Bardgett & van der Putten (2014), "Belowground biodiversity and ecosystem functioning", *Nature*** — mixed | A compact review of what soil biota do | One evening, and you stop confusing "microbiome" with a product | *start* |
| **Fierer (2017), "Embracing the unknown: disentangling the complexities of the soil microbiome", *Nature Reviews Microbiology*** — mixed | The honest state of soil microbiome science | Read this before believing any microbial product claim, including your own | *start* |
| **Bardgett, *Earth Matters* / popular soil-biology writing** — paid | The accessible version | Useful for talking to neighbours and for keeping morale | *start* |

---

## 3. Measurement methods and standards

*The rule of this section: never invent a method. Follow the published one, and report your deviation.*

| Entry | What | Why | Level |
|---|---|---|---|
| **Gee & Bauder (1986), "Particle-size analysis", in *Methods of Soil Analysis Part 1*** — paid | The hydrometer procedure, step by step | The reference behind every texture label your model learns | *working* |
| **Nelson & Sommers (1996), "Total carbon, organic carbon, and organic matter", *Methods of Soil Analysis Part 3*** — paid | Carbon and organic-matter methods, including loss on ignition | Choose your LOI temperature and duration from here, and write it in the frontmatter forever | *working* |
| **Blake & Hartge (1986), "Bulk density", *Methods of Soil Analysis Part 1*** — paid | Core method, coarse-fragment correction | Without it, your stocks are not stocks | *working* |
| **Klute (1986), "Water retention: laboratory methods", *Methods of Soil Analysis Part 1*** — paid | Retention curves | Why a single moisture reading is almost meaningless | *deep* |
| **Lowery & Morrison (2002), "Soil penetrometers and penetrability", *Methods of Soil Analysis Part 4*** — paid | Cone index, and its limits | The chapter that explains why penetrometer numbers are mostly about moisture | *working* |
| **USDA-NRCS, *Kellogg Soil Survey Laboratory Methods Manual*** — open | The lab methods behind KSSL data | Read the method for any number you take from a public library | *working* |
| **Reynolds, Elrick & co., ring-infiltrometer method chapters** — paid (**verify citation**) | Single-ring and mini-disk protocols | Use their equations; a self-invented infiltration index is unusable by anyone else | *working* |
| **Munsell soil colour charts** — paid | The standard colour reference | Expensive; a calibrated card plus CIELAB is the amateur's substitute, and you must say which you used | *start* |
| **CIE colour science: L\*a\*b\*, ΔE, standard illuminants** — open references | The arithmetic of colour difference | What "the same colour" means numerically, which is what makes cross-phone comparison possible | *working* |

---

## 4. Spectroscopy and spectral libraries

| Entry | What | Why | Level |
|---|---|---|---|
| **Viscarra Rossel et al. (2006), "Visible, near infrared, mid infrared or combined diffuse reflectance spectroscopy", *Geoderma*** — paid | Which region tells you what | Answers "should I care about vis-NIR or MIR" with data | *working* |
| **Shepherd & Walsh (2002), "Development of reflectance spectral libraries for characterization of soil properties", *SSSAJ*** — paid | The original library argument | The design logic you are reusing when you send thirty samples away | *working* |
| **Open Soil Spectral Library (OSSL) — soilspectroscopy.org** — open | Thousands of spectra with wet-chemistry labels, plus modelling code | The baseline your own spectral model must beat. Start with their tutorials | *start* |
| **KSSL mid-infrared library (USDA-NRCS)** — open with request | Characterised soils and reference spectra | Calibration-transfer target, and the honest definition of "reference" | *working* |
| **Stevens & Ramirez-Lopez, `prospectr` (R package)** — open | Preprocessing: derivatives, smoothing, standardisation | Do not write your own Savitzky–Golay. Cite the package | *start* |
| **`specio` / `pybaselines` (Python)** — open | Baselines and preprocessing in Python | Same rule, other language | *start* |
| **Wadoux, Malone, Minasny, McBratney and colleagues on soil spectral modelling and uncertainty** — mixed (**verify specific papers**) | PLSR, Cubist, memory-based learning, with uncertainty | The modelling families that actually win on soil spectra, and how to report their error honestly | *deep* |
| **Ben-Dor and colleagues, soil spectroscopy reviews in *Geoderma* / *Advances in Agronomy*** — paid (**verify**) | The physics of soil reflectance | Explains what the instrument sees, so you can catch a band artifact | *deep* |

---

## 5. Soil imaging and image analysis

*This is the thinnest literature of the sections, and the one where an amateur can plausibly contribute. Treat
every claim with suspicion, including flattering ones.*

| Entry | What | Why | Level |
|---|---|---|---|
| **Work on digital soil colour and smartphone colorimetry (search: "digital soil colour" CIELAB, "smartphone soil colour")** — mixed | Colour as a measurable property, with calibration targets | The method family behind your E0/E1 baseline. **verify** the specific papers before citing | *working* |
| **Published soil texture image patch datasets (224×224 RGB)** — open, check licence | Labelled patches for pretraining | Free pretraining corpus; not your ground, and never your test set | *start* |
| **Munsell re-notated to CIELAB conversion references** — open | Converting the field standard to numbers | Lets you compare a 1950s description with your 2027 image | *working* |
| **Photometric stereo and material-capture papers with consumer cameras** — mixed | Cheap geometry from many lights | The rig's design logic: fixed geometry plus diffuse light beats a better camera | *deep* |
| **Aggregate and pore imaging: X-ray CT and stereology literature (search: "soil aggregate micro-CT segmentation")** — mixed | What a laboratory sees that you cannot | Defines the ceiling, and therefore what your triage must refuse to claim | *deep* |
| **General segmentation tools: Cellpose, StarDist, SAM 2** — open | Ready-made segmentation | Use them; do not train a U-Net to find aggregates in 200 images | *working* |
| **Kendall & Gal (2017), "What uncertainties do we need in Bayesian deep learning for computer vision?"** — open | Aleatoric versus epistemic uncertainty | The vocabulary for "the model does not know", which is your product | *deep* |
| **Guo et al. (2017), "On calibration of modern neural networks"** — open | Why confident neural nets are often wrong, and the temperature fix | The one-page reason your refusal threshold is real | *working* |
| **Niculescu-Mizil & Caruana (2005), "Predicting good probabilities with supervised learning"** — open | Calibration before it was fashionable | Platt scaling, plainly explained | *working* |

---

## 6. Soil biology and microbial ecology

*Read this section to know what to ask a laboratory, not to run a sequencing pipeline on a laptop.*

| Entry | What | Why | Level |
|---|---|---|---|
| **NEON soil protocols and data** — open | Standardised sampling, handling and analysis at continental scale | Free protocols written to be followed by people who are not microbiologists | *start* |
| **MGnify (EBI) and NCBI SRA** — open | Public metagenomes and amplicon runs | The reference universe; useful for context, dangerous as a label | *working* |
| **UNITE (ITS) and SILVA (16S/18S) databases** — open | Curated taxonomic references | What any sequence result is compared against | *working* |
| **JGI MycoCosm** — open | Fungal genomes | If the fungal arm ever matters, start here | *deep* |
| **Global Soil Biodiversity Initiative (GSBI) outputs and atlases** — open | Community, reviews and synthesis | Where the field's own disagreements are stated in public | *working* |
| **White-rot and mycoremediation literature (see the book's own note)** — mixed | Fungi as soil engineers | Practical, local, and testable with sawdust and a mound | *working* |
| **Soil Biology & Biochemistry — the journal** — paid | Where the careful work appears | Skim abstracts monthly; read one paper properly a month | *deep* |

---

## 7. Mapping, pedometrics and public data

| Entry | What | Why | Level |
|---|---|---|---|
| **McBratney, Mendonça Santos & Minasny (2003), "On digital soil mapping", *Geoderma*** — paid | The founding review | Defines the vocabulary (prior, covariate, validation) you need to read any soil map | *working* |
| **Hengl et al. (2017), "SoilGrids250m", *PLoS ONE*** — open | Global 250 m property maps, methods and errors | Read the error sections before treating a map value as a measurement | *working* |
| **Chaney et al. (2019), POLARIS 30 m probabilistic soil properties** — open (**verify venue**) | The US high-resolution counterpart | Why "the map says loam" varies at 30 m, and why your grid points matter | *working* |
| **SSURGO / gSSURGO documentation (USDA-NRCS)** — open | Data model, attribute names, survey vintage | Every prior you take from the map has a vintage; record it | *start* |
| **`soilDB` and `aqp` (R packages), ncss-tech** — open | Query SSURGO/NASIS and analyse profiles | The plumbing for the feature store; do not write your own parser | *start* |
| **National Cooperative Soil Survey and your county soil survey report** — open | The local published survey | Read the paper copy for your county; the PDFs are often better annotated than the database | *start* |
| **NASS Cropland Data Layer** — open | Annual crop cover at 30 m | Land-use history, which explains more variation than most covariates | *working* |

---

## 8. Statistics and machine learning for small data

| Entry | What | Why | Level |
|---|---|---|---|
| **James, Witten, Hastie & Tibshirani, *An Introduction to Statistical Learning*** — open PDF | The undergraduate path into modern ML | Free, readable, and enough for everything in phases 1–2 | *start* |
| **Hastie, Tibshirani & Friedman, *The Elements of Statistical Learning*** — open PDF | The reference | Dip in; you do not need to finish it | *deep* |
| **Kuhn & Johnson, *Applied Predictive Modeling*** — paid | Practical workflow, resampling, tuning | The book that turns "I fitted a model" into "I ran an experiment" | *working* |
| **Varma & Simon (2006), "Bias in error estimation when using cross-validation for model selection", *BMC Bioinformatics*** — open | Why your reported accuracy is optimistic | Read once, before you publish any number | *working* |
| **Roberts et al. (2017), *Ecography*** — open | Blocked and nested cross-validation | The rule that splits are by site and grid point, in a citable form | *start* |
| **Platt (2000) / Zadrozny & Elkan (2002) on probability calibration** — open | The original calibration methods | Small data, honest probabilities | *deep* |
| **Tufte, *The Visual Display of Quantitative Information*** — paid | Charts that do not lie | Your dashboard is tables for a reason; this is why the charts you do draw look like that | *working* |
| **Platt (1964), "Strong inference", *Science*** — paid | Multiple competing hypotheses, tested | The habit that keeps a small experiment honest | *start* |

---

## 9. Machine learning infrastructure (the little you need)

| Entry | What | Why | Level |
|---|---|---|---|
| **PyTorch tutorials and docs** — open | The framework | Everything in phases 1–3 runs here | *start* |
| **`timm` (PyTorch Image Models)** — open | Pretrained backbones and training recipes | Three backbones, one weekend, no architecture search | *start* |
| **Hinton, Vinyals & Dean (2015), "Distilling the knowledge in a neural network"** — open | The distillation idea | How a 24 GB model becomes a phone model | *working* |
| **Jacob et al. (2018), "Quantization and training of neural networks for efficient integer-arithmetic-only inference"** — open | int8, properly | What breaks when the arithmetic changes | *working* |
| **Hugging Face model cards and dataset cards** — open | The convention for documenting a model | Your model card should be this boring | *start* |
| **ROCm documentation (AMD) and the ROCm PyTorch wheels** — open | Running PyTorch on the 7900 XTX | The version-matching trap, documented by the people who made it | *working* |
| **CUDA on WSL2 documentation (NVIDIA, Microsoft)** — open | The Windows/3080 path | GPU passthrough, and why data belongs in the Linux filesystem | *working* |
| **Rental provider docs (RunPod, Vast.ai, Lambda)** — open | Instance lifecycle and snapshots | Rent by the hour and terminate on the clock | *start* |

---

## 10. Knowing, claims and the pipeline itself

| Entry | What | Why | Level |
|---|---|---|---|
| **Forte, *Building a Second Brain*** — paid | PARA: projects, areas, resources, archives | The filing scheme the book uses; skip the productivity theology | *start* |
| **Ahrens, *How to Take Smart Notes*** — paid | Zettelkasten, for a working memory | Useful for literature notes; ignore the cult | *working* |
| **mdBook documentation** — open | Building this book | One config file, Markdown, and a static site | *start* |
| **Bonney et al. (2009), "Citizen science: a developing tool for expanding science knowledge and scientific literacy", *BioScience*** — paid | What makes amateur data usable | The design rules that decide whether a researcher will accept your data | *working* |
| **Silvertown (2009), "A new dawn for citizen science", *Trends in Ecology & Evolution*** — paid | The sceptical view | Read it to learn what professionals worry about when you offer data | *working* |
| **ECSA, *Ten Principles of Citizen Science*** — open | A short, practical charter | Data quality, attribution, feedback — the etiquette in one page | *start* |
| **Causal.Engineering manifesto and claim ledger (this project's sibling)** — open | Claims, spans, assumptions, kill conditions | The format your `claims.jsonl` borrows | *start* |
| **Preprint servers: bioRxiv, EcoEvoRxiv, arXiv, Preprints.org; journals: *Geoderma*, *SOIL*, *European Journal of Soil Science*, *Soil Security*** — mixed | Where the new work appears first | Preprints are unreviewed: record the claim, the source, and how strong you think it is, before checking | *working* |

---

## 11. The community, in one page

You will learn more from six conversations than from sixty papers. In descending order of return:

| Where | Who | How to approach |
|---|---|---|
| **County extension office** | Agronomists and educators paid to answer farmers | Walk in with one page: your design, your methods, one question |
| **USDA-NRCS field office / state soil scientist** | The people who made the soil survey you are reading | Ask about map unit boundaries on your parcel; they know the surveyor's notes |
| **State university soil lab** | Paid tests plus a person who will read a tidy design | Pay for the test, then ask one design question in the same email |
| **Professional societies: SSSA, ASA, IUSS, BSSS** | Local branches and meetings | Memberships are cheap; meetings are where methods get argued |
| **Open-science groups: OSSL/soilspectroscopy, NEON, GSBI** | People who want well-documented amateur data | Contribute a dataset with methods and checksums, not a question |
| **Local farmers, gardeners, and the retired soil scientist down the road** | Forty years of unwritten observation | Ask what the ground did in 1988, 1993 and the year the well went dry |

**The standing rule.** One question, one page, methods attached, data offered, "no" accepted gracefully, and
never send a dataset you have not checked yourself. That is the whole of scientific etiquette, and it is what
makes an amateur credible.

---

## 12. What not to read yet

- **Anything selling a soil test you can do with a phone in thirty seconds.** The measurement does not exist.
- **Microbial product white papers.** Read Fierer (2017) first; then decide.
- **Architecture papers before you have a baseline.** Three backbones is an experiment; thirty is a hobby.
- **Kubernetes, MLOps platform guides, and "AI strategy" writing.** You have one machine and one plot. The
  failure mode of the ambitious amateur is a platform with no data.
- **Metagenomics pipelines, before a Phase-2 result creates the need.** Reading them is fine; building them is
  the trap.
- **Carbon-market and sustainability frameworks.** This lab measures ground, not markets.

---

## 13. A two-year reading plan, if you want one

| Season | Read | Do |
|---|---|---|
| **Winter 1** | *Soil Survey Manual* ch. 3; Brady & Weil, first half; Roberts et al. (2017) | Design the grid; write the frontmatter standard |
| **Spring 1** | FAO description guidelines; Gee & Bauder; Nelson & Sommers | First 40 samples; the rig repeatability test |
| **Summer 1** | ISLR (four chapters); `prospectr` vignette; OSSL tutorial | E0/E1 baseline; first dashboard tile |
| **Autumn 1** | Lehmann & Kleber; Fierer; Bonney et al. | The first five tickets; one conversation with an extension agent |
| **Winter 2** | Viscarra Rossel (2016); Shepherd & Walsh; Kuhn & Johnson | Send 30 spectra; write the model card |
| **Spring 2** | Roberts; Guo et al.; Kendall & Gal | Calibration and refusal thresholds |
| **Summer 2** | Hinton 2015; Jacob 2018; `timm` docs | Distil, quantise, run on the phone |
| **Autumn 2** | Your own `notes/` | Five-page year report; delete one stage of the pipeline |

**The test of the shelf:** after two years, can you answer a question about your own ground that no published
map could answer, and cite what you stood on to do it? That is what all of this is for.
