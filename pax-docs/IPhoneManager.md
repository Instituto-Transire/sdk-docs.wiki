---
title: IPhoneManager
description: 
published: true
date: 2020-04-23T12:58:13.969Z
tags: 
editor: undefined
---

# IPhoneManager

`public interface nomeDaInterface`
> Valida o cartão SIM.
# Sumário de Métodos

Modificador e Tipo | Método | Descrição |
-----------|----------|-------|
`int[]`    | `getSubId(int slotId)` |Obter índice do cartão SIM através do slot do cartão|
`void`    | `listenPhoneState(PhoneStateListener stateListener, int events, int subId)` |Para obter o status do cartão SIM através do PhoneStateListener|
`void`    | `setDefaultDataSubId(int subId)` |Defina qual cartão usar o tráfego de dados|

## getSubId(int slotId)
`int[] getSubId(int slotId)`
Obter o índice do cartão SIM através do slot do cartão.

**Parâmetros**
> slotId - 0 ou 1

**Retorna**
> `int[]` - Índice do cartão SIM

**Throws**
> <a href="#enderecoURLDaException">`PhoneDevException`</a>
---

## listenPhoneState(PhoneStateListener stateListener, int events, int subId)
`void listenPhoneState(PhoneStateListener stateListener, int events, int subId)`

Obtém o status do cartão SIM através do PhoneStateListener, essa deve ser chamada na interface principal da Activity. 

**Parâmetros**
> stateListener - PhoneStateListener 
> events - refere a PhoneStateListener 
> subId - Indice do cartão SIM, através da chamada de `getSubId`

**Retorna**
> `listenPhoneState`

**Throws**
> <a href="#enderecoURLDaException">`PhoneDevException`</a>
---

## setDefaultDataSubId(int subId)
`void setDefaultDataSubId(int subId)`

Define qual cartão usar o tráfego de dados.

**Parâmetros**
> subId - Índice do cartão SIM (0 ou 1), obtido por `getSubId()`

**Throws**
> <a href="#enderecoURLDaException">`PhoneDevException`</a>
---