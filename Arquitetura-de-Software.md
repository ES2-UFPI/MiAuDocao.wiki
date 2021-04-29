Nesta página estão contidas informações sobre a arquitetura do MiAuDoção.

# Visão geral
O projeto será construído em uma arquitetura baseada em camadas, onde fizemos uma pequena alteração na popular arquitetura de três camadas. A camada cliente (camada de apresentação) vai ser responsável por interagir com a fachada do projeto. Esta fachada (camada de fachada), se comunicará com a API do MiAuDoção, realizando requisições de dados e autenticação, sendo uma interface de forma simplificada para a camada cliente. A camada lógica (camada de negócio) se responsabiliza pelas requisições que chegam da camada fachada. E a camada de Banco de Dados (camada de dados) será onde a camada lógica fará o armazenamento e recuperação de todos os dados do MiAuDoção.

<p align="center"> 
<img src="images/arquitetura.jpg">
</p>
