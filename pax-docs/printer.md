---
title: Impressora
description: 
published: true
date: 2020-07-07T12:57:34.778Z
tags: 
editor: undefined
---

# IPrinter
`public interface IPrinter`

Uma interface para acesso as funcionalidades da impressora Térmica presente no dispositivo. 

# Sumário de Métodos
<table >
<tr>
  <th >Tipo</th>
  <th style="text-align:start">Método e descrição</th>
  </tr>
  <tr>
    <td >void</td>
    <td>init() throws <a>PrinterDevException</a>
    	<div>Inicialização da impressora.</div>
    </td>
  </tr>
  
 <tr>
    <td>void</td>
    <td>fontSet(<a>EFontTypeAscii</a> asciiFontType, <a>EFontTypeExtCode</a> fontTypeExtCode)
      throws <a>PrinterDevException</a>
      <div>Define tamanho da fonte de impressão.</div>
      </td>
  </tr>	
  
   <tr>
    <td>void</td>
    <td>spaceSet(byte wordSpace,
              byte lineSpace)
      throws <a>PrinterDevException</a>
      <div>Define define espaço entre linhas e entre letras.</div>
      </td>
  </tr>	
	
  <tr>
    <td>void</td>
    <td>step(int pixel)
      throws <a>PrinterDevException</a>
      <div>Define espaço em pixels de avanço e recuo da impressão.</div>
      </td>
  </tr>	
 
  <tr>
    <td>void</td>
    <td>printStr(String str, String charset)
      throws <a>PrinterDevException</a>
      <div>Adiciona string para a fila de impressão.</div>
      </td>
  </tr>	
  
  <tr>
    <td>void</td>
    <td>printBitmap(Bitmap bitmap)
      throws <a>PrinterDevException</a>
      <div>Adiciona Bitmap para a fila de impressão.</div>
      </td>
  </tr>	
    
  <tr>
    <td>void</td>
    <td>printBitmapWithMonoThreshold(Bitmap bitmap, int grayThreshold)
      throws <a>PrinterDevException</a>
      <div>Adiciona Bitmap para a fila de impressão e define escala de cinza.</div>
      </td>
  </tr>
    
  <tr>
    <td>int</td>
    <td>start()
      throws <a>PrinterDevException</a>
      <div>Liga impressora e imprime os dados armazenados.</div>
      </td>
  </tr>
    
  <tr>
    <td>int</td>
    <td>getStatus()
      throws <a>PrinterDevException</a>
      <div>Verifica status atual da impressora.</div>
      </td>
  </tr>
  
  <tr>
    <td>void</td>
    <td>leftIndent(int indent)
      throws <a>PrinterDevException</a>
      <div>Determina recuo a esquerda.</div>
      </td>
  </tr>
   
  <tr>
    <td>int</td>
    <td>getDotLine()
      throws <a>PrinterDevException</a>
      <div>Obtém linha de ponto atual para alinhamento de impressão.</div>
      </td>
  </tr>
   
  <tr>
    <td>void</td>
    <td>setGray(int level)
      throws <a>PrinterDevException</a>
      <div>Determina a escala de cinza da impressão.</div>
      </td>
  </tr>
    
  <tr>
    <td>void</td>
    <td>doubleWidth(boolean isAscDouble, boolean isLocalDouble)
      throws <a>PrinterDevException</a>
      <div>Determina se a fonte de impressão terá largura duplicada ou não.</div>
      </td>
  </tr>
    
  <tr>
    <td>void</td>
    <td>doubleHeight(boolean isAscDouble, boolean isLocalDouble)
      throws <a>PrinterDevException</a>
      <div>Determina se a fonte de impressão terá altura duplicada ou não.</div>
      </td>
  </tr>
    
  <tr>
    <td>void</td>
    <td>invert(boolean isInvert)
      throws <a>PrinterDevException</a>
      <div>Determina se a fonte de impressão terá cor invertida ou não.</div>
      </td>
  </tr>
    
  <tr>
    <td>void</td>
    <td>cutPaper(int mode)
      throws <a>PrinterDevException</a>
      <div>Corta papel.</div>
      </td>
  </tr>
    
  <tr>
    <td>int</td>
    <td>getCutMode()
      throws <a>PrinterDevException</a>
      <div>Obtém modo de corte de papel.</div>
      </td>
  </tr>

   <tr>
    <td>void</td>
    <td>print(Bitmap bitmap, <a>IPrinter.IPinterListener</a> listener)
      <div>Adiciona Bitmap para a fila de impressão e permite ação assíncrona após o témino da impressão.</div>
      </td>
  </tr>
    
  <tr>
    <td>void</td>
    <td>print(Bitmap bitmap, int cutMode, <a>IPrinter.IPinterListener</a> listener)
      <div>Adiciona Bitmap para a fila de impressão, define modo de corte de papel e permite ação assíncrona após o témino da impressão.</div>
      </td>
  </tr> 
    
  <tr>
    <td>void</td>
    <td>setFontPath(String fontPath)
      throws <a>PrinterDevException</a>
      <div>Determina caminho da fonte.</div>
      </td>
  </tr>
</table>

# Detalhe dos métodos
## init
`void init()`

Inicializa a impressora.
## fontSet
`void fontSet(EFontTypeAscii asciiFontType, EFontTypeExtCode fontTypeExtCode)`

Determina a fonte de impressão.

**Parâmetros**
- asciiFontType - Enum da proporção da fonte em código ASCII.
- fontTypeExtCode - Enum da proporção para código de caracteres extendido.
{.grid-list}

## spaceSet
`void spaceSet(byte wordSpace, byte lineSpace)`

Determina espaço entre caracteres e entre linhas.
> - As configurações serão válidas até serem definidas novamente ou `init()` ser chamado.
> - O espaço entre caracteres padrão é 0.
> - O espaço entre linhas padrão é 0 em impressoras Térmicas e 2 para impressoras stylus.
> - O espaço máximo entre linhas é de 255.
> - O espaço máximo entre caracteres é de 255.
{.is-info}

**Parâmetros**
- wordSpace - espaço entre caracteres.
- lineSpace - espaço entre linhas.
{.grid-list}


## step
`void step(int pixel)`

Define espaço em pixels de avanço e recuo da impressão.
> - Se o valor de `pixel` for positivo o papel avançará, se negativo o papel recuará e se for 0 nenhuma ação será tomada.
> - Esta ação que só ocorrerá um vez.
> - Para impressoras stylus, não há ação para quando `pixel` for menor que -255 ou maior que 255.

**Parâmetros**
 - pixel - número de pixels.
{.grid-list}


## printStr
`void printStr(String str, String charset)`

Adiciona string para a fila de impressão.
> - Há suporte para os caracteres de controle `'\n'` (nova linha) e `'\f'` (nova página).
> - Se o pacote de dados de impressão for grande demais o programa de impressão irá transbordar(Overflow).
> - Se a String for maior que a atual linha de impressão haverá quebra de linha automaticamente.
> - Armazena `str` em um Buffer e os dados são impressos em sequência depois da chamada de `start()`.

**Parâmetros**
 - str - String para impressão.
 - charset - Codificação binária, quando `null` o padrão é UTF-8.
{.grid-list}


## printBitmap
`void (Bitmap bitmap)`

Adiciona Bitmap para a fila de impressão.
**Parâmetros**
 - bitmap - Imagem para impressão.
{.grid-list}


## printBitmapWithMonoThreshold
`void printBitmapWithMonoThreshold(Bitmap bitmap, int grayThreshold)`
Adiciona Bitmap para a fila de impressão e define escala de cinza.

**Parâmetros**
 - bitmap - bitmap.
 - grayThreshold - escala de cinza entre 0 e 255.
{.grid-list}


## start
`int start()`

Liga impressora e imprime os dados armazenados. Esta é uma interface síncrona.
> - Após esta função ser chamada, a impressora irá desempenhar a tarefa de impressão e só retornará após o término da tarefa.
> - Após finalizar a tarefa de impressão a função retornará o status da impressora.
> - Se o processo de impressão estiver completo, chamar novamente a função irá reimprimir as informações no buffer.

 **Retorno**
- 0 - Sucesso.
- 1 - Impressora ocupada.
- 2 - Sem papel.
- 3 - Erro no formato de dados do pacote de impressão.
- 4 - Mal funcionamento da impressora.
- 8 - Sobreaquecimento.
- 9 - Tensão muito baixa.
- -16 - Impressão não finalizada.
- -6 - cut jam error(only support:E500,E800).
- -5 - cover open error(only support:E500,E800).
- -4 - A impressora não tem biblioteca de fonte instalada.
- -2 - Pacote de dados é grande demais.
{.grid-list}


## getStatus
`int getStatus()`

Verifica status atual da impressora.

 **Retorno**
- 0 - Sucesso.
- 1 - Impressora ocupada
- 2 - Sem papel.
- 3 - Erro no formato de dados do pacote de impressão.
- 4 - Mal funcionamento da impressora.
- 8 - Sobreaquecimento.
- 9 - Tensão muito baixa.
- -16 - Impressão não finalizada.
- -6 - cut jam error(only support:E500,E800).
- -5 - cover open error(only support:E500,E800).
- -4 - A impressora não tem biblioteca de fonte instalada.
- -2 - Pacote de dados é grande demais.
{.grid-list}

## leftIntent
`void leftIntent(int intent)`

Determina recuo a esqueda.
> - O valor padrão é 0.
> - Se `intent` exceder o máximo valor, o máximo valor será utilizado.
> - Aplicável a textos e a imagens.

 **Parâmetros**
- intent - valor de 0 a 300 que define os pontos vagos a esqueda da impressão.
{.grid-list}

## getDotLine
`int getDotLine()`

Obtem linha de ponto atual para alinhamento de impressão.

 **Retornos**
- Linha de ponto atual.
{.grid-list}

## setGray
`int setGray(int level)`

Determina escala de cinza da impressão.
> - Aplicável somente a textos.

 **Parâmetros**
- level = 0 - reservado.
- level = 1 - nível padrão, nível de impressão normal.
- level = 2 - reservado.
- level = 3 - Impressão térmica de duas camadas.
- level = 4 - Impressão térmica em duas camadas, nível de cinza maior que 3.
- level = [50 ~ 500] - O nível de cinza é definido de acordo com a porcentagem do valor padrão. Se for 50, defina o nível de cinza como 50% do valor padrão; Se for 500, defina o nível de cinza como 500% do valor padrão.
{.grid-list}

## doubleWith
`void doubleWith(boolean isAscDouble, boolean isLocalDouble)`

Determina se a fonte de impressão terá largura duplicada ou não.

 **Parâmetros**
- isAscDouble - Se a fonte de codificação única tiver largura dupla ou não.
- isLocalDouble - Se a fonte de codificação múltipla tiver largura dupla ou não.
{.grid-list}

## doubleHeight
`void doubleHeight(boolean isAscDouble,boolean isLocalDouble)`

Determina se a fonte de impressão terá altura duplicada ou não.

 **Parâmetros**
- isAscDouble - Se a fonte de codificação única tiver altura dupla ou não
- isLocalDouble - Se a fonte de codificação múltipla tiver altura dupla ou não.
{.grid-list}

## invert
`void invert(boolean isInvert)`

Determina se a fonte de impressão terá cor invertida ou não.
> - Aplicável somente a textos.

 **Parâmetros**
* isInvert 
{.grid-list}
	* true - Inverter
	* false - Normal

## cutPaper
`void cutPaper(int mode)`

Corta papel.

 **Parâmetros**
* mode
{.grid-list}
 	* mode = 0 : corte de papel completo.
 	* mode = 1 : corte parcial de papel.
 
 
## getCutMode
`void getCutMode()`

Obtém modo de corte de papel.

 **Retornos**

  * 0 : Suporta apenas corte de papel completo.
  * 1 : Suporta apenas corte parcial de papel.
  * 2 : Suporta  corte parcial e completo de papel.
  * -1 : Nenhuma faca de corte, não suportado.
{.grid-list}
 
## print
`void print(Bitmap bitmap,IPrinter.IPinterListener listener)`

Adiciona Bitmap para a fila de impressão e permite ação assíncrona após o término da impressão.

 **Parâmetros**
 * bitmap - bitmap, não pode ser null.
 * listener - listener( IPrinter.IPinterListener ), impressão incorreta sem retorno de chamada de resultado para nulo.
 {.grid-list}
 ## print
`void print(Bitmap bitmap,int cutMode,IPrinter.IPinterListener listener)`

Adiciona Bitmap para a fila de impressão, define modo de corte de papel e permite ação assíncrona após o témino da impressão.

 **Parâmetros**
 
 - bitmap - bitmap, não pode ser null.
 - listener - listener( IPrinter.IPinterListener ), impressão incorreta sem retorno de chamada de resultado para nulo.
- cutMode - modo de corte.
{.grid-list}
  	* mode = 0 : papel completo
   	* mode = 1 : corte parcial de papel

 ## setFontPath
`void setFontPath(java.lang.String fontPath)`

Determina caminho da fonte.

 **Parâmetros**
  * fontPath - caminho da fonte
{.grid-list}

# Interfaces
## IPinterListener
Interface para implementação de ações assíncronas após o término de impressão.

### Métodos
`void onSucc()`
- Callback de impressão bem sucedida.

`void onError(int errCode)`
- Callback de impressão com erro.

**Parâmetros**
- errCode - Código de erro
	{.grid-list}
	- 0 - Sucesso
	- 1 - Impressora ocupada
	- 2 - Sem papel
	- 3 - Erro no formato de dados do pacote de impressão
	- 4 - Mal funcionamento da impressora
	- 8 - Sobreaquecimento
	- 9 - Tensão muito baixa
	- -16 - Impressão não finalizada
	- -6 - cut jam error(only support:E500,E800)
	- -5 - cover open error(only support:E500,E800)
	- -4 - A impressora não tem biblioteca de fonte instalada
	- -2 - Pacote de dados é grande demais


# Enums
## EFontTypeAscii<a name="EFontTypeAscii"></a>
- FONT_8_16:8x16 fonte (Básico)
- FONT_12_24:12x24 fonte (Básico)
- FONT_8_32:8x16 fonte (alarga verticalmente)
- FONT_12_48:12x24 fonte (alarga verticalmente)
- FONT_16_16:8x16 fonte (alarga horizontalmente)
- FONT_24_24:12x24 fonte (alarga horizontalmente)
- FONT_16_32:8x16 fonte (alarga em ambos as direções)
- FONT_24_48:12x24 fonte (alarga em ambos as direções)
{.grid-list}
## EFontTypeExtCode<a name="EFontTypeExtCode"></a>
- FONT_16_16 -16x16 font (Básico)
- FONT_24_24 -24x24 font (Básico)
- FONT_16_32 -16x16 font (alarga verticalmente)
- FONT_24_48 -24x24 font (alarga verticalmente)
- FONT_48_24 -16x16 font (alarga horizontalmente)
- FONT_32_32 -24x24 font (alarga horizontalmente)
- FONT_48_24 -16x16 font (alarga em ambos as direções)
- FONT_48_48 -24x24 font (alarga em ambos as direções)
{.grid-list}
# Exemplos

Para um exemplo de implementação clique [aqui](/tutorial/getting-started)


