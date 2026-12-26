<p align="center">
  <a href="https://berkansal.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
      <img alt="Berkan Sal — Freedom is just an illusion, thats my conclusion" src="./assets/header-dark.svg" width="100%" />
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
| [**`GHSA-4mhq-wpmx-f3h2`**](https://github.com/envoyproxy/gateway/security/advisories/GHSA-4mhq-wpmx-f3h2) | `envoyproxy/gateway` | **High** | `CWE-178` | Dynamic Forward Proxy loopback RBAC bypass via uppercase or trailing-dot hostnames (`2026-12-16`) |
| [**`CVE-2026-94609`**](https://github.com/goauthentik/authentik/security/advisories/GHSA-h6c5-mpvq-j4jc)<br /><sub>`GHSA-h6c5-mpvq-j4jc`</sub> | `goauthentik/authentik` | **High** | `CWE-269` | Delegated group & user management privilege escalation to superuser above RBAC clearance (`2026-09-09`) |
| [**`GHSA-g2j2-cwr8-7p65`**](https://github.com/kedacore/keda/security/advisories/GHSA-g2j2-cwr8-7p65) | `kedacore/keda` | **High** | `CWE-73` | Arbitrary file read on the KEDA operator pod via MySQL scaler `allowAllFiles` parameter (`2026-12-16`) |
| [**`GHSA-cq5q-r4h3-c83v`**](https://github.com/Dokploy/dokploy/security/advisories/GHSA-cq5q-r4h3-c83v) | `Dokploy/dokploy` | **High** | `CWE-918` | Custom notification webhook SSRF accepting unvalidated URLs & arbitrary headers (`2026-11-12`) |
| [**`GHSA-88xg-ghwr-26cr`**](https://github.com/gitroomhq/postiz-app/security/advisories/GHSA-88xg-ghwr-26cr) | `gitroomhq/postiz-app` | Medium | `CWE-918` | SSRF egress filter bypass via IPv4-in-IPv6 mapped and compatible addresses (`2026-12-10`) |
| [**`CVE-2026-59812`**](https://github.com/coollabsio/coolify/security/advisories/GHSA-rj98-h55q-w69f)<br /><sub>`GHSA-rj98-h55q-w69f`</sub> | `coollabsio/coolify` | Medium | `CWE-918` | `SafeWebhookUrl` SSRF bypass via IPv4-mapped IPv6, ULA, DNS rebinding & `cluster.local` (`2026-12-01`) |
| [**`CVE-2026-49993`**](https://github.com/nuxt/nuxt/security/advisories/GHSA-x6qj-4h56-5rj5)<br /><sub>`GHSA-x6qj-4h56-5rj5`</sub> | `nuxt/nuxt` | Medium | `CWE-346` | Dev-server same-origin bypass in `@nuxt/webpack-builder` & `@nuxt/rspack-builder` when fetch headers are absent (`2026-06-02`) |

### Mathematics & Formal Verification (CERN / Zenodo)

1. **Mixed (<i>e</i>, <i>f</i>) Eisenstein–Honda Formal Groups: Frobenius Potentials, Torsion Ramification, and Mod-<i>p</i> Ribet–Stickelberger–Serre Classification** (`math.NT · math.AG`)
   Permanent DOI [`10.5281/zenodo.24794953`](https://doi.org/10.5281/zenodo.24794953) · `Lean v4.37.0-rc1` (`0 sorry`) · [PDF Preprint](https://berkansal.com/papers/paper1-eisenstein-honda-formal-groups.pdf) · [`.lean` Source](https://berkansal.com/proofs/MixedEisensteinHondaComplete.lean)
2. **Tight Primal–Dual Enclosures of the Carneiro–Milinovich–Soundararajan Fourier Constants and Explicit Prime-Gap Consequences** (`math.NT · math.CA`)
   Permanent DOI [`10.5281/zenodo.24795546`](https://doi.org/10.5281/zenodo.24795546) · `Lean 4` (`0 sorry`) + 75-digit `mpmath.iv` bounds · [PDF Preprint](https://berkansal.com/papers/paper2-primal-dual-fourier-prime-gaps.pdf) · [`.lean` Source](https://berkansal.com/proofs/FourierPrimalDualComplete.lean)

### Upstream Patches & Open-Source Systems

- [`axboe/liburing#1702`](https://github.com/axboe/liburing/pull/1702) *(merged)* — Reject signed overflow in `io_uring_get_sqe()` and ring-size bounds
- [`kamailio/kamailio#5248`](https://github.com/kamailio/kamailio/pull/5248) *(merged)* — Bounds-checked SIP parser hardening
- [`formbricks/formbricks#8946`](https://github.com/formbricks/formbricks/pull/8946) *(merged)* — Strict CIDR webhook IP denylist matching (`ENG-1326`)
- [`google/flatbuffers#9506`](https://github.com/google/flatbuffers/pull/9506) — Swift struct union offset verification and mismatched vector length checks
- [`GoogleContainerTools/config-sync#2345`](https://github.com/GoogleContainerTools/config-sync/pull/2345) — Fail-closed `ResourceGroup` decoding in Kubernetes admission webhook
- Zero-dependency local-first CLI & MCP suite: [`pdfsurgeon`](https://github.com/Uhudsavasindankacanokcu2/pdfsurgeon) · [`citeproof`](https://github.com/Uhudsavasindankacanokcu2/citeproof) · [`briefmap`](https://github.com/Uhudsavasindankacanokcu2/briefmap) · [`undrift`](https://github.com/Uhudsavasindankacanokcu2/undrift) · [`unskill`](https://github.com/Uhudsavasindankacanokcu2/unskill) · [`unpipe`](https://github.com/Uhudsavasindankacanokcu2/unpipe) · [`unleak`](https://github.com/Uhudsavasindankacanokcu2/unleak) · [`reproof`](https://github.com/Uhudsavasindankacanokcu2/reproof) · [`unhack`](https://github.com/Uhudsavasindankacanokcu2/unhack) · [`unphone`](https://github.com/Uhudsavasindankacanokcu2/unphone) · [`airghost`](https://github.com/Uhudsavasindankacanokcu2/airghost) · [`rynxs-agentos`](https://github.com/Uhudsavasindankacanokcu2/rynxs-agentos)

### Technical Focus

- **Security:** Vulnerability research, coordinated disclosure (`CVE/GHSA`), RBAC/AuthZ modeling, SSRF & egress isolation, multi-tenant WebSockets
- **Systems:** `C`, `C++`, `Go`, `TypeScript`, `Python`, `Swift`, Kubernetes admission webhooks & sandboxing, `ASan/UBSan`
- **Formal & EE/Math:** Electrical & Electronics Engineering, signals & systems, `Lean 4` theorem proving (`0 sorry`), interval arithmetic (`mpmath.iv`), mathematical physics

---

<p align="center">
  <sub>Open to Security Engineer, AppSec, and Cloud / Systems Security roles (remote or international) — <a href="https://berkansal.com/cv/">Curriculum Vitae</a> · <a href="https://www.linkedin.com/in/berkansal">LinkedIn</a> · <a href="mailto:berkansal4545@gmail.com">Email</a></sub>
</p>
