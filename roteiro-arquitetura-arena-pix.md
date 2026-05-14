# 🧭 Roteiro da Arquitetura — App de Arena + Pix

Este documento descreve a evolução arquitetural do sistema de reservas da arena com integração Pix, começando por um MVP simples e evoluindo gradualmente para uma arquitetura distribuída, modular e orientada a eventos.

---

## 🟢 Fase 1 — Simples: MVP funcionando

### Arquitetura

```txt
Frontend → Backend → Mercado Pago
```

### Fluxo

1. Cliente cria uma reserva.
2. Backend cria o Pix no Mercado Pago.
3. Cliente realiza o pagamento.
4. Webhook do Mercado Pago chega no backend.
5. Backend confirma a reserva.

### Componentes

- 1 backend.
- 1 banco de dados.
- Integração direta com Mercado Pago.

### Objetivo

Funcionar rápido, validar a regra de negócio e colocar o fluxo principal em produção.

---

## 🟡 Fase 2 — Organização interna

### Arquitetura

Backend modularizado:

```txt
backend
├── reservas
├── pagamentos
├── usuarios
```

### Melhorias

- Criar `PaymentService`.
- Criar `MercadoPagoProvider`.
- Organizar o recebimento de webhooks.
- Separar melhor as responsabilidades internas do backend.

### Objetivo

Deixar o código mais limpo, testável e preparado para crescer.

---

## 🔵 Fase 3 — Separação de serviços

### Arquitetura

```txt
Backend Principal → Payment Service → Mercado Pago
```

### Fluxo

1. Backend cria a reserva.
2. Backend chama o Payment Service.
3. Payment Service cria o Pix no Mercado Pago.
4. Webhook chega no Payment Service.
5. Payment Service avisa o Backend.
6. Backend confirma a reserva.

### Objetivo

Desacoplar a regra de pagamento da regra principal de reservas.

---

## 🟣 Fase 4 — Introdução de eventos: a “dança”

### Arquitetura

```txt
Backend ↔ RabbitMQ ↔ Payment Service
```

### Evento para criar Pix

```txt
payment.create_pix_requested
        ↓
Payment Service consome
        ↓
Cria Pix no Mercado Pago
```

### Evento de confirmação

```txt
Webhook Mercado Pago
        ↓
payment.confirmed
        ↓
Backend consome
        ↓
Confirma reserva
```

### Objetivo

Entrar em uma arquitetura assíncrona orientada a eventos.

---

## 🟠 Fase 5 — Escalando com novos serviços

### Arquitetura

```txt
payment.confirmed
       ↓
   RabbitMQ
   ↓   ↓   ↓
Backend  Notification  Invoice
```

### Exemplos de responsabilidades

- Backend confirma a reserva.
- Notification envia mensagem para o cliente.
- Invoice gera nota fiscal ou comprovante.

### Objetivo

Permitir crescimento do sistema sem quebrar o núcleo principal.

---

## 🟤 Fase 6 — WhatsApp Service

### Evento

```txt
notification.whatsapp.requested
       ↓
WhatsApp Service
```

### Papel do WhatsApp Service

O WhatsApp Service deve ser apenas o entregador da mensagem.

Ele recebe:

- número do cliente;
- mensagem pronta;
- dados mínimos para envio;
- identificador de rastreio/log.

Ele faz:

1. Envia a mensagem pelo provedor de WhatsApp.
2. Registra sucesso ou erro.
3. Pode publicar um evento de resultado, se necessário.

### Importante

O WhatsApp Service é o carteiro, não o cérebro.

Ele não deve decidir qual mensagem enviar. Ele apenas entrega a mensagem recebida.

---

## 🔴 Fase 7 — Notification Service

### Arquitetura

```txt
payment.confirmed
       ↓
Notification Service
       ↓
notification.whatsapp.requested
       ↓
WhatsApp Service
```

### Responsabilidades

#### Notification Service

É o cérebro da comunicação.

Decide:

- quando enviar mensagem;
- qual mensagem enviar;
- qual canal utilizar;
- quais templates aplicar;
- se deve enviar WhatsApp, e-mail, SMS ou push.

#### WhatsApp Service

É o entregador.

Executa:

- envio da mensagem;
- log de sucesso;
- log de erro;
- retry técnico, se necessário.

### Objetivo

Separar a lógica de mensagem do envio da mensagem.

---

# 🧠 Princípios aprendidos

## 1. Backend é o dono da regra de negócio

Pagamento não decide nada.

O Payment Service informa que o pagamento foi confirmado, mas quem decide se a reserva será confirmada é o Backend principal.

```txt
Payment Service → informa pagamento
Backend → aplica regra de negócio
```

---

## 2. Eventos são o coração do sistema

O evento principal é:

```txt
payment.confirmed
```

Esse evento funciona como gatilho para outras partes do sistema:

- confirmar reserva;
- enviar notificação;
- gerar comprovante;
- atualizar histórico;
- acionar outros serviços futuros.

---

## 3. Serviços não precisam se conhecer diretamente

Em uma arquitetura orientada a eventos, os serviços não ficam chamando uns aos outros o tempo todo.

Eles publicam e consomem eventos.

```txt
Serviço A publica evento
Serviço B escuta evento
Serviço C escuta evento
```

Isso reduz acoplamento e facilita o crescimento do sistema.

---

## 4. Comece simples e evolua

A evolução natural do projeto pode ser:

```txt
HTTP direto
   ↓
HTTP com retry
   ↓
RabbitMQ
   ↓
Arquitetura event-driven
```

O sistema não precisa nascer complexo.

Primeiro ele precisa funcionar. Depois ele pode evoluir com segurança.

---

## 5. Separe responsabilidades

Cada parte do sistema deve ter uma responsabilidade clara.

```txt
Payment Service      → pagamento
Backend Principal    → regra de negócio
Notification Service → decisão de mensagem
WhatsApp Service     → envio da mensagem
Invoice Service      → nota/comprovante
RabbitMQ             → comunicação por eventos
```

---

# 🧱 Arquitetura final — visão completa

```txt
                ┌──────────────┐
                │  Frontend    │
                └──────┬───────┘
                       ↓
                ┌──────────────┐
                │   Backend    │
                └──────┬───────┘
                       ↓
                ┌──────────────┐
                │   RabbitMQ   │
                └──────┬───────┘
        ┌──────────────┼──────────────┐
        ↓              ↓              ↓
┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│ Payment Svc  │ │ Notification │ │   Outros     │
└──────┬───────┘ └──────┬───────┘ └──────────────┘
       ↓                ↓
 Mercado Pago     WhatsApp Service
```

---

# 🚀 Resumo final

A evolução do sistema parte de uma pergunta simples:

> Como integrar Pix no sistema de reservas?

E chega em uma visão mais madura:

> Como construir um sistema distribuído, escalável e orientado a eventos?

O caminho recomendado é evoluir por etapas:

1. Fazer o Pix funcionar no backend principal.
2. Organizar o código internamente.
3. Separar pagamento em um serviço próprio.
4. Introduzir RabbitMQ.
5. Publicar eventos importantes.
6. Criar serviços consumidores.
7. Separar notificação da entrega por WhatsApp.

---

# 📌 Próximos passos sugeridos

## Curto prazo

- Implementar Pix direto no backend principal.
- Criar tabela de pagamentos.
- Criar endpoint de webhook do Mercado Pago.
- Confirmar reserva apenas após pagamento aprovado.

## Médio prazo

- Criar `PaymentService` interno.
- Criar provider específico para Mercado Pago.
- Criar DTOs para pagamento e webhook.
- Adicionar logs e tratamento de erro.

## Longo prazo

- Separar Payment Service.
- Subir RabbitMQ com Docker.
- Publicar eventos como `payment.confirmed`.
- Criar Notification Service.
- Criar WhatsApp Service.

---

# 🧩 Nomes de eventos sugeridos

```txt
payment.create_pix_requested
payment.pix_created
payment.confirmed
payment.failed
payment.expired
reservation.confirm_requested
reservation.confirmed
notification.whatsapp.requested
notification.whatsapp.sent
notification.whatsapp.failed
```

---

# ✅ Regra de ouro

> Pagamento informa. Backend decide. Eventos conectam. Serviços executam.
