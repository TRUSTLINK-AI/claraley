# ClaraLey — Multi-Jurisdiction Labor, Payroll-Tax & Social-Security MCP Plugin & Skill

Deterministic private-sector labor legislation, severance/finiquito calculators, payroll-tax concepts, social-security contributions, labor-inspection fines, and procedural deadlines across **Peru (`PE`), Spain (`ES` · BOE), Colombia (`CO`), Chile (`CL`), and Mexico (`MX`)**.

Replaces fragile web scraping / Firecrawl over official gazettes (*BOE*, *El Peruano*, *SUNAT*, *Secretaría del Senado*, *BCN LeyChile*, *DOF*), saving **~95% context tokens** while guaranteeing **SHA-256 excerpt integrity (`excerptHash`)**, **temporal validity (`vigencia_desde`)**, and a **Zero-PII input firewall**.

---

## Quick Install

### 1. Open Agent Skills (`skills.sh` — Claude Code, Cursor, Codex, Windsurf, Antigravity)
```bash
npx skills add TRUSTLINK-AI/claraley
```

### 2. Google Antigravity (`agy` CLI & IDE)
```bash
# Direct install from local clone or Marketplace once listed:
git clone https://github.com/TRUSTLINK-AI/claraley.git /tmp/claraley && agy plugin install /tmp/claraley
```

### 3. Claude Code
```text
/plugin install claraley --marketplace TRUSTLINK-AI/claraley
```
Or connect the remote Streamable HTTP MCP server directly:
```bash
claude mcp add --transport http claraley https://claraley.pe/mcp/free
```

### 4. Any MCP Client (`.mcp.json` / `mcp_config.json` / VS Code / Cursor)
- **Zero-Auth Freemium Unified Endpoint (46 tools · 5 free normative lookups/day + in-session `activate_b2b_trial`):**
  ```json
  {
    "mcpServers": {
      "claraley": {
        "type": "streamable-http",
        "url": "https://claraley.pe/mcp/free"
      }
    }
  }
  ```
- **1-Click OAuth 2.1 Endpoint (RFC 9728 + Dynamic Client Registration + PKCE S256):**
  `https://claraley.pe/mcp`

---

## Covered Jurisdictions & Normative Markdown Indexes

| Code | Country | Official Sources Collated | Agent Markdown Index |
| :--- | :--- | :--- | :--- |
| `PE` | **Perú** | El Peruano, SUNAT PLAME Tabla 22, EsSalud, ONP, SBS/AFP, SUNAFIL/TFL, NLPT | https://claraley.pe/pe/normas.md |
| `ES` | **España** | BOE consolidado (ET, LGSS/TGSS CRA, LISOS, LRJS, LIRPF, calendarios CCAA) | https://claraley.pe/es/normas.md |
| `CO` | **Colombia** | CST, Reforma Laboral Ley 2466, PILA Decreto 1990, Ley 1393, UGPP | https://claraley.pe/co/normas.md |
| `CL` | **Chile** | BCN LeyChile (Código del Trabajo, UF, Ley 21.735, AFC, Ley 40 Horas) | https://claraley.pe/cl/normas.md |
| `MX` | **México** | DOF (CPEUM art. 123, LFT, Vacaciones Dignas, IMSS/CEAV, INFONAVIT, SMG vs. UMA) | https://claraley.pe/mx/normas.md |

---

## Privacy, Zero-PII & Legal Notice

- **Advisory Only (`advisoryOnly: true`)**: Outputs are deterministic statutory references and simulations with SHA-256 source digests; they do not substitute licensed legal representation.
- **Cookie-less & Zero-PII Normative Engine**: Normative endpoints reject personal and corporate identifiers (`PII_REJECTED`).
- **Privacy Policy & RGPD Art. 28 DPA**: [Privacy Policy & RGPD](https://claraley.pe/es/privacidad-rgpd) · [DPA B2B](https://claraley.pe/es/dpa-encargo-tratamiento)
- **Official MCP Registry ID**: `pe.claraley/labor-legal`
