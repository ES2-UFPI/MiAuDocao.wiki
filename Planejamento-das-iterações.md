# Atalhos
- [1ª Iteração](#1--itera--o)
- [2ª Iteração](#2ª-iteração)
- [3ª Iteração](#3ª-iteração)

# Histórico de revisões deste documento

| Data       | Versão | Descrição                         | Ator                                              |
|------------|--------|-----------------------------------|---------------------------------------------------|
| 15/05/2021 | 0.1    | Sprint 1: Planejamento            | [Diego Winter](https://github.com/diegowinter)    |
| 30/05/2021 | 0.2    | Sprint 1: Avaliação de desempenho | [Diego Winter](https://github.com/diegowinter)    |
| 09/06/2021 | 0.3    | Sprint 2: Planejamento            | [Hernandes Erick](https://github.com/hern4ndes)   |
| 28/06/2021 | 0.4    | Sprint 2: Finalização             | [Hernandes Erick](https://github.com/hern4ndes)   |
| 30/06/2021 | 0.5    | Sprint 3: Planejamento            | [Maria Theresa](https://github.com/MariaTheresa1) |
| 16/07/2021 | 0.6    | Sprint 3: Avaliação e finalização | [Maria Theresa](https://github.com/MariaTheresa1) |


# 1ª Iteração
## Informações do Sprint
| Descrição       | Valor                                          |
|-----------------|------------------------------------------------|
| Data de início  | 17/05/2021                                     |
| Data de término | 31/05/2021                                     |
| Total de pontos | 103                                            |
| Duração         | 14 dias                                        |
| Líder           | [Diego Winter](https://github.com/diegowinter) |

## Papéis
| Papel                     | Nome                                                       |
|---------------------------|------------------------------------------------------------|
| Desenvolvedor e Avaliador | [Diego Winter](https://github.com/diegowinter)             |
| Desenvolvedor e Avaliador | [Hernandes Erick](https://github.com/hern4ndes)            |
| Desenvolvedor e Avaliador | [Leandro Oliveira](https://github.com/oliveira-leandro826) |
| Desenvolvedor e Avaliador | [Maria Theresa](https://github.com/MariaTheresa1)          |

## História planejada do Sprint
| Backlog item                      | Atividade                                                   | Issues | Pontos | Responsável                                                                                        | Finalizada             |
|-----------------------------------|-------------------------------------------------------------|--------|--------|----------------------------------------------------------------------------------------------------|------------------------|
| PB-1: Cadastro de animal          | Implementar tela de cadastro de animal (Front-end)          | [#5](https://github.com/ES2-UFPI/MiAuDocao/issues/5)       | 13     | [Diego Winter](https://github.com/diegowinter)                                                     | <ul><li>[x] </li></ul> |
| PB-1: Cadastro de animal          | Implementar endpoint de cadastro de animal (Back-end)       | [#6](https://github.com/ES2-UFPI/MiAuDocao/issues/6)       | 10     | [Diego Winter](https://github.com/diegowinter)                                                     | <ul><li>[x] </li></ul> |
| PB-2: Busca de animal por mapa    | Implementar tela de busca por mapa                          | [#7](https://github.com/ES2-UFPI/MiAuDocao/issues/7)       | 18     | [Maria Theresa](https://github.com/MariaTheresa1), [Hernandes Erick](https://github.com/hern4ndes) | <ul><li>[x] </li></ul> |
| PB-2: Busca de animal por mapa    | Implementar endpoint de busca de animais                    | [#8](https://github.com/ES2-UFPI/MiAuDocao/issues/8)       | 21     | [Maria Theresa](https://github.com/MariaTheresa1), [Hernandes Erick](https://github.com/hern4ndes) | <ul><li>[x] </li></ul> |
| PB-3: Busca de animal por filtros | Implementar widget de item de animal                        | [#9](https://github.com/ES2-UFPI/MiAuDocao/issues/9)       | 8      | [Leandro Oliveira](https://github.com/oliveira-leandro826)                                         | <ul><li>[x] </li></ul> |
| PB-3: Busca de animal por filtros | Implementar tela de resultados de busca                     | [#10](https://github.com/ES2-UFPI/MiAuDocao/issues/10)        | 16     | [Leandro Oliveira](https://github.com/oliveira-leandro826)                                         | <ul><li>[x] </li></ul> |
| PB-4: Visualizar perfil de animal | Implementar tela de visualizar animal                       | [#11](https://github.com/ES2-UFPI/MiAuDocao/issues/11)       | 10     | [Hernandes Erick](https://github.com/hern4ndes)                                                    | <ul><li>[x] </li></ul> |
| PB-4: Visualizar perfil de animal | Implementar endpoint de requisitar informações de um animal | [#12](https://github.com/ES2-UFPI/MiAuDocao/issues/12)       | 7      | [Hernandes Erick](https://github.com/hern4ndes)                                                    | <ul><li>[x] </li></ul> |

## Avaliação de desempenho
| Membro                                                     | Desempenho                               | Avaliação |
|------------------------------------------------------------|------------------------------------------|-----------|
| [Diego Winter](https://github.com/diegowinter)             | Executou com êxito suas atividades.      | 1.0       |
| [Hernandes Erick](https://github.com/hern4ndes)            | Executou com êxito suas atividades.      | 1.0       |
| [Leandro Oliveira](https://github.com/oliveira-leandro826) | Executou com êxito suas atividades.      | 1.0       |
| [Maria Theresa](https://github.com/MariaTheresa1)          | Executou com êxito suas atividades.      | 1.0       |

## Sprint Review
### Planejado
* Cadastro de animais: Possibilidade de incluir um animal no MiAuDoção;
* Busca interativa de animais pelo mapa: Exibição de um mapa para mostrar resultados de busca em forma de marcadores;
* Busca de animais por lista com filtragem: Exibição de resultados de busca em forma de lista, com a possibilidade de filtragem de resultados;
* Visualização de informações de um animal: Mostra todas as informações de um animal selecionado.

### Implementado
* Todas as atividades planejadas foram implementadas.

## Sprint Retrospective
### Problemas
* O app está requisitando ao sistema operacional a localização toda vez que a tela de busca é aberta, causando um pouco de lentidão;
* Percebemos que as atividades poderiam ser divididas em partes ainda menores só quando o desenvolvimento foi iniciado;
* Os pontos dados para as atividades foram um pouco mais altos devido à falta de uma definição melhor do que seria uma atividade de um ponto.

### Ações
* Dividir itens do Product Backlog em atividades ainda menores;
* Atribuir pontos adequados às atividades.

# 2ª Iteração
## Informações do Sprint
| Descrição       | Valor                                           |
|-----------------|-------------------------------------------------|
| Data de início  | 14/06/2021                                      |
| Data de término | 28/06/2021                                      |
| Total de pontos | 35                                              |
| Duração         | 14 dias                                         |
| Líder           | [Hernandes Erick](https://github.com/hern4ndes) |

## Papéis
| Papel                     | Nome                                                       |
|---------------------------|------------------------------------------------------------|
| Desenvolvedor e Avaliador | [Diego Winter](https://github.com/diegowinter)             |
| Desenvolvedor e Avaliador | [Hernandes Erick](https://github.com/hern4ndes)            |
| Desenvolvedor e Avaliador | [Leandro Oliveira](https://github.com/oliveira-leandro826) |
| Desenvolvedor e Avaliador | [Maria Theresa](https://github.com/MariaTheresa1)          |

## História planejada do Sprint

| Backlog item                          | Atividade                                                              | Issues | Pontos | Responsável                                                                                        | Finalizada |
|---------------------------------------|------------------------------------------------------------------------|--------|--------|----------------------------------------------------------------------------------------------------|------------|
| PB-5: Manifestação de Interesse       | Implementar endpoint para manifestar interesse em um animal           |  [#26](https://github.com/ES2-UFPI/MiAuDocao/issues/26)      | 4      | [Maria Theresa](https://github.com/MariaTheresa1) |  <ul><li>[x] </li></ul>            |
| PB-6: Visualizar perfil de usuário    | Implementar endpoint para retornar dados de um usuario                 |  [#33](https://github.com/ES2-UFPI/MiAuDocao/issues/33)      | 4      | [Leandro Oliveira](https://github.com/oliveira-leandro826)                                         |  <ul><li>[x] </li></ul>            |
| PB-6: Visualizar perfil de usuário    | Implementar tela de visualizar perfil de usuário                       |  [#34](https://github.com/ES2-UFPI/MiAuDocao/issues/34)      | 4      | [Leandro Oliveira](https://github.com/oliveira-leandro826)                                         |  <ul><li>[x] </li></ul>            |
| PB-7: Visualizar feed                 | Alterar busca por lista para usar parâmetros definidos pelo usuário    |    [#27](https://github.com/ES2-UFPI/MiAuDocao/issues/27)    | 2      | [Maria Theresa](https://github.com/MariaTheresa1) |  <ul><li>[x] </li></ul>            |
| PB-8: Cadastro de usuário             | Criar nova entidade usuário para se relacionar com a entidade animal   |   [#28](https://github.com/ES2-UFPI/MiAuDocao/issues/29)     | 2      | [Diego Winter](https://github.com/diegowinter)                                                     |  <ul><li>[x] </li></ul>            |
| PB-8: Cadastro de usuário             | Implementar endpoint para cadastro de usuário                          |    [#29](https://github.com/ES2-UFPI/MiAuDocao/issues/29)    | 3      | [Diego Winter](https://github.com/diegowinter)                                                     |  <ul><li>[x] </li></ul>            |
| PB-8: Cadastro de usuário             | Implementar tela de cadastro de usuário                                |  [#30](https://github.com/ES2-UFPI/MiAuDocao/issues/30)      | 4      | [Diego Winter](https://github.com/diegowinter)                                                     |  <ul><li>[x] </li></ul>            |
| PB-9: Marcar animal como adotado        | Implementar endpoint de marcar animal como adotado                                   |    [#31](https://github.com/ES2-UFPI/MiAuDocao/issues/31)    | 2      | [Diego Winter](https://github.com/diegowinter)                                                     |  <ul><li>[x] </li></ul>            |
| PB-10: Consultar histórico de animais | Implementar endpoint para retornar animais de um usuário              |  [#35](https://github.com/ES2-UFPI/MiAuDocao/issues/35)      | 2      | [Hernandes Erick](https://github.com/hern4ndes)                                                    |  <ul><li>[x] </li></ul>            |
| PB-10: Consultar histórico de animais | Implementar endpoint para retornar interessados em um animal           |   [#36](https://github.com/ES2-UFPI/MiAuDocao/issues/36)    | 2      | [Hernandes Erick](https://github.com/hern4ndes)                                                    |  <ul><li>[x] </li></ul>            |
| PB-10: Consultar histórico de animais | Implementar endpoint para retornar animais que o usuário tem interesse |    [#37](https://github.com/ES2-UFPI/MiAuDocao/issues/37)    | 2      | [Hernandes Erick](https://github.com/hern4ndes)                                                    |  <ul><li>[x] </li></ul>            |
| PB-10: Consultar histórico de animais | Implementar tela de histórico de animais                               |  [#38](https://github.com/ES2-UFPI/MiAuDocao/issues/38)      | 4      | [Hernandes Erick](https://github.com/hern4ndes)                                                    |  <ul><li>[x] </li></ul>            |

## Avaliação de desempenho
| Membro                                                     | Desempenho                               | Avaliação |
|------------------------------------------------------------|------------------------------------------|-----------|
| [Diego Winter](https://github.com/diegowinter)             | Executou com êxito suas atividades.      | 1.0       |
| [Hernandes Erick](https://github.com/hern4ndes)            | Executou com êxito suas atividades.      | 1.0       |
| [Leandro Oliveira](https://github.com/oliveira-leandro826) | Executou com êxito suas atividades.      | 1.0       |
| [Maria Theresa](https://github.com/MariaTheresa1)          | Executou com êxito suas atividades.      | 1.0       |

## Sprint Review
### Planejado
* Implementar manifestação de interesse em um animal;
* Visualizar perfil de um usuário;
* Visualizar feed (sugestões iniciais de busca);
* Cadastro de usuário;
* Marcar animal como adotado;
* Consultar histórico de animais.

### Implementado
* Todas as atividades planejadas foram implementadas.

## Sprint Retrospective
### Problemas
* A execução dos testes se mostrou instável, provavelmente por problemas com a conexão com o MySQL, tendo como consequência o desenvolvimento de testes apenas no final da sprint e em pouca quantidade. 

### Ações
* Verificar as causas dos problemas e solucioná-las; 
* Implementação de mais testes.

### Testes
| Descrição do Teste                                         | Desenvolvedor    | Teste                                                                                                      | Issue relacionada |
|----------------------------------------------------|------------------|------------------------------------------------------------------------------------------------------------|-------------------|
| Criação de um animal                               | [Diego Winter](https://github.com/diegowinter)     | [animal.test.js](https://github.com/ES2-UFPI/MiAuDocao/blob/main/miaudocao_api/__tests__/animal.test.js)   | [#6](https://github.com/ES2-UFPI/MiAuDocao/issues/6)                  |
| Requisição de um animal                            | [Leandro Oliveira](https://github.com/oliveira-leandro826) | [animal.test.js](https://github.com/ES2-UFPI/MiAuDocao/blob/main/miaudocao_api/__tests__/animal.test.js)   | [#12](https://github.com/ES2-UFPI/MiAuDocao/issues/12)                   |
| Requisição de interessados em um animal            | [Hernandes Erick](https://github.com/hern4ndes)  | [animal.test.js](https://github.com/ES2-UFPI/MiAuDocao/blob/main/miaudocao_api/__tests__/animal.test.js)   | [#36](https://github.com/ES2-UFPI/MiAuDocao/issues/36)                   |
| Criação de um usuário                              | [Diego Winter](https://github.com/diegowinter)     | [usuario.test.js](https://github.com/ES2-UFPI/MiAuDocao/blob/main/miaudocao_api/__tests__/usuario.test.js) | [#29](https://github.com/ES2-UFPI/MiAuDocao/issues/29)                  |
| Requisição de animais de um usuário                | [Hernandes Erick](https://github.com/hern4ndes)  | [usuario.test.js](https://github.com/ES2-UFPI/MiAuDocao/blob/main/miaudocao_api/__tests__/usuario.test.js) | [#35](https://github.com/ES2-UFPI/MiAuDocao/issues/35)                  |
| Requisição de animais que um usuário tem interesse | [Maria Theresa](https://github.com/MariaTheresa1)    | [usuario.test.js](https://github.com/ES2-UFPI/MiAuDocao/blob/main/miaudocao_api/__tests__/usuario.test.js) | [#37](https://github.com/ES2-UFPI/MiAuDocao/issues/37)                 |

[Detalhes da execução do workflow](https://github.com/ES2-UFPI/MiAuDocao/runs/2927064788?check_suite_focus=true)

# 3ª Iteração
## Informações do Sprint
| Descrição       | Valor                                             |
|-----------------|---------------------------------------------------|
| Data de início  | 05/07/2021                                        |
| Data de término | 19/07/2021                                        |
| Total de pontos | 43                                                |
| Duração         | 14 dias                                           |
| Líder           | [Maria Theresa](https://github.com/MariaTheresa1) |

## Papéis
| Papel                     | Nome                                                       |
|---------------------------|------------------------------------------------------------|
| Desenvolvedor e Avaliador | [Diego Winter](https://github.com/diegowinter)             |
| Desenvolvedor e Avaliador | [Hernandes Erick](https://github.com/hern4ndes)            |
| Desenvolvedor e Avaliador | [Leandro Oliveira](https://github.com/oliveira-leandro826) |
| Desenvolvedor e Avaliador | [Maria Theresa](https://github.com/MariaTheresa1)          |

## História planejada do Sprint
| Backlog item                            | Atividade                                                                                                                   | Issues                                                 | Pontos | Responsável                                                | Finalizada             |
|-----------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------|--------|------------------------------------------------------------|------------------------|
| PB-11: Sistema de perguntas e respostas | Criar entidade pergunta para armazenar dados de uma pergunta e resposta                                                     | [#59](https://github.com/ES2-UFPI/MiAuDocao/issues/59) |   1    | [Diego Winter](https://github.com/diegowinter)             | <ul><li>[x] </li></ul> |
| PB-11: Sistema de perguntas e respostas | Implementar endpoint para cadastrar uma pergunta                                                                            | [#60](https://github.com/ES2-UFPI/MiAuDocao/issues/60) |   2    | [Diego Winter](https://github.com/diegowinter)             | <ul><li>[x] </li></ul> |
| PB-11: Sistema de perguntas e respostas | Implementar endpoint para responder à uma pergunta                                                                          | [#61](https://github.com/ES2-UFPI/MiAuDocao/issues/61) |   2    | [Diego Winter](https://github.com/diegowinter)             | <ul><li>[x] </li></ul> |
| PB-11: Sistema de perguntas e respostas | Alterar tela de visualizar animal para novo card de perguntas e resposta                                                    | [#62](https://github.com/ES2-UFPI/MiAuDocao/issues/62) |   3    | [Diego Winter](https://github.com/diegowinter)             | <ul><li>[x] </li></ul> |
| PB-11: Sistema de perguntas e respostas | Implementar tela de perguntas e respostas a partir de uma visualização de animal                                            | [#63](https://github.com/ES2-UFPI/MiAuDocao/issues/63) |   4    | [Diego Winter](https://github.com/diegowinter)             | <ul><li>[x] </li></ul> |
| PB-11: Sistema de perguntas e respostas | Adicionar uma opção no item de animal para abrir a tela de perguntas para o usuário responder                               | [#64](https://github.com/ES2-UFPI/MiAuDocao/issues/64) |   1    | [Diego Winter](https://github.com/diegowinter)             | <ul><li>[x] </li></ul> |
| PB-11: Sistema de perguntas e respostas | Adaptar a tela de perguntas para que o usuário que cadastrou o animal possa responder perguntas abertas                     | [#65](https://github.com/ES2-UFPI/MiAuDocao/issues/65) |   3    | [Diego Winter](https://github.com/diegowinter)             | <ul><li>[x] </li></ul> |
| PB-12: Alertas                          | Implementar funcionalidade para notificar o usuário de alguma novidade                                                      | [#66](https://github.com/ES2-UFPI/MiAuDocao/issues/66) |   6    | [Maria Theresa](https://github.com/MariaTheresa1)          | <ul><li>[x] </li></ul> |
| PB-13: Visualizar notificações          | Criar entidade notificação para armazenar dados de uma notificação                                                          | [#67](https://github.com/ES2-UFPI/MiAuDocao/issues/67) |   1    | [Maria Theresa](https://github.com/MariaTheresa1)          | <ul><li>[x] </li></ul> |
| PB-13: Visualizar notificações          | Implementar funcionalidade para exibir notificações                                                                          | [#68](https://github.com/ES2-UFPI/MiAuDocao/issues/68) |   3    | [Maria Theresa](https://github.com/MariaTheresa1)          | <ul><li>[x] </li></ul> |
| PB-13: Visualizar notificações          | Implementar endpoint para requisitar notificações de um usuário                                                             | [#69](https://github.com/ES2-UFPI/MiAuDocao/issues/69) |   3    | [Maria Theresa](https://github.com/MariaTheresa1)          | <ul><li>[x] </li></ul> |
| PB-14: Marcar animal como favorito      | Criar entidade favorito para armazenar favoritos                                                                            | [#70](https://github.com/ES2-UFPI/MiAuDocao/issues/70) |   1    | [Leandro Oliveira](https://github.com/oliveira-leandro826) | <ul><li>[x] </li></ul> |
| PB-14: Marcar animal como favorito      | Criar endpoint para adicionar um favorito                                                                                   | [#71](https://github.com/ES2-UFPI/MiAuDocao/issues/71) |   2    | [Leandro Oliveira](https://github.com/oliveira-leandro826) | <ul><li>[x] </li></ul> |
| PB-14: Marcar animal como favorito      | Alterar a response da requisição de um animal para mostrar se o animal requisitado pelo usuário conectado já é seu favorito | [#72](https://github.com/ES2-UFPI/MiAuDocao/issues/72) |   1    | [Leandro Oliveira](https://github.com/oliveira-leandro826) | <ul><li>[x] </li></ul> |
| PB-15: Visualizar favoritos             | Criar endpoint para requisitar os favoritos de um usuário                                                                   | [#73](https://github.com/ES2-UFPI/MiAuDocao/issues/73) |   2    | [Hernandes Erick](https://github.com/hern4ndes)            | <ul><li>[x] </li></ul> |
| PB-15: Visualizar favoritos             | Alterar widget de item de animal para adaptar à lista de favoritos                                                        | [#74](https://github.com/ES2-UFPI/MiAuDocao/issues/74) |   3    | [Hernandes Erick](https://github.com/hern4ndes)            | <ul><li>[x] </li></ul> |
| PB-15: Visualizar favoritos             | Criar tela de visualizar favoritos                                                                                          | [#75](https://github.com/ES2-UFPI/MiAuDocao/issues/75) |   5    | [Hernandes Erick](https://github.com/hern4ndes)            | <ul><li>[x] </li></ul> |

## Avaliação de desempenho
| Membro                                                     | Desempenho                               | Avaliação |
|------------------------------------------------------------|------------------------------------------|-----------|
| [Diego Winter](https://github.com/diegowinter)             | Executou com êxito suas atividades.      | 1.0       |
| [Hernandes Erick](https://github.com/hern4ndes)            | Executou com êxito suas atividades.      | 1.0       |
| [Leandro Oliveira](https://github.com/oliveira-leandro826) | Executou com êxito suas atividades.      | 1.0       |
| [Maria Theresa](https://github.com/MariaTheresa1)          | Executou com êxito suas atividades.      | 1.0       |

## Sprint Review
### Planejado
* Sistema de perguntas e respostas;
* Alertas;
* Visualizar notificações;
* Marcar animal como favorito;
* Visualizar favoritos.

### Implementado
* Todas as atividades planejadas foram implementadas.

## Sprint Retrospective
### Problemas
* As notificações não são enviadas para o sistema de notificações do aparelho do usuário (feature prevista em outro item do Product Backlog), com o usuário tendo que consultar a tela de notificações para ver novas;
* Endpoints que retornam listas não possuem um sistema de paginação, podendo fazer com que muitos resultados causem problemas de desempenho.

### Ações
* Implementar a feature de notificações em tempo real;
* Implementar um sistema de paginação em endpoints que retornam listas de dados, para melhorar a performance.

## Primeira versão
**Web:** [https://miaudocaobeta.netlify.app](https://miaudocaobeta.netlify.app)

**Android:** Disponível na release [MiAuDoção v1.0.0](https://github.com/ES2-UFPI/MiAuDocao/releases/tag/v1.0.0)