---
title: IScanCodec
description: 
published: true
date: 2020-04-22T19:29:13.147Z
tags: 
editor: undefined
---

# Interface IScanCodec

`public interface IScanCodec`

> Interface de controle dos Drivers do Leitor de QRCode.

# Sumário de Métodos

Modificador e Tipo | Método | Descrição |
-----------|----------|-------|
`DecodeResult`    | `decode(byte[] data)`   |Obter os dados a partir da leitura de dados do Leitor|
`DecodeResultRaw`    | `decodeRaw(byte[] data)`   |Obter os dados a partir da leitura de dados do Leitor|
`DecodeResultRaw`    | `decodeRaw(byte[] data,long timeout)`   |Obter os dados a partir da leitura de dados do Leitor|
`void`    | `disableFormat(int format)`   |Desabilitar Modo de Formatação|
`void`    | `enableFormat(int format)`   |Habilitar Modo de Formatação|
`void`    | `init(Context context, int width, int height)`   |Inicialização (atualmente suporta apenas **1280** **720**, **640** **480**)|
`void`    | `release()`   |Liberar recursos|

## disableFormat(int format)
`void disableFormat(int format)`

Desabilitar Modo de Formatação.

**Parâmetros**

`format`

|CÓDIGO|CODEC|CÓDIGO|CODEC|CÓDIGO|CODEC|
|---|---|---|---|---|---|
|1|`CODEC_UPC`|9|`CODEC_PDF417`|17|`CODEC_TRIOPTIC`|
|2|`CODEC_C39`|10|`CODEC_MICROPDF`|18|`CODEC_STRAIGHT25`|
|3|`CODEC_C128`|11|`CODEC_MAXICODE`|19|`CODEC_TELEPEN`|
|4|`CODEC_I25`|12|`CODEC_QRCODE`|20|`CODEC_C11`|
|5|`CODEC_C93`|13|`CODEC_DATAMATRIX`|21|`CODEC_NEC25`|
|6|`CODEC_GS1_DATABAR`|14|`CODEC_AZTEC`|22|`CODEC_CODABAR`|
|7|`CODEC_MSI`|15|`CODEC_HAXIN`|23|`CODEC_HK25`|
|8|`CODEC_CODEBLOCK_F`|16|`CODEC_MATRIX`|24|`CODEC_POSTAL`|

## enableFormat(int format)
`void enableFormat(int format)`

Habilitar Modo de Formatação.

**Parâmetros**

`format`

|CÓDIGO|CODEC|CÓDIGO|CODEC|CÓDIGO|CODEC|
|---|---|---|---|---|---|
|1|`CODEC_UPC`|9|`CODEC_PDF417`|17|`CODEC_TRIOPTIC`|
|2|`CODEC_C39`|10|`CODEC_MICROPDF`|18|`CODEC_STRAIGHT25`|
|3|`CODEC_C128`|11|`CODEC_MAXICODE`|19|`CODEC_TELEPEN`|
|4|`CODEC_I25`|12|`CODEC_QRCODE`|20|`CODEC_C11`|
|5|`CODEC_C93`|13|`CODEC_DATAMATRIX`|21|`CODEC_NEC25`|
|6|`CODEC_GS1_DATABAR`|14|`CODEC_AZTEC`|22|`CODEC_CODABAR`|
|7|`CODEC_MSI`|15|`CODEC_HAXIN`|23|`CODEC_HK25`|
|8|`CODEC_CODEBLOCK_F`|16|`CODEC_MATRIX`|24|`CODEC_POSTAL`|

## decode(byte[] data)
`DecodeResult decode(byte[] data)`

Obter os dados a partir da leitura de dados do Leitor.

**Parâmetros**
> data - Dados brutos para serem decodificados

**Retorna**
> `DecodeResult`  - Dados decodificados `DecodeResult`,
> `return null` significa sem suporte.
---

## decodeRaw(byte[] data)
`DecodeResultRaw decodeRaw(byte[] data)`

Obter os dados a partir da leitura de dados do Leitor.

**Parâmetros**
> data - Dados brutos para serem decodificados

**Retorna**
> `DecodeResultRaw`  - Dados decodificados `DecodeResultRaw`,
> `return null` significa sem suporte.

---

## decodeRaw(byte[] data, long timeout)
`DecodeResultRaw decodeRaw(byte[] data, long timeout)`

Obter os dados a partir da leitura de dados do Leitor.

**Parâmetros**
> data - Dados não brutos para serem decodificados
> timeout - Intervalo

**Retorna**
> `DecodeResultRaw`  - Dados decodificados `DecodeResultRaw`,
> `return null` significa sem suporte.
---

## init(Context context, int width, int height)
`void init(Context context, int width, int height)`

Inicialiação (atualmente suporta apenas (1280, 720, 640, 480)).

**Parâmetros**
> context - Contexto
> Width - Largura
> Height - Altura
---

## release()
`release()`

Liberar recursos.

---