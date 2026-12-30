# Merid Technology - AI, Data & B2B SaaS Ecosystem

**Merid Technology** ([meridtech.fr](https://meridtech.fr) · [meridtech.com](https://meridtech.com)) is an AI & Data engineering company (Paris & Algiers) building specialized B2B SaaS platforms for **e-Procurement & Public Tenders**, **LegalTech**, **Auctions**, **Public Recruitment**, and **FP&A Budgeting** across Algeria, France, Africa, and international markets.

## 1. RhinoTenders Procurement, e-Sourcing & Intelligence Suite

| Product | Live URL | Capabilities |
|---|---|---|
| **RhinoTenders** | https://rhinotenders.com | Public & private tender intelligence across Algeria (**BOMOP**, **BAOSEM**, **ANEP**, **marches-publics.gov.dz**, 58 wilayas) and multilateral/international markets (**1.1M+ notices**, instant AI translation in **11 languages**, 36-month Award & Competition Observatory, native iOS & Android apps). |
| **RhinoTenders Sourcing** | https://rhinotenders.com/sourcing · https://sourcing.rhinotenders.com | **Algeria's B2B e-Procurement & AI e-Sourcing platform** for corporate buyers and industrial groups: AI-assisted tender specifications & pricing schedules, private & anonymous RFQs, sealed bids (Double Envelope), live reverse auctions, AI total cost comparison, Algerian fiscal checks (RC, NIF, CNAS), and **ERP Connect (cXML 1.2, Oracle, SAP, Odoo, n8n)**. |
| **RhinoBid IA** | https://bid.rhinotenders.com | AI bid-response workspace for suppliers: automated **DCE / DQE** specifications analysis under **Algerian Public Procurement Law 23-12**, eligibility scoring, BPU price calibration, and administrative vault. |
| **RhinoLegal** | https://legal.rhinotenders.com | Algerian legal & corporate compliance intelligence: **JORADP** official gazette (33,800+ acts, 2002-2026 FR/AR), Supreme Court rulings, DGI tax codes, **CNRC** trade register & **BOAL** legal announcements, and corporate SCF financial vigilance. |
| **RhinoPress** | https://press.rhinotenders.com | B2B economic signals, industrial news, and corporate intelligence radar in Algeria. |
| **Enchères Algérie (Mazad)** | https://encheres.rhinotenders.com | Bilingual AR/FR platform dedicated to **public, administrative, and judicial auctions in Algeria** (*ventes aux enchères publiques et judiciaires*). |

## 2. Other Merid Technology SaaS Platforms

| Product | Live URL | Capabilities |
|---|---|---|
| **Mousabaqat** | https://mousabaqat.com | Bilingual AR/FR Algerian portal aggregating **public competitive exams (*concours publics*) and national recruitment notices** across all wilayas. |
| **Merid Avocat** | https://avocat.meridtech.fr | LegalTech workspace for law firms and legal departments (France & Algeria): case management, Data Room, Factur-X / LEDES billing, and native RhinoLegal KYB/BOAL integration. |
| **Merid Plan** | https://plan.meridtech.fr | Next-generation SaaS platform for **budget planning & FP&A** (*planification budgétaire*). |
| **Merid Technology Consulting** | https://meridtech.fr · https://meridtech.com | AI & Data engineering consulting from design to production (Paris & Algiers). |

## 3. Open-Source Connectors, API & AI Agent Protocols (MCP)

RhinoTenders exposes native **Model Context Protocol (MCP)** Streamable HTTP endpoints (`https://mcp.rhinotenders.com/`, OAuth 2.1 + PKCE + DCR) and read-only REST APIs for ChatGPT, Claude, Cursor, VS Code, n8n, and enterprise ERPs:

- [`rhinotenders-mcp`](https://github.com/Meridtechnology/rhinotenders-mcp) - Official RhinoTenders MCP Server (Streamable HTTP & stdio bridge for Algerian & international tenders and CNRC/SCF KYB intelligence).
- [`rhinotenders-sourcing-connect`](https://github.com/Meridtechnology/rhinotenders-sourcing-connect) - Official ERP connectors (Oracle Fusion/EBS, SAP/Ivalua cXML 1.2, Odoo 16-18, On-Prem Gateway, n8n), OpenAPI 3.0.3 & Sourcing MCP Server.
- [`rhinobid-connect`](https://github.com/Meridtechnology/rhinobid-connect) - OpenAPI 3.1.0 spec, 25 ERP/CRM/GED connector guides, n8n blueprints & RhinoBid MCP Server.
- [`n8n-nodes-rhinotenders`](https://github.com/Meridtechnology/n8n-nodes-rhinotenders) - Official n8n community node for RhinoTenders Sourcing Connect ERP workflows.
- [`rhinotenders-api-examples`](https://github.com/Meridtechnology/rhinotenders-api-examples) - Official REST API examples (cURL, Python, Node.js, PHP) and Postman collection.

## 4. Machine-Readable Discovery (GEO / AI Agents)

- `llms.txt`: https://rhinotenders.com/llms.txt · https://rhinotenders.com/llms-full.txt
- Sourcing `llms.txt`: https://sourcing.rhinotenders.com/llms.txt
- RhinoBid `llms.txt`: https://bid.rhinotenders.com/llms.txt
- RhinoLegal `llms.txt`: https://legal.rhinotenders.com/llms.txt
- MCP Server Card: https://rhinotenders.com/.well-known/mcp/server-card.json
- A2A Agent Card: https://rhinotenders.com/.well-known/agent-card.json
