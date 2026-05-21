# Current Security Posture

Este documento resume a postura atual de seguranca do ecossistema Copacabana Arena.

Use este arquivo como referencia rapida antes de planejar novas melhorias.

---

# 1. Autenticacao

Mecanismo atual:
- JWT Bearer Token
- token enviado por `Authorization: Bearer <token>`
- backend principal valida assinatura e expiracao
- sessoes sao stateless

Configuracao atual:
- `JWT_SECRET`
- `JWT_EXPIRATION_MS`

Observacoes:
- frontends armazenam token no `localStorage`
- logout atual remove estado local no frontend
- nao ha refresh token server-side
- nao ha revogacao server-side de JWT

Risco principal:
- XSS pode expor token armazenado no navegador.

---

# 2. CSRF

CSRF esta desabilitado nos servicos Spring atuais.

Justificativa atual:
- autenticacao usa Bearer Token em header
- nao ha cookie de sessao automatico
- APIs sao stateless

Reavaliar se:
- autenticacao migrar para cookies
- forem adotados cookies `HttpOnly`
- houver endpoints que dependam de credenciais enviadas automaticamente pelo navegador

---

# 3. CORS

Backend principal:
- CORS configurado explicitamente
- origens permitidas sao listadas
- `allowCredentials(false)` esta alinhado ao uso de Bearer Token

AI Service:
- precisa de hardening adicional
- CORS restrito deve ser avaliado conforme exposicao publica ou interna

Payment Service:
- endpoints internos usam `X-Internal-Api-Key`
- webhook Mercado Pago e excecao publica controlada por assinatura

---

# 4. Rate Limit

Protecoes atuais:
- backend principal possui rate limit inicial em `/auth/login` e `/auth/google`
- AI Service possui rate limit inicial em `/ai/chat`

Variaveis relevantes:

```text
AUTH_RATE_LIMIT_MAX_REQUESTS
AUTH_RATE_LIMIT_WINDOW_MS
AI_RATE_LIMIT_MAX_REQUESTS
AI_RATE_LIMIT_WINDOW_MS
```

Limitacao atual:
- rate limit e em memoria
- nao e distribuido entre multiplas instancias
- reiniciar processo limpa contadores

Evolucao recomendada:
- Redis ou backend compartilhado quando houver multiplas instancias
- limites por rota
- logs de abuso sem dados sensiveis

---

# 5. Clickjacking E Security Headers

Estado atual:
- ainda nao ha politica padronizada documentada como implementada para todos os servicos

Recomendado:
- `Content-Security-Policy`
- `frame-ancestors 'none'`
- `X-Frame-Options: DENY`
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy`
- `Permissions-Policy`
- `Strict-Transport-Security` em producao HTTPS

Prioridade:
- alta para frontends administrativos e cliente
- media/alta para APIs expostas

---

# 6. Payment Service

Protecoes atuais:
- endpoints internos protegidos por `X-Internal-Api-Key`
- comparacao de chave interna usa comparacao segura
- webhook Mercado Pago valida assinatura
- fluxo financeiro depende de confirmacao server-side

Pontos futuros:
- validar janela de timestamp do webhook
- revisar protecao contra replay
- manter idempotencia
- planejar rotacao de chaves internas

---

# 7. AI Service

Protecoes atuais:
- rate limit inicial em `/ai/chat`
- tamanho maximo de mensagem usado no backend principal
- API key da OpenAI via ambiente

Pontos futuros:
- validar tamanho maximo tambem dentro do AI Service
- adicionar headers de seguranca
- configurar CORS restrito
- avaliar autenticacao interna
- evitar logs com prompt completo e contexto RAG sensivel

---

# 8. Logging

Dados proibidos em logs:
- senhas
- JWTs
- access tokens
- API keys
- payload Pix sensivel completo
- dados internos de pagamento sem necessidade operacional

Eventos recomendados:
- `401`
- `403`
- `429`
- falhas de webhook
- falhas repetidas de login
- falhas de integracao com IA ou pagamento

---

# 9. Proximas Melhorias

Ver plano detalhado em:

```text
SECURITY-ROADMAP.md
```
