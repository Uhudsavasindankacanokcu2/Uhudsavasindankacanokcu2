<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/masthead-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/masthead-light.svg" />
  <img alt="Berkan Sal - Freedom is just an illusion, thats my conclusion" src="assets/masthead-dark.svg" width="100%" />
</picture>

Electrical engineer and independent security researcher based in Ankara. I audit trust boundaries in C, Go, and Kubernetes infrastructure, formalize number theory in Lean 4, and build small zero-dependency tools in Rust, Go, and Blood.

[berkansal.com](https://berkansal.com) · [CV](https://berkansal.com/cv) · [ORCID](https://orcid.org/0009-0009-5735-5367) · [LinkedIn](https://www.linkedin.com/in/berkansal) · [HackerOne](https://hackerone.com/uhudsavasindankacanokcu2) · [Email](mailto:berkansal4545@gmail.com)

### Security Research

Acknowledged on [Apple Web Server Security Acknowledgments (HT102774)](https://support.apple.com/en-us/102774) (Nov 2026), with 10 published advisories across CNCF, IAM, PaaS, and web ecosystems.

| Advisory | Target | Severity | Issue |
| --- | --- | --- | --- |
| [`CVE-2026-62283`](https://github.com/nezhahq/nezha/security/advisories/GHSA-q6xx-5vr8-p898) | `nezhahq/nezha` | Critical | Cross-tenant WebSocket terminal hijack |
| [`GHSA-4mhq-wpmx-f3h2`](https://github.com/envoyproxy/gateway/security/advisories/GHSA-4mhq-wpmx-f3h2) | `envoyproxy/gateway` | High | DFP loopback RBAC bypass (casing / trailing dot) |
| [`GHSA-rj9x-qj59-gwg6`](https://github.com/envoyproxy/gateway/security/advisories/GHSA-rj9x-qj59-gwg6) | `envoyproxy/gateway` | High | DynamicResolver SSRF to loopback and IMDS |
| [`GHSA-g2j2-cwr8-7p65`](https://github.com/kedacore/keda/security/advisories/GHSA-g2j2-cwr8-7p65) | `kedacore/keda` | High | Operator pod file read via MySQL `allowAllFiles` |
| [`CVE-2026-94609`](https://github.com/goauthentik/authentik/security/advisories/GHSA-h6c5-mpvq-j4jc) | `goauthentik/authentik` | High | Delegated group escalation to superuser |
| [`GHSA-cq5q-r4h3-c83v`](https://github.com/Dokploy/dokploy/security/advisories/GHSA-cq5q-r4h3-c83v) | `Dokploy/dokploy` | High | Notification webhook SSRF with arbitrary headers |
| [`CVE-2026-149995`](https://github.com/gitroomhq/postiz-app/security/advisories/GHSA-88xg-ghwr-26cr) | `gitroomhq/postiz-app` | Medium | SSRF bypass via NAT64, 6to4, IPv4-in-IPv6 |
| [`CVE-2026-59812`](https://github.com/coollabsio/coolify/security/advisories/GHSA-rj98-h55q-w69f) | `coollabsio/coolify` | Medium | `SafeWebhookUrl` bypass (ULA, DNS rebinding) |
| [`CVE-2026-49993`](https://github.com/nuxt/nuxt/security/advisories/GHSA-x6qj-4h56-5rj5) | `nuxt/nuxt` | Medium | Dev-server origin bypass without `Sec-Fetch-*` |
| [`CVE-2026-135469`](https://www.cve.org/CVERecord?id=CVE-2026-135469) | `apache/wicket` | Low | Missing cross-origin check on WebSocket listener |

Upstream hardening patches: [`axboe/liburing#1702`](https://github.com/axboe/liburing/pull/1702) · [`kamailio/kamailio#5248`](https://github.com/kamailio/kamailio/pull/5248) · [`formbricks/formbricks#8946`](https://github.com/formbricks/formbricks/pull/8946) · [`google/flatbuffers#9506`](https://github.com/google/flatbuffers/pull/9506) · [`GoogleContainerTools/config-sync#2345`](https://github.com/GoogleContainerTools/config-sync/pull/2345)

### Selected Projects

- **[`kirca`](https://github.com/Uhudsavasindankacanokcu2/kirca)** (`Rust / WASM`): Headless SPICE circuit simulator, 2L/4L PCB auto-router, and KiCad 8 / Gerber exporter ([live studio](https://uhudsavasindankacanokcu2.github.io/kirca/)).
- **[`klangr`](https://github.com/Uhudsavasindankacanokcu2/klangr)** (`Rust / WASM`): Modular audio synthesizer, FFT spectrogram, convolution reverb, and BS.1770 LUFS analyzer ([live studio](https://uhudsavasindankacanokcu2.github.io/klangr/)).
- **[`keycage`](https://github.com/Uhudsavasindankacanokcu2/keycage)** (`Go`): Local TLS 1.3 credential firewall and AWS SigV4 re-signer that keeps real secrets out of `process.env`.
- **[`counterex`](https://github.com/Uhudsavasindankacanokcu2/counterex)** (`Rust / WASM`): Finite-state concurrent model checker, CDCL bitvector overflow prover, and lock-cycle scanner ([live studio](https://uhudsavasindankacanokcu2.github.io/counterex/)).
- **[`uncheat`](https://github.com/Uhudsavasindankacanokcu2/uncheat)** (`Rust`): Diff auditor, Red-to-Green baseline prover, and micro-mutation gate to catch test tampering.
- **[`vein`](https://github.com/Uhudsavasindankacanokcu2/vein)** (`Blood`): Equality-saturation (e-graph) algebraic and tensor superoptimizer emitting Blood, Rust, C99, and WGSL.

<details>
<summary>More tools (Homebrew tap &amp; Blood engines)</summary>

Install Rust and Go binaries via `brew install Uhudsavasindankacanokcu2/tap/<name>` ([`homebrew-tap`](https://github.com/Uhudsavasindankacanokcu2/homebrew-tap)).

- **Blood compute engines:** [`mantissa`](https://github.com/Uhudsavasindankacanokcu2/mantissa) (mixed-precision auto-tuner) · [`tiler`](https://github.com/Uhudsavasindankacanokcu2/tiler) (loop tiler &amp; cache simulator) · [`ripple`](https://github.com/Uhudsavasindankacanokcu2/ripple) (incremental Merkle DAG) · [`sparsix`](https://github.com/Uhudsavasindankacanokcu2/sparsix) (structured sparsity &amp; SpMV)
- **Verification &amp; dev tools:** [`zerolock`](https://github.com/Uhudsavasindankacanokcu2/zerolock) · [`unclash`](https://github.com/Uhudsavasindankacanokcu2/unclash) · [`unlayer`](https://github.com/Uhudsavasindankacanokcu2/unlayer) · [`faultline`](https://github.com/Uhudsavasindankacanokcu2/faultline) · [`unburn`](https://github.com/Uhudsavasindankacanokcu2/unburn) · [`stepback`](https://github.com/Uhudsavasindankacanokcu2/stepback) · [`briefmap`](https://github.com/Uhudsavasindankacanokcu2/briefmap) · [`undrift`](https://github.com/Uhudsavasindankacanokcu2/undrift) · [`unpipe`](https://github.com/Uhudsavasindankacanokcu2/unpipe) · [`unskill`](https://github.com/Uhudsavasindankacanokcu2/unskill)
- **Forensics &amp; local data:** [`pdfsurgeon`](https://github.com/Uhudsavasindankacanokcu2/pdfsurgeon) · [`citeproof`](https://github.com/Uhudsavasindankacanokcu2/citeproof) · [`unclause`](https://github.com/Uhudsavasindankacanokcu2/unclause) · [`lifesql`](https://github.com/Uhudsavasindankacanokcu2/lifesql) · [`reproof`](https://github.com/Uhudsavasindankacanokcu2/reproof) · [`unleak`](https://github.com/Uhudsavasindankacanokcu2/unleak) · [`unhack`](https://github.com/Uhudsavasindankacanokcu2/unhack) · [`unphone`](https://github.com/Uhudsavasindankacanokcu2/unphone) · [`airghost`](https://github.com/Uhudsavasindankacanokcu2/airghost)

</details>

### Formal Mathematics

- *Mixed (e, f) Eisenstein-Honda Formal Groups* · Lean 4 (`0 sorry`) · [`10.5281/zenodo.24794953`](https://doi.org/10.5281/zenodo.24794953) · [PDF](https://berkansal.com/papers/paper1-eisenstein-honda-formal-groups.pdf) · [`.lean`](https://berkansal.com/proofs/MixedEisensteinHondaComplete.lean)
- *Tight Primal-Dual Enclosures of the Carneiro-Milinovich-Soundararajan Fourier Constants* · Lean 4 (`0 sorry`) · [`10.5281/zenodo.24795546`](https://doi.org/10.5281/zenodo.24795546) · [PDF](https://berkansal.com/papers/paper2-primal-dual-fourier-prime-gaps.pdf) · [`.lean`](https://berkansal.com/proofs/FourierPrimalDualComplete.lean)
