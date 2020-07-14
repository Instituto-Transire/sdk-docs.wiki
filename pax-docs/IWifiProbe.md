---
title: Interface IWifiProbe
description: Interface responsável pela rede Wifi do Device
published: true
date: 2020-04-22T19:05:00.912Z
tags: 
editor: undefined
---

> In Progress
{.is-warning}
# Interface IWifiProbe


`public interface IWifiProbe`
> Uma interface para acesso as funcionalidades de Rede Wifi do Device.



# Interfaces Filhas

- [static interface	IWifiProbe.ProbeListener - Interface Listener de Eventos](http://172.100.10.11:8082/pt-br/pax-docs/IWifiProbeListener)
{.links-list}

# Sumário de Métodos

Modificador e Tipo | Método | Descrição |
-----------|----------|-------|
`java.util.List`			  | `getResults()`   | Obtém uma lista de endereços MAC |
`int`			 						  | `getStatus()`   | Obtém o Status de verificação|
`void`							    | `start(IWifiProbe.ProbeListener listener)`   | Inicia a descoberta de Dispositivos Wifi
`void`			  				  | `stop()`   | Finaliza a descoberta de dispositivos

# Detalhe dos Métodos

### start

`void start(IWifiProbe.ProbeListener listener)`

Inicia a descoberta de dispositivos Wifi

**Parâmetros**
> `listener` - `IWifiProbe.ProbeListener`

---

### stop

`void stop()`

Termina a verificação de dispositivos Wifi


---

### getStatus

`int getStatus()`

Obtém o status de verificação de descoberta de dispositivos Wifi

**Retorna**
>  `0 - Verificação Finalizada`
>  `1 - Verificação em andamento`
> `-1 - Verificação não iniciada`
---
### getResults

`java.util.List<java.lang.String> getResults()`

Obtém um lista de endereços MAC

**Retorna**
> Lista de endereços MAC (Media Access Control)




