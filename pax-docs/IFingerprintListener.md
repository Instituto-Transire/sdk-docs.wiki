---
title: Interface IFingerprintReader.FingerprintListener 
description: Listener de acesso ao Leitor de Biometri
published: true
date: 2020-04-22T19:08:37.547Z
tags: 
editor: undefined
---

# Interface IFingerprintReader.printListener


`public interface IFingerprintReader.printListener`
> Listener de eventos do Leitor de Digital

# Interface Mãe

- [static interface	IFingerprintReader - Interface Geral de acesso](http://172.100.10.11:8082/pt-br/pax-docs/IFingerprintReader)
{.links-list}

# Sumário de Métodos

Modificador e Tipo | Método | Descrição |
-----------|----------|-------|
`void`			 								 | `onError(int errCode)`   | Em caso de falha na aquisição da biometria, o caller é notificador via `errCode` o motivo da falha correspondente. |
`void` 						 					 | `onSucess(FingerprintResult resul)`   |Após Sucesso na aquisição da biometria, o resultado é obtido via `FingerprintResult`|


# Detalhe dos Métodos

### onError

`void onError(int errCode)`

Em caso de falha na aquisição da biometria, o caller é notificador via `errCode` o motivo da falha correspondente. 

**Parâmetros**
> errCode - 
> -1 `FINGER_RETVAL_NOT_OPEN` - O Módulo não está ligado
> -2 `FINGER_RETVAL_DEVICE_BUSY` - Dispositivo Ocupado
> -3 `FINGER_RETVAL_CAPTURE_ERR` - Falha na aquisição
---

### onSucess

`void onSuccess(FingerprintResult result)`

Após sucesso na aquisição da biometria, o resultado é obtido via `FingerprintResult`

**Parâmetros**
> result - `FingerprintResult`

---