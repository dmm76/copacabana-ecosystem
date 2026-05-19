# Padrao De Painel Com Agenda Do Cliente

Este documento registra o padrao visual e funcional criado no frontend cliente para que ele possa ser reaplicado em telas futuras do ecossistema Copacabana Arena, especialmente em paineis de reservas, agenda, operacao e historico.

O objetivo e preservar a experiencia melhorada: painel claro, organizado, parecido com agenda digital moderna, com boa leitura em desktop e exposicao horizontal no mobile.

## Contexto

O padrao nasceu nas telas do portal do cliente:

- `copacabana-frontend-cliente/src/app/pages/Dashboard.tsx`
- `copacabana-frontend-cliente/src/app/pages/Reservations.tsx`
- `copacabana-frontend-cliente/src/app/pages/NewReservation.tsx`
- `copacabana-frontend-cliente/src/app/components/DateSelectionCard.tsx`
- `copacabana-frontend-cliente/src/app/components/Header.tsx`

Ele deve servir como referencia para:

- painel do cliente
- minhas reservas
- nova reserva
- agenda administrativa
- reservas do admin
- visoes futuras de disponibilidade, operacao ou calendario

## Principios Visuais

1. Usar uma base limpa e operacional.

   A tela deve usar fundo claro (`#F8F9FA`), cards brancos, bordas suaves e sombra leve. O resultado esperado e uma interface tranquila, escaneavel e confiavel.

2. Manter identidade visual consistente.

   Cores principais:

   ```text
   Azul institucional: #0A4A6B
   Azul escuro de header: #1A2332
   Ciano de destaque: #00A8CC
   Verde de sucesso: emerald/green
   Amarelo de pendencia: amber/yellow
   Vermelho de cancelamento ou erro: red
   Cinza neutro de estrutura: slate/gray
   ```

3. Separar informacao por importancia.

   O usuario deve entender rapidamente:

   - proxima acao
   - proxima reserva
   - status da reserva
   - status financeiro
   - valor em aberto
   - creditos disponiveis

4. Usar icones para reconhecimento rapido.

   Preferir `lucide-react` para acoes e conceitos recorrentes:

   - `Calendar`, `CalendarDays`
   - `Clock`
   - `MapPin`
   - `Wallet`
   - `QrCode`
   - `CheckCircle2`
   - `AlertCircle`
   - `XCircle`
   - `ChevronLeft`, `ChevronRight`

## Padrao De Layout

### Desktop

Para telas de agenda ou reservas, usar uma estrutura com area principal e painel lateral:

```text
Topo / Header
Resumo e filtros
Grid principal de calendario     Painel lateral do dia selecionado
```

Recomendacao:

```text
grid-cols-1 xl:grid-cols-[minmax(0,1fr)_420px]
```

O calendario ocupa a area principal. O painel lateral mostra detalhes do dia selecionado, proximas acoes, pagamentos e botoes operacionais.

### Mobile

Para calendario mensal, nao espremer os 7 dias da semana dentro da largura do celular.

Usar exposicao horizontal:

```text
overflow-x-auto
min-w-[720px]
grid-cols-7
```

Esse padrao preserva legibilidade e mantem a sensacao de agenda real, semelhante a produtos como Google Agenda. O usuario rola horizontalmente quando necessario, em vez de receber uma grade ilegivel.

### Cards

Cards devem ser usados para blocos reais de informacao:

- resumo
- proxima reserva
- dia selecionado
- reserva individual
- status financeiro
- alerta de pagamento

Evitar colocar cards dentro de cards quando a informacao puder ser representada por uma divisao interna, faixa, bloco de status ou grupo visual simples.

## Padrao Do Calendario

O calendario mensal deve ter:

- 42 celulas para manter grade estavel
- dias fora do mes com baixa opacidade
- destaque claro para hoje
- destaque claro para dia selecionado
- contador de reservas por dia
- ate 2 reservas visiveis por celula
- indicador `+N reservas` quando houver mais itens
- cor por status dentro da celula

Estados visuais recomendados:

```text
Confirmada: borda verde, fundo verde claro, texto verde escuro
Pendente: borda amarela, fundo amarelo claro, texto amarelo escuro
Expirada: borda cinza, fundo cinza claro, texto cinza
Cancelada: borda vermelha, fundo vermelho claro, texto vermelho
Selecionada: ring ciano e fundo ciano claro
Hoje: circulo azul institucional no numero do dia
```

O calendario deve funcionar como navegacao, nao apenas como exibicao. Ao clicar em um dia, o painel lateral deve atualizar os detalhes.

## Painel Lateral Do Dia Selecionado

O painel lateral deve responder a selecao do calendario.

Conteudo recomendado:

- data selecionada em destaque
- quantidade de reservas no dia
- estado vazio quando nao houver reservas
- cards de reserva do dia
- horario
- quadra
- local
- status da reserva
- status financeiro
- valores: total, pago, credito, em aberto
- proxima acao
- botoes contextuais

O painel lateral pode ser `sticky` no desktop:

```text
xl:sticky xl:top-6 xl:self-start
```

## Padrao De Dashboard

O dashboard deve priorizar a proxima informacao util para o cliente.

Ordem recomendada:

1. Saudacao e resumo rapido.
2. Alertas acionaveis, como pagamento pendente ou saldo em aberto.
3. Proxima reserva confirmada.
4. Acoes rapidas.
5. Resumo de estados.
6. Visao geral de reservas e creditos.

O dashboard nao deve virar uma pagina promocional. Ele e uma ferramenta de uso recorrente.

## Padrao De Acoes

Acoes devem ser contextuais e claras:

- `Nova reserva`
- `Ver minhas reservas`
- `Pagar Pix`
- `Usar creditos`
- `Adicionar agenda`
- `Cancelar`
- `Ver todas`
- `Resolver`

Para operacoes que dependem de API, sempre mostrar:

- estado de loading
- botao desabilitado durante processamento
- feedback por toast ou mensagem visivel
- erro amigavel

## Padrao Financeiro No Frontend

O frontend pode exibir e orientar, mas nunca deve ser autoridade financeira.

Permitido no frontend:

- exibir Pix
- copiar codigo Pix
- solicitar atualizacao de status
- mostrar valores retornados pelo backend
- mostrar credito disponivel
- iniciar acao de uso de creditos
- indicar saldo em aberto

Proibido no frontend:

- confirmar pagamento por conta propria
- marcar reserva como quitada sem backend
- inferir confirmacao financeira apenas por estado local
- esconder pendencia financeira sem retorno do backend

Qualquer tela que reutilizar esse padrao deve preservar as regras de `PAYMENT-ARCHITECTURE.md` e `SECURITY-GUIDELINES.md`.

## Filtros E Busca

Telas de reservas devem oferecer filtros quando houver volume de dados:

- busca por quadra ou termo relevante
- filtro por status da reserva
- filtro financeiro
- somente futuras

Os filtros devem atualizar calendario e painel lateral de forma consistente.

Quando nenhum item for encontrado, usar estado vazio com acao clara:

- limpar filtros
- criar nova reserva
- voltar para mes atual

## Exportacao Para Agenda

Quando fizer sentido para o usuario final, permitir exportar reserva como `.ics`.

O arquivo deve conter:

- inicio
- fim
- titulo
- local
- quadra
- status
- informacoes financeiras nao sensiveis

Nao incluir tokens, dados internos de pagamento, payload Pix completo ou informacoes sensiveis.

## Responsividade

Checklist minimo:

- header funcional em mobile
- navegacao horizontal quando houver muitos itens
- calendario com `overflow-x-auto`
- botoes com area de toque adequada
- textos sem sobreposicao
- cards empilhados no mobile
- painel lateral abaixo do calendario no mobile
- filtros usaveis em telas pequenas

## Acessibilidade E Clareza

Manter:

- contraste suficiente
- `aria-label` em botoes somente com icone
- `aria-pressed` em selecoes
- texto visivel para acoes principais
- estados desabilitados claros
- foco visual preservado

## Quando Reaplicar Este Padrao

Usar este padrao quando a tela envolver:

- reservas por data
- disponibilidade de horarios
- agenda operacional
- historico com dimensao temporal
- eventos por dia
- acompanhamento financeiro por reserva
- fluxo onde o usuario precisa decidir a proxima acao

Nao usar este padrao para:

- formularios simples
- paginas institucionais
- landing pages
- telas sem dimensao temporal

## Checklist Para Implementacao Futura

Antes de aplicar o padrao em uma nova tela:

- confirmar qual usuario usa a tela: cliente, operador ou admin
- definir a acao principal da tela
- manter dados financeiros vindos do backend
- mapear estados de reserva e pagamento
- criar loading, erro e estado vazio
- validar mobile com rolagem horizontal quando houver calendario
- rodar build do frontend afetado
- testar manualmente no navegador

## Teste Manual Recomendado

Para telas que adotarem este padrao:

1. Abrir a tela no desktop.
2. Navegar entre meses.
3. Selecionar dias com e sem reservas.
4. Validar cores de status.
5. Aplicar filtros.
6. Conferir estado vazio.
7. Abrir em largura mobile.
8. Rolar calendario horizontalmente.
9. Acionar botoes principais.
10. Conferir loading, erro e feedback visual.

## Decisao De Produto

Este padrao deve ser tratado como referencia oficial para experiencias de agenda e reservas no ecossistema. A intencao e manter o mesmo nivel de clareza visual no frontend cliente e levar a mesma logica de leitura para o frontend admin, adaptando apenas a densidade operacional e as permissoes de cada perfil.
