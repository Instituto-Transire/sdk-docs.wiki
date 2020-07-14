---
title: Impressora
description: Implementação de acessoa a  métodos rápidos  utilizando a impressora
published: true
date: 2020-07-07T12:57:34.790Z
tags: 
editor: undefined
---

# Módulo de Impressão  :page_facing_up:
`public class ModuloDeImpressao (private val context: Context)`
Classe para acesso as funcionalidades da impressora.

# Sumário de Métodos
Tipo de retorno | Método | Descrição |
:------------------|:-------|:----------|
**void**					 | **imprimirTexto(texto: String?, tamanho:TamanhoFonte,<br> &nbsp;  &emsp;  &emsp;  &emsp;  &emsp;  &emsp;  espacamentoLetras: EspacamentoLetras,</br>  &emsp;  &emsp;  &emsp;  &emsp;  &emsp;  &nbsp; espacamentoLinhas: EspacamentoLinhas, <br> &emsp;  &emsp;  &emsp;  &emsp;  &emsp;  &nbsp; recuoEsquerda: RecuoEsquerda)</br>** | *Imprime texto*
**void**					 | **imprimirImagemPadrao(logo: Int)** | *Imprime uma imagem padrão.*
**void**					 | **imprimirReciboPadrao(comprovante: Comprovante?, logo: Int)**| *Imprime um recibo padrão.*

# Detalhe dos Métodos

## imprimirTexto


`fun imprimirTexto( texto: String?, tamanho:TamanhoFonte = TamanhoFonte.NORMAL,`
  &emsp;  &emsp;  &emsp;  `espacamentoLetras: EspacamentoLetras = EspacamentoLetras.NORMAL`,
   &emsp; &emsp;  &emsp; `espacamentoLinhas: EspacamentoLinhas = EspacamentoLinhas.NORMAL,` 
   &emsp; &emsp;  &emsp; `recuoEsquerda: RecuoEsquerda = RecuoEsquerda.TAB_UM)`

### Descrição

- Método responsável pela impressão de texto.

### Parâmetros

- **texto**  :  *String? --> Representa o texto que deve ser impresso* **(OBRIGATÓRIO)**.
- **tamanho** : *TamanhoFonte  = TamanhoFonte.NORMAL --> Indica o tamanho da fonte a ser impressa* **(OPCIONAL)**.
- **espacamentoLetras** : *EspacamentoLetras = EspacamentoLetras.NORMAL --> Determina o tamanho do espaçamento entre as letras* **(OPCIONAL)**.
-  **espacamentoLinhas** : *EspacamentoLinhas = EspacamentoLinhas.NORMAL --> Determina o tamanho do espaçamento entre linhas* **(OPCIONAL)**.
-  **recuoEsquerda** : *RecuoEsquerda = RecuoEsquerda.TAB_UM --> Adiciona um recuo a esquerda.* **(OPCIONAL)**.
{.grid-list}
## imprimirImagemPadrao

`fun imprimirImagemPadrao (logo: Int = R.drawable.pax_icon )`

### Descrição

Função para imprimir uma imagem padrão.

### Parâmetros

- **logo** : *Int = R.drawable.pax_icon --> Seleciona uma imagem do seu Drawable para ser impressa* **(OPCIONAL)**.
{.grid-list}

## imprimirReciboPadrao

`fun imprimirReciboPadrao(comprovante: Comprovante? = null, logo: Int = R.drawable.cielo_logo_new)`

### Descrição

Função para imprimir um recibo padrão do projeto.

### Parâmetros

- **comprovante** : *Comprovante? = null --> Instância de dados para serem preenchidas no recibo* **(OPCIONAL)**.
- **logo** : *Int = R.drawable.cielo_logo_new --> Imagem do Drawble para ser adicionado como logo do recibo* **(OPCIONAL)**.
{.grid-list}


# Enumbase

## EspacamentoLetras

- **NORMAL**
- **GRANDE**
- **EXTRA_GRANDE**
{.grid-list}

## EspacamentoLinhas

- **NORMAL**
- **GRANDE**
- **EXTRA_GRANDE**
{.grid-list}

## EstatusDeImpressora
`enum class EstatusDeImpressora(val codeStatus: Int)`

   - **SUCCESS (0)**
   - **PRINTER_IS_BUSY (1)**
   - **OUT_OF_PAPER (2)**
   - **THE_FORMAT_OF_PRINT_DATA_PACKER_ERROR (3)**
   - **PRINTER_MALFUCTIONS (4)**
   - **PRINTER_OVER_HEATS (8)**
   - **VOLTAGE_IS_TOO_LOW (9)**
   - **PRINTING_IS_UNFINISHED (240)**
   - **NOT_INSTALLED_FONT_LIBRARY (252)**
   - **DATA_PACKAGE_IS_TOO_LONG (254)**
   {.grid-list}
    
 ## RecuoEsquerda
 
 -	**TAB_ZERO**
 -  **TAB_UM**
 -  **TAB_DOIS**
 -  **TAB_TRES**
 -  **TAB_QUATRO**
 {.grid-list}

## TamanhoFonte

- **NORMAL**
- **MEDIA**
- **GRANDE**
- **EXTRA_GRANDE**
{.grid-list}


















