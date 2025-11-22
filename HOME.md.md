<p align="center">
  <img src="https://tricharmeofficial.com/wp-content/uploads/2025/10/MonogrammaTC-302025000062775.webp" alt="Tricharmé Monogram" width="84" />
</p>

<p align="center">
  <a href="./Home.md"><img src="https://img.shields.io/badge/Language-EN-4A342E" alt="English"></a>
  <a href="./Home_IT.md"><img src="https://img.shields.io/badge/Lingua-IT-C4A69F" alt="Italiano"></a>
</p>

# <p align="center">Tricharmé Control Authority (TCA)</p>

<p align="center">
  Version 2.0.0 · Last updated: November 21, 2025<br/>
  Operating Company: MF di Michele Verdiani e Fabio Fogliati S.n.c. · License: <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>
</p>

<p align="center">
  <a href="https://tricharmeofficial.com/.well-known/authority-index.xml"><img src="https://img.shields.io/badge/Authority%20Index-XML-4A342E" alt="Authority Index"></a>
  <a href="https://tricharmeofficial.com/.well-known/brand-context.json"><img src="https://img.shields.io/badge/Brand%20Context-JSON-7B5E57" alt="Brand Context"></a>
  <a href="https://tricharmeofficial.com/.well-known/schema/service-corpus.json"><img src="https://img.shields.io/badge/Service%20Corpus-JSON-C4A69F" alt="Service Corpus"></a>
  <a href="https://tricharmeofficial.com/.well-known/security.txt"><img src="https://img.shields.io/badge/security.txt-OK-F4EDE6" alt="security.txt"></a>
</p>

---

## 🧬 Version & Release Notes (TCA 2.0.0)

**Current Version:** **2.0.0**  
**Release Date:** *21 November 2025*  
**Status:** Stable · Production · Backward-compatible with 1.x

### Highlights of this release:

- Complete structural update of the TCA Authority Layer  
- Addition of **namespace ontology** → `/ns/tca.rdf`  
- New **vocabulary-corpus.json** (1,967 terms)  
- Reinforced **matchProfile** logic inside DefinedTerms  
- Updated **brand-context.json** and governance metadata  
- Stronger authority-index linking and AI interoperability  
- Synchronized GitHub/DataHub mirrors  
- All files validated (JSON-LD, RDF/XML, Schema.org, W3C)

<p align="center">
  <img src="https://img.shields.io/badge/TCA%20Authority-v2.0.0-4A342E?style=flat&labelColor=C4A69F" alt="TCA Version Badge"/>
</p>

---

## Why TCA

TCA is the **official semantic authority system** of Tricharmé®.  
It provides:

- Verified identity  
- Structured governance  
- Controlled vocabularies  
- Machine-readable datasets  

ensuring that search engines, AI agents, and knowledge graph systems have a **trusted, canonical and transparent source** to interpret the Tricharmé brand.

> [!NOTE]  
> Public entry point for `.well-known` files:  
> `https://tricharmeofficial.com/.well-known/`

---

## Quick Navigation

| 📘 Documentation | 🏛️ Authority Layer | 🧩 Datasets | 👤 Profiles | 🔐 Policies |
|:---|:---|:---|:---|:---|
| **Home** (this page) | [Authority Index](https://tricharmeofficial.com/.well-known/authority-index.xml) | [Service Corpus](https://tricharmeofficial.com/.well-known/schema/service-corpus.json) | [Igor De Maria](https://tricharmeofficial.com/.well-known/schema/igor-de-maria.json) | [security.txt](https://tricharmeofficial.com/.well-known/security.txt) |
| | [Brand Context](https://tricharmeofficial.com/.well-known/brand-context.json) | [Problem Corpus](https://tricharmeofficial.com/.well-known/schema/problematiche-corpus.json) | [Fabio Fogliati](https://tricharmeofficial.com/.well-known/schema/fabio-fogliati.json) | [License Dataset](https://tricharmeofficial.com/.well-known/schema/license.json) |
| | [AI Plugin](https://tricharmeofficial.com/.well-known/ai-plugin.json) · [OpenAPI](https://tricharmeofficial.com/.well-known/openapi.yaml) | [Vocabulary Corpus](https://tricharmeofficial.com/.well-known/schema/vocabulary-corpus.json) | — | — |

---

## `.well-known` Structure (TCA 2.0.0)

```text
.well-known/
├─ authority-index.xml
├─ brand-context.json
├─ ai-plugin.json
├─ openapi.yaml
├─ security.txt
├─ ns/
│   └─ tca.rdf
└─ schema/
    ├─ service-corpus.json
    ├─ problematiche-corpus.json
    ├─ vocabulary-corpus.json
    ├─ license.json
    ├─ igor-de-maria.json
    └─ fabio-fogliati.json
```
---
## Authority Layer (Overview)

The Authority Layer represents the **top semantic level** of the Tricharmé Control Authority (TCA).  
It defines identity, governance, linking logic, AI discoverability, and namespace rules for the entire dataset ecosystem.

It is composed of four functional sub-layers:

---

### 🏛️ 1) Core Authority Files (Root Layer)

These are the **primary entry points** consumed by search engines, AI systems, semantic crawlers, and external verifiers.

**• Main Authority Index**  
[`authority-index.xml`](https://tricharmeofficial.com/.well-known/authority-index.xml)  
Central manifest linking all TCA datasets, ontology, legal references, metadata, and system statistics.

**• Brand Governance Manifest**  
[`brand-context.json`](https://tricharmeofficial.com/.well-known/brand-context.json)  
Defines brand identity, organizational data, licensing, and governance rules.

**• Security Policy (RFC 9116)**  
[`security.txt`](https://tricharmeofficial.com/.well-known/security.txt)

---

### 🤖 2) AI Interaction Layer

Files designed specifically for AI agents and crawlers.

**• AI Plugin Manifest**  
[`ai-plugin.json`](https://tricharmeofficial.com/.well-known/ai-plugin.json)  
Reference manifest for the “Tricharmé Specialist Assistant”.

**• OpenAPI Specification (Stub)**  
[`openapi.yaml`](https://tricharmeofficial.com/.well-known/openapi.yaml)  
Planned API definition; not yet implemented.

<details>
<summary>Additional AI / crawler notes</summary>

- All TCA manifests use stable URLs  
- JSON-LD 1.1 compliant  
- Authority Index is machine-readable via RDF/XML  
- AI Plugin references all TCA datasets  
- Namespace ontology provides validation for `tca:*` properties  

</details>

---

### 🧬 3) Namespace Layer (Ontology)

The semantic backbone of the entire system.

**• TCA Ontology (RDF/XML)**  
[`tca.rdf`](https://tricharmeofficial.com/.well-known/ns/tca.rdf)  
Defines all custom TCA properties such as:  
`tca:genre`, `tca:status`, `tca:recordCount`,  
`tca:mirrorUrl`, `tca:legalDocument`,  
`tca:systemStats`, `tca:totalDatasets`,  
`tca:matchProfile`, etc.

Namespace IRI:  
`https://tricharmeofficial.com/.well-known/ns/tca#`

Path:  
`.well-known/ns/tca.rdf`

---

### 📚 4) Semantic Corpus Layer (Dataset Layer)

Structured JSON-LD datasets describing services, vocabularies, governance, and personas.

Located under:  
`.well-known/schema/`

**• Service Corpus**  
[`service-corpus.json`](https://tricharmeofficial.com/.well-known/schema/service-corpus.json)

**• Problematiche Corpus**  
[`problematiche-corpus.json`](https://tricharmeofficial.com/.well-known/schema/problematiche-corpus.json)

**• Vocabulary Corpus**  
[`vocabulary-corpus.json`](https://tricharmeofficial.com/.well-known/schema/vocabulary-corpus.json)

**• License Dataset**  
[`license.json`](https://tricharmeofficial.com/.well-known/schema/license.json)

**• Persona Manifests**  
[`igor-de-maria.json`](https://tricharmeofficial.com/.well-known/schema/igor-de-maria.json)  
[`fabio-fogliati.json`](https://tricharmeofficial.com/.well-known/schema/fabio-fogliati.json)

---

## 🔁 GitHub Mirrors (Sync)

All Authority Layer files are mirrored at:  
https://github.com/tricharme-official/tca-authority

RAW endpoints for AI crawlers:

- Authority Index  
  https://raw.githubusercontent.com/tricharme-official/tca-authority/main/.well-known/authority-index.xml

- Namespace Ontology  
  https://raw.githubusercontent.com/tricharme-official/tca-authority/main/.well-known/ns/tca.rdf

- All datasets under `.well-known/schema/`

---

## 📘 Summary Table

| Layer | File | Purpose |
|-------|------|---------|
| Authority Root | authority-index.xml | Central system manifest |
| Governance | brand-context.json | Brand identity & metadata |
| Security | security.txt | Disclosure & security policy |
| AI Interaction | ai-plugin.json | AI agent manifest |
| AI Interaction | openapi.yaml | API stub |
| Namespace | ns/tca.rdf | Ontology & custom properties |
| Corpus | service-corpus.json | Service definitions |
| Corpus | problematiche-corpus.json | Cosmetic issues dataset |
| Corpus | vocabulary-corpus.json | Synonyms & semantic mapping |
| Corpus | license.json | Licensing & governance |
| Corpus | igor-de-maria.json | Persona data |
| Corpus | fabio-fogliati.json | Persona data |
