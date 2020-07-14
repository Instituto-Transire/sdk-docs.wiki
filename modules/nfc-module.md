---
title: Leitor de NFC
description: Definições do leitor de NFC.
published: true
date: 2020-07-07T12:57:34.790Z
tags: 
editor: undefined
---

# Leitor NFC
`class ModuloDeLeitorNFC(context: Context)`

Classe que habilita a leitura do NFC na POS.

**Parametro(s)**
- **context: Context**: objeto para acesso a informações globais do aplicativo. Para mais informações clique [aqui](https://developer.android.com/reference/kotlin/android/content/Context)
{.grid-list}


# Sumário de Métodos
Tipo de retorno | Método | Descrição |
:------------------|:-------|:----------|
**String?**     | **lerDadoViaNfc()**| *Busca e retorna dados do cartão via NFC*


# Detalhe dos Métodos

##  lerDadoViaNfc
` fun lerDadoViaNfc(): String?`

### Descrição
- Método responsável por realizar leitura de dados do cartão através do Leitor de NFC. Esta retorna uma *String* que contém os seguintes dados : *Application Label*, *Language Preference*,  *status*, *Application Preferred Name* e os Bytes com os dados completos. Para mais informações consulte:  [EVM TAG](https://cert.api2.heartlandportico.com/Gateway/PorticoDevGuide/build/PorticoDeveloperGuide/EMV%20Request%20Tags.html), [EMV card emulator](https://code.google.com/archive/p/javaemvreader/wikis/ExampleOutput.wiki), [EVM](http://planetsmartcards.blogspot.com/2010/12/emv.html)


### Retorno
- **String?** :arrow_right:  retorná *null*, caso não tenha sido detectado o cartão, caso contrário retornár uma string que terá: *Application Label*, *Language Preference*,  *status*, *Application Preferred Name* e os Bytes com os dados completos
{.grid-list}

> Caso selecione a opção `MASTERCARD`  e insira um `VISA`, apenas retorná, `"cartão detectado"`e vice-versa.
{.is-warning}


