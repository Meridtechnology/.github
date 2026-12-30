# Merid Technology - RhinoTenders Ecosystem

**Merid Technology** builds the **RhinoTenders** B2B procurement intelligence, **e-Procurement & e-Sourcing**, legal compliance, and AI bid-management suite for **Algeria, Africa, and international public & private markets**.

## Platform Suite

| Product | URL | Scope |
|---|---|---|
| **RhinoTenders** | https://rhinotenders.com | Public & private tender monitoring across Algeria (**BOMOP**, **BAOSEM**, **ANEP**, **marches-publics.gov.dz**, national press across 58 wilayas) and multilateral/international markets (**1.1M+ tenders**, instant AI translation in **11 languages**, 36-month Award & Competition Observatory, mobile apps on iOS & Android). |
| **RhinoTenders Sourcing** | https://rhinotenders.com/sourcing · https://sourcing.rhinotenders.com | **Algeria's dedicated B2B e-Procurement & AI e-Sourcing platform** for corporate buyers and industrial groups: AI-assisted tender specifications (cahier des charges & BOQ/BPU), private & anonymous RFQ consultations, sealed bids, reverse auctions, multi-offer AI TCO comparison, Algerian fiscal compliance checks (RC, NIF, CNAS, NIS), and **ERP Connect (cXML 1.2, Oracle Fusion/EBS, SAP, Odoo, n8n)**. |
| **RhinoBid IA** | https://bid.rhinotenders.com | AI bid-response workspace for suppliers: automated **DCE / DQE** specifications analysis under **Algerian Public Procurement Law 23-12**, Go/No-Go eligibility scoring, BPU price benchmarking, and administrative document vault. |
| **RhinoLegal** | https://legal.rhinotenders.com | Algerian legal & corporate compliance intelligence: **JORADP** official gazette (33,800+ acts, 2002-2026 FR/AR), Supreme Court rulings, DGI tax codes, **CNRC** trade register & **BOAL** legal announcements, and corporate SCF financial vigilance. |
| **RhinoPress** | https://press.rhinotenders.com | B2B economic signals, industrial news, and corporate intelligence monitoring in Algeria. |

## Open-Source Integrations, API & AI Agent Protocols (MCP)

RhinoTenders exposes native **Model Context Protocol (MCP)** Streamable HTTP endpoints (`https://mcp.rhinotenders.com/`, OAuth 2.1 + PKCE + DCR) and read-only REST APIs for ChatGPT, Claude, Cursor, VS Code, n8n, and enterprise ERPs:

- [`rhinotenders-mcp`](https://github.com/Meridtechnology/rhinotenders-mcp) - Official RhinoTenders MCP Server (Streamable HTTP & stdio bridge for Algerian & international tenders and CNRC/SCF KYB intelligence).
- [`rhinotenders-sourcing-connect`](https://github.com/Meridtechnology/rhinotenders-sourcing-connect) - Official ERP connectors (Oracle Fusion/EBS, SAP/Ivalua cXML 1.2, Odoo 16-18, On-Prem Gateway, n8n), OpenAPI 3.0.3 & Sourcing MCP Server.
- [`rhinobid-connect`](https://github.com/Meridtechnology/rhinobid-connect) - OpenAPI 3.1.0 spec, 25 ERP/CRM/GED connector guides, n8n blueprints & RhinoBid MCP Server.
- [`n8n-nodes-rhinotenders`](https://github.com/Meridtechnology/n8n-nodes-rhinotenders) - Official n8n community node for RhinoTenders Sourcing Connect ERP workflows.
- [`rhinotenders-api-examples`](https://github.com/Meridtechnology/rhinotenders-api-examples) - Official REST API examples (cURL, Python, Node.js, PHP) and Postman collection.

## Machine-Readable Discovery (GEO / AI Agents)

- `llms.txt`: https://rhinotenders.com/llms.txt · https://rhinotenders.com/llms-full.txt
- Sourcing `llms.txt`: https://sourcing.rhinotenders.com/llms.txt
- RhinoBid `llms.txt`: https://bid.rhinotenders.com/llms.txt
- RhinoLegal `llms.txt`: https://legal.rhinotenders.com/llms.txt
- MCP Server Card: https://rhinotenders.com/.well-known/mcp/server-card.json
- A2A Agent Card: https://rhinotenders.com/.well-known/agent-card.json

## Official Resources

- Website: https://rhinotenders.com
- e-Procurement & e-Sourcing: https://rhinotenders.com/sourcing
- Public Procurement Guides & Blog: https://rhinotenders.com/blog/
- Algeria Public Procurement Observatory: https://rhinotenders.com/observatoire
- API & MCP Developer Portal: https://rhinotenders.com/developers
