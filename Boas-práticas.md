Nesta página estão reunidas boas práticas de desenvolvimento que devem ser seguidas no projeto.

# Flutter

## Convenções de nomenclatura
**Classes**, **enums**, **typedefs** e **extensions** devem ter seus nomes definidos em `UpperCamelCase`.
```dart
class CategoriesScreen { ... }
enum CategoryItem { ... }
...
```
**Bibliotecas**, **pacotes**, **diretórios** e **arquivos-fonte** devem ter seus nomes definidos em `snake_case`.
```dart
library firebase_dynamic_links;
import 'package:flutter/material.dart';
...
```
**Variáveis**, **constantes**, **parâmetros posicionais** e **parâmetros nomeados** devem ter seus nomes definidos em `lowerCamelCase`.
```dart
var item;
const framework = 'Flutter';
final nome = 'Diego';
void somarValores(int numeroA, int numeroB) {
  return numeroA + numeroB;
}
```

## Prefira *imports* relativos
Quando importar outros arquivos da pasta `lib`, prefira importar usando o caminho relativo da pasta `lib`.
```dart
// Evite
import 'package:project/models/data.dart';

// Faça
import '../models/data.dart';
```

## Especifique tipos
Sempre especifique o tipo se o tipo do valor for conhecido. Evite usar `var` sempre que possível.
```dart
// Evite
var item = 100;
final dog = Dog();
const timeLimit = 5000;

// Faça
int item = 100;
final Dog dog = Dog();
String nome = 'Caramelo';
const int timeLimit = 5000;
```

## Evite usar `as`, use `is`
O operador `as` pode lançar uma exceção caso o cast não seja possível. Para evitar isso, use `is`.
```dart
// Evite
(item as Animal).name = 'Dog';

// Faça
if (item is Animal)
  item.name = 'Dog';
```

## Use os operadores `??` e `?`
Use os operadores ``??`` (if null) e `?` (null aware) em vez de condicionais para verificar se valores são nulos.
```dart
// Evite
v = a == null ? b : a;

// Faça

v = a ?? b;


// Evite
v = a == null ? null : a.b;

// Faça
v = a ? .b;
```

## Use o operador spread
Use o operador `...` para colocar itens de um array em outro.
```dart
// Evite
var x = [1, 2, 3];
var y = [4, 5, 6];
x.addAll(y);

// Faça
var y = [4, 5, 6];
var x = [1, 2, 3, ...y];
```

## Use o operador Cascades
Quando queremos fazer uma sequência de operações em um mesmo objeto, devemos usar o operador `..`.
```dart
var dog = Dog();
..setNome('Caramelo')
..setIdade(5)
..setCidade('Teresina');
```

## Não inicialize variáveis explicitamente com `null`
Em Dart, as variáveis são automaticamente inicializadas com `null` quando o seu valor não é especificado.
```dart
// Evite
int _item = null

// Faça
int _item;
```

## Use arrow functions em alguns casos
Para funções que contém somente uma expressão, use arrow functions.
```dart
// Evite
get idade {
  return dataAtual - dataNascimento;
}

// Faça
get idade => dataAtual - dataNascimento;
```
Observe que o retorno fica implícito.

## Evite usar `print()` para logs
`print()` e `debugPrint()` são usados para logging no console. Às vezes, se usarmos `print()` tivermos um grande volume na saída, pode acontecer que o Android descarte algumas linhas. Para evitar isso, use `debugPrint()`.

## Divida um Widget em Widgets separados
Quando o `setState()` é chamado, todos os widgets descendentes são reconstruídos. Então, se dividirmos um Widget em Widgets menores, podemos chamar o `setState()` para atualizar apenas a subárvore que precisa ser atualizada.

## Use o `ListView.builder` para listas longas
Ao trabalhar com listas infinitas ou muito longas, devemos utilizar o `ListView.builder` que cria uma lista "lazy" onde o Flutter renderiza os itens sob demanda.

## Use `const` em Widgets
Um Widget que não muda ao chamar `setState()` deve ser definido como constante para prevenir que seja reconstruído. Isso contribui com a performance.

Esta parte do tutorial foi baseada [neste artigo](https://medium.com/flutter-community/flutter-best-practices-and-tips-7c2782c9ebb5).

# JavaScript

## Declarações no topo
Declare as variáveis no início ara melhor clareza e para ter um lugar para se procurar as variáveis locais. Isso também evita que façamos novas declarações.
```js
let nome, raca, cidade, idade;

nome = 'Caramelo';
raca = 'Vira-lata';
cidade = 'Teresina';
idade = 2;
```

## Inicialize variáveis
Ao inicializar variáveis pode resultar em um código limpo e evita valores indefinidos.
```js
let nome = '',
raca = '',
cidade = '',
idade = 0;
```

## Não declare objetos Number, String ou Boolean
Sempre trate numbers, strings ou booleans como valores primitivos. Não como objetos. Declarar estes tipos como objetos reduz a velocidade de execução e pode ter alguns efeitos:
```js
let x = 'Caramelo';
let y = new String('Caramelo');
(x === y) // é falso porque x é uma string e y é um objeto.
```
ou também:
```js
let x = new String('Caramelo');
let y = new String('Caramelo');
(x == y) // é falso porque não podemos comparar objetos.
```

## Não use `new Object()`
* Use `{}` em vez de `new Object()`
* Use `` em vez de ``
* Use `` em vez de ``
* Use `` em vez de ``
* Use `` em vez de ``