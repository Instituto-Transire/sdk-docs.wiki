---
title: IPedNp
description: 
published: true
date: 2020-04-23T13:05:33.575Z
tags: 
editor: undefined
---

# IPedNp

`public interface IPedNp`
> Obter chaves de criptografia 


# Campos Estáticos

Modificador e Tipo | Campos | Descrição |
-----------|----------|-------|
`static int`    | `PED_TSD`   |Dados privados|
`static int`   | `PED_TSK`   |Chave de Semente |

# Sumário de Métodos

Modificador e Tipo | Método | Descrição |
-----------|----------|-------|
`boolean` | `erase()`   |Limpa todas as informações importantes no PED|
`byte[]`    | `exportKey(RSAKeyInfo rsaKey, String header, int TskIdx, int TsdIdx)`   |Use o RsaKey para criptografar os dados especificados|
`byte[]`    | `exportKeyEncByRsa(int pubKeyIdx, int keyType, int keyIdx, byte dataOutFormat)`   |Deriva a chave usando a chave de criptografia de chave pública|
`void`    | `genRandomKey(int keyIdx, int keyType, int keyLen)` |Gere uma chave aleatória|
`void`    | `genRsaKey(byte prvKeyIdx, byte pubKeyIdx, int modLenBit, int pubExpType)`   |Gere o par de chaves RSA e injete no PED|
`void`    | `writeKey(byte srcKeyType, byte scrKeyIdx, byte dstKeyType, byte dstKeyIdx, byte dstKeyLen, byte[] dataIn, byte encType, byte[] vector)`   |Escreve uma chave PED_TSD ou PED_TDK derivada de PED_TDK.|
`void`    | `writeKeyEncByRsa(byte[] dataIn, byte prvKeyIdx, byte dstKeyType, byte dstKeyIdx, byte[] ksnIn, ECheckMode checkMode, byte[] checkBuf)`   |Injeta uma chave criptografada pela chave pública RSA|
`void`    | `writeKeyVar(int srcKeyType, int srcKeyIdx, int dstKeyType, int dstKeyIdx, byte[] keyVar)`   |XOR a chave de origem especificada por SrcKeyIdx com KeyVar para gerar uma nova chave DstKeyType e salve a nova chave em DstKeyIdx|


# Detalhes dos Campos

## PED_TSD
`static int PED_TSD`
> Dados privados

---

## PED_TSK
`static int PED_TSK`
> Chave de Semente

---

# Detalhes dos Métodos
## exportKey()
`byte[] exportKey(RSAKeyInfo rsaKey, String header, int TskIdx, int TsdIdx)`

Use o RsaKey para criptografar os dados especificados, o formato dos dados é o seguinte: [Dados do cabeçalho + TSK + TSD + dados preenchidos aleatórios]; Nota: Os dados especificados devem ser menores que o módulo de chave pública; caso contrário, a criptografia poderá falhar. Portanto, o cabeçalho recomenda nulo.

**Parâmetros**
> rsaKey - Chave pública rsa
> header - Dados do cabeçalho
> TskIdx - Índice Tsk
> TsdIdx - Índice Tsd

**Retorna**
> A chave de texto cifrado a ser impressa, o tamanho do buffer é o comprimento do módulo de RsaKey

**Throws**
> <a href="#enderecoURLDaException">`PedDevException`</a>

---

## genRandomKey()
`void genRandomKey(int keyIdx,int keyType, int keyLen) throws PedDevException`

Gere uma chave aleatória

Use o RsaKey para criptografar os dados especificados, o formato dos dados é o seguinte: [Dados do cabeçalho + TSK + TSD + dados preenchidos aleatórios]; Nota: Os dados especificados devem ser menores que o módulo de chave pública; caso contrário, a criptografia poderá falhar. Portanto, o cabeçalho recomenda nulo

**Parâmetros**
> keyIdx - Índice de chave [1 ~ 100]
> keyType - PED_TSK: semente principal para divergência
> keyLen - 8/16/24 

**Throws**
> <a href="#enderecoURLDaException">`PedDevException`</a>
> 

---

## writeKey()
`void writeKey(byte srcKeyType,byte scrKeyIdx, byte dstKeyType, byte dstKeyIdx,byte dstKeyLen, byte[] dataIn, byte encType, byte[] vector) throws PedDevException`

Escreva uma chave PED_TSD ou PED_TDK derivada de PED_TDK.

**Parâmetros**
> srcKeyType - Tipo de chave de origem: PED_TDK
> scrKeyIdx - Índice da chave de origem [1-100]
> dstKeyType - Tipo de chave de destino: PED_TDK / PED_TSD
> dstKeyIdx - Índice da chave de destino [1-100]
> dstKeyLen - Comprimento da chave de destino, 16/24
> dataIn - 16 ou 24 bytes, se o comprimento dos dados descriptografados for maior que DstKeyLen, os bytes DstKeyLen antes de descriptografar os dados serão usados ??como o valor da chave
> encType - 0 ou 1. Se EncType = 0, o algoritmo CBC TDES / AES usa a chave de origem para descriptografar os dados de texto cifrado e os armazena como a chave de destino. Se EncType = 1, o algoritmo CBC TDES / AES usa a chave de origem especificada para criptografar dados de texto comuns e armazena o resultado como a chave de destino.
> vector - Vetor de inicialização CBC de 8 bytes. Se Vector estiver definido como NULL, o algoritmo CBC usará "\ x00 \ x00 \ x00 \ x00 \ x00 \ x00 \ x00 \ x00" como o vetor de inicialização

**Throws**
> <a href="#enderecoURLDaException">`PedDevException`</a>

---

## writeKeyVar()
`void writeKeyVar(int srcKeyType,int srcKeyIdx, int dstKeyType, int dstKeyIdx, byte[] keyVar) throws PedDevException`

XOR a chave de origem especificada por SrcKeyIdx com KeyVar para gerar uma nova chave DstKeyType e salve a nova chave em DstKeyIdx.

**Parâmetros**
> srcKeyType - Tipo de chave de origem: PED_TSK
> srcKeyIdx - Índice da chave de origem [1 ~ 100]
> dstKeyType - Tipo de chave de destino: 1.PED_TPK 2.PED_TAK 3.PED_TDK
> dstKeyIdx - Índice da chave de destino [1 ~ 100]
> keyVar - 

**Throws**
> <a href="#enderecoURLDaException">`PedDevException`</a>

---
## exportKeyEncByRsa
`byte[] exportKeyEncByRsa(int pubKeyIdx,int keyType,int keyIdx,byte dataOutFormat)`

Exporta a criptografia de chave pela chave pública RSA.

**Parâmetros**
> `int` - `pubKeyIdx` - Índice de chave pública RSA, 1 ~ 10
>`int` - `keyType` - Tipo de chave de exportação, apenas PED_TSK
>`int` - `keyIdx` - Índice de chave de exportação, 1-100
>`byte` - `dataOutFormat` - Só pode ser 0x00

**Retorno**
>`formato: '0x00' + comprimento da chave (1 bytes) + valor da chave + preenchimento de bytes (módulo len-2-key)`

**Throws**
>`NpPedDevException`
>`PedDevException`


## genRsaKey
`void genRsaKey(byte prvKeyIdx,byte pubKeyIdx,int modLenBit,int pubExpType)`

Gera pares de chaves RSA e injeta no PED.

**Parâmetros**

>`byte` - `prvKeyIdx` - Índice de chave privada 1-10
>`byte` - `pubKeyIdx`- Índice de chave pública 1-10
>`int` - `modLenBit` - Módulo len, suporte 512, 1024, 2048.
>`int` - `pubExpType` - Tipo de expoente público: 0: 3 1: 65537

**Throws**
> `PedDevException`





## writeKeyEncByRsa
`void writeKeyEncByRsa(byte[] dataIn,byte prvKeyIdx,byte dstKeyType,byte dstKeyIdx,byte[] ksnIn,ECheckMode checkMode,byte[] checkBuf)`


Injeta de uma chave criptografada pela chave pública RSA.

**Parâmetros**
>`byte[]` - `dataIn` - O texto cifrado criptografado com a chave pública RSA é de 64.128 ou 256 bytes
>`byte` - `prvKeyIdx` - O índice de chave privada: 1-10
>`byte` - `dstKeyType` - Tipo de chave de destino: PED PPAD TXK ou PED TSK
>`byte` - `dstKeyIdx` - Índice da chave de destino
>`byte[]` - `ksnIn` - reservado
>`ECheckMode` - `checkMode`
>`byte[]` - `checkBuf`

**Descrição de parâmetros**
> `CheckMode`

Quando checkMode = KCV_NONE - Sem verificação
Quando checkMode = KCV_ENCRYPT_0 -Execute a criptografia DES / TDES em 8 bytes 0x00 e use os primeiros 4 bytes como KCV.
Quando checkMode = KCV_ENCRYPT_FIX_DATA -Execute a verificação de paridade primeiro, execute a criptografia DES / TDES em 8 bytes - \ x12 \ x34 \ x56 \ x78 \ x90 \ x12 \ x34 \ x56 e use os primeiros 4 bytes como KCV.
Quando iCheckMode = KCV_MAC_INPUT_DATA - Enviar dados KcvData, use a chave de origem para executar o modo especificado do MAC em [aucDesKeyValue + KcvData] e use o resultado de 8 bytes como KCV.
Quando iCheckMode = KCV_SM4_ENCRYPT_0 -Execute a criptografia TDES em 16 bytes 0x00 pelo SM4 e use os primeiros 4 bytes como KCV.

>`checkBuf `

`Verificar Buffer de Dados`

Quando checkMode = KCV_NONE -PED não verifica KCV, esses dados não têm significado.
Quando checkMode = KCV_ENCRYPT_0 -4 bytes, valor da verificação da chave.
Quando checkMode = KCV_ENCRYPT_FIX_DATA -4 bytes, valor da verificação da chave.
Quando iCheckMode = KCV_MAC_INPUT_DATA-checkBuf, da seguinte maneira: checkBuf [0] = comprimento de KcvData checkBuf + 1: kcvData checkBuf [1 + kcvDataLen]: modo de computação MAC #getMac (byte, byte [], EPedMacMode): checkBuf [2] Comprimento de KCV checkBuf [3 + kcvDataLen]: valor de KCV.
Quando checkMode = KCV_SM4_ENCRYPT_0 -4 bytes, valor da verificação da chave

**Throws**
> `PedDevException`


## erase
`boolean erase()`

Limpa todas as informações principais do PED.



**Retorna**
> `true` - Limpo com sucesso
> `false` - Falha na limpeza 


**Throws**
> `PedDevException`
---