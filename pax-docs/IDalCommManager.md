---
title: IDalCommManager
description: 
published: true
date: 2020-04-22T18:53:46.114Z
tags: 
editor: undefined
---

# IDalCommManager
> public interface IDalCommManager
{.is-info}

Uma interface que possibilita o acesso aos meios de comunicação da maquineta.


## Métodos

- [Boolean  *addApns(byte[ ] data)*](https://www.google.com)
{.links-list}

Parâmetros:
- data : dados de um arquivo .APN no seguinte formato.
``` xml
< ?xml version="1.0" encoding="utf-8"? >
< apns version="8" >
< apn carrier="China Mobile"
apn="cmnet"
proxy=""
port="80"
user=""
password=""
server=""
mmsc=""
mmsproxy=""
mmsport=""
mcc="460"
mnc="00"
authtype="3"
type="default"
protocol="IPV4V6"
roaming_protocol="IPV4V6"
/>

< apn carrier="China MobileTTT"
apn="cmnet"
proxy=""
port="80"
user=""
password=""
server=""
mmsc=""
mmsproxy=""
mmsport=""
mcc="460"
mnc="01"
authtype="3"
type="default"
protocol="IPV4V6"
roaming_protocol="IPV4V6" />
</apns>

```

Retorno:
- Boolean : True or False

---
 
 - [boolean *removeApn(java.lang.String apnId)*](https://www.google.com)
{.links-list}

Parâmetros:
- apnId : o id da Apn a ser excluído, que pode ser obtido através do getCurrentApn ou getApnList 


Retorno:
- Boolean:
	- True(Sucesso)
	- False(Falha)
  
---
 
 - [IChannel  *getChannel(EChannelType type*](https://www.google.com)
{.links-list}

Parâmetros:
- type : [EChannelType](https://www.google.com) 
Recebe como parâmetro o tipo de comunicação, que pode ser :
- BT
- LAN
- MOBILE
- MODEM(DEPRECATED)
- WIFI

Retorno:
- IChannel

---

 - [int  *enableChannelExclusive(EChannelType type,int timeout)*](https://www.google.com)
{.links-list}

Habilita um canal de comunicação específico e desabilita os outros.

Parâmetros:
- type : [EChannelType](https://www.google.com) 
- timeout - tempo limite em segundos(se definir tempo <=0 não haverá espera)


Recebe como parâmetro o tipo de comunicação,neste caso limitado a:
- EChannelType.LAN
- EChannelType.WIFI
- EChannelType.MOBILE

Retorno:
- Int que pode ser do tipo:
	- 0 : seleção bem sucedida
	- 1 : erro de tipo
	- 2 : erro no canal a ser ativado
	- 3 : aguarde o canal estar pronto

---

 - [void  *void setLanParam(LanParam param)*]()
{.links-list}

Define LanParam(parâmetros Ethernet)
PS : entrará em vigor quando o canal de dados de ativação for chamado.

Parâmetros:
- param : [LanParam](https://www.google.com) 

--- 

 - [void *setMobileParam(MobileParam param)*]()
{.links-list}

Define MobileParam(parâmetros de rede móvel).
PS : entrará em vigor quando o canal de dados de ativação for chamado.

Parâmetros:
- param : [MobileParam](https://www.google.com)

---

 - [IComm *getModemComm(ModemParam param)*]()
{.links-list}

Obtenha o CommModem.

Parâmetros:
- param : [ModemParam](https://www.google.com)

Retorno:
- IComm : [IComm]()

---

 - [IComm *getUartComm(UartParam param)*]()
{.links-list}

Obtenha o CommUart.

Parâmetros:
- param : [UartParam](https://www.google.com)

Retorno:
- IComm : [IComm]()

---

 - [java.util.List< EUartPort > *getUartPortList()*]()
{.links-list}

Obtenha uma lista de portas disponíveis no momento.

Retorno:
- EUartPort : [EUartPort]()

---

 - [boolean *enableMultiPath()*]()
{.links-list}

Permite o compartilhamento de rede aberto.

O Android irá permitir que apenas uma rede coexista. Endereços de rede diferentes podem especificar conexões de rede diferentes chamando o método setRoute(String, ERoute).

PS : Quando o compartilhamento de rede é permitido, haverá a escolha de uma rede com maior prioridade em detrimento da menor atual caso você tente se conectar a uma rede de maior prioridade.

Exemplo : 
 
Se o aplicativo desejar uma conexão de soquete para usar a rede móvel e outros soquetes usarem WIFI, o aplicativo poderá atingir esse objetivo seguindo as seguintes etapas:

1. chame enableMultiPath()
2. Se o WIFI atual estiver conectado, feche a rede WIFI.
3. Conecte-se a uma rede móvel.
4. Conecte-se à rede Wi-Fi novamente.
5. Especifique o soquete para usar a rede móvel através de setRoute (String, ERoute): chame setRoute (String, ERoute) Se o valor de retorno for verdadeiro, a chamada foi bem-sucedida e a conexão com o endereço IP de destino utilizará a rede móvel.

Retorno:
- Boolean:
	- True(Sucesso)
	- False(Falha)
  
  
---

 - [boolean *disableMultiPath()*]()
{.links-list}

Desativa o compartilhamento de rede.

Retorno:
- Boolean:
	- True(Sucesso)
	- False(Falha)
  
---
 - [boolean *setRoute(java.lang.String host,ERoute route)*]()
{.links-list}

Define o método de comunicação de rede.


Parâmetros:
- host:  Endereço de destino.
- route : [ERoute]()
Este último pode ser:
- ETHERNET
- MOBILE
- WIFI

Retorno:
- Boolean:
	- True(Sucesso)
	- False(Falha)
  
---

 - [void *setWifiSleepPolicy(EWifiSleepPolicy policy)*]()
{.links-list}

Define o estado de suspensão do wifi quando a máquina está em repouso.


Parâmetros:
- policy : [EWifiSleepPolicy]()

Este último pode ser:
- KEEP_ON_ALWAYS
- NEVER
- ONLY_PLUGGED_IN
  
---

 - [byte *getModemStatus()*]()
{.links-list}

Verifica o status do modem e o status da linha telefônica, retornando imediatamente.

Retorno : 
- 0x00 : Sucesso.
- 0x01 : O buffer de envio está cheio.
- 0x02 : Bypass do telefone ocupado.
- 0x03 : A linha telefônica não está conectada ou a linha paralela está ocupada(tensão da linha não é 0, mas é muito baixa).
- 0x33 : A linha telefônica não está conectada(tensão da linha é 0).
- 0x83 : A chamada off-line e a paralela estão inativas.
- 0x04 : Linha portadora perdida(falha no estabelecimento do link solicitado).
- 0x05 : Discagem sem resposta.
- 0x06 : A numeração começou(apenas para numeração para atendimento manual).
- 0x0a : Está discando.
- 0x0b : Desligar normal e inativo.
- 0x0c : A solicitação de recebimento de dados foi rejeitada(o buffer de recebimento está vazio).
- 0x0d : Linha chamada está ocupada.
- 0xf0 : Nenhuma porta de comunicação disponível.
- 0xfd : Tecla Cancel pressionada(o modem encerrará a operação de discagem).
- 0xfe : Comprimento de dados inválido(len = 0 ou len > 2048) não enviará dados.

---

 - [int *switchAPN(java.lang.String name,java.lang.String newApn,java.lang.String userName,java.lang.String password,int authType)*]()
{.links-list}

Muda a APN.

Parâmetros:
- name : alias do APN definido pelo nome
- newApn : novo nome do APN
- userName : nome do usuário
- password : senha do usuário
- authType : método de autênticação, pode ser os valores:
 - 0 : nenhum
 - 1 : pap
 - 2 : cap
 - 3 : pap ou chap

Retorno :
- Int : 
 -	1 : Sucesso
 - Outros valores : Falha
 
---

 - [void *disableWifiHotspotAndHideSettings()*]()
{.links-list}

Fecha o ponto de acesso Wi-Fi e oculta a interface relacionada as configurações.

É necessário as seguintes permissões :
```
android.permission.ACCESS_WIFI_STATE
android.permission.CHANGE_WIFI_STATE
android.permission.CHANGE_NETWORK_STATE
```
---

 - [void *showWifiHotspotSettings()*]()
{.links-list}

Mostra interface do usuário relacionada as configurações de Wi-Fi.

---

 - [LanParam *getLanConfig()*]()
{.links-list}

Obtenção das informações de endereço IP Ethernet.

Retorno :
- LanParam : [LanParam]()

---

 - [boolean *removeRoute(java.lang.String host,ERoute route)*]()
{.links-list}

Remove as informações correspondentes na tabela de roteamento.

Parâmetros :
- host -  endereço do host
- route - [ERoute]()

Retorno :
- Boolean
	- 0 : Sucesso
	- 1 : Falha

---

 - [java.util.List<java.lang.String> *getRouteList()*]()
{.links-list}

Obtenção coleção de rotas.

Retorno :
- Retorna uma coleção de rotas.

