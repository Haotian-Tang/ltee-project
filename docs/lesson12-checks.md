# Lesson 12: release and final checks

Checked on 2026-12-07, following [lesson 12](https://khanlab.bio/cbio7501-f26/pages/12-putting-it-together.html).

## Released version

- GitHub: [v1.0.1](https://github.com/Haotian-Tang/ltee-project/releases/tag/v1.0.1), commit `3dea2457c8261b12a747606d04cd741f387609db`.
- Zenodo: [10.5281/zenodo.24535153](https://doi.org/10.5281/zenodo.24535153), published 2026-11-25.
- The DOI badge, citation version, date and DOI now identify that archive.
- The downloaded source ZIP's MD5 is `ffb39256c25a199f6351c4736ffe2686`, matching Zenodo. All 62 archived files exactly match the Git tag.
- The analysis code, configuration, metadata and lock on this branch match v1.0.1. Later documentation updates preserve the existing tag and archive.

## Verification

These commands completed successfully on macOS arm64:

```bash
pixi install --locked --all
pixi exec --spec 'python=3.13.*' --spec 'cffconvert=2.0.0' -- cffconvert --validate -i CITATION.cff
pixi run reproduce
pixi run compare-to-shell
pixi run compare-workflows
```

All seven raw-file SHA256 checks passed; inputs remain read-only. Quarto
executed the report. The initial Snakemake call reused up-to-date outputs;
the shell comparison subsequently rebuilt affected Snakemake outputs.
Complete variant records agree across shell, Snakemake and Nextflow:
SRR2589044 = 10, SRR2584863 = 25, SRR2584866 = 775.

The instructor's `assessment/check_capstone.py`, run on a clean tracked-file
clone, reports **20/20** automatic checks. The DOI resolves to the supplied
record, and its SVG badge loads successfully. The released commit's
[Reproduce](https://github.com/Haotian-Tang/ltee-project/actions/runs/45635633307)
and [Container](https://github.com/Haotian-Tang/ltee-project/actions/runs/45635633323)
checks are green.

## Swap and feedback

[Maitha's report](https://github.com/Haotian-Tang/ltee-project/issues/11)
records a successful independent reproduction and 12 checked items.
The README now addresses her minor Pixi post-link warning suggestion.
The [reciprocal review](https://github.com/MaithaAldhaheri/ltee-project/issues/7)
records the commands and outputs observed when reproducing her LTEE project.
These are LTEE reviews; a capstone review belongs in the capstone repository.

## Break it: an uncommitted helper

Two disposable clones demonstrated the missing-file failure. An untracked
`scripts/settings.py` containing `MIN_GENERATION = 5000` imported successfully
in the source clone and appeared as `?? scripts/settings.py`. A fresh clone
omitted it; importing it raised `ModuleNotFoundError`, as expected. Both
temporary clones were removed. The actual project was kept intact.

## Checklist for the next project

- **Before:** one repository, a data management plan, source/license records and a shared software environment.
- **During:** scripted checksummed inputs, small commits and PRs, a committed lock, configured tasks, computed reports, decisions and CI.
- **At submission:** clean-clone reproduction, colleague report, valid citation/licenses, a release/DOI and a data/code availability statement. Record where the rendered report and container archive can be obtained.
- **After publication:** answer issues, release corrections with new version DOIs, and retain the old lock and image.

For this release, Zenodo holds the source ZIP; data identifiers are in the
README. The report is rebuilt by `pixi run reproduce`. The pinned GHCR image
and locally saved image archive are documented in [containers/README.md](../containers/README.md).
