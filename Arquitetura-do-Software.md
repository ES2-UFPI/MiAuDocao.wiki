Nesta página estão contidas informações sobre a arquitetura do MiAuDoção.

# Visão geral
O projeto será construído em uma arquitetura baseada em camadas, onde fizemos uma pequena alteração na popular arquitetura de três camadas, adicionando uma nova camada com o padrão de projeto Facade. A camada cliente (camada de apresentação) vai ser responsável por interagir com a fachada do projeto. Esta fachada (camada de fachada), se comunicará com a API do MiAuDoção, realizando requisições de dados e autenticação, sendo uma interface de forma simplificada para a camada cliente. A camada lógica (camada de negócio) se responsabiliza pelas requisições que chegam da camada fachada. E a camada de banco de dados (camada de dados) será onde a camada lógica fará o armazenamento e recuperação de todos os dados do MiAuDoção.

<p align="center"> 
<img src="https://user-images.githubusercontent.com/24456956/116629535-d490a500-a927-11eb-814c-d25e3880cd0f.jpg">
</p>

# Detalhamento dos módulos
Podemos definir mais detalhes sobre os módulos da arquitetura do MiAuDoção:

### Cliente
A aplicação Web e Mobile que será operada pelos usuários do MiAuDoção, e compreende a camada de apresentação. Como Flutter é um framework essencialmente reativo, utilizaremos também o padrão de projeto **Observer** para gerenciar o estado da aplicação.

### Fachada
Uma camada situada no **cliente** responsável por combinar requisições e gerenciar o ciclo de vida da **MiAuDoção API** no **cliente**. Assim, qualquer requisição à **MiAuDoção API** será feita através da **fachada**. 

### MiAuDoção API
Uma **REST API** responsável por atender as requisições vindas da **fachada** no **cliente**, e compreende a camada de negócio (lógica). Recebe e responde requisições no formato JSON. No caso de autenticação, faz uma série de verificações para fornecer acesso ao **cliente**, para que seja possível a realização de novas requisições de dados no **banco de dados**.
A **MiAuDoção API** será construída usando o framework Express em Node.js, linguagem JavaScript. Como precisamos organizar a estrutura da API, utilizaremos nela o padrão **MVC** (Model-View-Controller).

### Banco de Dados
Responsável por armazenar todos os dados do MiAuDoção. Irá armazenar dados de usuários, de animais, de notificações e de autenticação.

# Diagrama de implantação
Este é o Diagrama de Implantação do MiAuDoção:
<p align="center"> 
<img src="https://user-images.githubusercontent.com/24456956/116629420-985d4480-a927-11eb-9bc0-e83a55220be1.png">
</p>
A aplicação Web ou Mobile (cliente) se comunicará com o servidor (REST API) através de requisições. Este servidor de aplicação está implantado em um serviço, e irá comunicar-se com o banco de dados, que deve estar separado. Assim, alterações no cliente, servidor de aplicação ou banco de dados não afetam diretamente as outras camadas citadas, desde que bem definidas as independências.

A fachada, apesar de ser uma camada definida na arquitetura, ela se encontra dentro do cliente. Vale complementar que esta subdivisão permite que alterações na fachada não afetem o cliente como um todo, desde que sejam mantidas as interfaces entre eles.

# Definição tecnológica
O projeto irá utilizar as seguintes tecnologias para implementação:
|                     | Tecnologia | Linguagem  |
|---------------------|------------|------------|
| Cliente             | Flutter    | Dart       |
| API                 | Express    | JavaScript |
| Banco de Dados      | MySQL      | SQL        |

Podemos definir também outras tecnologias e serviços que iremos utilizar para desenvolver e implantar:
* **Visual Studio Code**: editor de código-fonte;
* **Heroku**: servidor para implantação da API;
* **Netlify**: servidor para implantação da versão Web.

# Resumo
Podemos resumir os principais pontos da arquitetura do MiAuDoção:
* Arquitetura de camadas: Apresentação (Cliente), Fachada, Negócio (Lógica) e Dados;
* Fachada como camada auxiliadora do Cliente;
* Uso de **três** padrões de projeto: Facade, Observer e MVC;
* Uso das tecnologias Flutter, Express e MySQL;
* Implantações no Heroku e Netlify.