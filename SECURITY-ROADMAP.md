# Copacabana Arena - Security Roadmap

Este documento registra melhorias de seguranca planejadas para evolucao futura do ecossistema Copacabana Arena.

Ele nao representa escopo imediato de implementacao. Cada item deve ser tratado em mudancas pequenas, revisadas e testadas, seguindo os guardrails do ecossistema.

---

# 1. Objetivo

Melhorar progressivamente a postura de seguranca sem introduzir complexidade desnecessaria.

Prioridades:
- proteger autenticacao e sessoes
- reduzir abuso de endpoints publicos
- proteger custos e exposicao da IA
- fortalecer fluxos financeiros
- melhorar observabilidade de eventos suspeitos
- preservar contratos REST existentes

---

# 2. Estado Atual

Protecoes ja existentes:
- autenticacao JWT Bearer no backend principal
- expiracao de JWT configuravel
- autorizacao por roles no backend
- CORS explicito no backend principal
- rate limit inicial em autenticacao
- rate limit inicial no AI Service
- chave interna entre Payment Service e Backend Principal
- validacao de assinatura do webhook Mercado Pago
- separacao de secrets por variaveis de ambiente

Riscos conhecidos:
- JWT armazenado em `localStorage`
- security headers ainda nao padronizados explicitamente em todos os servicos
- rate limit atual e em memoria, nao distribuido
- AI Service ainda precisa de hardening adicional
- webhook precisa de protecao adicional contra replay
- observabilidade de seguranca ainda e basica

---

# 3. Prioridade Recomendada

## Fase 1 - Security Headers

Adicionar politica explicita de headers HTTP nos servicos e/ou camada de deploy.

Headers recomendados:
- `Content-Security-Policy`
- `X-Frame-Options: DENY`
- `frame-ancestors 'none'`
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy`
- `Strict-Transport-Security` em producao HTTPS

Objetivo:
- reduzir clickjacking
- reduzir MIME sniffing
- limitar APIs sensiveis do navegador
- diminuir vazamento de origem
- preparar uma politica CSP consistente para frontends

Servicos impactados:
- `copacabana-backend`
- `copacabana-frontend-cliente`
- `copacabana-frontend-admin`
- `copacabana-landing-page`
- camada Railway/proxy quando aplicavel

---

## Fase 2 - Hardening do AI Service

Melhorias recomendadas:
- configurar CORS restrito
- adicionar headers via `helmet` ou mecanismo equivalente
- validar tamanho maximo de payload no proprio AI Service
- manter rate limit configuravel por ambiente
- padronizar respostas de erro
- considerar autenticacao interna entre backend e AI Service

Objetivo:
- reduzir abuso direto da IA
- proteger custos de OpenAI
- impedir exposicao indevida de contexto RAG
- melhorar previsibilidade operacional

---

## Fase 3 - Expansao de Rate Limit

Expandir rate limit para endpoints publicos e sensiveis.

Candidatos:
- `POST /usuarios/cadastrar`
- endpoints de disponibilidade
- endpoints publicos de consulta
- webhooks, com limite permissivo
- operacoes financeiras sensiveis

Evolucao tecnica recomendada:
- manter limites por env
- diferenciar limites por endpoint
- considerar Redis ou outro backend distribuido se houver multiplas instancias
- registrar eventos `429` de forma segura

Objetivo:
- reduzir brute force
- reduzir scraping
- proteger disponibilidade
- preservar custo operacional

---

## Fase 4 - Hardening de Autenticacao e Sessao

Melhorias possiveis:
- avaliar refresh token
- avaliar revogacao server-side de sessoes
- avaliar blacklist/denylist de tokens em casos criticos
- revisar tempo de expiracao por perfil de uso
- considerar migracao gradual de `localStorage` para cookie `HttpOnly`, `Secure` e `SameSite`

Observacao:
- se cookies forem adotados para autenticacao, CSRF deve ser reavaliado e tratado explicitamente.

Objetivo:
- reduzir impacto de token roubado
- melhorar experiencia de sessao
- permitir resposta a incidentes de conta comprometida

---

## Fase 5 - Webhook e Fluxo Financeiro

Melhorias recomendadas:
- validar janela de timestamp em webhooks
- reduzir risco de replay attack
- reforcar logs auditaveis sem dados sensiveis
- revisar idempotencia de todos os eventos financeiros
- planejar rotacao de chaves internas

Objetivo:
- preservar consistencia financeira
- manter webhook como fonte confiavel
- reduzir risco de eventos duplicados ou maliciosos

---

## Fase 6 - Observabilidade de Seguranca

Eventos a monitorar:
- falhas de login
- respostas `401`
- respostas `403`
- respostas `429`
- falhas de webhook
- tentativas de acesso a endpoints internos
- anomalias em fluxo financeiro
- erros repetidos no AI Service

Regras:
- nunca logar senha
- nunca logar JWT
- nunca logar API keys
- nunca logar payload Pix sensivel completo
- evitar contexto RAG completo em logs

Objetivo:
- detectar abuso cedo
- facilitar investigacao
- apoiar resposta a incidentes

---

# 4. Ordem Pratica De Implementacao

1. Security headers e CSP minima.
2. Hardening do AI Service.
3. Expansao de rate limit.
4. Melhorias de sessao e revogacao.
5. Protecao adicional de webhooks.
6. Observabilidade e alertas.

---

# 5. Criterios Para Implementar

Antes de implementar qualquer item:
- consultar `AGENT-GUARDRAILS.md`
- consultar `SECURITY-GUIDELINES.md`
- avaliar impacto em contratos REST
- listar arquivos afetados
- implementar em pequenas etapas
- testar localmente
- sugerir teste manual no Postman ou navegador

Para pagamentos:
- consultar `PAYMENT-ARCHITECTURE.md`
- preservar idempotencia
- explicar impacto financeiro antes da mudanca

Para frontends:
- consultar `FRONTEND-GUIDELINES.md`
- validar loading, erro e feedback visual

---

# 6. Nao Objetivos Imediatos

Nao introduzir sem necessidade operacional clara:
- API Gateway complexo
- WAF customizado
- SIEM completo
- arquitetura distribuida de eventos
- autenticacao multi-fator obrigatoria

Esses itens podem ser avaliados futuramente conforme crescimento de uso, risco e necessidade operacional.
