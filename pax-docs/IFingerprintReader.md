---
title: Interface IFingerprintReader
description: Interface de acesso ao leitor de biometria
published: true
date: 2020-04-22T19:07:34.126Z
tags: 
editor: undefined
---

> In Progress
{.is-warning}
# Interface IFingerprintReader


`public interface IFingerprintReader`
> Uma interface para acesso as funcionalidades do Leitor de Digital do Dispositivo.



# Interfaces Filhas

- [static interface	IFingerprintReader.FingerprintListener - Interface Listener de Eventos](http://172.100.10.11:8082/pt-br/pax-docs/IFingerprintListener)
{.links-list}

# Sumário de Métodos

Modificador e Tipo | Método | Descrição |
-----------|----------|-------|
`void` 						 					 | `open()`   |Abre o módulo de detecção de biometria|
`void`			 								 | `close()`   | Fecha o módulo de detecção de biometria |
`void`			  				 			 | `start(IFingerprintReader.FingerprintListener listener)`|Começa a obter os dados de impressões digitais |`void` 						 					 | `open()`   |Abre o módulo de detecção de biometria|
`void`			  				 			 | `stop()`| Para de receber os dados de biometria|
`void`							  			 | `setTimeout(int timeout)`|Define o tempo limite para obter a impressão digital|



# Detalhe dos Métodos

## open

`open() throws FingerprintDevException`

Abre o módulo de detecção de dados de biometria.

**Throws**
>  `FingerprintDevException`

---

## start

`start(IFingerprintReader.FingerprintListener listener) throws FingerprintDevException`
Começa a obter os dados de impressões digitais.

**Parâmetros**
>  listener - `IFingerprintReader.FingerprintListener`


**Throws**
>  `FingerprintDevException`

---
 
## stop

`stop() throws FingerprintDevException`

Para de receber os dados de biometria.

**Throws**
>  `FingerprintDevException`


---
## close

`close() throws FingerprintDevException`

Fecha o módulo de aquisição de dados de biometria.

**Throws**
>  `FingerprintDevException`
---

## setTimeout

`setTimeout(int timeout) throws FingerprintDevException`

Define o tempo-limite para obter impressões digitais. Se `IFingerprintReader.FingerprintListener` estiver definido, o método `onError(int)` da `Listener` será chamado após o tempo limite.

**Parâmetros**
>  listener - `IFingerprintReader.FingerprintListener`

**Throws**
>  `FingerprintDevException`
