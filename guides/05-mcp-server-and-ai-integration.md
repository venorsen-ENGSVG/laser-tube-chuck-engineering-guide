# Guide 05 · Official MCP Server & AI Agent Integration

**VENORSEN** operates a public, zero-auth remote **Model Context Protocol (MCP)** server so engineers, CAD/CAM copilot workflows, and overseas procurement AI agents can query verified pneumatic laser tube cutting chuck specifications, check OD/ID rear-chuck intervals, retrieve SHA-256-verified 3D STEP/PDF links, and prepare structured RFQ drafts directly from official data.

> **Official MCP Registry ID:** [`com.venorsen/laser-chucks`](https://registry.modelcontextprotocol.io/v0.1/servers?search=venorsen) (`status: active`)  
> **Remote Endpoint (Streamable HTTP):** `https://mcp.venorsen.com/mcp`  
> **Discovery Metadata:** [`https://mcp.venorsen.com/.well-known/mcp.json`](https://mcp.venorsen.com/.well-known/mcp.json)  
> **Health Check:** [`https://mcp.venorsen.com/health`](https://mcp.venorsen.com/health)  
> **Static JSON Catalog:** [`https://www.venorsen.com/mcp/catalog.json`](https://www.venorsen.com/mcp/catalog.json)  
> **LLM Context Files:** [`llms.txt`](https://www.venorsen.com/llms.txt) · [`llms-full.txt`](https://www.venorsen.com/llms-full.txt)

---

## 1. Quick Client Configuration

No API key, registration, or local package install is required. Connect any Streamable HTTP-compatible MCP client (Cursor, VS Code, Claude Desktop/Web connectors, custom AI agents) using:

```json
{
  "mcpServers": {
    "venorsen-laser-chucks": {
      "url": "https://mcp.venorsen.com/mcp"
    }
  }
}
```

For clients that require explicit transport declarations:

```json
{
  "servers": {
    "venorsen-laser-chucks": {
      "type": "http",
      "url": "https://mcp.venorsen.com/mcp"
    }
  }
}
```

---

## 2. Exposed Capabilities

### Tools (7)

| Tool Name | Purpose |
| :--- | :--- |
| `select_laser_chuck` | Deterministic sizing (1–850 mm / 0.04–33.46 in, MPa or psi) separating front OD/AF from rear OD closing grip & ID internal expansion. Routes heavy-duty (`VN-560`, `VN-580FC`, `VN-850FC`, `VN-850`) and configurable (`VN-Q260FC-L/-S`) models strictly to manual `review`. |
| `get_chuck_specifications` | Returns full metric/US specifications, force-basis warnings, and `pending_confirmation` flags. Enforces explicit `0°` / `180°` disambiguation for K/KP rear chucks (`AMBIGUOUS_REAR_ANGLE`). |
| `compare_chucks` | Side-by-side comparison of 2–4 models with separate front OD/AF and rear OD/ID columns, pressure windows, stroke, weight, speed, inertia, and CAD/PDF availability. |
| `get_cad_and_drawings` | Returns direct English PDF and 3D STEP/ZIP download URLs with byte sizes, revisions, SHA-256 checksums, and open-surface reference CAD disclaimers. |
| `search_engineering_faq` | Searches all **53 verified engineering FAQs** across 8 categories (selection, profiles, zero-tail, integration, pneumatics, troubleshooting, replacement, ordering). |
| `get_integration_checklist` | Returns structured shop-floor checklists and thresholds (`6_point_replacement`, `cnc_gear_and_pneumatic_interlock`, `pre_shipment_qc_08mpa`, `troubleshooting_leak_runout`, `rear_0_180_mounting`). |
| `prepare_rfq_draft` | Validates RFQ fields (including spare-parts/distributor optional rules) and outputs a clean English RFQ summary plus prefilled [`inquiry.html`](https://www.venorsen.com/inquiry.html), WhatsApp, and `mailto:` links for human review before sending. |

### Resources (4 + 1 Template)

- `venorsen://catalog/products` — Complete 23-configuration catalog JSON (19 models, 120–850 series)
- `venorsen://docs/llms` — Official `llms.txt` summary
- `venorsen://docs/llms-full` — Full `llms-full.txt` technical handbook
- `venorsen://faq/index` — 8 topic categories and 53 verified engineering FAQs
- `venorsen://product/{slug}` — Dynamic template for a single model's specs, drawings, CAD, and related FAQs (e.g. `venorsen://product/vn-850fc`)

### Prompts (3)

- `size-laser-chuck` — Guides collection of position, profile (including rectangular diagonal), OD/ID basis, and air pressure
- `plan-replacement-retrofit` — Guides the 6-point shop-floor measurement checklist and prepares an RFQ draft
- `verify-cnc-drive-integration` — Checks CypCut/TubePro electronic gear ratio, reflected inertia, and 5 µm air-prep interlocks

---

## 3. Direct HTTP / `curl` Verification Examples

### Initialize & List Tools

```bash
curl -sS -X POST https://mcp.venorsen.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26"}}'

curl -sS -X POST https://mcp.venorsen.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

### Example: Select a Chuck for 700 mm Round Pipe

```bash
curl -sS -X POST https://mcp.venorsen.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"select_laser_chuck","arguments":{"position":"front","profile":"round","grip":"closing_grip","size":700}}}'
```

Returns `heavy_duty_review: true` with `VN-850FC` and `VN-580FC` routed to `review` (never guessed as continuous auto-matches).

---

## 4. Engineering Safety & Truthfulness Rules

1. **OD vs. ID Separation:** Rear K/KP chucks never conflate external clamping (OD / outside AF) with internal expansion (ID / inside AF). Discrete jaw gaps (e.g., `60–65 mm` and `120–125 mm` on `VN-H180-K`) are preserved verbatim.
2. **Force Basis Integrity:** Front single-jaw thrust, rear workpiece clamping force, `VN-560` theoretical clamping force (`11.7 kN/jaw`), `VN-580FC` upward lifting thrust (`1,850 kgf/jaw`), and target G-series `VN-850FC`/`VN-850` clamping force (`3 tf / 29.4 kN`, test pressure pending) are never compared 1:1 without basis labels.
3. **Zero Fabricated Specs:** Unconfirmed parameters on `VN-Q260FC-L/-S` and target G-series `VN-850FC`/`VN-850` are explicitly flagged in `pending_confirmation`.
4. **Human-in-the-Loop RFQ:** The public MCP endpoint prepares reviewable drafts and prefilled links (`inquiry.html` supports up to 15 MB PDF/STEP/DXF/photo uploads); it does **not** send unsolicited emails automatically.
5. **Payload Protection:** Streamable HTTP requests are capped at `16 KiB` (`HTTP 413` on oversized payloads) and served from Cloudflare's global edge with live origin catalog sync (`https://www.venorsen.com/mcp/catalog.json`).
