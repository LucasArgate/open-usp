# USP-over-MCP & WebMCP — Agent Binding Profile (`u.service:mcp-binding`)

**Language**: [🇧🇷 Português](./mcp-binding.md) | [🇺🇸 English](#1-introduction)

## 1. Introduction

The **Model Context Protocol (MCP)** and **WebMCP** standardize *how* agents discover and invoke tools. The **Universal Service Protocol (USP)** standardizes *what* the Service Economy needs to express (geography, dynamic/partial quoting, temporal inventory, field execution, and *Security-by-Design*).

This profile defines how any MCP server (or WebMCP-enabled web app) exposes Open USP-compliant contracts safely, multi-tenant, and deterministically.

---

## 2. Mapping USP Primitives → MCP Tools

| USP Primitive | Canonical MCP Tool | Kind | Default Risk | Default Mode (Unverified Agent) |
| :--- | :--- | :--- | :--- | :--- |
| `POST /usp/v1/serviceability` | `usp_check_serviceability` | Query | Low (1) | `live` |
| `GET /usp/v1/requirements/{cat}` | `usp_get_requirements` | Query | Low (1) | `live` |
| `POST /usp/v1/quote` | `usp_request_quote` | Query/Calc | Medium (5) | `live` or `dry_run` |
| `GET /usp/v1/slots` | `usp_list_slots` | Query | Low (1) | `live` |
| `POST /usp/v1/book` | `usp_book_service` | Command | High (50) | **`provisional`** (human approval) |
| `GET /usp/v1/orders/{id}/execution` | `usp_get_execution_status` | Query | Low (1) | `live` |
| `POST /usp/v1/orders/{id}/cancel` | `usp_cancel_order` | Command | Critical (100) | **`provisional`** or denied |

### Required Envelope Parameters on Write Tools
Every command tool (`usp_book_service`, `usp_cancel_order`, etc.) **MUST** accept:
- `tenant_public_id` (UUID): explicit tenant/branch scope; silent fallback to a default tenant is **forbidden**.
- `idempotency_key` (string): deterministic key preventing duplicate side effects during LLM retries.
- `execution_mode` (`"dry_run" | "provisional" | "live"`): if omitted by a low-trust agent, the server **MUST** automatically downgrade to `"provisional"` or `"dry_run"`.

---

## 3. Mandatory Security Controls for MCP Binding

Based on real-world production agent deployments, `USP-over-MCP` implementations **MUST** enforce:

1. **Deny-by-Default Discovery (`tools/list`) & Execution (`tools/call`):**
   - Tools without an explicit role/permission policy **MUST NOT** appear in `tools/list` or execute in `tools/call`.
   - Explicit role progression (`anonymous` → `customer` → `operator` → `tenant_admin`), strictly blocking operational field roles (`field_technician`) from commercial/administrative tools.
2. **OAuth 2.1 + PKCE `S256` + Single-Use Auth Codes:**
   - Streamable HTTP MCP servers **MUST** require PKCE `S256`, strict `redirect_uri` allowlisting (blocking `javascript:`, `data:`, etc.), explicit user consent, and single-use authorization codes.
   - `Mcp-Session-Id` **MUST** remain bound to the authenticated user/agent identity.
3. **Destination Scoping (Anti-Exfiltration against Prompt Injection):**
   - If the MCP server exposes outbound communication tools (e.g., sending a quote via WhatsApp/email), the tool **MUST** restrict recipients to existing, authorized contacts/conversations within the session's tenant — preventing prompt injection from exfiltrating data to arbitrary external targets.
4. **Hard Lock & Budget Ledger:**
   - High-cost/high-risk tool execution must consult the tenant's *Risk/Monetary Budget Ledger*; when the *Kill Switch* (`hard_lock`) is active, all command tools return `u.core:SERVICE_LOCKED`.

---

## 4. Separation Rule: Structured Facts vs. Natural Language

A common failure mode when connecting ERPs/service backends to AI agents is returning rigid, scripted prose in tool responses expecting the agent to parrot it — resulting in robotic UX that ignores channel context (WhatsApp, voice, web chat).

**Normative Profile Rule:**
- USP tool responses **MUST** return **structured facts, explicit statuses, and constraints** (e.g. `status: "PARTIAL_QUOTE"`, `priced_items`, `pending_items`, `candidates`, `policy_constraints`).
- Any `message` field serves only as a technical fallback or audit note, never as a mandatory script for verbatim repetition.
- Natural, channel-appropriate phrasing belongs to the consuming agent (or the harness's persona/skills layer).

---

## 5. MCP Manifest Example

See a complete sanitized example in [`examples/advanced/mcp-tool-manifest.json`](../examples/advanced/mcp-tool-manifest.json).

---

**Version**: 0.2.0-draft  
**Namespace**: `u.service:mcp-binding`  
**Português**: [Binding USP-over-MCP & WebMCP](./mcp-binding.md)
