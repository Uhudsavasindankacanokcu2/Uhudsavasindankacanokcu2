# Berkan Sal

Security Researcher · Electrical & Electronics Engineer · Formal Verification (`Lean 4`)

[berkansal.com](https://berkansal.com) · [ORCID `0009-0009-5735-5367`](https://orcid.org/0009-0009-5735-5367) · [HackerOne](https://hackerone.com/uhudsavasindankacanokcu2) · [LinkedIn](https://www.linkedin.com/in/berkansal)

I work on trust boundaries that fail silently: multi-tenant session and control-plane isolation, delegated RBAC/ABAC privilege escalation, SSRF/egress validators, C/C++ network parser memory safety, and Kubernetes admission control. Outside offensive research, I work on formal verification in **Lean 4** (`Mathlib`), $p$-adic arithmetic geometry, and interval-certified analytic number theory.

---

## Focus

- **Application & Infrastructure Security:** Cross-tenant isolation, authorization state machines, HTTP/WebSocket parser differentials, SSRF filter bypasses, and incomplete-patch analysis.
- **Systems & Sandboxed Execution:** Deterministic control planes and policy-enforced Kubernetes execution ([`rynxs-agentos`](https://github.com/Uhudsavasindankacanokcu2/rynxs-agentos)).
- **Formal Proofs & Scientific Computing:** Zero-`sorry` **Lean 4** proofs, mixed $(e, f)$ Eisenstein–Honda formal groups, and 75-digit `mpmath.iv` interval certificates for extremal Fourier constants.

---

## Published Security Advisories

Only publicly disclosed and patched advisories are listed below.

| Advisory / CVE | Target | Severity | Technical Summary |
| :--- | :--- | :--- | :--- |
| [`CVE-2026-62283`](https://github.com/nezhahq/nezha/security/advisories/GHSA-q6xx-5vr8-p898) (`GHSA-q6xx-5vr8-p898`) | `nezhahq/nezha` | Critical | Cross-tenant WebSocket terminal and file-manager session hijack via unverified stream UUID ownership (`CWE-639`) |
| [`CVE-2026-94609`](https://github.com/goauthentik/authentik/security/advisories/GHSA-h6c5-mpvq-j4jc) (`GHSA-h6c5-mpvq-j4jc`) | `goauthentik/authentik` | High | Delegated group and user management privilege escalation to superuser (`CWE-269`) |
| [`GHSA-cq5q-r4h3-c83v`](https://github.com/Dokploy/dokploy/security/advisories/GHSA-cq5q-r4h3-c83v) | `Dokploy/dokploy` | High | Unvalidated destination URL and arbitrary header forwarding in custom notification webhooks (`CWE-918`) |
| [`CVE-2026-59812`](https://github.com/coollabsio/coolify/security/advisories/GHSA-rj98-h55q-w69f) (`GHSA-rj98-h55q-w69f`) | `coollabsio/coolify` | Medium | `SafeWebhookUrl` bypass via IPv4-mapped IPv6, IPv6 ULA, DNS rebinding, and `cluster.local` (`CWE-918`) |
| [`CVE-2026-49993`](https://github.com/nuxt/nuxt/security/advisories/GHSA-x6qj-4h56-5rj5) (`GHSA-x6qj-4h56-5rj5`) | `nuxt/nuxt` | Medium | Dev-server same-origin bypass in webpack and rspack builders when browser fetch metadata headers are absent (`CWE-346`) |

---

## Selected Public Patches & Systems Work

- [`formbricks/formbricks#8946`](https://github.com/formbricks/formbricks/pull/8946) *(merged)* — Strict CIDR webhook IP denylist matching (`ENG-1326`)
- [`google/flatbuffers#9506`](https://github.com/google/flatbuffers/pull/9506) — Swift union offset verification and mismatched vector length rejection
- [`GoogleContainerTools/config-sync#2345`](https://github.com/GoogleContainerTools/config-sync/pull/2345) — Fail-closed `ResourceGroup` admission decoding
- [`Uhudsavasindankacanokcu2/rynxs-agentos`](https://github.com/Uhudsavasindankacanokcu2/rynxs-agentos) — Policy-enforced Kubernetes sandbox runtime

---

## Research Preprints & Lean 4 Artifacts (Zenodo / CERN)

| Preprint (2026) | Verification & Archive | Permanent DOI & Proof |
| :--- | :--- | :--- |
| **Mixed $(e, f)$ Eisenstein–Honda Formal Groups: Frobenius Potentials, Torsion Ramification, and Mod-$p$ Ribet–Stickelberger–Serre Classification** | `Lean v4.37.0-rc1` (`0 sorry`) + $p$-adic classification ($2 \le f \le 8$, $f = 15$) | [`10.5281/zenodo.24794953`](https://doi.org/10.5281/zenodo.24794953) · [`.lean`](https://berkansal.com/proofs/MixedEisensteinHondaComplete.lean) |
| **Tight Primal–Dual Enclosures of the Carneiro–Milinovich–Soundararajan Fourier Constants and Explicit Prime-Gap Consequences** | `Lean 4` (`0 sorry`) + 75-digit `mpmath.iv` bounds ($C^+(36/11)$, $C^+(4)$) | [`10.5281/zenodo.24795546`](https://doi.org/10.5281/zenodo.24795546) · [`.lean`](https://berkansal.com/proofs/FourierPrimalDualComplete.lean) |

---

## Technical Stack

- **Systems & AppSec:** C, C++, Go, TypeScript, Python, Swift, Kubernetes, Burp Suite, ASan/UBSan, static/dynamic taint analysis
- **Verification & Scientific Computing:** Lean 4 (`Mathlib`), `mpmath.iv`, `SymPy`, `PARI/GP`
