---
title: Módulo de Leitura de Chip
description: Implementação de acesso via métodos rápidos para leitura de dados com o chip.
published: true
date: 2020-07-07T12:57:34.790Z
tags: 
editor: undefined
---

# Módulo de Chip
`class ModuloDeLeituraChip(private val context: Context, private val textView: TextView)`
Módulo referente a leitura de chip com o leitor de cartão.

# Sumário de Métodos
Tipo de retorno | Método | Descrição |
:------------------|:-------|:----------|
**fun**					 | **lerDadosCartao()** |   Função start do leitor de chip.

# Detalhe dos Métodos

## lerDadosCartao


`fun lerDadosCartao()`

Essa função habilita o leitor de chip e chama o método para leitura. 