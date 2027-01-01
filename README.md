<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/masthead-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/masthead-light.svg" />
  <img alt="Berkan Sal" src="assets/masthead-dark.svg" width="100%" />
</picture>

Electrical &amp; electronics engineer and security researcher based in Ankara. I focus on authorization, parser, and network-isolation flaws across C, Go, Rust, and Kubernetes infrastructure, machine-checked Lean 4 proofs in number theory, and standalone single-binary developer tools.

[berkansal.com](https://berkansal.com/) · [cv](https://berkansal.com/cv/) · [orcid](https://orcid.org/0009-0009-5735-5367) · [hackerone](https://hackerone.com/uhudsavasindankacanokcu2) · [linkedin](https://www.linkedin.com/in/berkansal) · [email](mailto:berkansal4545@gmail.com)

### Published Advisories

| Advisory | Target | Summary |
| --- | --- | --- |
| [`CVE-2026-62283`](https://github.com/nezhahq/nezha/security/advisories/GHSA-q6xx-5vr8-p898) | `nezhahq/nezha` | Cross-tenant WebSocket terminal and file-manager hijack via unverified stream UUID |
| [`GHSA-4mhq-wpmx-f3h2`](https://github.com/envoyproxy/gateway/security/advisories/GHSA-4mhq-wpmx-f3h2) | `envoyproxy/gateway` | Dynamic Forward Proxy loopback RBAC bypass via uppercase or trailing-dot hostnames |
| [`GHSA-rj9x-qj59-gwg6`](https://github.com/envoyproxy/gateway/security/advisories/GHSA-rj9x-qj59-gwg6) | `envoyproxy/gateway` | DynamicResolver backend SSRF to loopback, Envoy Admin, and cloud IMDS |
| [`CVE-2026-94609`](https://github.com/goauthentik/authentik/security/advisories/GHSA-h6c5-mpvq-j4jc) | `goauthentik/authentik` | Delegated user and group management escalation to superuser |
| [`GHSA-g2j2-cwr8-7p65`](https://github.com/kedacore/keda/security/advisories/GHSA-g2j2-cwr8-7p65) | `kedacore/keda` | Operator pod arbitrary file read via MySQL scaler `allowAllFiles` |
| [`GHSA-cq5q-r4h3-c83v`](https://github.com/Dokploy/dokploy/security/advisories/GHSA-cq5q-r4h3-c83v) | `Dokploy/dokploy` | Custom notification webhook SSRF with arbitrary request headers |
| [`CVE-2026-149995`](https://github.com/gitroomhq/postiz-app/security/advisories/GHSA-88xg-ghwr-26cr) | `gitroomhq/postiz-app` | SSRF filter bypass via NAT64, 6to4, and IPv4-in-IPv6 address representations |
| [`CVE-2026-59812`](https://github.com/coollabsio/coolify/security/advisories/GHSA-rj98-h55q-w69f) | `coollabsio/coolify` | `SafeWebhookUrl` bypass via IPv6 ULA, DNS rebinding, and `cluster.local` |
| [`CVE-2026-49993`](https://github.com/nuxt/nuxt/security/advisories/GHSA-x6qj-4h56-5rj5) | `nuxt/nuxt` | Dev-server origin check bypass when `Sec-Fetch-*` headers are absent |
| [`CVE-2026-135469`](https://www.cve.org/CVERecord?id=CVE-2026-135469) | `apache/wicket` | Missing cross-origin check in `WebSocketAwareResourceIsolationRequestCycleListener` |

### Systems &amp; CLI Tools

Zero-dependency standalone binaries in Blood, Rust, and Go. Install Go/Rust tools via `brew install Uhudsavasindankacanokcu2/tap/<name>`.

| Project | Stack | Purpose |
| --- | --- | --- |
| [`vein`](https://github.com/Uhudsavasindankacanokcu2/vein) | Blood | Equality-saturation (e-graph) algebraic, bitwise &amp; tensor superoptimizer (`O(N^3) -> O(N^2)`, 5.88x–6.36x live speedup, Blood/Rust/C99/WGSL codegen) |
| [`mantissa`](https://github.com/Uhudsavasindankacanokcu2/mantissa) | Blood | Error-bounded mixed-precision auto-tuner &amp; bit-exact FP8/BF16/INT4 compute compressor (up to 10.24x storage &amp; 26.31x Horowitz energy reduction) |
| [`tiler`](https://github.com/Uhudsavasindankacanokcu2/tiler) | Blood | Flash-style online loop tiler, operator fusion &amp; exact set-associative L1/L2/DRAM cache + Roofline engine (15.18x GEMM &amp; 4.00x FlashAttn DRAM cut) |
| [`ripple`](https://github.com/Uhudsavasindankacanokcu2/ripple) | Blood | Self-adjusting incremental DAG, early-cutoff propagation &amp; Merkle hash engine (-98.6% nodes recomputed, 17x–62x CPU speedup) |
| [`sparsix`](https://github.com/Uhudsavasindankacanokcu2/sparsix) | Blood | Structured sparsity compiler &amp; live zero-skipping SpMV engine (CSR / BSR-4x4 / 2:4 N:M, up to 16.16x compression &amp; 16.9x SpMV speedup) |
| [`keycage`](https://github.com/Uhudsavasindankacanokcu2/keycage) | Go | Zero-secret local runtime &amp; TLS 1.3 credential firewall: phantom tokens, AWS SigV4 re-signing, exfil kill-switch &amp; OS sandbox |
| [`klangr`](https://github.com/Uhudsavasindankacanokcu2/klangr) | Rust / WASM | Headless audio DSP, SMF `.mid` import, FFT convolution reverb, bilinear STFT &amp; 4x BS.1770-4 LUFS ([play studio](https://uhudsavasindankacanokcu2.github.io/klangr/)) |
| [`kirca`](https://github.com/Uhudsavasindankacanokcu2/kirca) | Rust / WASM | Headless SPICE (Zener/NPN BJT), 45-deg mitered 2L/4L PCB, IPC-2141 `Z0`, KiCad 8 (`.kicad_pcb`/`.kicad_sch`) &amp; Gerber ([live studio](https://uhudsavasindankacanokcu2.github.io/kirca/)) |
| [`uncheat`](https://github.com/Uhudsavasindankacanokcu2/uncheat) | Rust | Anti-reward-hacking diff auditor, atomic Red-to-Green prover &amp; micro-mutation gate for AI coding agents |
| [`counterex`](https://github.com/Uhudsavasindankacanokcu2/counterex) | Rust / WASM | Finite-state model checker, TLA+/Alloy importer, CDCL bitvector overflow prover &amp; lock scanner ([live studio](https://uhudsavasindankacanokcu2.github.io/counterex/)) |
| [`unclash`](https://github.com/Uhudsavasindankacanokcu2/unclash) | Go | Structural 3-way Git merge driver, cross-file semantic build-poison detector &amp; multi-agent coordinator |
| [`zerolock`](https://github.com/Uhudsavasindankacanokcu2/zerolock) | Rust / WASM | Offline zero-downtime SQL migration lock simulator, table-rewrite detector &amp; expand-contract rewriter ([live studio](https://uhudsavasindankacanokcu2.github.io/zerolock/)) |
| [`unlayer`](https://github.com/Uhudsavasindankacanokcu2/unlayer) | Go | Offline OCI/Docker layer X-Ray, OverlayFS whiteout &amp; deleted-secret hunter, Dockerfile slimmer |
| [`faultline`](https://github.com/Uhudsavasindankacanokcu2/faultline) | Rust | Drain log template miner, pass-vs-fail log differ, systemd journal &amp; OTLP/HAR crash localizer |
| [`unburn`](https://github.com/Uhudsavasindankacanokcu2/unburn) | Go | Offline AI agent token FinOps ledger, O(N^2) turn-tax autopsy, OTLP GenAI &amp; MCP schema profiler |
| [`pdfsurgeon`](https://github.com/Uhudsavasindankacanokcu2/pdfsurgeon) | Rust | PDF revision/X-Ray auditor, physical glyph redactor, AcroForm filler &amp; PKCS#7 signature verifier |
| [`stepback`](https://github.com/Uhudsavasindankacanokcu2/stepback) | Rust | APFS `clonefile` and Linux `FICLONE` workspace + SQLite snapshots, command rollback &amp; CoW forks |
| [`lifesql`](https://github.com/Uhudsavasindankacanokcu2/lifesql) | Rust | Personal data warehouse (mbox, chat, Apple Health, bank CSV/OFX) into a standalone SQLite3 file |
| [`briefmap`](https://github.com/Uhudsavasindankacanokcu2/briefmap) | Go | Token-budgeted call-graph context slicer, stack-trace localizer &amp; Mermaid blast-radius engine |
| [`undrift`](https://github.com/Uhudsavasindankacanokcu2/undrift) | Rust | Cross-checks docs, flags, env vars, OpenAPI routes &amp; SQL migrations against live repository code |
| [`citeproof`](https://github.com/Uhudsavasindankacanokcu2/citeproof) | Go | Verifies BibTeX, LaTeX, Markdown, DOI, arXiv, PubMed, US/EU/UK law, RFC &amp; CVE citations |
| [`unclause`](https://github.com/Uhudsavasindankacanokcu2/unclause) | Rust | Offline US/EU/UK contract, ToS &amp; itemized medical/vendor invoice auditor with counter-redlines |
| [`unpipe`](https://github.com/Uhudsavasindankacanokcu2/unpipe) | Go | GitHub Actions, GitLab CI &amp; Azure Pipelines security auditor, SHA pinner &amp; minimal permissions |

Also in [`homebrew-tap`](https://github.com/Uhudsavasindankacanokcu2/homebrew-tap): [`unskill`](https://github.com/Uhudsavasindankacanokcu2/unskill) · [`unleak`](https://github.com/Uhudsavasindankacanokcu2/unleak) · [`unhack`](https://github.com/Uhudsavasindankacanokcu2/unhack) · [`reproof`](https://github.com/Uhudsavasindankacanokcu2/reproof) · [`airghost`](https://github.com/Uhudsavasindankacanokcu2/airghost) · [`unphone`](https://github.com/Uhudsavasindankacanokcu2/unphone)

### Upstream Patches &amp; Formal Verification

- **Upstream patches:** [`axboe/liburing#1702`](https://github.com/axboe/liburing/pull/1702) (`io_uring_get_sqe` overflow bounds) · [`kamailio/kamailio#5248`](https://github.com/kamailio/kamailio/pull/5248) (SIP parser bounds) · [`formbricks/formbricks#8946`](https://github.com/formbricks/formbricks/pull/8946) (CIDR webhook denylist) · [`google/flatbuffers#9506`](https://github.com/google/flatbuffers/pull/9506) (Swift struct verifier) · [`GoogleContainerTools/config-sync#2345`](https://github.com/GoogleContainerTools/config-sync/pull/2345) (fail-closed admission decode)
- **Lean 4 (`0 sorry`):** *Mixed (e, f) Eisenstein-Honda Formal Groups* ([`10.5281/zenodo.24794953`](https://doi.org/10.5281/zenodo.24794953) · [pdf](https://berkansal.com/papers/paper1-eisenstein-honda-formal-groups.pdf) · [lean4](https://berkansal.com/proofs/MixedEisensteinHondaComplete.lean))
- **Lean 4 (`0 sorry`):** *Tight Primal-Dual Enclosures of the Carneiro-Milinovich-Soundararajan Fourier Constants* ([`10.5281/zenodo.24795546`](https://doi.org/10.5281/zenodo.24795546) · [pdf](https://berkansal.com/papers/paper2-primal-dual-fourier-prime-gaps.pdf) · [lean4](https://berkansal.com/proofs/FourierPrimalDualComplete.lean))
