# Hockett × Craft barley RIL population: genotypic and phenotypic data for wheat stem sawfly QTL mapping

**Contents:** [Description](#description) · [Files](#files) · [Genotype file](#genotype-file) · [Phenotype file](#phenotype-file) · [Missing values](#missing-values) · [Contact](#contact)

## Description

This dataset contains the genotypic and phenotypic data used for QTL mapping of wheat stem sawfly (WSS, *Cephus cinctus* Norton) infestation, larval mortality, morphological and phenological traits in a barley recombinant inbred line (RIL) population, as reported in:

> Mahat, J., G. Lutgen, E.J. Friesenhahn, M.L. Hofland, C. Hinson, J. Jensen, D.K. Weaver, J.P. Cook, and J.D. Sherman. Genetic dissection of wheat stem sawfly, *Cephus cinctus* Norton, larval mortality in barley. Manuscript in preparation for submission to *Plant Breeding*.

*This citation will be updated with the journal, year and DOI when the paper is published.*

- **Population:** 90 F6 RILs from a cross between two Montana State University two-row spring barley cultivars, advanced from F2 to F6 by single-seed descent.
- **Line IDs:** `HC_01` to `HC_90`, the same in both files. The parents are not included.

| Parent | Pedigree | Accession | WSS response |
|:--|:--|:--|:--|
| Hockett | Bearpaw/ND7593 | PI 657121 | More susceptible |
| Craft | Betzes/Domen/Baronesse | PI 646158 | More resistant |

## Files

| File | Contents |
|:--|:--|
| `HXC_RIL_Genotypes.xlsx` | 1,551 SNP markers (rows) × 90 RILs (columns) |
| `HXC_RIL_Phenotypes.xlsx` | 90 RILs (rows) × 17 traits (columns) |
| `README.md` | This file: description and data dictionary |

## Genotype file

**File:** `HXC_RIL_Genotypes.xlsx`

Genotyped with the barley 50K SNP chip; the 1,551 markers are those left after filtering and used for linkage mapping and QTL analysis (see the paper for filtering steps).

| Column | Meaning |
|:--|:--|
| `SNP_ID` | SNP name (BOPA1, BOPA2, SCRI_RS, JHI-Hv50k-2016 or BK series) |
| `chromosome` | Barley chromosome (`1H`…`7H`; `NA` = not anchored to a chromosome in Morex V3, 6 markers) |
| `position (bp)` | Physical position (bp) on the barley reference genome Morex V3 (Mascher et al., 2021); `NA` for the 6 unanchored markers |
| `Linkage_group` | Linkage group in the genetic map (`1H`, `2Ha`, `2Hb`, `3H`, `4H`, `5H`, `6Ha`, `6Hb`, `7Ha`, `7Hb`), as in Table 2 of the paper |
| `Position(cM)` | Genetic position in centiMorgans (Kosambi) within the linkage group, from QTL IciMapping v4.2 |
| `HC_01` … `HC_90` | Genotype call for each RIL |

**Genotype codes** (QTL IciMapping convention):

| Code | Meaning |
|:-:|:--|
| `A` | Craft allele |
| `B` | Hockett allele |
| `X` | Heterozygous call or missing data |

Rows are in linkage-map order. The 6 unanchored markers were placed on linkage groups by genetic linkage.

## Phenotype file

**File:** `HXC_RIL_Phenotypes.xlsx`

Each value is the estimate for one RIL that was used as input for QTL analysis: back-transformed BLUEs (%) for infestation and mortality and estimated marginal means for the other traits. Values very close to 0 or 100 come from back-transforming from the logit scale. See the paper for field designs, scoring and models.

**Trial locations (all in Montana):**

- **2024 values:** Carter
- **2025 values:** Carter, Gordon and Midway
- **Height, heading, maturity and stem hollowness:** Bozeman, 2025

| Column | Description | Unit |
|:--|:--|:--|
| `ID` | RIL identifier | – |
| `Mortality_2025MidwayGordon` | Larval mortality, 2025, joint analysis of Midway and Gordon | % |
| `Mortality_2025Gordon` | Larval mortality, 2025, Gordon | % |
| `Mortality_2025Midway` | Larval mortality, 2025, Midway | % |
| `Mortality_2025Carter` | Larval mortality, 2025, Carter | % |
| `Mortality_2025Combined` | Larval mortality, 2025, all three sites pooled | % |
| `Infestation_2025Carter` | Infestation, 2025, Carter | % |
| `Infestation_2025Gordon` | Infestation, 2025, Gordon | % |
| `Infestation_2025Midway` | Infestation, 2025, Midway | % |
| `Infestation_2025MidwayGordon` | Infestation, 2025, joint analysis of Midway and Gordon | % |
| `Infestation_2025Combined` | Infestation, 2025, all three sites pooled | % |
| `Height_at3nodeStage` | Plant height at Zadoks stage 33, soil surface to top of plant, mean of two plants per plot | cm |
| `Heading_date` | Days after sowing until 50% of heads had awns emerged from the boot (Zadoks 59) | days |
| `Stem_hollowness` | Pith width score at Zadoks 33: each of the three basal internodes scored 1 (narrowest pith) to 5 (widest pith) and summed (range 3–15); mean of two stems per plot | score |
| `Height_atMaturity` | Plant height at Zadoks stage 92, soil surface to top of plant excluding awns, mean of two plants per plot | cm |
| `Maturity_date` | Days after sowing until 50% of heads had no green on the glumes (Zadoks 89–92) | days |
| `Infestation_2024` | Infestation, 2024, Carter | % |
| `Mortality_2024` | Larval mortality, 2024, Carter | % |

## Missing values

> [!NOTE]
> Missing values in the phenotype file are coded `NA`. Five lines (`HC_06`, `HC_38`, `HC_74`, `HC_76`, `HC_77`) are `NA` for `Mortality_2024`; they had essentially no infested stems at Carter in 2024, so mortality could not be estimated. Lines with missing values were excluded from QTL analysis of that trait.

## Contact

Jamie D. Sherman (corresponding author)<br>
Department of Plant Sciences and Plant Pathology, Montana State University, Bozeman, MT, USA<br>
<jsherman@montana.edu>
