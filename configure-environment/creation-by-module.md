---
title: Criação do Projeto por Módulo
description: Criar um projeto usando o Módulo desenvolvido pelo time do ITBAM.
published: true
date: 2020-07-07T12:57:34.790Z
tags: 
editor: undefined
---

## Criação do Projeto 

 
> Nessa seção você será capaz configurar um projeto usando o **Módulo**, fornecido pela equipe de Desenvolvedores do **ITBAM**. 
{.is-info}

#  Criação do projeto no Android Studio

> `New` :arrow_right: `New Project`  :arrow_right: `Empty Activity` 
 
![novo-projeto.png](/novo-projeto.png =x300){.align-left} :arrow_right: ![nova-activity.png](/nova-activity.png =x300){.align-none}

> Depois de escolher sua Activity, dê nome ao seu projeto e escolha a linguagem de `Kotlin`, pois é a que iremos trabalhar no projeto.

![confugue-project.png](/confugue-project.png)

# Configurando o projeto

> Será necessário adicionar a biblioteca **ModuleAccessLibrary** no projeto como dependêcia
{.is-info} 

>   Nessa etapa o projeto já deve ter sido criado
{.is-warning}


##  Importando Módulo de Acesso 

>  Nesta etapa iremos adicionar o módulo **(ModuleAccessLibrary)** qué uma abstração que permite de forma simples e intuitiva a manipulação das funções referente a lib NeptuneLiteApi.
{.is-info}

>  Para essa etapa, faça o download da biblioteca  [Aqui.](https://git.transire.com.br/SDK/ModuleAccessLibrary/tree/master/app/moduleaccesslibrary)
 {.is-warning}

1. Para importar esse Módulo clique em `File` :arrow_right: `New` :arrow_right: `Import Module` e indique o caminho do diretório onde se encotra o `Módulo` baixado, como mostra a imagem a seguir:


![import-new-module.png](/import-new-module.png =x400){.align-left} :arrow_right: ![diretorio-do-modulo.png](/diretorio-do-modulo.png =x400){.align-none}

2. Agora só clicar em :ok: e `Finish`

##  Adicionando biblioteca ao projeto (módulo)

> Nessa etapa vamos adicionar o módulo como dependência do projeto para que possamos manipular os métodos disponíveis nele.
{.is-info}

1. Siga as etapas a seguir:
 - `App`  :arrow_right: `Open Module Settings`.
 - :heavy_plus_sign: :arrow_right: `Module Dependency` :arrow_right: `(selecione o módulo que você adicionou)` :arrow_right: `OK` :arrow_right: `Apply` :arrow_right: `OK`


![app-openmodule.png](/app-openmodule.png =x480){.align-left}  :arrow_right: ![selecionar-o-modulo.png](/selecionar-o-modulo.png =x480)


## Adição do NDK

> Para habilitarmos o **NDK** (Kit de Desenvolvimento Nativo) será preciso adicionar o seguinte comando:
{.is-info}
```xml
 ndk {
            abiFilters "armeabi", "armeabi-v7a", "x86", "mips"
     }
```
1.Acesse o arquivo `build.gradle(app)`, como mostra a imagem a seguir:

![build.gradle.png](/build.gradle.png =90%x)


- [Para saber a ultilização dos metodos acesse a aba Módulos](http://172.100.10.101:8200/pt-br/modules) 
{.links-list}
























