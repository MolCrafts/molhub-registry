# molhub-registry

The approved manifest database for [MolHub](https://github.com/MolCrafts/molhub).

This repository contains data only:

```text
artifacts/<kind>/<namespace>/<name>/<version>.yaml
```

For example, `artifacts/dataset/molcrafts/qm9/v2.yaml` is the record behind
`dataset:molcrafts/qm9@v2`. Published versions are immutable: add a new file for
a new release instead of changing what an existing coordinate means.

The schema, validator, snapshot builder, Python package, TypeScript SDK, REST
API, and website all live in
[`MolCrafts/molhub`](https://github.com/MolCrafts/molhub). Generated
`dist/registry.json` and `dist/registry.yaml` are built by CI and are not
committed here.

## Submit a manifest

The normal path is the submission form in the MolHub website. It validates the
same contract as CI, stores review status, and creates a registry pull request
after approval. GitHub remains available for contributors who prefer to work
directly with YAML.

For a direct contribution:

1. Add one YAML file at the coordinate-derived path above.
2. Include the DOI for the exact published version.
3. Pin every locator to an immutable record, release, or commit.
4. Give each artifact a platform-published `digest`, a positive `size`, or both.
5. Open a pull request.

To run the same checks locally, keep `molhub` and `molhub-registry` beside each
other:

```bash
git clone https://github.com/MolCrafts/molhub.git
git clone https://github.com/MolCrafts/molhub-registry.git
cd molhub
npm ci
npm run registry:validate -- ../molhub-registry/artifacts
npm run registry:build -- ../molhub-registry/artifacts ../molhub-registry/dist
```

The manifest contract is documented in
[`spec/manifest.schema.yaml`](https://github.com/MolCrafts/molhub/blob/dev/spec/manifest.schema.yaml).

## Repository contract

- `artifacts/` is the only authored database content.
- No application or language-binding code belongs here.
- No copy of the schema belongs here.
- `dist/` is disposable output and must not be committed.
- CI checks out the MolHub toolchain and validates this database with it.

## CI

Every workflow checks out the MolHub toolchain (`MolCrafts/molhub` at `dev`)
and validates this database with it.

A clone needs the hooks and the sibling checkout `../molhub`, a machine needs
`molci`:

```bash
uv tool install "molcrafts-ci @ git+https://github.com/MolCrafts/molcrafts-ci@v1"
uvx pre-commit install
molci partners && npm --prefix ../molhub ci
```

A push checks the layout, validates every manifest and builds the read models.
`master` also runs the MolHub contract and registry-tools checks; a pull
request from a fork gets the push checks. The checks are listed in
`.github/ci.toml`, and the scheme is described in
[molcrafts-ci](https://github.com/MolCrafts/molcrafts-ci/blob/dev/docs/ci.md).
`test / result` is the one required check; on a pull request from this
repository it is skipped, which counts as passed.

| workflow | when |
|---|---|
| `deploy.yml` | push to `master`: `deploy / snapshot` publishes `dist/` to Cloudflare Pages (environment `cloudflare-pages`) and asks MolHub Web to rebuild |
| `nightly.yml` | weekly: `nightly / health` checks every locator's metadata |

## License

BSD-3-Clause.
