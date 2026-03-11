# 💰 Assistente Financeiro Virtual com n8n

Um **assistente financeiro automatizado** criado com **n8n** que interpreta mensagens em linguagem natural e transforma automaticamente em registros financeiros estruturados.

O sistema usa **IA para extrair informações financeiras** (tipo, valor, categoria, data) a partir de mensagens do usuário e gera um JSON estruturado que pode ser armazenado em bancos de dados, planilhas ou sistemas financeiros.

---

# 🚀 Funcionalidades

* 📩 Processa mensagens financeiras em linguagem natural
* 🤖 Usa IA para interpretar despesas e receitas
* 📊 Converte mensagens em **JSON estruturado**
* 🧾 Identifica automaticamente:

  * Tipo (receita ou despesa)
  * Descrição
  * Categoria
  * Valor
  * Data
* 🔗 Pode ser integrado com:

  * Google Sheets
  * Notion
  * Airtable
  * Banco de dados
  * Apps de finanças

---

# 🧠 Exemplo de Uso

### Entrada (mensagem do usuário)

```
Gastei 30 no Uber hoje
```

### Saída (JSON estruturado)

```json
{
  "tipo": "despesa",
  "descricao": "uber",
  "categoria": "transporte",
  "valor": 30,
  "data": "2026-03-10"
}
```

---

### Outro exemplo

Entrada:

```
Recebi 5000 de salário
```

Saída:

```json
{
  "tipo": "receita",
  "descricao": "salário",
  "categoria": "trabalho",
  "valor": 5000,
  "data": "2026-03-10"
}
```

---

# 🏗️ Arquitetura do Workflow

Fluxo simplificado:

```
Mensagem do usuário
        ↓
Node de IA (extração de dados)
        ↓
Estruturação em JSON
        ↓
Envio para sistema financeiro
```

---

# ⚙️ Como usar

### 1️⃣ Importar o workflow

1. Baixe o arquivo:

```
Projeto Assistente financeiro virtual (pronto).json
```

2. Abra o n8n

3. Clique em:

```
Import Workflow
```

4. Selecione o arquivo JSON

---

### 2️⃣ Configurar o modelo de IA

O workflow utiliza um **modelo de linguagem** para extrair os dados da mensagem.

Você pode conectar:

* OpenAI
* Ollama
* Azure OpenAI
* outros provedores compatíveis

---

### 3️⃣ Conectar destino dos dados

Você pode salvar os dados em:

* Google Sheets
* Notion
* Airtable
* PostgreSQL
* MySQL
* MongoDB

---

# 📂 Estrutura do Projeto

```
assistente-financeiro-n8n
│
├── workflow.json
├── README.md
└── screenshots
    └── workflow.png
```

---

# 💡 Possíveis melhorias

Algumas melhorias que podem ser adicionadas ao projeto:

* 📊 Dashboard de gastos mensais
* 📱 Integração com Telegram ou WhatsApp
* 🏷️ Classificação automática de categorias
* 📈 Relatórios financeiros
* 💳 Controle de orçamento mensal
* 🔔 Alertas de gastos altos

---

# 🎯 Objetivo do Projeto

Este projeto demonstra como utilizar **automação + IA** para transformar mensagens simples em **dados financeiros estruturados**, permitindo a criação de sistemas de controle financeiro automatizados.

É um exemplo prático de uso de **IA aplicada à automação de workflows**.

---

# 🛠️ Tecnologias Utilizadas

* n8n
* IA / LLM
* JSON
* Automação de workflows

---

# 📜 Licença

Este projeto está disponível sob a licença MIT.

---

# 👨‍💻 Autor

Projeto desenvolvido como demonstração de automação com n8n e IA para gerenciamento financeiro.
