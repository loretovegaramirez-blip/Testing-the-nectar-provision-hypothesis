
# Floral nectar vs. honeydew in *Diaeretiella rapae*: data and code

Data and R/Quarto code for the manuscript:

> Vega-Ramírez, L., Ávila-Delgadillo, L., Moreno, A., Muñoz-Quilodrán, E. & Lavandero, B. (in prep.).
> Testing the nectar provision hypothesis: floral nectar and honeydew differ in their effects on
> realized fecundity and sex allocation of *Diaeretiella rapae*, with field evidence of sugar limitation.
> 

Laboratorio de Control Biológico, Facultad de Ciencias Agrarias, Universidad de Talca, Chile.

## Overview

The study tests how the carbohydrate source (floral/extrafloral nectar vs. Acyrthosiphon pisum
honeydew) affects the potential fecundity (egg load) and realized fecundity (parasitism and
proportion of daughters) of the aphid parasitoid *Diaeretiella rapae*. An exploratory field study on
brassica farms in central Chile (2023 season) is used to infer the feeding state of field-caught
females and relate it to flower strips, semi-natural habitat (%SNH) and parasitism.

The full analysis is in a single Quarto document, organized in three parts:

| Part | Content |
|---|---|
| I – Nutritional state| Anthrone/vanillin calibration curves; laboratory standards (females fed water, honey, nectar or honeydew and starved 1–48 h); sugar detection window; Random Forest classifier (Luquet et al. 2020) applied to field-caught females |
| II – Laboratory| Potential fecundity (eggs ~ food group + body weight); realized fecundity (parasitism rate and proportion of daughters ~ food group); joint model comparing both |
| III – Field and landscape | %SNH in a 1 km buffer and land-cover PCA; feeding state of field females; field parasitism, hyperparasitism and aphid abundance ~ flower strip × period × %SNH; composition of emerged parasitoids; sensitivity analyses |

Farms are identified only by an anonymous **field code** (Field 1–16).

## Repository structure

```
.
├── README.md
├── D_rapae_food_fecundity_field_v4.qmd   # full analysis (Quarto)
├── D_rapae_food_fecundity_field_v4.html  # rendered report with all results and figures
└── datos/                                # input data (see below)
```

Rendering the document also creates (not needed as input):

- `supplementary_v4/` – manuscript figures (Fig. 1–4, S1–S6; PNG 600 dpi and PDF) and tables
  (Table 1, S1–S3; CSV and `Tables_manuscript.xlsx`).
- Intermediate files: `lab.data.xlsx`, `lab.data2.xlsx`, `lab.data.predictions.xlsx`,
  `field.data.xlsx`, `field.data.predictions.xlsx`, `landscape_by_farm.csv`.

## Data files (`datos/`)

Variable names are in Spanish, as recorded. Decimal separator is `,` in the `;`-separated CSV files.
Missing values are empty cells or `NA`.

### Part I – Nutritional state

**`curvas.xlsx`** – calibration curves. Sheets `saca` (sucrose, anthrone 630 nm), `fru` (fructose,
anthrone 630 nm) and `treo` (triolein, vanillin 490 nm).

| Column | Description |
|---|---|
| `Id` | Standard identifier |
| `concentración` | Standard concentration (µg) |
| `Abs630` / `Abs490` | Raw absorbance |
| `Abs630PVA0` / `Abs490PVA0` | Absorbance corrected for empty plate and blank (used in the analysis) |
| `fecha` | Date of the assay |

**`mediciones.xlsx`** – laboratory standards (females of known diet and starvation time).

| Column | Description |
|---|---|
| `n` | Individual ID |
| `sexo` | Sex (`h` = female, `m` = male) |
| `tratamiento` | Diet: `a` = water, `m` = honey, `n` = extrafloral nectar, `p` = *A. pisum* honeydew |
| `tiempo` | Hours of starvation after 1 h of feeding (1, 12, 24, 48) |
| `fecha` | Date of rearing / date of the analysis plate |
| `a0`, `v0`, `630f`, `630g`, `630s`, `490` | Raw absorbances (blanks and readings) |
| `abs_fru`, `abs_azu`, `abs_glu`, `abs_lip` | Corrected absorbance: fructose, total sugars, glycogen, lipids |
| `peso` | Body weight (mg) |

**`lab.data2.csv`** – balanced calibration subset (5 females per diet and time) used for the
detection window. Same columns as `mediciones.xlsx` (`peso_mg` = body weight, mg) plus
concentrations computed in an earlier version and the feeding class (`FeedingClass`).

**`muestras_nuevo.xlsx`** – field-caught parasitoids processed with the same assays.

| Column | Description |
|---|---|
| `n°` | Sample ID |
| `cultivo` | Crop (`brocoli`, `coliflor`, `repollo`, `lechuga`, `zapallo`) |
| `localidad` | Locality |
| `tratamiento` | Flower strip as recorded (`conflores` / `sinflores`) |
| `especie` | Parasitoid species (`drapae` = *D. rapae*, `aplatensis`, …) |
| `fecha` / `site` | Sampling period (`f1` = November, `f2` = December 2023) |
| `sexo` | Sex (`f` = female, `m` = male) |
| `peso` | Body weight (mg) |
| `abs_fru`, `abs_azu`, `abs_glu`, `abs_lip` | Corrected absorbances (as above) |
| `conc_*` | Concentrations from an earlier version (recomputed in the analysis) |

### Part II – Laboratory fecundity

**`conteo_huevos_lab.csv`** – potential fecundity (`;`-separated).

| Column | Description |
|---|---|
| `n` | Female ID |
| `tratamiento` | Diet: `agua (a)`, `miel (m)`, `nectar (n)`, `pisum (p)` |
| `peso_mg` | Body weight (mg) |
| `n_huevos` | Number of mature eggs in the ovaries |

**`recursos_florales_en_lab.csv`** – realized fecundity (`;`-separated). One row per cage with
30 aphids exposed to one female for 24 h.

| Column | Description |
|---|---|
| `replica` | Replicate number |
| `fecha parasitación` | Date of exposure (DD-MM-YY); used as block |
| `fecha cuando se saco el parasitoide` | Date the female was removed |
| `n° de días…` | Days of exposure (only 1-day cages are analysed) |
| `parasitoide vivo o muerto luego parasitar` | Female status after exposure (`vivo` = alive, `debil` = weak, `muerto` = dead) |
| `tratamiento` | Diet: `agua` = water, `alforfon` = buckwheat, `haba` = faba bean, `pisum` = *A. pisum* honeydew |
| `codigo` | Cage code |
| `ovipuso o no` | Whether the female oviposited (`si` / `no`) |
| `hembra`, `macho` | Emerged daughters and sons |
| `momias totales` | Mummies formed |
| `parasitoides emergidos total` | Total emerged adults |
| `N° de áfidos` | Aphids offered (30) |
| `sobrevivencia de la progenie`, `proporción de parasitismo` | Proportions computed in the spreadsheet (recomputed in the analysis) |
| `obs` | Observations (e.g. fungus-killed mummies, only two open flowers) |

### Part III – Field and landscape (2023 season)

**`Datos_agricultores_muestreo_hortalizas_2023.xlsx`** – one row per farm: field code
(`codigo_campo`), locality, crop, plants per linear metre, flower strip sown (`Siembra flores`,
`si`/`no`), sowing date and insecticide use.

**`parasitismonovdic.br.xlsx`** – field parasitism, one row per plant and aphid species.

| Column | Description |
|---|---|
| `localidad`, `agricultor` | Locality and farm code |
| `tratamiento` | Flower strip (`si` / `no`) |
| `cultivo` | Crop |
| `tiempo`, `fecha` | Sampling period (`f1`, `f2`) and date |
| `nplanta` | Plant number |
| `sppaphi` | Aphid species (`bbrassicae` = *Brevicoryne brassicae*, `mpersicae` = *Myzus persicae*) |
| `afidos` | Live aphids collected |
| `momiascampo` | Mummies collected in the field |
| `momiaslab` | Collected aphids that mummified in the laboratory |
| `momiastot` | Total mummies |
| `denominador` | `afidos + momiascampo` |
| `parasitoidesemergi`, `hiper` | Emerged primary parasitoids and hyperparasitoids |

Field parasitism = (field + laboratory mummies) / (aphids + field mummies).

**`parasitoides_emergidos_2023.csv`** – species of the parasitoids emerged from field mummies
(`;`-separated): farm code (`campo`), crop, period (`fecha`), flower strip, aphid species, and
number of individuals of *D. rapae* (`drapae`), *Praon volucre* (`pvolucre`), *Aphidius platensis*
(`aplatensis`), *A. matricariae*, *A. ervi*, *P. gallicum*, unidentified (`ni`) and
hyperparasitoids (`hiperparasitoide`).

**`cobertura_paisaje_completa.csv`** – land cover (% of a 1 km buffer around each farm) at three
levels of the Chilean land-use classification: `uso_ipcc19__*` (aggregated), `sub_ipcc19__*`
(sub-use) and `des_uso19__*` (detailed cover, used in the analysis); `area_total_ha` = buffer area
(ha); `tiene_alimentacion` = flower strip.

**`jerarquia_categorias_uso_suelo.csv`** – correspondence between the three land-cover levels
(`USO_IPCC19` → `SUB_IPCC19` → `DES_USO_19`) with notes.

## How to reproduce the analysis

1. Download or clone this repository (keep the `datos/` folder next to the `.qmd`).
2. Install [R](https://cran.r-project.org/) (≥ 4.5.0), [Quarto](https://quarto.org/) and,
   optionally, RStudio.
3. Install the R packages:
   ```r
   install.packages(c("dplyr", "tidyr", "ggplot2", "ggrepel", "readxl", "lme4", "glmmTMB",
                      "emmeans", "car", "MASS", "sandwich", "lmtest", "randomForest", "vegan",
                      "psych", "nnet", "knitr", "stringi", "writexl",
                      "DHARMa", "brglm2"))   # last two optional: residual checks and Firth regression
   ```
4. Render the document:
   ```bash
   quarto render D_rapae_food_fecundity_field_v4.qmd
   ```
   or open it in RStudio and click **Render**.

Analysis options (diet grouping, training set, %SNH definition, excluded farms, bootstrap
replicates, seed) are set in the `parameters` chunk at the top of the document. The default values
reproduce the manuscript. Random processes use a fixed seed (`seed = 2024`). With
`n_boot = 2000` and `n_seeds = 100`, rendering takes several minutes. Use `n_boot = 500` for quick
tests.

The exact package versions used are listed at the end of the rendered report (`sessionInfo()`).



- Code: [MIT License](https://opensource.org/licenses/MIT)
- Data: [Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)

## Contact

Loreto Vega-Ramírez – lvega21@alumnos.utalca.cl
Blas Lavandero – blavandero@utalca.cl
