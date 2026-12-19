# molhub-registry

[![CI](https://img.shields.io/github/actions/workflow/status/MolCrafts/molhub-registry/test.yml?label=CI)](https://github.com/MolCrafts/molhub-registry/actions/workflows/test.yml)
[![License](https://img.shields.io/badge/license-BSD--3--Clause-blue)](LICENSE)

molhub-registry is the database of approved manifests behind
[molhub](https://github.com/MolCrafts/molhub). A record is one YAML file that
gives one version of a molecular dataset, model or plugin a coordinate,
`kind:namespace/name@version`, and states its title, license and DOI and
where each of its files is published. The repository contains data only: the
manifest schema, the validator, the snapshot builder, the Python and
TypeScript clients, the submission API and the website are all in molhub.

A dataset referred to by a download URL changes meaning when its publisher
releases a new version, and a catalogue kept inside a software package
changes only when that package is released. The registry is built to be the
reviewed, version-controlled statement of what each coordinate means, kept
apart from the code that reads it. A published record is immutable: a new
release of an artifact is a new file, and an existing coordinate never
changes meaning.

## Record format

The path of a record encodes its coordinate one to one:

```text
artifacts/<kind>/<namespace>/<name>/<version>.yaml
```

`kind` is `dataset`, `model` or `plugin`. A record carries these fields:

- `kind`, `namespace`, `name`, `version`: The coordinate; they must agree
  with the path
- `title`, `description`, `license` (an SPDX identifier), `doi`: What the
  artifact is and the persistent identifier of exactly this version
- `artifacts`: One entry per downloadable file
  - `role`: The name by which clients request the file, such as `main`
  - `filename`, `format`, `media_type`: What the bytes are
  - `digest`: The checksum the hosting platform publishes, as `md5:`,
    `sha1:`, `sha256:` or `sha512:` followed by the hexadecimal value
  - `size`: The byte count the platform reports
  - `locators`: An ordered list of sources, tried in turn
- `targets`: The declared `graph_level` and `atom_level` quantities of a
  dataset

Three rules go beyond the shape of the file. Every locator pins a version
that the platform itself understands: a Figshare article version
(`figshare://<id>/v<n>/<file>`), a Zenodo record
(`zenodo://<record>/<file>`), a Hugging Face commit
(`hf://<org>/<repo>@<commit>/<file>`), or a git commit in a plain URL. Every
record states the DOI of the published version. Every artifact carries a
`digest`, a positive `size`, or both; the digest is copied from the platform
and is never computed by the registry.

The schema is
[`spec/manifest.schema.yaml`](https://github.com/MolCrafts/molhub/blob/dev/spec/manifest.schema.yaml)
in molhub. No copy of it is kept here.

## Validating the registry

Validation is run by the molhub toolchain, with Node.js 22, or 24 or later,
and the two repositories checked out next to each other:

```bash
git clone https://github.com/MolCrafts/molhub.git
git clone https://github.com/MolCrafts/molhub-registry.git
cd molhub
npm ci
npm run registry:layout -- ../molhub-registry
npm run registry:validate -- ../molhub-registry/artifacts
npm run registry:build -- ../molhub-registry/artifacts ../molhub-registry/dist
```

`registry:layout` checks that the repository holds nothing but records,
`registry:validate` checks every record against the schema and the rules
above, and `registry:build` writes the snapshots `dist/registry.json` and
`dist/registry.yaml` that the TypeScript client and the website read. `dist/`
is build output and is not committed.

## Example

The record behind `dataset:molcrafts/polymer-tg@1`, as stored in
[this file](artifacts/dataset/molcrafts/polymer-tg/1.yaml) below its leading
comments:

```yaml
kind: dataset
namespace: molcrafts
name: polymer-tg
version: "1"

title: LAMALAB curated polymer glass-transition temperatures
description: >-
  Experimentally measured glass-transition temperatures for polymers, given as
  PSMILES plus Tg in kelvin, curated by LAMALAB.
license: CC-BY-4.0
doi: 10.5281/zenodo.14980914

artifacts:
  - role: main
    filename: LAMALAB_CURATED_Tg_structured.csv
    format: psmiles-csv
    media_type: text/csv
    digest: md5:ce2c7b2a879450cbbfff4d7ccea648f9
    size: 6024335
    locators:
      - zenodo://14980914/LAMALAB_CURATED_Tg_structured.csv

targets:
  graph_level:
    - labels.Exp_Tg(K)
  atom_level: []
```

The Zenodo record id is itself a version, and the digest is the MD5 that
Zenodo publishes for the file.

## Records

- Datasets, namespace `molcrafts`
  - `dataset:molcrafts/qm9@v2`: QM9, two files on Figshare
  - `dataset:molcrafts/revmd17@v4`: revMD17, one file per molecule on
    Figshare
  - `dataset:molcrafts/3bpa@v1`: 3BPA, four extended-XYZ files pinned to a
    git commit
  - `dataset:molcrafts/polymer-tg@1`: Polymer glass-transition temperatures,
    one CSV file on Zenodo
  - `dataset:molcrafts/polymer-tg@v1` to `@v7`: The same collection, one
    record per Zenodo version; `@v1` names the Zenodo record of `@1`
  - `dataset:molcrafts/liqwat@1`: LIQWAT, polarization and Wannier centers
    for liquid water, one archive on Zenodo
- Datasets, namespace `espaloma`
  - `dataset:espaloma/phalkethoh-mm-small@1`: PhAlkEthOH multi-conformer
    molecular-mechanics energies
  - `dataset:espaloma/zinc-typing@1`: ZINC structures for GAFF typing
    recovery
- Datasets, namespace `fairchem`
  - `dataset:fairchem/omol25@1`: OMol25 energies and forces, four archives
- Datasets, namespace `themol`, files on HuggingFace pinned to one commit
  - `dataset:themol/hessian@1`
  - `dataset:themol/hessian-relax@1`
  - `dataset:themol/mbis@1`
  - `dataset:themol/torsion-relax@1`
  - `dataset:themol/torsion-scan@1`

No model or plugin record has been approved yet.

## Documentation

- [Manifests](https://github.com/MolCrafts/molhub/blob/dev/docs/concepts/manifests.md)
  and the
  [manifest schema reference](https://github.com/MolCrafts/molhub/blob/dev/docs/reference/manifest-schema.md):
  the meaning of each field
- [Submitting](https://github.com/MolCrafts/molhub/blob/dev/docs/guides/submitting.md):
  proposing a record through the website
- [Registry review](https://github.com/MolCrafts/molhub/blob/dev/docs/operations/registry-review.md):
  how a submission is approved into this repository
- [Issue tracker](https://github.com/MolCrafts/molhub-registry/issues)

## Directory organization

- [`artifacts`](artifacts): The records, the only authored content
- [`.github/workflows`](.github/workflows): `test.yml` validates the
  registry and builds the snapshots with the molhub toolchain at its `dev`
  branch; `deploy.yml` publishes the snapshots to Cloudflare Pages from
  `master` and asks the molhub website to rebuild; `nightly.yml` checks the
  metadata of every locator once a week

## Contributing

A record is normally added through the submission form of the molhub
website, which validates the manifest against the same contract as the CI
workflow and, after review, opens a pull request against this repository. A
record can also be contributed directly:

1. Add one YAML file at the path derived from its coordinate.
2. State the DOI of the exact published version.
3. Pin every locator to an immutable record, release or commit.
4. Give each artifact the `digest` its platform publishes, a positive
   `size`, or both.
5. Run the validation above and open a pull request against `dev`.

No application code, package manifest or copy of the schema is accepted
here.

## License

The contents of this repository are distributed under the
[BSD 3-Clause License](LICENSE); the license recorded in a manifest applies
to the artifact that the manifest describes.
