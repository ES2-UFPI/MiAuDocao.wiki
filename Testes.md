Nesta página falamos sobre como realizar testes nas tecnologias Flutter (Dart) e Express (Node.js/JavaScript).

# Testando desenvolvimento de APIs desenvolvidas com Express usando Jest
É muito importante a realização de testes durante o desenvolvimento de APIs, para garantir que toda a aplicação esteja em excelente funcionamento. Uma grande variedade de testes também pode ajudar-nos a descobrir bugs e vulnerabilidades para serem solucionadas. Vamos ver neste tópico como testar o desenvolvimento de APIs Express (Node.js) usando Jest.

## Dependências
Iniciamos adicionando o Jest e o SuperTest às nossas dependências de desenvolvimento (devDependencies), executando os comando:
```
npm i jest --save-dev
npm i supertest --save-dev
```
## Criando um teste simples
Assim, estamos prontos para criar nossos testes. Crie uma pasta chamada `__test__` e dentro dela um arquivo que esteja relacionado ao controller da rota que você deseja testar. Por exemplo, devemos criar o arquivo `animal.test.js` para testar a rota do endpoint /animais. Segue um exemplo de conteúdo inicial que pode ser encontrado em um teste como o que criamos:

```js
describe('Nome do teste', () => {
  it('deve testar que true === true', () => {
    expect(true).toBe(true);
  });
});
```
Já podemos rodar este pequeno teste (que foi feito para passar), porém precisamos modificar nosso `package.json` para executar nosso teste. Nos scripts, onde temos a chave `test`, colocamos o valor `"jest test"`, como no trecho a seguir:
```js
"scripts": {
  "start": "nodemon ./src/server.js",
  "test": "jest test"
},
```
Ao executar o script (com o comando `npm test`), obtemos o sucesso na execução deste simples teste:
```
> jest test

 PASS  __tests__/animal.test.js
  Nome do teste
    √ deve testar que true === true (3 ms)

Test Suites: 1 passed, 1 total
Tests:       1 passed, 1 total
Snapshots:   0 total
Time:        0.799 s
Ran all test suites matching /test/i.
```

## Criando um teste de rota
Vamos incrementar nosso teste para que ele tente acessar a rota `/` (index) e verifique o conteúdo retornado. A MiAuDoção API atualmente retorna o seguinte nesta rota:
```json
{
  "title": "MiAuDoção API"
}
```
Observe que existe uma propriedade `title`. Vamos escrever nosso teste para que ele espere esta propriedade:
```js
const request = require('supertest');
const app = require('../src/app');

describe('Teste', () => {
  it('deve executar a rota principal', async () => {
    const res = await request(app).get('/');
    
    // Espera que o corpo da response tenha uma propriedade "title"
    expect(res.body).toHaveProperty('title');
  });
});
```
Desta vez importamos o SuperTest e também no nosso `app.js`, que é o ponto de partida da nossa aplicação Express. Criamos um teste chamado "Teste" e uma unidade descrevendo que ele "deve executar a rota principal", fazendo um get na rota `/` (index) e em seguida esperando que tenha uma prorpiedade "title".

A seguinte saída é obtida ao executar os testes:
```
> jest test

 PASS  __tests__/animal.test.js
  Teste
    √ deve executar a rota principal (52 ms)

Test Suites: 1 passed, 1 total
Tests:       1 passed, 1 total
Snapshots:   0 total
Time:        1.308 s, estimated 7 s
Ran all test suites matching /test/i.
```

## TDD - Test Driven Development
Como vimos nos passos anteriores, podemos desenvolver testes para partes já implementadas que precisam ser verificadas. Sendo assim, também podemos desenvolver testes para uma nova rota ou feature a fim de guiar o desenvolvimento delas.

Suponhamos que vamos desenvolver uma rota `/info` para retornar a versão atual da API. Podemos definir um teste para essa rota sem ter iniciado o desenvolvimento dela, mas já colocando o que se espera como retorno.

`info.test.js`:
```js
const request = require('supertest');
const app = require('../src/app');

describe('Info Test', () => {
  it('deve retornar a versão da API', async () => {
    const res = await request(app).get('/info')

    expect(res.body).toHaveProperty('version')
  });
});
```

Mas ao executar, vamos obter um erro, pois esta feature, apesar de já termos o comportamento esperado, ainda não foi desenvolvida.
```
> jest test

 FAIL  __tests__/info.test.js  
  ● Info Test › deve retornar a versão da API

    expect(received).toHaveProperty(path)

    Expected path: "version"
    Received path: []

    Received value: {}

       6 |     const res = await request(app).get('/info')
       7 |
    >  8 |     expect(res.body).toHaveProperty('version')
         |                      ^
       9 |   });
      10 | });
      11 |

      at Object.<anonymous> (__tests__/info.test.js:8:22)

 PASS  __tests__/animal.test.js

Test Suites: 1 failed, 1 passed, 2 total
Tests:       1 failed, 1 passed, 2 total
Snapshots:   0 total
Time:        1.894 s, estimated 2 s
Ran all test suites matching /test/i.
```
Agora, que temos o teste, devemos desenvolver a feature até que este teste passe. A solução para desenvolver esta feature é bem semelhante à rota index que temos, que é o retorno de um pequeno objeto com um atributo. O resultado esperado é como a seguir:
```
> jest test

 PASS  __tests__/animal.test.js
 PASS  __tests__/info.test.js

Test Suites: 2 passed, 2 total
Tests:       2 passed, 2 total
Snapshots:   0 total
Time:        1.722 s, estimated 2 s
Ran all test suites matching /test/i.
```