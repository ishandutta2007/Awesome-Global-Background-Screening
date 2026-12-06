# Awesome-Global-Background-Screening

# Awesome-Global-Background-Screening
> Top Global Background Screening (Opensource) 🌟 Star if you like it! 🌟

A curated list of leading commercial background screening platforms and the open-source tools that can serve as building blocks for self-hosted, privacy-first alternatives. The primary focus is on **open-source** identity verification, employment screening, and risk decisioning infrastructure.

## Contents
- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Open-Source Frameworks & Libraries](#open-source-frameworks--libraries)
- [Open-Source Self-Hosted Platforms](#open-source-self-hosted-platforms)
- [Related Open-Source Building Blocks](#related-open-source-building-blocks)
- [Contributing](#contributing)

---

## SaaS / Hosted Platforms

*Commercial cloud-based background screening and identity verification providers.*

- **Deel Background Checks** – Global background check integration within the Deel HR platform, covering identity, employment, and criminal checks across multiple countries.
- **Checkr** – Technology-driven employment background screening platform with a REST API for criminal, identity, employment, and education verification [citation:9].
- **Sterling** – Global background screening and identity verification services for enterprises, covering criminal records, employment, education, and drug testing.
- **HireRight** – One of the largest global background screening providers, offering employment, education, criminal, and compliance screening across 200+ countries.
- **Certn** – Modern background screening platform with a focus on speed and candidate experience, covering criminal, identity, and employment checks.
- **Onfido** – Identity verification platform using document and biometric checks, widely used for KYC and onboarding workflows.
- **Veriff** – Identity verification SaaS with document authentication, facial comparison, and liveness detection.
- **Zinc** – UK-founded background checking platform automating pre-employment screening, criminal records across 195 countries, and reference verification [citation:9].
- **GoodHire** – FCRA-compliant employment background check platform aimed at SMBs, offering criminal, identity, employment, and reference screening with candidate consent workflows [citation:9].
- **First Advantage** – Global background screening and verification provider covering employment, criminal, education, and healthcare screening.

---

## Open-Source Frameworks & Libraries

*Libraries and frameworks that provide the computational primitives for building self-hosted screening and verification workflows.*

- **Idenqa** – Apache-2.0 open-source identity-verification core. Self-hosted and provider-neutral, with evidence collection, deterministic policy evaluation, explainable decisions, and audit trails. Pre-release but includes working self-hosted deployment examples [citation:2].  
  `https://github.com/Mujhtech/idenqa`

- **Ununseptium** – Enterprise-grade Python library for KYC automation and AML monitoring. Includes identity verification, document processing, sanctions screening, entity resolution, and audit subsystems. Apache-2.0 licensed [citation:3].  
  `https://github.com/olaflaitinen/ununseptium`

- **TruthHire** – API-first employment-fraud screening service with a deterministic timeline-impossibility engine and pluggable OSINT signal layer. Advisory, human-in-the-loop design. MIT licensed [citation:4][citation:11][citation:14].  
  `https://github.com/javvadivijayprasad/TruthHire`

- **Jobchain** – Verifiable employment credentials using W3C Verifiable Credentials and Ed25519 signatures. Employers sign employment records; anyone can verify via DNS-hosted public keys. No blockchain, no platform. MIT licensed [citation:6].  
  `https://github.com/ducks/jobchain`

---

## Open-Source Self-Hosted Platforms

*Complete or near-complete platforms designed to be self-hosted as alternatives to commercial screening infrastructure.*

- **Ballerine** – Open-source infrastructure for identity and risk management. Provides KYC/KYB UI flows, case management dashboard, provider integrations, and a rule engine for decisioning. Designed to be modular, white-label, and vendor-agnostic [citation:13].  
  `https://github.com/ballerine-io/ballerine`

- **SpiderFoot** – Open-source OSINT automation platform. While broader than background screening alone, it is a foundational tool for gathering publicly available intelligence and has been studied as a basis for GDPR-compliant background checking tools in academic research [citation:1].  
  `https://github.com/smicallef/spiderfoot`

---

## Related Open-Source Building Blocks

*Tools that address specific components of background screening, such as document capture, identity verification UI, or candidate screening, without being full screening platforms.*

- **django-camera-kit** – Django package providing document scanning and KYC face verification widgets. Adds live edge detection, selfie/ID face matching, and liveness challenges to existing Django forms. MIT licensed [citation:8].  
  `https://pypi.org/project/django-camera-kit/`

- **CandiSift** – Self-hostable AI resume screening and ATS with CV parsing, hard filters, and bias-audited ranking. Privacy-first, offline-capable. Hexagonal architecture, FastAPI [citation:5].  
  `https://github.com/confused-ai/candisift`

---

## Contributing

Contributions are welcome! If you know of an open-source background screening tool, identity verification core, or self-hosted risk decisioning platform that should be included, please open a pull request.

**Guidelines:**
- Open-source tools are prioritized.
- Include a brief description and the repository or package link.
- Ensure the tool is actively maintained or has meaningful working code.

---

🌟 **Star this repo if you find it useful!** 🌟
