---
title: Interface IKeyboard
description: Interface para acesso ao teclado
published: true
date: 2020-04-22T19:34:13.638Z
tags: 
editor: undefined
---

# Interface IKeyboard

`public interface IKeyboard`
>Interface para manipulação dos dados do teclado

# Sumário de Métodos

Modificador e Tipo | Método | Descrição |
-----------|----------|-------|
`void`    | `clear()`   |Limpa todos os valores que não foram lidos pelo Buffer do teclado|
`EKeyCode`    | `getKey()`   |Lê a primeira entrada do Buffer do Teclado|
`boolean`    | `isHit()`   |Verifica se há valores no Buffer do teclado|
`void`    | `setMute(boolean isMute)`   |Setar se o teclado deve emitir um som ao ser pressionado|


## clear()
`void clear()`

Limpa todos os valores que não foram lidos no buffer do teclado.

---

## getKey()
`EKeyCode getKey()`

Lê a primeira entrada do Buffer do Teclado, se o Buffer é `Null` então espera a tecla ser pressionada.

**Retorna**
> `EKeyCode` - Enum definindo os botões pressionados

|ENUM|DESCRIÇÃO|ENUM|DESCRIÇÃO|
|---|---|---|---|
|KEY_0|Botão 0|KEY_ALPH|Teclas de Letras|
|KEY_1|Botão 1|KEY_CANCEL|Tecla Cancelar|
|KEY_2|Botão 2|KEY_CLEAR|Teclar Limpar|
|KEY_3|Botão 3|KEY_ENTER|Tecla Enter|
|KEY_4|Botão 4|KEY_FUNC|Teclas de Função|
|KEY_5|Botão 5|KEY_STAR|Tecla `*`|
|KEY_6|Botão 6|NO_KEY|Nenhuma Tecla|
|KEY_7|Botão 7|||
|KEY_8|Botão 8|||
|KEY_9|Botão 9|||

---

## isHit()
`void isHit()`

Verifica se há dados no Buffer do teclado.

**Retorna**
> `true` - Caso ainda exista dados no buffer
> `false` - Não há dados no buffer
---

## setMute(boolean isMute)
`void setMute(boolean isMute)`

Define se o teclado deverá emitir um som enquanto os botões são pressionados.

**Parâmetros**
> isMute - 
> `true` - Mutado
> `false` - Emite um som

---