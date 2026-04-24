# 🚗 AutoPeças API

API REST desenvolvida com **Spring Boot** para gerenciamento de produtos de uma loja de autopeças.

---

# 👧🏾 Integrante
 Manuela de Lacerda Soares  RM 564887

 ---

## 📌 Tecnologias utilizadas

* Java 17+
* Spring Boot
* Spring Data JPA
* H2 Database
* Jakarta Validation

---

## 🚀 Como executar o projeto

1. Clone o repositório
2. Abra na IDE (IntelliJ ou VS Code)
3. Execute a classe:

```
AutopecasApplication.java
```

4. A API estará disponível em:

```
http://localhost:8080
```

---

## 🧪 Testes no Insomnia / Postman

---

# 📦 CRUD de Produtos

---

## ➕ Criar Produto

**POST** `/produtos`

### Body (JSON)

```json
{
  "nome": "Pastilha de Freio",
  "preco": 120.0,
  "estoque": 10
}
```

---

## 📥 Listar Produtos

**GET** `/produtos`

---

## 🔍 Buscar Produto por ID

**GET** `/produtos/{id}`

### Exemplo:

```
GET /produtos/1
```

---

## ✏️ Atualizar Produto

**PUT** `/produtos/{id}`

### Exemplo:

```
PUT /produtos/1
```

### Body:

```json
{
  "nome": "Pastilha Premium",
  "preco": 150.0,
  "estoque": 8
}
```

---

## 🗑️ Deletar Produto

**DELETE** `/produtos/{id}`

### Exemplo:

```
DELETE /produtos/1
```

---

# 🔍 Endpoints de Busca

---

## 🔎 Buscar por Nome

**GET** `/produtos/buscar/nome?nome=freio`

---

## 💰 Buscar por Preço

**GET** `/produtos/buscar/preco?preco=100`

> Retorna produtos com preço maior que o valor informado.

---

## 🏷️ Buscar por Categoria

**GET** `/produtos/buscar/categoria?categoria=motor`

---

# 📊 Paginação e Ordenação

---

## 📄 Paginação

```
GET /produtos?page=0&size=5
```

---

## 📉 Ordenação

```
GET /produtos?sort=preco,desc
```

---

# 📦 Projection (Resumo)

---

## 📌 Listar resumo dos produtos

**GET** `/produtos/resumo`

### Retorno:

```json
[
  {
    "nome": "Pastilha de Freio",
    "preco": 120.0
  }
]
```

---

# ❌ Tratamento de erros

A API retorna:

* `400 Bad Request` → erro de validação
* `404 Not Found` → recurso não encontrado
* `500 Internal Server Error` → erro interno

---

# 🧠 Validações aplicadas

* Nome obrigatório (`@NotBlank`)
* Preço obrigatório (`@NotNull`)
* Regras de integridade via JPA

---

# 🧪 Exemplos de erros

### ❌ JSON inválido

```json
{
  "nome": "",
  "preco": null
}
```

➡ Retorna erro de validação.

---

# 📌 Observações

* O banco H2 é **em memória**, os dados são apagados ao reiniciar a aplicação.
* Utilize ferramentas como **Insomnia** ou **Postman** para testes.

---

# 👨‍💻 Autor

Projeto desenvolvido para fins acadêmicos (FIAP - ADS).

---
