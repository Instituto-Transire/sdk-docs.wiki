---
title:  ICardReaderHelper
description: Interface de auxilio que possibilita a detecção dos modos de leitura que o cartão permite.
published: true
date: 2020-04-22T19:03:41.513Z
tags: 
editor: undefined
---

# ICardReaderHelper

> public interface ICardReaderHelper
{.is-info}

Interface de auxilio que possibilita a detecção do cartão através do modo de leitura selecionado.


## Métodos
Método responsável por sondar o cartão pelo tipo de leitor selecionado.
- [PollingResult  *polling(EReaderType type, int timeout)*](https://www.google.com)
{.links-list}

Parâmetros:
- type : [EReaderType](https://www.google.com)
- timeout : tempo limite em milisegundos.

Retorno:
- [PollingResult](https://www.google.com)
---
 
Método responsável por sondar o cartão pelo tipo de leitor.
- [PollingResult  *polling(EReaderType type, int timeout, boolean closeReader)*](https://www.google.com)
{.links-list}

Parâmetros:
- type : [EReaderType](https://www.google.com)
- timeout : tempo limite em milisegundos.
- loseReader : se deve fechar automaticamente o leitor de cartão.

Retorno:
- [PollingResult](https://www.google.com)
---

*DEPRECIADO*
Método responsável por definir se é possível uma pausa na sondagem.
- [ void *setIsPause(boolean isPause)*](https://www.google.com)
{.links-list}
---

Método responsável por parar a sondagem.
- [void  *stopPolling()*](https://www.google.com)
{.links-list}


