---
title: IComm
description: 
published: true
date: 2020-04-22T19:00:52.784Z
tags: 
editor: undefined
---


> In Progress
{.is-warning}

# IComm

`public interface IComm`
>Interface de comunicação

# Sumário de Métodos

Modificador e Tipo | Método | Descrição |
-----------|----------|-------|
`void` 	 | `cancelRecv()`   |Cancela recebimento de dados no modo bloqueio|
`void` 	 | `connect()`   |Conecta|
`void` 	 | `disconnect()`   |Desconecta|
`IComm.EConnectStatus` 	 | `getConnectStatus()`   |Obtém o status da conexão|
`int` 	 | `getConnectTimeout()`   |Obtém o tempo limite da conexão|
`int` 	 | `getRecvTimeout()`   |Obtém o tempo limite de recebimento|
`int` 	 | `getSendTimeout()`   |Obtém o tempo limite de envio|
`byte[]` 	 | `recv(int expLen)`   |Recebe dados do comprimento especificado no modo de bloqueio|
`byte[]` 	 | `recvNonBlocking()`   |Recebe o máximo de dados possível no modo sem bloqueio e retorna imediatamente|
`void` 	 | `reset()`   |Redefine o buffer de recepção/transmissão|
`void` 	 | `send(byte[] data)`   |Envia dados|
`void` 	 | `setConnectTimeoutint (timeoutMs)`   |Define tempo limite da conexão|
`void` 	 | `setRecvTimeout(int timeoutMs)`   |Define tempo limite de recebimento|
`void` 	 | `setSendTimeout(int timeoutMs)`   |Define tempo limite de envio|


---

# Detalhe dos Métodos

## cancelRecv()
`cancelRecv()`

Cancela o recebimento de dados no modo bloqueio.

---

## connect()

`connect()`

Conecta.

**Throws**
>  CommException - Exceção de comunicação.

---

## disconnect()

`disconnect()`

Desconecta.

**Throws**
>  CommException - Exceção de comunicação.

---

## getConnectStatus()

`getConnectStatus()()`

Obtém o status da conexão.

**Retorna**
> ICom.EConnectStatus - status da conexão.
>Pode ser do tipo :
> -	CONNECTED
> - CONNECTING
> - DISCONNECTED

---

## getConnectTimeout()

`getConnectTimeout()`

Obtém o tempo limite da conexão.


**Retorna**
>  Int : Tempo limite da conexão em milisegundos.

---

## getRecvTimeout()

`getRecvTimeout()`

Obtém o tempo limite de recebimento.

**Retorna**
>  Int : Tempo limite de recebimento em milisegundos.

---

## getSendTimeout()

`getSendTimeout()`

Obtém o tempo limite de envio.

**Retorna**
>  Int : Tempo limite de envio em milisegundos.

---

## recv(int expLen)

`byte[] recv(int expLen) throws CommException`

Obtém dados de comprimento especificado no modo de bloqueio.

**Parâmetros**
>  Int : expLen.

Pode assumir os seguintes valores:
-	 -1: detecta o comprimento dos dados da área do buffer serial.Retornando uma matriz de 4 bytes convertida de int.
-  0: independentemente de haver dados no buffer serial, a interface retorna o resultado imediatamente.
- '>'0: retorna imediatamente se dados no cache forem detectados dentro do tempo limite, caso não tenha, continua verificando retornando após tempo limite. 
- <0: espera indefinidamente até que os dados sejam detectados em buffer por uma porta serial.


**Retorna**
>  byte : com os dados recebidos ou zerados caso não seja detectado nada.

**Throws**
>  CommException - Exceção de comunicação.

---

## recvNonBlocking()

`byte[] recvNonBlocking() throws CommException`


Obtém o máximo de dados possível no modo sem bloqueio e retorna imediatamente.

**Retorna**
>  byte : com os dados recebidos ou zerado caso não seja detectado nada.

**Throws**
>  CommException - Exceção de comunicação.

---

## reset()

`reset()`

Redefine o buffer de recepção / transmissão.

---

## send(byte[] data)

`send(byte[] data) throws CommException`

Envia dados.

**Parâmetros**
>  data - dados a serem enviados.

**Throws**
>  CommException - Exceção de comunicação.

---

## setConnectTimeout(int timeoutMs)

`setConnectTimeout(int timeoutMs)`

Define tempo limite da conexão.

**Parâmetros**
> timeoutMs - timeout da conexão em milisegundos.

---

## setRecvTimeout(int timeoutMs)

`setRecvTimeout(int timeoutMs)`

Define tempo limite de recebimento.

**Parâmetros**
> timeoutMs - timeout da conexão em milisegundos.

---

## setSendTimeout(int timeoutMs)

`setSendTimeout(int timeoutMs)`

Define tempo limite de envio.

**Parâmetros**
> timeoutMs - timeout da conexão em milisegundos.





