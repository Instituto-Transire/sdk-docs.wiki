---
title: Device Info
description: Uma interface para acesso as informações de Hardware do dispositivo.
published: true
date: 2020-04-30T14:49:06.280Z
tags: 
editor: undefined
---

# Interface DeviceInfo
`public interface IDeviceInfo`
> Uma interface para acesso as informações de Hardware do dispositivo.

---

# Classes Filhas
- [static class IDeviceInfo.ESupported (Not implemented)](http://172.100.10.11:8082/pt-br/pax-docs/IDAL)
{.links-list}

# Sumário de Campos

> In Progress
{.is-warning}

Tipo    | Campo | Descrição  | 
--------|----------|------------|
`static int`|   `MODULE_BT`       							| Módulo Bluetooth 						 			|
`static int`|   `MODULE_CASH_BOX` 							|	Módulo não descrito 							|
`static int`|   `MODULE_CUSTOMER_DISPLAY` 			| Módulo Display 				 						|
`static int`|   `MODULE_ETHERNET` 							| Módulo Ethernet   								|
`static int`|   `MODULE_FINGERPRINT_READER` 		| Módulo Leitor Digital  						|
`static int`|   `MODULE_G_SENSOR 	`							| Módulo Sensor de Gravidade				|
`static int`|   `MODULE_HDMI` 									| Módulo HDMI  											|
`static int`|   `MODULE_ICC `										| Modulo Leitor de Cartão 					|
`static int`|   `MODULE_ID_CARD_READER` 				| Módulo Leitor de ID do Cartão 		|
`static int`|   `MODULE_KEYBOARD `							| Módulo de Teclado Físico  				|
`static int`|  ` MODULE_MAG 		`								| Módulo de Cartão Tarja Magnética  |
`static int`| `  MODULE_MODEM		`				 				| Módulo Modem 											|
`static int`|   `MODULE_PED	`					 					| Descrição			 										|	
`static int`|   `MODULE_PICC		`	 							| Módulo de nfc 					|
`static int`|   `MODULE_PRINTER`								| Módulo de Impressora  						|
`static int`|   `MODULE_SCANNER_HW`			 				| Modulo Scanner Hardware 					|
`static int`|   `MODULE_SM`				 							| Modulo de Estado						 			|

--- 
      
# Sumário de Métodos
---

Modificador e Tipo    | Métodos | Descrição  | 
--------|----------|------------|
`java.util.List <BatterySipper>`																	|`getBatteryUsages()`      																| *Retorna os dados de consumo da Bateria* 	|
`long`																														|`getFailCount(int module)` 															| Obtem o número total de falhas do dispositivo. Para Cartões Tarja Magnética (o numero deslizes). Para Cartões com Chip o número de falhas do APDU(Protocolo)						|
`java.util.Map <java.lang.Integer,IDeviceInfo.ESupported>`					|`getModuleSupported()`  																	| *Verifica os módulos suportados pelo Device* |
`IDeviceInfo.ESupported`																					|`getModuleSupported(int module)`													|*Verifica se o módulo é suportado pelo dispositivo*  	|
`int`																															|`getPrinterStatus()`																			| *Obtém o status de impressão*  	|
`java.util.Map<java.lang.String,java.lang.Long>`									|`getTrafficOfEachApp(int netType, long start, long end)`	| *Obtém o uso de tráfego de todos os aplicativos no tipo de rede especificado.*  	|
`long`																														|`getTrafficTotal(int netType, long start, long end)`			| *Obtém o trafego total do tipo de refe especificado do sistema*  	|
`long`																														|`getUsageCount(int module)`															| *Obtém o número total de utilização do dispositivo, o número de deslizes para cartões Tarja-Magnética, e o número de trocas APDU bem sucedidas*  	|

# Detalhe dos Métodos

## getBatteryUsages()

`java.util.List<BatterySipper> getBatteryUsages()`

Obtém os dados de consumo da bateria.

**Retorna**

> Dados de consumo da Bateria

---

## getFailCount()

`long getFailCount(int module)`

Obtém a contagem de falhas do dispositivo utilizado, coletando as falhas de deslize do Cartão Magnético, e as falhas de requisição do APDU(Protocolo) do Cartão Chip.

**Parâmetros**

`module - device type: `

`1.MagCard MODULE_MAG `

`2.ICC MODULE_ICC `

`3.PICC MODULE_PICC`

**Retorna**

> Se maior que 0, contagem de uso
> Se -1, Dispositivo não suportado
> Se -2, Módulo não suportado

**Throws**

> `UsageDevException`

---

## getModuleSupported()

`java.util.Map<java.lang.Integer,IDeviceInfo.ESupported> getModuleSupported()`

Obtém os módulos suportados ou não pelo dispositivo.

---

## getModuleSupported()

`IDeviceInfo.ESupported getModuleSupported(int module) `

**Retorna**

> Se é suportado, ou não
> Caso não suportado, *retorna INVALID*

---

## getPrinterStatus()

`int getPrinterStatus()`

Obtém o status de impressão.

**Retorna**

> 0 - Sucesso
> 1 - Impressora ocupada
> 2 - Sem papel
> 3 - Formato de dados de impressão incorreto
> 4 - Mal funcionamento da impressora
> 8 - Impressora sobreaquecida
> 9 - Tensão da impressora muito baixa
> -16 - Impressão não finalizada
> -4 - Bibliotecas de fontes não instalada
> -2 - Pacote de Dados é muito grande

---

## getTrafficOfEachApp()

`java.util.Map<java.lang.String,java.lang.Long> getTrafficOfEachApp(int netType,long start,long end)`

Obtém o uso de tráfego de aplicativos no tipo de rede selecionada.

**Parâmetros**

> netType - 1 - wifi / 2 - Mobile Network

> start - start time (ms)

> end - end time (ms)

**Retorna**

> `map(key: application name value: traffic)`

---

## getTrafficTotal()

`long getTrafficTotal(int netType,long start,long end)`

Obtém o uso total de tráfego do sistema no tipo de rede especificado.

**Parâmetros**

> netType - 1 - wifi / 2 - Mobile Network
> start - start time (ms)
> end - end time (ms)

**Retorna**

> `traffic`

---

## getUsageCount()

`long getUsageCount(int module)`

Obtém o numero total de usos do dispositivo utilizado, coletando a quantidade de passes com sucesso no cartão magnético e a quantidade de requisições APDU com sucesso para Cartões com Chip.

**Parâmetros**

> `module - device type:`    
> -  `1.MagCardMODULE_MAG `
> -  `2.ICC MODULE_ICC `
> -  `3.PICCMODULE_PICC `

**Retorna**
> \>0 usage count -Contagem normal
> -1 device not support - Dispositivo não suportado
> -2 not support module - Sem suporte ao módulo

**Throws**

> <a href="#enderecoURLDaException">`UsageDevException`</a> 


