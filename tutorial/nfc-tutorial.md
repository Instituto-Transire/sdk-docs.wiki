---
title: Criando app para leitura de NFC
description: 
published: true
date: 2020-06-15T19:31:11.983Z
tags: 
editor: undefined
---

# Criando um app para leitura de NFC
 Antes de iniciar os passos a seguir, você deve ter configurado com sucesso seu ambiente pelo link  [configurar novo projeto](http://172.100.10.11:8082/pt-br/tutorial/project-config).
 
  ## Aplicativo que vamos desenvolver
- Nosso objetivo é desenvolver um app capaz de ler as informações estáticas presentes em um cartão NFC (**IPicc, IDal e NeptuneLiteUser**).

> A interface faz uso de comandos APDU para comunicação com cartões NFC, o mesmo utilizado nos chip EMV, para compreender melhor o uso do protocolo acesse [aqui](http://planetsmartcards.blogspot.com/2010/12/emv.html). 
>O formato de comunicação é conhecido como [BER-TLV](https://paymentcardtools.com/emv-tlv-parser).
> Explicações mais detalhadas sobre o fluxo criado [aqui](http://werner.rothschopf.net/201703_arduino_esp8266_nfc.htm).

> A aplicação foi executada na máquina de modelo **A920, A910 e A50**
 A aplicação foi projetada tendo em vista a bandeira MASTERCARD
{.is-warning}
  ## Desenvolvimento
 
  ### 1. Criar projeto 
 O projeto já deve ter sido criado  [criar projeto](/tutorial/project-config).
 
 > Adicione a permissão de acesso ao leitor de tarja no arquivo AndroidManifest.xml: 
{.is-warning}

```xml
      <uses-permission android:name="com.pax.permission.PICC"/>
```
 
### 2. Alterar layout da Main principal
 Após o projeto ser criado, vá no diretório *res/activity_main.xml*, e modifique-o para o código a seguir: 
 
 <article>
  <details>
    <summary>Código completo:</summary>    			
<div> 
  
```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <ScrollView
        android:id="@+id/scrollView2"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent">

        <androidx.constraintlayout.widget.ConstraintLayout
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            app:layout_constraintEnd_toEndOf="@+id/TV_PICC"
            app:layout_constraintStart_toEndOf="@+id/TV_PICC">

            <TextView
                android:id="@+id/TV_PICC"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_marginTop="100dp"
                android:text="Aguardando leitura"
                app:layout_constraintEnd_toEndOf="parent"
                app:layout_constraintStart_toStartOf="parent"
                app:layout_constraintTop_toTopOf="parent" />

            <Button
                android:id="@+id/btn_PICC"
                android:layout_width="176dp"
                android:layout_height="48dp"
                android:layout_marginTop="32dp"
                android:layout_marginBottom="32dp"
                android:text="Ler cartão"
                app:layout_constraintBottom_toBottomOf="parent"
                app:layout_constraintEnd_toEndOf="parent"
                app:layout_constraintStart_toStartOf="parent"
                app:layout_constraintTop_toBottomOf="@+id/TV_PICC" />
        </androidx.constraintlayout.widget.ConstraintLayout>
    </ScrollView>

</androidx.constraintlayout.widget.ConstraintLayout>
``` 
</div>
  </details>
</article>

### 3. Criação da classe PiccTester.kt

> Para manipular as funções da interface *IPicc*, será necessário criar uma classe que chamaremos de PiccTester.kt. 
> Apenas por questão de organização iremos criar um **Package**, para isso clique com botão direito no diretorio principal ex: *com/exemplo/test_ipicc ->  New -> Package*, você pode dar o nome de **base**
{.is-info}

1. Vamos criar nossa classe PiccTester.kt, para isso vá no diretório base e : *clique com botão direito -> New -> Koltin File/ Class-> escolha a opção Class-> e digite PiccTester*

1. Com a classe criada precisaremos modificá-la para atender nossa demanda.
  - 2.1 A classe *PiccTester* precisa receber um context para podermos criar uma instância da Classe **IDAL**, esta é responsável por acessar todas as interfaces de hardware disponíveis ex: (CHIP, PRINTER,LEITOR DE CARTÃO MAGNÉTICO, ETC.).
 
 - 2.2 No entanto para acessar a classe *IDAL*, também precisaremos usar a classe **NeptuneLiteUser**, será por meio desta que poderemos instanciar um objeto da classe IDAL.

  - 2.3 E por fim precisaremos de uma instância da própria classe *IPicc*, esta por sua vez possui todos os métodos diponíveis relacionados a leitura de cartões NFC.
 ```kotlin
 object PiccTester {
 
     private var picc: IPicc? =null;
     private var dal: IDAL? = null
     private var neptuneLiteUser: NeptuneLiteUser? = null
 ```

- 2.4 Agora vamos criar um método para criação dos objetos em si, o chamaremos de setup() segue o código:
 ```kotlin
 fun setup(context: Context) {
         neptuneLiteUser = NeptuneLiteUser.getInstance()
         if (neptuneLiteUser != null) {
             try {
                 dal = neptuneLiteUser!!.getDal(context)
             } catch (e: Exception) {
                 e.printStackTrace()
             }
         } else {
             Log.e("neptuneLiteUser", "neptuneLiteUser NULL")
         }
         if (dal != null) {
             picc = dal!!.getPicc(EPiccType.INTERNAL)
         } else {
             Log.e("dal", "dal NULL")
         }
     }
 ```
> Note que aqui o contexto é um parametro da função, o qual será utilizado pela classe IDAL, como citado anteriormente.

 - 2.5 A partir de agora iremos criar alguns métodos apenas para tratar as chamadas aos métodos da *IPicc:
- Segue o código completo:

 <article>
  <details>
    <summary>Código completo:</summary>    			
<div> 
  
```kotlin  
 object PiccTester {
 
     private var picc: IPicc? =null;
     private var dal: IDAL? = null
     private var neptuneLiteUser: NeptuneLiteUser? = null
 
     fun setup(context: Context) {
         neptuneLiteUser = NeptuneLiteUser.getInstance()
         if (neptuneLiteUser != null) {
             try {
                 dal = neptuneLiteUser!!.getDal(context)
             } catch (e: Exception) {
                 e.printStackTrace()
             }
         } else {
             Log.e("neptuneLiteUser", "neptuneLiteUser NULL")
         }
         if (dal != null) {
             picc = dal!!.getPicc(EPiccType.INTERNAL)
         } else {
             Log.e("dal", "dal NULL")
         }
     }
 
     fun open() {
         try {
             picc!!.open()
         } catch (e: PiccDevException) {
             e.printStackTrace()
         }
     }
 
     fun close() {
         try {
             picc!!.close()
         } catch (e: PiccDevException) {
             e.printStackTrace()
         }
     }
 
     fun detect(mode: EDetectMode?): PiccCardInfo? {
         return try {
             val cardInfo = picc!!.detect(mode)
             cardInfo
         } catch (e: PiccDevException) {
             e.printStackTrace()
             null
         }
     }
 
     fun isoCommand(cid: Byte, send: ByteArray?): ByteArray? {
         return try {
             val isoCommand = picc!!.isoCommand(cid, send)
             isoCommand
         } catch (e: PiccDevException) {
             e.printStackTrace()
             null
         }
     }
 
 }
  
```  
 </div>
   </details>
</article>

### 4. Criação da classe Convert.kt
> Como a função `isoCommand` recebe e retorna valores em array de bytes e a maior partes das referências ao comandos apdu se dão em formato hexadecimal se criará uma classe que chamaremos de Convert.kt para converter valores de um formato para outro.
> Apenas por questão de organização iremos criar um **Package**, para isso clique com botão direito no diretorio principal ex: *com/exemplo/test_icc ->  New -> Package*, você pode dar o nome de **utils**.
{.is-info}

1. Vamos criar nossa classe `Converter.kt`, para isso vá no diretório base e : `clique com botão direito` -> `New` -> `Koltin File/ Class`-> `escolha a opção Class`-> e digite **Convert**

1. Criaremos os métodos para converter de um array de bytes para um string hexadecimal e do contrário também

1. Criaremos também um método para formatação de string para separar elementos das respostas inserindo um caracter no intervalo correspondente ao pacote de dados
```kotlin
 object Convert{

     fun insert(text: String?, insert: String, period: Int): String {
        val p: Pattern = Pattern.compile("(.{$period})", Pattern.DOTALL)
        val m: Matcher = p.matcher(text)
        return m.replaceAll("$1$insert")
    }

    fun byteArrayToHexString(bytes: ByteArray): String {
        val hexArray = "0123456789ABCDEF".toCharArray()
        val hexChars = CharArray(bytes.size * 2)
        for (j in bytes.indices) {
            var v = 0

            v = (bytes[j] and 0xFF.toByte()).toInt()


            hexChars[j * 2] = hexArray[(v and 0xF0) ushr 4]
            hexChars[j * 2 + 1] = hexArray[v and 0x0F]
        }
        return String(hexChars)
    }

    fun hexStringToByteArray(s: String): ByteArray? {
        val len = s.length
        val data = ByteArray(len / 2)
        var i = 0
        while (i < len) {
            data[i / 2] = ((Character.digit(s[i], 16) shl 4)
                    + Character.digit(s[i + 1], 16)).toByte()
            i += 2
        }
        return data
    }
}
```

### 5. Criaçao das classes de modelo
#### 5.1 ApduResponse
Dentro do protocolo APDU as reposta são encapsuladas de forma em que sempre os dois últimos bytes correspondem ao status da resposta e o restante aos dados retornados.
Para simplificar esta divisão e validar respostas criou-se uma classe para representar estas respostas:
```kotlin
class ApduResponse(){
    lateinit var data:ByteArray;
    lateinit var status: ByteArray;

    constructor( HexResponse:ByteArray?) : this() {
        HexResponse?.let {
            data = it.copyOfRange(0,it.size-2)
            status = it.copyOfRange(it.size-2,it.size)
        }
    }
}
```
#### 5.2 AFL
Durante a leitura das opções de processamento o cartão retorna valores conhecidos como **Application Interchange Profile (AIP)** e o **Application File Locator (AFL)**, sendo este último usado para indicar ao Terminal arquivos públicos AEF necessários para a conclusão de uma Transação de Créditos.
Os pacotes dentro do **AFL** são compostos por 8 bytes divididos da seguinte forma:
- [0-1] - Short File Identification ( SFI ).
- [2-3] - Primeiro registro sob este SFI.
- [4-5] - Último registro sob este SFI.
- [6-7] - Quantidade de registros usados para Autenticação offline.

Para simplificar a manipulação deste tipo de pacote criou-se as seguintes classes:

Classe **AFL:**
```kotlin
class AFL(val data: MutableList<DataAFL>) {
}
```
Classe **DataAFL:**

```kotlin
class DataAFL(val sfi: ByteArray?, val firstRecord: ByteArray?, val lastRecord: ByteArray?, val authRecordCount: ByteArray? ){
}
```
### 6. Atualização da MainActivity.kt

Para lidar com as informações que serão impressas na tela se utilizou um `Handler` o que será útil caso o usuário queira utilizar Threads em alguma outra aplicação.
```kotlin
    private val handler = object : Handler() {
        override fun handleMessage(msg: Message) {
            when (msg.what) {
                0 -> TV_PICC.text = msg.obj.toString()
                else -> {
                }
            }
        }
    }
```

Em seguida, criamos um método que será responsável por adquirir as opções de processamento e  registrar os AFLs retornados em uma variável

```kotlin
    fun getAFL(): AFL {

        // GET PROCESSING OPTIONS
        val option = hexStringToByteArray("80A8000002830000")
        val isoRes2 = PiccTester.isoCommand(0,option)

        val dataN: MutableList<DataAFL> = mutableListOf()

        val apduRes = ApduResponse(isoRes2)
        if(byteArrayToHexString(apduRes.status) == "9000"){

            var s  = byteArrayToHexString(apduRes.data)

            //TAG 94 stands for AFL
            s = s.substring(s.lastIndexOf("94")+4)

            // insert a break line after each aflData
            s = Convert.insert(s, " \n", 8)

            // get aflData array splitting by break lines
            val afl = s.split("\n")

            for (data in afl){
                if(data.isNotEmpty()){
                    val sfi = hexStringToByteArray(data.substring(0..1))
                    val firstRecord = hexStringToByteArray(data.substring(2..3))
                    val lastRecord = hexStringToByteArray(data.substring(4..5))
                    val authRecordCount = hexStringToByteArray(data.substring(6..7))
                    val dataAFL =  DataAFL(sfi,firstRecord,lastRecord,authRecordCount)
                    dataN.add(dataAFL)
                }
            }
        }
        return AFL(dataN)
    }
```
Então, criaremos uma função para retornar em formato de String os registros lidos para cada SFI.
> Note que retornamos os valores em formato hexadecimal, porém estes poderiam ser convertidos em formato `ISO8859`.
```kotlin
    fun getData( dataAFL: DataAFL):String{
        var str = ""
        var i = BigInteger(dataAFL.firstRecord)

        while(i <= BigInteger(dataAFL.lastRecord)){

            val p1 = byteArrayToHexString(i.toByteArray())
            val bigIntSFI = BigInteger(dataAFL.sfi).or((4).toBigInteger())
            val p2 = byteArrayToHexString(bigIntSFI.toByteArray())

            //READ RECORD in Record: p1 and  SFI: p2
            val command = hexStringToByteArray("00B2"+p1+p2+"00")
            val isoRes = PiccTester.isoCommand(0,command)
            val apduRes = ApduResponse(isoRes)

            if(byteArrayToHexString(apduRes.status) == "9000"){
                str+= "\nRecord: $p1 SFI: $p2 - data: ${byteArrayToHexString(apduRes.data)}\n"
//                    str+= "\nRecord: "+ p1 + " SFI: " + p2 +" - " + String(apduRes.data,Charsets.ISO_8859_1) +"\n"
            }
            i++
        }

        return str
    }
```

Logo após, implementamos as funções acima dentro do método nfcRead, o qual será chamado  durante o evento de click do botão.

```kotlin
   fun nfcRead(){
        val cardInfo = PiccTester.detect(EDetectMode.ISO14443_AB)
        cardInfo?.let {
            // AID mastercard
            val aid = hexStringToByteArray("00A4040007A000000004101000")

            //PPSE 2PAY.SYS.DDF01 in byte format
           // val aid = hexStringToByteArray("00A404000E325041592E5359532E444446303100")
            val isoRes = PiccTester.isoCommand(0, aid)
            var apduResponse = ApduResponse(isoRes)

            apduResponse.data?.let {
                var textResponse  = byteArrayToHexString(it)
                var textToPrint = "File Control Information: $textResponse Status: ${byteArrayToHexString(apduResponse.status)}"

                val aflC = getAFL()

                for(data in aflC.data){
                    textToPrint+= getData(data)
                }

                Message.obtain(handler, 0, textToPrint).sendToTarget()
            }

        }
    }
```

O primeiro comando `"00A4040007A0000000043060"` seleciona uma aplicação pelo Aplication Identifier (AID) específico da bandeira MASTERCARD e retorna File Control Information (FCI), o qual informa inicialmente as preferências de linguagem do Cartão.
Feito isso, segue-se o fluxo retonando o objeto AFL e lendo-se os registro contidos em cada SFI.

Segue abaixo o método `onCreate`, onde é passado o contexto da aplicação por meio do método `setup` e onde se inicia a conexão com o leitor NFC:
```kotlin
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        PiccTester.setup(applicationContext)

        PiccTester.open()

        btn_PICC.setOnClickListener {
            TV_PICC.text = "aguardando..."
            nfcRead()
        }
    }
```

Por fim, segue o método `onDestroy`, onde se encerra a conexão com o leitor NFC ao se sair do app:
```kotlin
   override fun onDestroy() {
        super.onDestroy()
        PiccTester.close()
    }
```
> Se preferir consultar o código fonte completo, segue o link: 
{.is-info}
>- [Leitor NFC *GitLab*](https://git.transire.com.br/SDK/sample-apps-reader-nfc/reader-nfc)
{.links-list}