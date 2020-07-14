---
title: TrackData
description: Classe responsável por gravar as informações do cartão magnético. 
published: true
date: 2020-07-07T12:57:34.790Z
tags: 
editor: undefined
---

> In Progress
{.is-warning}
# Class TrackData

`public class TrackData`

Uma classe que permite o armazenamento dos datos coletados das 3 Tracks  do cartão magnético.

**Atributos** 

> `private String track1 = ""` 
> `private String track2 = ""` 
> `private String track3 = ""` 
> `private int resultCode = 0` 

**Detalhe do Construtor**

> `public TrackData()` 
# Sumário de Métodos

Modificador e Tipo | Método | Descrição |
-----------|----------|-------|
`String`			  | `getTrack1()`   		| Pega a track 1|
`void`			 		| `setTrack1()`   		| Grava o código na track 1|
`String`			  | `getTrack2()`  		  | Pega a track 2
`void`			  	| `setTrack2()`  		  | Grava o código na track 2
`String`			  | `getTrack3()`  		  | Pega a track 3
`void`			  	| `setTrack3()` 		  | Grava o código na track 3
`int`			      | `getResultCode()`   | Pega o código de retorno das Tracks
`void`			  	| `setResultCode()`   | Insere o código de retorno das Tracks

# Detalhe dos Métodos

### getTrack1

`public String getTrack1()`

Essa função pega o conteúdo da Track 1 do cartão magnético.

**Retorna**
> `return this.Track1`


### setTrack1

`public void setTrack1(String track1)`

Essa função grava o código capturado no cartão e joga na Track 1.
`this.track1 = track1`

**Parâmetros**
> `String track1`

### getTrack2

`public String getTrack2()`

Essa função pega o conteúdo da Track 2 do cartão magnético.

**Retorna**
> `return this.Track2`

### setTrack2

`public void setTrack2(String track2)`

Essa função grava o código capturado no cartão e joga na Track 2.
`this.track2 = track2`

**Parâmetros**
> `String track2`

### getTrack3

`public String getTrack3()`

Essa função pega o conteúdo da Track 3 do cartão magnético.

**Retorna**
> `return this.Track3`

### setTrack3

`public void setTrack3(String track3)`

Essa função grava o código capturado no cartão e joga na Track 3.
`this.track3 = track3`

**Parâmetros**
> `String track3`

### getResultCode

`public int getResultCode()`

Pega o código do resultado de retorno das Tracks.

**Retorno**

>0 = 1: Track 1 Lido corretamente
 1 = 1: Track 2 Lido corretamente
 2 = 1: Track 3 Lido corretamente
 4 = 1: Verifique o erro na faixa 1
 5 = 1: Verifique o erro na faixa 2
 6 = 1: Verifique o erro na faixa 3
 
 ### setResultCode
 
 `public void setResultCode (int resultCode)`
 
 Insere o código de retorno das faixas.
 `this.resultCode = resultCode`
 
 **Parâmetros**
 
 > `int resultCode`



