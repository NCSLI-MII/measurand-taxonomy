# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Cross-repo decisions, the dependency map and status live in the prismet-meta hub (`../docs/`); its CLAUDE.md also loads when Claude starts here from the hub checkout.

## What this is

The NCSLI MII Measurand Taxonomy Catalog: `MeasurandTaxonomyCatalog.xml` (145 taxa: 77 `Measure.*`, 68 `Source.*`)
validated by `MeasurandTaxonomyCatalog.xsd`, plus `MeasurandTaxonomyProperties.xml` (shared properties, same XSD),
`UOM_Database.xml`/`.xsd`, an XSL for HTML rendering, the taxonomy specification (`MII_Taxonomy_Specification.md`/
`.pdf`) and Sphinx docs. Python/shell tooling in `scripts/` splits, merges and validates the catalog. Licensed
CC BY-SA 4.0 (© NCSL International). No packaging, no test suite: XSD validation is the check.

## Commands

No lockfile or pyproject; CI uses Python 3.10 with `pip install xmlschema lxml yq` (`yq` provides `xq`). Root
`requirements.txt` is a conda env spec (`conda create -n <env> --file requirements.txt`). Run from the repo root
(`validator.py` loads `MeasurandTaxonomyCatalog.xsd` from the CWD).

```bash
python scripts/validator.py -f MeasurandTaxonomyCatalog.xml -d ./      # as in CI
python scripts/validator.py -f MeasurandTaxonomyProperties.xml -d ./
python scripts/validator.py -l changed_files.txt -d ./                 # list of paths relative to -d
sh scripts/combiner.sh ./source            # merge source/*.xml into source/merge.xml (needs xq); delete after use
sh scripts/roundtrip.sh                    # split catalog to a temp dir (splitter.py, needs xmltodict), merge, validate
xsltproc -o MeasurandTaxonomyCatalog.html MeasurandTaxonomyCatalog.xsl MeasurandTaxonomyCatalog.xml
sphinx-build -M html docs docs/build       # needs sphinx + sphinxcontrib-bibtex (docs/requirements.txt)
xmllint --noout MeasurandTaxonomyCatalog.xml                           # well-formedness only, offline
```

Schema validation needs network: the XSD imports `UOM_Database.xsd` from `cls-schemas.s3.us-west-1.amazonaws.com`,
which in turn imports MathML from w3.org. Offline `xmllint --schema` fails to compile even with an XML catalog
pointing at the local `UOM_Database.xsd`. `validator.py`'s single-file error path references an undefined `name`,
so a failure there raises `NameError` instead of printing the errors (the `-l` path works).

## Architecture

- **Source of truth is `source/`**: one file per taxon, name = taxon name with `.` → `_`
  (`Source.VolumeFlowRate.Gas` → `source/Source_VolumeFlowRate_Gas.xml`), each a standalone `mtc:Taxon` carrying
  the `mtc`/`uom` namespace declarations. `combiner.sh` merges them (`ls -v` order), prepends the copyright comment
  and produces the catalog; `splitter.py` does the reverse. Edit `source/`, not the catalog, by hand.
- **Taxon names** (spec "Measurand Name"): period-separated UpperCamelCase tokens; first token `Measure` (input) or
  `Source` (output), e.g. `Measure.Charge.DC`, `Measure.Coefficient.Voltage.Pressure.DC.Absolute`.
- **Elements** (namespace `https://cls-schemas.s3.us-west-1.amazonaws.com/MII/MeasurandTaxonomyCatalog`):
  `mtc:Taxonomy` > `mtc:Taxon` (`name`, `deprecated`, `replacement`) > optional `mtc:ExternalReferences`, one or more
  `mtc:Result` (optional `name`), `mtc:Parameter` (`name`, `optional`; optional `mtc:Definition`), `mtc:Discipline`
  (`name`, `SubDiscipline`), optional `mtc:Definition`. Result and Parameter carry `uom:Quantity name=…` and
  `mtc:mLayer aspect="<aspect name>" id="AS<n>"` (both required `xs:Name`), e.g.
  `<mtc:mLayer aspect="acceleration" id="AS39"/>`. Properties: `mtc:Property name=… id="propertyIDxxxx"` (4-char id,
  see README for the `apg` command).
- **Planned (#279, next release)**: `mtc:mLayer` gains `quantity` and `quantityId` (M-Layer `QU<n>`), keeping the
  aspect: `<mtc:mLayer aspect="voltage" id="AS22" quantity="electric-potential" quantityId="QU13"/>`. XSD change
  plus bulk update; the draft migration is measurand-flask-app `scripts/taxonomy_quantity_migration.py`. Settled
  choices (hub status): absolute pressure → QU64, gauge → QU65; parameters with neither `uom:Quantity` nor
  `mtc:mLayer` are "not-a-quantity", not gaps.
- `schema/xml/0.2.0/` keeps a provenance copy of an earlier XSD (differs from the root XSD). `dev/` holds draft taxa
  (AUV, dimensional, photometry/radiometry) under old namespaces; `examples/` holds sample files.
- **Docs**: `docs/` (Sphinx, Read the Docs via `.readthedocs.yaml`, Python 3.12); `approved.rst` and the other
  taxonomy pages are hand-maintained tables, not generated from the XML. Build output (`docs/build`, `docs/_build`)
  is not committed.

## Workflow

Taxon request (issue templates `TAXON-REQUEST.yml`, `PROPERTY-REQUEST.yml`) → branch `<issue#>-<slug>` (e.g.
`142-taxon-sourcevolumeflowrategas`) → edit/add `source/*.xml` → PR to `main` → squash merge (`<branch title>
(#PR)`). CODEOWNERS: `@NCSLI-MII/committer-taxonomy`. Workflows in `.github/workflows/`:
- `validation.yml` (PRs to main/development): validates the XSD, catalog and properties, then changed/added source
  files, merges `source/` and uploads `post_merge`/`pre_merge`/`diff_merge` artifacts. It fails if a PR changes
  `source/` together with the catalog, so do not regenerate the catalog in the PR.
- `commit.yml` (on PR review approval): runs `combiner.sh` + validator and auto-commits the regenerated
  `MeasurandTaxonomyCatalog.xml` to the PR branch.
- `default.yml` (push to `docs` branch): Sphinx build with `--nitpicky`, HTML artifact.
- `prapproval.yml`, `prcomment.yml`: manual `workflow_dispatch` helpers to approve/comment a PR.

Releases are tags `vMAJOR.MINOR.PATCH-beta` (`v0.2.0-beta`, `v0.2.1-beta`, `v0.3.0-beta`; one older
`measurand-taxonomy-v0.2.0-beta`). No release workflow; the user tags. `main` is two taxa past `v0.3.0-beta`
(#265, #266).

**Consumer contract.** measurand-flask-app pins a tag's GitHub source tarball in `resources.lock.json` and verifies
the sha256 of `MeasurandTaxonomyCatalog.xml` (path key `taxonomy_xml`); it parses the catalog in
`miiflask/mappers/taxonomy_mapper.py`. Keep the file name, root path and namespaces stable. XSD/attribute shape
changes (e.g. #279) are breaking for the consumer: release them under a new tag and bump the app pin afterwards
(hub order: decision → provider → consumers; app issue #184 bumps the taxonomy pin).
