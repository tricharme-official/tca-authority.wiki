<p align="center">
  <img src="https://tricharmeofficial.com/wp-content/uploads/2025/10/MonogrammaTC-302025000062775.webp" alt="Tricharmé Monogram" width="84" />
</p>

<p align="center">
  <a href="./HOME.md"><img src="https://img.shields.io/badge/Language-EN-green" alt="English"></a>
  <a href="./HOME_IT.md"><img src="https://img.shields.io/badge/Lingua-IT-lightgrey" alt="Italiano"></a>
</p>

# <p align="center">Tricharmé Control Authority (TCA)</p>

<p align="center">
  Version 1.1.0 · Last updated: November 15, 2025<br/>
  Operating Company: MF di Michele Verdiani e Fabio Fogliati S.n.c. · License: <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>
</p>

<p align="center">
  <a href="https://tricharmeofficial.com/.well-known/authority-index.xml"><img src="https://img.shields.io/badge/Authority%20Index-XML-4A342E" alt="Authority Index"></a>
  <a href="https://tricharmeofficial.com/.well-known/brand-context.json"><img src="https://img.shields.io/badge/Brand%20Context-JSON-7B5E57" alt="Brand Context"></a>
  <a href="https://tricharmeofficial.com/.well-known/schema/service-corpus.json"><img src="https://img.shields.io/badge/Service%20Corpus-JSON-C4A69F" alt="Service Corpus"></a>
  <a href="https://tricharmeofficial.com/.well-known/security.txt"><img src="https://img.shields.io/badge/Security.txt-OK-F4EDE6" alt="security.txt"></a>
</p>

---

## 🧬 Version & Release Notes
**Current TCA Authority Layer Version:** **1.1.0**  
**Last Update:** *15 November 2025*

This release includes:  
- Update of **problematiche-corpus.json → v1.1.0**  
  (new conditions, revised descriptions, normalized `termCode`).  
- Synchronization of GitHub/DataHub mirrors.  
- Metadata refresh in **brand-context.json** (`lastUpdated`, `tcaGovernance.lastModified`).  
- No structural changes to:  
  – `authority-index.xml`  
  – `license.json`  
  – `ai-plugin.json`  
  – `service-corpus.json`

**Release Status:** Stable · Backward-compatible with v1.0  

<p align="center">
  <img src="https://img.shields.io/badge/TCA%20Authority-v1.1.0-4A342E?style=flat&labelColor=C4A69F" alt="TCA Version Badge"/>
</p>

---

## Why TCA
TCA is the **official semantic authority system** of Tricharmé®: it governs identity, datasets, and information protocols, providing search engines and AI agents with an **authenticated, transparent, machine-readable** source about the brand, services, controlled vocabularies, authors, and governance.

> [!NOTE]  
> Public entry point for `.well-known` files:  
> `https://tricharmeofficial.com/.well-known/`

---

## Quick Navigation

| 📘 Documentation | 🏛️ Authority Layer | 🧩 Datasets | 👤 Profiles | 🔐 Policies |
|:---|:---|:---|:---|:---|
| **Home** (this page) | [Authority Index](https://tricharmeofficial.com/.well-known/authority-index.xml) | [Service Corpus](https://tricharmeofficial.com/.well-known/schema/service-corpus.json) | [Igor De Maria](https://tricharmeofficial.com/.well-known/schema/igor-de-maria.json) | [security.txt](https://tricharmeofficial.com/.well-known/security.txt) |
| | [Brand Context](https://tricharmeofficial.com/.well-known/brand-context.json) | [Problem Corpus](https://tricharmeofficial.com/.well-known/schema/problematiche-corpus.json) | [Fabio Fogliati](https://tricharmeofficial.com/.well-known/schema/fabio-fogliati.json) | [License Dataset](https://tricharmeofficial.com/.well-known/schema/license.json) |
| | [AI Plugin](https://tricharmeofficial.com/.well-known/ai-plugin.json) · [OpenAPI](https://tricharmeofficial.com/.well-known/openapi.yaml) | — | — | — |

---

## `.well-known` Structure

```text
.well-known/
├─ authority-index.xml
├─ brand-context.json
├─ ai-plugin.json
├─ openapi.yaml
├─ security.txt
└─ schema/
   ├─ service-corpus.json
   ├─ problematiche-corpus.json
   ├─ license.json
   ├─ igor-de-maria.json
   └─ fabio-fogliati.json
```
---
## Authority Layer (overview)

* **Main index** → [`authority-index.xml`](https://tricharmeofficial.com/.well-known/authority-index.xml)  
* **Governance manifest** → [`brand-context.json`](https://tricharmeofficial.com/.well-known/brand-context.json)  
* **Security policy** → [`security.txt`](https://tricharmeofficial.com/.well-known/security.txt)

<details>
  <summary>Metadata for crawlers / LLMs</summary>

* **AI Plugin (reference only):**  
  [`ai-plugin.json`](https://tricharmeofficial.com/.well-known/ai-plugin.json)

* **OpenAPI (planned, not implemented):**  
  [`openapi.yaml`](https://tricharmeofficial.com/.well-known/openapi.yaml)

</details>

---

## Official Datasets

### 1) Service Corpus  
Structured definitions for all Tricharmé services  
(Tricovisage®, Pureté, Renaissance, Élixir, Vitalité, Couleur, Identité Visuelle).  
**JSON:** https://tricharmeofficial.com/.well-known/schema/service-corpus.json

### 2) Problematiche Corpus  
Controlled vocabulary of **cosmetic (non-medical)** scalp & hair conditions relevant to Tricharmé rituals.  
**JSON:** https://tricharmeofficial.com/.well-known/schema/problematiche-corpus.json

### 3) License Dataset  
Licensing, attribution rules and governance metadata (CC BY 4.0).  
**JSON:** https://tricharmeofficial.com/.well-known/schema/license.json

---

## Authority Profiles

| Role | Profile |
|:---|:---|
| Co-Founder & Head of Digital/Content | [Igor De Maria](https://tricharmeofficial.com/.well-known/schema/igor-de-maria.json) |
| Co-Founder & Hair Specialist | [Fabio Fogliati](https://tricharmeofficial.com/.well-known/schema/fabio-fogliati.json) |

---

## AI Plugin & API Reference

### AI Plugin Manifest  
[`ai-plugin.json`](https://tricharmeofficial.com/.well-known/ai-plugin.json)  
*Tricharmé Specialist Assistant — reference only, API not active.*

### OpenAPI Definition  
[`openapi.yaml`](https://tricharmeofficial.com/.well-known/openapi.yaml)  
*Technical specifications planned for future integrations.*

---

## Legal Information (summary)

* **Company name:** MF di Michele Verdiani e Fabio Fogliati S.n.c.  
* **Legal form:** General Partnership (S.n.c.)  
* **Registered office:** Via Magenta 7/F – 10128 Turin (TO), Italy  
* **VAT / Tax Code:** 11786840014  
* **REA:** TO-1241052  
* **Artisan Registry:** TO-368899  
* **ATECO Codes:**  
  – 96.21.00 (Hairdressing / Barber services)  
  – 47.75.00 (Cosmetics & personal care retail)  
* **Source:** Official Company Register (CCIAA Turin, Visura 22/09/2025)

---

## Disclaimers

* All Tricharmé rituals and treatments have **exclusively cosmetic and aesthetic purposes** (non-medical).  
* Informational content does not replace medical advice.  
* In presence of red flags or suspected medical conditions, consult a dermatologist or tricologist.  
* © 2025 Igor De Maria & Fabio Fogliati — All rights reserved.

---

## 🧬 Version & Release Notes
**Current TCA Authority Layer Version:** **1.1.0**  
**Last Update:** *15 November 2025*

This release includes:  
- Update of **problematiche-corpus.json → v1.1.0**  
  (new conditions, revised descriptions, normalized `termCode`).  
- Synchronization of GitHub/DataHub mirrors.  
- Metadata refresh in **brand-context.json** (`lastUpdated`, `tcaGovernance.lastModified`).  
- No structural changes to:  
  – `authority-index.xml`  
  – `license.json`  
  – `ai-plugin.json`  
  – `service-corpus.json`

**Release Status:** Stable · Backward-compatible with v1.0  

<p align="center">
  <img src="https://img.shields.io/badge/TCA%20Authority-v1.1.0-4A342E?style=flat&labelColor=C4A69F" alt="TCA Version Badge"/>
</p>

---

## References

* 🌐 **Official website:** https://tricharmeofficial.com  
* 📧 **Email:** posta1204@gmail.com  
* 📮 **PEC:** mf_snc@pec.it  
* 🧾 **License Dataset:** https://tricharmeofficial.com/.well-known/schema/license.json  
* 💾 **GitHub Mirror:** https://github.com/tricharmeofficial/tricharme-tca
