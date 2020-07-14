---
title: Leitor de Chip
description: Módulo para acessar o leitor de chips.
published: true
date: 2020-07-07T12:57:34.790Z
tags: 
editor: undefined
---

# Leitor de Chip :credit_card:

`class ModuloDeLeituraChip (context: Context)`
Classe que define as funcionalidades referentes a leitura de dados de cartão via chip.

**Parametro(s)**
- **context: Context** --> objeto para acesso a informações globais do aplicativo. Para mais informações clique [aqui](https://developer.android.com/reference/kotlin/android/content/Context)
{.grid-list}

> As leituras podem ser feitas em cartões **VISA** e **MASTERCARD**.
{.is-warning}

# Sumário de Métodos
Tipo de retorno | Método | Descrição |
:------------------|:-------|:----------|
**String?**     | **lerDadosCartao (aidCard: AIDCard = AIDCard.MASTERCARD)**| *Busca e retorna dados do cartão*

# Detalhe dos Métodos

## lerDadosCartao 
`fun lerDadosCartao(aidCard: AIDCard = AIDCard.MASTERCARD): String?`

### Descrição
- Método responsável por realizar leitura de dados do cartão através do chip. Esta retorna uma *String* que contém os seguintes dados : *Application Label*, *Language Preference*,  *status*, *Application Preferred Name* e os Bytes com os dados completos. Para mais informações consulte:  [EVM TAG](https://cert.api2.heartlandportico.com/Gateway/PorticoDevGuide/build/PorticoDeveloperGuide/EMV%20Request%20Tags.html), [EMV card emulator](https://code.google.com/archive/p/javaemvreader/wikis/ExampleOutput.wiki), [EVM](http://planetsmartcards.blogspot.com/2010/12/emv.html)

### Parâmetros
- **aidCard: AIDCard** --> Representa o *Application Identifiers(AID)*, consiste em um identificador de provedor de aplicativos sendo representado com o Enum AIDCard.Caso não utilize esse parâmetro, será usado o identificador da *Mastercard* (**OPCIONAL**)
{.grid-list}

### Retorno
- **String?** -->  retorná *null*, caso não tenha sido detectado o cartão, caso contrário retornará uma string que terá: *Application Label*, *Language Preference*,  *status*, *Application Preferred Name* e os Bytes com os dados completos
{.grid-list}

> Caso selecione a opção `MASTERCARD`  e insira um `VISA`, apenas retorná, `"cartão detectado"`e vice-versa.
{.is-warning}

# Enums
## AIDCard
- **MASTERCARD**
- **VISA**
{.grid-list}




