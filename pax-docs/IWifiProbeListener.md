---
title: IWifiProbeListener
description: Interface ouvinte de eventos de rede Wifi 
published: true
date: 2020-04-22T19:06:15.237Z
tags: 
editor: undefined
---

# Interface IWifiProbe.ProbeListener

> `public static interface IWifiProbe.ProbeListener` 
---
> Interface responsável pela escuta de eventos

# Interface Mãe

- [ public static interface IWifiProbe - Interface Geral de acesso ](http://172.100.10.11:8082/pt-br/pax-docs/IWifiProbe)

{.links-list}




# Sumário de Métodos

|Modificador e Tipo|Método|Descrição
---|---|---|
`void`|`onFailure(int reason)`| Um erro ocorreu
`void`| 	`onFinish()`| Verificação Concluida
`void`| `onProbeItem(java.lang.String probeinfo, java.lang.String rssi)`| Retorna o endereço MAC verificado e a Intensidade de Sinal do WIFI(RSSI)|

# Detalhe de Métodos

### onFailure

`void onFailure(int reason)`

Um erro ocorreu.

**Parâmetros**
> Reason
> 0 - Erro interno
> 1 - P2P(peer-to-peer) não suportada nesse device
> 2 - O framework está ocupado e impossibilitado de atender a requisição
> 3 - Nenhuma solicitação de serviço foi adicionada
---
### onFinish

`void onFinish()`

Verificação finalizada.


---
### onProbeItem

`void onProbeItem(java.lang.String probeinfo,java.lang.String rssi)`

Retorna o Endereço MAC e a intensidade de sinal Wifi

**Parâmetros**
> probeinfo  - Endereço MAC 
> rssi - (Indicação de Intensidade do Sinal Recebido)
---