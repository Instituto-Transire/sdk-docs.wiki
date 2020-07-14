---
title: PukInfo
description: Classe feita para processar os dados do código PUK
published: true
date: 2020-07-07T12:57:34.790Z
tags: 
editor: undefined
---

# PukInfo
`public class PukInfo`


Classe feita para processar o dados lidos e testados do código PUK.

**Atributos**
> `private byte[] pubKey = new byte[0];`
> `private byte[] sigInfo = new byte[0];`

**Detalhe do Construtor**
> `public PukInfo()`

# Sumário de Métodos

Modificador e Tipo | Método | Descrição |
-----------|----------|-------|
`byte[]` 	 | `getPubKey()`    |Obter Chave Publica|
`void` 	   | `setPubKey()`    |Definir Chave Publica|
`byte[]` 	 | `getSigInfo()`   |Obter informações de assinatura|
`void` 	   | `setSigInfo()`   |Definir informações de assinatura|


# Detalhe dos Métodos

## getPubKey

`public byte[] getPubKey()`

Chamado para obter as informações da chave pública.

**Retorna**
>  this.pubKey
---

## setPubKey

`public void setPubKey()`

Chamado para definir chave pública.

**Parâmetros**

>`byte[]` - `pubKey`


## getSigInfo

`public byte[] getSigInfo()`

Chamado para obter as informações da assinatura.

**Retorna**
>  this.sigInfo
---

## setSigInfo

` public void setSigInfo()`

Chamado para definir informações de assinatura.

**Parâmetros**

>`byte[]` - `sigInfo`

