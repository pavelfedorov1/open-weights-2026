# Open-weight model releases, 2026

A dated snapshot of open-weight model releases in 2026: who released them, in which country, under which licence.

- **Snapshot date:** 2026-12-16
- **Files:** `data/open_weights_2026.csv` and `.json` (171 releases of models with public weights on Hugging Face)
- **Licence of this dataset:** CC BY 4.0. Please link to https://aialternative.dev when you use it.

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

Licence: [CC BY 4.0](LICENSE).
