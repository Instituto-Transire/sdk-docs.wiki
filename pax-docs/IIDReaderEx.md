---
title: Interface IIDReaderEx
description: 
published: true
date: 2020-04-02T17:38:21.774Z
tags: 
editor: undefined
---

# Interface IIDReaderEX
`public static interface IIDReader.IDReadListener`

>Interface que atua como listener para a identificação da Identidade.

# Sumário de Métodos

Modificador e Tipo | Método | Descrição |
-----------|----------|-------|
`void`    | `start(IIDReaderEx.IDReaderExListener exListener)`   |Inicializar o serviço do módulo de leitura de cartão de identificação.|
`void`    | `stop()`   |Finaliza o serviço do módulo de leitura de cartão de identificação.|


## start(IIDReaderEx.IDReaderExListener exListener)
`void start(IIDReaderEx.IDReaderExListener exListener)`

Inicializar o serviço do módulo de leitura de cartão de identificação.

**Parâmetros**
> exListener - IIDReaderEx.IDReaderExListener


## stop()
`void stop()`

Finaliza o serviço do módulo de leitura de cartão de identificação.

