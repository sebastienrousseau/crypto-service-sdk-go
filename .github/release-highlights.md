<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->
<!-- SPDX-FileCopyrightText: 2026 Sebastien Rousseau -->

<!--
The hand-written Highlights of the next GitHub release, read by
scripts/release-notes.sh. Two to four bullets, each
"* **<Headline>**: <one or two plain sentences>". No em dashes.
Rewrite it in the release-preparation commit of every version.
-->

* **In lockstep with the Crypto Service suite 0.0.41**: verified against crypto-server at commit `a80399ea43a0f526e23bfb451e679a3ad45586d6` across every conformance kit vector, live typed round trip, runnable example and README code snippet.
* **Assurance case, security review and reproducible releases**: adds `docs/ASSURANCE.md`, `docs/security-review-2026-11.md` and `docs/REPRODUCING.md`, builds deterministic tarballs and CycloneDX SBOMs, and verifies release tags on `main` against `main`'s `KEYS.asc`.
* **Stricter client and transport guards**: `NewClient` rejects empty queries or fragments on the base URL and disabled TLS verification on `http.DefaultTransport`, while refused redirects report the request URL instead of quoting the server's `Location` header.
* **100% branch coverage and pinned CI tooling**: holds both packages to 100.0% statement coverage and 100% branch coverage under gobco, pins `markdownlint-cli2` with an audited lockfile in `ci/markdownlint/`, and pins the devcontainer Node.js feature by digest.
