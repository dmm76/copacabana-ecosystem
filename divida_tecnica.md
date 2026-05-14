# 📌 Dívida Técnica — Gestão de Usuários e Segurança

## 📅 Data de criação
2026-05-02

## 🧠 Contexto

Durante a implementação do login social (Google) e autenticação híbrida (LOCAL / GOOGLE / LOCAL_GOOGLE), foram priorizadas entregas funcionais para viabilizar o fluxo principal do sistema em produção.

Alguns pontos importantes foram identificados e devem ser tratados posteriormente para garantir maior robustez, segurança e experiência do usuário.

---

## 🚨 Pendências Identificadas

### 🔐 1. Endpoint para atualização de perfil

Criar endpoint autenticado:

PATCH /usuarios/me

Permitir atualização de:

- nome
- telefone

Regras:
- usuário deve estar autenticado (JWT)
- não permitir alteração de email
- não permitir alteração de role
- não permitir alteração de provedorAuth

---

### 🔑 2. Endpoint para alteração/criação de senha

Criar endpoint:

PATCH /usuarios/me/senha

Payload esperado:

{
  "senhaAtual": "string",
  "novaSenha": "string",
  "confirmarSenha": "string"
}

Regras de negócio:

LOCAL → exige senha atual  
LOCAL_GOOGLE → exige senha atual  
GOOGLE → permite criar senha  

Efeito esperado:

GOOGLE → LOCAL_GOOGLE

---

### 🧾 3. Completar cadastro após login Google

Usuários criados via Google podem ficar com dados incompletos:

telefone = null

Ação:
- Criar fluxo no frontend para obrigar completar cadastro
- Redirecionar após login se dados essenciais estiverem ausentes

---

### 🛡️ 4. Segurança adicional (futuro)

- Rate limit para login
- Bloqueio por tentativas inválidas
- Auditoria de login (IP, data, dispositivo)
- Logs estruturados de autenticação

---

### 🔄 5. Recuperação de senha

Implementar fluxo:

esqueci minha senha  
↓  
envio de token (email ou SMS)  
↓  
reset seguro  

---

### 🔗 6. Evolução futura — múltiplos provedores

Atualmente:

ProvedorAuth (enum)

Possível evolução:

Tabela separada de providers

Suportar:
- Google
- Apple
- Facebook
- Email/Senha

---

## ⚙️ Impacto

- Baixo impacto imediato (sistema funcional)
- Médio impacto em UX
- Alto impacto em segurança futura

---

## 🎯 Prioridade

| Item | Prioridade |
|------|-----------|
| Endpoint perfil | Média |
| Alteração de senha | Alta |
| Completar cadastro | Alta |
| Segurança avançada | Média |
| Recuperação de senha | Alta |

---

## 📌 Observações

- Sistema já opera corretamente com autenticação híbrida
- Banco de dados ajustado para suportar usuários sem senha
- Fluxo de criação e login está funcional em produção

---

## 🚀 Status atual

✔ Login local funcionando  
✔ Login Google funcionando  
✔ Vinculação de conta funcionando  
✔ Produção operacional  

---

## 👨‍💻 Responsável

Douglas Monquero
