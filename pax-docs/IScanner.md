---
title: Interface IScanner
description: 
published: true
date: 2020-04-22T19:25:40.567Z
tags: 
editor: undefined
---

> In Progress
{.is-warning}
# Interface IScanner

`public interface IScanner`

>Interface de acesso as funcionalidades do Leitor de QRCode.

# Interface filha

- [`static interface IScanner.IScanListener`](http://172.100.10.11:8082/pt-br/pax-docs/IScanListener)

{.links-list}

# Sumário de Métodos

Modificador e Tipo | Método | Descrição |
-----------|----------|-------|
`boolean` 	 | `open()`   |Abre o Scanner|
`void` 	 | `close()`   |Fecha o Scanner|
`void`	 | `start(IScanner.IScanListener listener)`|Inicia o Scanner |
`void`	 | `setTimeOut(int timeOut)`|Define o tempo de espera |
`boolean`| `setContinuosTimes(int times)`   |Define o número máximo de scanners<br>0 representa um scanner contínuo|
`void` 	 | `setContinuosInterval(int interval)`   |Define o intervalo de tempo do scanner (em *ms*)|
`void`	 | `setPort(EUartPort)`   |Define a porta de conexão de um scanner externo |

---

# Detalhe dos Métodos

### open

`boolean open()`

Abre o Scanner.

**Retorna**
>  `true` - Sucesso ao abrir o Scanner
>  `false` - Falha ao abrir o Scanner

---

## start

`void start(IScanner.IScanListener listener)`

Inicia o Scanner.

**Parâmetros**
>  listener - <a href="IScanListener">`IScanner.IScanListener`</a>

---

## close

`void close()`

Fecha o Scanner.

---

## setTimeOut

`void setTimeOut(int timeOut)`

Define o tempo de espera.

**Parâmetros**
> timeOut - Tempo de espera

---

## setContinuousTimes

`boolean setContinuousTimes(int times)`

Define o número máximo de scanners.

**Parâmetros**
> times - Número máximo de scanners, 0 representa um scanner contínuo

**Retorna**
> `true`: Definido com sucesso
> `false`: Falha na Definição

---

## setContinuousInterval

`void setContinuousInterval(int interval)`

Define o intervalo de tempo do scanner (em *ms*).

**Parâmetros**
> interval - Intervalo de tempo do scanner (em *ms*)

---

## setPort

`void setPort(EUartPort port)`

Define a porta de conexão de um scanner externo.

**Parâmetros**
> port - `EUartPort` <a href="https://www.google.com/search?client=firefox-b-d&ei=3bmEXsDlLtzX5OUP34OS2Ak&q=uart&oq=uart&gs_lcp=CgZwc3ktYWIQDDIECAAQRzIECAAQRzIECAAQRzIECAAQRzIECAAQRzIECAAQRzIECAAQRzIECAAQR1AAWABguC1oAHACeACAAQCIAQCSAQCYAQCqAQdnd3Mtd2l6&sclient=psy-ab&ved=0ahUKEwiAyODoy8foAhXcK7kGHd-BBJsQ4dUDCAo" target="_blank">Protocolo UART</a>


---
