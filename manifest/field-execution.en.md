# USP Field Execution — On-Site Execution, Proof of Service & Reputation (`u.service:execution`)

**Language**: [🇧🇷 Português](./field-execution.md) | [🇺🇸 English](#1-introduction)

## 1. Introduction

The base USP cycle (**D-Q-B**: *Discovery → Quoting → Booking*) covers contracting a service up to calendar confirmation (`POST /usp/v1/book`). However, in the real-world Service Economy, most operational incidents, financial disputes, and trust breakdowns happen **after booking**.

The official `u.service:execution` extension expands the lifecycle to **D-Q-B-E** (*Discovery → Quoting → Booking → Execution & Verification*), standardizing:

1. **On-site dispatch and execution tracking** (auditable state machine);
2. **Verifiable Proof of Service** (geofenced check-in, photographic evidence, digital signature);
3. **Verifiable multidimensional reputation**, linked to the [`Souls.md`](./security.en.md#24-verifiable-identity-soulsmd-pattern) identity pattern.

---

## 2. Execution State Machine

Once a booking reaches `CONFIRMED`, the service order (`order_id`, always an opaque UUID/`publicId`) enters the execution lifecycle:

```text
CONFIRMED
   │
   ▼
DISPATCHED ──► EN_ROUTE ──► CHECKED_IN ──► IN_PROGRESS ──► PROOF_SUBMITTED ──► COMPLETED
   │              │             │               │                  │
   └──────────────┴─────────────┴───────────────┴──────────────────┴──► CANCELLED | DISPUTED
```

| State | Meaning | Canonical Event |
| :--- | :--- | :--- |
| `DISPATCHED` | Technician/provider assigned (e.g. radius, capacity, and unit-economics match) | `u.service:execution.dispatched` |
| `EN_ROUTE` | Provider traveling to the service location | `u.service:execution.en_route` |
| `CHECKED_IN` | Arrival confirmed on site (geofence / actual timestamp) | `u.service:execution.checked_in` |
| `IN_PROGRESS` | Physical execution underway | `u.service:execution.started` |
| `PROOF_SUBMITTED` | Completion evidence submitted (photos, checklist, signature) | `u.service:execution.proof_submitted` |
| `COMPLETED` | Service verified and closed (enables billing and reputation attestation) | `u.service:execution.completed` |
| `DISPUTED` | Technical or commercial dispute opened by customer or provider | `u.service:execution.disputed` |
| `CANCELLED` | Cancelled after dispatch (consumes *Risk Budget* per policy) | `u.service:execution.cancelled` |

> **Consistency across the `u.*` Holarchy:** This state machine mirrors [Open UDP](https://github.com/LucasArgate/open-udp) (`u.delivery`), allowing a single agent to orchestrate material delivery (`u.delivery`) and on-site installation (`u.service:execution`) correlated by `correlationId`.

---

## 3. Proof of Service

When transitioning to `PROOF_SUBMITTED`, the provider records structured evidence. Sensitive artifacts (home photos, signed terms, tax invoices) **MUST NOT** use guessable public URLs or sequential IDs — they MUST use **HMAC-signed capability URLs with opaque `publicId` (UUID)** and configurable TTL.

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

## 4. Verifiable Multidimensional Reputation

A single "1–5 star" score is too coarse for autonomous agent selection (a punctual technician who leaves a mess has a different risk profile from a careful technician who runs late). This extension standardizes a structured **Reputation Attestation**, portable to `Souls.md`:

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

### Normative Requirements
- **Logical Deletion & Audit Journal:** State transitions and ratings **MUST** be recorded in an append-only audit log (`auditRef` in `u.core` Ledger) and never physically deleted.
- **Privacy:** Customer PII (full address, phone, faces in photos) **MUST NOT** leak into public reputation attestations — only the verifiable order hash (`verified_execution_hash`) and aggregated metrics.
- **Isolated Field Role:** Credentials used by field technician apps **MUST** receive least-privilege scopes (`write:execution_status`, `upload:proof`), with zero access to administrative or CRM/commercial tools.

---

**Version**: 0.2.0-draft  
**Namespace**: `u.service:execution`  
**Português**: [Execução em Campo](./field-execution.md)
