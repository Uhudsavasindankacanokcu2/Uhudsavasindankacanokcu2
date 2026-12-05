<p align="center">
  <a href="https://berkansal.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
      <img alt="Berkan Sal — Designing systems, breaking assumptions." src="./assets/header-dark.svg" width="100%" />
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://berkansal.com/"><strong>berkansal.com</strong></a>
  &nbsp;·&nbsp;
  <a href="https://berkansal.com/cv/">Curriculum Vitae</a>
  &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/berkansal">LinkedIn</a>
  &nbsp;·&nbsp;
  <a href="https://orcid.org/0009-0009-5735-5367">ORCID</a>
  &nbsp;·&nbsp;
  <a href="https://hackerone.com/uhudsavasindankacanokcu2">HackerOne</a>
  &nbsp;·&nbsp;
  <a href="mailto:berkansal4545@gmail.com">berkansal4545@gmail.com</a>
</p>

---

Electrical & Electronics Engineer and independent security researcher based in Ankara. My security work targets trust boundaries that fail silently—C/C++ network parsers, multi-tenant WebSockets, delegated RBAC hierarchies, SSRF egress validators, and Kubernetes admission controls—paired with formal verification in **Lean 4** (`0 sorry`), $p$-adic arithmetic geometry, and Fourier prime-gap bounds.

### Published Security Advisories

Publicly disclosed and patched advisories only; coordinated disclosures remain private until maintainers release fixes.

| ID | Target | Severity | Class | Summary |
| :--- | :--- | :---: | :---: | :--- |
| [**`CVE-2026-62283`**](https://github.com/nezhahq/nezha/security/advisories/GHSA-q6xx-5vr8-p898)<br /><sub>`GHSA-q6xx-5vr8-p898`</sub> | `nezhahq/nezha` | **Critical** | `CWE-639` | Cross-tenant WebSocket terminal & file-manager hijack via unverified stream UUID lookup (`2026-05-26`) |
| [**`CVE-2026-94609`**](https://github.com/goauthentik/authentik/security/advisories/GHSA-h6c5-mpvq-j4jc)<br /><sub>`GHSA-h6c5-mpvq-j4jc`</sub> | `goauthentik/authentik` | **High** | `CWE-269` | Delegated group & user management privilege escalation to superuser above RBAC clearance (`2026-09-09`) |
| [**`GHSA-cq5q-r4h3-c83v`**](https://github.com/Dokploy/dokploy/security/advisories/GHSA-cq5q-r4h3-c83v) | `Dokploy/dokploy` | **High** | `CWE-918` | Custom notification webhook SSRF accepting unvalidated URLs & arbitrary headers (`2026-11-12`) |
| [**`CVE-2026-59812`**](https://github.com/coollabsio/coolify/security/advisories/GHSA-rj98-h55q-w69f)<br /><sub>`GHSA-rj98-h55q-w69f`</sub> | `coollabsio/coolify` | Medium | `CWE-918` | `SafeWebhookUrl` SSRF bypass via IPv4-mapped IPv6, ULA, DNS rebinding & `cluster.local` (`2026-12-01`) |
| [**`CVE-2026-49993`**](https://github.com/nuxt/nuxt/security/advisories/GHSA-x6qj-4h56-5rj5)<br /><sub>`GHSA-x6qj-4h56-5rj5`</sub> | `nuxt/nuxt` | Medium | `CWE-346` | Dev-server same-origin bypass in `@nuxt/webpack-builder` & `@nuxt/rspack-builder` when fetch headers are absent (`2026-06-02`) |

### Mathematics & Formal Verification (CERN / Zenodo)

1. **Mixed (<i>e</i>, <i>f</i>) Eisenstein–Honda Formal Groups: Frobenius Potentials, Torsion Ramification, and Mod-<i>p</i> Ribet–Stickelberger–Serre Classification** (`math.NT · math.AG`)
   Permanent DOI [`10.5281/zenodo.24794953`](https://doi.org/10.5281/zenodo.24794953) · `Lean v4.37.0-rc1` (`0 sorry`) · [PDF Preprint](https://berkansal.com/papers/paper1-eisenstein-honda-formal-groups.pdf) · [`.lean` Source](https://berkansal.com/proofs/MixedEisensteinHondaComplete.lean)
2. **Tight Primal–Dual Enclosures of the Carneiro–Milinovich–Soundararajan Fourier Constants and Explicit Prime-Gap Consequences** (`math.NT · math.CA`)
   Permanent DOI [`10.5281/zenodo.24795546`](https://doi.org/10.5281/zenodo.24795546) · `Lean 4` (`0 sorry`) + 75-digit `mpmath.iv` bounds · [PDF Preprint](https://berkansal.com/papers/paper2-primal-dual-fourier-prime-gaps.pdf) · [`.lean` Source](https://berkansal.com/proofs/FourierPrimalDualComplete.lean)

### Upstream Patches & Systems

- [`formbricks/formbricks#8946`](https://github.com/formbricks/formbricks/pull/8946) *(merged)* — Strict CIDR webhook IP denylist matching (`ENG-1326`)
- [`google/flatbuffers#9506`](https://github.com/google/flatbuffers/pull/9506) — Swift struct union offset verification and mismatched vector length checks
- [`GoogleContainerTools/config-sync#2345`](https://github.com/GoogleContainerTools/config-sync/pull/2345) — Fail-closed `ResourceGroup` decoding in Kubernetes admission webhook
- [`Uhudsavasindankacanokcu2/rynxs-agentos`](https://github.com/Uhudsavasindankacanokcu2/rynxs-agentos) — Policy-enforced Kubernetes sandbox runtime for isolated compute jobs

### Technical Focus

- **Security:** Vulnerability research, coordinated disclosure (`CVE/GHSA`), RBAC/AuthZ modeling, SSRF & egress isolation, multi-tenant WebSockets
- **Systems:** `C`, `C++`, `Go`, `TypeScript`, `Python`, `Swift`, Kubernetes admission webhooks & sandboxing, `ASan/UBSan`
- **Formal & EE/Math:** Electrical & Electronics Engineering, signals & systems, `Lean 4` theorem proving (`0 sorry`), interval arithmetic (`mpmath.iv`), mathematical physics

---

<p align="center">
  <sub>Open to Security Engineer, AppSec, and Cloud / Systems Security roles (remote or international) — <a href="https://berkansal.com/cv/">Curriculum Vitae</a> · <a href="https://www.linkedin.com/in/berkansal">LinkedIn</a> · <a href="mailto:berkansal4545@gmail.com">Email</a></sub>
</p>
