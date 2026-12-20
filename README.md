# Rod Stewart

**Cloud Platform Engineer & Architect · Kubernetes · Azure · GCP · Regulated Industries**

I build and run cloud platforms for organizations that get audited. Most recently I was Distinguished Engineer at Jenius Bank (SMBC Group), where I took the bank's Azure and GCP platform from greenfield architecture to production, through SOC 2 and OCC/FDIC examinations with zero cloud-platform findings, and finally through its full decommission in 2026. Before that I spent 18 years at Avanade embedded with enterprise clients, including AT&T, JPMorgan Chase, and ConocoPhillips.

> **Open to work (remote only).** Cloud, DevOps, and Platform Engineering roles, including platform architect and staff-level positions. Based in Houston, TX.
> [Resume](https://www.therealrodstewart.com) · [LinkedIn](https://www.linkedin.com/in/therealrodstewart) · [rodstewart@gmail.com](mailto:rodstewart@gmail.com)

## Work you can't see here

Most of my professional code lives in private repositories. The short version:

- **Kubernetes platform for a digital bank:** 22 AKS and GKE clusters running 50 microservices through Argo CD GitOps with Cilium networking, supporting over $2 billion in deposits and loans.
- **Infrastructure as code at estate scale:** owned the Terraform and CI/CD frameworks behind 21 Azure subscriptions and 75 GCP projects, cutting new-environment stand-up from up to 10 days to about 2 hours.
- **Audit-ready by default:** zero cloud-platform findings across recurring SOC 2 audits and OCC/FDIC examinations, with vulnerability remediation held to SLA (Criticals in 3 days, Highs in 5, Mediums in 7).
- **Cost discipline:** reduced monthly Azure and GCP spend by 17%, roughly $240K a year, through reservations and right-sizing.
- **Migration at AT&T:** led 6 global delivery pods that migrated 400+ applications to Azure, and built reusable Terraform modules and "jumpstart kits" that helped adopting pods deploy 35%+ faster.

## Work you can see here

### Platform engineering

- **[homelab-platform](https://github.com/rodmhgl/homelab-platform):** an Internal Developer Platform on AKS in a single mono-repo. Terraform, Argo CD, Crossplane, Gatekeeper, a Go API, a React portal, and a CLI.
- **[platform-infrastructure](https://github.com/rodmhgl/platform-infrastructure):** Terraform for AKS with Crossplane workload identity and multi-environment promotion through Terraform Cloud.
- **[platform-api](https://github.com/rodmhgl/platform-api):** a Python/FastAPI service for scaffolding and managing GitHub-based developer platform resources.

### SRE and tooling

- **[sre-alert-multi](https://github.com/rodmhgl/sre-alert-multi):** receives Prometheus/Alertmanager webhooks, analyzes alerts with AI (with multi-provider fallback), and posts the results to Discord.
- **[linkdingctl](https://github.com/rodmhgl/linkdingctl):** a Go CLI for the LinkDing self-hosted bookmark manager, built on its REST API.

- **[cloud_resume_challenge](https://github.com/rodmhgl/cloud_resume_challenge):** the code behind my online resume at [therealrodstewart.com](https://www.therealrodstewart.com), built as a Cloud Resume Challenge project.

### Teaching

- **[apiops_lab](https://github.com/rodmhgl/apiops_lab)** and **[apiops_starter_repo](https://github.com/rodmhgl/apiops_starter_repo):** lab material and starter code from a class I taught on APIOps with Azure API Management.

## Certifications

**CNCF Kubestronaut (2026):** CKA, CKAD, CKS, KCNA, KCSA

- **Linux Foundation / CNCF:** LFCS, Istio (ICA), Cilium (CCA), Kyverno (KCA), Argo (CAPA), GitOps (CGOA), Platform Engineering (CNPA), Backstage (CBA), Prometheus (PCA), OpenTelemetry (OTCA)
- **GitHub:** Advanced Security, Actions, Administration, Foundations
- **Google Cloud:** Generative AI Leader

Verify on [Credly](https://www.credly.com/users/rodney-stewart) or my [Linux Foundation profile](https://app.lfx.dev/u/RodneyStewart).

## Toolbox

| Area | Tools |
| --- | --- |
| Cloud | Azure (landing zones, CAF, Well-Architected), Google Cloud |
| Kubernetes | AKS, GKE, Helm, Kustomize, Argo CD, Cilium, Kyverno, Crossplane, Backstage |
| IaC and CI/CD | Terraform, Bicep, GitHub Actions, Azure DevOps Pipelines |
| Security | Policy as code, GitHub Advanced Security, Defender for Cloud, Key Vault, External Secrets Operator |
| Observability | Prometheus, OpenTelemetry, Grafana, Azure Monitor |
| Languages | Go, Python, Bash, PowerShell |

<!-- cool-readme:start -->
<!-- Cards by github-cool-readme: https://github.com/pedrocatalao/github-cool-readme -->
<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rodmhgl/rodmhgl/cards/summary-dark.svg">
  <img src="https://raw.githubusercontent.com/rodmhgl/rodmhgl/cards/summary-light.svg" width="400" alt="GitHub stats">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rodmhgl/rodmhgl/cards/languages-dark.svg">
  <img src="https://raw.githubusercontent.com/rodmhgl/rodmhgl/cards/languages-light.svg" width="400" alt="Most used languages">
</picture>
</p>
<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rodmhgl/rodmhgl/cards/contributions-dark.svg">
  <img src="https://raw.githubusercontent.com/rodmhgl/rodmhgl/cards/contributions-light.svg" width="400" alt="Notable contributions">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rodmhgl/rodmhgl/cards/weekly-dark.svg">
  <img src="https://raw.githubusercontent.com/rodmhgl/rodmhgl/cards/weekly-light.svg" width="400" alt="Weekly rhythm">
</picture>
</p>
<!-- cool-readme:end -->
