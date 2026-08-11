<h1 align="center">Yeji Lee</h1>

<p align="center">
  Computational Biology &nbsp;·&nbsp; Microbiome &nbsp;·&nbsp; Biomedical Data Science
</p>

<p align="center">
  M.S. in Computational Medicine, Ewha Womans University<br>
  B.S. in Microbiology
</p>

---

## About

I work at the interface of clinical microbiology and computational analysis.
My background began in the wet lab — bacterial culture, infection models, and
cell-based assays — and now centres on sequencing-based analysis of host–microbe
interactions in human disease.

I am interested in moving past taxonomic association: identifying which microbial
*functions* and *metabolic interactions* are preserved or disrupted in disease,
and translating those signals into testable hypotheses and candidate targets.

---

## Research Interests

**Microbiome & Metagenomics** — clinical 16S rRNA and shotgun metagenomics, gut–urinary axis,
functional profiling, confounder-adjusted differential abundance

**Transcriptomics** — bulk RNA-seq, cross-cohort differential expression, pathway-level interpretation

**Biomedical Machine Learning** — biomarker panel selection, external validation, model interpretability

---

## Selected Work

### Pediatric Urinary Tract Infection Microbiome
*Master's thesis · hospital-based paediatric cohort · manuscript in preparation*

Characterised gut and urinary microbiome alterations in paediatric UTI, with explicit
adjustment for clinical confounders (age, weaning status) and separate treatment of
pre- and post-antibiotic sample types.

| | |
|---|---|
| **Data** | 16S rRNA V3–V4 (stool, urine); shotgun metagenomes (functional profiling, in progress) |
| **Pipeline** | DADA2 / QIIME2 → phyloseq → differential abundance |
| **Methods** | PERMANOVA, Bray–Curtis PCoA, ANCOM-BC2, MaAsLin2, CLR-based co-occurrence analysis |
| **Focus** | Recurrence- and severity-associated taxa; gut–bladder axis candidates |

---

### Blood Transcriptomic Markers Linking Cardiovascular Disease and Stroke
*National student-led R&D project (KIRD, 2026) · Project Lead*

Study design and analysis lead for a project selecting peripheral-blood biomarkers that
predict ischaemic stroke in patients with coronary artery disease, followed by functional
validation in an endothelial cell model.

| | |
|---|---|
| **Data** | Public GEO peripheral-blood expression cohorts |
| **Methods** | Differential expression, Random Forest / LASSO panel selection, external-cohort ROC validation |
| **Validation** | Endothelial cell RNA-seq, GO / KEGG enrichment, qPCR confirmation |
| **Role** | Study design, analysis, project management |

---

### Keystroke-Dynamics Screening for Parkinson's Disease
*Team project · digital biomarker prototype*

Proof-of-concept screening model built on typing behaviour rather than clinical assessment,
with a lightweight web prototype for demonstration.

| | |
|---|---|
| **Data** | MIT-CS1PD keystroke dataset |
| **Methods** | Feature engineering, regularised classification, leave-one-out cross-validation |
| **Result** | AUC 0.860 (LOOCV) |
| **Prototype** | Streamlit application |

---

## Technical Skills

| Area | |
|---|---|
| **Languages** | R, Python, Bash |
| **Microbiome** | QIIME2, DADA2, phyloseq, ANCOM-BC2, MaAsLin2, EMU (Nanopore full-length 16S) |
| **Transcriptomics** | GEO data curation, differential expression analysis, GO / KEGG enrichment |
| **Machine Learning** | scikit-learn, cross-validation, SHAP-based interpretation |
| **Experimental** | Bacterial culture, biofilm and adhesion assays, murine infection model, ELISA, Western blot |
| **Environment** | Linux, Git, Conda, Streamlit |

---

## Currently Working On

- Shotgun metagenomic functional analysis for journal submission
- Integration of multi-year 16S cohorts into a unified ASV table
- Computer-aided drug design applied to microbiome-derived targets

---

## Contact

**Email** · your-email@example.com &nbsp;|&nbsp; **LinkedIn** · your-linkedin-url &nbsp;|&nbsp; **CV** · available on request
