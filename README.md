# 👋 mohidev-tech

**DevSecOps / platform-security engineer.** I build the boring, hardened plumbing that keeps shipping safe at speed — Kubernetes, GitOps, secrets, scanning, runtime detection, supply-chain integrity.

🛠️ Currently building: a **GitOps-driven, security-hardened Kubernetes platform** — Terraform + Argo CD + Vault + Trivy + Prometheus, deploying a real multi-service app with image scanning, secret injection, autoscaling, and SLO-based alerting.

---

### 🚩 Flagship

**[devsecops-platform](https://github.com/mohidev-tech/devsecops-platform)** — End-to-end DevSecOps platform. Terraform provisions the cluster, Argo CD does GitOps, Vault manages secrets, Trivy gates the pipeline, Prometheus/Grafana drives SLOs. One repo, one story: how a platform-security team ships software.

### 🛰️ Satellites

| Repo | What it proves |
|---|---|
| **[cspm-scanner](https://github.com/mohidev-tech/cspm-scanner)** | Go CLI that scans cloud + IaC for misconfigurations, maps findings to SOC2 / NIST / CIS via OPA/Rego policies |
| **[secure-supply-chain](https://github.com/mohidev-tech/secure-supply-chain)** | Reference CI/CD with SAST/DAST/SCA, Sigstore/Cosign image signing, SBOM generation, admission control rejecting unsigned images |
| **[zero-trust-k8s](https://github.com/mohidev-tech/zero-trust-k8s)** | Cluster zero-trust lab: Istio mTLS, OPA Gatekeeper admission policies, Vault-backed identity-based secrets |
| **[runtime-detect](https://github.com/mohidev-tech/runtime-detect)** | Kubernetes runtime threat detection with Falco/eBPF, custom rules, events piped into a queryable SIEM backend |

### 🔧 Stack

![Go](https://img.shields.io/badge/-Go-00ADD8?logo=go&logoColor=white)
![Kubernetes](https://img.shields.io/badge/-Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/-Terraform-7B42BC?logo=terraform&logoColor=white)
![Argo CD](https://img.shields.io/badge/-Argo%20CD-EF7B4D?logo=argo&logoColor=white)
![Vault](https://img.shields.io/badge/-Vault-000000?logo=vault&logoColor=white)
![Trivy](https://img.shields.io/badge/-Trivy-1904DA?logo=aqua&logoColor=white)
![Falco](https://img.shields.io/badge/-Falco-00B5AD)
![OPA](https://img.shields.io/badge/-OPA-7B68EE)
![Sigstore](https://img.shields.io/badge/-Sigstore-2E2E2E)

### 🧭 Principle

> Quality over quantity. Local-first (`kind`/`k3d` + Docker Compose), cloud-fluent (one short-lived, Terraformed env per project — `apply`, screenshot, `destroy`). Cost story up front. Security in the build, not bolted on.

### 📫 Contact

- LinkedIn: _(add your URL)_
- Email: _(add your email)_
