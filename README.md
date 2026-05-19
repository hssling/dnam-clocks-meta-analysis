# DNAm clocks meta-analysis (Path-C)

[![License: MIT](https://img.shields.io/badge/Code-MIT-yellow.svg)](LICENSE)
[![License: CC BY 4.0](https://img.shields.io/badge/Data%20%26%20Manuscript-CC--BY--4.0-blue.svg)](LICENSE-DATA)

**Human interventions and DNA-methylation ageing clocks: a Path-C systematic review and meta-analysis under strict honesty constraints.**

**Authors.** Dr Siddalingaiah H S (corresponding; ORCID: 0000-0000-0000-0000) and Dr Chandrakala D (ORCID: 0000-0000-0000-0000).
**Target journal.** Indian Journal of Medical Research (IJMR).
**Data freeze.** 2026-05-18.
**Version.** v1.0-submission.

## Abstract (short)

DNA-methylation (DNAm) ageing clocks — Horvath, Hannum, PhenoAge, GrimAge/GrimAge2, DunedinPACE, PC-clocks and DNAmTL — are increasingly used as surrogate biomarkers in trials of lifestyle, nutritional and pharmacological interventions. We systematically identified human intervention studies reporting DNAm-clock outcomes and quantitatively synthesised those reporting adjusted between-group effects, under strict pre-registered honesty gates. Pooling was possible only for DunedinPACE.

## Key real result

**DunedinPACE pooled (k=3, random-effects DerSimonian–Laird):**

- μ_DL = -0.009 (95% CI [-0.112, 0.094])
- 95% prediction interval [-1.18, 1.16]
- I² = 79%, τ² = 0.0057, Q p = 0.009
- HKSJ μ = -0.009 (95% CI [-0.384, 0.366])
- Bayes (half-normal(0, 0.5) τ) posterior median μ = 0.019 (95% credible interval [-0.343, 0.490])
- **GRADE certainty: Very Low** (four downgrades: RoB pending, inconsistency, indirectness, imprecision; pub-bias not assessed because k<10)
- Python vs R cross-check agreement to 4+ decimals on DL and HKSJ

All other named clocks (GrimAge k=2, GrimAge2 k=1, PhenoAge k=1, PCClock k=1, Horvath/Hannum/DNAmTL k=0) failed the k≥3 pooling gate and are reported narratively. Subgroup, meta-regression, NMA and publication-bias diagnostics were correctly gate-failed (k<10).

The central message is a methodological-transparency one: current trial reporting does not yet support a confident pooled estimate of intervention effects on DNAm clocks. We propose a minimal trial-reporting checklist (supplementary S10).

## Repository layout

```
config/                  meta_config.yaml — paths, freeze date, gates
src/                     Phase 01–24 Python pipeline
r_scripts/               R cross-check (meta::metagen + bayesmeta::bayesmeta)
manuscript/              manuscript_main.md (source) + templates
docs/                    protocol_v1.md, decision_log.md, amendment_log.md, prisma_2020_checklist.md
results/                 tables/ + figures/
tests/                   pytest suite
data/processed/          canonical CSVs (extraction, eligibility, RoB worksheet, pooled outputs)
data/raw/fulltext/       OA full texts (EPMC JATS XML + HTML/PDF rescue) — open-access, citable
submission_assets/       IJMR_DNAm_clocks_path_c_2026-05-18/ — full submission bundle (manuscript docx, supplementary, PRISMA, cover letter, peer reviews, validity audit)
Makefile, requirements_meta_dnam.txt
```

## Reproducing the analysis

```bash
pip install -r requirements_meta_dnam.txt
make all
```

The pipeline is deterministic (seed 42 throughout) and reads cached search snapshots from `data/raw/`. Outputs are written to `data/processed/`, `results/tables/`, `results/figures/`, and `submission_assets/`.

For the R cross-check:

```bash
Rscript r_scripts/meta_pool.R
```

## Submission bundle

The complete IJMR submission bundle is at `submission_assets/IJMR_DNAm_clocks_path_c_2026-05-18/` and includes:

- `IJMR_DNAm_clocks_manuscript_2026-05-18.docx` — main manuscript
- `IJMR_DNAm_clocks_title_page_2026-05-18.docx`
- `IJMR_DNAm_clocks_cover_letter_2026-05-18.docx`
- `IJMR_DNAm_clocks_declarations_2026-05-18.docx`
- `IJMR_DNAm_clocks_PRISMA_2020_2026-05-18.docx`
- `IJMR_DNAm_clocks_supplementary_2026-05-18.docx` (S1–S10)
- `submission_checklist_2026-05-18.docx`
- `internal_peer_review_1_methodologist_2026-05-18.docx`
- `internal_peer_review_2_clinician_2026-05-18.docx`
- `content_structure_validity_audit_2026-05-18.docx`
- `figures/` (four 300-dpi PNGs + SVGs)
- `tables/` (CSVs + DOCX renderings)

## Citation

If you use this pipeline, data, or manuscript, please cite as:

> Siddalingaiah HS, Chandrakala D. Human interventions and DNA-methylation ageing clocks: a Path-C systematic review and meta-analysis under strict honesty constraints. 2026. Version v1.0-submission. https://github.com/hssling/dnam-clocks-meta-analysis

A `CITATION.cff` file is provided for reference managers (Zotero, GitHub citation widget). A Zenodo DOI will be minted at first GitHub release and inserted into this README and the manuscript Data Availability statement.

## Licensing

- **Code** (everything under `src/`, `r_scripts/`, `tests/`, `Makefile`, `config/`): MIT — see [`LICENSE`](LICENSE).
- **Data, manuscript, supplementary, peer reviews, and validity audit**: Creative Commons Attribution 4.0 (CC BY 4.0) — see [`LICENSE-DATA`](LICENSE-DATA).

## Honesty commitments

- No synthetic effect-size data anywhere in the pipeline. Every extracted effect carries a verbatim `evidence_snippet` and provenance tag.
- Every gate-failure is reported with an explicit reason; nothing is omitted to make the synthesis look complete.
- RoB 2 dual coding is pending at freeze; this is disclosed in Methods, Limitations, and the GRADE downgrade rationale. Final dual-coded RoB 2 will be posted in this repository before IJMR peer-review response.

## Contact

Corresponding author: Dr Siddalingaiah H S — hssling@gmail.com
