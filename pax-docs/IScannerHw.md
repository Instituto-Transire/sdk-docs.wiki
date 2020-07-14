---
title: Interface IScannerHW
description: 
published: true
date: 2020-04-22T19:27:37.429Z
tags: 
editor: undefined
---

# Interface IScannerHw	

`public interface IScannerHw`
>Interface de verificação de Hardware

# Sumário de Métodos

Modificador e Tipo | Método | Descrição |
-----------|----------|-------|
`void`    | `open()`   |Abrir para a verificação de Hardware|
`ScanResult`    | `read(int timeoutMs)`   |Faz a verificação, passando como parâmetro um tempo de espera.|
`void`    | `stop()`   |Parar a Verificação|
`void`    | `close()`   |Fechar a verificação de Hardware|

## open()
`void open() throws ScannerHwDevException`

Abre para a verificação.

**Throws**
> <a href="#enderecoURLDaException">`ScannerHwDevException`</a>
---

## read(int timeoutMs)
`ScanResult read(int timeoutMs) throws ScannerHwDevException`

Faz a verificação, especificando um tempo de espera.

**Parâmetros**
> timeoutMs - Time-out time (MS), *range* - 0 - 120\*1000 (D600 time-out time is 500ms - 9900ms)

**Retorna**
> `ScanfResult` - Objeto 

**Throws**
> <a href="#enderecoURLDaException">`ScannerHwDevException`</a>
---

## stop()
`void stop() throws ScannerHwDevException`

Para a verificação.

**Throws**
> <a href="#enderecoURLDaException">`ScannerHwDevException`</a>
---

## close()
`void close() throws ScannerHwDevException`

Finaliza a verificação.

**Throws**
> <a href="#enderecoURLDaException">`ScannerHwDevException`</a>
---
