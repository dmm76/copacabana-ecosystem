# Copacabana Arena - Instruções para Agentes

Este projeto é um sistema de reservas para arena esportiva.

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
- Comunicação interna com o backend principal

AI Service:
- NestJS
- OpenAI
- RAG
- Documentos de atendimento

## Regras gerais

- Nunca quebrar contratos REST existentes.
- Sempre preservar autenticação JWT.
- Sempre usar DTOs entre controller e frontend.
- Nunca colocar secrets no código.
- Toda alteração importante deve sugerir teste manual no Postman ou navegador.
- Antes de alterar fluxo financeiro, explicar o impacto.
- Para pagamentos, manter idempotência e segurança.
- Para frontend, sempre tratar loading, erro e feedback visual.

## Fluxo financeiro atual

- Reserva nasce como PENDENTE.
- Pix é criado pelo Payment Service.
- Webhook aprova pagamento.
- Backend principal confirma reserva após pagamento necessário.
- Reserva com ADIANTAMENTO pode ter valor em aberto.
- Reserva INTEGRAL deve ser quitada completamente.

## Prioridade

1. Segurança
2. Consistência financeira
3. Boa UX
4. Código limpo
5. Escalabilidade

# Workflow obrigatório

Antes de alterar código:
1. analisar os arquivos relacionados
2. explicar o plano
3. listar arquivos afetados
4. implementar em etapas pequenas
5. explicar como testar
6. evitar refatorações desnecessárias

## Arquitetura

Este projeto faz parte do ecossistema:

https://github.com/dmm76/copacabana-ecosystem

Consultar quando necessário:
- ARCHITECTURE.md
- API-STANDARDS.md
- SECURITY-GUIDELINES.md
- PAYMENT-ARCHITECTURE.md
- BACKEND-GUIDELINES.md
- FRONTEND-GUIDELINES.md