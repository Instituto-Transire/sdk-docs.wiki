---
title: Interface ISignPad
description: 
published: true
date: 2020-04-02T21:54:13.694Z
tags: 
editor: undefined
---

# Interface ISignPad

`public interface ISignPad`
>Descrição Básica da Interface

# Sumário de Métodos

Modificador e Tipo | Método | Descrição |
-----------|----------|-------|
`int`    | `cancel()`   |Cancela o processo de recebimento.|
`int`    | `displayWord(int x, int y, byte dataID, byte flag, byte confirm, int displayTime)`   |Mostra o conteúdo de texto do signpad.|
`void`    | `	setPort(EUartPort port)`   |Define a porta para a assinatura externa.|
`int`    | `	showIdleScreen()`   |Volta a interface de espera|
`SignPadResp`    | `signStart(java.lang.String serial)`   |Solicita a assinatura.|

## cancel()
`int cancel()`

Cancela o processo de recebimento.

**Retorna**
> `Int` :
- 1 : sucesso.
- 0 : a conexão IComm está vazia.

---
## displayWord(int x,int y,byte dataID,byte flag,byte confirm,int displayTime)
`int displayWord(int x,int y,byte dataID,byte flag,byte confirm,int displayTime)`
                
Mostra o conteúdo de texto do signpad.

**Parâmetros**
> x - coordenada x.
> y - coordernada y.
> dataID - conteúdo do texto dataID.
> flag 
-	0 : nao deslize a tela
- 1 : deslize a tela.
> confirm
- 0 : nenhuma confirmação é necessária
- 1 : confirmação necessária.
> displayTime  : tempo de exibição em múltiplos de 100 milisegundos.

**Retorna**
> `Int`:
- 1 : sucesso.
- 2 : falha.


---

## setPort(EUartPort port
`void setPort(EUartPort port)`

Define a porta para a assinatura externa.

**Parâmetros**
> port - EUartPort

---

## showIdleScreen())
`int showIdleScreen()`

Volta a interface de espera.

**Retorna**
> `Int`:
- 1 : sucesso.
- 0 : falha.
---

## signStart(java.lang.String serial)
`SignPadResp signStart(java.lang.String serial)`

Solicita a assinatura.

**Parâmetros**
> serial - assinatura serial de 16 bits/8 bits.

**Retorna**
> `SignPadResp` -SignPadResp



