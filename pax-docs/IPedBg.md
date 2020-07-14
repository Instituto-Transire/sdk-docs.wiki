---
title: IPedBg
description: 
published: true
date: 2020-04-23T13:19:47.226Z
tags: 
editor: undefined
---

# IPedBg
> Validar PIN da maquina 

# Sumário de Métodos

| Modificador e Tipo | Nome do Método                                               | Descrição                                                    |
| ------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `byte[]`           | `des(byte kdIndex,byte[] dataIn,byte mode,byte[] iv)`        | Os KDr / KDs vêm da consulta PED, o KDr só pode ser usado para descriptografia de dados, os KDs podem ser usados apenas para criptografia de dados |
| `byte[]`           | `generateKia(byte kcaIndex,byte kiaIndex,byte[] fmtAiicBlk)` | Gera um KIA a partir do KCA especificado por ucKcaIndex      |
| `void`             | `generateKPE(byte KPPIndex,byte KPEIndex,byte[] STAN,byte[] amount)` | Gera KPE do KPP especificado por KPPIndex                    |
| `byte[]`           | `getKeyKvc(byte keyType,byte keyIdx)`                        | Obtém o código de verificação principal                      |
| `byte[]`           | `getKi(RSAKeyInfo pstPKsp,byte[] random, byte[] userData, byte[] ppid)` | Use PKsp para gerar uma chave aleatória de comprimento duplo KI e KI criptografada |
| `byte[]`           | `getMac(byte kmacsIndex, byte[] data, byte mode)`            | Execute a operação MAC com os KMACs especificados por ucKmacrIndex e a estrutura MAC de 8 bytes será retornada. |
| `byte[]`           | `getPinblock(byte KPEIndex, String expPinLen,byte[] dataIn, byte mode,int timeOut)` | Obtém o PIN do teclado e gere PINBLOCK                     |
| `byte[]`           | `loadKca(byte kcaIndex, byte[] kca)`                         | Carrega o KCA no PED, o KCA é criptografado pela variável 44 de KI (Chave de Inicialização). |
| `byte[]`           | `loadKEK(byte kiaIndex,byte kek1Index,byte kek2Index,byte[] keyVar, byte[] fmtAiicBlk, byte[] cipherKey)` | Carrega KEK1 / KEK2 no PED                                  |
| `void`             | `loadSessionKeys(byte[] keyIndexList,byte[][] keyVarList, byte[] cipherKeyIn)` | Carrega chaves de sessão no PED.                                                            |
| `byte[]`           | `readCipherPKtcu(byte RSAKeyIndex)`    | Lê SKman (PKtcu), a cifra de PKtcu, assinada por SKman
  |
| `byte[]`           | `readPpasn(byte kek1Index, byte ppasnIndex)`  | Lê PPASN do PED.  |
| `byte[]`           | `readPpid(byte ppidIndex)`      | Lê PPID do PED.            |
| `RSAKeyInfo`       | `readRsaKey(byte RSAKeyIndex)`| Lê a chave pública RSA do PED. Somente a chave pública pode ser lida. |
| `void`             | `rollKeys(byte kekFlag, byte kek1Index, byte kek2Index, byte[] ppasn)` | Alternar chaves |
| `void`             | `verifyMac(byte kmacrIndex,byte[] data,byte mode, byte[] mac)` | Verifica o MAC pelo PED e para gerar o MAC pelo aplicativo do adquirente. |
| `void`             | `writeCipherPKtcu(byte RSAKeyIndex, byte[] cipherPKtcu)` | WriteSKman (PKtcu), a cifra de PKtcu que foi assinada pelo SKman.  |
| `void`             | `writePpasn(byte ppasnIndex, byte[] ppasn)`  | Escreva PPASN para PED. |
| `void`             | `writePpid(byte ppidIndex, byte[] ppid)`     |Escreva PPID para PED. |

# Detalhe dos Métodos


## des

`byte[]	des(byte kdIndex, byte[] dataIn, byte mode, byte[] iv)`


Os KDr / KDs vêm da consulta PED, o KDr só pode ser usado para descriptografia de dados, os KDs podem ser usados apenas para criptografia de dados.

**Parâmetros**
>`byte` - `kdIndex` - O índice de KDr / KDs, 1 ~ 30
>`byte []`- `dataIn` - Dados a serem criptografados/descriptografados, DataInLen <1024 && DataInLen% 8 == 0

>`byte`-`mode` - 
0x00:ECB decrypt
0x01:ECB encrypt
0x02:CBC decrypt
0x03:CBC encrypt
0x04:OFB decrypt
0x05:OFB encrypt


>`byte[]`- `iv` - Vetor inicial, 8 bytes. IV não é usado para criptografia e descriptografia do BCE. Ele pode ser definido como NULL na criptografia e descriptografia do BCE. Se IV for NULL, na criptografia e descriptografia CBC / OFB, a aquiescência do IV é "\ x00 \ x00 \ x00 \ x00 \ x00 \ x00 \ x00 \ x00 ".

**Retorno**
> `output data`

**Throws**
>`PedDevException`

## generateKia
`byte[] generateKia(byte kcaIndex,byte kiaIndex,byte[] fmtAiicBlk)`

Gera um KIA a partir do KCA especificado por ucKcaIndex.

**Parâmetros**
>`byte` - `kcaIndex`- Índice KCA, 1 ~ 10 
>`byte` - `kiaIndex` - Índice KIA, 1 ~ 10 
>`byte[]` - `fmtAiicBlk` - AIIC de 16 bytes


**Retornos**
>`3 bytes de KVC no KIA`


**Throws**
>`PedDevException`

## generateKPE
`void generateKPE(byte KPPIndex,byte KPEIndex,byte[] STAN,byte[] amount)`

Gera o KPE a partir do KPP especificado por KPPIndex.

**Parâmetros**
>`byte` - `KPPIndex` - Índice KPP, 1 ~ 30
>`byte` - `KPEIndex` - Índice KPE, 1 ~ 30
>`byte[]` - `STAN` - Número de rastreamento de auditoria de 3 bytes
>`byte[]` - `amount` - Número de transação de 6 bytes

**Throws**
>`PedDevException`

## getKeyKvc
`byte[] getKeyKvc(byte keyType,byte keyIdx)`

Obtém o código de autenticação de chave.

**Parâmetros**
>`byte` - `keyType`
BG_TYPE_KTM 0x01
BG_TYPE_KEK 0x02
BG_TYPE_KMACS 0x03
BG_TYPE_KMACR 0x04
BG_TYPE_KDR 0x05
BG_TYPE_KDS 0x06
BG_TYPE_KPP 0x07
BG_TYPE_KPE 0x08
BG_TYPE_KHASH 0x09

> `byte` - `keyIdz` - Índice de chave
KTM [1-10]
KEK [1-10]
KMACS/KMACR/KDR/KDS/KPP/KPE [1-30]
KHASH [1-5]

**Retorno**
>`Código de verificação de chave, 3 bytes`


**Throws**
>`PedDevException`

## getKi
`byte[] getKi(RSAKeyInfo pstPKsp,byte[] random,byte[] userData,byte[] ppid)`

Gera uma chave de comprimento duplo aleatória como KI e criptografa KI com PKsp.

**Parâmetros**
>`RSAKeyInfo` - `pstPKsp` - A chave pública RSA, usada para criptografar o KiKey.
>`byte[]` - `random` - Número aleatório do Interruptor.
>`byte[]` - `userData` - Dados do usuário.
>`byte[]` - `ppid` - PPID de 8 bytes

**Retorno**
>`KiKey, com um comprimento de 16 bytes`

**Descrição do Retorno**

Conteúdo | Comprimento | Atributo  | Bytes
--------|----------|-------|-------|
Antes de o PKsp ser criptografado, os seguintes campos de dados serão codificados primeiro usando os blocos de dados DFormat 1. A senha final será formatada como um bloco DFormat1.|  `          `  |  `b`| `var`
00-15 KI (paridade ímpar ajustada) | `16` | `B`  | `16` 
16-23 PPID | `8` | `B` | `8` |
24-28 MMDDHHMMSS	| `10`	| `N` 	| `5`
29- (29 + n-1) Número aleatório do Interruptor | `N` | `B` | `var`
29+n Dados do usuário |	`M` | `B`	|	`var`


ucKiKeyLen + 8 + 5 + usRandomLen + usUserDataLen deve ser menor que o comprimento de bytes do módulo-5 da PKsp

**Throws**
>`PedDevException`

## getMac
`byte[] getMac(byte kmacsIndex,byte[] data,byte mode)`

Use os KMACs especificados pelo ucKmacsIndex para executar o cálculo do MAC; o resultado do MAC de 8 bytes será gerado no pucMacOut. KMACs é do ponto de vista do PED. É usado para gerar MAC pelo PED e para verificar o MAC pelo aplicativo do adquirente.

**Parâmetros**
>`byte` - `kmacsIndex` - O índice de KMACs [1-30]
>`byte[]` - `data` - Dados MAC. Comprimento dos dados MAC (<= 1024)

>`byte` - `mode` Algoritmo MAC 0x00: Descrição do algoritmo: Os dados de entrada são divididos em P1, P2… Pm com o mesmo comprimento de 8 bytes. Se Pm for menor que 8 bytes, é preenchido com 0x00 à direita. Dados de saída: C1, C2,…, Cm; cada um tem 8 bytes de comprimento. C0 = {0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00} FOR i = 1,2,… n, faça Ci = TDEAmackey (Pi?Ci-1); Ci de saída; Cn é o resultado do MAC. X?Y é uma operação “exclusiva ou” de X e Y.

**Retorno**
>`Resultado MAC de 8Bytes`

**Throws**
>`PedDevException`

## getPinblock
`byte[] getPinblock(byte KPEIndex,java.lang.String expPinLen,byte[] dataIn,byte mode,int timeOut)`

Obtenha o PIN do teclado e gere PINBLOCK.

**Parâmetros**
>`byte` - `KPEIndex` - Índice KPE [1-30]
>`String` - `expPinLen` - Comprimento esperado do PIN, como "0,4,6"
>`byte[]` - `dataIn`
>`byte` - `mode` 
>`int`-`timeOut` - Tempo limite para entrada de PIN, unidade: MS. O bit mais significativo vem em primeiro lugar. O valor máximo é 300000Ms

***Descrição dos parâmetros***
>`dataIn`

Quando Mode = 0x00, o *DataIn* aponta para o número da conta principal (PAN) de 16 bits.
Quando Mode = 0x01, o parâmetro de entrada será usado para formar dados no formato PinBlock, que é de 8 bytes (de acordo com a ISO9564, os dados podem ser números aleatórios, números de transação ou hora, etc.)
Quando Mode = 0x02, o *DataIn* aponta para o deslocamento de PAN de 16 bits. O DataIn + 16 aponta para os dados de 8 bytes, que são usados para formar o formato PinBlock (de acordo com a ISO9564, esses dados podem ser números aleatórios, números de transação ou registro de data e hora.

>`mode`

0x00: formato do bloco de PIN ISO9564
0x01: formato do bloco de PIN ISO95641
0x02: formato do bloco de PIN ISO95643

**Retorno**
>`8 bytes PINBLOCK`

**Throws**
>`PedDevException`

## loadKca
`byte[] loadKca(byte kcaIndex,byte[] kca)`

Carrega KCA no PED, o KCA é criptografado pela variante 44 da chave de inicialização (KI). Esta função deve ser chamada após *getKi ()*.

**Parâmetros**
>`byte` - `kcaIndex` - Índice KCA [1-10]
>`byte[]` - `kca` - O texto cifrado do KCA, que é TCBC criptografado pelo KI v44c0, e o comprimento do KCA, 16 apenas.

**Retorno**
>O código de verificação principal do KCA. Se não for NULL, o KVC do KCA será exibido em pucKcaKvc

**Throws**
>`PedDevException`

## loadKEK
`yte[] loadKEK (byte kiaIndex,byte kek1Index,byte kek2Index,byte[] keyVar,byte[] fmtAiicBlk,byte cipherKey)`

Carrega KEK1 / KEK2 no PED.

**Parâmetros**

>`byte` - `kiaIndex` - O índice [1 ~ 10] do KIA
>`byte` - `kek1Index` - O índice [1 ~ 10] para armazenar KEK1
>`byte` - `kek2Index` - O índice [1 ~ 10] para armazenar KEK2
>`byte[]` - `keyVar` - A variante (16Bytes) para gerar a chave variante KIA para descriptografar o PPASN
>`byte[]` - `fmtAiicBlk` - 16 bytes AIIC
>`byte` - `cipherKey` - Formatar

**Descrição dos Parâmetros**

Nome | Conteúdo | Comprimento| Atributos  | Bytes
--------|----------|-------|-------|-------|
`eKIA(KEK1)`|  Terminal master key 1 encrypted by Acquirer Initialisation key  |  `128`| `B` | `16`
`eKIA(KEK2)` | Chave mestra 2 do terminal criptografada pela chave de inicialização do adquirente | `128`  | `b` | `16` 
`eKIA(PPASN)` | Número secreto atribuído ao teclado PIN criptografado pela variante 88 da chave de inicialização do adquirente | `64` | `b` | `8`|
`MAC`	| MAC do eKIK (KEK1) \ \ eKIA (KEK2) \ \  eKIA (PPASN) usando os acessórios KMACi.	| `8` 	| `n`| `4`
`KCV(KEK1)` | Valor de verificação KEK1 | `3` | `b` | `3` 

**Retorno**
>`O texto sem formatação do PPASN`


**Throws**
>`PedDevException`

## loadSessionKeys
`void loadSessionKeys(byte[] keyIndexList,byte[][] keyVarList,byte[] cipherKeyIn)`

Carrega chaves de sessão no PED.

**Parâmetros**

>`byte[]` - `keyIndexList` - 
pucKeyIndexList [0]: o índice [1 ~ 30] para armazenar o KMACr
pucKeyIndexList [1]: o índice [1 ~ 30] para armazenar o KDr
pucKeyIndexList [2]: o índice [1 ~ 30] para armazenar KMACs
pucKeyIndexList [3]: o índice [1 ~ 30] para armazenar KDs
pucKeyIndexList [4]: o índice [1 ~ 30] para armazenar o KPP
pucKeyIndexList [5]: o índice [1 ~ 10] de KEK1

> `byte[][]` - `keyVarList` - A variante usada para gerar a chave variante KEK1 para descriptografar o KMACr.
ppucKeyVarList [1]: a variante usada para gerar a chave da variante KEK1 para descriptografar o KDr
ppucKeyVarList [2]: a variante usada para gerar a chave da variante KEK1 para descriptografar os KMACs
ppucKeyVarList [3]: a variante usada para gerar a chave da variante KEK1 para descriptografar KDs
ppucKeyVarList [4]: a variante usada para gerar a chave da variante KEK1 para descriptografar o KPP

>`byte[]` - `cipherKeyIn` - O formato da chave de cifra

Conteúdo | Formato | Tamanho  | Descrição
--------|----------|-------|-------|
Valor de verificação KEK1|  `B24`  |  `3`| `          `
Chave de recebimento de MAC criptografada (na visão do PED) | `B128` | `16`  | Criptografado usando KEK1v24c0
Chave de recebimento de dados criptografados (da exibição do PED)| `B128` | `16` | Criptografado usando KEK1v22c0 |
Chave de envio MAC criptografada (na visão do PED)| `B128`    | `16`     | Criptografado usando KEK1v48c0
Chave de envio de dados criptografados (da exibição do PED)| `B128` | `16` | Criptografado usando KEK1v44c0
Chave PIN criptografada (da exibição do PED)|`B128`| `16`    |Criptografado usando KEK1v28c0

**Throws**
>`PedDevException`

##  readCipherPKtcu(byte RSAKeyIndex)
`byte[] readCipherPKtcu(byte RSAKeyIndex) throws PedDevException`

Lê SKman (PKtcu) e use o texto cifrado PKtcu assinado por SKman.

**Parâmetros**
> RSAKeyIndex - RSA?????[1~10] 

**Retorna**
> Cache PKtcu de texto cifrado de saída

**Throws**
>`PedDevException`

---

##  readPpasn(byte kek1Index, byte ppasnIndex)
`byte[] readPpasn(byte kek1Index, byte ppasnIndex) throws PedDevException`

Lê PPASN do PED.

**Parâmetros**
> kek1Index - O índice KEK1 usado para criptografar PPASN, 0 ~ 10. Se ucKek1Index for 0, o texto comum do PPASN será retornado. Quando o texto cifrado retornado é PPASN, é o BCE criptografado por KEK1.
> ppasnIndex - Índice PPASN, 1 ~ 5

**Retorna**
> Cache para armazenar PPASN lido pelo PED

**Throws**
>`PedDevException`

---

## readPpid(byte ppidIndex)
`byte[] readPpid(byte ppidIndex) throws PedDevException`

Lê PPID do PED.

**Parâmetros**
> ppidIndex - Índice de PPID, 1 ~ 5

**Retorna**
> Cache para armazenar leitura de PPID no PED

**Throws**
>`PedDevException`

---

## readRsaKey(byte RSAKeyIndex)
`RSAKeyInfo readRsaKey(byte RSAKeyIndex) throws PedDevException`

Lê a chave pública RSA do PED, apenas lê a chave pública.

**Parâmetros**
> RSAKeyIndex - Índice da chave RSA [1 ~ 10]

**Retorna**
> Chave RSA

**Throws**
>`PedDevException`

---

## rollKeys(byte kekFlag, byte kek1Index, byte kek2Index, byte[] ppasn)
`void rollKeys(byte kekFlag, byte kek1Index, byte kek2Index, byte[] ppasn) throws PedDevException`

Passa o mouse sobre KEK1 / KEK2.

**Parâmetros**
> kekFlag - '1' para KEK1; '2' para KEK2;
> kek1Index - Salve o índice de KEK1, 1 ~ 10
> kek2Index - Salve o índice de KEK2, 1 ~ 10
> ppasn - 8 bytes de PPASN

**Throws**
>`PedDevException`

---

## verifyMac(byte kmacrIndex, byte[] data, byte mode, byte[] mac)
`void verifyMac(byte kmacrIndex,byte[] data, byte mode, byte[] mac) throws PedDevException`

O KMACr vem da consulta PED, que é usada pelo PED para verificar o MAC e é usada pelo aplicativo para gerar o MAC. Usa o KMACr especificado por ucKmacrIndex para verificar o MAC.

**Parâmetros**
> kmacrIndex - Índice de KMACr, 1 - 30
> data - Dados MAC, comprimento <=1024
> mode - ` getMac(byte, byte[], byte) `
> mac - Resultado de 8 bytes do MAC para verificação Se o resultado do MAC vier do host, pode ser de 8 bytes ou 4 bytes. Se tiver 4 bytes, a parte truncada à direita é preenchida com 0x00.

**Throws**
>`PedDevException`

---

## writeCipherPKtcu(byte RSAKeyIndex,byte[] cipherPKtcu)
`void writeCipherPKtcu(byte RSAKeyIndex,byte[] cipherPKtcu) throws PedDevException`

Escreve no SKman (PKtcu) e usa o texto cifrado PKtcu assinado pelo SKman.

**Parâmetros**
> RSAKeyIndex - Índice da chave RSA[1 - 10]
> cipherPKtcu - `cipherPKtcu` passa a ser salvo no PED `length` <= 1024

**Throws**
>`PedDevException`

---

## writePpasn(byte ppasnIndex,byte[] ppasn)
`void writePpasn(byte ppasnIndex,byte[] ppasn) throws PedDevException`

Grava PPASN em PED.

**Parâmetros**
> ppasnIndex - PPASN indice no intervalo 1 a 5
> ppasn - PPASN passa a ser salvo no PED

**Throws**
>`PedDevException`

---

## writePpid(byte ppidIndex, byte[] ppid)
`void writePpid(byte ppidIndex, byte[] ppid) throws PedDevException`

Grava PPID em PED.

**Parâmetros**
> ppidIndex - indice entre 1 e 5
> ppid - PPID do PED a ser salvo

**Throws**

>`PedDevException`

























