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

### **1. Conhecendo a operação update() do Prisma ORM 8**

Abra o arquivo:

```text
src/repositories/produtoRepository.js
```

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

### **2. Implementando a função atualizarProduto()**

Adicione a seguinte função ao módulo `produtoRepository.js`:

```js
async function atualizarProduto(id, dadosProduto) {
  const dadosAtualizacao = { ...dadosProduto };

  if (dadosAtualizacao.preco !== undefined) {
    dadosAtualizacao.preco = Number(dadosAtualizacao.preco).toFixed(2);
  }

  return await db.orm.public.Produto
    .where({ id })
    .update(dadosAtualizacao);
}
```

**Entendendo a implementação:**

- `dadosProduto` contém os campos que deverão ser atualizados.
- O operador spread (`...`) cria uma cópia dos dados recebidos.
- O preço é convertido para uma string com duas casas decimais, conforme o tipo `NumericString(10, 2)` definido no contrato Prisma.
- `where({ id })` localiza o registro.
- `update(dadosAtualizacao)` modifica somente os campos presentes no objeto.

Observe que a função atende tanto à atualização integral quanto à parcial. A diferença entre `PUT` e `PATCH` será controlada pelo Controller, que determinará quais campos podem ser enviados.

### **3. Atualizando as exportações**

Ao final do arquivo, inclua `atualizarProduto` na lista de funções exportadas.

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

Você deverá implementar duas novas funções:

```js
atualizarProdutoCompleto(req, res)
atualizarProdutoParcial(req, res)
```

### **1. Preparando o Controller**

Importe a função `atualizarProduto` do Repository:

```js
import {
  buscarTodosProdutos,
  buscarPorId,
  cadastrarProduto,
  atualizarProduto,
} from "../repositories/produtoRepository.js";
```

As duas novas funções deverão utilizar essa operação para persistir as alterações.

### **2. Atualização integral — PUT**

Implemente a função `atualizarProdutoCompleto()`.

Utilize a seguinte estrutura como ponto de partida:

```js
async function atualizarProdutoCompleto(req, res) {
  const id = Number(req.params.id);

  // TODO 1: validar se o ID é um número inteiro positivo.

  const { nome, preco, categoria } = req.body;

  // TODO 2: validar se todos os campos foram informados.
  // TODO 3: validar os tipos e os valores dos campos.
  // TODO 4: preparar o objeto com os dados validados.

  const produtoAtualizado = await atualizarProduto(
    id,
    dadosProduto
  );

  // TODO 5: verificar se o produto foi encontrado.
  // TODO 6: retornar o produto atualizado.
}
```

**Regras de validação:**

| Campo | Regra |
|---|---|
| `nome` | Deve ser uma string não vazia |
| `preco` | Deve ser um número finito maior ou igual a zero |
| `categoria` | Deve ser uma string não vazia |

A requisição deverá conter todos os campos editáveis, mesmo que algum deles mantenha seu valor anterior.

### **3. Atualização parcial — PATCH**

Implemente a função `atualizarProdutoParcial()`.

Utilize a estrutura abaixo:

```js
async function atualizarProdutoParcial(req, res) {
  const id = Number(req.params.id);

  // TODO 1: validar se o ID é um número inteiro positivo.

  const dadosProduto = req.body;

  // TODO 2: verificar se o corpo é um objeto válido.
  // TODO 3: verificar se pelo menos um campo foi informado.
  // TODO 4: verificar se os campos enviados são permitidos.
  // TODO 5: validar somente os campos recebidos.
  // TODO 6: preparar os dados para atualização.

  const produtoAtualizado = await atualizarProduto(
    id,
    dadosProduto
  );

  // TODO 7: verificar se o produto foi encontrado.
  // TODO 8: retornar o produto atualizado.
}
```

Por exemplo, considere:

```json
{
  "preco": 179.9
}
```

Somente o preço deverá ser modificado.

### **4. Regras de validação e respostas HTTP**

Considere as seguintes situações:

| Situação | Comportamento esperado |
|---|---|
| ID inválido | Retornar `400 Bad Request` |
| Produto inexistente | Retornar `404 Not Found` |
| Campo obrigatório ausente no PUT | Retornar `422 Unprocessable Content` |
| Valor inválido em qualquer campo recebido | Retornar `422 Unprocessable Content` |
| Campo não permitido | Retornar `422 Unprocessable Content` |
| Corpo vazio no PATCH | Retornar `422 Unprocessable Content` |
| Atualização realizada | Retornar `200 OK` |

> **📌 Importante:**
>
> Utilize `return` ao enviar uma resposta de erro. Isso interrompe a execução da função e evita que a aplicação tente enviar mais de uma resposta para a mesma requisição.
>
> Não permita que o cliente altere o identificador ou os campos de controle `createdAt` e `updatedAt`. O identificador é definido pelo banco, e as datas são administradas pelo modelo Prisma.

### **5. Exportando as funções**

Ao finalizar, exporte as duas novas funções:

```js
export {
  buscarProdutos,
  buscarProdutoPorId,
  salvarProduto,
  atualizarProdutoCompleto,
  atualizarProdutoParcial,
};
```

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

Substitua o conteúdo pelo seguinte código:

```js
import { Router } from "express";

import {
  buscarProdutos,
  buscarProdutoPorId,
  salvarProduto,
  atualizarProdutoCompleto,
  atualizarProdutoParcial,
} from "../controllers/produtoController.js";

const router = Router();

router.get("/", buscarProdutos);
router.get("/:id", buscarProdutoPorId);
router.post("/", salvarProduto);
router.put("/:id", atualizarProdutoCompleto);
router.patch("/:id", atualizarProdutoParcial);

export default router;
```

Observe que:

- `router.put("/:id", ...)` direciona as requisições PUT para a função de atualização integral.
- `router.patch("/:id", ...)` direciona as requisições PATCH para a função de atualização parcial.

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

Adicione a seguinte função ao arquivo `produtoRepository.js`:

```js
async function excluirProduto(id) {
  return await db.orm.public.Produto
    .where({ id })
    .delete();
}
```

A função recebe o identificador, localiza o registro e executa a operação de exclusão utilizando o Prisma ORM 8.

### **3. Atualizando as exportações**

Inclua `excluirProduto` na lista de funções exportadas pelo Repository.

### **4. Implementando a função no Controller**

Abra:

```text
src/controllers/produtoController.js
```

Importe `excluirProduto` do Repository e implemente a função:

```js
async function excluirProdutoController(req, res) {
  const id = Number(req.params.id);

  // TODO 1: validar se o ID é um número inteiro positivo.

  const produtoExcluido = await excluirProduto(id);

  // TODO 2: verificar se o produto foi encontrado.
  // TODO 3: retornar a resposta adequada para exclusão realizada.
}
```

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

Ao finalizar, exporte `excluirProdutoController` do Controller.

### **5. Registrando a rota DELETE**

No arquivo `produtoRoutes.js`, importe a nova função e adicione:

```js
router.delete("/:id", excluirProdutoController);
```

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

### **2. Conhecendo os filtros do Prisma ORM 8**

No Prisma ORM 8, podemos realizar consultas filtradas utilizando `where()`.

Para comparar valores textuais, podemos utilizar operadores como:

- `eq()`: igualdade.
- `neq()`: diferença.
- `like()`: comparação textual sensível a maiúsculas e minúsculas.
- `ilike()`: comparação textual sem diferenciação entre maiúsculas e minúsculas.

Exemplo de filtro por categoria:

```js
const produtos = await db.orm.public.Produto
  .where({ categoria: "Informática" })
  .all();
```

Exemplo de busca por nome:

```js
const produtos = await db.orm.public.Produto
  .where((p) => p.nome.ilike("%mouse%"))
  .all();
```

O caractere `%` representa qualquer sequência de caracteres. Assim, a consulta poderá localizar nomes como:

- Mouse Gamer
- Mouse Sem Fio
- MOUSE RGB

### **3. Refatorando a função buscarTodosProdutos()**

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

Substitua sua implementação pela seguinte:

```js
async function buscarTodosProdutos(filtros = {}) {
  const { categoria, busca } = filtros;

  if (categoria && busca) {
    return await db.orm.public.Produto
      .where({ categoria })
      .where((p) => p.nome.ilike(`%${busca}%`))
      .all();
  }

  if (categoria) {
    return await db.orm.public.Produto
      .where({ categoria })
      .all();
  }

  if (busca) {
    return await db.orm.public.Produto
      .where((p) => p.nome.ilike(`%${busca}%`))
      .all();
  }

  return await db.orm.public.Produto.all();
}
```

**Entendendo a implementação:**

- `filtros = {}` define um objeto vazio como valor padrão.
- `categoria` recebe o filtro de categoria, quando informado.
- `busca` recebe o termo de pesquisa por nome.
- Quando os dois filtros são informados, são utilizados dois métodos `where()`.
- Quando somente um filtro é informado, apenas sua condição é aplicada.
- Quando nenhum filtro é informado, todos os produtos são retornados.

> **📌 Importante:**
>
> Chamadas sucessivas de `where()` no Prisma ORM 8 combinam as condições utilizando a lógica AND. Portanto, quando categoria e busca são informadas, o produto precisa atender aos dois critérios.
>
> Os filtros são executados diretamente no banco de dados, evitando recuperar todos os registros para depois filtrá-los em JavaScript.

### **4. Adaptando o Controller**

Abra:

```text
src/controllers/produtoController.js
```

A função `buscarProdutos()` deverá obter os parâmetros enviados pelo cliente e encaminhá-los ao Repository.

Utilize a seguinte estrutura:

```js
async function buscarProdutos(req, res) {
  const { categoria, busca } = req.query;

  // TODO 1: verificar se os parâmetros recebidos são strings.
  // TODO 2: normalizar os valores, removendo espaços desnecessários.
  // TODO 3: encaminhar os filtros ao Repository.

  const produtos = await buscarTodosProdutos(filtros);

  return res.json(produtos.map(formatarProduto));
}
```

O objeto `filtros` deverá conter os parâmetros normalizados.

**Atenção:** parâmetros de consulta podem assumir formatos diferentes, dependendo da URL recebida. Verifique se os valores são strings antes de utilizá-los nas consultas.

### **5. Exemplos de utilização**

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
7. Os parâmetros de consulta são verificados antes de serem utilizados?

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
├── .env
├── .env.example
├── .gitignore
├── prisma.config.ts
├── tsconfig.json
├── app.js
├── package.json
└── package-lock.json
```

## **Próximas Etapas**

Após concluir esta atividade, a API estará preparada para evoluir com funcionalidades mais avançadas.

- Implementar autenticação de usuários.
- Criar cadastro e login com hash de senhas.
- Implementar autenticação utilizando JWT.
- Desenvolver middlewares de autenticação e autorização.
- Proteger endpoints de acordo com o perfil do usuário.
- Implementar relacionamentos entre usuários e produtos.
- Adicionar paginação e ordenação aos resultados.
- Documentar a API utilizando OpenAPI/Swagger.
- Criar testes automatizados para os endpoints.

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