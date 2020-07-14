---
title: IMag
description: Interface responsável de acessar a opção de pagamento com cartão magnético. 
published: true
date: 2020-07-07T12:57:34.790Z
tags: 
editor: undefined
---

> In Progress
{.is-warning}
# Interface IMag

`public interface IMag`

> Uma interface que ativa o modo de pagamento com leitor de tarja magnética. 

# Sumário de Métodos

Modificador e Tipo | Método | Descrição |
-----------|----------|-------|
`void`			 						  | `open()`   | Ligue o leitor do cartão.|
[`TrackData`](http://172.100.10.11:8082/pt-br/pax-docs/TrackData)			  | `read()`   | Ler os dados das faixas 1, 2 e 3 do buffer do cartão magnético. |
`boolean`							    | `isSwiped()`   | Verifica se o cartão passou.
`void`			  				  | `reset()`   | Redefina o leitor de cartão de tarja magnética e limpe o buffer do cartão.
`void`            | `close()`    |     Desligue o leitor do cartão.

# Detalhe dos Métodos

### open

`void open()`

Método que liga o leitor de cartão magnético na máquina.

**Throws**
>`MagDevException`

### read

`TrackData read()`

Método que chama a classe [`TrackData`](http://172.100.10.11:8082/pt-br/pax-docs/TrackData) para iniciar a leitura e gravação das faixas 1, 2 e 3 do buffer dos cartão de tarja magnética.

**Retorna**
> [`TrackData`](http://172.100.10.11:8082/pt-br/pax-docs/TrackData) - Verificando resultado das Traks do cartão magnético gravados

**Throws**
>`MagDevException`

### isSwiped

`boolean isSwiped()`

Faz a verificação se o cartão passou pelo leitor.

**Retorna**
>  `true - Se o cartão passou`
>  `false - Se o leitor não identificou que o cartão passou`


**Throws**
>`MagDevException`

### reset 

`void reset()`

Redefine o leitor do cartão de tarja magnética e limpa o buffer do cartão.

**Throws**
>`MagDevException`

### close
`void close()`

Desliga o leitor de tarja magnética do catão.

**Throws**
>`MagDevException`

