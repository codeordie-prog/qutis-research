# Research repository guide

## Adding a publication

1. Place the PDF or source under `publications/<short-slug>/` or directly in `publications/`.
2. Add a Zenodo DOI badge and BibTeX entry to the root `README.md`.
3. Update `CITATION.cff` if the new work becomes the primary cite target.

## Experiments

Use `research/experiments/<experiment-name>/` with:

- `README.md` — hypothesis, data, procedure, results summary
- Scripts and configs (no secrets)
- Small result tables or plots; link to Zenodo for large artifacts

## Datasets

Do not commit raw patient or proprietary data. In `research/datasets/`, add a `README.md` per dataset describing provenance, license, and where files are stored (Zenodo, S3, local path).

## Notes

`research/notes/` is for drafts and meeting notes. Scrub PHI before committing.