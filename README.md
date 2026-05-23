# 👋 mohidev-tech

**DevSecOps / platform-security engineer.** I build the boring, hardened plumbing that keeps shipping safe at speed — Kubernetes, GitOps, secrets, scanning, runtime detection, supply-chain integrity.

🛠️ **Now shipping:** a complete portfolio that demonstrates security at every layer — from the IaC that builds the cluster, through the pipeline that signs the images, the admission gate that lets them in, the mesh that secures their traffic, all the way to runtime detection for what slips past.

---

### 🚩 Flagship

**[devsecops-platform](https://github.com/mohidev-tech/devsecops-platform)** — End-to-end GitOps-driven Kubernetes platform. Terraform + Argo CD + Vault + Kyverno + Prometheus deploying a real two-service app with image scanning, secret injection, autoscaling, and 14.4× burn-rate SLO alerts. One `make secure-mode` brings it all up.

### 🛰️ Satellites — each one a different security layer

| Layer | Repo | What it proves |
|---|---|---|
| 🔍 **IaC scan** | [cspm-scanner](https://github.com/mohidev-tech/cspm-scanner) | Go CLI that scans Terraform for cloud misconfigs and **maps every finding to SOC2 / NIST / CIS**. Zero credentials. SARIF for the GitHub Security tab. |
| 🔐 **Build & sign** | [secure-supply-chain](https://github.com/mohidev-tech/secure-supply-chain) | Reference CI: gosec + govulncheck + Trivy → buildx → syft SBOM → **cosign keyless sign** → cosign attest SBOM → Kyverno verifyImages policy. SLSA mapping included. |
| 🔒 **Cluster zero-trust** | [zero-trust-k8s](https://github.com/mohidev-tech/zero-trust-k8s) | Istio STRICT mTLS + AuthorizationPolicy + 4 Gatekeeper constraints + a Go RBAC audit CLI. A `verify-zt.sh` script with 4 pass/fail assertions proves enforcement is real, not theatre. |
| 🛰️ **Runtime detection** | [runtime-detect](https://github.com/mohidev-tech/runtime-detect) | Falco eBPF + Falcosidekick + Loki + Grafana dashboard + a Go **hunt-as-code CLI**. `attack-sim.sh` trips every rule on purpose; `verify-detect.sh` proves every trip landed in Loki. |

### 🧭 Principle

> **Quality over quantity.** Five repos done well, each provable end-to-end. Every claim has a script that demonstrates it.
>
> **Local-first, cloud-fluent.** Everything runs on `kind` for $0; cloud variants exist via Terraform (`apply` → screenshot → `destroy`, ~$0.15/hour).
>
> **Security in the build, not bolted on.** Signing, scanning, admission, runtime — same workflow, different layer.
>
> **No marketing security.** If a repo says "zero trust is enforced," there's a script in `scripts/verify-*.sh` that proves it. If a checker says "no findings," there's a `testdata/bad/` directory that the checker can find findings in.

### 🔧 Stack

![Go](https://img.shields.io/badge/-Go-00ADD8?logo=go&logoColor=white)
![Kubernetes](https://img.shields.io/badge/-Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/-Terraform-7B42BC?logo=terraform&logoColor=white)
![Argo CD](https://img.shields.io/badge/-Argo%20CD-EF7B4D?logo=argo&logoColor=white)
![Vault](https://img.shields.io/badge/-Vault-000000?logo=vault&logoColor=white)
![Istio](https://img.shields.io/badge/-Istio-466BB0?logo=istio&logoColor=white)
![Falco](https://img.shields.io/badge/-Falco-00B5AD)
![Kyverno](https://img.shields.io/badge/-Kyverno-1D4ED8)
![Gatekeeper](https://img.shields.io/badge/-Gatekeeper-7B61FF)
![OPA](https://img.shields.io/badge/-OPA-7B68EE)
![Sigstore](https://img.shields.io/badge/-Sigstore-2E2E2E)
![Trivy](https://img.shields.io/badge/-Trivy-1904DA?logo=aqua&logoColor=white)
![Prometheus](https://img.shields.io/badge/-Prometheus-E6522C?logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/-Grafana-F46800?logo=grafana&logoColor=white)
![Loki](https://img.shields.io/badge/-Loki-F46800)
![eBPF](https://img.shields.io/badge/-eBPF-2D2D2D)

### 📊 The trust chain in one picture

```
   IaC scan         Build & sign        Admission             Mesh           Runtime
  ──────────       ─────────────       ───────────         ──────────       ──────────
  cspm-scanner →   secure-supply →     Kyverno /       →   Istio mTLS  →    Falco eBPF
                   chain                Gatekeeper          STRICT           +
  Terraform        cosign keyless       trusted-          AuthorizationPol  Loki SIEM
  → SARIF →        SBOM attest          registry          default-deny      + hunt CLI
  GitHub Sec
```

Each step has a repo, an ADR explaining the choice, a script that demonstrates it works, and tests.

### 📫 Contact

- LinkedIn: _(add your URL)_
- Email: _(add your email)_
