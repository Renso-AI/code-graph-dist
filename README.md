# code-graph-dist

Public distribution mirror for **[Code Graph](https://cg.renso.ai)** — the
prebuilt, license-gated `code_graph` and `code_graph-mcp` binaries.

This repository contains **no source code**. It exists only to host the
release artifacts (per-platform binary tarballs, `SHA256SUMS`,
`bin-manifest.json`, and the `install.sh` / `install.ps1` bootstrap
scripts) so that every install channel — Cargo, npm, pip, Homebrew, Go,
and the `curl | sh` installer — can fetch binaries over an
**unauthenticated** public URL.

Code Graph itself is **proprietary, closed-source software © Renso AI.**
It is **not** open source and is **not** licensed under Apache-2.0 or any
other open-source license. Use of these binaries is governed by the Code
Graph subscription terms at <https://cg.renso.ai>.

- Product & docs: <https://cg.renso.ai>
- Install methods: <https://cg.renso.ai/#install>
- Licensing inquiries: hello@renso.ai

Releases here are published automatically by Renso AI's release pipeline.
Assets are immutable once a tag is cut; never overwrite a published asset
(doing so would break the SHA256 hashes baked into the package managers).
