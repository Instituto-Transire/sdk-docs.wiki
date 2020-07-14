---
title: IPed
description: 
published: true
date: 2020-04-23T14:28:20.233Z
tags: 
editor: undefined
---

>  Em Andamento
{.is-warning}
# IPed
`public interface IPed`
>Descrição Básica da Interface

# Static Interfaces
`public interface IPed.IPedInputPinListener`
>Descrição Básica da Interface

# Interfaces Filhas
`public interface IPedKeyIsolation extends IPed`
>Descrição Básica da Interface

# Sumário de Métodos

Modificador e Tipo | Método | Descrição |
-----------|----------|-------|
`byte[]`    | `calcAes(byte keyIdx, byte[] initvector, byte[] dataIn, ECryptOperate operation, ECryptOpt option)` |Use o algoritmo AES para criptografar ou descriptografar. Apenas o tipo EPedType.INTERNAL é suportado.|
`byte[]`    | `calcDes(byte keyIndex, byte[] initvector, byte[] dataIn, byte mode)`   |Use TDK para executar a operação DES / TDES nos dados de comprimento DataInLen e use DES ou TDES de acordo com o comprimento da chave.|
`byte[]`    | `calcDes(byte keyIndex, byte[] datain, EPedDesMode mode)`   |Use TDK para executar a operação DES / TDES nos dados de comprimento DataInLen e use DES ou TDES de acordo com o comprimento da chave.|
`DUKPTResult`    | `calcDUKPTDes(byte groupIndex, byte keyVarType, byte[] iv, byte[] dataIn, EDUKPTDesMode mode)`   |Use a chave MAC do DUKPT ou a chave DES para criptografar ou descriptografar os dados no buffer de entrada. Apenas o tipo EPedType.INTERNAL é suportado.|
`void`    | `cancelInput()`   |Cancele a entrada quando PedGetPinBlock. Suporte aos tipos EPedType.INTERNAL, EPedType.EXTERNAL_TYPEC|
`void`    | `clearScreen()`   |Essa interface é usada apenas para teclado com senha externa|
`boolean`    | `erase()`   |Limpe todas as informações importantes no PED. Suporta apenas o tipo EPedType.INTERNAL|
`void`    | `getRSAkey()`   |Gere o par de chaves RSA e injete no PED. Suporta apenas o tipo EPedType.INTERNAL|
`SM2KeyPair`    | `genSM2KeyPair(int keyLenBit)`   |Gere um conjunto de pares de chaves SM2. Suporte aos tipos EPedType.INTERNAL, EPedType.EXTERNAL_TYPEA|
`byte[]`    | `getDUKPTKsn(byte groupIndex)`   |Leia o próximo KSN calculado. Apenas o tipo EPedType.INTERNAL é suportado|
`DUKPTResult`    | `getDUKPTPin(byte groupIndex, String expPinLen, byte[] dataIn, Boolean isByPass,String msg1, String msg2, int timeoutMs)`   |Digite o PIN no PED e faça com que a chave PIN da DUKPT calcule o PINBlock, aplicável apenas ao teclado com senha externa tipo c.|
`DUKPTResult`    | `getDUKPTPin(byte groupIndex, String expPinLen, byte[] dataIn, EDUKPTPinMode mode, int timeoutMs)`   |Digite o PIN no PED e faça com que a chave PIN da DUKPT calcule o PINBlock|
`DUKPTResult`    | `getDUPKTMac(byte groupIndex, byte[] dataIn, EDUKPTMacMode mode)`   |Use a tecla MAC do DUKPT para calcular o MAC. Suporte|
`byte[]`    | `getKCV(EPedKeyType type, byte keyIndex, byte checkMode, byte[] checkBuf)`   |Obtenha o valor KCV da chave para ambas as partes do diálogo para verificar a chave, criptografar um dado com a chave e o algoritmo especificados e retornar parte do texto cifrado dos dados. Apenas o tipo EPedType.INTERNAL é suportado.|
`int`    | ` 	getKeyBoardType()`   |Obtenha o tipo de teclado com senha para inserir o PIN. Apenas o tipo EPedType.INTERNAL é suportado.|
`byte[]`    | `getMac(byte keyIndex, byte[] dataIn, EPedMacMode mode)`   |Use a chave MAC especificada por KeyIdx para executar a operação MAC no algoritmo especificado por Mode no DataIn|
`byte[]`    | `getMacSM(byte keyIdx, byte[] initVector, byte[] input, byte mode)`|O algoritmo SM4 é usado para calcular o MAC. Suporte os tipos `EPedType.INTERNAL`, `EPedType.EXTERNAL_TYPEA.`|
`byte[]`    | `getPinBlock(byte keyIndex, java.lang.String expPinLen, byte[] dataIn, byte mode, int timeoutMs)`   |Descrição Simples de Funcionamento|
`byte[]`    | `getPinBlock(byte keyIdx,String expPinLen, byte[] dataIn, byte mode, int timeoutMs, int controlTime)`   |Descrição Simples de Funcionamento|
`byte[]`    | `getPinBlock(byte keyIdx, java.lang.String expPinLen, byte[] dataIn, byte mode, int timeoutMs, int controlTime)`   |Descrição Simples de Funcionamento|
`byte[]`    | `getPinBlockSM4(byte keyIndex, java.lang.String expPinLen, byte[] dataIn, EPinBlockMode mode, int timeoutMs)`   |Descrição Simples de Funcionamento|
`String`    | `getSN()`   |Descrição Simples de Funcionamento|
`String`    | `getVersion()`   |Descrição Simples de Funcionamento|
`byte[]`    | `idKeyCalc(byte keyId, byte[] initvector, byte[] dataIn, EIdKeycCalcMode mode)`   |Descrição Simples de Funcionamento|
`void`    | ` 	incDUKPTKsn(byte groupIndex)`   |Descrição Simples de Funcionamento|
`String`    | `inputStr(byte mode, byte min, byte max, int timeoutMs)`   |Descrição Simples de Funcionamento|
`RSAKeyInfo`    | `readRSAKey(byte rsaKeyIndex)`   |Descrição Simples de Funcionamento|
`RSARecoverInfo`    | `RSARecover(byte rsaKeyIndex, byte[] dataIn)`   |Descrição Simples de Funcionamento|
`void`    | `setAmount(java.lang.String amount)`   |Descrição Simples de Funcionamento|
`void`    | `setExMode(int exMode)`   |Descrição Simples de Funcionamento|
`void`    | `setFunctionKey(byte ucKey)`   |Descrição Simples de Funcionamento|
`void`    | `setFunctionKey(EFuncKeyMode mode)`   |Descrição Simples de Funcionamento|
`void`    | `setInputPinListener(IPed.IPedInputPinListener listener)`   |Descrição Simples de Funcionamento|
`void`    | `setIntervalTime(int tpkIntervalTimeMs, int takIntervalTimeMs)`   |Descrição Simples de Funcionamento|
`byte[]`    | `setKeyBoardLayout(boolean isOnce, java.util.LinkedHashMap<View,java.lang.String> keyboardInputs)`   |Descrição Simples de Funcionamento|
`byte[]`    | `setKeyBoardLayout(boolean isOnce, java.lang.String layoutInfo)`   |Descrição Simples de Funcionamento|
`void`    | `setKeyboardLayoutLandscape(boolean landscape)`   |Descrição Simples de Funcionamento|
`void`    | `setKeyboardRandom(boolean random)`   |Descrição Simples de Funcionamento|
`void`    | `setKeyBoardType(int type)`   |Descrição Simples de Funcionamento|
`void`    | `setPort(EUartPort port)`   |Descrição Simples de Funcionamento|
`void`    | `showInputBox(boolean flag, java.lang.String title)`   |Descrição Simples de Funcionamento|
`void`    | `showStr(byte x, byte y, java.lang.String str)`   |Descrição Simples de Funcionamento|
`byte[]`    | `SM2Recover(byte keyIdx, byte[] input, ECryptOperate operation)`   |Descrição Simples de Funcionamento|
`byte[]`    | `SM2Sign(byte pubKeyIdx, byte pvtKeyIdx, byte[] uid, byte[] input)`   |Descrição Simples de Funcionamento|
`void`    | `SM2Verify(byte pubKeyIdx, byte[] uid, byte[] input, byte[] signature)`   |Descrição Simples de Funcionamento|
`byte[]`    | `SM3(byte[] input, byte mode)`   |Descrição Simples de Funcionamento|
`byte[]`    | `SM4(byte keyIdx, byte[] initVector, byte[] input, ECryptOperate operation, ECryptOpt option)`   |Descrição Simples de Funcionamento|
`byte[]`    | `verifyCipherPin(byte slot, java.lang.String expPinLen, RSAPinKey rsaPinKey, byte mode, int timeout)`   |Descrição Simples de Funcionamento|
`byte[]`    | `verifyCipherPin(byte slot, java.lang.String expPinLen, RSAPinKey rsaPinKey, byte mode, int timeoutMs, int controlTime)`   |Descrição Simples de Funcionamento|
`byte[]`    | `verifyPlainPin(byte slot, java.lang.String expPinLen, byte mode, int timeoutMs)`   |Descrição Simples de Funcionamento|
`byte[]`    | `verifyPlainPin(byte slot, java.lang.String expPinLen, byte mode, int timeoutMs, int controlTime)`   |Descrição Simples de Funcionamento|
`void`    | `writeAesKey(EPedKeyType srcKeyType, byte srcKeyIndex, byte destkeyIndex, byte[] destKeyValue, EAesCheckMode checkMode, byte[] checkBuf)`   |Descrição Simples de Funcionamento|
`void`    | `writeKey(EPedKeyType srcKeyType, byte srcKeyIndex, EPedKeyType destKeyType, byte destkeyIndex, byte[] destKeyValue, ECheckMode checkMode, byte[] checkBuf)`   |Descrição Simples de Funcionamento|
`void`    | `writeKeyVar(EPedKeyType type, byte srcKeyIndex, byte destKeyIndex, byte[] xorData, ECheckMode checkMode, byte[] checkBuf)`   |Descrição Simples de Funcionamento|
`void`    | `writeRSAKey(byte rsaKeyIndex, RSAKeyInfo info)`   |Descrição Simples de Funcionamento|
|`void`|`writeSM2CipherKey(EPedKeyType srcKeyType, byte srcKeyIdx, EPedKeyType dstKeyType, byte dstKeyIdx, byte[] keyValue)`|Descrição Simples de Funcionamento|
|`void`|`writeSM2Key(byte keyIdx, EPedKeyType keyType, byte[] keyValue)`|Descrição Simples de Funcionamento|
|`void`|`writeTIK(byte groupIndex, byte srcKeyIndex, byte[] keyValue, byte[] ksn, ECheckMode checkMode, byte[] checkBuf)`|Descrição Simples de Funcionamento|
|`void`|`writeTIK(byte kbpkType, byte kbpkIndex, byte groupIndex, byte[] TR31keyBlock)`|Descrição Simples de Funcionamento|

## calcAes
`byte[] calcAes(byte keyIdx,byte[] initvector,byte[] dataIn,ECryptOperate operation,ECryptOpt option)`

Usa o algoritmo AES para criptografar ou descriptografar.E EPedType.INTERNAL apenas é suportado.

**Parâmetros**
>`byte` - `keyIdx` - Índice de chave AES: 1 ~ 40

>`byte[] initvector` - Modo BCE: o vetor init é nulo. Modo CBC: vetor init, 16 bytes.

>`byte[]` - `dataIn` - Dados de entrada a serem criptografados ou descriptografados. Comprimento máximo <= 1024, e esse é um múltiplo de 16.

>`ECryptOperate` - `operation` - 
ECryptOperate.ENCRYPT
ECryptOperate.DECRYPT

>`ECryptOpt` - `option` - 
ECryptOpt.ECB
ECryptOpt.CBC
ECryptOpt.OFB

**Retorno**
>`Dados criptografados ou descriptografados.`

**Throws**
>`PedDevException`



## calcDes
`byte[] calcDes(byte keyIndex,byte[] datain,EPedDesMode mode)`  

Para usar o TDK criptografar ou descriptografar dados pelo DES / TDES, o suporte ao DES ou TDES depende do tamanho da chave.EpEditType.INTERNAL, EPedType.EXTERNAL_TYPEA é suportado.

**Parâmetros**
>`byte` - `keyIndex` - keyIndex- [1 ~ 100] índice TDK

>`byte[]` - `datain` - Os dados a serem calculados.O comprimento dos dados <= 8k bytes, deve ser divisível por 8 bytes.

>`EPedDesMode` - `mode` 

**Retorno**

>`Os dados após o cálculo`

**Throws**
>`PedDevException`

## calcDes
`byte[] calcDes(byte keyIndex,byte[] initvector,byte[] dataIn,byte mode)`


Para usar o TDK criptografar ou descriptografar dados pelo DES / TDES, o suporte ao DES ou TDES depende do tamanho da chave.EpEditType.INTERNAL, EPedType.EXTERNAL_TYPEA é suportado.

**Parâmetros**
>`byte` - `keyIndex` - [1 ~ 100] índice TDK

>`byte[]` - `initvector` - Modo BCE: vetor init é nulo. Modo CBC: vetor init, 8 bytes.
dataIn - os dados a serem calculados.O comprimento dos dados <= 8k bytes, deve ser divisível por 8 bytes

>`byte[]` - `dataIn` - Os dados a serem calculados.O comprimento dos dados <= 8k bytes, deve ser divisível por 8 bytes

>`byte` - `mode` - 
0: DECRYPT#ECB
1: ENCRYPT#ECB
2: DECRYPT#CBC
3: ENCRYPT#CBC

**Retorno**
>`Os dados após o cálculo.`

**Throws**
>`PedDevException`

## calcDUKPTDes
`DUKPTResult calcDUKPTDes(byte groupIndex,byte keyVarType,byte[] iv,byte[] dataIn,EDUKPTDesMode mode)`

Usa a chave MAC ou a chave DES do DUKPT para criptografar ou descriptografar os dados no buffer de entrada.EpedType.INTERNAL apenas é suportado.

**Parâmetros**
>`byte` - `groupIndex` - [1 ~ 40] ID do grupo DUKPT

>`byte` - `keyVarType` -
0x00, use a chave MAC de solicitação e resposta.
0x01, use a operação da tecla DUKPT DES.
0x02, use a chave PIN DUKPT para fazer a criptografia do BCE (não é possível descriptografar).

>`byte[]` - `iv` - Vetor de inicialização de 8 bytes, usado para criptografia ou descriptografia CBC. Se definido como NULL, ele usará "\ x00 \ x00 \ x00 \ x00 \ x00 \ x00 \ x00 \ x00 \ x00" como vetor de inicialização por padrão.

>`byte[]` - `dataIn` - Aponte para os dados que precisam ser calculados.Comprimento de dados menor ou igual a 8192, é divisível por 8.

>`EDUKPTDesMode` - `mode` - EDUKPTDesMode

**Retorno**
>`DUKPTResult`

**Throws**
>`PedDevException`

## cancelInput
`void cancelInput()`

Cancela a entrada quando o PedGetPinBlock EPedType. INTERNAL, EPedType.EXTERNAL_TYPEC for suportado.

**Throws**
>`PedDevException`

## clearScreen
`void clearScreen()`

Essa interface só pode ser usada para teclado PIN externo.

**Throws**
>`PedDevException`

## erase
`boolean erase()`

Limpa todas as informações principais do PED.EpedType. INTERNO apenas com suporte.

**Retorno**
>`true` - Limpo com secesso
>`false` - Falha na limpeza

**Throws**
>`PedDevException`

## genRASKey
`void genRSAKey(byte pvtKeyIdx,byte pubKeyIdx,short modLenBit,byte pubExpType)`

Gera pares de chaves RSA e injete no PED.EpedType.INTERNAL apenas é suportado.

**Parâmetros**
>`byte` - `pvtKeyIdx` - Índice de chave privada 1-10

>`byte` - `pubKeyIdx` - Índice de chave pública 1-10

>`short` - `modLenBit` - Módulo len, suporte 512, 1024, 2048.

>`byte` - `pubExpType` - Tipo de expoente público: 0: 3 1: 65537

**Throws**
>`PedDevException`

## genSM2KeyPair
`SM2KeyPair genSM2KeyPair(int keyLenBit)`

Gera um par de chaves SM2.EPedType.INTERNAL, EPedType.EXTERNAL_TYPEA é suportado.

**Parâmetros**
>`int` - `keyLenBit`  - Bits de chave privada, suportam apenas 256 bits.

**Retorno**
>`SM2KeyPair`

**Throws**
>`PedDevException`

## getDUKPTKsn 
`byte[] getDUKPTKsn(byte groupIndex)`

Lê o KSN que será calculado na próxima vez, apenas o EPedType.INTERNO é suportado.

**Parâmetros**
>`byte` - `groupIndex` - [1 ~ 40] ID do índice do grupo DUKPT

**Retorno**
>`KSN para a próxima vez.`

**Throws**
>`PedDevException`

## getDUKPTPin
`DUKPTResult getDUKPTPin(byte groupIndex,String expPinLen,byte[] dataIn,Boolean isByPass,String msg1,String msg2,int timeoutMs)`


PINBlock Insira o PIN no PED e use a tecla PIN do DUKPT para calcular o PINBlock.Somente para o pinpad externo tipo c.

**Parâmetros**
>`byte` - `groupIndex` - [1 ~ 40] ID do grupo de chaves DUKPT, 0,1,2

>`String` - `expPinLen` - Enumeração de 4 a 12. A seqüência de caracteres de senha com comprimento legal. O aplicativo enumera todos os comprimentos possíveis de PIN. "," Será usado para separar cada número de comprimento.

>`byte[]` - `dataIn` - dataIn é o número da conta principal de 16 bytes após a mudança.

>`Boolean` - `isByPass` -  true: significa que nenhum PIN é necessário e pressione "Enter" para retornar.

>`int` - `timeoutMs` - 

O tempo limite da entrada do PIN [unidade: ms] O máximo é 300000ms.

0: Sem tempo limite, sem controle de tempo limite para PED.

**Retorno**
`DUKPTResult DUKPTResult`

**Throws**
>`Exceptions`
>`PedDevException`

## getKeyBoardType
`int getKeyBoardType()`

Obtém o tipo de teclado para a entrada do PIN.E EPedType.INTERNAL apenas é suportado.

**Retorno**
>`0: Abra a entrada do teclado físico e do teclado virtual simultaneamente.`
>`1: Somente a entrada física do teclado está ativada.`
>`2: Abrir apenas a entrada do teclado virtual.`

**Throws**
>`PedDevException`

## getMacSM
`byte[] getMacSM(byte keyIdx,byte[] initVector,byte[] input,byte mode)`


Usa o algoritmo SM4 para calcular o MAC.É suportado EPedType.INTERNAL, EPedType.EXTERNAL_TYPEA.

**Parâmetros**
>`byte` - `keyIdx` - Índice SM4_TAK: 1 ~ 100

>`byte[]` - `initVector` - Vetor init, 16 bytes.

>`byte[]` - `input` - Dados de entrada.

>`byte` - `mode` - 0x00: use o algoritmo CBC SM4 e o MAC possui 16 bytes 0x01: use o algoritmo SM3 e o MAC possui 32 bytes.

**Retorno**
>`MAC`

**Throws**
>`PedDevException`

## getPinBlock
`byte[] getPinBlock(byte keyIndex,String expPinLen,byte[] dataIn,byte mode,int timeoutMs)`


Digitalize a entrada do PIN do teclado e emita o bloco de dados criptografados do PIN BLOCK em um horário específico.E EPedType.INTERNAL apenas é compatível.

**Parâmetros**
>`byte` - `keyIndex` - [1 ~ 100] índice TPK

>`String` - `expPinLen` - Enumeração de 0 a 12. A senha de digitação com comprimento legal. O aplicativo enumera todos os comprimentos possíveis de PIN. "," Será usado para separar cada número de comprimento. Se nenhum PIN ou 4 ou 6 dígitos do PIN forem permitidos, a string será definida como "0,4,6". 0 significa que nenhum PIN é necessário e pressionar "Enter" retornará.

Quando mode = 0x05, deve ser "5"

>`byte[]` - `dataIn` - 

Quando mode = 0x00, DataIn é o número da conta principal de 16 bytes após a mudança.
Quando mode = 0x01, parâmetros de entrada para participação na formatação PinBlock, dados de 8 bytes (consulte a norma ISO9564, esses dados podem ser número aleatório, número de série da transação ou registro de data e hora, etc.)
Quando mode = 0x02, DataIn é o número da conta principal de 16 bytes após a mudança.O DataIn + 16 aponta para os dados de 8 bytes que participaram da formatação PinBlock (consulte a norma ISO9564, esses dados podem ser número aleatório, número de série da transação ou registro de data e hora, etc. Mas os 4 bits mais altos e os 4 bits mais baixos de cada byte devem estar entre 0xA ~ 0xF. Portanto, se o Mode = 0x02, o nível inferior fará essa verificação dos dados de 8 bytes, retornará um erro se não atende ao requisito.).
Quando mode = 0x03, dataIn é ISN [6 bytes, código ASCII]
Quando Mode = 0x05, o DataIn contém a conta do cartão e os dados do CCS.O formato é PANlen (1 bytes) + CCSlen (1 bytes) + PAN (PANlen byte) + CCS (CCSlen byte) .NÃO PAN é uma conta do cartão (código ASCII ), o atual PANlen limitado deve ser 18, CCSlen deve ser 0 ou 8, CCS é o formato de código ASCII.

>`byte` - `mode` - Formato PIN BLOCK
0x00: ISO9564_0
0x01: ISO9564_1
0x02: ISO9564_3
0x03: Formato HK EPS -EPS PINBLOCK
0x04: reservado
0x05: modo especial Itália

>`int` - `timeoutMs` - 
O tempo limite da entrada do PIN [unidade: ms] O máximo é 300000ms.

0: Sem tempo limite, sem controle de tempo limite para PED.

**Retorno**
>`Retorne a matriz de bytes pinBlock, se ignorada, retorne NULL.`

**Throws**
PedDevException

## getPinBlock
`byte[] getPinBlock(byte keyIdx,String expPinLen,byte[] dataIn,byte mode,int timeoutMs,int controlTime)`

Digitaliza a entrada do PIN do teclado e emita o bloco de dados criptografados do PIN BLOCK em um horário específico.E EPedType. INTERNO apenas é compatível.

**Parâmetros**
>`byte` - `keyIdx` - [1 ~ 100] índice TPK

>`String` - `expPinLen` - Enumeração de 0 a 12. A senha de digitação com comprimento legal. O aplicativo enumera todos os comprimentos possíveis de PIN. "," Será usado para separar cada número de comprimento. Se nenhum PIN ou 4 ou 6 dígitos do PIN forem permitidos, a string será definida como "0,4,6". 0 significa que nenhum PIN é necessário e pressionar "Enter" retornará.


Quando mode = 0x05, deve ser "5"

>`byte[]` - `dataIn` - 


Quando mode = 0x00, DataIn é o número da conta principal de 16 bytes após a mudança.
Quando mode = 0x01, parâmetros de entrada para participação na formatação PinBlock, dados de 8 bytes (consulte a norma ISO9564, esses dados podem ser número aleatório, número de série da transação ou registro de data e hora, etc.)
Quando mode = 0x02, DataIn é o número da conta principal de 16 bytes após a mudança.O DataIn + 16 aponta para os dados de 8 bytes que participaram da formatação PinBlock (consulte a norma ISO9564, esses dados podem ser número aleatório, número de série da transação ou registro de data e hora, etc. Mas os 4 bits mais altos e os 4 bits mais baixos de cada byte devem estar entre 0xA ~ 0xF. Portanto, se o Mode = 0x02, o nível inferior fará essa verificação dos dados de 8 bytes, retornará um erro se não atende ao requisito.).
Quando mode = 0x03, dataIn é ISN [6 bytes, código ASCII]
Quando Mode = 0x05, o DataIn contém a conta do cartão e os dados do CCS.O formato é PANlen (1 bytes) + CCSlen (1 bytes) + PAN (PANlen byte) + CCS (CCSlen byte) .NÃO PAN é uma conta do cartão (código ASCII ), o atual PANlen limitado deve ser 18, CCSlen deve ser 0 ou 8, CCS é o formato de código ASCII.

>`byte` - `mode` -Formato PIN BLOCK:


0x00: ISO9564_0
0x01: ISO9564_1
0x02: ISO9564_3
0x03: Formato HK EPS -EPS PINBLOCK
0x04: reservado
0x05: modo especial Itália

>`int` - `timeoutMs` -O tempo limite da entrada do PIN [unidade: ms] O máximo é 300000ms.
0: Sem tempo limite, sem controle de tempo limite para PED.

>`int` - `controlTime` - O tempo limite para aguardar a segunda chave e as subsequentes em milissegundos (30 segundos por mais de 30 segundos).

**Retorno**
>`Retorne a matriz de bytes pinBlock, se ignorada, retorne NULL.`

**Throws**
>`PedDevException`

## getPinBlock 
`byte[] getPinBlock(byte keyIndex,String expPinLen,byte[] dataIn,EPinBlockMode mode,int timeoutMs)`

Digitaliza a entrada do PIN do teclado e produza o bloco de dados criptografados do PIN BLOCK em um horário específico.EPedType.INTERNO, EPedType.EXTERNAL_TYPEA é suportado.

**Parâmetros**
>`byte` - `keyIndex` - [1 ~ 100] índice TPK.

>`String` - `expPinLen` - Enumeração de 0 a 12. A senha de digitação com comprimento legal. O aplicativo enumera todos os comprimentos possíveis de PIN. "," Será usado para separar cada número de comprimento. Se nenhum PIN ou 4 ou 6 dígitos do PIN forem permitidos, a string será definida como "0,4,6". 0 significa que nenhum PIN é necessário e pressionar "Enter" retornará.

>`byte[]` - `dataIn` -

Quando mode = ISO9564_0, DataIn é o número da conta principal de 16 bytes após a mudança.
Quando mode = ISO9564_1, parâmetros de entrada para participação na formatação PinBlock, dados de 8 bytes (consulte o padrão ISO9564, esses dados podem ser número aleatório, número de série da transação ou registro de data e hora, etc.)
Quando mode = ISO9564_3, DataIn é o número da conta principal de 16 bytes após a mudança.O DataIn + 16 aponta para os dados de 8 bytes que participaram da formatação PinBlock (consulte a norma ISO9564, esses dados podem ser número aleatório, o número de série da transação ou registro de data e hora, etc. Mas os 4 bits mais altos e os 4 bits mais baixos de cada byte devem estar entre 0xA ~ 0xF. Portanto, se o Mode = 0x02, o nível inferior fará essa verificação para os dados de 8 bytes, retornará um erro se não atende ao requisito.).
Quando mode = HKEPS, dataIn é ISN [6 bytes, código ASCII]

>`EPinBlockMode` - `mode` - 
Formato EPinBlockMode PIN BLOCK
ISO9564_0
ISO9564_1
ISO9564_3
Formato HKEPS -EPS PINBLOCK

>`int` - `timeoutMs` - 
O tempo limite da entrada do PIN [unidade: ms] O máximo é 300000ms.

0: Sem tempo limite, sem controle de tempo limite para PED.

**Retorno**
>`Retorne a matriz de bytes pinBlock, se ignorada, retorne NULL.`

**Throws**
>`PedDevException`

## getPinBlockSM4
`byte[] getPinBlockSM4(byte keyIndex,String expPinLen,byte[] dataIn,EPinBlockMode mode,int timeoutMs)`
        
Digitaliza a entrada do PIN do teclado e faça a saída do PIN BLOCK usando SM4_TPK.E compatível com EPedType.INTERNO, EPedType.EXTERNAL_TYPEA.        

**Parâetros**
>`byte` - `keyIndex` - [1 ~ 100] índice SM4_TPK

>`String` - `expPinLen` - Enumeração de 0 a 12 O aplicativo enumera todos os comprimentos possíveis de PIN. ',' Será usado para separar cada número de comprimento. Se nenhum PIN ou 4 ou 6 dígitos do PIN forem permitidos, a sequência será definida como '0, 4,6 '. 0 significa que nenhum PIN é necessário e pressionar' Enter 'retornará.

>`byte[]` - `dataIn` - Se Mode = 0x00, DataIn é o PAN de 16 bytes após a mudança.

>`EPinBlockMode` - `mode` - EPinBlockMode formato PIN BLOCK formato ISO9564 0.

>`int timeoutMs` - The timeout of PIN entry [ms, Input] Maximum is 300000Ms.

**Retorno**
>`16bytes PINBlock`

**Throws**
>`PedDevException`

## getSN
`String getSN()`

Obtém número de série externo Ped. EPedType.EXTERNAL_TYPEA, EPedType.EXTERNAL_TYPEC é suportado.

**Retorno**
>`Número de série`

**Throws**
>`PedDevException`

## idKeyCalc
`byte[] idKeyCalc(byte keyId,byte[] initvector,byte[] dataIn,EIdKeycCalcMode mode)`


Usa o IdKey para criptografar informações de identidade.E EPedType. INTERNO apenas é suportado.

**Parâmetros**
>`byte` - `keyId` - 1 (apenas suporte 1 agora)

>`byte[]` - `initvector` - Modo BCE: o vetor init é nulo; Modo CBC: vetor init, 16 bytes.

>`byte[]` - `dataIn` - Para criptografar ou descriptografar os dados recebidos, um comprimento máximo de 1024, um múltiplo de 16.

>`EIdKeycCalcMode` - `mode` - EIdKeycCalcMode

**Retorno**
>`Criptografar resultado`

**Throws**
>`PedDevException`

## incDUKPTKsn
`void incDUKPTKsn(byte groupIndex)`

Adicione 1 ao KSN, cada KSN corresponde à chave DUKPT, que pode ser usada no máximo 256 vezes.E EPedType.INTERNO apenas é suportado.

**Parâmetros**
`groupIndex- [1 ~ 40] ID do grupo DUKPT`

**Throws**
>`PedDevException`

## inputStr
`String inputStr(byte mode,byte min,byte max,int timeoutMs)`

Essa interface deve ser usada apenas para a sequência de caracteres do tipo PIN pad externo com duração especificada dentro do tempo limite.

>`byte` - `mode` - Código simples de 0x00-show, código 0x01-show *

>`byte` - `min` - Comprimento mínimo para digitar string.

>`byte` - `max` - Comprimento máximo para digitar string.

>`int` - `timeoutMs` - Tempo limite [ms], o tempo limite máximo é de 10 segundos.

**Retorno**
`Sequência digitada`

**Throws**
>`PedDevException`

## readRSAKey
`RSAKeyInfo readRSAKey(byte rsaKeyIndex)`

Lê a chave pública rsa. Somente Interno é suportado.

**Parâmetros**
>`byte` - `rsaKeyIndex` - Índice de chave pública RSA [1-10]

**Retorno**
>`RSAKeyInfo`

**Throws**
>`PedDevException`


## RSARecover
`RSARecoverInfo RSARecover(byte rsaKeyIndex,byte[] dataIn)`

Utilizando a chave RSA armazenada no PED para executar a operação de dados RSA, somente o EPedType.Somente Interno é suportado.

**Parâmetros**
>`byte` - `rsaKeyIndex` - Índice de chave [1 ~ 10]

>`byte[]` - `dataIn` - Os dados criptografados / descriptografados, que têm o mesmo comprimento que o módulo.

**Retorno**
>`RSARecoverInfo`

**Throws**
>`PedDevException`


## setAmount
`void setAmount(String amount)`

Define a quantidade de texto ao inserir pino (apenas para UMS). Somente Interno é suportado.

**Parâmetros**
>`String` - `amount` - Quantidade de consumo precisa ser mostrada

**Throws**
>`PedDevException`

## setExMode
`void setExMode(int exMode)`

Essa interface deve ser usada apenas para o PIN externo. Use para fazer o download da chave principal e da chave de trabalho.E EPedType.EXTERNAL_TYPEA apenas é suportado.

**Parâmetros**
>`int` - `exMode` - Ao chamar writeKey, se a chave de download for a principal ou a DES, então:

mode = 0x01 -DES chave de 8 bytes
mode = chave 0x03 -3DES de 16 bytes
mode = chave 0x07 -3DES de 24 bytes

Quando chamada writeKey, se a chave de download for chave de trabalho (TPK, TAK), especifique o modo de computação final gerado:
0x01-- criptografia DES 0x81-- descriptografia DES. MKeyID e WKeyID são DES / chave de 8 bytes
0x03-- criptografia 3DES 0x83-- descriptografia 3DES 0xb1-- descriptografia 3DES MKeyID é 3DES / chave de 16 bytes, WKeyID é DES / chave de 8 bytes
0x07-- criptografia 3DES 0x87-- descriptografia 3DES MKeyID é 3DES / chave de 24 bytes, WKeyID é DES / chave de 8 bytes.
0x33-- criptografia 3DES 0xb3-- descriptografia 3DES. MKeyID e WKeyID são 3DES / chave de 16 bytes
0x71-- criptografia 3DES 0xf1-- descriptografia 3DES. MKeyID é 3DES / chave de 24 bytes, WKeyID é DES / chave de 8 bytes
0x73-- criptografia 3DES 0xf3-- descriptografia 3DES. MKeyID é 3DES / chave de 24 bytes, WKeyID é 3DES / chave de 16 bytes
0x77-- criptografia 3DES 0xf7-- descriptografia 3DES. MKeyID e WKeyID são 3DES / chave de 24 bytes

Quando chamado getPinBlock, para o padrão ANSI X3.92
0x02: chave de 8 bytes
0x32: chave de 16 bytes
0x72: chave de 24 bytes

Quando chamado getMac, especifique PedMacMode e exMode. Se mode = PedMacMode # MODE_00, exMode valor da seguinte maneira:
Criptografia 0x01 -DES [8 bytes]
Criptografia 0x03 -3DES [16 bytes]
Criptografia 0x07 -3DES [24 bytes]

Se mode = PedMacMode # MODE_02, exMode valor da seguinte maneira:
0x13: criptografia 3DES [16 bytes]
0x17: criptografia 3DES [24 bytes]

Se mode = PedMacMode # MODE_01, exMode valor da seguinte maneira:
Criptografia 0x01 -DES [8 bytes]
Criptografia 0x03 -3DES [16 bytes]
Criptografia 0x07 -3DES [24 bytes]

Quando chamado calDes, especifique o valor exMode, da seguinte maneira:
mode = criptografia 0x01 -DES
mode = criptografia 0x03 -3DES [16 bytes]
mode = 0x81 -DES descriptografia [Não esta opção para EPS]
mode = descriptografia 0x83 -3DES [Não existe esta opção para EPS]
mode = criptografia 0x07 -3DES [24 bytes]
mode = descriptografia 0x87 -3DES [24 bytes]

## setFunctionKey
`void setFunctionKey(byte ucKey)`

A função de definir algumas teclas de função Depois que o PED é ligado, a função padrão da tecla CLEAR é pressionar a tecla CLEAR para apagar o PIN recebido quando o titular do cartão digita o PIN. Essa função pode ser usada para definir diferentes funções do Tecla CLEAR Apenas EPedType. Somente Interno é suportado.

**Parâmetros**
>`byte` - `ucKey` - 

Quando ucKey é 0x00, significa que o PED sai do estado da senha de entrada e retorna para PED_RET_ERR_INPUT_CLEAR quando o PIN de entrada está vazio ou não digita o PIN com a tecla CLEAR.

Quando ucKey é 0x01, quando a função é chamada, a interface (PedGetPinBlock, PedGetPinDukpt, PedVerifyPlainPin, PedVerifyCipherPin) da entrada de senha é pressionada pela tecla CLEAR no processo de PIN de entrada e o PIN final é removido um a um. o PIN inserido é esvaziado, a função PIN de entrada não é encerrada.

Quando ucKey é 0x02, significa que a entrada ATM4 tem permissão para finalizar a entrada PIN, o que é inválido para a máquina sem a chave ATM.

Quando ucKey é 0x03, significa que a entrada do PIN pode pressionar a tecla de função, que é inválida para a tecla livre FN.

Quando ucKey é 0x04, significa pressionar CLEAR quando o PIN não é inserido, o PED sai do estado de entrada da senha e retorna PED_RET_ERR_INPUT_CLEAR; quando houver entrada de PIN, pressione a tecla CLEAR para limpar o último PIN um por um e quando toda a entrada do PIN for esvaziado, não sai da função PIN de entrada.

Quando ucKey é 0x05, significa pressionar CLEAR quando o PIN não é inserido, o PED sai do estado da senha e retorna para PED_RET_ERR_INPUT_CLEAR; quando houver entrada de PIN, pressionar a tecla CLEAR limpa todos os PINs de entrada de uma só vez e pressionar a tecla CLEAR quando todas as entradas Os PINs são esvaziados e não saem da função PIN de entrada.

Quando ucKey é 0xff, significa restaurar a função padrão da tecla de função.

**Throws**
>`PedDevException`

## setFunctionKey
`void setFunctionKey(EFuncKeyMode mode)`


Configuração de algumas funções da tecla de função Quando o PED está ligado, a função padrão do botão CLEAR é quando o titular do cartão está digitando o PIN, pressionar o botão CLEAR pode limpar o PIN de entrada. É permitido definir funções diferentes para o botão CLEAR usando este botão. Apenas EPedType. Somente interno é suportado.

**Parâmetros**
>`EFuncKeyMode` - `mode`

**Throws**
>`PedDevException`


## setInputPinListener

`void setInputPinListener(IPed.IPedInputPinListener listener)`

Define *listener*, ped.EpedType.INTERNAL apenas é suportado.

**Parâmetros**

>`IPed.IPedInputPinListener` - `listener`

## writeKey

`void writeKey(EPedKeyType srcKeyType,byte srcKeyIndex,EPedKeyType destKeyType,byte destkeyIndex,byte[] destKeyValue,ECheckMode checkMode,byte[] checkBuf)`

A gravação em uma tecla inclui a gravação e divergências de TLK, TMK e TWK e use o KCV para verificar a correção da tecla.
Ao escrever PED_TLK, o PED formatará, limpará toda a chave que foi baixada e, em seguida, escreverá na PED_TLK. Escrever o texto sem formatação em uma chave, quando scrKeyIndex = 0, precisará chamar a função setExMode setExMode (int) para pad externo. Escreve apenas a chave principal e a chave DES do texto sem formatação, e não será verificado ao fazer o download do criptografado TPK e TAK.É compatível com EPedType.INTERNAL, EPedType.EXTERNAL_TYPEA.

**Parâmetros**

>`EPedKeyType` - `srcKeyType`

#### Tipo de Chave de Origem

TLK - Terminal Loading Key
TMK - Terminal Master Key
TPK -Transaction PIN Key
TAK -Transaction Mac Key
TDK -Terminal Des Key

>`byte` - `srcKeyIndex`

#### Índice da Chave de Origem

quando srcKeyType = TLK, srcKeyIndex = 1
quando srcKeyType = TMK / SM4_TMK / TPK / SM4_TPK / TAK / SM4_TAK / TDK / SM4_TDK, srcKeyIndex = [1 ~ 100]

>`EPedKeyType` - `destKeyType`

#### Tipo de chave de destino

Referência srcKeyType writeKey (com.pax.dal.entity.EPedKeyType, byte, com.pax.dal.entity.EPedKeyType, byte, byte [], com.pax.dal.entity.ECheckMode, byte [])

>`byte - destkeyIndex`

#### Índice da Chave de Destino

Referência srcKeyIndex writeKey(com.pax.dal.entity.EPedKeyType, byte, com.pax.dal.entity.EPedKeyType, byte, byte[], com.pax.dal.entity.ECheckMode, byte[])

>`byte[]` -  `destKeyValue` - Criptografia ou texto sem formatação

>`ECheckMode` - `checkMode`

#### Modo de verificação


Quando checkMode = KCV_NONE - Sem verificação
Quando checkMode = KCV_ENCRYPT_0 - Execute a criptografia DES / TDES em 8 bytes 0x00 e use os primeiros 4 bytes como KCV.
Quando checkMode = KCV_ENCRYPT_FIX_DATA -Execute a verificação de paridade primeiro, execute a criptografia DES / TDES em 8 bytes - \ x12 \ x34 \ x56 \ x78 \ x90 \ x12 \ x34 \ x56 e use os primeiros 4 bytes como KCV.
Quando iCheckMode = KCV_MAC_INPUT_DATA - Envia dados KcvData, usa a chave de origem para executar o modo especificado do MAC em [aucDesKeyValue + KcvData] e usa o resultado de 8 bytes como KCV.
Quando iCheckMode = KCV_SM4_ENCRYPT_0 -Execute a criptografia TDES em 16 bytes 0x00 pelo SM4 e usa os primeiros 4 bytes como KCV.

>`byte[]` - ` checkBuf`

#### Verificar Buffer de Dados

Quando checkMode = KCV_NONE -PED, não verifica KCV, esses dados não têm significado.

Quando checkMode = KCV_ENCRYPT_0, -4 bytes, valor da verificação da chave.

Quando checkMode = KCV_ENCRYPT_FIX_DATA, -4 bytes, valor da verificação da chave.

Quando iCheckMode = KCV_MAC_INPUT_DATA - checkBuf, da seguinte maneira: checkBuf [0] = comprimento de KcvData checkBuf + 1: kcvData checkBuf [1 + kcvDataLen]: modo de computação MAC getMac (byte, byte [], EPedMacMode) checkBuf [2 + kcvDataLen]: length checkBuf [3 + kcvDataLen]: valor KCV.

Quando checkMode = KCV_SM4_ENCRYPT_0 -4 bytes, valor da verificação da chave.

**Throws**
>`PedDevException`




## getKCV
`byte[] getKCV(EPedKeyType type,byte keyIndex,byte checkMode,byte[] checkBuf)`

Obtém o valor de KCV para verificação de chave para o lado, usa chave e algoritmo específicos para criptografar dados e, em seguida, retorne parte do criptografado EPedType. Somente interno é suportado.

**Parâmetros**
>`EPedKeyType` - `type` 

>`byte` - `keyIndex`  - 
Índice de chave
Se type = TLK, keyIndex pode ser apenas 1.
Se o tipo = TMK / TPK / TAK / TDK, pode selecionar entre [1 ~ 100].
Se digite = TIK, pode selecionar entre [1 ~ 40].

>`byte` - `checkMode` - Quando checkMode = 0x00, use esse par de chaves para executar a entrada DES / TDES para um bloco de dados, os primeiros 4 bytes do texto cifrado gerado são KCV.

>`byte[]` - `checkBuf` - Quando checkMode = 0x00, os dados que precisam calcular devem ser múltiplos de 8.

**Retorno**
>`Quando KeyType é PED_TIK, o valor de retorno KCV é o valor de KCV que foi escrito na interface pedWriteTIK. Se o pedWriteTIK importar para a chave sem o valor de verificação KCV, o valor de verificação KCV não poderá retornar.`

>`Retorne o KCV de 4 bytes caso contrário.`

**Throws**
>`PedDevException`


## getMac
`byte[] getMac(byte keyIndex, byte[] dataIn,EPedMacMode mode)`

Para usar a chave MAC KeyIdx, calcula o DataIn seguindo o algoritmo de modo especificado, retorne o resultado do MAC de 8 bytes.É suportado EPedType.INTERNAL, EPedType.EXTERNAL_TYPEA.

**Parâmetros**
>`byte` - `keyIndex` - [1 ~ 100] índice TAK

>` byte[]` - `dataIn` - O comprimento dos dados menor ou igual a 1024 bytes. Se o comprimento não for múltiplo por 8, 0x00 será preenchido automaticamente.

>`EPedMacMode` - `mode` - 

MODE_00 -Fazendo a criptografia DES / TDES para BLOCK1 usando a chave MAC.Fazendo a criptografia DES / TDES novamente usando TAK quando e depois do XOR bit a bit o resultado da criptografia anterior com o BLOCK2 .. Processando por sua vez para obter o resultado da criptografia de 8 bytes.
MODE_01 - Fazendo XOR bit a bit para BLOCK1 e BLOCK2; Execute o XOR bit a bit novamente usando o resultado anterior do XOR com o BLOCK 3. Faça-o por sua vez e, finalmente, obtenha o resultado XOR de 8 bytes. Usando o TAK para processar a criptografia DES / TDES para o resultado
MODE_02 -ANSIX9.19, faça criptografia DES para BLOCK1 usando TA (use apenas os primeiros 8 bytes de chave) O resultado da criptografia será XOR bit a bit com BLOCK2 e, em seguida, faça a criptografia DES usando TAK novamente. Obtenha o resultado da criptografia de 8 bytes. Usando DES / TDES para criptografar na última vez.


**Retorno**
 > `Retorna os dados MAC, matriz de 8 bytes`

**Throws**
>`PedDevException`


## getDUKPTPin
`DUKPTResult getDUKPTPin(byte groupIndex,String expPinLen,byte[] dataIn,EDUKPTPinMode mode,int timeoutMs)`

PINBlock Insere o PIN no PED e usa a tecla PIN do DUKPT para calcular o PINBlock.

**Parâmetros**
>`byte` - `groupIndex` - [1 ~ 40] ID do grupo de chaves DUKPT

>`String` - `expPinLen` - 


Enumeração de 0 a 12. A senha de digitação com comprimento legal. O aplicativo enumera todos os comprimentos possíveis de PIN. "," Será usado para separar cada número de comprimento. Se nenhum PIN ou 4 ou 6 dígitos do PIN forem permitidos, a string será definida como "0,4,6". 0 significa que nenhum PIN é necessário, e pressionar "Enter" retornará. Para o tipo-c, a enumeração legal é 4-12

>`byte[]` = `dataIn` - 

Quando mode = ISO9564_0, DataIn é o número da conta principal de 16 bytes após a mudança.
Quando mode = ISO9564_1, parâmetros de entrada para participação na formatação PinBlock, dados de 8 bytes (consulte o padrão ISO9564, esses dados podem ser número aleatório, número de série da transação ou registro de data e hora, etc.)
Quando mode = ISO9564_3, DataIn é o número da conta principal de 16 bytes após a mudança.O DataIn + 16 aponta para os dados de 8 bytes que participaram da formatação PinBlock (consulte a norma ISO9564, esses dados podem ser número aleatório, o número de série da transação ou registro de data e hora, etc. Mas os 4 bits mais altos e os 4 bits mais baixos de cada byte devem estar entre 0xA ~ 0xF. Portanto, se o Mode = 0x02, o nível inferior fará essa verificação para os dados de 8 bytes, retornará um erro se não atende ao requisito.).
Quando mode = HKEPS, dataIn é ISN [6 bytes, código ASCII]
Para o tipo c, dataIn é o número da conta principal de 16 bytes após a mudança.

>`EDUKPTPinMode` - `mode` - EDUKPTPinMode
Não usado para o tipo c

>`int` - `timeoutMs` 

O tempo limite da entrada do PIN [unidade: ms] O máximo é 300000ms.

0: Sem tempo limite, sem controle de tempo limite para PED.

**Retorno**
>`DUKPTResult DUKPTResult`

**Throws**
>`Exceptions`
>`PedDevException`

## getDUPKTMac
`DUKPTResult getDUPKTMac(byte groupIndex,byte[] dataIn,EDUKPTMacMode mode)`

Usa a tecla MAC para calcular o MAC. EPedType.INTERNAL, EPedType.EXTERNAL_TYPEA é suportado.

**Parâmetros**
>`byte ` - `groupIndex` - [1 ~ 40] ID do índice do grupo de chaves DUKPT

>`byte[]` - `dataIn` - O comprimento dos dados menor ou igual a 1024 bytes. Se o comprimento não for múltiplo por 8, 0x00 será preenchido automaticamente.

>`EDUKPTMacMode` - `mode` 


**Retorno**
>`DUKPTResult`


**Throws**
>`PedDevException`

## getPinBlock
`byte[] getPinBlock(byte keyIndex,String expPinLen,byte[] dataIn,EPinBlockMode mode, int timeoutMs)`

Digitalize a entrada do PIN do teclado e produza o bloco de dados criptografados do PIN BLOCK em um horário específico.EPedType.INTERNAL, EPedType.EXTERNAL_TYPEA é suportado.

**Parâmetros**
>`byte` - `keyIndex` - [1 ~ 100] índice TPK

>`String` - `expPinLen` - Enumeração de 0 a 12. A senha de digitação com comprimento legal. O aplicativo enumera todos os comprimentos possíveis de PIN. "," Será usado para separar cada número de comprimento. Se nenhum PIN ou 4 ou 6 dígitos do PIN forem permitidos, a string será definida como "0,4,6". 0 significa que nenhum PIN é necessário e pressionar "Enter" retornará.

>`byte[]` - `dataIn` - 

Quando mode = ISO9564_0, DataIn é o número da conta principal de 16 bytes após a mudança.
Quando mode = ISO9564_1, parâmetros de entrada para participação na formatação PinBlock, dados de 8 bytes (consulte o padrão ISO9564, esses dados podem ser número aleatório, número de série da transação ou registro de data e hora, etc.)
Quando mode = ISO9564_3, DataIn é o número da conta principal de 16 bytes após a mudança.O DataIn + 16 aponta para os dados de 8 bytes que participaram da formatação PinBlock (consulte a norma ISO9564, esses dados podem ser número aleatório, o número de série da transação ou registro de data e hora, etc. Mas os 4 bits mais altos e os 4 bits mais baixos de cada byte devem estar entre 0xA ~ 0xF. Portanto, se o Mode = 0x02, o nível inferior fará essa verificação para os dados de 8 bytes, retornará um erro se não atende ao requisito.).
Quando mode = HKEPS, dataIn é ISN [6 bytes, código ASCII]

>`EPinBlockMode` - `mode` - Formato EPinBlockMode PIN BLOCK

ISO9564_0
ISO9564_1
ISO9564_3
Formato HKEPS -EPS PINBLOCK

>`int` - `timeoutMs` - 


O tempo limite da entrada do PIN [unidade: ms] O máximo é 300000ms.

0: Sem tempo limite, sem controle de tempo limite para PED.

**Retorno**
>`Retorne a matriz de bytes pinBlock, se ignorada, retorne NULL.`

**Throws**
>`PedDevException`


## getVersion
`String getVersion()`

Obtém as informações da versão do PED.E EPedType.INTERNAL, EPedType.EXTERNAL_TYPEA é suportado.

**Retorno**
>`Versão do PED`

**Throws**
>`PedDevException`

## setIntervalTime
`void setIntervalTime(int tpkIntervalTimeMs,int takIntervalTimeMs)`


Defina o intervalo de tempo mínimo para calcular o PINBlock ou MAC duas vezes. O intervalo PINBLOCK é calculado da seguinte forma: Quando o tempo padrão é 120 segundos, ele pode ser chamado apenas 4 vezes, ou seja, o valor padrão de tpkIntervalTimeMs é 30 segundos após a redefinição chamando essa função, é limitado a chamar 4 vezes durante o tempo de 4 * tpkIntervalTimeMs. Por exemplo, se o valor de tpkIntervalTimeMs recebido for 20000 (ms), ele poderá ser chamado 4 vezes em 80 segundos. Em dois cálculos, o intervalo de tempo do MAC deve ser maior ou igual a TAKIntervalTimeMs; por exemplo, o TAKIntervalTimeMs de entrada é 20000 (MS) e, em seguida, 20 segundos podem ser chamados apenas 1 vezes. EPedType.INTERNAL é suportado apenas.

**Parâmetros**
>`int` - `tpkIntervalTimeMs` - 
tpkIntervalTimeMs = 0: use o valor padrão (30000 ms).
tpkIntervalTimeMs = 0xffffffff: Nenhuma alteração na configuração atual.


>`int` - `takIntervalTimeMs` -
tpkIntervalTimeMs = 0: use o valor padrão (0 uint: ms).
tpkIntervalTimeMs é maior que 0: tempo de intervalo (uint: ms).
tpkIntervalTimeMs = 0xffffffff: Nenhuma alteração na configuração atual.

**Throws**
>`PedDevException`

## writeKeyVar
`void writeKeyVar(EPedKeyType type,byte srcKeyIndex,byte destKeyIndex,byte[] xorData,ECheckMode checkMode,byte[] checkBuf)`

Usa a chave de texto sem formatação especificada pelo índice de chave de origem e o tipo de chave para fazer exclusividade - ou com os dados de entrada e grave o resultado no local especificado pelo índice de chave de destino com o mesmo tipo de chave.EpedType.INTERNAL only é suportado.

**Parâmetros**
>`EPedKeyType` - `type` - Referência EPedKeyType writeKey (com.pax.dal.entity.EPedKeyType, byte, com.pax.dal.entity.EPedKeyType, byte, byte [], com.pax.dal.entity.ECheckMode, byte []) srcKeyType, mas não aplicativo para TIK / TLK.

>`byte` - `srcKeyIndex` -  O índice da chave de origem. 

>`byte` - `destKeyIndex` - O índice da chave de destino.

>`byte[]` - `xorData` - Os dados de entrada a serem usados em comprimento exclusivo ou é igual à chave.

>`ECheckMode` - `checkMode` - ECheckMode reservado para extensão, o aplicativo pode defini-lo como nulo

>`byte[]` - `checkBuf` - Reservado para a extensão, o aplicativo pode defini-lo como nulo.

**Throws**
>`PedDevException`

## writeTIK
`void writeTIK(byte groupIndex,byte srcKeyIndex,byte[] keyValue,byte[] ksn,ECheckMode checkMode,byte[] checkBuf)`

Escreve em TIK e pode verificar a correção das teclas usando o KCV. EPedType.INTERNAL,  EPedType.EXTERNAL_TYPEA é suportado.

**Parâmetros**
>`byte` - `groupIndex`  - [1 ~ 40] ID do grupo de chaves DUKPT

>`byte` - `srcKeyIndex` - [0 ~ 1] O índice de chave para chave diversificada.

>`byte[]` - `keyValue` - Aponte para texto cifrado TIK.

>`byte[]` - `ksn` - Aponte para a inicialização do KSN.

checkMode - reference writeKey(com.pax.dal.entity.EPedKeyType, byte, com.pax.dal.entity.EPedKeyType, byte, byte[], com.pax.dal.entity.ECheckMode, byte[]) checkMode
checkBuf - reference writeKey(com.pax.dal.entity.EPedKeyType, byte, com.pax.dal.entity.EPedKeyType, byte, byte[], com.pax.dal.entity.ECheckMode, byte[]) the information about checkBuf

**Throws**
>`PedDevException`

## setKeyBoardLayout()
`byte[] setKeyBoardLayout(boolean isOnce,java.util.LinkedHashMap<View,java.lang.String> keyboardInputs)`

Define o layout do teclado de entrada de pinos personalizado. Apenas o tipo EPedType.INTERNAL é suportado.

**Parâmetros**
> isOnce - 
> `true`:Único efetivo 
> `false`: efetivo antes de reiniciar a máquina.
> keyboardInputs - Coleção de teclado. Nota: As teclas numéricas devem ser adicionadas ao mapa na ordem da esquerda para a direita e de cima para baixo no layout do teclado. Map.Key: instância da chave, Map.value: representa o tipo de chave, NUM representa a chave numérica, `CLEAR` representa a tecla Limpar, `ENTER` representa a tecla Confirmar, `CANCEL` representa a tecla Cancelar

**Retorna**
> `byte[]` - A ordem do teclado numérico é uma matriz de 10 bytes

**Throws**
> <a href="#enderecoURLDaException">`PedDevException`</a>

---

## setKeyBoardLayout()
`setKeyBoardLayout(boolean isOnce, java.lang.String layoutInfo)`

Define o layout do teclado de entrada de pinos personalizado. Apenas o tipo EPedType.INTERNAL é suportado.

**Parâmetros**
> isOnce - `true`: válido por um tempo `false`: válido antes de reiniciar a máquina
> layoutInfo - Layout de teclado de entrada de PIN personalizado, sequência de formato json, modelo: {"areas": [{"type": "NUM", "geometry": "x, y, w, h"}, {"type": " CANCELAR "," geometria ":" x, y, w, h "}, {" type ":" ENTER "," geometry ":" x, y, w, h "}, {" type ":" CLEAR " , "geometry": "x, y, w, h"}]} type representa o tipo de chave, NUM representa a tecla numérica, CLEAR representa a tecla clear, ENTER representa a confirmação, CANCEL representa a geomentry da tecla cancelar representa o layout do teclado, x representa a coordenada x , Y significa coordenada y, w significa largura, h significa altura

**Retorna**
> `byte[]` - A ordem do teclado numérico é uma matriz de 10 bytes

**Throws**
> <a href="#enderecoURLDaException">`PedDevException`</a>

---

## setKeyboardLayoutLandscape()
`void setKeyboardLayoutLandscape(boolean landscape)`

Define o teclado da senha para ser exibido horizontalmente. Apenas o tipo EPedType.INTERNAL é suportado.

**Parâmetros**
> landscape - true: horizontal false: vertical

**Throws**
> <a href="#enderecoURLDaException">`PedDevException`</a>

---

## setKeyboardRandom()
`void setKeyboardRandom(boolean random)`

Define o modo de exibição das teclas do teclado, sequência fixa ou sequência aleatória (padrão). Apenas o tipo EPedType.INTERNAL é suportado.

**Parâmetros**
> random - `true`:random `false`:fixed sequence

**Throws**
> <a href="#enderecoURLDaException">`PedDevException`</a>

---

## setKeyBoardType()
`void setKeyBoardType(int type)`

Define o tipo de teclado de senha para a entrada do PIN. Apenas o tipo EPedType.INTERNAL é suportado.

**Parâmetros**
> type - 
>  0:Ative simultaneamente o teclado físico e a entrada do teclado virtual
>  1: Somente a entrada física do teclado está ativada
>  2:Ativar apenas a entrada do teclado virtual

**Throws**
> <a href="#enderecoURLDaException">`PedDevException`</a>

---

## setPort()
`void setPort(EUartPort port)`

Define a porta de conexão do PED externo. Suporta tipos EPedType.EXTERNAL_TYPEA, EPedType.EXTERNAL_TYPEC.

**Parâmetros**
> port - `EUartPort`

**Throws**
> <a href="#enderecoURLDaException">`PedDevException`</a>

---

## showInputBox()
`void showInputBox(boolean flag,java.lang.String title)`

Defina a senha de exibição da caixa de entrada (*) e a mensagem de prompt. Apenas o tipo EPedType.INTERNAL é suportado.

**Parâmetros**
> flag - Controlar a exibição da caixa de entrada, true: display false: hide
> title - A sequência de prompt a ser exibida

**Throws**
> <a href="#enderecoURLDaException">`PedDevException`</a>

---

## showStr()
`Void showStr(byte x,byte y,java.lang.String str)`

Essa interface é usada apenas para o teclado com senha externa para exibir caracteres em inglês. Apenas o tipo EPedType.EXTERNAL_TYPEA é suportado.

**Parâmetros**
> x - Número da matriz (unidade: ponto) do ponto inicial do caractere de exibição no LCD, 0=x <122;
> y - y:O número da linha do caractere de exibição no LCD (unidade: linha), cada linha é uma linha de 16 pontos, 0 - primeira linha, 1 - segundo
> str - A sequência a ser exibida

**Throws**
> <a href="#enderecoURLDaException">`PedDevException`</a>

---

## SM2Recover()
`byte[] SM2Recover(byte keyIdx,byte[] input, ECryptOperate operation)`

Usa a chave pública SM2 para criptografar dados ou a chave privada para descriptografar dados. Suporta os tipos `EPedType.INTERNAL, EPedType.EXTERNAL_TYPEA.`

**Parâmetros**
> keyIdx - Índice de chave SM2 [1 ~ 20]
> input - Os dados a serem criptografados ou descriptografados. Criptografia: comprimento máximo (1024-96) bytes; descriptografia: comprimento máximo 1024 bytes.
> operation - `ECryptOperate`

**Retorna**
> `byte[]` - Dados criptografados ou descriptografados

**Throws**
> <a href="#enderecoURLDaException">`PedDevException`</a>

---

## SM2Sign()
`byte[] SM2Sign(byte pubKeyIdx, byte pvtKeyIdx, byte[] uid, byte[] input)`

Usa o algoritmo SM2 para obter informações de assinatura. Suporta os tipos `EPedType.INTERNAL, EPedType.EXTERNAL_TYPEA.`

**Parâmetros**
> pubKeyIdx - Índice de chave pública SM2 [1 ~ 20]
> pvtKeyIdx - Índice de chave privada SM2 [1 ~ 20]
> uid - Se o ID do assinante não tiver um contrato especial, o comprimento do ID de identidade do usuário será 16 bytes e o valor padrão será `0x31, 0x32, 0x33, 0x34, 0x35, 0x36, 0x37, 0x38, 0x31, 0x32, 0x33, 0x34, 0x35, 0x36, 0x37, 0x38.`
> input - Dados a serem assinados, comprimento máximo `1024 bytes`

**Retorna**
> `byte[]` - Valor da assinatura de 64 bytes

**Throws**
> <a href="#enderecoURLDaException">`PedDevException`</a>

---


## SM2Verify()
`void SM2Verify(byte pubKeyIdx, byte[] uid, byte[] input, byte[] signature)`

Usa a chave pública SM2 para verificar a assinatura. Suporta os tipos `EPedType.INTERNAL, EPedType.EXTERNAL_TYPEA.`

**Parâmetros**
> pubKeyIdx - Índice de chave pública SM2 [1 ~ 20]
> uid - ID do assinante, o comprimento máximo é de 512 bytes, sem acordo especial, o comprimento da identificação de identidade do usuário é de 16 bytes, o valor padrão é 0x31, 0x32, 0x33, 0x34, 0x35, 0x36, 0x37, 0x38 0x31, 0x32, 0x33, 0x34, 0x35, 0x36, 0x37, 0x38.
> input - Dados assinados
> signature - Valor da assinatura de 64 bytes

**Retorna**
> `Retornoaqui` - Descrição do Retorno
> `Retornoaqui` - Descrição do Retorno
> `Retornoaqui` - Descrição do Retorno

**Throws**
> <a href="#enderecoURLDaException">`PedDevException`</a>

---

## SM3()
`byte[] SM3(byte[] input, byte mode)`

Usa o algoritmo SM3 para calcular o valor do hash. Suporta os tipos `EPedType.INTERNAL, EPedType.EXTERNAL_TYPEA.`

**Parâmetros**
> input - Dados de entrada
> mode - Atualmente suporta 0x00, outros valores são reservados

**Retorna**
> `byte[]` - Valor de hash de 32 bytes

**Throws**
> <a href="#enderecoURLDaException">`PedDevException`</a>

---


## SM4()
`byte[] SM4(byte keyIdx, byte[] initVector, byte[] input, ECryptOperate operation,ECryptOpt option)`

Usa o algoritmo SM4 para criptografar ou descriptografar dados. Suporta os tipos `EPedType.INTERNAL, EPedType.EXTERNAL_TYPEA.`

**Parâmetros**
> keyIdx - índice SM4_TDK [1~100]
> initVector - CBC mode:16 o vetor init é nulo; Modo ECB : vetor init, 16 bytes
> input - dados de entrada a serem criptografrados ou descriptografados. Comprimento máximo menor ou igual a 1024.
> operation -
> ECryptOperate.ENCRYPT
> ECryptOperate.DECRYPT
option -
> ECryptOpt.ECB
> ECryptOpt.CBC


**Retorna**
> `byte[]` -Dados criptografados ou descriptografados

**Throws**
> <a href="#enderecoURLDaException">`PedDevException`</a>

---



## verifyCipherPin()
`byte[] verifyCipherPin(byte slot, java.lang.String expPinLen, RSAPinKey rsaPinKey,byte mode, int timeout)`

Realiza a função de verificação de PIN de texto não classificado. Obtém o PIN de texto sem formatação primeiro, depois usa o RsaPinKey fornecido pelo aplicativo para criptografar o PIN de texto sem formatação de acordo com a especificação EMV e, em seguida, usa o comando do cartão e o número do canal do cartão fornecido pelo aplicativo para enviar o PIN de texto cifrado diretamente para o cartão. Apenas o tipo EPedType.INTERNAL é suportado.

**Parâmetros**
> slot - Número do cartão em que o cartão está localizado
> expPinLen - O conjunto de enumerações de 0 a 12. pode inserir a cadeia de caracteres de comprimento da senha legal.O programa aplicativo enumera todos os comprimentos de senha permitidos e separa cada comprimento com um sinal ",". Pressione "OK" sem senha, a sequência deve ser definida como "0,4,6"
> rsaPinKey - `RSAPinKey`
> mode - `0x00` modo de comando do cartão IC, atualmente suporta EMV2000.
> timeout - Tempo limite para inserir o PIN, unidade: ms O valor máximo é `300000ms`

**Retorna**
> `byte[]` - Código de status da resposta do cartão (2 bytes: SW1 + SW2)

**Throws**
> <a href="#enderecoURLDaException">`PedDevException`</a>

---

## verifyCipherPin()
`byte[] verifyCipherPin(byte slot, java.lang.String expPinLen, RSAPinKey rsaPinKey,byte mode,int timeoutMs, int controlTime)`

Realiza a função de verificação de PIN de texto não classificado. Obtém o PIN de texto sem formatação primeiro, depois usa o RsaPinKey fornecido pelo aplicativo para criptografar o PIN de texto sem formatação de acordo com a especificação EMV e, em seguida, usa o comando do cartão e o número do canal do cartão fornecido pelo aplicativo para enviar o PIN de texto cifrado diretamente para o cartão. Apenas o tipo EPedType.INTERNAL é suportado.

**Parâmetros**
> slot - Número do cartão em que o cartão está localizado
> expPinLen - O conjunto de enumerações de 0 a 12. pode inserir a cadeia de caracteres de comprimento da senha legal. O programa aplicativo enumera todos os comprimentos de senha permitidos e separa cada comprimento com um sinal ",". Pressione "OK" sem senha, a sequência deve ser definida como "0,4,6"
> rsaPinKey - `RSAPinKey`
> mode - `0x00` modo de comando do cartão IC, atualmente suporta EMV2000.
> timeoutMs - Tempo limite para inserir o PIN, unidade: ms O valor máximo é `300000ms`
> controlTime - Tempo limite para aguardar a segunda e subsequente pressionamento de teclas, unidade: milissegundos (mais de 30s é 30s)

**Retorna**
> `byte[]` - Código de status da resposta do cartão (2 bytes: SW1 + SW2)

**Throws**
> <a href="#enderecoURLDaException">`PedDevException`</a>

---

## verifyPlainPin()
`byte[] verifyPlainPin(byte slot,java.lang.String expPinLen, byte mode, int timeoutMs)`

Realiza a função de verificação de PIN de texto sem formatação offline. Obtém o PIN de texto não criptografado e envie o PIN BLOCK de texto não criptografado diretamente para o cartão, de acordo com o comando e o número do canal do cartão fornecidos pelo aplicativo (o formato PIN BLOCK é descrito na seção de uso). Apenas o tipo `EPedType.INTERNAL` é suportado.

**Parâmetros**
> slot - Número do cartão em que o cartão está localizado
> expPinLen - O conjunto de enumerações de 0 a 12. pode inserir a cadeia de caracteres de comprimento da senha legal.O programa aplicativo enumera todos os comprimentos de senha permitidos e separa cada comprimento com um sinal ",". Pressione "OK" sem senha, a sequência deve ser definida como "0,4,6"
> mode - 0x00 modo de comando do cartão IC, agora suporta comandos do cartão IC de acordo com o EMV2000
> timeoutMs - Tempo limite para inserir o PIN, unidade: ms O valor máximo é `300000ms`

**Retorna**
> `byte[]` - Código de status da resposta do cartão (2 bytes: SW1 + SW2)

**Throws**
> <a href="#enderecoURLDaException">`PedDevException`</a>

---

## verifyPlainPin()
`byte[] verifyPlainPin(byte slot,java.lang.String expPinLen, byte mode, int timeoutMs, int controlTime)`

Realiza a função de verificação de PIN de texto sem formatação offline. Obtém o PIN de texto não criptografado e envia o PIN BLOCK de texto não criptografado diretamente para o cartão, de acordo com o comando e o número do canal do cartão fornecidos pelo aplicativo (o formato PIN BLOCK é descrito na seção de uso). Apenas o tipo `EPedType.INTERNAL` é suportado.

**Parâmetros**
> slot - Número do cartão em que o cartão está localizado
> expPinLen - O conjunto de enumerações de 0 a 12. Pode inserir a cadeia de caracteres de comprimento da senha legal. O programa aplicativo enumera todos os comprimentos de senha permitidos e separa cada comprimento com um sinal ",". Pressione "OK" sem senha, a sequência deve ser definida como "0,4,6"
> mode - `0x00` modo de comando do cartão IC, agora suporta comandos do cartão IC de acordo com o EMV2000
> timeoutMs - Tempo limite para inserir o PIN, unidade: ms O valor máximo é `300000ms`
> controlTime - Tempo limite para aguardar a segunda e subsequente pressionamento de teclas, unidade: milissegundos (mais de 30s é 30s)

**Retorna**
> `byte[]` - Código de status da resposta do cartão (2 bytes: SW1 + SW2)

**Throws**
> <a href="#enderecoURLDaException">`PedDevException`</a>

---

## writeAesKey()
`void writeAesKey(EPedKeyType srcKeyType, byte srcKeyIndex, byte destkeyIndex, byte[] destKeyValue, EAesCheckMode checkMode, byte[] checkBuf)`

Escreve uma chave AES e, opcionalmente, usa o KCV para verificar a correção da chave. Apenas o tipo EPedType.INTERNAL é suportado.

**Parâmetros**
> srcKeyType - `EPedKeyType` Tipo de chave original
> Se srcKeyType = EPedKeyType.TLK, srcKeyIndex = 1 é válido
> Se srcKeyType = EPedKeyType.TMK, srcKeyIndex = [1 ~ 100] é válido
> destkeyIndex - Índice da chave de destino [1-40]
destKeyValue - Texto simples ou cifrado, 32 bytes
> checkMode - Modo de verificação EAesCheckMode
> checkMode= KCV_NONE-Sem verificação.
> checkMode= KCV_ENCRYPT_0-Execute a operação de criptografia no modo AES ECB em 16 bytes de 0x00. Os primeiros 4 bytes do texto cifrado obtido são o valor KCV.
> checkMode= KCV_ENCRYPT_FIX_DATA - primeiro executa uma verificação ímpar no texto sem formatação da chave e, em seguida, o comprimento de 16 bytes - \ x12 \ x34 \ x56 \ x78 \ x90 \ x12 \ x34 \ x56 \ x12 \ x34 \ x56 \ x78 \ x90 \ x12 \ x34 \ x56 ”executa a operação de criptografia no modo AES ECB, e os primeiros 4 bytes do texto cifrado são o valor KCV.
> checkMode= KCV_MAC_INPUT_DATA - Recebendo uma sequência de dados KcvData, use a chave de origem para [aucDstKeyValue (ciphertext) + KcvData] operação MAC do modo especificado, o valor MAC resultante de 8 bytes é o valor KCV.
> checkBuf - Verifique o buffer de dados
> ?checkMode=Quando ECheckMode.KCV_NONE, o valor de checkBuf é inválido, o sistema pensa que KCV não foi verificado, pode ser nulo
> ?checkMode=Quando ECheckMode.KCV_ENCRYPT_0, checkBuf é o valor de KCV
> ?checkMode=Quando ECheckMode.KCV_ENCRYPT_FIX_DATA, checkBuf é o valor de KCV
> ?iCheckMode=ECheckMode.KCV_MAC_INPUT_DATA fornece checkBuf de acordo com as seguintes regras:
> checkBuf[0]= Comprimento de KcvData (KcvDataLen)
> checkBuf+1: KcvData
> checkBuf[1+KcvDataLen]=Modo de operação MAC, consulte o parâmetro mode em getMac (byte, byte [], EPedMacMode)
> checkBuf[2+KcvDataLen]=Comprimento KCV
> checkBuf[3+KcvDataLen] É o valor de KCV
> ?srcKeyIndex = 0, A chave será gravada no PED em texto não criptografado.

**Throws**
> <a href="#enderecoURLDaException">`PedDevException`</a>

---

## writeKey()
`void writeKey(EPedKeyType srcKeyType, byte srcKeyIndex, EPedKeyType destKeyType, byte destkeyIndex, byte[] destKeyValue, ECheckMode checkMode, byte[] checkBuf)`

Escreve uma chave, incluindo gravação TLK, TMK e TWK, divergência e pode optar por usar o KCV para verificar a correção da chave.
Ao gravar em `PED_TLK`, o PED é formatado primeiro para limpar todas as chaves baixadas antes de gravar em `PED_TLK`. Ao escrever a chave em texto sem formatação,` srcKeyIndex = 0` Para chaves de cifra externas do tipo A, apenas a chave mestra de texto sem formatação e a chave DES podem ser gravadas e o texto da cifra TPK não é verificado quando o TAK é baixado. setExMode define exMode setExMode (int), exMode assume o padrão -1, o que significa que as chaves de chave gravadas são todos os 16 bytes e o `TPK TAK` é gravado usando o método de descriptografia de chave mestra. Suporte os tipos `EPedType.INTERNAL, EPedType.EXTERNAL_TYPEA.`

**Parâmetros**
> srcKeyType - EPedKeyType  Tipo de chave original
> ` EPedKeyType.TLK EPedKeyType.TMK/EPedKeyType.SM4_TMK  EPedKeyType.TPK/EPedKeyType.SM4_TPK/EPedKeyType.TAK/EPedKeyType.SM4_TAK EPedKeyType.TDK/EPedKeyType.SM4_TDK`
> srcKeyIndex - Índice de chave original
> Se srcKeyType = EPedKeyType.TLK, srcKeyIndex = 1 é válido
> Se srcKeyType = `EPedKeyType.TMK / EPedKeyType.SM4_TMK / EPedKeyType.TPK / EPedKeyType.SM4_TPK / EPedKeyType.TAK / EPedKeyType.SM4_TAK / EPedKeyType.TDK/EPedKeyType.SM4_ID:`
> destKeyType - EPedKeyType
> Tipo de chave de destino
> `EPedKeyType.TLK EPedKeyType.TMK/EPedKeyType.SM4_TMK  EPedKeyType.TPK/EPedKeyType.SM4_TPK EPedKeyType.TAK/EPedKeyType.SM4_TAK EPedKeyType.TDK/EPedKeyType.SM4_TDK`
> destkeyIndex - Índice da chave de destino
> Se srcKeyType = `EPedKeyType.TLK` 
> `destkeyIndex `= 1 é válido
> Se `srcKeyType` = `EPedKeyType.TMK / EPedKeyType.SM4_TMK / EPedKeyType.TPK / EPedKeyType.SM4_TPK / EPedKeyType.TAK / EPedKeyType.SM4_TAK / EPedKeyType.TDK/EPedKeyTex, 1:`
> destKeyValue -
> Texto simples ou cifrado
checkMode - ECheckMode
Modo de calibração
> `ECheckMode.KCV_NONE`
> `ECheckMode.KCV_ENCRYPT_0`
> `ECheckMode.KCV_ENCRYPT_FIX_DATA`
> `ECheckMode.KCV_MAC_INPUT_DATA`
> `ECheckMode.KCV_SM4_ENCRYPT_0`
> checkBuf -  Verifique o buffer de dados 
Quando checkMode = ECheckMode.KCV_NONE, o valor de checkBuf é inválido, o sistema acredita que o KCV não foi verificado e pode ser nulo
> Quando checkMode = ECheckMode.KCV_ENCRYPT_0, kcv de 4 bytes
> Quando checkMode = ECheckMode.KCV_ENCRYPT_FIX_DATA, 4 bytes de kcv
> Quando iCheckMode = ECheckMode.KCV_MAC_INPUT_DATA, checkBuf é fornecido de acordo com as seguintes regras:
> checkBuf [0] = Comprimento do KcvData (KcvDataLen)
> checkBuf + 1: KcvData
> checkBuf [1 + KcvDataLen] = modo de operação MAC, consulte o parâmetro mode em getMac (byte, byte [], EPedMacMode)
> checkBuf [2 + KcvDataLen] = comprimento KCV
> checkBuf [3 + KcvDataLen] é o valor de KCV
> Quando checkMode = ECheckMode.KCV_SM4_ENCRYPT_0, kcv de 4 bytes

**Throws**
> <a href="#enderecoURLDaException">`PedDevException`</a>

---

## writeKeyVar()
`void writeKeyVar(EPedKeyType type, byte srcKeyIndex, byte destKeyIndex, byte[] xorData, ECheckMode checkMode, byte[] checkBuf)`

Usa o texto sem formatação da chave em que o índice da chave do tipo de chave especificado está localizado no XOR com uma sequência de dados para que a chave seja gravada na posição de índice especificada do mesmo tipo de área de chave. Apenas o tipo EPedType.INTERNAL é suportado.

**Parâmetros**
> type - `EPedKeyType.TMK/ EPedKeyType.TPK / EPedKeyType.TAK / EPedKeyType.TDK`
> srcKeyIndex - Índice da chave de origem
> destKeyIndex - Índice da chave de destino
> xorData - Uma sequência que requer XOR, o comprimento é igual ao comprimento da chave
> checkMode - ECheckMode está reservado para extensão, o aplicativo pode ser definido como em branco
> checkBuf - Mantém a extensão, o aplicativo pode ser definido como vazio

**Throws**
> <a href="#enderecoURLDaException">`PedDevException`</a>

---

## writeRSAKey()
`void writeRSAKey(byte rsaKeyIndex, RSAKeyInfo info)`

1. Injete a chave RSA no PED
2. O PED suporta até 10 conjuntos de chaves RSA e atualmente suporta apenas chaves RSA com 256 bytes de comprimento.
3. Se a chave RSA armazenada é uma chave pública ou uma chave privada é determinada pelo comprimento exponencial da chave.Quando o expoente e o módulo da chave são iguais em comprimento, é a chave privada.
4. O PED injeta a chave RSA através do PedWriteRsaKey.
5. Use o PedRSARecover para executar a operação RSA usando a chave injetada.
6. A qualquer momento, a chave RSA pode ser reescrita.
Apenas o tipo EPedType.INTERNAL é suportado.

**Parâmetros**
> rsaKeyIndex - Índice de chave [1 ~ 10]
> info - `RSAKeyInfo`

**Throws**
> <a href="#enderecoURLDaException">`PedDevException`</a>

---

## writeSM2CipherKey()
`void writeSM2CipherKey(EPedKeyType srcKeyType, byte srcKeyIdx, EPedKeyType dstKeyType, byte dstKeyIdx, byte[] keyValue)`

Injeta a chave SM2. Apenas o tipo EPedType.INTERNAL é suportado.

**Parâmetros**
> srcKeyType - EPedKeyType O tipo da chave secreta de origem da chave secreta SM2 (chave pública / privada), que pode ser PED_SM4_TMK.
> srcKeyIdx - O índice da chave de origem da chave SM2 divergente (chave pública / privada)
> dstKeyType - EPedKeyType O tipo de chave de destino, que pode ser PED_SM2_PVT_KEY ou PED_SM2_PUB_KEY
> dstKeyIdx - Index da chave de destino.
> keyValue - Dados de chaves públicas e privadas do SM2

**Throws**
> <a href="#enderecoURLDaException">`PedDevException`</a>

---

## writeSM2Key()
`void writeSM2Key(byte keyIdx, EPedKeyType keyType,  byte[] keyValue)`

Escreve a chave SM2 no PED. Suporte os tipos `EPedType.INTERNAL, EPedType.EXTERNAL_TYPEA.`

**Parâmetros**
> keyIdx - Índice de chave SM2 [1 ~ 20]
> eyType - SM2_PVT_KEY: chave privada SM2_PUB_KEY: chave pública
> keyValue - Chave privada, KeyValue comprimento é 32 bytes chave pública, KeyValue comprimento é 64 bytes

**Throws**
> <a href="#enderecoURLDaException">`PedDevException`</a>

---



## writeTIK
`void writeTIK(byte groupIndex,byte srcKeyIndex,byte[] keyValue,byte[] ksn,ECheckMode checkMode,byte[] checkBuf)`

Escreve em TIK e pode verificar a correção das teclas usando o KCV. EPedType.INTERNAL,  EPedType.EXTERNAL_TYPEA é suportado.

**Parâmetros**
>`byte` - `groupIndex`  - [1 ~ 40] ID do grupo de chaves DUKPT

>`byte` - `srcKeyIndex` - [0 ~ 1] O índice de chave para chave diversificada.

>`byte[]` - `keyValue` - Aponte para texto cifrado TIK.

>`byte[]` - `ksn` - Aponte para a inicialização do KSN.

checkMode - reference writeKey(com.pax.dal.entity.EPedKeyType, byte, com.pax.dal.entity.EPedKeyType, byte, byte[], com.pax.dal.entity.ECheckMode, byte[]) checkMode
checkBuf - reference writeKey(com.pax.dal.entity.EPedKeyType, byte, com.pax.dal.entity.EPedKeyType, byte, byte[], com.pax.dal.entity.ECheckMode, byte[]) the information about checkBuf

**Throws**
>`PedDevException`

---

## writeTIK()
`void writeTIK(byte kbpkType, byte kbpkIndex, byte groupIndex, byte[] TR31keyBlock)`

Injete TIK. Apenas o tipo EPedType.INTERNAL é suportado.

**Parâmetros**
> kbpkType - Tipo KBPK 0x01: TLK, 0x02: TMK
> kbpkIndex - Índice KBPK quando kbpkType = 0x01, kbpkIndex = 1; quando kbpkType = 0x02, kbpkIndex = [1-100]
> groupIndex - Número de índice do grupo de chaves DUKPT [1 ~ 40]
> TR31keyBlock - Bloco de teclas TR-31

**Throws**
> <a href="#enderecoURLDaException">`PedDevException`</a>

---















---