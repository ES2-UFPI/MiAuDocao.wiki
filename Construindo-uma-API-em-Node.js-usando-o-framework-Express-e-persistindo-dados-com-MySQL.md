Nesta página, vamos construir uma API em Node.js com o framework Express, persistindo dados em um banco de dados MySQL.

# Conteúdo
- [Instalação do Node.js](#instala--o-do-nodejs)
- [Preparação do projeto](#prepara--o-do-projeto)
- [Arquivo de Server](#arquivo-de-server)
- [Controller](#controller)
- [Rotas](#rotas)
  * [Index](#index)
  * [AnimalRoute](#animalroute)
- [Arquivo de configurações](#arquivo-de-configura--es)
- [Testando a API durante o desenvolvimento](#testando-a-api-durante-o-desenvolvimento)
- [Instalando o driver MySQL e configurando-o no projeto](#instalando-o-driver-mysql-e-configurando-o-no-projeto)
- [Adicionando animais (POST)](#adicionando-animais--post-)
- [Visualizando animais (GET)](#visualizando-animais--get-)
- [Alterando animais (PUT)](#alterando-animais--put-)
- [Removendo animais (DELETE)](#removendo-animais--delete-)
- [Considerações finais](#considera--es-finais)

# Instalação do Node.js
Vá até [o site oficial do Node.js](https://nodejs.org/en/) e siga as instruções de download e instalação da versão LTS para o seu sistema operacional.

# Preparação do projeto
* Crie uma pasta para o projeto, como por exemplo `exemplo-express`;
* Com o terminal aberto na pasta criada, execute o comando `npm init -y` para iniciar o projeto nesta pasta;
* Execute o comando `npm install express` para instalar o Express;
* Abra o projeto com o editor de código-fonte de sua preferência;
* Crie uma pasta `src` no projeto

# Arquivo de Server
Na pasta `src`, crie um arquivo chamado `server.js` e inclua o seguinte código:
```js
const app = require('../src/app');

const port = normalizePort(process.env.PORT || '3000');

function normalizePort(val) {
  const port = parseInt(val, 10);
  if (isNaN(port)) {
    return val;
  }
  if (port >= 0) {
    return port;
  }
  return false;
}

app.listen(port, function () {
  console.log(`App listening on port ${port}`)
});
```
Aqui estamos importando o `app.js` que será criado em um próximo passo, definindo uma porta e passando-a para o método `app.listen`.

# Controller
A estrutura da aplicação é inspirada no padrão MVC, por isso usamos *controllers*. Dentro da pasta `src` criamos uma pasta chamada `controllers`. Dentro desta pasta, podemos criar controllers a serem associados a entidades da nossa aplicação. Por exemplo, vamos criar um chamado `animalController.js`. Neste arquivo, podemos definir nossas *actions*:
```js
exports.get = (req, res, next) => {
  res.status(200).send('200: OK.');
}

exports.post = (req, res, next) => {
  res.status(201).send('201: Created.');
};

exports.put = (req, res, next) => {
  const id = req.params.id;
  res.status(200).send(`200: OK. ID recebido: ${id}`);
};

exports.delete = (req, res, next) => {
  const id = req.params.id;
  res.status(200).send(`200: OK. ID recebido: ${id}`);
};
```

# Rotas
Nesta parte temos o `index.js` (principal) e as demais rotas, como no nosso caso, o `animalRoute.js`.

## Index
Vamos usar esta rota para passar informações sobre a nossa API. Na pasta `src`, criamos uma pasta chamada `routes`. Dentro dela, incluimos um arquivo chamado `index.js`, como a seguir:
```js
const express = require('express');
const router = express.Router();

router.get('/', function (req, res, next) {
  res.status(200).send({
    title: "Exemplo API Express",
    version: "0.0.1"
  });
});

module.exports = router;
```
Vale ressaltar que para a rota `index` não teremos um *controller*, então definimos no próprio `index.js` o método responsável por atender e responder à requisição.

## AnimalRoute
Aqui vamos ter um novo arquivo na pasta `routes` chamado `animalRoute.js` com as rotas a serem utilizadas para o `animalController`.
```js
const express = require('express');
const router = express.Router();
const controller = require('../controllers/animalController');

router.get('/', controller.get);
router.post('/:nome', controller.post);
router.put('/:id', controller.put);
router.delete('/:id', controller.delete);

module.exports = router;
```

# Arquivo de configurações
Na pasta `src`, crie um arquivo chamado `app.js`. Este arquivo será responsável pelas configurações de rotas. No nosso exemplo, podemos defini-lo da seguinte forma:
```js
const express = require('express');
const app = express();
const router = express.Router();

// Aqui importamos as rotas da nossa API
const index = require('./routes/index');
const animalRoute = require('./routes/animalRoute');

app.use('/', index);
app.use('/animais', animalRoute);

module.exports = app;
```
Aqui foi definido o `app.js` utilizado no nosso `server.js`.

# Testando a API durante o desenvolvimento
Para facilitar os testes da nossa API, podemos usar a ferramenta nodemon, que pode ser instalada com o comando `npm install --save-dev nodemon`. Nesta forma de instalação, o nodemon ficará na parte de *devDependencies* do nosso `package.json`. Na parte de *scripts* do `package.json`, adicionamos uma nova linha para iniciar nossa API usando o nodemon, como no trecho a seguir:
```json
  "scripts": {
    "start": "nodemon ./src/server.js"
  }
```
Assim, quando executarmos o comando `npm start`, o nodemon iniciará a execução da nossa API e observará qualquer alteração feita, atualizando automaticamente sem necessidade de parar e executar novamente a cada mudança. Ao acessar `localhost:3000`, vamos ver a resposta da nossa rota `index`:

<p align="center"> 
<img src="https://user-images.githubusercontent.com/24456956/117989483-c15fdb00-b312-11eb-9811-e9cb4a9999f5.png">
</p>

Se acessarmos também a rota `/animais` que definimos, vamos obter a resposta do seu método `GET`:

<p align="center"> 
<img src="https://user-images.githubusercontent.com/24456956/117990786-ddb04780-b313-11eb-9c8c-3ae9679759d1.png">
</p>

Os demais métodos serão testados posteriormente.

# Instalando o driver MySQL e configurando-o no projeto
Partindo de uma instalação do MySQL em sua máquina, execute o seguinte script para a criação do nosso banco de dados a ser usado como exemplo:
```sql
CREATE SCHEMA IF NOT EXISTS `exemplo-express` DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;
USE `exemplo-express`;

CREATE TABLE animal (
    id varchar (10) not null,
    nome varchar(20)
);
```
Com o banco criado, podemos prosseguir com a instalação do driver MySQL. Para isso, execute o comando `npm install mysql`. Em seguida, vamos criar nosso arquivo de configurações `db.js` em uma nova pasta dentro de `src` chamada `configs`.
```js
const mysql = require('mysql');

module.exports = mysql.createPool({
  host    : 'localhost',
  port    : '3306',
  user    : 'root',
  password: 'root',
  database: 'exemplo-express'
});
```
Observe que o host, porta, user e password devem estar de acordo com a sua conexão MySQL. Uma vez configurado, podemos importar este módulo onde quisermos nos comunicar com o banco de dados.

# Adicionando animais (POST)
Assim, vamos até o nosso `animalController.js` para aprimorar nosso método `POST`. No início do arquivo, devemos importar nosso *connection pool*:
```js
const pool = require('./configs/db');
```
Em seguida, podemos montar uma *query* para salvar um novo animal no nosso banco de dados. Nosso método `POST` do `animalController` ficará assim:
```js
exports.post = (req, res, next) => {
  const nome = req.params.nome;

  pool.getConnection((err, connection) => {
    connection.query(`INSERT INTO animal (id, nome) VALUES (?, ?)`, [
      Math.floor(10000 + Math.random() * 90000),
      nome
    ], function (error) {
      connection.release();
      if (error) {
        res.status(500).send('500: Erro ao criar animal.');
        throw error;
      } else {
        res.status(201).send('201: Animal criado.');
      }
    });
  });
};
```
Estamos pegando o nome do animal no parâmetro e definindo em seu ID um número aleatório. Em seguida, liberamos a conexão e verificamos se houveram erros onde, caso não, retorna um status 201 (Created). E como podemos testar? Você pode usar alguma ferramenta como o [Postman](https://www.postman.com/) ou o [Insomnia](https://insomnia.rest/download), que permitem testar requisições além do `GET`, como `POST`, `PUT`, `DELETE`, etc.

Se colocarmos a URL `localhost:3000/animais/dog` com o método POST no Postman, criaremos um animal chamado **dog**.

<p align="center"> 
<img src="https://user-images.githubusercontent.com/24456956/118014130-3fc77780-b329-11eb-8aab-05eaeab16236.png">
</p>

# Visualizando animais (GET)
Agora que temos como cadastrar animais, podemos melhorar nosso método `GET` para que possamos conseguir recuperar os animais cadastrados até o momento. Assim, nosso novo método `GET` no `animalController.js` ficará assim:
```js
exports.get = (req, res, next) => {
  pool.getConnection((err, connection) => {
    connection.query(`SELECT * FROM animal`,
      function (error, results) {
        connection.release();
        if (error) {
          res.status(500).send('500: Erro ao recuperar animais.');
          throw error;
        } else {
          res.status(200).json({"animais": results});
        }
      }
    );
  });
}
```
A query recupera todos os animais e os inclui na resposta em formato JSON. Fazendo uma requisição `GET` na URL `localhost:3000/animais` no Postman, obtemos como resposta a lista de animais que estão no banco de dados:
<p align="center"> 
<img src="https://user-images.githubusercontent.com/24456956/118039625-eb32f500-b346-11eb-87c8-2714bff4b256.png">
</p>

# Alterando animais (PUT)
Vamos alterar animais cadastrados passando por parâmetro seu ID e seu novo nome. Para isso, vamos fazer uma pequena alteração na nossa atual definição de rota `PUT` em nosso `animalRoute.js`, incluindo a aceitação de um novo parâmetro, o `novoNome`:
```js
router.put('/:id/:novoNome', controller.put);
```
Voltando para o `animalController.js`, podemos alterar nosso método `PUT` para ficar desta forma:
```js
exports.put = (req, res, next) => {
  const id = req.params.id;
  const novoNome = req.params.novoNome;

  pool.getConnection((err, connection) => {
    connection.query(`UPDATE animal SET nome = ? WHERE id = ?`, [
      novoNome,
      id
    ], function(error) {
      connection.release();
      if (error) {
        res.status(500).send('500: Erro ao atualizar animal.');
        throw error;
      } else {
        res.status(200).send('200: Animal atualizado.');
      }
    });
  });
};
```
Ao testar a requisição `PUT` com a URL `localhost:3000/animais/68932/gato` (alterando o nome do animal *cat* para *gato*) no Postman, recebemos a seguinte resposta:

<p align="center"> 
<img src="https://user-images.githubusercontent.com/24456956/118042623-ae68fd00-b34a-11eb-9c0a-a752a9a409ef.png">
</p>

E em seguida, podemos recuperar a lista atualizada de animais se fizermos uma requisição `GET` na URL `localhost:3000/animais`:

<p align="center"> 
<img src="https://user-images.githubusercontent.com/24456956/118043145-5e3e6a80-b34b-11eb-9010-a7302ab8c4d9.png">
</p>

Podemos observar que o animal teve o nome alterado com sucesso.

# Removendo animais (DELETE)
Recebendo o ID pela URL, podemos definir o nosso método `DELETE` no `animalController.js` como a seguir:
```js
exports.delete = (req, res, next) => {
  const id = req.params.id;

  pool.getConnection((err, connection) => {
    connection.query(`DELETE FROM animal WHERE id = ?`, [
      id
    ], function (error) {
      connection.release();
      if (error) {
        res.status(500).send('500: Erro ao remover animal.');
        throw error;
      } else {
        res.status(200).send('200: Animal excluído');
      }
    });
  })
};
```
Para testar, devemos fazer uma requisição `DELETE` na URL `localhost:3000/animais/61530` e, ao testar no Postman, obtemos a seguinte resposta:

<p align="center"> 
<img src="https://user-images.githubusercontent.com/24456956/118056085-a1a2d400-b35f-11eb-9add-7f0194967083.png">
</p>

Para verificar, fazemos mais uma vez uma requisição `GET`:

<p align="center"> 
<img src="https://user-images.githubusercontent.com/24456956/118056342-27bf1a80-b360-11eb-9f3c-058cf1df6b12.png">
</p>

E podemos ver que foi excluído com sucesso.

# Considerações finais
Alguns outros detalhes podem implementados em uma API, como por exemplo, autenticação, validação de dados antes de persisti-los, entre outras configurações. Nesta página foi abordado um exemplo básico, mas abrangendo os principais pontos sobre a construção de uma API usando o framework Express com persistência de dados em um banco de dados MySQL.

O projeto completo está neste [repositório no GitHub](https://github.com/diegowinter/exemplo-express).

Algumas partes deste tutorial foram baseadas [neste artigo](https://medium.com/xp-inc/criando-uma-api-node-em-10-passos-com-express-js-52b2d612a8a9).