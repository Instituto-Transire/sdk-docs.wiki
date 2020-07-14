---
title: IPicc
description: 
published: true
date: 2020-04-22T19:42:19.195Z
tags: 
editor: undefined
---

# Interface IPicc	

`public interface IPicc	`
> Interface para aquisição de dados por aproximação

# Sumário de Métodos

Modificador e Tipo | Método | Descrição |
-----------|----------|-------|
`void`    | `open()`   |Liga e reseta o módulo de proximidade|
`void`    | `close()`   |Desliga o módulo de proximidade|
`void`    | `setFelicaTimeOut(long timeOut)`|Define o intervalo de espera para o padrão Felica|
`void`    | `setLed(byte led)`   |Controle de Led|
`void`    | `setParam(PiccPara para)`|Define parâmetros que não são do leitor de cartões|
`void`    | `setPort(EUartPort port)` |Define a porta de conexão de um módulo externo de Contactless|
`void`    | `initFelica(byte rate, byte pol)`| Inicializa a interface do Cartão Chip de RF para a modulação e codificação <a href="https://www.google.com/search?-d&q=felica+Standard+Card">FeliCa</a>|q
`PiccCardInfo`    | `detect(byte mode)`   |Procura por um cartão de acordo com um padrão especificado, depois seleciona e ativa - o. Múltiplos cartões não são permitidos na área de proximidade|
`PiccCardInfo`    | `detect(EDetectMode mode)`   |Procura por um cartão de acordo com um padrão especificado|
`byte[]`    | `cmdExchange(byte[] pauInData, int puiRecLen)`|Interação dos dados APDU com cartão, dados são enviados via `pauInData` retornando dados de resposta do cartão|
`byte[]`    | `isoCommand(byte cid, byte[] send)` | Envia os dados no formato APDU para o cartão no meio especificado e retorna dados de resposta|
`ApduRespInfo`    |`isoCommandByApdu(byte cid, ApduSendInfo apduSendInfo)` |Função de Operação do Cartão IC. Suporta a interface de Cartões Chi ( T = 0, T = 1 ) |
`void`    | ` m1Auth(EM1KeyType type, byte blkNo, byte[] pwd, byte[] serialNo)`   |Uma senha A, ou uma senha B é requirida para ler e escrever no bloco correspondente para validar o acesso do Cartão M1|
`void`    | `m1Operate(EM1OperateType type, byte blkNo, byte[] blkValue, byte updateBlkNo)`   |Manipulação da carteira de um cartão |
`byte[]`    | `m1Read(byte b1kNo)`   |Lê o conteúdo do bloco especificado (16 bytes no total)|
`void`    | `m1Write(byte blkNo, byte[] blkValue)`   |Escreve o conteúdo especificado para o bloco especificado no cartão M1|
`PiccPara`    | `readParam()`   |Lê outros parâmetros que não são do leitor de cartões|
`void`    | `remove(EPiccRemoveMode mode, byte cid)`   |De acordo com o modo especificado, finaliza a detecção do cartão na area aproximada|

## open()
`void open() throws PiccDevException`

Liga e reseta o módulo de proximidade do cartão e verifica se o estado inicial do módulo é normal após o reset.

**Throws**
> <a href="#enderecoURLDaException">`PiccDevException`</a>
---

## close()
`void close throws PiccDevException()`

Desliga o módulo PICC.


**Throws**
> <a href="#enderecoURLDaException">`PiccDevException`</a>
---

## setFelicaTimeOut()
`void setFelicaTimeOut(long timeOut) throws PiccDevException()`

Define o intervalo de espera de um cartão Felica.
Operação válida **apenas** **após** o método `open()` antes da chamada dos métodos `PiccDetect()` e `initFelica()` 

**Parâmetros**
> timeOut - Unidade: ETU (Elementary Time Unit), Tempo Elementar de transmissão de dados de um Smart Card.
> 1 ETU = 9.44us, Se o timeOut é 10000etu ( * 9.44 microsseconds ), então é 94.4 ms.

**Throws**
> <a href="#enderecoURLDaException">`PiccDevException`</a>
---

## setLed(byte led)
`void setLed(byte led) throws PiccDevException()`

Controle do Led.

**Parâmetros**
> led
> = Bit de Sinal 0 -> Led desligado
> = Bit de Sinal 1 -> Led Ligado
> 0x01 = Sinal do Led Vermelho
> 0x02 = Sinal do Led Verde
> 0x04 = Sinal do Led Amarelo
> 0x08 = Sinal do Led Azul
> 0x0f = Todas as luzes
> 0x00 = Tudo desligado

**Throws**
> <a href="#enderecoURLDaException">`PiccDevException`</a>
---

## setParam(PiccPara para)
`void setParam(PiccPara para) throws PiccDevException()`

Define os parâmetros que não do Leitor de Cartões. Operação válida **apenas** **após** o método `open()` antes da chamada dos métodos `PiccDetect()` e `piccInitFelica()` 

**Parâmetros**
> para - `PiccPara`

**Throws**
> <a href="#enderecoURLDaException">`PiccDevException`</a>
---

## setPort(EUartPort port)
`void setPort(EUartPort port)`

Define a porta de conexão do módulo externo de Cartão ContactLess.

**Parâmetros**
> port - EUartPort

**Throws**
> <a href="#enderecoURLDaException">`PiccDevException`</a>
---

## initFelica(byte rate, byte pol)()
`void initFelica(byte rate, byte pol) throws PiccDevException `

Inicializa a interface do Cartão Chip de RF para a modulação e codificação Felica.

**Parâmetros**
> rate - Define a taxa de transmissão para interação com o cartão
> 0 - 212Kbps
> 1 - 414Kbps

> pol - Modulação Felica
> 0 - Para saída modulação FeliCa Positiva
> 1 - Para saída modulação FeliCa Positiva

**Throws**
> <a href="#enderecoURLDaException">`PiccDevException`</a>
---

## detect(byte mode)
`PiccCardInfo detect(byte mode) throws PiccDevException`

Procura um cartão na area de detecção de acordo com um padrão especificado. Vários cartões são permitidos na area de detecção.

**Parâmetros**
> mode
> **0x00** -> Procura por um cartão do tipo A e do tipo B uma vez. Adequado para ocasiões em que precisam aprimorar a função de detecção de vários cartões. Este modo é um modo de busca de cartão que está em conformidade com a especificação <a target="blank" href="https://www.google.com/search?-b-d&q=ISO14443">ISO14443</a>.
> **0x01** -> Pesquise o cartão do tipo A e o cartão do tipo B uma vez; esse modo é o modo de busca do cartão EMV, geralmente use esse modo.
> **"a" ou "A"** -> Pesquise um cartão apenas uma vez.
> **"b" ou "B"** -> Pesquise um cartão B apenas uma vez.
> **"m" ou "M"** -> Procure o cartão M1 apenas uma vez.
> **0x10** -> VAS (Value Added Servive) **ou** Modo de Pagamento
> **0x11** -> VAS (Value Added Servive) **e** Modo de Pagamento
> **0x12** -> VAS (Value Added Servive)
> **0x13** -> Modo de Pagamento

**Retorna**
> `PiccCardInfo` - Informações do cartão
	
**Throws**
> <a href="#enderecoURLDaException">`PiccDevException`</a>
---

## detect(EDetectMode mode)
`PiccCardInfo detect(EDetectMode mode)`

Procure o cartão no modo especificado; depois de encontrá-lo, selecione-o e ative-o. Não são permitidos mais cartões na área de detecção.

**Parâmetros**
> mode - `EDetectMode`

**Retorna**
> `PiccCardInfo`

**Throws**
> <a href="#enderecoURLDaException">`PiccDevException`</a>
---

## cmdExchange(byte[] paucInData,int puiRecLen)
`byte[] cmdExchange(byte[] paucInData,int puiRecLen) throws PiccDevException()`

Interação dos dados APDU com cartão, dados são enviados via pauInData retornando dados de resposta do cartão

**Parâmetros**
> `paucInData` - Dados do comando paucInData a serem enviados
> `puiRecLen` -  tamanho do buffer de Dados do cartão recebido

**Retorna**
> `byte[]` - Dados do cartão recebido

**Throws**
> <a href="#enderecoURLDaException">`PiccDevException`</a>
---

## isoCommand(byte cid, byte[] send)
`byte[] isoCommand(byte cid, byte[] send)`

Envia os dados no formato APDU para o cartão no meio especificado e retorna dados de resposta.
O número do canal lógico.

**Parâmetros**
> cid - utilizado para especificar o número do canal lógico do cartão. O número é emitido pelo item de parâmetro CID de `detect()` seu intervalo de valores é de 0 a 14.
> O valor atual é 0.
> send - Dados de comando do cartão IC enviados (comando, lc, dados, le).
<a target="blank" href="https://www.google.com/search?-b-d&q=CID+card+number">Mais sobre CID Card Number ...</a>.

**Retorna**
> `(byte[] DataOut; byte SWA; byte SWB)` - Dados do cartão Chip

**Throws**
> <a href="#enderecoURLDaException">`PiccDevException`</a>
---

## isoCommandByApdu(byte cid, ApduSendInfo apduSendInfo)
`ApduRespInfo isoCommandByApdu(byte cid, ApduSendInfo apduSendInfo)`

Função de Operação do Cartão IC. Suporta os tipos de protocolos de transporte. ( T = 0, T = 1 )

**Parâmetros**
> cid - utilizado para especificar o número do canal lógico do cartão. O número é emitido pelo item de parâmetro CID de `detect()` seu intervalo de valores é de 0 a 14.
> O valor atual é 0.
> command
> CLA - Class Byte
> INS - Byte de Instrução
> P1 e P2 - Bytes de Parâmetro
> dataIn - Dados enviados ao cartão
> lc - Tamanho dos dados enviados
> le - Tamanho dos dados esperados como resposta										

**Retorna**
> `ApduRespInfo`

**Throws**
> <a href="#enderecoURLDaException">`PiccDevException`</a>
---

## m1Auth(EM1KeyType type, byte blkNo, byte[] pwd, byte[] serialNo)
`void m1Auth(EM1KeyType type, byte blkNo, byte[] pwd, byte[] serialNo)`

Ao verificar o acesso do cartão m1, leia e escreva a senha do bloco A ou B correspondente.

**Parâmetros**
> type - EM1KeyType
> blkNo - Número de bloco para especificar o acesso
> pwd  - Aponta para o buffer de senha enviado.
> serialNo  - Aponta para o buffer onde o número serial do cartão está armazenado. Armazena parte das informações do número serial retornadas pelo método `detect()`, ou seja SerialInfo+1

**Throws**
> <a href="#enderecoURLDaException">`PiccDevException`</a>
---

## m1Operate(EM1OperateType type, byte blkNo, byte[] blkValue, byte updateBlkNo)
`void m1Operate(EM1OperateType type, byte blkNo, byte[] blkValue, byte updateBlkNo)`

Recarregue ou Desvalorize a carteira do Cartão M1. E finalmente atualize a carteira principal ou a carteira de Backup. Execute operações de carregamento ou descarregamento no Bloco de Dados BlkNo designado do cartão M1 e atualize o valor depois para para outro bloco UpdateBlkNo designado.

Descrição:

> Se `BlkNo` e `UpdateBlkNo` forem iguais , se as operações `EM1OperateType.DECREMENT` E `EM1OperateType.INCREMENT` o número do bloco será incrementado.

> Se blkNo e UpdateBlkNo forem diferentes , se as operações `EM1OperateType.DECREMENT` E `EM1OperateType.INCREMENT` o número do bloco permanecerá inalterada e a quantidade de UpdateBlkNo será igual à quantidade de `BlkNo` para o aumento ou diminuição correspondente Se a operação `EM1OperateType.BACKUP` for executada, o `Value` não funcionará e a quantidade em `BlkNo` será armazenada em UpdateNo

> O número do bloco envolvido nessa função deve ser um bloco numérico e BlkNo e UpdateBlkNo devem estar no mesmo setor


**Parâmetros**
> type - EM1KeyType
> blkNo - Número de bloco para especificar o acesso
> blkValue - O buffer da quantidade de dinheiro para ser recarregada ou comprometida, a quantidade é em 4 bytes no total com primeiro byte em 0.
> updateBlkNo - Especifique o número do bloco no qual o resultado da operação será finalmente gravado. Os cartões M1 geralmente têm duas carteiras: a carteira principal e a carteira de backup. Para tratar erros anormais que ocorrem ao operar a carteira principal, os resultados da operação da carteira principal geralmente são gravados na carteira de backup.

**Throws**
> <a href="#enderecoURLDaException">`PiccDevException`</a>
---

## m1Read(byte b1kNo)
`byte[] m1Read(byte b1kNo)`

Leia o conteúdo do bloco especificado do cartão m1 (um total de 16 bytes).

**Parâmetros**
> blkNo - Número de bloco para especificar o acesso
> blkValue - Aponta para o buffer do conteúdo do bloco a ser acessado; o buffer deve ser alocado pelo menos 16 bytes

**Retorna**
> `byte[]` - Retorna o conteúdo do bloco especificado

**Throws**
> <a href="#enderecoURLDaException">`PiccDevException`</a>
---

## m1Write(byte blkNo, byte[] blkValue)
`void m1Write(byte blkNo, byte[] blkValue)`

Escreva o conteúdo especificado no bloco especificado do cartão m1 (um total de 16 bytes)

**Parâmetros**
> blkValue - aponta para o primeiro endereço do buffer aguardando o armazenamento do conteúdo do bloco; esse buffer deve ser alocado pelo menos 16 bytes.
> blkNo - Número de bloco para especificar o acesso

**Throws**
> <a href="#enderecoURLDaException">`PiccDevException`</a>
---

## PiccPara readParam()
`PiccPara readParam()`

Leia os parâmetros do leitor de cartão não conectado: 
	Essa interface é válida somente após a função open () e antes das funções PiccDetect () e piccInitFelica.
  Após a função open () ser chamada, todos os parâmetros serão restaurados para seus valores padrão.

**Retorna**
> `PiccPara`

**Throws**
> <a href="#enderecoURLDaException">`PiccDevException`</a>
---

## remove(EPiccRemoveMode mode, byte cid)
`void remove(EPiccRemoveMode mode, byte cid)`

De acordo com o modo especificado, envie um comando de desligamento para o cartão ou um comando de desativação ou redefina a operadora e determine se o cartão se afastou da área de detecção.

**Parâmetros**
> mode - EPiccRemoveMode
> cid - detect() O número do canal lógico do cartão retornado na chamada é atualmente 0

**Throws**
> <a href="#enderecoURLDaException">`PiccDevException`</a>
---