# Open-weight model releases, 2026

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25331307.svg)](https://doi.org/10.5281/zenodo.25331307)

A dated snapshot of open-weight model releases in 2026: who released them, in which country, under which licence.

- **Snapshot date:** 2026-12-16
- **Files:** `data/open_weights_2026.csv` and `.json` (171 releases of models with public weights on Hugging Face)
- **Licence of this dataset:** CC BY 4.0. Please link to https://aialternative.dev when you use it.

## At a glance

### Maker country
```mermaid
pie showData title Releases by maker country (snapshot 2026-12-16)
    "China" : 59
    "Not sourced" : 57
    "United States" : 46
    "Canada" : 5
    "France" : 4
```

### Licence
```mermaid
pie showData title Releases by licence
    "apache-2.0" : 79
    "mit" : 42
    "other (custom licence)" : 34
    "Creative Commons" : 9
    "openmdw-1.1" : 4
    "none stated" : 3
```

### Model kind
```mermaid
pie showData title Releases by kind
    "llm" : 113
    "asr" : 36
    "video" : 11
    "embedding" : 11
```

### Releases per month
```mermaid
xychart-beta
    title "Open-weight releases per month, 2026"
    x-axis [01, 02, 03, 04, 05, 06, 07, 08, 09, 10, 11, 12]
    y-axis "Releases" 0 --> 31
    bar [7, 8, 13, 14, 7, 12, 12, 24, 14, 20, 26, 14]
```

## Columns

| column | meaning |
|---|---|
| `model`, `maker` | model name and the organisation that released it |
| `country`, `country_source` | country of the maker's headquarters, with a Wikidata link. **Blank when we could not source it**; we do not guess. |
| `kind` | llm, embedding, asr, video, ... |
| `released` | public release date |
| `licence` | the licence tag on the Hugging Face repo. `other` means a custom licence: read the repo's licence file. |
| `parameters_in_files_b` | total parameters found in the repo's weight files, in billions. This can differ from the size in a model's name (for example when a vision component is included). Blank when the files do not report it. |
| `hf_repo`, `hf_url` | the Hugging Face repository |
| `hf_downloads_30d`, `hf_likes` | Hugging Face's public counters on the snapshot date |
| `aialternative_url` | our page for the model, with benchmarks, prices and alternatives |

## Notes

- Country is known for 114 of the 171 rows; read any country share as "of releases with a known maker country".
- Download and like counts change daily; they describe the snapshot date only.
- "Open weights" means the weights can be downloaded. It does not mean open source: check each licence.

Built by [AI Alternative](https://aialternative.dev), a directory of open and closed AI models with sourced benchmarks and prices.

Related: [qmetrics.net](https://qmetrics.net) lists open-source alternatives to paid software (apps and services, not models), and
publishes the companion datasets [open-source-stacks](https://github.com/pavelfedorov1/open-source-stacks) and
[open-source-ai-agent-files](https://github.com/pavelfedorov1/open-source-ai-agent-files).

Licence: [CC BY 4.0](LICENSE).
