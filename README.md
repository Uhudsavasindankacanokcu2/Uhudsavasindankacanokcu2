### Berkan Sal

*Freedom is just an illusion, thats my conclusion*

Electrical & electronics engineer and security researcher in Ankara. Most of my work is finding authorization, parser, and network-isolation bugs in production infrastructure (`C`, `Go`, `Rust`, Kubernetes) and formalizing number-theory bounds in Lean 4.

[berkansal.com](https://berkansal.com/) · [cv](https://berkansal.com/cv/) · [orcid](https://orcid.org/0009-0009-5735-5367) · [hackerone](https://hackerone.com/uhudsavasindankacanokcu2) · [linkedin](https://www.linkedin.com/in/berkansal) · [berkansal4545@gmail.com](mailto:berkansal4545@gmail.com)

#### Advisories

- [`CVE-2026-62283`](https://github.com/nezhahq/nezha/security/advisories/GHSA-q6xx-5vr8-p898) (`nezhahq/nezha`, critical) - cross-tenant WebSocket terminal and file-manager hijack via unverified stream UUID
- [`GHSA-4mhq-wpmx-f3h2`](https://github.com/envoyproxy/gateway/security/advisories/GHSA-4mhq-wpmx-f3h2) (`envoyproxy/gateway`, high) - Dynamic Forward Proxy loopback RBAC bypass via uppercase or trailing-dot hostnames
- [`CVE-2026-94609`](https://github.com/goauthentik/authentik/security/advisories/GHSA-h6c5-mpvq-j4jc) (`goauthentik/authentik`, high) - delegated user/group management escalation to superuser
- [`GHSA-g2j2-cwr8-7p65`](https://github.com/kedacore/keda/security/advisories/GHSA-g2j2-cwr8-7p65) (`kedacore/keda`, high) - operator pod arbitrary file read via MySQL scaler `allowAllFiles`
- [`GHSA-cq5q-r4h3-c83v`](https://github.com/Dokploy/dokploy/security/advisories/GHSA-cq5q-r4h3-c83v) (`Dokploy/dokploy`, high) - custom notification webhook SSRF with arbitrary request headers
- [`GHSA-88xg-ghwr-26cr`](https://github.com/gitroomhq/postiz-app/security/advisories/GHSA-88xg-ghwr-26cr) (`gitroomhq/postiz-app`, medium) - SSRF filter bypass via IPv4-mapped and IPv4-compatible IPv6 addresses
- [`CVE-2026-59812`](https://github.com/coollabsio/coolify/security/advisories/GHSA-rj98-h55q-w69f) (`coollabsio/coolify`, medium) - `SafeWebhookUrl` bypass via IPv6 ULA, DNS rebinding, and `cluster.local`
- [`CVE-2026-49993`](https://github.com/nuxt/nuxt/security/advisories/GHSA-x6qj-4h56-5rj5) (`nuxt/nuxt`, medium) - dev-server origin check bypass when `Sec-Fetch-*` headers are absent

#### Upstream patches

- [`axboe/liburing#1702`](https://github.com/axboe/liburing/pull/1702) - signed overflow and ring-size bounds checks in `io_uring_get_sqe()`
- [`kamailio/kamailio#5248`](https://github.com/kamailio/kamailio/pull/5248) - bounds-checked SIP header parser fixes
- [`formbricks/formbricks#8946`](https://github.com/formbricks/formbricks/pull/8946) - strict CIDR webhook IP denylist matching
- [`google/flatbuffers#9506`](https://github.com/google/flatbuffers/pull/9506) - Swift struct union offset and vector length verification
- [`GoogleContainerTools/config-sync#2345`](https://github.com/GoogleContainerTools/config-sync/pull/2345) - fail-closed `ResourceGroup` decoding in admission webhook

#### Papers

- *Mixed (e, f) Eisenstein-Honda Formal Groups: Frobenius Potentials, Torsion Ramification, and Mod-p Ribet-Stickelberger-Serre Classification* - Zenodo [`10.5281/zenodo.24794953`](https://doi.org/10.5281/zenodo.24794953) · [pdf](https://berkansal.com/papers/paper1-eisenstein-honda-formal-groups.pdf) · [lean4](https://berkansal.com/proofs/MixedEisensteinHondaComplete.lean) (`0 sorry`)
- *Tight Primal-Dual Enclosures of the Carneiro-Milinovich-Soundararajan Fourier Constants and Explicit Prime-Gap Consequences* - Zenodo [`10.5281/zenodo.24795546`](https://doi.org/10.5281/zenodo.24795546) · [pdf](https://berkansal.com/papers/paper2-primal-dual-fourier-prime-gaps.pdf) · [lean4](https://berkansal.com/proofs/FourierPrimalDualComplete.lean) (`0 sorry`)

#### Tools

- [`faultline`](https://github.com/Uhudsavasindankacanokcu2/faultline) - Drain-tree log template miner, pass-vs-fail structural log differ, OTLP/HAR waterfall analyzer, and first-domino crash localizer in Rust
- [`unburn`](https://github.com/Uhudsavasindankacanokcu2/unburn) - offline AI agent token FinOps ledger, O(N^2) turn-tax autopsy, prompt-cache bust detector, and MCP schema profiler in Go
- [`pdfsurgeon`](https://github.com/Uhudsavasindankacanokcu2/pdfsurgeon) - inspect PDF revision history, strip hidden text/EXIF/JS, fill AcroForms, and scrub glyph streams in Rust
- [`citeproof`](https://github.com/Uhudsavasindankacanokcu2/citeproof) - verify BibTeX, LaTeX, and Markdown citations against Crossref, arXiv, PubMed, DBLP, CourtListener, RFCs, and OSV
- [`stepback`](https://github.com/Uhudsavasindankacanokcu2/stepback) - APFS `clonefile` and Linux `FICLONE` workspace + SQLite snapshots, command rollback, and CoW forks
- [`lifesql`](https://github.com/Uhudsavasindankacanokcu2/lifesql) - import mbox, chat exports, Apple Health, bank CSV/OFX, and browser DBs into a raw SQLite3 file
- [`unclause`](https://github.com/Uhudsavasindankacanokcu2/unclause) - offline contract, Terms-of-Service, and itemized medical/vendor invoice auditor in Rust (44 US/EU/UK rules + custom playbooks)
- [`briefmap`](https://github.com/Uhudsavasindankacanokcu2/briefmap) · [`undrift`](https://github.com/Uhudsavasindankacanokcu2/undrift) · [`unpipe`](https://github.com/Uhudsavasindankacanokcu2/unpipe) · [`unskill`](https://github.com/Uhudsavasindankacanokcu2/unskill) · [`unleak`](https://github.com/Uhudsavasindankacanokcu2/unleak) · [`reproof`](https://github.com/Uhudsavasindankacanokcu2/reproof) · [`unhack`](https://github.com/Uhudsavasindankacanokcu2/unhack) · [`unphone`](https://github.com/Uhudsavasindankacanokcu2/unphone) · [`airghost`](https://github.com/Uhudsavasindankacanokcu2/airghost) · [`rynxs-agentos`](https://github.com/Uhudsavasindankacanokcu2/rynxs-agentos)
