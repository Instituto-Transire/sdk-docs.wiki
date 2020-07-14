---
title: Interface IPedTrSys
description: 
published: true
date: 2020-04-02T21:36:36.560Z
tags: 
editor: undefined
---

# Interface IPedTrSys

`public interface IPedTrSys`

> Interface para a obtenção de uma interface IPedTrSys.

# Sumário de Métodos

Modificador e Tipo | Método | Descrição |
-----------|----------|-------|
`void`    | `erase()`   |Limpa todas as chaves simétricas do TrSys|
`void`    | `	genRsaKey(byte Mode, byte PrvKeyIdx, byte PubKeyIdx, short ModLenBit, byte PubExpType)`   |Gera o par de chaves RSA e injeta no PED|
`byte[]`    | `	readRsaCert()`   |Lê o certificado X509 do PED|
`RSAKeyInfo`    | `	readRsaPubKey()`   |Lê a chave pública do TrSys|
`void`    | `	writeKeyEncryptedRsa(byte[] DataIn, int DstKeyType, int DstKeyIdx, int KcvMode, byte[] KcvData, byte[] KcvValue, byte[] pIKSN)`   |Injeta a chave criptografada pela chave pública RSA|
`void`    | `	writeRsaCert(byte[] certData)`   |Injeta o certificado X509 PED.|
`void`    | `writeRsaProtectKey(RSAKeyInfo pstRsakeyIn)`   |Injeta a chave privada RSA.|


## erase()
`void erase() throws PedDevException`

Limpa todas as chaves simétricas do TrSys.

**Throws**
> `PedDevException`

---
## genRsaKey(byte Mode, byte PrvKeyIdx, byte PubKeyIdx, short ModLenBit, byte PubExpType)
`void genRsaKey(byte Mode,byte PrvKeyIdx,byte PubKeyIdx,short ModLenBit,byte PubExpType) throws PedDevException`

Gera o par de chaves RSA e injeta no PED.

**Parâmetros**
> Mode :
-	0 : igual PedGenRSAKey
- 1 : igual PedTrsysGenRsaKey
> PrvKeyIdx 
- 0 : indica que indice de chave privada 1-10 chaves.
- 1 : indica que indice de chave privada suporta apenas 1 chave.
> PubKeyIdx 
- 0 : indica que o indice de chave pública suporta de 1-10 chaves.
- 1 : indica que o indice de chave pública suporta apenas 2.
> ModLenBit : tamanho do módulo
- 512 
- 1024
- 2048
> PubExpType : tipo de expoente
- 0:3 1:65537


**Throws**
> `PedDevException`
---

## readRsaCert()
`byte[] readRsaCert() throws PedDevException`

Lê o certificado X509 do PED.

**Retorna**
> `byte[]` - Dados do buffer X509 armazenados.

**Throws**
> `PedDevException`
---

## readRsaPubKey()
`RSAKeyInfo readRsaPubKey() throws PedDevException`

Lê a chave pública Trsys.

**Retorna**
> `RSAKeyInfo` - Chave pública RSA no índice 2

**Throws**
> `PedDevException`
---

## writeKeyEncryptedRsa(byte[] DataIn,int DstKeyType,int DstKeyIdx,int KcvMode,byte[] KcvData,byte[] KcvValue,byte[] pIKSN)

`void writeKeyEncryptedRsa(byte[] DataIn,int DstKeyType,int DstKeyIdx,int KcvMode,byte[] KcvData,byte[] KcvValue,byte[] pIKSN) throws PedDevException`

Injeta a chave que é criptografada pela chave pública RSA.

**Parâmetros**
> DataIn - o texto cifrado criptografado por PK(EPP), pode ter 64,128 ou 256 bytes.
> DstKeyType - o tipo de chave de destino, pode ser :
- TLK
- TMK
- TIK
- TPK
- TAK
- TDK
> DstKeyIdx - o indice da chave de destino.
> KcvMode - pode ser dos valores:
- 0X00 : sem autenticação.
- 0X01 : com criptografia DES/TDES em 8 bytes 0x00 e utiliza os 3 primeiros bytes em texto cifrado como KCV.
- 0X02 : executa a verificação de paridade e em seguida a criptografia DES/TDES.
- 0X03 : transfere uma sequeência de KcVData, usa a chave de origem para executar o MAC especifcado em DstKeyValue + KcvData, obtém o resultado como KCV

> KcvData - quando KcvMode é 0x00 / 0x01 / 0x02, ele é ignorado e pode ser NULL. Porém quando o KCVMode é 0x03, o primeiro byte de KcvData é o comprimento dos dados KCV que participam do cálculo, o restan são dados KCV, que representam o modo de operação MAC, pode ter o tamanho máximo de 124 bytes.
> KcvValue - quando KcvMode é 0x00, O KcvValue pode ser null, porém quando o KcvMode for 0x01/0x02/0x03, o tamanho do KcvValue deve ter 8 bytes e apontar para o valor KCV.
> pIKSN - ponteiro para IKSNor Null se DstKeyType não for TIK.


**Throws**
> `PedDevException`
---

## writeRsaCert(byte[] certData)
`void writeRsaCert(byte[] certData) throws PedDevException`

Injeta o certificado X509 PED. Antes de armazenar o certificado a validação da chave pública é realizada para garantir que tanto ela quanto a chave secreta armazenada anteriormente sejam um par de chaves RSA.

**Parâmetros**
> certData - o buffer de dados do certificado X509. O tamanho máximo de CertData é 2048 bytes.

**Throws**
> `PedDevException`
---

## writeRsaProtectKey(RSAKeyInfo pstRsakeyIn)
`void writeRsaProtectKey(RSAKeyInfo pstRsakeyIn) throws PedDevException)`

Injeta a chave privada RSA e a chave secreta armazenada no PED e não pode ser lida por nenhuma outra API do PED. Uma vez que a chave é injetada ela não pode ser substituída.

A chave privada RSA não pode ser apagada pela função PedErase.

**Parâmetros**
> pstRsakeyIn  - o buffer de dados do certificado X50 da chave privada. O tamanho máximo dos dados do certificado é 2048 bytes.

**Throws**
> `PedDevException`

