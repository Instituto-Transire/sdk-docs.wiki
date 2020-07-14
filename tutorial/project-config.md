---
title: Configuração Lib PAX
description: Tuttorial para utilizar a lib pax
published: true
date: 2020-06-10T15:22:18.204Z
tags: 
editor: undefined
---



>  Aqui você encontrará duas formas de configurar seu projeto. De forma manual ou utilizando o script de configuração, além de conhecer como  criar um projeto android.
{.is-info}

**Escolha o que deseja fazer:**
- [Criar um projeto  *Criação de um projeto no Android Studio* ](#criarProjeto)
- [Configurar bliblioteca manualmente *Aqui você poderá conhecer  passo a passo de como configurar a biblioteca para ser utilizada em seu projeto* ](#configuraManual)
- [Configuração automatizada  *Aqui você  poderá configurar seu projeto de prática e rápida para os sistemas `Windows` e `Linux`*](#scriptAutomatic)
{.links-list}


# Criar um projeto android{#criarProjeto}

Abra o android Studio e siga os passos a abaixo:
>`New` :arrow_right: `New Project` :arrow_right: `Empty Activity`


 <div  style="text-align:center">
    <img style = "width: 30vw; height: px;" src=/create_project.png/>
  </div>
  
# Configuração manual{#configuraManual}

>  É obrigatório ter um projeto já criado
{.is-info}

1. Baixe a biblioteca neste [link](https://git.transire.com.br/SDK/library).
1. Copie a lib `NeptuneLiteApi_V3.07.01_20190808.jar` para a pasta `app/libs` do projeto;
1. Você precisará adicionar a lib como depedência do projeto para isso siga: {#adddependencia}

- `File` :arrow_right: `Project Struture` :arrow_right: `Dependencies` 
- `+` :arrow_right: `jar dependency` :arrow_right: `(selecione a lib que foi copiada para pasta)` :arrow_right: `apply` :arrow_right: `ok` 
 
 A imagem a seguir mostra os passos que devem ser seguidos:
 <div style="text-align:center">
    <img src=/clibpax-step-3.png/>
  </div>
4. Adicione permissão: 

> Essa permissão irá depender do tipo de aplicação que você irá desenvolver como exemplo iremos mostrar como adicionar permissão para impressora, lembrando que poderia ser **leitor de chip**, **leitor QrCode** entre outros hardwares
{.is-info}

- Para impressora você precisará adicionar o código a seguir no arquivo  `AndroidManifest.xml` do seu projeto
```xml
	<uses-permission android:name="com.pax.permission.PRINTER"/>
```
  
  <div style="text-align:center">
    <img src=/clibpax-step-4.png/>
  </div>
  
5. Crie uma pasta `app/src/main/jniLibs/` dentro desta adcione a pasta `armeabi` que se encontra na pasta library que você baixou, nesta estão os arquivos compartilhdos (**libDCL<span>.so, libDeviceConfig<span>.so, libiconv<span>.so, libIGLBarDecoder<span>.so, libZBarDecoder<span>.so** )
  
> Tenha certeza que criou a pasta no diretório correto, caso contrário terá erro de compilação.
  {.is-warning}
  
  A imagem a seguir mostra o resultado:
  <div style="text-align:left">
    <img src=/clibpax-step-5.png/>
  </div>

6. Adicione o sequinte comando no arquivo: gradle.properties :
  ```
  		android.useDeprecatedNdk=true
 ```
  Como mostra a imagem a seguir:
  <div style="text-align:left">
    <img src=/clibpax-step-6.png/>
  </div>  
7. Adicione o seguinte comando no arquivo build.gradle(app) dentro da estrutura defautConfig:

  ```
    ndk {
            abiFilters "armeabi", "armeabi-v7a", "x86", "mips"
        }
  ```
  A imagem a seguir mostra o resultado:
  <div style="text-align:left">
    <img src=/clibpax-step-7.png/>
  </div>
  
 > Tudo pronto, agora você poderá fazer uso da biblioteca NeptuneLiteApi . **Boa Sorte!**
 {.is-success}
  
 # Configuração automatizada{#scriptAutomatic}
  Nessa sessão você poderá fazer uso um script para configurar o projeto para você.
  >Antes de mais nada baixe a biblioteca no [link](https://git.transire.com.br/SDK/library).
  {.is-info}
## Executando script no Windows
 Para executar o script é nescessário do **git** instalado, para a utilização do `Git Bash`. Você pode fazer download do git [aqui](https://git-scm.com/downloads), caso não tenha instalado.
  
  1. Após baixar a [library](https://git.transire.com.br/SDK/library), descompacte a pasta e acesse o diretório através do GIT BASH.
  1. Com o GIT BASH aberto, digite : 
  ```
  sh configure.sh
  ```
  3. Se tudo der certo ele irá pedir o **caminho absoluto** do projeto.
  1. Com o projeto Android criado, obtenha o seu caminho absoluto.
  1. Digite o caminho absoluto onde é solicitado, lembre-se de substituir as \ por / na hora de digitar.
  1. Será mostrado a seguintes opções:
  ```
  QUAIS RECURSOS VOCÊ DESEJA UTILIZAR?:   

  1 [ ] IMPRESSORA  
  2 [ ] LEITOR DE CHIP  
  3 [ ] LEITOR DE QRCODE  
  4 [ ] LEITOR  MAGNETICO 
 
  Marque uma opção (Novamente para desmarcar, ENTER para continuar ou finalizar, Ctrl +c para cancelar) : 
  ```
  7. O último passo é adicionar o arquivo .jar como dependência do projeto, acesse [aqui](#adddependencia)
  
  Siga as instruções, selecione os recursos desejados e aperte ENTER para finalizar ou escolher outra opção.
 > Tudo pronto, agora você poderá fazer uso da biblioteca NeptuneLiteApi . **Boa Sorte!**
  {.is-success}
  
## Executando script no Linux
  Podemos executar o mesmo script já baixado anteriormente, ou pode ser adquirido [aqui](https://git.transire.com.br/SDK/library) 
 1. Descompacte a pasta `library-master` e acesse o terminal no diretório da pasta descompactada:
  ```
cd  /library-master
  ```  
  2.  Após estar dentro da pasta, você deve executar o comando a seguir:  
  
```
chmod +x configure.sh
```
  Logo depois:
  ```
./cofigure.sh
```
  3. Adicione o diretório do seu projeto:
  > Caso tenha dificuldades para encontrá-lo, acesse o terminal do android studio e  digite **pwd**, o resultdado é o caminho absoluto do seu projeto, agora é só copiar (*Ctrl+c*) e colar (*Ctrl+ Shift+v*) no terminal externo.
{.is-info}
  4. Selecione os recursos que deseja utilizar.
  Após ter adicionado um caminho válido teremos:
```
QUAIS RECURSOS VOCÊ DESEJA UTILIZAR?: 
  1 [ ] IMPRESSORA
  2 [ ] LEITOR DE CHIP
  3 [ ] LEITOR DE QRCODE
  4 [ ] LEITOR MAGNETICO
Marque uma opção (Novamente para desmarcar, ENTER para continuar ou finalizar, Ctrl +c para cancelar) :
```
  5. O último passo é adicionar o arquivo .jar como dependência do projeto, acesse [aqui](#adddependencia)
  
  Siga as instruções, selecione os recursos desejados e aperte ENTER para finalizar ou escolhar outra opção.
   > Tudo pronto, agora você poderá fazer uso da biblioteca NeptuneLiteApi . **Boa Sorte!**
  {.is-success}
  
  
