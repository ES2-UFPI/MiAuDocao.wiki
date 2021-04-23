Nesta página você pode conferir todos os tutoriais que auxiliam o desenvolvimento do MiAuDoção.

# Índice
- [Preparando o ambiente de desenvolvimento Flutter](#preparando-o-ambiente-de-desenvolvimento-flutter)
  * [Linux](#linux)
    + [1. Instalando o Java](#1-instalando-o-java)
    + [2. Instalando o Git](#2-instalando-o-git)
    + [3. Instalando o VS Code](#3-instalando-o-vs-code)
    + [4. Instalando o Android Studio](#4-instalando-o-android-studio)
    + [5. Instalando o Flutter](#5-instalando-o-flutter)
    + [6. Demais configurações](#6-demais-configura--es)
  * [Windows](#windows)
    + [1. Instalando o Java](#1-instalando-o-java-1)
    + [2. Instalando o Git](#2-instalando-o-git-1)
    + [3. Instalando o VS Code](#3-instalando-o-vs-code-1)
    + [4. Instalando o Android Studio](#4-instalando-o-android-studio-1)
    + [5. Instalando o Flutter](#5-instalando-o-flutter-1)
    + [6. Demais configurações](#6-demais-configura--es-1)
- [Primeiros passos](#primeiros-passos)
  * [Criando e executando um projeto Flutter](#criando-e-executando-um-projeto-flutter)
  * [Executando a partir do VS Code](#executando-a-partir-do-vs-code)

# Preparando o ambiente de desenvolvimento Flutter
Esta seção é dedicada à preparação do ambiente de desenvolvimento do Flutter para iniciar o desenvolvimento da aplicação.

## Linux
> 🎥 Caso preferir, confira o vídeo [Tutorial Flutter: Preparando o Ambiente de Desenvolvimento no Linux](https://www.youtube.com/watch?v=NtShbrg0StU)

### 1. Instalando o Java
* Abra o terminal;
* Atualize a lista de pacotes com o comando `sudo apt-get update`;
* Instale o Open JDK com o comando `sudo apt-get install openjdk-8-jdk`;
* Após a instalação, verifique se foi bem-sucedida executando o comando `java -version`.

### 2. Instalando o Git
* Ainda no terminal, execute o comando `sudo apt-get install git`;
* Após a instalação, verifique se foi bem-sucedida executando o comando `git --version`.

### 3. Instalando o VS Code
* Em code.visualstudio.com baixe o pacote de acordo com sua distribuição;
* Execute o pacote para instalação.

### 4. Instalando o Android Studio
* Abra a Ubuntu Software ou gerenciador de pacotes equivalente;
* Procure por "Android Studio";
* Faça o download e instalação;
* Execute o Android Studio e prossiga com a instalação normalmente;
* Na janela principal do Android Studio vá até **Configure**, e em seguida, **Plugins**;
* Busque pelo plugin **Flutter**, instale-o e depois clique em **Restart IDE**.

### 5. Instalando o Flutter
* No terminal, execute o comando
```
sudo snap install flutter --classic
```
* Execute o comando `flutter doctor` e aguarde a verificação;
* Execute o comando `flutter doctor --android-licenses` para revisar e aceitar as licenças.

### 6. Demais configurações
* Abra o VS Code, e na opção de extensões, procure por **Flutter** e instale;
* Caso o Android Studio esteja aberto, feche-o;
* No terminal, execute estes dois comandos, um de cada vez:
```
flutter config --android-sdk="$HOME/Android/Sdk"
flutter config --android-studio-dir="/snap/android-studio/current/android-studio/"
```
* Abra o Android Studio novamente e vá em **Configure** e depois em **AVD Manager**;
* Clique no botão ▶ para iniciar o emulador;
* Para desenvolvimento web, instale também o navegador [Chrome](https://www.google.com/chrome/) caso não o possua.

## Windows
Para facilitar a configuração no Windows, é necessário fazer a instalação do gerenciador de pacotes [Chocolatey](https://chocolatey.org/).

### 1. Instalando o Java
* Abra o Windows PowerShell como administrador;
* Execute o comando `choco install jdk8`;
* Aceite a execução do script e aguarde o download e instalação;
* Feche a janela do PowerShell e o abra novamente;
* Execute o comando `java -version` para ver se foi instalado com sucesso.

### 2. Instalando o Git
* Ainda no PowerShell (como administrador), execute o comando `choco install git`;
* Aceite a execução do script e aguarde o download e instalação;
* Feche a janela do PowerShell e o abra novamente;
* Execute o comando `git --version` para ver se foi instalado com sucesso.

### 3. Instalando o VS Code
* Ainda no PowerShell (como administrador), execute o comando `choco install vscode`;
* Aceite a execução do script e aguarde o download e instalação;
* O VS Code já poderá ser encontrado em sua máquina.

### 4. Instalando o Android Studio
* Ainda no PowerShell (como administrador), execute o comando `choco install androidstudio`;
* Aceite a execução do script e aguarde o download e instalação;
* No menu Iniciar, procure pelo Android Studio e abra-o;
* Siga os passos de configuração normalmente;
* Na janela principal do Android Studio vá até **Configure**, e em seguida, **Plugins**;
* Busque pelo plugin **Flutter**, instale-o e depois clique em **Restart IDE**.

### 5. Instalando o Flutter
* Ainda no PowerShell (como administrador), execute o comando `choco install flutter`;
* Aceite a execução do script e aguarde o download e instalação;
* Feche a janela do PowerShell e o abra novamente;
* Execute o comando `flutter doctor` e aguarde a verificação;
* Execute o comando `flutter doctor --android-licenses` para revisar e aceitar as licenças.

### 6. Demais configurações
* Abra o VS Code, e na opção de extensões, procure por **Flutter** e instale;
* Abra o Android Studio novamente e vá em **Configure** e depois em **AVD Manager**;
* Clique no botão ▶ para iniciar o emulador;
* Para desenvolvimento web, instale também o navegador [Chrome](https://www.google.com/chrome/) caso não o possua. O navegador Microsoft Edge também é suportado, porém na saída do comando `flutter doctor` ainda haverá um aviso de ausência do Chrome.

> ⚠ A necessidade de reiniciar o terminal no Windows se deve ao fato de que ele precisa recarregar as entradas recém adicionadas no PATH.

# Primeiros passos
## Criando e executando um projeto Flutter
* Vá até uma pasta onde você queira criar o projeto (Ex.: Documentos);
* Abra o terminal na pasta escolhida;
* Execute o comando `flutter create nome_do_projeto` (onde `nome_do_projeto` é o nome de sua escolha para o projeto) e aguarde a criação;
* Para entrar no diretório do projeto, execute `cd nome_do_projeto`;
* No final das instruções de configuração foi iniciado o emulador no Android Studio. Para instalar e executar a aplicação, execute o comando `flutter run`.

## Executando a partir do VS Code
* Abra a pasta do projeto no VS Code;
* No canto inferior direito será exibido o atual dispositivo selecionado para execução. Clique nele caso queira alterá-lo. Se não houver nenhum dispositivo, será exibido **No Device**. Ao clicar, você poderá iniciar a partir do menu que surgir qualquer emulador instalado pelo AVD Manager do Android Studio ou os navegadores compatíveis instalados no seu computador;
* No menu **Run**, selecione a opção **Run Without Debugging**;
* Aguarde a instalação do aplicativo no dispositivo. Este processo poderá levar alguns minutos.
