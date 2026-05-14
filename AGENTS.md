# Copacabana Arena - Instrucoes Para Agentes

Este repositorio e a base central de documentacao do ecossistema Copacabana Arena.

Ele orienta agentes e desenvolvedores na criacao, revisao e atualizacao de codigo nos repositorios independentes do ecossistema:

- `copacabana-backend`
- `copacabana-payment-service`
- `copacabana-ai-service`
- `copacabana-frontend-cliente`
- `copacabana-frontend-admin`
- `copacabana-landing-page`

As pastas `copacabana-*` podem existir neste workspace para revisao integrada, mas cada uma representa um repositorio independente.

## Stack

Backend principal:

- Java 21
- Spring Boot 3.2.5
- MySQL
- Spring Security
- JWT

Frontend:

- React
- Vite
- TypeScript/JavaScript
- Axios/fetch
- localStorage para token

Payment Service:

- Spring Boot
- Mercado Pago
- Pix
- Webhook
- Comunicacao interna com o backend principal

AI Service:

- NestJS
- OpenAI
- RAG
- Documentos de atendimento

## Regras Gerais

- Nunca quebrar contratos REST existentes.
- Sempre preservar autenticacao JWT.
- Sempre usar DTOs entre controller e frontend.
- Nunca colocar secrets no codigo.
- Toda alteracao importante deve sugerir teste manual no Postman ou navegador.
- Antes de alterar fluxo financeiro, explicar o impacto.
- Para pagamentos, manter idempotencia e seguranca.
- Para frontend, sempre tratar loading, erro e feedback visual.
- Antes de alterar qualquer servico, consultar `AGENT-GUARDRAILS.md`.

## Fluxo Financeiro Atual

- Reserva nasce como `PENDENTE`.
- Pix e criado pelo Payment Service.
- Webhook aprova pagamento.
- Backend principal confirma reserva apos pagamento necessario.
- Reserva com `ADIANTAMENTO` pode ter valor em aberto.
- Reserva `INTEGRAL` deve ser quitada completamente.

## Prioridade

1. Seguranca
2. Consistencia financeira
3. Boa UX
4. Codigo limpo
5. Escalabilidade

## Workflow Obrigatorio Antes De Alterar Codigo

1. Analisar os arquivos relacionados.
2. Explicar o plano.
3. Listar arquivos afetados.
4. Implementar em etapas pequenas.
5. Explicar como testar.
6. Evitar refatoracoes desnecessarias.

## Leitura Obrigatoria

Consultar sempre:

- `AGENT-GUARDRAILS.md`
- `ARCHITECTURE.md`
- `API-STANDARDS.md`
- `SECURITY-GUIDELINES.md`

Consultar conforme o tipo de alteracao:

- Backend: `BACKEND-GUIDELINES.md`
- Frontend: `FRONTEND-GUIDELINES.md`
- Pagamentos: `PAYMENT-ARCHITECTURE.md`
- Ambientes: `ENVIRONMENT-STANDARDS.md`
- Testes: `TESTING-STRATEGY.md`
- Observabilidade: `OBSERVABILITY.md`
- AI: `AI-ARCHITECTURE.md`
