# USP-over-MCP & WebMCP — Profile de Binding para Agentes (`u.service:mcp-binding`)

**Language**: [🇧🇷 Português](#1-introdução) | [🇺🇸 English](./mcp-binding.en.md)

## 1. Introdução

O **Model Context Protocol (MCP)** e o **WebMCP** padronizam *como* agentes descobrem e invocam ferramentas (*tools*). O **Universal Service Protocol (USP)** padroniza *o que* a Economia de Serviços precisa expressar (geografia, cotação dinâmica/parcial, disponibilidade temporal, execução em campo e *Security-by-Design*).

Este profile define como qualquer servidor MCP (ou página WebMCP) expõe contratos compatíveis com Open USP de forma segura, multi-tenant e determinística.

---

## 2. Mapeamento de Primitivos USP → MCP Tools

| Primitivo USP | MCP Tool Canônica | Tipo | Risco Padrão | Modo Padrão (Agente Não Verificado) |
| :--- | :--- | :--- | :--- | :--- |
| `POST /usp/v1/serviceability` | `usp_check_serviceability` | Query | Baixo (1) | `live` |
| `GET /usp/v1/requirements/{cat}` | `usp_get_requirements` | Query | Baixo (1) | `live` |
| `POST /usp/v1/quote` | `usp_request_quote` | Query/Calc | Médio (5) | `live` ou `dry_run` |
| `GET /usp/v1/slots` | `usp_list_slots` | Query | Baixo (1) | `live` |
| `POST /usp/v1/book` | `usp_book_service` | Command | Alto (50) | **`provisional`** (aprovação humana) |
| `GET /usp/v1/orders/{id}/execution` | `usp_get_execution_status` | Query | Baixo (1) | `live` |
| `POST /usp/v1/orders/{id}/cancel` | `usp_cancel_order` | Command | Crítico (100) | **`provisional`** ou negado |

### Parâmetros Obrigatórios de Envelope em Tools de Escrita
Toda tool de comando (`usp_book_service`, `usp_cancel_order`, etc.) **DEVE** aceitar:
- `tenant_public_id` (UUID): escopo explícito de unidade/loja; **proibido** fallback silencioso para tenant padrão.
- `idempotency_key` (string): chave determinística para impedir duplicação em retries de LLM.
- `execution_mode` (`"dry_run" | "provisional" | "live"`): se omitido por agente de baixa confiança, o servidor **DEVE** rebaixar automaticamente para `"provisional"` ou `"dry_run"`.

---

## 3. Segurança Obrigatória no Binding MCP

Baseado em incidentes reais de operação agêntica em produção, implementações `USP-over-MCP` **DEVEM** aplicar:

1. **Deny-by-Default na Descoberta (`tools/list`) e Execução (`tools/call`):**
   - Ferramentas sem política explícita de papel/permissão **NÃO PODEM** aparecer no `tools/list` nem executar no `tools/call`.
   - Progressão explícita por papel (`anonymous` → `customer` → `operator` → `tenant_admin`), com bloqueio estrito de papéis de campo (`field_technician`) em tools comerciais/administrativas.
2. **OAuth 2.1 + PKCE `S256` + Código de Uso Único:**
   - Servidores MCP expostos via HTTP Streamable **DEVEM** exigir PKCE `S256`, *allowlist* estrita de `redirect_uri` (bloqueando `javascript:`, `data:`, etc.), consentimento explícito do usuário e códigos OAuth de uso único.
   - `Mcp-Session-Id` **DEVE** permanecer vinculado ao identificador do usuário/agente autenticado.
3. **Destination Scoping (Anti-Exfiltração por Prompt Injection):**
   - Se o servidor MCP expõe tools de comunicação ou efeito externo (ex.: envio de orçamento por WhatsApp/e-mail), a tool **DEVE** restringir destinatários a conversas/contatos já existentes e autorizados no tenant da sessão, impedindo que uma injeção de prompt desvie dados para terceiros.
4. **Hard Lock & Budget Ledger:**
   - A execução de tools de alto custo/risco deve consultar o *Risk/Monetary Budget Ledger* do tenant; quando o *Kill Switch* (`hard_lock`) estiver ativo, todas as tools de comando retornam `u.core:SERVICE_LOCKED`.

---

## 4. Regra de Separação: Fatos Estruturados vs. Linguagem Natural

Uma falha recorrente ao conectar ERPs/sistemas de serviço a agentes de IA é retornar frases engessadas no payload da tool esperando que o agente as repita ao cliente — o que produz respostas robóticas e ignora o contexto do canal (WhatsApp, voz, chat web).

**Regra Normativa do Profile:**
- Respostas de tools USP **DEVEM** retornar **fatos estruturados, status explícitos e restrições** (ex.: `status: "PARTIAL_QUOTE"`, `priced_items`, `pending_items`, `candidates`, `policy_constraints`).
- O campo `message` (quando presente) serve apenas como *fallback* técnico ou nota de auditoria, nunca como script obrigatório para o agente repetir literalmente.
- A redação natural e adaptada ao canal é responsabilidade do agente consumidor (ou da camada de *persona/skills* do harness).

---

## 5. Exemplo de Manifesto MCP

Veja um exemplo completo e sanitizado em [`examples/advanced/mcp-tool-manifest.json`](../examples/advanced/mcp-tool-manifest.json).

---

**Versão**: 0.2.0-draft  
**Namespace**: `u.service:mcp-binding`  
**English Version**: [USP-over-MCP & WebMCP Binding](./mcp-binding.en.md)
