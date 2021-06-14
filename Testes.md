Nesta página falamos sobre como realizar testes nas tecnologias Flutter (Dart) e Express (Node.js/JavaScript).

# Conteúdo
- [Testando aplicações Flutter](#testando-aplica--es-flutter)
  * [Criando uma aplicação](#criando-uma-aplica--o)
  * [Desenvolvendo testes](#desenvolvendo-testes)
- [Testando desenvolvimento de APIs desenvolvidas com Express usando Jest](#testando-desenvolvimento-de-apis-desenvolvidas-com-express-usando-jest)
  * [Dependências](#depend-ncias)
  * [Criando um teste simples](#criando-um-teste-simples)
  * [Criando um teste de rota](#criando-um-teste-de-rota)
  * [TDD - Test Driven Development](#tdd---test-driven-development)

# Testando aplicações Flutter
Os testes em aplicações com interface de usuário são muito importantes para verificar de forma automática o comportamento da aplicação em vários casos. E com Flutter não é diferente: fazemos o uso de testes para verificar se tudo está sendo exibido de forma correta, sem a necessidade de uma longa testagem manual. Neste tópico vamos ver como funciona o teste em aplicações feitas com Flutter.

## Criando uma aplicação
Como o Flutter já nos dá um exemplo de teste logo na aplicação inicial, vamos iniciar um novo projeto executando o comando
```
flutter create teste
```
onde `teste` é o nome da aplicação que vamos criar.

## Desenvolvendo testes
Vamos partir do início na construção de um teste de widget em Flutter. Primeiro, podemos observar que a aplicação dada como exemplo possui alguns textos, um contador e um botão com o ícone de adicionar. Ao clicar neste botão, podemos observar que o número do contador aumenta. Como poderíamos testar se este contador está funcionando corretamente? É aí que entram os testes feitos com o utilitário `WidgetTester` que já vem incluso com o Flutter.

<p align="center"> 
<img src="https://user-images.githubusercontent.com/24456956/117973166-6c1bcd80-b302-11eb-9d77-07eb8722eb47.png" height="400">
</p>

Para os testes, usamos a pasta `test` que já é criada automaticamente. Dentro desta pasta, podemos criar um arquivo para implementarmos nossos testes. Por exemplo, `widget_test.dart` (neste exemplo vamos usar o mesmo nome do arquivo de teste que já vem com a instalação).

Podemos começar nosso primeiro teste como a seguir:
```dart
import 'package:flutter_test/flutter_test.dart';

import 'package:teste/main.dart';

void main() {
  testWidgets('O contador deve incrementar ao clicar no botão', (WidgetTester tester) async {
    // Faz build do nosso app e aciona um frame.
    await tester.pumpWidget(MyApp());

    // Verificamos se o contador está zerado.
    expect(find.text('0'), findsOneWidget);
    expect(find.text('1'), findsNothing);
  });
}
```
Podemos observar que temos uma função principal `main` e dentro definimos nosso teste chamado `testWidgets`. Chamamos `await tester.pumpWidget(MyApp())` para que nossa aplicação seja construída e acione um frame em seguida. Assim, podemos fazer algumas verificações, como a feita em `expect(find.text('0'), findsOneWidget)` onde é esperado a existência de um Widget com o valor 0. Para testar também se está aparecendo algum valor que não deveria, podemos também usar o `findsNothing`, como em `expect(find.text('1'), findsNothing)` onde sabemos que o valor 1 não deve aparecer até que alguém toque no botão para incrementar o contador.

Certo, mas como podemos testar se está tudo funcionando ao apertar o botão? Podemos chamar um evento de toque para que o botão seja tocado e que possamos fazer novas verificações.

```dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';

import 'package:teste/main.dart';

void main() {
  testWidgets('O contador deve incrementar ao clicar no botão', (WidgetTester tester) async {
    // Faz build do nosso app e aciona um frame.
    await tester.pumpWidget(MyApp());

    // Verificamos se o contador está zerado.
    expect(find.text('0'), findsOneWidget);
    expect(find.text('1'), findsNothing);

    // Toca no botão '+' e aciona um frame.
    await tester.tap(find.byIcon(Icons.add));
    await tester.pump();

    // Verificamos se o contador mudou de 0 para 1
    expect(find.text('0'), findsNothing);
    expect(find.text('1'), findsOneWidget);
  });
}
```
Aqui, "tocamos" no botão para incrementar o contador em `await tester.tap(find.byIcon(Icons.add))`. Observe que ele procura pelo ícone `add` do botão, o que é válido por ser a única ocorrência desse ícone nessa aplicação. Em seguida, fazemos os mesmos testes, só que desta vez ao contrário: não esperamos que haja um texto com 0 (findsNothing), mas que haja um texto com 1 (findsOneWidget). Caso isso seja validado, indica que o nosso contador está funcionado ao clicar no botão.

E a execução dos testes em Flutter? Agora que temos nosso teste de Widgets pronto, podemos executá-lo com o comando `flutter test`. Durante a execução, o nome de cada teste a ser executado aparece, como a seguir:
```
PS C:\Users\user\teste> flutter test
00:02 +0: O contador deve incrementar ao clicar no botão
```
E após executar todos, mostra a confirmação:
```
PS C:\Users\user\teste> flutter test
00:03 +1: All tests passed!
```

Se preferir uma visualização mais detalhada da execução dos testes, basta executar o arquivo de testes com o VS Code. O resultado será exibido em *Testing* (com um ícone de um tipo de frasco de laboratório), do lado esquerdo da janela.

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