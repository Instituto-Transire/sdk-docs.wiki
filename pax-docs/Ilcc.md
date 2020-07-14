---
title: Interface llcc
description: 
published: true
date: 2020-04-01T20:35:03.480Z
tags: 
editor: undefined
---

> In Progress
{.is-warning}

# IIcc

`public interface IIcc`
> Interface para o desenvolvimento com leitor de cartão IC de contato embutido.

# Sumário de Métodos

Modificador e Tipo | Método | Descrição |
-----------|----------|-------|
`void` 	 | `autoResp(byte slot, boolean isAutoResp)`   |Define se a função isoCommand envia automaticamente uma instrução GET RESPONSE|
`void` 	 | `close(byte slot)`   |Desconecta o cartão especificado no slot|
`boolean` 	 | `	detect(byte slot)`   |Verifica se o cartão está inserido no slot especificado,ocorrendo nos slots No.0-1. A inicialização e a redefinição ocorrerão nos slots 2-5.|
`ICardAT24Cxx` 	 | `	getCardAT24Cxx()`   |Obtém a  interface ICardAT24Cxx|
`ICardAT88SC102` 	 | `getCardAT88SC102()`   |Obtém a  interface ICardAT24Cxx|
`ICardAT88SC153` 	 | `getCardAT88SC153())`   |Obtém a  interface ICardAT88SC153|
`ICardAT88SC1608` 	 | `	getCardAT88SC1608()`   |Obtém a  interface ICardAT88SC1608|
`ICardSle4428` 	 | `	getCardSle4428()`   |Obtém a  interface ICardSle4428|
`ICardSle4442` 	 | `getCardSle4442()`   |Obtém a  interface ICardSle4442|
`byte[]` 	 | `	init(byte slot)`   |Redefine o cartão IC e retorna a resposta|
`byte[]` 	 | `isoCommand(byte slot, byte[] apduSend)`   |Função de operação do cartão IC|
`ApduRespInfo` 	 | `	isoCommandByApdu(byte slot, ApduSendInfo apduSendInfo)`   |Função de operação do cartão IC|
`void` 	 | `	light(boolean onOff)`   |Controle de iluminação do cartão IC|




---

# Detalhe dos Métodos

## autoResp(byte slot,boolean isAutoResp)
`void autoResp(byte slot,boolean isAutoResp)throws IccDevException`

Define se a função isoCommand envia automaticamente uma instrução GET RESPONSE.

**Parâmetros**
> slot - número do canal.
- bit[2:0]: número do canal de 0 a 7.
- bit[4:3]: indica condições de operação 00: 5V 01: 1.8V 10: 3V 11: 5V.
- bit[5]:indica suporte ao protocolo PPS, 0 indica não suportado e 1 indica suporte.
- bit[6]:indica a taxa de uso de redefinição de inicialização 0:9600(default)1:38400
- bit[7]:indica o tipo de especificação suportado 0 EMV1 ISO7816-3
> isAutoResp : boolean
- 0 : envia automáticamente
- 1 : não envia automáticamente


**Throws**
> <a href="#enderecoURLDaException">`IccDevException`</a> 

---

## close(byte slot)
`void close(byte slot) throws IccDevException`

Desativa o cartão IC especificado no slot.

**Parâmetros**
> slot - número do canal do slot.
- bit[2:0]:número do canal de 0 a 7. 
- bit[4:3]: indica condições de operação 00: 5V 01: 1.8V 10: 3V 11: 5V.
- bit[5]:indica suporte ao protocolo PPS, 0 indica não suportado e 1 indica suporte.
- bit[6]:indica a taxa de uso de redefinição de inicialização 0:9600(default)1:38400
- bit[7]:indica o tipo de especificação suportado 0 EMV1 ISO7816-3
> isAutoResp : boolean
- 0 : envia automáticamente
- 1 : não envia automáticamente
**Throws**
> <a href="#enderecoURLDaException">`IccDevException`</a> 
---

## detect(byte slot)
`boolean detect(byte slot) throws IccDevException`

Verifica se o cartão está inserido no slot especificado.A verificação no local será realizada para os slots No.0-1,já a inicialização e redefinição ocorrerá nos slots 2-5.

**Parâmetros**
> slot - número do canal do slot.
- bit[2:0]:número do canal de 0 a 7. 
- bit[4:3]: indica condições de operação 00: 5V 01: 1.8V 10: 3V 11: 5V.
- bit[5]:indica suporte ao protocolo PPS, 0 indica não suportado e 1 indica suporte.
- bit[6]:indica a taxa de uso de redefinição de inicialização 0:9600(default)1:38400
- bit[7]:indica o tipo de especificação suportado 0 EMV1 ISO7816-3
> isAutoResp : boolean
- 0 : envia automáticamente
- 1 : não envia automáticamente

**Retorna**
> `Boolean`
- true : cartão inserido
- false : cartão não inserido.
**Throws**
> <a href="#enderecoURLDaException">`IccDevException`</a> 
---

## getCardAT24Cxx()
`ICardAT24Cxx getCardAT24Cxx()`

Obtem interface ICardAT24Cxx.

**Retorna**
> `ICardAT24Cxx`
---

## getCardAT88SC102()
`ICardAT88SC102 getCardAT88SC102()`

Obtem interface ICardAT88SC102.

**Retorna**
> `ICardAT88SC102`

---

## getCardAT88SC153()
`ICardAT88SC153 getCardAT88SC153()`

Obtem interface ICardAT88SC153.

**Retorna**
> `ICardAT88SC153`

---

## getCardAT88SC1608()
`ICardAT88SC1608 getCardAT88SC1608()`

Obtem interface ICardAT88SC1608.

**Retorna**
> `ICardAT88SC1608`

---

## getCardSle4428()
`ICardSle4428 getCardSle4428()`

Obtem interface ICardSle4428.

**Retorna**
> `ICardSle4428`

---

## getCardSle4442()
`ICardSle4442 getCardSle4442()`

Obtem interface ICardSle4442.

**Retorna**
> `ICardSle4442`

---


## init(byte slot)
`byte[] init(byte slot) throws IccDevException`

Redefine o cartão IC e retorna a resposta.

**Parâmetros**
> slot - número do canal do slot.
- bit[2:0]: o número de canal do cartão.
	- 0: canal de cartão de banco.
  - 2: Scanal de cartão SAM1.
  - 3: canal de cartão SAM2.
  - 4: canal de cartão SAM3.
- bit[4:3]: indica condições de operação 00: 5V 01: 1.8V 10: 3V 11: 5V.
- bit[5]:indica suporte ao protocolo PPS, 0 indica não suportado e 1 indica suporte.
- bit[6]:indica a taxa de uso de redefinição de inicialização 0:9600(default)1:38400
- bit[7]:indica o tipo de especificação suportado 0 EMV1 ISO7816-3

**Retorna**
> `byte[]`: resposta para a reinicialização do cartão com pelo menos 33 bytes(1 para a resposta e 3 para o conteúdo)
- 0x00: sucesso.
- 0x01: erro de paridade.
- 0x02: sem cartão.
- 0x03: outro erro.
- 0x04: erro no número do canal
- 0x05: erro no comprimento dos dados.
- 0x06: erro de protocolo.
- 0x07: sem inicialização.
- 0xFF: falha de comunicação.

**Throws**
> <a href="#enderecoURLDaException">`IccDevException`</a> 

---
## isoCommand(byte slot,byte[] apduSend)
`byte[] isoCommand(byte slot,byte[] apduSend) throws IccDevException`

Função de operação do cartão IC ,suporta o protocolo de interface universal do cartão IC (T = 0 e T = 1).

**Parâmetros**
> slot - número do canal do slot.
- bit[2:0]: o número de canal do cartão.
	- 0: canal de cartão de banco.
  - 2: Scanal de cartão SAM1.
  - 3: canal de cartão SAM2.
  - 4: canal de cartão SAM3.
- bit[4:3]: indica condições de operação 00: 5V 01: 1.8V 10: 3V 11: 5V.
- bit[5]:indica suporte ao protocolo PPS, 0 indica não suportado e 1 indica suporte.
- bit[6]:indica a taxa de uso de redefinição de inicialização 0:9600(default)1:38400
- bit[7]:indica o tipo de especificação suportado 0 EMV1 ISO7816-3

> apduSend - estrutura de dados de comando enviada para o cartão IC.
- byte Command[4] : Command[] :(CLA,INS,P1,P2).
- short Lc : tamanho DataIn.
- byte DataIn[512]: Dado a ser enviado para o cartão IC.
- short Le : tamanho experado do dado retornado.

**Retorna**
> `byte[]`: estrutura de dados recebida do cartão IC(DataOut,SWA,SWB).

**Throws**
> <a href="#enderecoURLDaException">`IccDevException`</a> 
---

## isoCommandByApdu(byte slot,ApduSendInfo apduSendInfo)
`ApduRespInfo isoCommandByApdu(byte slot,ApduSendInfo apduSendInfo) throws IccDevException`

Função de operação do cartão IC ,suporta o protocolo de interface universal do cartão IC (T = 0 e T = 1).

**Parâmetros**
> slot - número do canal do slot.
- bit[2:0]: o número de canal do cartão.
	- 0: canal de cartão de banco.
  - 2: Scanal de cartão SAM1.
  - 3: canal de cartão SAM2.
  - 4: canal de cartão SAM3.
- bit[4:3]: indica condições de operação 00: 5V 01: 1.8V 10: 3V 11: 5V.
- bit[5]:indica suporte ao protocolo PPS, 0 indica não suportado e 1 indica suporte.
- bit[6]:indica a taxa de uso de redefinição de inicialização 0:9600(default)1:38400
- bit[7]:indica o tipo de especificação suportado 0 EMV1 ISO7816-3

> apduSendInfo - estrutura de dados de comando enviada para o cartão IC.
Observação :defina o valor apduSendInfo.le como 256 para tornar LE 0 no comando (ou seja, espere os dados de resposta o máximo possível); definir o valor apduSendInfo.le como 0 significa que não há dados de resposta esperados.

**Retorna**
> `ApduRespInfo`:  estrutura de dados do cartão IC. 

**Throws**
> <a href="#enderecoURLDaException">`IccDevException`</a> 
---

## light(boolean onOff)
`void light(boolean onOff) throws IccDevException`

Controla a luz do cartão IC inserido.

**Parâmetros**
> Boolean: 
- true : a luz está ligada.
- false : a luz está desligada.


**Throws**
> <a href="#enderecoURLDaException">`IccDevException`</a> 