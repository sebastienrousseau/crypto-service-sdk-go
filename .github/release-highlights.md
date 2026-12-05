<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->
<!-- SPDX-FileCopyrightText: 2026 Sebastien Rousseau -->

<!--
The hand-written Highlights of the next GitHub release, read by
scripts/release-notes.sh. Two to four bullets, each
"* **<Headline>**: <one or two plain sentences>". No em dashes.
Rewrite it in the release-preparation commit of every version.
-->

* **In lockstep with the Crypto Service suite 0.0.42**: CI tests against crypto-server at commit `eaa8100f0afc73fb1475401c59dc3b266a540653`, whose OpenAPI contract and conformance kit are byte-identical to 0.0.41, so no method or type changes.
* **Updated CodeQL actions**: `github/codeql-action` `init`, `analyze` and `upload-sarif` move to 4.39.5, pinned by commit SHA.
