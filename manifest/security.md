# USP Security - Segurança

**Language**: [🇧🇷 Português](#1-introdução) | [🇺🇸 English](./security.en.md)

## 1. Introdução

Este documento define os requisitos e mecanismos de segurança do Universal Service Protocol (USP), incluindo autenticação, autorização, criptografia e boas práticas.

## 2. Security-by-Design para Agentes Autônomos

Diferente de APIs tradicionais onde o cliente é um desenvolvedor confiável, o USP assume que o cliente é um Agente de IA probabilístico (como o **Mobolt**, o novo OpenClaw, ou outros agentes autônomos). Portanto, a segurança deve ser **Semântica** e **Negociada**.

> **Por que isso fica mais urgente com o WebMCP.** A ascensão agêntica torna explícita uma regra de ouro: **toda ferramenta exposta a um agente é uma porta que alguém vai tentar arrombar** — via *prompt injection* vinda de um e-mail, comentário ou qualquer conteúdo que o agente leia no caminho. O Chrome publica esse alerta junto do [origin trial do WebMCP](https://developer.chrome.com/blog/ai-webmcp-origin-trial) (guia de *tool security*). O USP herda essa responsabilidade no mundo dos serviços: **escopo mínimo por ferramenta**, **confirmação humana para ações de alto risco** (human-in-the-loop) e a premissa de que conveniência para o agente e superfície de ataque são, quase sempre, o mesmo vetor.

### 2.1 Negociação de Capacidades ("O Handshake")

Em APIs tradicionais, scopes são estáticos. No USP, permissões são negociadas dinamicamente baseadas em confiança.

**Fluxo:**
1. **Agent Hello**: "Sou um Agente de Agendamento. Preciso de `read:calendar` e `write:appointment`."
2. **Service Challenge**: Verifica reputação/assinatura.
3. **Response**: 
    - *Agente Confiável*: "Concedido total."
    - *Agente Desconhecido*: "Concedido `read` apenas. `write` em modo `PROVISIONAL` (requer aprovação humana)."

### 2.2 Modo Rascunho Nativo (Draft Mode)

Agentes precisam "pensar" ou planejar sem causar efeitos colaterais no mundo real.

**Especificação:**
Verbos de mudança de estado (`POST`, `PUT`, `PATCH`) SUPORTAM um header ou flag (ex: `X-USP-Execution-Mode: Dry-Run`). O servidor processa a lógica de negócios, valida estoques e preços, mas **não commita** a transação, retornando o resultado hipotético (`200 OK` ou `202 Accepted`).

### 2.3 Rate Limiting Semântico (Orçamento de Risco)

Rate Limiting tradicional (Req/s) é insuficiente para IA. Uma IA pode destruir um negócio com 1 requisição por minuto se essa requisição tiver alto custo.

**O "Risk Budget":**
O limite é baseado em **Impacto de Negócio**, não tráfego.

| Ação | Custo HTTP | **Custo de Risco** |
| :--- | :--- | :--- |
| `GET /slots` | 1 | 1 |
| `POST /book` | 1 | **50** |
| `DELETE /book` | 1 | **100** |

Se um agente queima seu "Orçamento de Risco" (ex: cancelando 5 visitas), ele é bloqueado, mesmo com baixo volume HTTP.

### 2.4 Identidade Verificável (Padrão Souls.md)

Agentes devem provar sua identidade para acessar contextos sensíveis.
Agentes apresentam um Manifesto Assinado (similar ao conceito de `souls.md`), contendo Dono, Propósito e Chave Pública. O Provider valida a assinatura e eleva a sessão de "Anônima" para "Personalizada" (ex: "Agente de Compras do Lucas Argate").

### 2.5 Kill Switch (Encerramento Padronizado)

Para garantir controle humano, todo provedor USP deve implementar um protocolo de revogação. Ao acionar o "Botão de Pânico", o servidor envia um sinal de `SIGTERM` padronizado, e o agente deve cessar operações imediatamente.

### 2.6 Hardening de Produção & Threat Model para Agentes (v0.2)

Experiências reais de operação agêntica em produção demonstram que controles conceituais precisam de salvaguardas concretas na camada de protocolo:

1. **Destination Scoping (Anti-Exfiltração por Prompt Injection):** Ferramentas com efeitos externos (envio de mensagens, e-mails, webhooks) **DEVEM** restringir destinatários a contatos/sessões previamente autorizados dentro do tenant da sessão, impedindo desvio de dados para alvos arbitrários.
2. **Opaque Public IDs (`publicId`) & Signed Capability URLs:** Entidades expostas em contratos USP **DEVEM** usar identificadores opacos (UUID) em vez de IDs inteiros sequenciais. Documentos sensíveis (orçamentos PDF, notas fiscais, fotos de execução) **DEVEM** usar URLs assinadas (HMAC-SHA256) com verificação em tempo constante e expiração.
3. **Isolamento Multi-Tenant por Contrato (Fail-Closed):** Toda operação com escopo de unidade/loja **DEVE** validar explicitamente o `tenantId` contra as permissões da sessão autenticada; fallbacks silenciosos para tenant padrão são **proibidos**.
4. **Monetary & Risk Budget Ledger + Hard Lock:** Além do orçamento de risco por ação, provedores **DEVEM** manter um ledger auditável com teto de custo/risco e trava de emergência (`hardLock`) que bloqueia comandos críticos imediatamente com `u.core:SERVICE_LOCKED`.
5. **Anti-SSRF em Payloads com URLs Externas:** Ao processar `photo_url`, anexos ou URLs de callback informados por agentes, o servidor **DEVE** bloquear endereços de loopback, redes privadas (RFC 1918), link-local/metadata (`169.254.0.0/16`) e redirecionamentos abertos.
6. **Binding MCP Seguro (OAuth 2.1 + PKCE `S256` + Deny-by-Default):** Servidores que expõem USP via MCP **DEVEM** aplicar descoberta e execução *deny-by-default* por papel, PKCE `S256` obrigatório, códigos de autorização de uso único e isolamento de papéis de campo. Ver [`manifest/mcp-binding.md`](./mcp-binding.md).

---

## 3. Implementação Técnica de Segurança (Defense in Depth)

Além dos princípios agênticos acima, as camadas tradicionais de segurança são obrigatórias:


## 3. Autenticação

### 3.1 Métodos de Autenticação

O USP suporta múltiplos métodos de autenticação:

#### 3.1.1 API Keys
- Chaves simples para autenticação básica
- Enviadas no header `Authorization: Bearer <api-key>`
- Adequadas para comunicação serviço-a-serviço

#### 3.1.2 OAuth 2.0
- Padrão da indústria para autorização
- Suporta diferentes flows (client credentials, authorization code, etc.)
- Tokens de acesso com expiração

#### 3.1.3 JWT (JSON Web Tokens)
- Tokens auto-contidos com claims
- Assinatura digital para verificação
- Suporta refresh tokens

#### 3.1.4 mTLS (Mutual TLS)
- Autenticação mútua baseada em certificados
- Alta segurança para comunicação serviço-a-serviço
- Requer infraestrutura de PKI

#### 3.1.5 Custom Authentication
- Permite implementações customizadas
- Deve seguir padrões de segurança estabelecidos

### 3.2 Header de Autenticação

Credenciais são enviadas no header da mensagem:

```json
{
  "header": {
    "authorization": {
      "type": "Bearer",
      "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
    }
  }
}
```

Ou no header HTTP (quando aplicável):
```
Authorization: Bearer <token>
```

### 3.3 Validação de Token

- Tokens devem ser validados antes do processamento
- Tokens expirados devem ser rejeitados
- Tokens inválidos devem retornar erro `u.core:UNAUTHORIZED`

## 4. Autorização

### 4.1 Modelos de Autorização

#### 4.1.1 Role-Based Access Control (RBAC)
- Usuários/serviços têm roles
- Roles têm permissões associadas
- Acesso baseado em roles do usuário

#### 4.1.2 Permission-Based
- Permissões granulares por recurso/ação
- Mais flexível que RBAC
- Permite controle fino

#### 4.1.3 Policy-Based
- Políticas customizadas
- Permite lógica complexa de autorização
- Baseado em atributos e contexto

### 4.2 Verificação de Autorização

Autorização é verificada após autenticação:
1. Extrair claims/permissões do token
2. Verificar se o usuário/serviço tem permissão para a operação
3. Rejeitar com `u.core:FORBIDDEN` se não autorizado

## 5. Criptografia

### 5.1 Criptografia em Trânsito

**TLS/SSL obrigatório em produção**:
- TLS 1.2 mínimo (TLS 1.3 recomendado)
- Cipher suites seguros
- Certificados válidos e confiáveis
- Validação de certificados

### 5.2 Criptografia em Repouso

Dados sensíveis devem ser criptografados quando armazenados:
- Chaves de criptografia gerenciadas de forma segura
- Algoritmos fortes (AES-256, etc.)
- Rotação de chaves

### 5.3 Assinatura Digital

Mensagens críticas podem ser assinadas digitalmente:
- Garante integridade
- Garante autenticidade
- Previne tampering

## 6. Validação de Entrada

### 6.1 Sanitização

Toda entrada deve ser sanitizada:
- Remover caracteres perigosos
- Validar tipos de dados
- Limitar tamanho de campos
- Prevenir injection attacks

### 6.2 Schema Validation

Payloads devem ser validados contra schemas:
- Tipos de dados corretos
- Campos obrigatórios presentes
- Formatos válidos (email, UUID, etc.)
- Constraints respeitados

## 7. Rate Limiting

### 7.1 Proteção contra Abuso

Rate limiting protege contra:
- DDoS attacks
- Abuse de API
- Resource exhaustion

### 7.2 Implementação

- Limites por cliente/serviço
- Limites por endpoint
- Limites globais
- Headers de rate limit (X-RateLimit-*)

## 8. Logging e Auditoria

### 8.1 Logging de Segurança

Registrar eventos de segurança:
- Tentativas de autenticação (sucesso/falha)
- Acessos negados
- Operações sensíveis
- Erros de segurança

### 8.2 Auditoria

Manter logs de auditoria para:
- Compliance
- Investigação de incidentes
- Análise de comportamento

### 8.3 Informações Sensíveis

**NÃO** logar:
- Senhas
- Tokens completos
- Dados pessoais sensíveis
- Chaves de criptografia

## 9. Headers de Segurança

### 9.1 Headers HTTP

Quando usando HTTP, incluir headers de segurança:
- `Strict-Transport-Security`: Força HTTPS
- `X-Content-Type-Options`: Previne MIME sniffing
- `X-Frame-Options`: Previne clickjacking
- `Content-Security-Policy`: Política de segurança de conteúdo

## 10. Boas Práticas

### 10.1 Desenvolvimento

- Nunca commitar credenciais no código
- Usar variáveis de ambiente para secrets
- Validar todas as entradas
- Usar prepared statements/queries parametrizadas
- Atualizar dependências regularmente

### 10.2 Operações

- Rotacionar credenciais regularmente
- Monitorar tentativas de acesso
- Implementar alertas de segurança
- Fazer backup seguro de dados
- Ter plano de resposta a incidentes

### 10.3 Certificados

- Usar certificados válidos
- Monitorar expiração de certificados
- Implementar renovação automática
- Validar cadeia de certificados

## 11. Vulnerabilidades Comuns

### 11.1 OWASP Top 10

Proteger contra vulnerabilidades comuns:
- Injection
- Broken Authentication
- Sensitive Data Exposure
- XML External Entities (XXE)
- Broken Access Control
- Security Misconfiguration
- XSS (Cross-Site Scripting)
- Insecure Deserialization
- Using Components with Known Vulnerabilities
- Insufficient Logging & Monitoring

## 12. Compliance

### 12.1 Regulamentações

Considerar compliance com:
- GDPR (General Data Protection Regulation)
- LGPD (Lei Geral de Proteção de Dados)
- HIPAA (para saúde)
- PCI-DSS (para pagamentos)

### 12.2 Privacy by Design

- Minimizar coleta de dados
- Anonimizar quando possível
- Permitir exclusão de dados
- Transparência sobre uso de dados

---

**Versão**: 1.0.0-draft  
**Última Atualização**: Janeiro 2026

---

**English Version**: [Security](./security.en.md)
