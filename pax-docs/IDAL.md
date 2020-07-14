---
title: Interface IDAL
description: Interface principal para acesso a outras interfaces que possibilitam a conexão com o hardware
published: true
date: 2020-06-11T18:03:25.936Z
tags: 
editor: undefined
---

# IDAL
> public interface IDAL
{.is-info}

Uma interface que centraliza o acesso a todas as outras interfaces que possibilitam o manuseio do hardware.

## Sumário de Interfaces


#### ICardReaderHelper
Interface de auxilio que possibilita a detecção dos modos de leitura que o cartão permite.

Retorna a Interface ICardHelper.

- [ICardReaderHelper  *getSignPad()*](http://172.100.10.101:8200/pt-br/pax-docs/ICardReaderHelper)
{.links-list}

#### ICashDrawer

Interface que possibilita a conexão com uma registradora.

Retorna a Interface ICashDrawer.

- [ICashDrawer  *getCashDrawer()*](http://172.100.10.101:8200/pt-br/pax-docs/ICashDrawer)
{.links-list}

#### IDalCommManager

Interface que possibilita a conexão com o terminal.


Retorna a Interface IDalCommManager.

- [IDalCommManager  *getCommManager()*](http://172.100.10.101:8200/pt-br/pax-docs/IDalCommManager)
{.links-list}


#### IDeviceInfo
Interface que possibilita a conexão com a funcionalidade de recuperação de informações da maquineta.

Retorna a Interface IDeviceInfo.

- [IDeviceInfo  *getDeviceInfo()*](http://172.100.10.101:8200/pt-br/pax-docs/DeviceInfo)
{.links-list}


#### IFingerprintReader
Interface que possibilita a conexão com a funcionalidade de leitor de digital. Não há suporte no Modelo 920.

Retorna a Interface IFingerprintReader.

- [IFingerprintReader *getFingerprintReader()*](http://172.100.10.101:8200/pt-br/pax-docs/IFingerprintReader)
{.links-list}

#### IIcc
Interface que possibilita a conexão com a funcionalidade de cartão com chip.

Retorna a Interface IICC.

- [IICC *getIcc()*](http://172.100.10.101:8200/pt-br/pax-docs/interfaceIIcc)
{.links-list}

#### IIDReader

Interface que possibilita a conexão com a funcionalidade de leitor de Identidade(no Brasil RG).

*Suporta apenas o identidade na China continental.*

Retorna a Interface IIDReader.

- [IIDReader *getIDReader()*](http://172.100.10.101:8200/pt-br/pax-docs/IIDReader)
{.links-list}

#### IIDReaderEx

Interface que possibilita a conexão com a funcionalidade de leitor de Identidade(no Brasil RG).

Retorna a Interface IIDReaderEx.

- [IIDReaderEx *getIDReaderEx()*](http://172.100.10.101:8200/pt-br/pax-docs/IIDReaderEx)
{.links-list}

#### IKeyBoard
Interface que possibilita a conexão com a funcionalidade de Teclado da maquineta.

Retorna a Interface IKeyBoard.

- [IKeyBoard *getKeyBoard()*](http://172.100.10.101:8200/pt-br/pax-docs/IKeyboard)
{.links-list}


#### IMag
Interface que possibilita a conexão com a funcionalidade de cartão magnético.

Retorna a Interface IMag.

- [IMag *getMag()*](http://172.100.10.101:8200/pt-br/pax-docs/IKeyboard)
{.links-list}

#### IPed
Interface que possibilita a inserção de senha.

Sendo o parametro EPedType, que pode variar:
- EXTERNAL_TYPEA
- EXTERNAL_TYPEB
- EXTERNAL_TYPEC
- INTERNAL

Retorna a Interface IPed.

- [IPed *getPed(EPedType type)*](http://172.100.10.101:8200/pt-br/pax-docs/IPed)
{.links-list}


#### IPedBg
Interface que auxilia a IPed para criptografia dos dados inseridos.

Retorna a Interface IPedBg.

- [IPedBg *getPedBg()*](http://172.100.10.101:8200/pt-br/pax-docs/IPedBg)
{.links-list}

#### IPedKeyIsolation

Retorna a Interface IPedKeyIsolation.

- [IPedKeyIsolation *getPedKeyIsolation(EPedType pedType)*](http://172.100.10.101:8200/pt-br/pax-docs/IPedKeyIsolation)
{.links-list}


#### IPedNp	

Retorna a Interface IPedNp.

- [IPedNp	 *getPedNp()*](http://172.100.10.101:8200/pt-br/pax-docs/IPedNp)
{.links-list}

#### IPedTrSys	
Retorna a Interface IPedTrSys	.

- [IPedTrSys	 *getPedTrSys()*](http://172.100.10.101:8200/pt-br/pax-docs/IPedTrSys)
{.links-list}

#### IPhoneManager
Interface que possibilita o acesso a interação com chip de telefone.

Retorna a Interface IPhoneManager.

- [IPhoneManager	 * getPhoneManager()*](http://172.100.10.101:8200/pt-br/pax-docs/IPhoneManager)
{.links-list}

#### IPicc	

Interface de leitor de cartão sem contato, embutido.

Sendo o parametro EPedType, que pode variar:
- EXTERNAL
- INTERNAL

Retorna a Interface IPicc.

- [IPicc *getPicc(EPiccType type)*](http://172.100.10.101:8200/pt-br/pax-docs/IPicc)
{.links-list}

#### IPrinter	
Interface que possibilita a conexão com a funcionalidade de impressão.

Retorna a Interface IPrinter.

- [IPrinter *getPrinter()*](http://172.100.10.101:8200/pt-br/pax-docs/printer)
{.links-list}

#### IPuk	

Interface que possibilita e leitura e escrita de código PUK.
*Pesquise PUK*

Retorna a Interface IPuk.

- [IPuk *getPuk()*](http://172.100.10.101:8200/pt-br/pax-docs/IPuk)
{.links-list}

#### IScanCodec	

Interface de decodificação de digitalização.

Retorna a Interface IScanCodec.

- [IScanCodec *getScanCodec()*](http://172.100.10.101:8200/pt-br/pax-docs/IScanCodec)
{.links-list}

#### IScanner	
Interface de digitalização(SCANNER).


Sendo o parametro EScannerType, que pode variar:
- EXTERNAL
- FRONT
- LEFT
- REAR
- RIGHT

Retorna a Interface IScanner.

- [IScanner *getScanner(EScannerType type)*](http://172.100.10.101:8200/pt-br/pax-docs/IScanner)
{.links-list}

#### IScannerHw	

Interface de digitalização através de hardware externo.

Retorna a Interface IScannerHw.

- [IScannerHw *getScannerHw()*](http://172.100.10.101:8200/pt-br/pax-docs/IScannerHw)
{.links-list}

#### ISignPad	

Interface que possibilita a inserção de assinatura através de hardware externo.

Retorna a Interface ISignPad.

- [ISignPad *getSignPad()*](http://172.100.10.101:8200/pt-br/pax-docs/ISignPad)
{.links-list}

#### ISys	
Interface que possibilita o levantamento de informações do sistema.

Retorna a Interface ISys.

- [ISys *getSys()*](http://172.100.10.101:8200/pt-br/pax-docs/ISys)
{.links-list}

#### IWifiProbe	

Interface que possibilita a verificação de sinal wi-fi.

Retorna a Interface IWifiProbe.

- [IWifiProbe *getWifiProbe()*](http://172.100.10.101:8200/pt-br/pax-docs/IWifiProbe)
{.links-list}



