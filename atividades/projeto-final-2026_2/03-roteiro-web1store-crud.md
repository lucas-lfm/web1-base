# **Roteiro 03 — CRUD Completo e Consultas Avançadas na API REST**

> **Contexto:** neste roteiro, você irá ampliar a API `web1-store`, implementando as operações de atualização e exclusão de produtos, além de filtros e busca na listagem. A aplicação continuará utilizando Node.js, Express, PostgreSQL, Supabase e Prisma ORM 8. Ao final, a API deverá oferecer as principais operações de gerenciamento de produtos por meio de endpoints REST.

## **📌 Instruções para Entrega**

- Realize as alterações no repositório do projeto `web1-store`, utilizando como ponto de partida a branch `feat/bd-prisma`.
- Mantenha a organização do código em módulos: `routes`, `controllers`, `repositories` e `prisma`.
- Preserve a conexão com o banco de dados Supabase e o modelo `Produto` já implementados.
- Não versione o arquivo `.env` nem publique a senha ou a URI de conexão com o banco.
- Utilize commits frequentes e mensagens descritivas, seguindo o padrão Conventional Commits. Exemplos:
  - `✨ feat: implementar atualização de produtos`
  - `✨ feat: adicionar exclusão de produtos`
  - `✨ feat: implementar filtros na listagem de produtos`
  - `🐛 fix: corrigir validação de dados na atualização`
  - `📚 docs: atualizar documentação dos endpoints`
- Ao finalizar, atualize o `README.md` com as instruções para executar e testar os novos endpoints.
- Preserve o funcionamento das operações já implementadas: listagem, busca por ID e cadastro de produtos.

## **Pré-requisitos**

- Node.js 24.11 ou superior.
- `npm` disponível no terminal.
- Projeto `web1-store` com a refatoração para Supabase e Prisma ORM 8 concluída.
- Banco de dados PostgreSQL criado e configurado no Supabase.
- Variável `DATABASE_URL` configurada no arquivo `.env`.
- Cliente HTTP para testes, como Postman ou Insomnia.
- Conhecimentos sobre métodos HTTP, rotas, controllers, repositories e operações básicas com Prisma ORM.

## **Estrutura atual do projeto**

O projeto já possui a seguinte organização:

```text
web1-store/
├── src/
│   ├── controllers/
│   │   └── produtoController.js
│   ├── repositories/
│   │   └── produtoRepository.js
│   ├── routes/
│   │   └── produtoRoutes.js
│   └── prisma/
│       ├── contract.prisma
│       ├── contract.json
│       ├── contract.d.ts
│       └── db.ts
├── migrations/
├── prisma.config.ts
├── app.js
└── package.json
```

Atualmente, a API disponibiliza três operações:

- `GET /produtos`: lista todos os produtos.
- `GET /produtos/:id`: busca um produto pelo identificador.
- `POST /produtos`: cadastra um novo produto.

Nesta atividade, você irá implementar as operações restantes e ampliar a funcionalidade de listagem.

> **📌 Importante:**
>
> Não será necessário alterar o modelo `Produto`, criar novas tabelas ou executar novas migrações. A estrutura do banco de dados já atende às funcionalidades desta atividade.

---

## **1️⃣ Etapa 1: Compreendendo as operações de atualização**

> **🎯 Objetivo:**
>
> - Compreender a diferença entre atualização integral e atualização parcial de recursos.
> - Identificar o comportamento esperado dos métodos HTTP `PUT` e `PATCH`.

Em uma API REST, a atualização de um recurso pode ocorrer de duas maneiras:

- **PUT:** substitui os dados editáveis de um recurso.
- **PATCH:** modifica somente os campos informados na requisição.

Considere o seguinte produto cadastrado:

```json
{
  "id": 1,
  "nome": "Mouse Gamer",
  "preco": 99.9,
  "categoria": "Informática"
}
```

### **1. Atualização integral com PUT**

Para substituir os dados do produto, utilize:

```http
PUT http://localhost:3000/produtos/1
Content-Type: application/json
```

Corpo da requisição:

```json
{
  "nome": "Mouse Gamer RGB",
  "preco": 129.9,
  "categoria": "Periféricos"
}
```

Nesse caso, os três campos editáveis são enviados na requisição e seus valores serão atualizados.

O identificador não deve ser informado no corpo, pois ele já está presente na URL.

### **2. Atualização parcial com PATCH**

Para modificar somente o preço do produto, utilize:

```http
PATCH http://localhost:3000/produtos/1
Content-Type: application/json
```

Corpo da requisição:

```json
{
  "preco": 149.9
}
```

Nesse caso, somente o preço deverá ser atualizado. O nome e a categoria deverão permanecer inalterados.

> **📌 Atenção:**
>
> O comportamento de `PUT` e `PATCH` deverá ser diferente na implementação. Não utilize a mesma validação para os dois métodos sem considerar essa distinção.

---

## **2️⃣ Etapa 2: Implementando a atualização no Repository**

> **🎯 Objetivo:**
>
> - Implementar a operação de atualização de um produto no banco de dados.
> - Utilizar o Prisma ORM 8 para localizar e modificar um registro.

### **1. Analisando a implementação atual**

Abra o arquivo:

```text
src/repositories/produtoRepository.js
```

Atualmente, o módulo disponibiliza as seguintes funções:

```js
buscarTodosProdutos()
buscarPorId(id)
cadastrarProduto(dadosProduto)
```

Você deverá adicionar uma nova função:

```js
atualizarProduto(id, dadosProduto)
```

Essa função receberá o identificador do produto e os campos que deverão ser atualizados.

### **2. Conhecendo a operação update() do Prisma ORM 8**

No Prisma ORM 8, podemos atualizar um registro utilizando `where()` e `update()`:

```js
const produtoAtualizado = await db.orm.public.Produto
  .where({ id })
  .update({
    nome: "Mouse Gamer RGB",
    preco: "129.90",
    categoria: "Periféricos",
  });
```

Observe que:

- `where({ id })` identifica o registro que será atualizado.
- `update({...})` informa os campos e valores que serão modificados.
- A operação retorna o registro atualizado.
- Se nenhum registro corresponder ao filtro, o resultado será `null`.

> **📌 Atenção:**
>
> No Prisma ORM 8, a operação `update()` precisa ser precedida por um filtro `where()`. Além disso, a forma de passar os dados é diretamente pelo objeto de campos, sem utilizar o formato `data: { ... }` das versões anteriores.

### **3. Implementando a função no Repository**

Adicione a função `atualizarProduto()` ao módulo `produtoRepository.js`.

A implementação deverá:

1. Receber `id` e `dadosProduto`.
2. Localizar o produto pelo identificador.
3. Atualizar os campos recebidos.
4. Retornar o registro atualizado ou `null`, caso não exista.

Para o campo `preco`, mantenha a conversão para uma string com duas casas decimais, conforme a definição `NumericString(10, 2)` do contrato Prisma.

> **📌 Desafio:**
>
> A função deverá funcionar tanto para uma atualização integral quanto para uma atualização parcial. Isso significa que ela deverá atualizar somente os campos presentes em `dadosProduto`.

Ao concluir, exporte a nova função junto com as demais funções do repositório.

---

## **3️⃣ Etapa 3: Implementando PUT e PATCH no Controller**

> **🎯 Objetivo:**
>
> - Implementar os métodos responsáveis por atualizar os produtos.
> - Validar os dados recebidos nas requisições.
> - Retornar respostas HTTP adequadas para cada situação.

Abra o arquivo:

```text
src/controllers/produtoController.js
```

Atualmente, o controller possui as funções de listagem, busca por ID e cadastro.

Você deverá implementar duas novas funções:

```js
atualizarProdutoCompleto(req, res)
atualizarProdutoParcial(req, res)
```

### **1. Atualização integral — PUT**

A função `atualizarProdutoCompleto()` deverá:

1. Obter o identificador por meio de `req.params.id`.
2. Verificar se o identificador é um número inteiro positivo.
3. Verificar se o corpo da requisição contém os campos `nome`, `preco` e `categoria`.
4. Validar os tipos e os valores recebidos.
5. Consultar e atualizar o produto por meio do Repository.
6. Retornar o produto atualizado ou uma resposta de erro.

Para a validação dos dados, considere as seguintes regras:

| Campo | Regra |
|---|---|
| `nome` | Deve ser uma string não vazia |
| `preco` | Deve ser um número finito maior ou igual a zero |
| `categoria` | Deve ser uma string não vazia |

A requisição deverá conter todos os campos editáveis, mesmo que algum deles mantenha seu valor anterior.

### **2. Atualização parcial — PATCH**

A função `atualizarProdutoParcial()` deverá:

1. Obter e validar o identificador do produto.
2. Verificar se o corpo da requisição é um objeto válido.
3. Verificar se pelo menos um campo editável foi enviado.
4. Validar somente os campos recebidos.
5. Atualizar exclusivamente os campos informados.
6. Retornar o produto atualizado ou uma resposta de erro.

Por exemplo, considere:

```json
{
  "preco": 179.9
}
```

Somente o preço deverá ser modificado.

Se o corpo da requisição estiver vazio, a API deverá retornar uma resposta indicando que não há dados para atualizar.

### **3. Regras de validação**

Considere as seguintes situações:

| Situação | Comportamento esperado |
|---|---|
| ID inválido | Retornar `400 Bad Request` |
| Produto inexistente | Retornar `404 Not Found` |
| Campo obrigatório ausente no PUT | Retornar `422 Unprocessable Content` |
| Valor inválido em qualquer campo recebido | Retornar `422 Unprocessable Content` |
| Corpo vazio no PATCH | Retornar `422 Unprocessable Content` |
| Atualização realizada | Retornar `200 OK` |

> **📌 Importante:**
>
> Utilize `return` ao enviar uma resposta de erro. Isso interrompe a execução da função e evita que a aplicação tente enviar mais de uma resposta para a mesma requisição.
>
> Não permita que o cliente altere o identificador ou os campos de controle `createdAt` e `updatedAt`. O identificador é definido pelo banco, e as datas são administradas pelo modelo Prisma.

### **4. Implementando as funções**

Implemente as funções `atualizarProdutoCompleto()` e `atualizarProdutoParcial()` no controller.

Reaproveite as funções de validação existentes ou crie funções auxiliares quando isso evitar repetição de código.

Não se esqueça de importar `atualizarProduto` do Repository e exportar as duas novas funções do Controller.

---

## **4️⃣ Etapa 4: Registrando as rotas de atualização**

> **🎯 Objetivo:**
>
> - Disponibilizar os endpoints de atualização na API.
> - Associar os métodos HTTP às funções correspondentes do Controller.

Abra o arquivo:

```text
src/routes/produtoRoutes.js
```

Atualmente, temos:

```js
router.get("/", buscarProdutos);
router.get("/:id", buscarProdutoPorId);
router.post("/", salvarProduto);
```

Adicione as rotas de atualização:

```js
router.put("/:id", atualizarProdutoCompleto);
router.patch("/:id", atualizarProdutoParcial);
```

Não se esqueça de importar as funções correspondentes do Controller.

Ao finalizar, a API deverá reconhecer:

| Método | Rota | Descrição |
|---|---|---|
| `PUT` | `/produtos/:id` | Atualiza todos os campos editáveis |
| `PATCH` | `/produtos/:id` | Atualiza campos específicos |

---

## **5️⃣ Etapa 5: Implementando a exclusão de produtos**

> **🎯 Objetivo:**
>
> - Implementar a exclusão de produtos no PostgreSQL.
> - Utilizar o método HTTP `DELETE`.
> - Tratar situações em que o produto não existe.

### **1. Conhecendo a operação delete() do Prisma ORM 8**

No Prisma ORM 8, a exclusão de um registro pode ser realizada utilizando:

```js
const produtoExcluido = await db.orm.public.Produto
  .where({ id })
  .delete();
```

Observe que:

- `where({ id })` identifica o registro que será excluído.
- `delete()` realiza a exclusão.
- A operação retorna o registro excluído.
- Se nenhum registro corresponder ao filtro, o resultado será `null`.

### **2. Implementando a função no Repository**

Abra:

```text
src/repositories/produtoRepository.js
```

Adicione a função:

```js
excluirProduto(id)
```

Ela deverá receber o identificador, localizar o registro e executar a operação de exclusão utilizando o Prisma ORM 8.

Retorne o resultado da operação para que o Controller possa verificar se o produto existia.

### **3. Implementando a função no Controller**

Abra:

```text
src/controllers/produtoController.js
```

Adicione a função:

```js
excluirProduto(req, res)
```

Essa função deverá:

1. Obter o ID por meio de `req.params.id`.
2. Validar se o identificador é um número inteiro positivo.
3. Solicitar a exclusão ao Repository.
4. Verificar se o produto foi encontrado.
5. Retornar a resposta HTTP adequada.

Considere os seguintes comportamentos:

| Situação | Resposta |
|---|---|
| ID inválido | `400 Bad Request` |
| Produto inexistente | `404 Not Found` |
| Produto excluído | `204 No Content` |

> **📌 Por que utilizar 204 No Content?**
>
> O código `204` indica que a operação foi realizada com sucesso, mas não há conteúdo a ser enviado no corpo da resposta.
>
> Portanto, após uma exclusão bem-sucedida, não envie um objeto JSON. Utilize:
>
> ```js
> return res.status(204).send();
> ```

### **4. Registrando a rota DELETE**

No arquivo `produtoRoutes.js`, adicione:

```js
router.delete("/:id", excluirProduto);
```

Importe a função `excluirProduto` do Controller.

A partir desse momento, a API deverá disponibilizar:

```http
DELETE http://localhost:3000/produtos/1
```

---

## **6️⃣ Etapa 6: Implementando filtros e busca de produtos**

> **🎯 Objetivo:**
>
> - Ampliar a listagem de produtos com filtros.
> - Utilizar parâmetros de consulta HTTP.
> - Construir consultas filtradas utilizando o Prisma ORM 8.

Até o momento, a listagem de produtos retorna todos os registros:

```http
GET http://localhost:3000/produtos
```

Agora, você deverá permitir que o cliente solicite produtos de acordo com critérios específicos.

### **1. Conhecendo os parâmetros de consulta**

Os parâmetros de consulta são informados na URL após o caractere `?`.

Por exemplo:

```http
GET http://localhost:3000/produtos?categoria=Informática
```

Nesse caso, `categoria` é um parâmetro de consulta e `Informática` é seu valor.

No Express, esses parâmetros podem ser acessados por meio de:

```js
req.query
```

Exemplo:

```js
const { categoria, busca } = req.query;
```

### **2. Filtro por categoria**

Implemente a possibilidade de listar somente os produtos de uma determinada categoria.

Exemplo:

```http
GET http://localhost:3000/produtos?categoria=Informática
```

A consulta deverá retornar somente os produtos cuja categoria corresponda ao valor informado.

No Prisma ORM 8, podemos realizar uma consulta com igualdade utilizando:

```js
const produtos = await db.orm.public.Produto
  .where({ categoria: "Informática" })
  .all();
```

### **3. Busca por nome**

Agora, implemente a busca de produtos pelo nome.

Exemplo:

```http
GET http://localhost:3000/produtos?busca=mouse
```

A busca deverá localizar produtos que contenham o termo informado no nome, independentemente de letras maiúsculas ou minúsculas.

No PostgreSQL, o Prisma ORM 8 disponibiliza o operador `ilike()` para comparações textuais sem diferenciação entre maiúsculas e minúsculas.

Exemplo:

```js
const produtos = await db.orm.public.Produto
  .where((p) => p.nome.ilike("%mouse%"))
  .all();
```

Observe que o caractere `%` representa qualquer sequência de caracteres.

Assim, a consulta poderá localizar nomes como:

- Mouse Gamer
- Mouse Sem Fio
- MOUSE RGB

### **4. Combinando filtros**

A API também deverá permitir a utilização simultânea dos parâmetros.

Exemplo:

```http
GET http://localhost:3000/produtos?categoria=Informática&busca=mouse
```

Nesse caso, deverão ser retornados somente os produtos que atendam aos dois critérios:

- Pertencer à categoria `Informática`.
- Possuir o termo `mouse` no nome.

Os filtros devem ser combinados utilizando a condição lógica **AND**.

Para isso, o Prisma ORM 8 permite utilizar a função `and()`:

```js
import { and } from "@prisma/orm-postgres/orm-client";
```

Exemplo de consulta:

```js
const produtos = await db.orm.public.Produto
  .where((p) =>
    and(
      p.categoria.eq("Informática"),
      p.nome.ilike("%mouse%")
    )
  )
  .all();
```

### **5. Refatorando a função buscarTodosProdutos()**

Abra:

```text
src/repositories/produtoRepository.js
```

Atualmente, a função `buscarTodosProdutos()` retorna todos os registros:

```js
async function buscarTodosProdutos() {
  return await db.orm.public.Produto.all();
}
```

Modifique sua implementação para receber os parâmetros de consulta:

```js
buscarTodosProdutos(filtros)
```

A função deverá considerar as seguintes possibilidades:

| Categoria | Busca | Comportamento |
|---|---|---|
| Não informada | Não informada | Retorna todos os produtos |
| Informada | Não informada | Filtra por categoria |
| Não informada | Informada | Busca pelo nome |
| Informada | Informada | Aplica os dois filtros simultaneamente |

Utilize `where()`, `ilike()` e `and()` conforme necessário.

> **📌 Atenção:**
>
> - A busca por nome deverá ignorar diferenças entre letras maiúsculas e minúsculas.
> - Os filtros devem ser aplicados no banco de dados, e não depois de recuperar todos os registros para filtrá-los em JavaScript.
> - Não concatene valores recebidos do usuário diretamente em comandos SQL. Utilize os mecanismos de consulta do Prisma ORM.

### **6. Adaptando o Controller**

No Controller, a função `buscarProdutos()` deverá obter os parâmetros enviados pelo cliente:

```js
const { categoria, busca } = req.query;
```

Em seguida, deverá encaminhá-los ao Repository:

```js
const produtos = await buscarTodosProdutos({
  categoria,
  busca,
});
```

Mantenha a utilização da função `formatarProduto()` para converter o preço retornado pelo Prisma ORM em número, preservando o formato das respostas da API.

### **7. Exemplos de utilização**

Depois da implementação, os seguintes endereços deverão funcionar:

**Listar todos os produtos:**

```http
GET http://localhost:3000/produtos
```

**Filtrar por categoria:**

```http
GET http://localhost:3000/produtos?categoria=Informática
```

**Buscar pelo nome:**

```http
GET http://localhost:3000/produtos?busca=mouse
```

**Combinar os filtros:**

```http
GET http://localhost:3000/produtos?categoria=Informática&busca=mouse
```

---

## **7️⃣ Etapa 7: Revisando o tratamento de erros**

> **🎯 Objetivo:**
>
> - Revisar o comportamento da API diante de requisições inválidas.
> - Garantir que as funções interrompam sua execução após enviar uma resposta de erro.
> - Preservar respostas HTTP coerentes com o resultado das operações.

Durante a implementação, revise as funções dos Controllers e verifique os seguintes pontos:

1. Os identificadores são validados antes de realizar operações no banco?
2. As respostas de erro utilizam `return` para interromper a execução?
3. Os produtos inexistentes são tratados corretamente?
4. Os dados recebidos são validados antes de serem enviados ao Repository?
5. A exclusão retorna `204` sem corpo de resposta?
6. As operações de atualização retornam o produto atualizado?

O Express 5 encaminha automaticamente rejeições de Promises das funções de rota e middleware para o fluxo de tratamento de erros. Portanto, não é necessário implementar um `try/catch` repetitivo em todas as funções apenas para encaminhar erros inesperados.

> **📌 Importante:**
>
> Nesta atividade, o foco é a implementação do CRUD e das consultas. Não será necessário desenvolver um sistema completo de tratamento centralizado de erros. O aprofundamento em middleware de erros poderá ser realizado em uma prática posterior.

---

## **8️⃣ Etapa 8: Testando os endpoints da API**

> **🎯 Objetivo:**
>
> - Verificar o funcionamento das operações de atualização, exclusão, filtros e busca.
> - Validar os códigos de resposta HTTP.
> - Confirmar que as alterações são persistidas no PostgreSQL.

### **1. Iniciando o servidor**

Na raiz do projeto, execute:

```bash
npm run dev
```

### **2. Testando a atualização integral — PUT**

Envie:

```http
PUT http://localhost:3000/produtos/1
Content-Type: application/json
```

Corpo:

```json
{
  "nome": "Mouse Gamer RGB",
  "preco": 129.9,
  "categoria": "Periféricos"
}
```

Resposta esperada: `200 OK`.

O corpo deverá apresentar os dados atualizados do produto.

### **3. Testando a atualização parcial — PATCH**

Envie:

```http
PATCH http://localhost:3000/produtos/1
Content-Type: application/json
```

Corpo:

```json
{
  "preco": 159.9
}
```

Resposta esperada: `200 OK`.

Confira se somente o preço foi alterado e se o nome e a categoria permaneceram iguais.

### **4. Testando dados inválidos**

Realize os seguintes testes:

**ID inválido:**

```http
PUT http://localhost:3000/produtos/abc
```

Resposta esperada: `400 Bad Request`.

**Produto inexistente:**

```http
PATCH http://localhost:3000/produtos/99999
```

Resposta esperada: `404 Not Found`, considerando que esse produto não exista.

**Preço inválido:**

```json
{
  "preco": -50
}
```

Resposta esperada: `422 Unprocessable Content`.

**Corpo vazio no PATCH:**

```json
{}
```

Resposta esperada: `422 Unprocessable Content`.

### **5. Testando a exclusão — DELETE**

Envie:

```http
DELETE http://localhost:3000/produtos/1
```

Resposta esperada: `204 No Content`.

Em seguida, tente buscar o produto excluído:

```http
GET http://localhost:3000/produtos/1
```

Resposta esperada: `404 Not Found`.

### **6. Testando os filtros**

Execute as seguintes requisições:

| Requisição | Resultado esperado |
|---|---|
| `GET /produtos` | Todos os produtos |
| `GET /produtos?categoria=Informática` | Produtos da categoria Informática |
| `GET /produtos?busca=mouse` | Produtos cujo nome contém mouse |
| `GET /produtos?categoria=Informática&busca=mouse` | Produtos que atendem aos dois critérios |

### **7. Verificando a persistência**

Após realizar as operações:

1. Acesse o painel do Supabase.
2. Abra o **Table Editor**.
3. Localize a tabela `produtos`.
4. Confira as alterações realizadas.
5. Verifique os registros excluídos.
6. Reinicie a API e repita algumas consultas.

As alterações deverão permanecer armazenadas no PostgreSQL, mesmo após reiniciar o servidor.

---

## **9️⃣ Etapa 9: Documentando e organizando o projeto**

> **🎯 Objetivo:**
>
> - Atualizar a documentação da API.
> - Registrar as alterações realizadas utilizando commits descritivos.
> - Apresentar evidências do funcionamento dos novos endpoints.

### **1. Atualizando o README.md**

Atualize o arquivo `README.md` com:

- Descrição do projeto.
- Tecnologias utilizadas.
- Instruções para instalação e configuração.
- Instruções para executar a aplicação.
- Endpoints disponíveis.
- Exemplos de requisições e respostas.
- Códigos HTTP utilizados.

### **2. Registrando os commits**

Utilize commits frequentes e descritivos.

Exemplos:

```bash
git add .
git commit -m "feat: implementar atualização de produtos"
```

```bash
git add .
git commit -m "feat: implementar exclusão de produtos"
```

```bash
git add .
git commit -m "feat: adicionar filtros e busca de produtos"
```

```bash
git add .
git commit -m "docs: atualizar documentação da API"
```

### **3. Evidências de funcionamento**

Registre capturas de tela das requisições realizadas no Postman ou Insomnia, incluindo:

- Atualização integral de um produto.
- Atualização parcial de um produto.
- Exclusão de um produto.
- Busca por nome.
- Filtro por categoria.
- Combinação dos filtros.
- Respostas de erro para situações inválidas.

Organize as evidências em uma pasta do projeto ou em outro local indicado pelo professor.

---

## **Estrutura Final do Projeto**

Após concluir a atividade, a organização deverá ser semelhante a esta:

```text
web1-store/
├── src/
│   ├── controllers/
│   │   └── produtoController.js
│   │
│   ├── repositories/
│   │   └── produtoRepository.js
│   │
│   ├── routes/
│   │   └── produtoRoutes.js
│   │
│   └── prisma/
│       ├── contract.prisma
│       ├── contract.json
│       ├── contract.d.ts
│       └── db.ts
│
├── migrations/
├── .env
├── .env.example
├── .gitignore
├── prisma.config.ts
├── tsconfig.json
├── app.js
├── package.json
└── package-lock.json
```

**Tabela de Endpoints:**

| Método | Rota | Descrição | Status de sucesso |
|---|---|---|---|
| `GET` | `/produtos` | Lista todos os produtos | `200` |
| `GET` | `/produtos/:id` | Retorna um produto pelo ID | `200` |
| `POST` | `/produtos` | Cadastra um novo produto | `201` |
| `PUT` | `/produtos/:id` | Substitui os dados editáveis de um produto | `200` |
| `PATCH` | `/produtos/:id` | Atualiza campos específicos de um produto | `200` |
| `DELETE` | `/produtos/:id` | Exclui um produto | `204` |
| `GET` | `/produtos?categoria=...` | Filtra produtos por categoria | `200` |
| `GET` | `/produtos?busca=...` | Busca produtos pelo nome | `200` |
| `GET` | `/produtos?categoria=...&busca=...` | Combina os filtros de categoria e nome | `200` |

## **📚 Referências**

- [Documentação do Node.js](https://nodejs.org/docs/latest/api/)
- [Documentação do Express](https://expressjs.com/)
- [Documentação do Supabase](https://supabase.com/docs)
- [Prisma ORM 8 — Documentação oficial](https://www.prisma.io/docs/orm)
- [Prisma ORM 8 — Leitura e filtragem de dados](https://www.prisma.io/docs/orm/v8/fundamentals/reading-data)
- [Prisma ORM 8 — Escrita, atualização e exclusão de dados](https://www.prisma.io/docs/orm/v8/fundamentals/writing-data)
- [Prisma ORM 8 — Referência do cliente ORM](https://www.prisma.io/docs/orm/v8/reference/orm-client)
- [PostgreSQL — Documentação oficial](https://www.postgresql.org/docs/)
- [MDN — Métodos HTTP](https://developer.mozilla.org/pt-BR/docs/Web/HTTP/Reference/Methods)
- [MDN — Códigos de status HTTP](https://developer.mozilla.org/pt-BR/docs/Web/HTTP/Reference/Status)