# USP Field Execution — Execução em Campo, Prova de Serviço e Reputação (`u.service:execution`)

**Language**: [🇧🇷 Português](#1-introdução) | [🇺🇸 English](./field-execution.en.md)

## 1. Introdução

O ciclo base do USP (**D-Q-B**: *Discovery → Quoting → Booking*) resolve a contratação de um serviço até a confirmação de agenda (`POST /usp/v1/book`). Porém, na Economia de Serviços real, a maior parte dos incidentes operacionais, divergências financeiras e quebras de confiança ocorre **após o agendamento**.

A extensão oficial `u.service:execution` estende o ciclo para **D-Q-B-E** (*Discovery → Quoting → Booking → Execution & Verification*), padronizando:

1. **Despacho e acompanhamento de execução em campo** (máquina de estados auditável);
2. **Prova de Serviço verificável** (check-in georreferenciado, evidências fotográficas, assinatura digital);
3. **Reputação multidimensional verificável**, conectada ao padrão de identidade [`Souls.md`](./security.md#24-identidade-verificável-padrão-soulsmd).

---

## 2. Máquina de Estados da Execução

Após um agendamento atingir `CONFIRMED`, a ordem de serviço (`order_id`, sempre UUID opaco/`publicId`) entra no ciclo de execução:

```text
CONFIRMED
   │
   ▼
DISPATCHED ──► EN_ROUTE ──► CHECKED_IN ──► IN_PROGRESS ──► PROOF_SUBMITTED ──► COMPLETED
   │              │             │               │                  │
   └──────────────┴─────────────┴───────────────┴──────────────────┴──► CANCELLED | DISPUTED
```

| Estado | Significado | Evento Canônico |
| :--- | :--- | :--- |
| `DISPATCHED` | Prestador técnico atribuído (ex.: match por raio/capacidade/custo) | `u.service:execution.dispatched` |
| `EN_ROUTE` | Prestador em deslocamento para o local do serviço | `u.service:execution.en_route` |
| `CHECKED_IN` | Chegada confirmada no local (geofence / horário real) | `u.service:execution.checked_in` |
| `IN_PROGRESS` | Execução física em andamento | `u.service:execution.started` |
| `PROOF_SUBMITTED` | Evidências de conclusão enviadas (fotos, checklist, assinatura) | `u.service:execution.proof_submitted` |
| `COMPLETED` | Serviço validado e encerrado (habilita faturamento e reputação) | `u.service:execution.completed` |
| `DISPUTED` | Divergência técnica ou comercial aberta por cliente ou provedor | `u.service:execution.disputed` |
| `CANCELLED` | Cancelado após despacho (consome *Risk Budget* conforme política) | `u.service:execution.cancelled` |

> **Consistência na Holarquia `u.*`:** A máquina de estados espelha a semântica do [Open UDP](https://github.com/LucasArgate/open-udp) (`u.delivery`), permitindo que um mesmo agente orquestre entrega de insumos (`u.delivery`) e instalação no local (`u.service:execution`) usando eventos correlacionados por `correlationId`.

---

## 3. Prova de Serviço (*Proof of Service*)

Ao transicionar para `PROOF_SUBMITTED`, o provedor registra evidências estruturadas. Artefatos sensíveis (fotos de residência, termos assinados, notas fiscais) **NÃO DEVEM** usar URLs públicas adivinháveis ou IDs sequenciais — devem utilizar **URLs de capacidade assinadas (HMAC) com `publicId` (UUID)** e TTL configurável.

```json
{
  "order_id": "9f2a1c4e-7b8d-4f10-9e3c-1b2a3c4d5e6f",
  "status": "PROOF_SUBMITTED",
  "checked_in_at": "2026-11-30T13:04:12Z",
  "completed_at": "2026-11-30T14:52:00Z",
  "proof": {
    "checkin_distance_meters": 18,
    "checklist_completed": true,
    "evidence_urls": [
      {
        "kind": "photo_after",
        "url": "https://api.provider.example/usp/v1/artifacts/c3d4e5f6-1111-4222-8333-444455556666?sig=hmac_sha256_hex",
        "expires_at": "2026-12-07T14:52:00Z"
      }
    ],
    "customer_signature": {
      "method": "touch_canvas_hash",
      "signed_at": "2026-11-30T14:50:31Z",
      "digest_sha256": "e3b0c44298fc1c149afbf4c8996fb924..."
    }
  }
}
```

---

## 4. Reputação Multidimensional Verificável

Uma nota única de "1 a 5 estrelas" é insuficiente para decisões autônomas de agentes (um prestador pontual que deixa o local sujo tem perfil de risco distinto de um técnico cuidadoso que atrasa). A extensão padroniza um **Atestado de Reputação** estruturado, portável para `Souls.md`:

```json
{
  "event": "u.service:execution.rated",
  "order_id": "9f2a1c4e-7b8d-4f10-9e3c-1b2a3c4d5e6f",
  "provider_id": "did:usp:provider:campinas-tech-042",
  "dimensions": {
    "technical_quality": 5.0,
    "cleanliness": 5.0,
    "communication": 4.8,
    "punctuality_sla_met": true
  },
  "verified_execution_hash": "sha256:9a8b7c6d...",
  "rated_at": "2026-11-30T18:10:00Z"
}
```

### Requisitos Normativos
- **Exclusão Lógica e Jornal:** Transições de estado e avaliações **DEVEM** ser gravadas em log de auditoria imutável (`auditRef` no Ledger `u.core`) e nunca removidas fisicamente.
- **Privacidade:** Dados pessoais do cliente (endereço completo, telefone, rosto em fotos) **NÃO DEVEM** vazar no atestado público de reputação — apenas o hash verificável da ordem (`verified_execution_hash`) e as métricas agregadas.
- **Papel Isolado de Campo:** Credenciais usadas por aplicativos de técnico em campo **DEVEM** receber escopo mínimo (`write:execution_status`, `upload:proof`), sem permissão para leitura/escrita administrativa ou comercial.

---

**Versão**: 0.2.0-draft  
**Namespace**: `u.service:execution`  
**English Version**: [Field Execution](./field-execution.en.md)
