# Copacabana Arena — Evolução do Sistema POS + Cardápio QR

## Visão Geral

O projeto evoluiu de um sistema tradicional de reservas para um ecossistema completo de operação da arena.

Hoje já existem:

- Backend principal da arena
- Serviço de pagamentos
- Serviço POS (Ponto de Venda)
- Portal do cliente
- Integração de pedidos por QR Code
- Cardápio digital público
- Fluxo de acompanhamento de pedidos

---

# Arquitetura Atual

## 1. Backend Principal

Responsável por:

- reservas
- autenticação
- usuários
- quadras
- créditos
- pagamentos da arena
- integração com IA

Stack:

- Java 21
- Spring Boot
- JWT
- MySQL

---

## 2. Payment Service

Serviço desacoplado para pagamentos.

Responsável por:

- PIX
- Mercado Pago
- webhooks
- confirmação financeira

Objetivo:

- desacoplamento financeiro
- escalabilidade
- independência do backend principal

---

## 3. POS Service

Novo serviço operacional da arena.

Responsável por:

- catálogo
- produtos
- categorias
- estoque
- vendas de balcão
- pedidos QR Code
- cardápio público

Endpoints públicos:

```txt
GET /public/cardapio/categorias
GET /public/cardapio/produtos
POST /public/pedidos
GET /public/pedidos/{codigo}/status
```

Endpoints operacionais:

```txt
GET /pos/pedidos
PATCH /pos/pedidos/{id}/status
```

---

# Fluxo Implementado

## Fluxo QR Code

```txt
Cliente escaneia QR Code
↓
Abre cardápio web
↓
Seleciona produtos
↓
Envia pedido
↓
POS recebe pedido
↓
Operador altera status
↓
Cliente acompanha em tempo real
```

---

# Frontend Cliente

Foi criado:

## Página de Cardápio

```txt
/cardapio?quadraId=2
```

Funcionalidades:

- categorias
- listagem de produtos
- carrinho
- totalização
- envio de pedido
- identificação do cliente
- vínculo com quadra

---

## Página de Status

```txt
/pedido/:codigo
```

Funcionalidades:

- acompanhamento do pedido
- atualização automática
- etapas do pedido
- resumo financeiro
- status visual

---

# Estrutura de Serviços Frontend

## cardapioService.ts

Responsável por:

- buscar categorias
- buscar produtos

---

## pedidoClienteService.ts

Responsável por:

- criar pedido
- consultar status

---

# Objetivo Arquitetural

Separar completamente:

## Cliente

Responsável por:

- pedidos
- experiência mobile
- QR Code
- acompanhamento

---

## Operação

Responsável por:

- estoque
- preparo
- gestão operacional
- vendas
- produção

---

# Objetivo Final

Transformar a arena em um ecossistema operacional completo.

---

# Próximas Etapas

## 1. Tela Operacional de Pedidos QR

Criar no POS frontend:

```txt
Pedidos QR
```

com colunas:

```txt
NOVO
ACEITO
PREPARANDO
PRONTO
ENTREGUE
```

Objetivo:

- operação visual
- fluxo estilo cozinha/bar
- gestão em tempo real

---

## 2. Melhorias Mobile

## Cardápio

Melhorias:

- sticky cart
- drawer de carrinho
- cards compactos
- experiência estilo iFood

---

## Status do Pedido

Melhorias:

- timeline conectada
- animações leves
- feedback visual
- atualização automática elegante

---

# Evoluções Futuras

## QR Code por:

- quadra
- mesa
- lounge
- evento
- torneio

---

# Integrações Futuras

## Pagamento no próprio pedido

Objetivo:

```txt
Cliente pede
↓
Paga no celular
↓
Pedido já chega pago
```

Integrações possíveis:

- PIX
- Mercado Pago
- Stripe
- Apple Pay
- Google Pay

---

# Inteligência Operacional

## Futuro possível

- fila de preparo
- tempo médio de entrega
- dashboard operacional
- analytics de consumo
- produtos mais vendidos
- horários de pico
- integração com IA

---

# Visão de Produto

Objetivo de longo prazo:

Criar uma plataforma operacional completa para arenas esportivas:

- reservas
- pagamentos
- consumo
- operação
- atendimento
- analytics
- automações
- IA

---

# Estado Atual do Projeto

## Já funcionando

✅ POS Service  
✅ Cardápio público  
✅ QR Code  
✅ Criação de pedidos  
✅ Atualização de status  
✅ Frontend cliente  
✅ Fluxo completo ponta a ponta  

---

# Resultado

O sistema já funciona como:

```txt
Mini iFood interno da arena
+
Sistema operacional da arena
```

com arquitetura desacoplada e preparada para crescimento.
