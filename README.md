---

# 🧪 Atividade 08 de Reforço – Node.js + SQLite

---

## 🧱 ETAPA 1 – Criar o ambiente do zero


### 🔹 Passos:

1. Criar um novo repositório no GitHub
2. Abrir no **GitHub Codespaces**
3. No terminal, executar:

```bash
npm init -y
```
---

## 📦 ETAPA 2 – Instalar dependências

```bash
npm install sqlite sqlite3
```

---

## ⚙️ ETAPA 3 – Configurar o projeto

👉 Abrir o `package.json` e adicionar:

```json
"type": "module"
```

### 🧠 Reflexão:

* O que acontece se NÃO colocar `"type": "module"`?

---

## 💻 ETAPA 4 – Criar o código base

👉 Criar o ficheiro `app.js`

Agora cocê deve escrever o código **sem copiar**, apenas com apoio.

### 🔹 Objetivo do código:

* Conectar ao banco
* Criar tabela `usuarios`

👉 Estrutura esperada (o aluno deve tentar lembrar):

* Importações
* Função async
* open()
* db.run()

---

## 🔁 ETAPA 5 – Modificação obrigatória

Agora vem a parte mais importante 👇

👉 O aluno deve **alterar o projeto original**:

### 🔸 Nova estrutura da tabela:

```sql
usuarios(
  id INTEGER PRIMARY KEY,
  nome TEXT,
  idade INTEGER
)
```

### 🧠 Reflexão:

* O que mudou da versão anterior?
* Qual o tipo da coluna `idade`?

---

## ➕ ETAPA 6 – Inserir dados

O aluno deve adicionar no código:

```js
await db.run(
  "INSERT INTO usuarios (nome, idade) VALUES (?, ?)",
  ["Maria", 25]
);
```

### 🧠 Reflexão:

* O que significa o `?` na query?
* Por que não colocar os valores direto na string?

---

## 📄 ETAPA 7 – Listar dados

```js
const usuarios = await db.all("SELECT * FROM usuarios");
console.log(usuarios);
```

### 🧠 Reflexão:

* Qual a diferença entre `run()` e `all()`?
* O que o `console.log` vai mostrar?

---

## ▶️ ETAPA 8 – Executar

```bash
node app.js
```

### ✔️ Você deve verificar:

* Se o ficheiro `banco.db` foi criado
* Se os dados aparecem no terminal

---

## 🚫 ETAPA 9 – Criar .gitignore

Criar ficheiro `.gitignore` com:

```
node_modules/
banco.db
```

### 🧠 Reflexão:

* Por que NÃO devemos enviar `node_modules`?
* Por que cada aluno deve ter seu próprio banco?

---

## 🔄 ETAPA 10 – Desafio final (nível extra)


1. Inserir **mais 2 usuários**
2. Mostrar apenas usuários com idade maior que 20:

```sql
SELECT * FROM usuarios WHERE idade > 20
```

### 🧠 Reflexão:

* O que faz o `WHERE`?
* Como filtrar dados em um banco?

---

🤔 Frase aleatória
"O tambor faz muito barulho mas é vazio por dentro." Barão de Itararé
