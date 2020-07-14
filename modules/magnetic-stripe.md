---
title: Tarja Magnetica
description: Implementação do método para ler tarja magnetica
published: true
date: 2020-06-24T18:35:57.001Z
tags: 
editor: undefined
---

# Leitor de Tarja Magnética :credit_card:


`class ModuloDeTarjaMagnetica(context: Context)`
Classe que define as funcionalidades referentes a leitura de dados de cartão via tarja magnética.
<br>

**Parametro(s)**

- **context: Context**: objeto para acesso a informações globais do aplicativo. Para mais informações clique [aqui](https://developer.android.com/reference/kotlin/android/content/Context)
{.grid-list}

<br>

# Sumário de Métodos
Tipo de retorno | Método | Descrição |
:------------------|:-------|:----------|
**String?**     | **lerTarjaMagnetica(tempoDeEspera: Int)** | *Inicializa a leitura do cartão.*

<br>

# Detalhe dos Métodos

## lerDadosCartao 
` fun lerTarjaMagnetica(tempoDeEspera: Int = TRES_SEGUNDOS): String?`

<br>

### Descrição
- **lerTarjaMagnetica** --> Método responsável por realizar leitura de dados do cartão através da tarja magnética. 


<br>

### Parâmetros
- **tempoDeEspera: Int** --> Refere se ao tempo de espera para leitura do cartão pela tarja magnética. Este valor é representado em milisegundos (**UTILIZAÇÃO OPCIONAL**).  


<br>

### Retorno
- **String?** -->  retorná *null*, caso não tenha sido detectado o cartão, caso contrário retornará uma string que terá o conteúdo de três trilhas(tracks), porém, as mais utilizadas são as duas primeiras, nelas são gravados dados alfanuméricos (números e letras), tais como, nome do titular, matrículas número do cartão entre outros. Na terceira trilha (trilha de leitura e escrita) são inclusos dados mais restritos, como senhas codificadas, unidade monetária, país, limite de crédito no caso de cartão de crédito, entre outros.


<br>

### Para mais informações
- [Como funcionam os cartões magnéticos?](https://prezi.com/itt53thn_idf/como-funcionam-os-cartoes-magneticos/)
- [Como funciona a tarja magnética dos cartões de crédito ](http://dpsti.blogspot.com/2009/05/como-funciona-tarja-magnetica-dos.html)
- [How does a magnetic stripe on the back of a credit card work?](https://money.howstuffworks.com/personal-finance/debt-management/magnetic-stripe-credit-card1.htm)
{.links-list}

<br><br>
