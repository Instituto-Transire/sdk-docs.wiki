---
title: Criação do Projeto por arquivo AAR
description: Criação de ambiente utilizando arquivo AAR.
published: true
date: 2020-07-07T12:57:34.790Z
tags: 
editor: undefined
---

## Criação do Projeto 
> Nessa seção você será capaz de configurar um projeto usando nosso arquivo AAR, fonecido pela equipe de desenvolvedores do ITBAM.
{.is-info}

# Criação do Projeto no Android Studio

> `New` :arrow_right: `New Project`  :arrow_right: `Empty Activity` 
 
![novo-projeto.png](/novo-projeto.png =x300){.align-left} :arrow_right: ![nova-activity.png](/nova-activity.png =x300){.align-none}

> Depois de escolher sua Activity, dê nome ao seu projeto e escolha a linguagem de `Kotlin`, pois é a que iremos trabalhar no projeto.

![confugue-project.png](/confugue-project.png)

# Configurando o projeto
>  Para essa etapa, faça o download da biblioteca  [Aqui.] (){.is-info}

Agora iremos adicionar o arquivo que permite o acesso aos metodos de funções do Device.
{.links-list}

>   Nessa etapa o projeto já deve ter sido criado
{.is-warning}

##  Importando o arquivo AAR 

> Mude a visualização dos arquivor do modelo `Android` :arrow_right: `Project` 
{.is-warning}

> Agora só precisa copiar o arquivo baixado pra pasta **libs**. `app` :arrow_right: `libs`
{.is-info}


![visualizaçao_de_projeto_-_android2.png](/visualizaçao_de_projeto_-_android2.png =x400){.align-left} :arrow_right:  ![visualizaçao_de_projeto_-_project.png](/visualizaçao_de_projeto_-_project.png =x400){.align-none} :arrow_right: ![pasta-libs-aar.png](/pasta-libs-aar.png =x400){.align-none}

## Selecione seu Arquivo
> **File** :arrow_right: **Project Structure...**  ou o Atalho `Shift + Ctrl + Alt + S`
{.is-info}

![adicionar-dependencia.png](/adicionar-dependencia.png =x400){.align-left} :arrow_right: ![selecionar-modulo.png](/selecionar-modulo.png =x400){.align-none}


> Só selecionar e dar um :ok:  :arrow_right: :ok:
{.is-success}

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















