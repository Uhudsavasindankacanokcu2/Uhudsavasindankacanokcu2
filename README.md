<div align="center">
  <a href="https://berkansal.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
      <img alt="Berkan Sal — Security Researcher, EE Engineer & Formal Verification" src="./assets/banner-dark.svg" width="100%" />
    </picture>
  </a>

  <br /><br />

  <a href="https://berkansal.com/"><img src="https://img.shields.io/badge/Website-berkansal.com-0EA5E9?style=flat-square&logo=safari&logoColor=white" alt="Website" /></a>
  <a href="https://berkansal.com/cv/"><img src="https://img.shields.io/badge/ATS_CV-Online_&_PDF-10B981?style=flat-square&logo=readthedocs&logoColor=white" alt="ATS CV" /></a>
  <a href="https://berkansal.com/Berkan_Sal_CV.pdf"><img src="https://img.shields.io/badge/Resume-Download_PDF-059669?style=flat-square&logo=adobeacrobatreader&logoColor=white" alt="PDF Resume" /></a>
  <a href="https://www.linkedin.com/in/berkansal"><img src="https://img.shields.io/badge/LinkedIn-berkansal-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://orcid.org/0009-0009-5735-5367"><img src="https://img.shields.io/badge/ORCID-0009--0009--5735--5367-A6CE39?style=flat-square&logo=orcid&logoColor=white" alt="ORCID" /></a>
  <a href="https://hackerone.com/uhudsavasindankacanokcu2"><img src="https://img.shields.io/badge/HackerOne-uhudsavasindankacanokcu2-EC1075?style=flat-square&logo=hackerone&logoColor=white" alt="HackerOne" /></a>
  <a href="mailto:berkansal4545@gmail.com"><img src="https://img.shields.io/badge/Email-berkansal4545%40gmail.com-F59E0B?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
</div>

<br />

I break trust boundaries that fail silently: **C/C++ and Swift memory safety**, **multi-tenant control-plane isolation**, **delegated RBAC ceiling bypasses**, **SSRF / IPv6 / DNS rebinding validators**, and **Kubernetes admission webhooks**. Trained as an **Electrical & Electronics Engineer** in Ankara, I apply the same hardware-first rigor to formal verification in **Lean 4** (`0 sorry`), $p$-adic arithmetic geometry, analytic number theory, and mathematical physics.

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/metrics-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/metrics-light.svg" />
    <img alt="Verified Public Advisories, CERN/Zenodo DOIs, Lean 4 Proofs, Upstream PRs" src="./assets/metrics-dark.svg" width="100%" />
  </picture>
</div>

---

### Published Security Advisories

Only publicly disclosed and patched advisories are listed here. Active coordinated disclosures remain private until upstream patches ship.

| ID | Target | Severity | Class | Summary |
| :--- | :--- | :---: | :---: | :--- |
| [**`CVE-2026-62283`**](https://github.com/nezhahq/nezha/security/advisories/GHSA-q6xx-5vr8-p898)<br /><sub>`GHSA-q6xx-5vr8-p898`</sub> | [`nezhahq/nezha`](https://github.com/nezhahq/nezha) | ![CRITICAL](https://img.shields.io/badge/CRITICAL-DC2626?style=flat-square) | `CWE-639` | Cross-tenant WebSocket terminal & file-manager hijack via missing agent ownership check on stream UUID lookup (`2026-05-26`) |
| [**`CVE-2026-94609`**](https://github.com/goauthentik/authentik/security/advisories/GHSA-h6c5-mpvq-j4jc)<br /><sub>`GHSA-h6c5-mpvq-j4jc`</sub> | [`goauthentik/authentik`](https://github.com/goauthentik/authentik) | ![HIGH](https://img.shields.io/badge/HIGH-EA580C?style=flat-square) | `CWE-269` | Delegated group and user management privilege escalation to superuser across RBAC hierarchies (`2026-09-09`) |
| [**`GHSA-cq5q-r4h3-c83v`**](https://github.com/Dokploy/dokploy/security/advisories/GHSA-cq5q-r4h3-c83v) | [`Dokploy/dokploy`](https://github.com/Dokploy/dokploy) | ![HIGH](https://img.shields.io/badge/HIGH-EA580C?style=flat-square) | `CWE-918` | Custom notification webhook SSRF accepting unvalidated destination URLs & arbitrary headers (`2026-11-12`) |
| [**`CVE-2026-59812`**](https://github.com/coollabsio/coolify/security/advisories/GHSA-rj98-h55q-w69f)<br /><sub>`GHSA-rj98-h55q-w69f`</sub> | [`coollabsio/coolify`](https://github.com/coollabsio/coolify) | ![MEDIUM](https://img.shields.io/badge/MEDIUM-D97706?style=flat-square) | `CWE-918` | `SafeWebhookUrl` SSRF bypass via IPv4-mapped IPv6 (`::ffff:127.0.0.1`), ULA (`fc00::/7`), DNS rebinding & `cluster.local` (`2026-12-01`) |
| [**`CVE-2026-49993`**](https://github.com/nuxt/nuxt/security/advisories/GHSA-x6qj-4h56-5rj5)<br /><sub>`GHSA-x6qj-4h56-5rj5`</sub> | [`nuxt/nuxt`](https://github.com/nuxt/nuxt) | ![MEDIUM](https://img.shields.io/badge/MEDIUM-D97706?style=flat-square) | `CWE-346` | Dev-server same-origin bypass in `@nuxt/webpack-builder` & `@nuxt/rspack-builder` when fetch metadata headers are absent (`2026-06-02`) |

---

### Mathematics, Physics & Lean 4 Formal Verification (CERN / Zenodo)

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Paper I · Arithmetic Geometry (<code>math.NT · math.AG</code>)</strong><br />
      <sub>MSC <code>14L05, 11S31</code> · 8 pages</sub>
      <p><strong>Mixed (<i>e</i>, <i>f</i>) Eisenstein–Honda Formal Groups: Frobenius Potentials, Torsion Ramification, and Mod-<i>p</i> Ribet–Stickelberger–Serre Classification</strong></p>
      <a href="https://doi.org/10.5281/zenodo.24794953"><img src="https://img.shields.io/badge/Zenodo_DOI-10.5281%2Fzenodo.24794953-0284C7?style=flat-square" alt="Paper I DOI" /></a>
      <img src="https://img.shields.io/badge/Lean_v4.37.0--rc1-0_sorry-10B981?style=flat-square" alt="Lean 4 Verified" /><br /><br />
      <a href="https://berkansal.com/papers/paper1-eisenstein-honda-formal-groups.pdf">PDF Preprint</a> ·
      <a href="https://berkansal.com/proofs/MixedEisensteinHondaComplete.lean"><code>.lean</code> Source</a> ·
      <a href="https://berkansal.com/research/">Full Abstract</a>
    </td>
    <td width="50%" valign="top">
      <strong>Paper II · Analytic Number Theory (<code>math.NT · math.CA</code>)</strong><br />
      <sub>MSC <code>42A82, 11N05</code> · 5 pages</sub>
      <p><strong>Tight Primal–Dual Enclosures of the Carneiro–Milinovich–Soundararajan Fourier Constants and Explicit Prime-Gap Consequences</strong></p>
      <a href="https://doi.org/10.5281/zenodo.24795546"><img src="https://img.shields.io/badge/Zenodo_DOI-10.5281%2Fzenodo.24795546-0284C7?style=flat-square" alt="Paper II DOI" /></a>
      <img src="https://img.shields.io/badge/Lean_4_+_75--digit_mpmath.iv-0_sorry-10B981?style=flat-square" alt="Lean 4 Interval Verified" /><br /><br />
      <a href="https://berkansal.com/papers/paper2-primal-dual-fourier-prime-gaps.pdf">PDF Preprint</a> ·
      <a href="https://berkansal.com/proofs/FourierPrimalDualComplete.lean"><code>.lean</code> Source</a> ·
      <a href="https://berkansal.com/research/">Full Abstract</a>
    </td>
  </tr>
</table>

---

### Core Engineering & Research Stack

<p>
  <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=000000" alt="C" />
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white" alt="Swift" />
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes" />
  <img src="https://img.shields.io/badge/Lean_4-4F46E5?style=flat-square" alt="Lean 4" />
  <img src="https://img.shields.io/badge/ASan_%2F_UBSan-DC2626?style=flat-square" alt="ASan UBSan" />
  <img src="https://img.shields.io/badge/Signals_%26_EE-0D9488?style=flat-square" alt="Electrical Engineering" />
</p>

### Upstream Security Patches & Open Source

- **Formbricks** ([`formbricks/formbricks#8946`](https://github.com/formbricks/formbricks/pull/8946), **Merged**) — Retired regex/string-prefix IP checks in `validate-webhook-url.ts` in favor of strict CIDR matching (`ENG-1326` credit).
- **Google FlatBuffers** ([`google/flatbuffers#9506`](https://github.com/google/flatbuffers/pull/9506), **Open PR · Swift**) — Struct union offset bounds verification and asymmetric union vector rejection in Swift `Verifier`.
- **GKE Config Sync** ([`GoogleContainerTools/config-sync#2345`](https://github.com/GoogleContainerTools/config-sync/pull/2345), **Open PR · Go**) — Fail-closed `ResourceGroup` AdmissionReview decoding in Kubernetes validating admission webhook.
- **rynxs-agentos** ([`Uhudsavasindankacanokcu2/rynxs-agentos`](https://github.com/Uhudsavasindankacanokcu2/rynxs-agentos), **Open Source · K8s/Python**) — Policy-enforced Kubernetes sandbox runtime for isolated compute execution.

---

<div align="center">
  <sub>Open to full-time <strong>Security Engineer</strong>, <strong>Security Researcher</strong>, <strong>AppSec</strong>, and <strong>Cloud / Systems Security</strong> roles (remote or international) — <a href="https://berkansal.com/cv/">ATS CV</a> · <a href="https://www.linkedin.com/in/berkansal">LinkedIn</a> · <a href="mailto:berkansal4545@gmail.com">berkansal4545@gmail.com</a></sub>
</div>
