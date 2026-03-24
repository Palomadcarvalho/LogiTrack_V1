🚚 LogiTrack V1 — Monolito com Concorrência Real

Sistema backend para logística de entregas com controle de concorrência utilizando SQLite + Pessimistic Locking.

📌 Sobre o Projeto

O LogiTrack V1 simula uma plataforma onde:

🏪 Lojistas criam pedidos
🛵 Entregadores aceitam entregas
⚠️ O sistema garante que apenas um entregador aceite cada pedido, mesmo com múltiplas requisições simultâneas
🎯 Objetivo Principal

Resolver condições de corrida (race condition) usando:

BEGIN IMMEDIATE (SQLite)
Transações com better-sqlite3
🧠 Conceito-Chave

Sem controle de concorrência:

2 entregadores → aceitam o mesmo pedido ❌

Com Pessimistic Locking:

100 entregadores → apenas 1 aceita ✅
⚙️ Tecnologias
Node.js (ESM)
Express
SQLite (better-sqlite3)
JWT (autenticação)
bcrypt (hash de senha)
Swagger (documentação)
worker_threads (teste de concorrência)
📁 Estrutura do Projeto
logitrack-v1/
├── server.js
├── config/
├── database/
├── routes/
├── middleware/
├── .env
🔐 Variáveis de Ambiente

Crie um arquivo .env:

PORT=3001
JWT_SECRET=logitrack-super-secret-v1
NODE_ENV=development
▶️ Como Executar
# instalar dependências
npm install

# rodar em desenvolvimento
npm run dev

Servidor disponível em:

API: http://localhost:3001
Docs Swagger: http://localhost:3001/docs
Health check: http://localhost:3001/health
🔑 Autenticação
Registrar usuário
POST /api/auth/register
Login
POST /api/auth/login
📦 Pedidos
Criar pedido (lojista)
POST /api/orders
Listar pedidos
GET /api/orders
🚨 Aceitar pedido (ponto crítico)
POST /api/orders/:id/accept

✔ Implementado com Pessimistic Locking

🔒 Como Funciona o Lock
db.transaction(() => {
  // BEGIN IMMEDIATE

  const order = SELECT ...

  if (order.status !== 'disponivel') throw error

  UPDATE orders ...
})
Garantia:
Apenas uma transação escreve por vez
Evita race condition
Mantém consistência (ACID)
🧪 Teste de Concorrência

Execute:

node teste_concorrencia.js <ORDER_ID> <TOKENS...>
Resultado esperado:
1 sucesso (HTTP 200)
N-1 falhas (HTTP 409)

✔ Prova que o sistema está correto

📊 SQLite vs PostgreSQL
Característica	SQLite	PostgreSQL
Lock	Banco inteiro	Por linha
Concorrência	Baixa	Alta
Uso ideal	Estudo/lab	Produção
⚠️ Limitações
Lock global (menos escalável)
Não ideal para alta concorrência
Sem distribuição real
🧪 Exercícios Sugeridos
Implementar cancelamento de pedido
Criar dashboard do lojista
Remover locking e observar erro
Implementar Optimistic Locking
📚 Conceitos Aplicados
ACID (Isolamento)
Race Condition
Pessimistic Locking
Transações em banco
APIs REST
Autenticação com JWT
✅ Resultado Esperado
Apenas 1 entregador aceita o pedido
Sistema consistente sob concorrência
Teste comprova ausência de race condition
👨‍💻 Autor

Projeto acadêmico — Engenharia de Software
PUC Minas
