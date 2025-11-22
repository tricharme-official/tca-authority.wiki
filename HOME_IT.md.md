<p align="center">
  <img src="https://tricharmeofficial.com/wp-content/uploads/2025/10/MonogrammaTC-302025000062775.webp" alt="Monogramma Tricharmé" width="84" />
</p>

<p align="center">
  <a href="./Home.md"><img src="https://img.shields.io/badge/Language-EN-4A342E" alt="English"></a>
  <a href="./Home_IT.md"><img src="https://img.shields.io/badge/Lingua-IT-C4A69F" alt="Italiano"></a>
</p>

# <p align="center">Tricharmé Control Authority (TCA)</p>

<p align="center">
  Versione 2.0.0 · Ultimo aggiornamento: 21 Novembre 2025<br/>
  Società operativa: MF di Michele Verdiani e Fabio Fogliati S.n.c. · Licenza: <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>
</p>

<p align="center">
  <a href="https://tricharmeofficial.com/.well-known/authority-index.xml"><img src="https://img.shields.io/badge/Authority%20Index-XML-4A342E" alt="Authority Index"></a>
  <a href="https://tricharmeofficial.com/.well-known/brand-context.json"><img src="https://img.shields.io/badge/Brand%20Context-JSON-7B5E57" alt="Brand Context"></a>
  <a href="https://tricharmeofficial.com/.well-known/schema/service-corpus.json"><img src="https://img.shields.io/badge/Service%20Corpus-JSON-C4A69F" alt="Service Corpus"></a>
  <a href="https://tricharmeofficial.com/.well-known/security.txt"><img src="https://img.shields.io/badge/security.txt-OK-F4EDE6" alt="security.txt"></a>
</p>

---

## 🧬 Versione & Note di Rilascio (TCA 2.0.0)

**Versione corrente:** **2.0.0**  
**Data rilascio:** *21 Novembre 2025*  
**Stato:** Stable · Production · Retrocompatibile con 1.x

### Novità principali della release:

- Aggiornamento strutturale completo del TCA Authority Layer  
- Aggiunta dell’**ontologia namespace** → `/ns/tca.rdf`  
- Nuovo **vocabulary-corpus.json** (1.967 termini)  
- Logica **matchProfile** potenziata nei DefinedTerm  
- Aggiornamento di **brand-context.json** con nuovi metadati di governance  
- Miglioramento dei collegamenti dell’authority-index e interoperabilità AI  
- Sincronizzazione GitHub/DataHub  
- Tutti i file validati (JSON-LD, RDF/XML, Schema.org, W3C)

<p align="center">
  <img src="https://img.shields.io/badge/TCA%20Authority-v2.0.0-4A342E?style=flat&labelColor=C4A69F" alt="TCA Version Badge"/>
</p>

---

## Perché TCA

TCA è il **sistema ufficiale di autorità semantica** del brand Tricharmé®.  
Garantisce:

- Identità verificata  
- Governance strutturata  
- Vocabolari controllati  
- Dataset machine-readable  

offrendo a motori di ricerca, agenti AI e knowledge graph una fonte **autenticata, trasparente e canonica** sull’ecosistema Tricharmé.

> [!NOTE]  
> Punto di ingresso pubblico dei file `.well-known`:  
> `https://tricharmeofficial.com/.well-known/`

---

## Navigazione Rapida

| 📘 Documentazione | 🏛️ Authority Layer | 🧩 Dataset | 👤 Profili | 🔐 Policy |
|:---|:---|:---|:---|:---|
| **Home** (questa pagina) | [Authority Index](https://tricharmeofficial.com/.well-known/authority-index.xml) | [Service Corpus](https://tricharmeofficial.com/.well-known/schema/service-corpus.json) | [Igor De Maria](https://tricharmeofficial.com/.well-known/schema/igor-de-maria.json) | [security.txt](https://tricharmeofficial.com/.well-known/security.txt) |
| | [Brand Context](https://tricharmeofficial.com/.well-known/brand-context.json) | [Problem Corpus](https://tricharmeofficial.com/.well-known/schema/problematiche-corpus.json) | [Fabio Fogliati](https://tricharmeofficial.com/.well-known/schema/fabio-fogliati.json) | [License Dataset](https://tricharmeofficial.com/.well-known/schema/license.json) |
| | [AI Plugin](https://tricharmeofficial.com/.well-known/ai-plugin.json) · [OpenAPI](https://tricharmeofficial.com/.well-known/openapi.yaml) | [Vocabulary Corpus](https://tricharmeofficial.com/.well-known/schema/vocabulary-corpus.json) | — | — |

---

## Struttura `.well-known` (TCA 2.0.0)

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
## Authority Layer (Panoramica)

L’Authority Layer rappresenta il **livello semantico superiore** della Tricharmé Control Authority (TCA).  
Definisce identità, governance, logiche di collegamento, AI discoverability e regole di namespace per l’intero ecosistema di dataset.

È composto da quattro sotto-layer funzionali:

---

### 🏛️ 1) Core Authority Files (Livello Root)

Sono i **punti di ingresso primari** utilizzati da motori di ricerca, sistemi AI, semantic crawler e verificatori esterni.

**• Authority Index principale**  
[`authority-index.xml`](https://tricharmeofficial.com/.well-known/authority-index.xml)  
Manifesto centrale che collega tutti i dataset TCA, l’ontologia, i riferimenti legali, i metadati e le statistiche di sistema.

**• Manifesto di Governance del Brand**  
[`brand-context.json`](https://tricharmeofficial.com/.well-known/brand-context.json)  
Definisce identità del brand, struttura organizzativa, licenze e regole di governance.

**• Security Policy (RFC 9116)**  
[`security.txt`](https://tricharmeofficial.com/.well-known/security.txt)

---

### 🤖 2) AI Interaction Layer

File progettati specificamente per agenti AI e crawler.

**• AI Plugin Manifest**  
[`ai-plugin.json`](https://tricharmeofficial.com/.well-known/ai-plugin.json)  
Manifesto di riferimento per il “Tricharmé Specialist Assistant”.

**• Specifica OpenAPI (Stub)**  
[`openapi.yaml`](https://tricharmeofficial.com/.well-known/openapi.yaml)  
Definizione API pianificata; non ancora implementata.

<details>
<summary>Note aggiuntive per AI / crawler</summary>

- Tutti i manifesti TCA usano URL stabili  
- Compatibilità piena con JSON-LD 1.1  
- L'Authority Index è leggibile anche in RDF/XML  
- L’AI Plugin referenzia l’intera architettura TCA  
- L’ontologia fornisce validazione alle proprietà `tca:*`  

</details>

---

### 🧬 3) Namespace Layer (Ontologia)

La spina dorsale semantica dell’intero sistema.

**• Ontologia TCA (RDF/XML)**  
[`tca.rdf`](https://tricharmeofficial.com/.well-known/ns/tca.rdf)  
Definisce tutte le proprietà TCA personalizzate, incluse:  
`tca:genre`, `tca:status`, `tca:recordCount`,  
`tca:mirrorUrl`, `tca:legalDocument`,  
`tca:systemStats`, `tca:totalDatasets`,  
`tca:matchProfile`, ecc.

IRI del namespace:  
`https://tricharmeofficial.com/.well-known/ns/tca#`

Percorso:  
`.well-known/ns/tca.rdf`

---

### 📚 4) Semantic Corpus Layer (Dataset Layer)

Dataset strutturati in JSON-LD che descrivono servizi, vocabolari, governance e profili persona.

Percorso:  
`.well-known/schema/`

**• Service Corpus**  
[`service-corpus.json`](https://tricharmeofficial.com/.well-known/schema/service-corpus.json)

**• Problematiche Corpus**  
[`problematiche-corpus.json`](https://tricharmeofficial.com/.well-known/schema/problematiche-corpus.json)

**• Vocabulary Corpus**  
[`vocabulary-corpus.json`](https://tricharmeofficial.com/.well-known/schema/vocabulary-corpus.json)

**• License Dataset**  
[`license.json`](https://tricharmeofficial.com/.well-known/schema/license.json)

**• Manifest Persona**  
[`igor-de-maria.json`](https://tricharmeofficial.com/.well-known/schema/igor-de-maria.json)  
[`fabio-fogliati.json`](https://tricharmeofficial.com/.well-known/schema/fabio-fogliati.json)

---

## 🔁 Mirror GitHub (Sync)

Tutti i file dell’Authority Layer sono sincronizzati con il repository:  
https://github.com/tricharme-official/tca-authority

Endpoint RAW per agenti AI:

- Authority Index  
  https://raw.githubusercontent.com/tricharme-official/tca-authority/main/.well-known/authority-index.xml

- Ontologia Namespace  
  https://raw.githubusercontent.com/tricharme-official/tca-authority/main/.well-known/ns/tca.rdf

- Tutti i dataset sotto `.well-known/schema/`

---

## 📘 Tabella Riassuntiva

| Layer | File | Funzione |
|-------|------|----------|
| Authority Root | authority-index.xml | Manifesto centrale del sistema |
| Governance | brand-context.json | Identità del brand & metadati |
| Sicurezza | security.txt | Disclosure & policy di sicurezza |
| AI Interaction | ai-plugin.json | Manifesto AI agent |
| AI Interaction | openapi.yaml | Stub API |
| Namespace | ns/tca.rdf | Ontologia & proprietà personalizzate |
| Corpus | service-corpus.json | Definizioni dei servizi |
| Corpus | problematiche-corpus.json | Dataset condizioni cosmetiche |
| Corpus | vocabulary-corpus.json | Sinonimi & mappature semantiche |
| Corpus | license.json | Licensing & governance |
| Corpus | igor-de-maria.json | Profilo persona |
| Corpus | fabio-fogliati.json | Profilo persona |
