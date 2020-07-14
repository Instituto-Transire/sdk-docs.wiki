---
title: IPuk
description: Ler as informações do código PUK no dispositivo 
published: true
date: 2020-07-07T12:57:34.790Z
tags: 
editor: undefined
---

# IPuk
`public interface IPuk`
>Interface usada para para leitura de e validação do código PUK do aparelho.

# Sumário de Métodos

Modificador e Tipo | Método | Descrição |
-----------|----------|-------|
`PukInfo`			  | `readPuk()`   | Lê Puk  |
`void`			 	  | `writePuk()`  | Insere PUK|

# Detalhe dos Métodos

### readPuk

[`PukInfo`](http://172.100.10.11:8082/pt-br/pax-docs/PukInfo) ` readPuk(byte pukId)`

Inicia a leitura e validação do código PUK, chamando a classe [`PukInfo`](http://172.100.10.11:8082/pt-br/pax-docs/PukInfo).

**Parâmetros**
pukId - Só suporta dois valores:
ID_US_PUK: 1
ID_UA_PUK: 2

> `byte`- `pukId`



**Throws**
>`PukDevException`

## writePuk

`void writePuk(byte pukId, byte[] data)`

Inicia a leitura e validação do código PUK, chamando a classe PukInfo.

**Parâmetros**
`pukId` - Só suporta dois valores:
ID_US_PUK: 1
ID_UA_PUK: 2

> `byte`- `pukId`
> `byte[]`- `data` 

**Throws**
>`PukDevException`

