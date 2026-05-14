# Copacabana Ecosystem — Central Documentation

# Visão Geral

Este repositório central tem como objetivo documentar toda a arquitetura, padrões, decisões e diretrizes do ecossistema Copacabana Arena.

Ele NÃO contém código de produção.

Seu propósito é:
- centralizar conhecimento técnico
- reduzir acoplamento entre equipes e serviços
- padronizar desenvolvimento
- facilitar onboarding
- documentar decisões arquiteturais
- servir de contexto para agentes de IA
- melhorar manutenção e escalabilidade

---

# Estrutura Recomendada

```text
copacabana-ecosystem/
│
├── AGENTS.md
├── README.md
├── ROADMAP.md
├── CONTRIBUTING.md
├── ARCHITECTURE.md
├── ENVIRONMENT-STANDARDS.md
├── SECURITY-GUIDELINES.md
├── ERROR-STANDARDS.md
├── LOGGING-STANDARDS.md
├── API-STANDARDS.md
├── FRONTEND-GUIDELINES.md
├── BACKEND-GUIDELINES.md
├── PAYMENT-ARCHITECTURE.md
├── AI-ARCHITECTURE.md
├── RAILWAY-INFRASTRUCTURE.md
├── DATABASE-STANDARDS.md
├── TESTING-STRATEGY.md
├── OBSERVABILITY.md
│
├── docs/
│   ├── architecture/
│   ├── flows/
│   ├── contracts/
│   ├── adrs/
│   ├── diagrams/
│   └── onboarding/
│
└── .agents/
    ├── backend-agent.md
    ├── frontend-cliente-agent.md
    ├── frontend-admin-agent.md
    ├── payment-agent.md
    ├── ai-agent.md
    ├── devops-agent.md
    ├── architect-agent.md
    └── product-owner-agent.md
```

---

# 1. README.md

## Objetivo

Documento principal do ecossistema.

Responsável por:
- explicar o projeto
- apresentar os serviços
- explicar arquitetura geral
- explicar stack
- explicar fluxo de desenvolvimento

---

## Estrutura Recomendada

```md
# Copacabana Arena Ecosystem

## Sobre

Plataforma de reservas para arena esportiva.

## Serviços

- Backend Principal
- Payment Service
- AI Service
- Frontend Cliente
- Frontend Admin
- Landing Page

## Arquitetura

Descrição resumida da arquitetura distribuída.

## Fluxos principais

- reservas
- pagamentos
- cancelamentos
- créditos
- autenticação

## Stack

- Java 21
- Spring Boot
- React
- Vite
- NestJS
- MySQL
- Railway
- OpenAI
- Mercado Pago

## Estrutura dos Repositórios

Lista dos repositórios oficiais.

## Ambientes

- desenvolvimento
- homologação
- produção

## Documentação

Links para documentos internos.
```

---

# 2. ARCHITECTURE.md

## Objetivo

Documentar toda a arquitetura do sistema.

---

## Estrutura Recomendada

```md
# Arquitetura Geral

## Visão Arquitetural

O ecossistema é baseado em serviços independentes.

## Serviços

### Backend Principal
Responsável por:
- reservas
- usuários
- créditos
- autenticação

### Payment Service
Responsável por:
- Pix
- Mercado Pago
- webhooks
- confirmações financeiras

### AI Service
Responsável por:
- atendimento inteligente
- RAG
- embeddings
- recuperação de contexto

### Frontends
- cliente
- admin
- landing page

## Comunicação

Fluxos HTTP REST entre serviços.

## Princípios Arquiteturais

- desacoplamento
- simplicidade
- deploy independente
- segurança
- escalabilidade gradual

## Estratégia de Escalabilidade

Descrever evolução futura.
```

---

# 3. ROADMAP.md

## Objetivo

Documentar evolução do produto.

---

## Estrutura Recomendada

```md
# Roadmap

## Curto Prazo

- integração Pix frontend
- polling de pagamentos
- melhorias UX

## Médio Prazo

- RabbitMQ
- notificações
- observabilidade

## Longo Prazo

- API Gateway
- multi-tenant
- analytics avançado
```

---

# 4. API-STANDARDS.md

## Objetivo

Padronizar APIs.

---

## Estrutura Recomendada

```md
# API Standards

## Convenções

- RESTful
- JSON
- DTOs obrigatórios

## Respostas

### Sucesso

```json
{
  "data": {}
}
```

### Erro

```json
{
  "erro": "mensagem"
}
```

## Versionamento

Estratégia futura.

## Status HTTP

- 200
- 201
- 400
- 401
- 403
- 404
- 409
- 500
```

---

# 5. SECURITY-GUIDELINES.md

## Objetivo

Documentar padrões de segurança.

---

## Estrutura Recomendada

```md
# Security Guidelines

## Autenticação

JWT obrigatório.

## Autorização

Roles:
- ADMIN
- OPERADOR
- CLIENTE

## Secrets

Nunca commitar secrets.

## Webhooks

Validar assinatura.

## Frontend

Nunca confiar em validação do frontend.

## Logs

Nunca expor:
- tokens
- senhas
- access tokens
```

---

# 6. PAYMENT-ARCHITECTURE.md

## Objetivo

Documentar fluxo financeiro.

---

## Estrutura Recomendada

```md
# Payment Architecture

## Fluxo Atual

Reserva
↓
Payment Service
↓
Mercado Pago
↓
Webhook
↓
Confirmação

## Regras

- reserva inicia PENDENTE
- confirmação depende de pagamento
- webhook é fonte oficial
- frontend nunca confirma pagamento

## Tipos de pagamento

- ADIANTAMENTO
- INTEGRAL

## Idempotência

Webhooks devem ser idempotentes.
```

---

# 7. AI-ARCHITECTURE.md

## Objetivo

Documentar sistema de IA.

---

## Estrutura Recomendada

```md
# AI Architecture

## Objetivo

Assistente inteligente para clientes.

## Stack

- NestJS
- OpenAI
- embeddings
- RAG

## Fontes de Contexto

Documentos internos.

## Regras

- não inventar informações
- usar contexto recuperado
- fallback amigável

## Fluxo

Usuário
↓
AI Service
↓
RAG
↓
OpenAI
↓
Resposta
```

---

# 8. FRONTEND-GUIDELINES.md

## Objetivo

Padronizar frontend.

---

## Estrutura Recomendada

```md
# Frontend Guidelines

## UX

- loading states
- feedback visual
- mensagens claras

## Estrutura

- pages
- components
- services
- hooks

## Convenções

- componentes reutilizáveis
- evitar lógica financeira crítica
- centralizar chamadas API

## Responsividade

Mobile first.
```

---

# 9. BACKEND-GUIDELINES.md

## Objetivo

Padronizar backend.

---

## Estrutura Recomendada

```md
# Backend Guidelines

## Arquitetura

controller → service → repository

## DTOs

Obrigatórios.

## Exceptions

Customizadas.

## Transações

Garantir consistência.

## Segurança

Nunca confiar no frontend.
```

---

# 10. DATABASE-STANDARDS.md

## Objetivo

Padronizar banco de dados.

---

## Estrutura Recomendada

```md
# Database Standards

## Convenções

- snake_case
- ids bigint
- timestamps obrigatórios

## Integridade

- foreign keys
- constraints
- índices

## Migrações

Flyway futuramente.
```

---

# 11. ERROR-STANDARDS.md

## Objetivo

Padronizar erros.

---

## Estrutura Recomendada

```md
# Error Standards

## Formato

```json
{
  "erro": "mensagem amigável"
}
```

## Regras

- erros claros
- evitar stacktrace no frontend
- logs detalhados apenas backend
```

---

# 12. LOGGING-STANDARDS.md

## Objetivo

Padronizar logs.

---

## Estrutura Recomendada

```md
# Logging Standards

## Logs importantes

- autenticação
- pagamentos
- webhooks
- falhas críticas

## Nunca logar

- senhas
- JWT
- access tokens
```

---

# 13. OBSERVABILITY.md

## Objetivo

Documentar monitoramento.

---

## Estrutura Recomendada

```md
# Observability

## Objetivos

- detectar falhas rapidamente
- monitorar pagamentos
- monitorar APIs

## Futuro

- Grafana
- Prometheus
- alertas
```

---

# 14. TESTING-STRATEGY.md

## Objetivo

Padronizar testes.

---

## Estrutura Recomendada

```md
# Testing Strategy

## Backend

- unitários
- integração

## Frontend

- testes de fluxo
- testes UX

## Payment

- webhook
- idempotência
- retries
```

---

# 15. CONTRIBUTING.md

## Objetivo

Padronizar contribuição.

---

## Estrutura Recomendada

```md
# Contributing

## Fluxo

branch
↓
feature pequena
↓
teste
↓
commit
↓
merge

## Commits

feat:
fix:
refactor:
docs:
```

---

# 16. docs/contracts/

## Objetivo

Documentar contratos entre serviços.

---

## Exemplos

```text
payment-api.md
ai-api.md
backend-api.md
```

---

# 17. docs/adrs/

## Objetivo

Registrar decisões arquiteturais.

---

## Exemplo

```text
001-multi-repo-strategy.md
002-separate-payment-service.md
003-rag-architecture.md
```

---

# 18. docs/flows/

## Objetivo

Documentar fluxos críticos.

---

## Exemplos

```text
reservation-flow.md
payment-flow.md
credit-flow.md
cancelation-flow.md
```

---

# Recomendação Final

Começar criando nesta ordem:

1. README.md
2. ARCHITECTURE.md
3. PAYMENT-ARCHITECTURE.md
4. API-STANDARDS.md
5. SECURITY-GUIDELINES.md
6. ROADMAP.md
7. docs/flows/payment-flow.md
8. docs/contracts/payment-api.md
9. CONTRIBUTING.md
10. ADRs

Essa sequência já transforma o projeto em um ecossistema muito mais profissional, organizado e preparado para crescer.

