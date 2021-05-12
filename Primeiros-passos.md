# Conteúdo
- [Criando e executando um projeto Flutter](#criando-e-executando-um-projeto-flutter)
- [Executando a partir do VS Code](#executando-a-partir-do-vs-code)

# Criando e executando um projeto Flutter
* Vá até uma pasta onde você queira criar o projeto (Ex.: Documentos);
* Abra o terminal na pasta escolhida;
* Execute o comando `flutter create nome_do_projeto` (onde `nome_do_projeto` é o nome de sua escolha para o projeto) e aguarde a criação;
* Para entrar no diretório do projeto, execute `cd nome_do_projeto`;
* Inicie um emulador no AVD Manager do Android Studio. Para instalar e executar a aplicação, execute o comando `flutter run`. Caso não tenha nenhum emulador em execução, a aplicação será executada no Chrome ou outro navegador compatível;
* Observe os arquivos e pastas criados. Na pasta `lib` é onde devemos incluir o código-fonte da nossa aplicação. Observe também que temos um arquivo `main.dart` contendo o código da aplicação inicial;
* Ao concluir a instalação, teremos a seguinte aplicação:

<p align="center"> 
<img src="https://user-images.githubusercontent.com/24456956/117973166-6c1bcd80-b302-11eb-9d77-07eb8722eb47.png">
</p>

# Executando a partir do VS Code
* Abra a pasta do projeto no VS Code;
* No canto inferior direito será exibido o atual dispositivo selecionado para execução. Clique nele caso queira alterá-lo. Se não houver nenhum dispositivo, será exibido **No Device**. Ao clicar, você poderá iniciar a partir do menu que surgir qualquer emulador instalado pelo AVD Manager do Android Studio ou os navegadores compatíveis instalados no seu computador;
* No menu **Run**, selecione a opção **Run Without Debugging**;
* Aguarde a instalação do aplicativo no dispositivo. Este processo poderá levar alguns minutos.
