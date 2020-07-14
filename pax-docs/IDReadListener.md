---
title: Interface IIDReader.IIDReadListener
description: 
published: true
date: 2020-04-02T17:34:12.312Z
tags: 
editor: undefined
---

# Interface IIDReader.IDReadListener
`public static interface IIDReader.IDReadListener`

>Interface que atua como listener para a identificação da Identidade.

# Sumário de Métodos

Modificador e Tipo | Método | Descrição |
-----------|----------|-------|
`void`    | `onComplete()`   |Método chamado após a leitura ser completada.|
`void`    | `onRead(IDReadResult result)`   |Retorno de chamada quando o conteúdo é lido com sucesso|


## onComplete()
`modificador tipo nomeDoMetodo()`

Método chamado após a leitura ser completada.


## onRead(IDReadResult result)
`void onRead(IDReadResult result)`

Retorno de chamada quando o conteúdo é lido com sucesso

**Parâmetros**
> result - IDReadResult
