# docusaurus-feedback-extended — vendored dependencies

Auto-generated build artifact. **Not for human consumption.**

Prebuilt `node_modules` + built `packages/*/lib` for the Facebook Docusaurus
monorepo at **v3.10.1** (`68392170fe7afaca175178f4c1d8a87f73a2f319`), produced by
`yarn install --frozen-lockfile` on `node:20.18.1-bookworm-slim`, **linux/amd64**.

Consumed by the `docusaurus-feedback-extended` SWE-bench-pro task Dockerfile to
work around the VMVM/TBR build proxy truncating large dependency downloads
(T276388622): the build clones this repo and extracts the bundle instead of
running `yarn install`.

- `vendor.tgz.part-00..03` — `cat` them in order to reform `vendor.tgz` (311 MB).
- `vendor.tgz.sha256` — sha256 of the reassembled `vendor.tgz`.
- Extract: `tar xzf vendor.tgz -C /app` over a fresh checkout of the pinned commit.

Rebuild if the base commit / package.json / yarn.lock change.
