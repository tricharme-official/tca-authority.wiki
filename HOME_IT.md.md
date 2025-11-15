<p align="center">
  <img src="https://tricharmeofficial.com/wp-content/uploads/2025/10/MonogrammaTC-302025000062775.webp" alt="Tricharmé Monogram" width="84" />
</p>

<p align="center">
  <a href="./HOME_IT.md"><img src="https://img.shields.io/badge/Lingua-IT-green" alt="Italiano"></a>
  <a href="./HOME.md"><img src="https://img.shields.io/badge/Language-EN-lightgrey" alt="English"></a>
</p>
# <p align="center">Tricharmé Control Authority (TCA)</p>

<p align="center">
  Versione 1.0 · Ultimo aggiornamento: 8 novembre 2025<br/>
  Società operativa: MF di Michele Verdiani e Fabio Fogliati S.n.c. · Licenza: <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>
</p>

<p align="center">
  <a href="https://tricharmeofficial.com/.well-known/authority-index.xml"><img src="https://img.shields.io/badge/Authority%20Index-XML-4A342E" alt="Authority Index"></a>
  <a href="https://tricharmeofficial.com/.well-known/brand-context.json"><img src="https://img.shields.io/badge/Brand%20Context-JSON-7B5E57" alt="Brand Context"></a>
  <a href="https://tricharmeofficial.com/.well-known/schema/service-corpus.json"><img src="https://img.shields.io/badge/Service%20Corpus-JSON-C4A69F" alt="Service Corpus"></a>
  <a href="https://tricharmeofficial.com/.well-known/security.txt"><img src="https://img.shields.io/badge/Security.txt-OK-F4EDE6" alt="security.txt"></a>
</p>

---

## Perché TCA
TCA è il **sistema semantico ufficiale** di Tricharmé®: governa identità, dataset e protocolli informativi, offrendo a motori di ricerca e agenti AI una fonte **autenticata, trasparente e machine-readable** su brand, servizi, vocabolari controllati, autori e policy.

> [!NOTE]
> Punto d’ingresso pubblico dei file: `https://tricharmeofficial.com/.well-known/`

---

## Navigazione rapida
| 📘 Documentazione | 🏛️ Authority Layer | 🧩 Dataset | 👤 Profili | 🔐 Policy |
|:---|:---|:---|:---|:---|
| **Home** (questa pagina) | [Authority Index](https://tricharmeofficial.com/.well-known/authority-index.xml) | [Service Corpus](https://tricharmeofficial.com/.well-known/schema/service-corpus.json) | [Igor De Maria](https://tricharmeofficial.com/.well-known/schema/igor-de-maria.json) | [security.txt](https://tricharmeofficial.com/.well-known/security.txt) |
| | [Brand Context](https://tricharmeofficial.com/.well-known/brand-context.json) | [Problematiche Corpus](https://tricharmeofficial.com/.well-known/schema/problematiche-corpus.json) | [Fabio Fogliati](https://tricharmeofficial.com/.well-known/schema/fabio-fogliati.json) | [License Dataset](https://tricharmeofficial.com/.well-known/schema/license.json) |
| | [AI Plugin](https://tricharmeofficial.com/.well-known/ai-plugin.json) · [OpenAPI](https://tricharmeofficial.com/.well-known/openapi.yaml) | — | — | — |

---

## Struttura `.well-known`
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
* **Indice principale** → [`authority-index.xml`](https://tricharmeofficial.com/.well-known/authority-index.xml)
* **Manifesto di governance** → [`brand-context.json`](https://tricharmeofficial.com/.well-known/brand-context.json)
* **Policy di sicurezza** → [`security.txt`](https://tricharmeofficial.com/.well-known/security.txt)

<details>
  <summary>Meta per crawler/LLM</summary>

* AI Plugin (reference): [`ai-plugin.json`](https://tricharmeofficial.com/.well-known/ai-plugin.json)
* OpenAPI (stato: non implementata): [`openapi.yaml`](https://tricharmeofficial.com/.well-known/openapi.yaml)

</details>

---

## Dataset ufficiali

**1) Service Corpus**
Servizi Tricharmé (Tricovisage®, Pureté, Renaissance, Élixir, Vitalité, Couleur, Identità Visuelle).
* `JSON` • [https://tricharmeofficial.com/.well-known/schema/service-corpus.json](https://tricharmeofficial.com/.well-known/schema/service-corpus.json)

**2) Problematiche Corpus**
Vocabolario controllato delle principali **condizioni cosmetiche non mediche** trattate nei rituali Tricharmé.
* `JSON` • [https://tricharmeofficial.com/.well-known/schema/problematiche-corpus.json](https://tricharmeofficial.com/.well-known/schema/problematiche-corpus.json)

**3) License Dataset**
Licenza, attribuzione e criteri d’uso pubblico (CC BY 4.0) dei dataset TCA.
* `JSON` • [https://tricharmeofficial.com/.well-known/schema/license.json](https://tricharmeofficial.com/.well-known/schema/license.json)

---

## Profili di Autorità

| Ruolo | Profilo |
|:---|:---|
| Co-Founder & Head of Digital/Content | [Igor De Maria](https://tricharmeofficial.com/.well-known/schema/igor-de-maria.json) |
| Co-Founder & Hair Specialist | [Fabio Fogliati](https://tricharmeofficial.com/.well-known/schema/fabio-fogliati.json) |

---

## Plugin AI & API Reference

* **AI Plugin Manifest**
    [`ai-plugin.json`](https://tricharmeofficial.com/.well-known/ai-plugin.json)
    *Assistente Tricharmé Specialist – reference only, API non attive.*

* **OpenAPI Definition**
    [`openapi.yaml`](https://tricharmeofficial.com/.well-known/openapi.yaml)
    *Specifiche tecniche pianificate per integrazione futura.*

---

## Dati legali (estratto)

* **Denominazione:** MF di Michele Verdiani e Fabio Fogliati S.n.c.
* **Forma giuridica:** Società in nome collettivo
* **Sede legale:** Via Magenta 7/F – 10128 Torino (TO)
* **P.IVA / C.F.:** 11786840014
* **REA:** TO-1241052
* **Albo Artigiani:** TO-368899
* **ATECO:** 96.21.00 (Parrucchieri/Barbieri), 47.75.00 (Profumeria/Cosmetica)
* **Fonte:** Visura Ordinaria CCIAA Torino (22/09/2025)

---

## Disclaimers

* Tutti i rituali e trattamenti Tricharmé hanno **finalità esclusivamente cosmetiche ed estetiche** (non mediche).
* I contenuti informativi hanno scopo divulgativo e non sostituiscono il parere medico.
* In presenza di *red flag* o sospette patologie, rivolgersi a un medico tricologo o dermatologo qualificato.
* © 2025 Igor De Maria & Fabio Fogliati – Tutti i diritti riservati.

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



## Riferimenti

* 🌐 **Sito ufficiale:** [https://tricharmeofficial.com](https://tricharmeofficial.com)
* 📧 **Email:** [posta1204@gmail.com](mailto:posta1204@gmail.com)
* 📮 **PEC:** [mf_snc@pec.it](mailto:mf_snc@pec.it)
* 🧾 **License Dataset:** [https://tricharmeofficial.com/.well-known/schema/license.json](https://tricharmeofficial.com/.well-known/schema/license.json)
* 💾 **GitHub Mirror:** [`https://github.com/tricharmeofficial/tricharme-tca`](https://github.com/tricharmeofficial/tricharme-tca)
