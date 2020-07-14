---
title: Interface IScanner.IScanListener
description: 
published: true
date: 2020-04-22T19:26:43.819Z
tags: 
editor: undefined
---

> In Progress
{.is-warning}

# Interface IScanner.IScanListener

`public static interface IScanner.IScanListener`
> Interface listener de eventos do Leitor de QRCode.

# Interface Mãe

- [`public interface IScanner`](http://172.100.10.11:8082/pt-br/pax-docs/IScanner)

{.links-list}

# Sumário de Métodos

Modificador e Tipo | Método | Descrição |
-----------|----------|-------|
`void` 	 | `onCancel()`   |Chamado quando Cancelado|
`void` 	 | `onFinish()`   |Chamado quando finalizado o Scanner|
`void` 	 | `onRead(java.lang.String content)`   |Chamado quando a leitura foi realizada com sucesso|

---

# Detalhe dos Métodos

## onRead()

`void onRead(java.lang.String content)`

Chamado quando o Scanner foi realizado com sucesso.

**Parâmetros**
>  `java.lang.String content` - Conteúdo

---

## onFinish()

`void onFinish()`

Chamado quando finalizado o Scanner.

---

## onCancel()

`void onCancel()`

Chamado quando Cancelado.

---