---
title: Interface IChannel
description: 
published: true
date: 2020-04-22T19:24:06.438Z
tags: 
editor: undefined
---

> In Progress
{.is-warning}
# Interface IChannel


`public interface IChannel`
> Interface de canal de comunicação.

# Sumário de Métodos

Modificador e Tipo | Método | Descrição |
-----------|----------|-------|
`void` 	 | `enable()`   |Habilita o canal de comunicação|
`void`	 | `disable()`   |Desabilita o canal de comunicação |
`void`	 | `isEnabled()`|Verifica se o canal de comunicação está Habilitado |



# Detalhe dos Métodos

### enable

`void enable() throws ChannelException`

Habilita o canal de comunicação.

**Throws**
>  `ChannelException`

---

### disable

`void disable() throws ChannelException`

Desabilita o canal de comunicação.

**Throws**
>  `ChannelException`

---
 
### isEnabled

`boolean isEnabled()`

Verifica se o canal de comunicação está Habilitado.

**Retorna**

>  `true` - Se habilitado
>  `false` - Se desabilitado
---