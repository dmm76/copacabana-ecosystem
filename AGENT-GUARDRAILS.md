# Agent Guard Rails

Este documento define a leitura obrigatoria e os checklists minimos para agentes que forem criar, revisar ou atualizar codigo nos repositorios independentes do ecossistema Copacabana Arena.

O objetivo e reduzir risco, preservar contratos e manter consistencia entre backend, frontends, pagamentos, AI e documentacao central.

## Regra Principal

Antes de sugerir ou executar alteracoes em codigo, o agente deve:

1. Identificar qual servico sera afetado.
2. Ler a documentacao obrigatoria correspondente.
3. Explicar o plano e listar arquivos afetados.
4. Implementar somente o escopo solicitado.
5. Explicar como testar manualmente ou por build/test automatizado.

## Indice De Leitura Obrigatoria

Leitura base para qualquer alteracao:

- `README.md`
- `AGENTS.md`
- `ARCHITECTURE.md`
- `API-STANDARDS.md`
- `SECURITY-GUIDELINES.md`

Backend principal:

- `BACKEND-GUIDELINES.md`
- `DATABASE-STANDARDS.md`
- `ERROR-STANDARDS.md`
- `TESTING-STRATEGY.md`

Pagamentos e fluxo financeiro:

- `PAYMENT-ARCHITECTURE.md`
- `SECURITY-GUIDELINES.md`
- `ENVIRONMENT-STANDARDS.md`
- `LOGGING-STANDARDS.md`
- `OBSERVABILITY.md`

Frontend cliente, admin ou landing page:

- `FRONTEND-GUIDELINES.md`
- `API-STANDARDS.md`
- `SECURITY-GUIDELINES.md`

AI Service:

- `AI-ARCHITECTURE.md`
- `SECURITY-GUIDELINES.md`
- `ENVIRONMENT-STANDARDS.md`
- `TESTING-STRATEGY.md`

Infra, deploy ou ambientes:

- `RAILWAY-INFRASTRUCTURE.md`
- `ENVIRONMENT-STANDARDS.md`
- `OBSERVABILITY.md`
- `LOGGING-STANDARDS.md`

## Checklist Financeiro

Use este checklist para qualquer alteracao que envolva Pix, webhook, pagamento, credito, valor pago, valor em aberto, quitacao, confirmacao de reserva ou status financeiro.

- Confirmar se o frontend continua sem autoridade para confirmar pagamento.
- Confirmar se webhook ou validacao server-side continuam sendo fonte confiavel.
- Preservar idempotencia para webhooks, retries e chamadas repetidas.
- Garantir que eventos duplicados nao gerem pagamento duplicado.
- Garantir que `ADIANTAMENTO` possa manter valor em aberto quando aplicavel.
- Garantir que `INTEGRAL` exija quitacao completa.
- Validar impacto em reserva `PENDENTE`, confirmacao, cancelamento e creditos.
- Proteger chamadas internas com chave ou mecanismo equivalente.
- Evitar logs com tokens, secrets, dados Pix sensiveis ou payload financeiro completo.
- Sugerir teste manual no Postman para criacao de reserva, Pix, webhook e confirmacao.

## Checklist Backend

Use este checklist para alteracoes no backend principal.

- Preservar contratos REST existentes.
- Usar DTOs entre controller e frontend.
- Manter validacoes server-side de entrada, permissao e regra de negocio.
- Preservar autenticacao JWT e autorizacao por role.
- Validar ownership em recursos de cliente.
- Evitar expor stack trace, SQL, secrets ou detalhes internos em respostas.
- Verificar se a alteracao exige teste unitario ou de integracao.
- Preservar consistencia transacional em reservas, pagamentos e creditos.
- Evitar alterar nomes de campos, rotas ou status sem plano de migracao.
- Sugerir teste manual no Postman para endpoints afetados.

## Checklist Frontend

Use este checklist para alteracoes no frontend cliente, admin ou landing page.

- Tratar loading em toda chamada de API relevante.
- Tratar erro com mensagem visivel e compreensivel.
- Preservar feedback visual para a acao do usuario.
- Manter token JWT no fluxo existente e enviar `Authorization: Bearer <token>` quando necessario.
- Nao colocar secrets no frontend.
- Nao confiar no estado local para permissoes criticas.
- Nao confirmar pagamento, reserva ou status financeiro no cliente.
- Manter rotas protegidas para areas autenticadas.
- Verificar responsividade nas telas alteradas.
- Sugerir teste manual no navegador para o fluxo afetado.

## Checklist Seguranca

Use este checklist para qualquer alteracao que toque autenticacao, autorizacao, secrets, CORS, endpoints internos, webhooks ou dados sensiveis.

- Confirmar que secrets continuam fora do codigo e fora do frontend.
- Confirmar que endpoints protegidos exigem JWT ou mecanismo interno adequado.
- Confirmar que roles sao validadas no backend.
- Confirmar que CORS nao abre origem ampla em producao.
- Confirmar que logs nao imprimem JWT, API keys, tokens Mercado Pago, OpenAI API key ou dados sensiveis.
- Validar payloads de entrada.
- Evitar mensagens de erro com detalhes internos.
- Proteger endpoints internos contra chamadas externas indevidas.
- Revisar impacto em rate limiting ou abuso quando aplicavel.
- Sugerir teste manual para acesso autorizado e nao autorizado.

## Checklist AI

Use este checklist para alteracoes no AI Service, prompts, RAG, documentos de atendimento ou integracao OpenAI.

- Preservar uso de contexto recuperado antes da resposta generativa.
- Evitar expor secrets, documentos sensiveis ou dados internos indevidos.
- Validar tamanho maximo de mensagem.
- Tratar falhas da OpenAI com resposta controlada.
- Evitar logs excessivos com pergunta do cliente ou contexto completo em producao.
- Manter documentos RAG organizados e revisaveis.
- Evitar prompts que autorizem a IA a inventar regras financeiras, horarios ou politicas.
- Garantir fallback quando nao houver contexto relevante.
- Verificar testes de prompt, RAG, embeddings ou controller quando aplicavel.
- Sugerir teste manual com perguntas reais de atendimento.

## Checklist De Documentacao

Sempre que uma alteracao mudar contrato, fluxo, regra financeira, env var, deploy ou comportamento externo:

- Atualizar README do servico independente.
- Atualizar documentacao central correspondente.
- Atualizar exemplos de ambiente se houver nova variavel.
- Atualizar comandos de teste/build se mudarem.
- Registrar risco ou decisao tecnica quando relevante.

## Regra De Escopo

Agentes devem evitar refatoracoes oportunistas. Se a tarefa pede uma correcao pequena, a alteracao deve permanecer pequena.

Refatoracoes maiores precisam de justificativa explicita, plano separado e validacao antes de implementacao.
