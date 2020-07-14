---
title: Demo Completa
description: Esse é  a Demo completa desenvolvida pela ITBAM, mostrando todos os métodos encapsulados funcionando.
published: true
date: 2020-07-10T17:45:57.184Z
tags: 
editor: undefined
---



![tela-demo-chip.jpg](/tela-demo-chip.jpg =x400){.align-left}   ![tela-demo.jpg](/tela-demo.jpg =x350){.align-none}  ![a910-pax-printer.png](/a910-pax-printer.png =x330){.align-none}


# Demo  ITBAM :iphone:


> Esta aplicação é uma demonstração de como utilizar os recursos disponíveis na biblioteca (**ModuleAccessLibrary**), cujo  objetivo é facilitar o desenvolvimento para iniciantes.
{.is-info}


- [:iphone: Demo ***Baixe aqui nossa demo completa***](https://git.transire.com.br/SDK/DemoModuleAccess/-/archive/master/DemoModuleAccess-master.zip)
{.links-list}

### TELAS
- [:credit_card: Leitor de Chip  *Demonstra como realizar leitura de dados do chip.* ](#moduloChip)
- [:page_with_curl: Impressora  *Demonstra como imprimir textos, imagem e recibo padrão* ](#modulo_Impressao)
- [:satellite: Leitor de NFC *Ter acesso ao módulo do leitor NFC*](#LeitorNFC)
- [:credit_card: Leitor de Tarja Magnétca *Demostração dos metodos do Leitor de Tarja* ](#LeitorTarja)
- [:camera: Leitor QRcode  *Ter acesso aos métodos de leitura de QRcode* ](#modulo_Qrcode)
{.links-list}


## Leitor de Chip :credit_card: {#moduloChip}

- [x] Escolha a bandeira (Visa ou Mastercard) que deseja realizar a leitura;
- [x] insira o cartão
- [x] clique em LER CARTÃO.

>Confira abaixo a tela de leitura de chip:
{.is-success}

![a910-chip.png](/demo/a910-chip.png =x500){.align-center}  

### Codificação
`Classe`
```kolin
	class ModuloDeLeituraChip(context: Context) 
```

**Ler dados do cartão**
## Tabs {.tabset}
###  Sintaxe

`Método`
```koltin
	 fun lerDadosCartao(aidCard: AIDCard = AIDCard.MASTERCARD): String?
```


### Exemplos de Código

1. Chamada com criação do objeto *ModuloDeLeituraChip* em um *Frament*. (Mastercard)
```koltin
	 val moduloDeLeituraChip = ModuloDeLeituraChip(requireContext())
   val resultado  = modulo.lerDadosCartao()
```
2. Chamada direta (Mastercard):

```koltin
   val dados  = ModuloDeLeituraChip(requireContext()).lerDadosCartao()
```

3. Chamada para leitura de cartão *VISA*:

```koltin
   val dados  = ModuloDeLeituraChip(requireContext()).lerDadosCartao(AIDCard.VISA)
```

> Para usar numa *Activity* basta usar **this** como parâmetro. Exemplo: `val moduloDeLeituraChip = ModuloDeLeituraChip(this)`
{.is-info}


### Código na demo

- Chamada feita na aplicação:

```Kotlin
 btnReadChip.setOnClickListener {

            tvResultChip.text = if(isMastercard())
                ModuloDeLeituraChip(requireContext()).lerDadosCartao()?:"INSIRA O CARTÃO E TENTE NOVAMENTE"
            else
                ModuloDeLeituraChip(requireContext()).lerDadosCartao(AIDCard.VISA)?:"INSIRA O CARTÃO E TENTE NOVAMENTE"
        }
```

- Após clicar no botão *LER CARTÃO*, verifica se é para ler mastercad ou visa, dependendo da resposta será feita uma chamanda diferente. Apos receber o resulado será mostrado no **tvResultChip.text**, caso não retorne nenhum valor o *tvResultChip.text*, será preenchido com *"INSIRA O CARTÃO E TENTE NOVAMENTE"* 


---
- [:credit_card: Mais informações:  *Módulo de chip.* ](http://172.100.10.101:8200/pt-br/modules/chip-reader)
{.links-list}

## Tela de Impressão :page_with_curl: {#modulo_Impressao}

### Impressão de texto
- [x] Defina as configurações desejadas, tamanho da fonte, espaçamento de letras, espaçamento de linhas, espaçamento a esquerda;
- [x] insira  o texto desejado;
- [x] clique no botão IMPRIMIR.


>Confira abaixo a tela de impressão:
{.is-success}

![a910-printer.png](/demo/a910-printer.png =x500){.align-center} 


#### Codificação

`Classe`
```kolin
	class ModuloDeImpressao(private val context: Context) 
```

### Imprimir texto
### Tabs {.tabset}
#### Sintaxe

`Método`
```koltin
	     fun imprimirTexto(
        texto: String?,
        tamanho: TamanhoFonte = TamanhoFonte.NORMAL,
        espacamentoLetras: EspacamentoLetras = EspacamentoLetras.NORMAL,
        espacamentoLinhas: EspacamentoLinhas = EspacamentoLinhas.NORMAL,
        recuoEsquerda: RecuoEsquerda = RecuoEsquerda.TAB_UM
    ) 
```


#### Exemplos de Código

1. Impressão do texto *TEXTO PARA SER IMPRESSO*, com as configurações padrões
```koltin
	ModuloDeImpressao(requireContext()).imprimirTexto("TEXTO PARA SER IMPRESSO")
```
2. Impressão com tamnho da fonte MÉDIA :

```koltin
  ModuloDeImpressao(requireContext()).imprimirTexto("TEXTO PARA SER IMPRESSO",tamanho = TamanhoFonte.MEDIA )
```

3. Impressão com tamanho grande e espaçamento entre linhas grande:

```koltin
    ModuloDeImpressao(requireContext()).imprimirTexto("TEXTO PARA SER IMPRESSO",tamanho = TamanhoFonte.MEDIA, espacamentoLinhas = EspacamentoLinhas.GRANDE )
```

> Para usar numa *Activity* basta usar **this** como parâmetro. Exemplo: `ModuloDeImpressao(this).imprimirTexto("TEXTO PARA SER IMPRESSO")`
{.is-info}


#### Código na demo

- Chamada feita na aplicação:

```Kotlin
btnPrintText.setOnClickListener {
            ModuloDeImpressao(requireContext()).imprimirTexto(
                etText.text.toString(),
                ListConstants.getSizeFontByKey(btnSize.text.toString()),
                ListConstants.getSpaceLettersByKey(btnSpaceLetter.text.toString()),
                ListConstants.getSpaceLinesByKey(btnSpaceLine.text.toString()),
                ListConstants.getSpaceLeftByKey(btnSpaceLeft.text.toString())
            )
        }
```
- Após clicar no botão imprimir, será feita a configuração da impressão de acordo com os textos que estão nos botões e imprimir o valor setado no campo de edição (texto)

---
- [:page_facing_up: Mais informações:  *Módulo de impressão.* ](http://172.100.10.101:8200/pt-br/modules/print-module)
{.links-list}



### Impressão de imagem
- [x] Clique no botão IMAGEM 

#### Codificação

### Imprimir Imagem
### Tabs {.tabset}
#### Sintaxe

`Método`
```koltin
	 fun imprimirImagemPadrao(logo: Int = R.drawable.pax_icon )
```


#### Exemplos de Código

1. Impressão de imagem padrão (Logo da PAX).
```kotlin
	 ModuloDeImpressao(requireContext()).imprimirImagemPadrao()
```
2. Impressão de outra imagem: R.drawable.sua_imagem : `R.drawable.sua_imagem`, imagem que desejas imprimir.

```kotlin
   ModuloDeImpressao(requireContext()).imprimirImagemPadrao(R.drawable.sua_imagem)
```

> Para usar numa *Activity* basta usar **this** como parâmetro. Exemplo: `ModuloDeImpressao(this).imprimirImagemPadrao()`
{.is-info}


#### Código na demo

- Chamada feita na aplicação:

```Kotlin
cvPrintImage.setOnClickListener {
            ModuloDeImpressao(requireContext()).imprimirImagemPadrao()
        }
```
- Após clicar no botão imagem, será impressa o logo da PAX.

---
- [:page_facing_up: Mais informações:  *Módulo de impressão.* ](http://172.100.10.101:8200/pt-br/modules/print-module)
{.links-list}



### Imprimir Recibo Padrão
- [x] Clique no botão RECIBO PADRÃO

#### Codificação

### Tabs {.tabset}
#### Sintaxe

`Método`
```koltin
	  fun imprimirReciboPadrao(comprovante: Comprovante? = null, logo: Int = R.drawable.cielo_logo_new )
```


#### Exemplos de Código

1. Impressão de recibo padrão com logo da cielo (Logo da PAX).
```kotlin
	 ModuloDeImpressao(requireContext()).imprimirReciboPadrao()
```
2. Impressão de recibo padrão seu logo.

```kotlin
   ModuloDeImpressao(requireContext()).imprimirImagemPadrao(R.drawable.sua_imagem)   
```
3. Impressão de recibo padrão com seu logo e dados 
```kotlin
   ModuloDeImpressao(requireContext()).imprimirReciboPadrao(comprovante, R.drawable.seu_logo)
```

> Para usar numa *Activity* basta usar **this** como parâmetro. Exemplo: `ModuloDeImpressao(this).imprimirImagemPadrao()`.
> **comprovante** é um objeto do tipo *Comprovante*
{.is-info}


#### Código na demo

- Chamada feita na aplicação:

```Kotlin
  cvPrintReceiptDefault.setOnClickListener {
            ModuloDeImpressao(requireContext()).imprimirReciboPadrao()
        }

```
- Após clicar no botão RECIBO PADRÃO, irá imprimir um recibo.

```Kotlin
cvPrintReceiptDefaultData.setOnClickListener {
            val comprovante = Comprovante(
                "Crédito",
                "2123131.454545.45455",
                "123478",
                "00.444.555/4565-00",
                "INSTITUTO TRANSIRE",
                "Parque Industrial - Rua Anhandui, 520",
                "1234567891234567",
                "123456",
                "654321",
                "02/06/2020",
                "520,00",
                "MASTERCARD",
                "MANAUS - AM",
                "16:36"
            )
            ModuloDeImpressao(requireContext()).imprimirReciboPadrao(comprovante, R.drawable.stelo_logo)
        }
```

- Após clicar no botão RECIBO PADRÃO COM DADOS, irá imprimir um recibo com os dados acima.

---
- [:page_facing_up: Mais informações:  *Módulo de impressão.* ](http://172.100.10.101:8200/pt-br/modules/print-module)
{.links-list}


## Leitor NFC :satellite: {#LeitorNFC}

- [x] Aproxime o cartão NFC;
- [x] clique em LER CARTÃO.


>Confira abaixo a tela de leitura via NFC:
{.is-success}

![a910-nfc.png](/a910-nfc.png  =x500){.align-center}  

### Codificação
`Classe`
```kolin
	class ModuloDeLeitorNFC(context: Context)
```

**Ler dados do cartão via NFC**
## Tabs {.tabset}
###  Sintaxe

`Método`
```koltin
	fun lerDadoViaNfc(): String?
```


### Exemplos de Código

1. Chamada com criação do objeto *ModuloDeLeitorNFC* em um *Frament*. (Mastercard ou VISA)
```koltin
	 val moduloDeLeitorNFC = ModuloDeLeitorNFC(requireContext())
   val resultado  = modulo.lerDadosCartao().lerDadoViaNfc()
```
2. Chamada direta:

```koltin
   val dados  =  ModuloDeLeitorNFC(requireContext()).lerDadoViaNfc()
```

> Para usar numa *Activity* basta usar **this** como parâmetro. Exemplo: `ModuloDeLeitorNFC(this).lerDadoViaNfc()`
{.is-info}


### Código na demo

- Chamada feita na aplicação:

```Kotlin
 btnReadNFC.setOnClickListener {
           tvResult.text = ModuloDeLeitorNFC(requireContext()).lerDadoViaNfc() ?: "TENTE NOVAMENTE"
        }
```

- Após clicar no botão *LER CARTÃO*, será feito a leitura via nfc. Apos receber o resulado será mostrado no **tvResult.text**, caso não retorne nenhum valor o *tvResult.text*, será preenchido com *"TENTE NOVAMENTE"* 


---
- [:credit_card: Mais informações:  *Módulo de NFC.* ](http://172.100.10.101:8200/pt-br/modules/nfc-module)
{.links-list}




## Leitor de Tarja Magnética :credit_card: {#LeitorTarja}

- [x] clique em LER CARTÃO.
- [x] passe o cartão para fazer a leitura.


>Confira abaixo a tela de leitura via Tarja Magnética:
{.is-success}

![a910-mag.png](/a910-mag.png =x500){.align-center}  

### Codificação
`Classe`
```kotlin
	class ModuloDeTarjaMagnetica(context: Context)
```

**Ler dados do cartão via Tarja**
## Tabs {.tabset}
###  Sintaxe

`Método`
```kotltin
	fun lerTarjaMagnetica(tempoDeEspera: Int = TRES_SEGUNDOS): String?
```


### Exemplos de Código

1. Chamada com tempo de espera padrão (3 segundos)

```koltin
	val dados = ModuloDeTarjaMagnetica(requireContext()).lerTarjaMagnetica()
```
2. Chamada com seu tempo de espera, 5s = 5000.

```koltin
   val dados  =  ModuloDeTarjaMagnetica(requireContext()).lerTarjaMagnetica(5000)
```

> Para usar numa *Activity* basta usar **this** como parâmetro. Exemplo: ` ModuloDeTarjaMagnetica(this).lerTarjaMagnetica()`
{.is-info}


### Código na demo

- Chamada feita na aplicação:

```Kotlin
 btnReadMagnetic.setOnClickListener {
            tvResultMagnetic.text = ModuloDeTarjaMagnetica(requireContext()).lerTarjaMagnetica()?:"TEMPO LIMITE EXCEDIDO!\nPRESSIONE O BOTÃO E PASSE NOVAMENTE O CARTÃO"
        }
```

- Após clicar no botão *LER CARTÃO*,a aplicação ficará esperando por até 3 segundos a passagem do cartão. Caso o tempo seja ultrapassado o **tvResultMagnetic.text**, será preenchido com: *"TEMPO LIMITE EXCEDIDO! PRESSIONE O BOTÃO E PASSE NOVAMENTE O CARTÃO", caso contrário retornar uma string com dados do cartão*

---
- [:credit_card: Mais informações:  *Módulo de Tarja Magnética.* ](http://172.100.10.101:8200/pt-br/modules/magnetic-stripe)
{.links-list}



## Módulo QRcode :camera: {#modulo_Qrcode}

- [x] Clique em Ler QRcode;
- [x] Aproxime o código QRcode na camera.

>  Adicione as dependêcias referente a lib do QRcode.
{.is-warning}

>Confira abaixo a tela de leitura via QRcode:
{.is-success}

![a910-pax-qrcode.png](/a910-pax-qrcode.png =x500){.align-center}


### Codificação
`Classe`
```kotlin
	class ModuloDeQrCode()
```

### Leitura de QRcode
> Nesse caso é necessário usar dois métodos, um para abrir o scanner e outra para obter o valor lido.
{.is-info}
### Tabs {.tabset}
####  Sintaxe

1. Abrir Scanner Activity ou Fragment

`Actitity`
```kotlin
 fun iniciarScanner(activity: Activity)
```

`Fragment`
```kotlin
  fun iniciarScanner(fragment: Fragment)
```

2. Obter Leitura de Dados

```kotlin
  fun lerQrCode(requestCode: Int, resultCode: Int, data: Intent?):String?
```
- use o método `onActivityResult` para receber o retorno dos dados lidos
```kotlin
override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
      
        super.onActivityResult(requestCode, resultCode, data)

    }
```

#### Exemplos de Código

1. Chamada padrão, Activity ou Fragment

```kotlin
	  ModuloDeQrCode().iniciarScanner(this)
```

```kotlin
override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {

        val dados = ModuloDeQrCode().lerQrCode(requestCode, resultCode, data)
        super.onActivityResult(requestCode, resultCode, data)

    }

```
#### Código na demo

      

- Chamada para leitura feita na aplicação em Fragment:

```Kotlin
		btn_ler_qrcode.setOnClickListener {
            ModuloDeLeituraQrCode().iniciarScanner(this)
        }        
```

- Deverá chamar o método `onActivityResult` para receber o retorno dos dados decodificado

```kotlin
override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {

        txtQrcode.text = ModuloDeQrCode().lerQrCode(requestCode, resultCode, data)
        super.onActivityResult(requestCode, resultCode, data)

    }

```
#### Adicionar dependências 

- Adicione essas dependencias em Build.Gradle (Module : App)

```kotlin
		implementation('com.journeyapps:zxing-android-embedded:3.3.0') { transitive = false }
    implementation 'androidx.appcompat:appcompat:1.0.2'
    implementation 'com.google.zxing:core:3.3.0'

```

### Gerar QRCode (texto)
- [x] Adicione o texto que deseja gerar QRCode;
- [x] Clique em CRIAR QRCODE.




### Codificação
### Tabs {.tabset}

#### Sintaxe
`Método`
```kotlin
fun gerarQrCodeString(dado: String, largura: Int = 400, altura: Int = 400): Bitmap?
```
#### Exemplos de Código

1. Chamadas com parâmetros padrões.
```kotlin
val bitmap = ModuloDeQrCode().gerarQrCode("TEXTO A SER GERADO")
imageView.setImageBitmap(bitmap)
```

2. Chamadas com tamanho de 200 x 200.
```kotlin
val bitmap = ModuloDeQrCode().gerarQrCode("TEXTO A SER GERADO", 200, 200)
imageView.setImageBitmap(bitmap)
```

3. Gerar Qr Code a partir de um objeto qualquer:
- Ex: Classe Pessoa. 
```
Pessoa (val nome: String , val idade: String)
```

```kotlin
val pessoa = Pessoa("Nome da Pessoa", 28)
val bitmap = ModuloDeQrCode().gerarQrCode(pessoa, 200, 200)
imageView.setImageBitmap(bitmap)

```

#### Código na demo

- Chamada feita pela aplicação
```kotlin
btn_ler_qrcode.setOnClickListener {
            ModuloDeQrCode().iniciarScanner(this)
        }

```
- Chamada responsável pela captura de dados 

```kotlin
override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {

        textQRcode.text =  ModuloDeQrCode().lerQrCode(requestCode, resultCode, data)

        super.onActivityResult(requestCode, resultCode, data)
    }
```









