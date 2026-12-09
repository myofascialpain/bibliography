# MyofascialPain.com Curated Bibliographic Index (2002–2026)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25021754.svg)](https://doi.org/10.5281/zenodo.25021754)

Structured, open bibliographic index of **300 peer-reviewed studies** on myofascial pain syndrome (MPS), myofascial trigger points (MTrPs), diagnostic imaging and assessment, pain mechanisms, and multimodal clinical management, curated for the open-access educational platform [MyofascialPain.com](https://myofascialpain.com/en/learn/research/).

- **Curator:** Marcus Yu Bin Pai, MD, PhD — Physical Medicine & Rehabilitation and Pain Medicine, Hospital das Clínicas da Faculdade de Medicina da Universidade de São Paulo (HCFMUSP), São Paulo, Brazil ([ORCID 0000-0001-8821-7711](https://orcid.org/0000-0001-8821-7711) · [Wikidata Q142409564](https://www.wikidata.org/wiki/Q142409564))
- **DOI (Zenodo):** [10.5281/zenodo.25021754](https://doi.org/10.5281/zenodo.25021754) *(concept DOI: [10.5281/zenodo.25021753](https://doi.org/10.5281/zenodo.25021753))*
- **Version:** `2026.12` (released `2026-12-09`)
- **Coverage:** `300` unique peer-reviewed publications (`2002–2026`), `299` with verified DOIs (`99.7%`), `168` linked to canonical anatomical muscle identifiers
- **Formats:** CSV (`data/myofascial_pain_bibliography.csv`), JSON (`data/myofascial_pain_bibliography.json`), BibTeX (`data/myofascial_pain_bibliography.bib`)
- **License:** [CC BY 4.0](LICENSE) for the curation, clinical taxonomy, and anatomical mappings; underlying factual bibliographic metadata is unrestricted.

---

## Scope and Curation Criteria

This dataset contains **factual bibliographic metadata only** (titles, authors, publication years, journals, DOIs, study-design classifications, clinical categories, topic tags, anatomical muscle links, and canonical links to the corresponding structured clinical appraisals on MyofascialPain.com). Publisher abstracts and copyrighted full text are intentionally excluded.

- **Included:** Peer-reviewed clinical trials, systematic reviews, meta-analyses, observational studies, diagnostic/laboratory studies, narrative reviews, and expert consensus statements relevant to myofascial pain syndrome and trigger points.
- **Deduplication:** Canonical entries are deduplicated by DOI; internal platform summaries and editorial overviews are excluded from the 300-record count.
- **Clinical framing:** Passive interventions (dry needling, trigger point injection, manual therapy, acupuncture, biophysical modalities) and active interventions (therapeutic exercise, load management) are indexed across their respective categories to support balanced multimodal evidence appraisal.
- **Independence:** Curated independently without pharmaceutical, medical-device, or commercial sponsorship.

---

## Dataset Composition

### By Study Design (`n = 300`)

| Study Type | Count |
| --- | ---: |
| Systematic Review | 70 |
| Narrative Review | 66 |
| Meta-analysis | 60 |
| Randomized Controlled Trial | 53 |
| Cross-Sectional Study | 25 |
| Cohort Study | 7 |
| Laboratory Study | 7 |
| Pilot Study | 5 |
| Case-Control Study | 4 |
| Expert Consensus | 3 |

### By Clinical Category (`n = 300`)

| Clinical Category | Count |
| --- | ---: |
| Systematic Reviews & Meta-analyses | 39 |
| Treatment: Exercise & Movement | 37 |
| Treatment: Dry Needling | 31 |
| Diagnosis & Assessment | 28 |
| Pain Science & Central Sensitization | 25 |
| Treatment: Physical Modalities | 25 |
| Treatment: Trigger Point Injection | 22 |
| Etiology & Mechanisms | 21 |
| Clinical Guidelines & Best Practices | 16 |
| Treatment: Pharmacological | 12 |
| Comorbidities & Related Conditions | 12 |
| Treatment: TENS & Electrical Stimulation | 12 |
| Treatment: Acupuncture | 7 |
| Treatment: Manual Therapy | 7 |
| Clinical Trials | 6 |

---

## Schema Dictionary (`data/myofascial_pain_bibliography.csv` & `.json`)

| Field | Type | Description |
| --- | --- | --- |
| `id` | string | Stable dataset record identifier (`MFP-001`–`MFP-300`), ordered newest year first then alphabetically by title |
| `title` | string | Published article title |
| `authors` | string / array | Author names (`Last, First`; semicolon-delimited in CSV, array in JSON) |
| `year` | integer | Publication year (`2002`–`2026`) |
| `journal` | string | Journal name |
| `doi` | string | Digital Object Identifier (`10.xxxx/...`); empty for 1 legacy 2016 *JCCA* record without an assigned DOI |
| `doi_url` | string | Canonical `https://doi.org/...` resolver URL when `doi` is present |
| `study_type` | string | Study design classification (10 standardized categories) |
| `clinical_category` | string | Primary clinical domain (15 standardized categories) |
| `tags` | string / array | Clinical and methodological keywords (semicolon-delimited in CSV, array in JSON) |
| `linked_muscles` | string / array | Canonical anatomical muscle slugs referenced in the study (`168` records mapped) |
| `date_curated` | string | ISO date (`YYYY-MM-DD`) when the record entered the MyofascialPain.com index |
| `myofascialpain_url` | string | Canonical URL to the structured clinical appraisal page on MyofascialPain.com |

---

## Quick Usage

### Reference Managers (Zotero, Mendeley, EndNote)
Import `data/myofascial_pain_bibliography.bib` directly (`File -> Import`).

### Python
```python
import pandas as pd

df = pd.read_csv("data/myofascial_pain_bibliography.csv")
rcts = df[df["study_type"] == "Randomized Controlled Trial"]
print(len(rcts), "RCTs from", rcts["year"].min(), "to", rcts["year"].max())
```

### R
```r
bib <- read.csv("data/myofascial_pain_bibliography.csv", stringsAsFactors = FALSE)
table(bib$study_type)
```

---

## How to Cite

See [`CITATION.cff`](CITATION.cff).

> Pai, M. Y. B. (2026). *MyofascialPain.com Curated Bibliographic Index of Myofascial Pain Syndrome and Trigger Point Research (Version 2026.12)* [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.25021754
