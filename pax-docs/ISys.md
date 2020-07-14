---
title: ISys
description: Interface para acessar funções do próprio sistema da máquina 
published: true
date: 2020-07-07T12:57:34.790Z
tags: 
editor: undefined
---

# ISys
>`public interface ISys`

Interface utilizada para acessar as funções do sistema da máquina. 

# Sumário de Métodos

Modificador e Tipo | Método | Descrição |
-----------|----------|-------|
`boolean`			  | `beep(EBeepMode mode, int timeMs)`   		| Operação de campainha
`void`			 		| `beep(java.lang.String params)`   		| Grava o código na track 1|
`boolean`			  | `checkPermission(String packageName,String usesPermission)`  		  | Pega a track 2
`boolean`			  	| `	disableKeyEvent()`  		  | Grava o código na track 2
`void`			  | `	disablePosMenu(java.util.Map<PosMenu,java.lang.Boolean> posMenu)`  		  | Pega a track 3
`boolean`			  	| `enableADBAndMTP(boolean enable)` 		  | Grava o código na track 3
`boolean`			  | `enableKeyEvent()`   		| Pega a track 1|
`void`			 		| `enableNavigationBar(boolean enable)`   		| Grava o código na track 1|
`void`			  | `enableNavigationKey(ENavigationKey key, boolean enable)`  		  | Pega a track 2
`void`			  	| `enablePowerKey(boolean enable)`  		  | Grava o código na track 2
`void`			  | `enableStatusBar(boolean enable)`  		  | Pega a track 3
`int`			  	| `getAppLogs(String storePath, String startDate, String endDate)`  | Grava o código na track 3
`BaseInfo`			  	| `getBaseInfo()` 		  | Leia as informações da base. |
`String`			  		| `getDate()` 		  | Obter data |
`String`			  		| `getDevInterfaceVer()`   		| Obter o número da versão da interface do dispositivo  |
`int`			 					| `getPedMode()`   		| Obter modo PED | 
`String`					  | `getPN()`  		  |Obter número PN |
`byte[]`			 		 	| `getRandom(int len)`  		  | O sistema gera um número aleatório de bytes |
`String`					  | `getSystemLanguage()`  		  | Obter idioma do sistema|
`java.util.Map<ETermInfoKey,java.lang.String>`		| `getTermInfo()`  | Obter informações do terminal |
`byte[]`			  	| `getTermInfoExt()` 		 | Obter informações estendidas sobre o terminalFormato: xml | 
`int	`			  		| `installApp(java.lang.String path)` | Instale aplicativos silenciosamente |		 
`boolean`			  	| `isDebug()`   		|
`boolean`			 		| `isNavigationBarEnabled()` |Determinar se o dispositivo ativa a barra de navegação|
`boolean`				  | `isNavigationBarVisible()` |Determinar se o dispositivo exibe a barra de navegação |
`boolean`			 	 	| `isNavigationKeyEnabled(ENavigationKey key)`  		  |Determinar se o dispositivo habilita o botão de destino |
`boolean`				  | `isOnBase()`  		  | Veja se a base está no lugar.|
`boolean`	       	| `isPowerKeyEnabled()`  | Determinar se o dispositivo tem o botão liga / desliga ativado |
`boolean`			  	| `isStatusBarEnabled()` 		  | Determinar se o dispositivo está ativado na barra de status |
`boolean`			  		| `isStatusBarVisible()` 		  | Determinar se o dispositivo exibe a barra de status |
`void`			  	| `ledControl(byte ledIndex, byte mode)`  		| Controlar o status ligado e desligado de 4 luzes LED |
`void`			 		| `lightControl(byte type, byte mode)`   		| Controla indicador da luz do dispositivo  |
`String`				  | `readTUSN()`  		  | Leia o número de série exclusivo da UnionPay do sistema do terminal. |
`void`			 	 	| `reboot()`  		  | Reiniciar |
`void`				  | `resetStatusBar()`  		 |DESCONTINUADA
`void`	       	| `setDate(java.lang.String date)`  | Defina a data e a hora do sistema |
`void`			  	| `setScreenBrightness(int level)` 	 | Definir brilho da tela |
`void`			  		| `setSettingsNeedPassword(boolean need)` 		  | Defina se é necessário usar uma senha ao entrar na interface de configuração |
| `int`      |  `setSystemLanguage`																					| Define idioma
| `void`     | `setTimeZone(java.lang.String timeZone)`                     | Define o fuso horário                          |
| `void`     | `showNavigationBar(boolean show)`                            | Exibe a barra de Nave gação                   |
| `void`     | `showStatusBar(boolean show)`                                | Exibe a barra de status                        |
| `void`     | `shutdown()`                                                 | Desliga                                        |
| `boolean`  | `switchPrintService(Context context,String pkg, String cls, boolean onOff)` | Habilitar ou Desabilita o serviço de impressão |
| `boolean`  | `switchSimCard(int num)`                                     | Altera o SIM                                   |
|`void	` | `switchTouchMode(ETouchMode touchMode)`                      | Muda o modo de operação do touch               |
| `int`      | `uninstallApp(java.lang.String packgeName)`                  | Desinstala aplicativos silenciosamente         |
| `int`      | `updateFirmware(java.lang.String path)`                      | Atualiza Firmware                              |
| `void	` | `writeCSN(java.lang.String csn)`                             | Escreve CSN                                    |

# Detalhe dos Métodos

## beep

`boolean beep(EBeepMode mode,int timeMs)`


Operação de campainha.

**Parametros**
> `mode - EBeepMode`
> `timeMs - Lasting time of beep`

## beep

`void beep(java.lang.String params)`


Bip com a lista de parâmetros de frequência.

**Parametros**
> `String` - `params`

O formato da lista de frequências é "frequência: duração do tempo; frequência: duração do tempo ...". A unidade de frequência da frequência de áudio é Hertz, a faixa efetiva é de 50 a 3000 e a duração do tempo é milissegundo. para 100 conjuntos de frequência. O parâmetro da lista de frequências é "750: 100; 1500: 200", representando 100 milissegundos a 750 Hertz e, em seguida, reproduzindo 200 milissegundos a 1500 hertz.

## checkPermission
`boolean checkPermission (String packageName, String usesPermission)`

Para verificar se o APK tem permissão de operação por dispositivo fornecido.

**Parametros**
> `packageName` - `Nome do pacote`
>`usesPermission` - `Usa o nome da permissão`

**Retorna**
> `true` - `Operação realizada`
>`false` - `Operação falhou`

## disableKeyEvent

`boolean disableKeyEvent ()`

Desativar o teclado físico, aplique apenas ao terminal com teclado.

**Retorna**
> `true` - `Operação realizada`
>`false` - `Operação falhou`

## enableADBAndMTP
`boolean enableADBAndMTP ( boolean enable)`
 
 Defina se deseja permitir ADB e MTP. Se a verificação de permissão estiver ativada, adicione as seguintes permissões em AndroidManifest: "com.pax.permission.USB_SECURITY".

**Parametros**
>`enable` - `	True: ativar ADB e MTP;`
	`       		False: desativar ADB e MTP;`
  
  **Retorna**
> `true` - `Operação realizada`
>`false` - `Operação falhou`

## enableKeyEvent
`boolean enableKeyEvent()`
  
Ativar o teclado físico, aplique apenas ao terminal com teclado.

  **Retorna**
> `true` - `Operação realizada`
>`false` - `Operação falhou`

## enableNavigationBar
`void enableNavigationBar(boolean enable)`

Defina para ativar NavigationBar ou não.

**Parametros**
>`enable` - `True: ativar;`
	`       	False: desativar;`
  
## enableNavigationKey
  `void enableNavigationKey(ENavigationKey key,boolean enable)`
  
  Defina para ativar NavigationBar ou não.
  
  **Parametros**
 > key - ENavigationKey NavigationKey
					BACK - Chave para voltar
					HOME - Chave para voltar pra tela home
					RECENT - Chave para paginas recentes
      
      
 >flag - true ou false
 
## enablePowerKey
 `void enablePowerKey (boolean enable)`
 
 Defina para ativar ou desativar o PowerKey.
 
 **Parametros**
 >`enable` - `True: ativar;`
	`       	False: desativar;`
  
## enableStatusBar
  `void enableStatusBar(boolean enable)`
  
  Defina para ativar o statusBar ou desativar.
   
 **Parametros**
 >`enable` - `True: ativar;`
	`       	False: desativar;`
  
  
## getAppLogs
  `int getAppLogs(String storePath,String startDate,endDate)`
  
  **Parametros**
 >`storePath` - Caminho de armazenamento de log
`startDate` - Formato: AAAA-MM-DD
`endDate` - Format:YYYY-MM-DD

**Retornos**
>`0` - Sucesso
 `1` - Falhou
  
  
  
## getBaseInfo()	

`BaseInfo	getBaseInfo()`	

Lê as informações básicas.

**Retorna**

> BaseInfo

### getDate()		

`String	getDate()`		

Obtém data e hora do terminal.

**Retorna**

> String

No formato : Format: YYYYMMDDhhmmss(for example:"20130606173737" = Thu Jun 06 17:37:37 CST 2013)

## getDevInterfaceVer()		

`String	getDevInterfaceVer()`			

Obtêm a versão da interface do dispositivo.

**Retorna**

> String

A versão da interface do dispositivo.

## getPedMode()			

`int	getPedMode()	`			

Obtêm o modo PED.

**Retorna**

> Int

1 - Modo compartilhado do PED

2 - Modo de Isolamento do PED

3 - Modo misto do PED

## getPN()		

`String	getPN()`				

Obtêm o PN do dispositivo.

**Retorna**

> String  : PN

## getRandom(int len)			

`byte[]	getRandom(int len)`				

Gera número aleatório de bytes do tamanho especificado.

**Parâmetros**

> len : o tamanho para a geração de um número aleatório [0 - 65535] 

## getSystemLanguage()		

`String	getSystemLanguage()`	

Obtêm o idioma do sistema.

**Retorna**

> String 

O idioma do sistema.

## getTermInfo()			

`java.util.Map<ETermInfoKey,java.lang.String>	getTermInfo()`	

Obtêm informações do terminal.

**Retorna**

> ETermInfoKey 

## getTermInfoExt()			

`byte[]	getTermInfoExt()	`	

Obtêm informações do terminal externo em formato XML.

**Retorna**

> byte[]

tag : 

- FlashSize
- SdramSize
- BaseFlashSize
- BaseSdramSize
- BaseSN
- BaseEXSN
- BaseBIOS
- BaseMAIN
- BaseDRIVER
- BaseType
- BaseMachineType
- RFChip
- BASEFONTSIZE
- WNETVer
- IMEI
- IMSI
- MonInfo
- TIDKeyState
- PRINTER
- APPnName:n[0~23]
- APPnSig:n[0~23]
- UsPukSig
- MonSig



## installApp(java.lang.String path)			

`int installApp(java.lang.String path)	`				

Instala aplicação.

**Parâmetros**

> path : o caminho absoluto do APK.

**Retorna**

> Int 

- 0 : sucesso 
- Qualqre outro : falha
  - -101:UPDATE_UNKNOWN_ERR
  - -99:UPDATE_PERMISSION_ERROR
  - -25:INSTALL_FAILED_VERSION_DOWNGRADE
  - -22:PKG_OR_CLASS_NAME_ERROR
  - -21:FILE_NOT_READ_EXIST
  - -11:GET_SUBID_ERROR
  - -8:UPDATE_MODEM_ERR
  - -7:UPDATE_CUSTOMER_ERR
  - -6:UPDATE_WRITE_PUK_ERR
  - -5:UPDATE_WRITE_SP_IMG_ERR
  - -4:UPDATE_RPC_OPEN_ERR
  - -3:UPDATE_VERIFY_ERR
  - -2:UPDATE_UNZIP_ERR
  - -1:UPDATE_PACKAGE_ERR
  - 1:SERVICE_NOT_AVAILABLE
  - 2:INSTALL_FAIL
  - 3:TIMEOUT_ERR
  - 4:READ_DATA_FAIL
  - 5:NO_USBSECURITY_PERMISSION

## isDebug()			

`boolean	isDebug()`				

Verifica se está em modo debug.

**Retorna**

> Boolean

true : modo debug

false : modo release

## isNavigationBarEnabled()		

`boolean	isNavigationBarEnabled()`			

Verifica se a NavigationBar está habilitada ou desabilitada.

**Retorna**

> Boolean

true :  habilitada

false : desabilitada

## isNavigationBarVisible()		

`boolean	isNavigationBarVisible()`				

Verifica se a NavigationBar é visível ou invisível.

**Retorna**

> Boolean

true :  visível

false : invísivel

## isNavigationKeyEnabled(ENavigationKey key)			

`boolean isNavigationKeyEnabled(ENavigationKey key)	`			

Verifica se a NavigationBar está habilitada ou desabilitada..

**Parâmetro**

> key - ENavigationKey

**Retorna**

> Boolean

true :  habilitada

false : desabilitada

## isOnBase()		

`boolean	isOnBase()`			

Verifica se a base está ou não em posição.

**Retorna**

> Boolean

true :  está

false : não está


## isPowerKeyEnabled
boolean isPowerKeyEnabled()

Verifica se a chave de energia está habilidada ou não.

**Retorna**
> `true` -  Habilitada
> `false` - Desabilitada
---

## isStatusBarEnabled
boolean isStatusBarEnabled()

Verifica se a barra de navegação está habilidada ou não.

**Retorna**
> `true` -  Habilitada
> `false` - Desabilitada
---

## ledControl
void ledControl(byte ledIndex,
                byte mode)

Controla  4 Leds,  para ligado ou desligado, lembrando que atualmente suporta apenas A90, E500 do quais o E500 pode controlar apenas a luz azul.

**parâmetros**
> `ledIndex` -  indice  do Led
- BIT0 Led vermelho
- BIT1 Led verde
- BIT2 Led amarelo
- BIT4~BIT7 reserva
{.grid-list}

> `mode` - modo
- 0 : luz desligada
- 1: luz ligada
- 2- cintilação (temporariamente não realizado)
{.grid-list}
---

## lightControl

void lightControl(byte type,
                  byte mode)

Controla notificação da luz do dispositivo.

**parâmetros**
> `type` - Tipo de notificação de Luz
- 0x01 cartão magnético
- 0x02 cartão IC
- 0x03 cartão RF
- 0x04 PED
- 0x05 impressão digital
- 0x06 camera
- 0x07 scaner
- 0x08 impressora
{.grid-list}
> `mode` - modo de notificação de luz
- High 4 : indíce da notificação, padrão é 0
- Low 4 : 0 fechar 1: abrir
{.grid-list}

O relacionamento entre o modelo de produto específico e o indicador é mostrado na tabela a seguir:

 Modelo do Produto | Tipo de notificação de luz | Modo de notificação de luz 
-----------|----------|-------|
`PX7A` 	 | `cartão magnético card(0x01)`   |`0:  luz verde  1: luz vermelha`|
`PX7A`	 | `cartão IC card(0x02)`|`0:  luz verde  1: luz vermelha` |
`PX7A`	 | `cartão RF card(0x03)`|`0:  logo`|

---

## readTUSN
java.lang.String readTUSN()

Lê  TUSN.

**Retorna**
> TUSN
---

## reboot
void reboot()

Reinicia o dispositivo.

---

## resetStatusBar
void resetStatusBar()

> Descontinuada

Redefine a barra de status.

---

## setDate
void setDate(java.lang.String date)

Configura data e hora do sistema. O dia da semana será calculado automaticamente.

**parâmetro**
> `date` ponteiro para parâmetro de data e hora.  Fomato : YYMMDDhhmmss

---

## setSettingsNeedPassword
void setSettingsNeedPassword(boolean need)

Configura a senha necessária para acessar as configurações.

**parâmetro**
> `need` -

- true  -- necessário
- false -- não necessário
{.grid-list}

## setSystemLanguage

int setSystemLanguage(java.util.Locale locale)

Configura o idioma do sistema.

**parâmetro**
> `locate` - Localidade

**Retorna**
> `0` - sucesso
> `1` - falhou

---

## setTimeZone(String timeZone)
`void setTimeZone(java.lang.String timeZone)`

Define o fuso horário.

**Parâmetros**

> timeZone - Formato: continente / cidade (por exemplo: Brasil / Brasilia)

---

## showNavigationBar(boolean show)
`void showNavigationBar(boolean show)`

Exibe a barra de navegação.

**Parâmetros**

> show - true ou false

---

## showStatusBar(boolean show)
`void showStatusBar(boolean show)`

Exibe a Barra de Status.

**Parâmetros**
> show - 
> true - Disponível
> false - Não Disponível
> 
---

## shutdown()
`void shutdown()`

Desliga.

---

## switchPrintService(Context context,String pkg, String cls, boolean onOff)
`boolean switchPrintService(Context context,String pkg, String cls, boolean onOff)`

Habilita ou desabilita o serviço de impressão.

**Parâmetros**
> context - Contexto
> pkg - Nome do Pacote do serviço de impresssão
> cls - Nome da classe do serviço de impresssão
> `boolean`  onOff - Switch
> `true` - Liga
> `false`: Desliga

**Retorna**
> Resultado - `true` - Sucessp
> `false`  -falha

---

## switchSimCard(int num)
`boolean switchSimCard(int num)`

Muda o SIM.

**Parâmetros**
> num - 1 ou 2, suporta apenas 2 cartões SIM
> 

**Retorna**
> `true` - Sucesso
> `false` - Caso contrário
> 
---

## switchTouchMode(ETouchMode touchMode)
`void switchTouchMode(ETouchMode touchMode)`

Muda o modo de operação do touch.

**Parâmetros**
> touchMode - `ETouchMode` touchMode 
> PEN - Caneta
> FINGER - Dedo

---

## uninstallApp(String packgeName)
`int uninstallApp(java.lang.String packgeName)`

Desinstala aplicativos silenciosamente.

**Parâmetros**
> packageName - Nome do Pacote

**Retorna**
> 0:success other:failed
> -101:UPDATE_UNKNOWN_ERR
> -99:UPDATE_PERMISSION_ERROR
> -25:INSTALL_FAILED_VERSION_DOWNGRADE
> 22:PKG_OR_CLASS_NAME_ERROR
> 21:FILE_NOT_READ_EXIST
> 11:GET_SUBID_ERROR
> 8:UPDATE_MODEM_ERR
> 7:UPDATE_CUSTOMER_ERR
> 6:UPDATE_WRITE_PUK_ERR
> 5:UPDATE_WRITE_SP_IMG_ERR
> 4:UPDATE_RPC_OPEN_ERR
> 3:UPDATE_VERIFY_ERR
> 2:UPDATE_UNZIP_ERR
> 1:UPDATE_PACKAGE_ERR
> 1:SERVICE_NOT_AVAILABLE
> 2:INSTALL_FAIL
> 3:TIMEOUT_ERR
> 4:READ_DATA_FAIL
> 5:NO_USBSECURITY_PERMISSION

---

##  updateFirmware(String path)
`int updateFirmware (java.lang.String path)`

Atualiza o firmware.

**Parâmetros**
> path - caminho absoluto do Firmware

**Retorna**
> 0:success other:failed
> -101:UPDATE_UNKNOWN_ERR
> -99:UPDATE_PERMISSION_ERROR
> -25:INSTALL_FAILED_VERSION_DOWNGRADE
> 22:PKG_OR_CLASS_NAME_ERROR
> 21:FILE_NOT_READ_EXIST
> 11:GET_SUBID_ERROR
> 8:UPDATE_MODEM_ERR
> 7:UPDATE_CUSTOMER_ERR
> 6:UPDATE_WRITE_PUK_ERR
> 5:UPDATE_WRITE_SP_IMG_ERR
> 4:UPDATE_RPC_OPEN_ERR
> 3:UPDATE_VERIFY_ERR
> 2:UPDATE_UNZIP_ERR
> 1:UPDATE_PACKAGE_ERR
> 1:SERVICE_NOT_AVAILABLE
> 2:INSTALL_FAIL
> 3:TIMEOUT_ERR
> 4:READ_DATA_FAIL
> 5:NO_USBSECURITY_PERMISSION

---

## writeCSN()
`void writeCSN(String csn)`

Escreve CSN.

**Parâmetros**

> csn - 128 bytes

---











