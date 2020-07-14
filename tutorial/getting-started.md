---
title: Criando um app para Impressão
description: 
published: true
date: 2020-06-10T15:14:03.372Z
tags: 
editor: undefined
---

# App para impressão de comprovante

 Antes de iniciar os passos a seguir, você deve ter configurado com sucesso seu ambiente pelo link  [configurar novo projeto](http://172.100.10.11:8082/pt-br/tutorial/project-config).
 
 ## Aplicativo que vamos desenvolver

- Nosso objetivo é desenvolver um app capaz de imprimir um modelo de comprovante com as bibliotecas fornecidas pela Pax (**IPrinter, IDal e NeptuneLiteUser**).

> A aplicação foi executada nas máquinas de modelos **A920, A910**
{.is-warning}


 - **Nosso aplicativo terá a seguinte interface:**
	<div style="text-align:center">
    <img style = "width: 15vw; height: 28vw;" src=/getting-started/app_interface.png/>
  </div> 


>A interação é simples, basta clicar no botão **IMPRIMIR COMPROVANTE** e teremos o comprovante pré-visualizado impresso.
{.is-info}
 ## Desenvolvimento
 
  ### 1. Criar projeto
 - O projeto já deve ter sido criado  [criar projeto](/tutorial/project-config).
 

  ### 2. Alterar layout da Main principal
- Após o projeto ser criado, vá no diretório *res/activity_main.xml*, e modifique-o para o código a seguir: 
```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="@android:color/white"
    tools:context=".MainActivity">


    <ImageView
        android:id="@+id/imageView_preview"
        android:layout_width="333dp"
        android:layout_height="282dp"
        android:layout_marginStart="8dp"
        android:layout_marginEnd="8dp"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/textView"
        app:layout_constraintVertical_bias="0.063" />

    <Button
        android:id="@+id/button_print"
        android:layout_width="241dp"
        android:layout_height="57dp"
        android:layout_marginTop="24dp"
        android:text="IMPRIMIR COMPROVANTE"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/imageView_preview" />

    <TextView
        android:id="@+id/textView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Pré-visualização"
        android:textSize="20sp"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintVertical_bias="0.14" />

</androidx.constraintlayout.widget.ConstraintLayout>
``` 

### 3. Criar o layout do comprovante 
1. Clique com botão direito na pasta **layout** detro de: `/res` depois em `New` :arrow_right: `Layout Resource File`
1. O nome do layout deve ser : **receipt**, após isso clique em **OK.**
1. Substitua o código xml do layout para:

<article>
  <details>
    <summary> receipt.xml </summary>    			
<div>

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/constraintLayout"
    android:padding="5dp"
    android:background="@android:color/white"
    android:layout_width="match_parent"
    android:layout_height="wrap_content">

    <TextView
        android:id="@+id/textView_via_client"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginStart="8dp"
        android:layout_marginTop="44dp"
        android:text="VIA DO CLIENTE"
        android:textSize="@dimen/text_normal"
        android:textStyle="bold"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

    <TextView
        android:id="@+id/textView_stone"
        android:layout_width="133dp"
        android:layout_height="wrap_content"
        android:layout_marginEnd="8dp"
        android:fontFamily="sans-serif-condensed"
        android:text="CIELO"
        android:textSize="@dimen/text_cielo"
        android:textStyle="bold"
        app:layout_constraintBottom_toBottomOf="@+id/textView_via_client"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="1.0"
        app:layout_constraintStart_toEndOf="@+id/textView_via_client"
        app:layout_constraintTop_toTopOf="@+id/textView_via_client"
        app:layout_constraintVertical_bias="0.111" />

    <TextView
        android:id="@+id/textView_cancellation"
        android:layout_width="0dp"
        android:textStyle="bold"
        android:layout_height="wrap_content"
        android:layout_marginStart="8dp"
        android:layout_marginTop="8dp"
        android:text="CANCELAMENTO"
        android:textSize="@dimen/text_cancel"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/textView_via_client" />

    <TextView
        android:id="@+id/textView_date_hour"
        android:layout_width="0dp"
        android:textStyle="bold"
        android:layout_height="35dp"
        android:layout_marginStart="8dp"
        android:layout_marginTop="8dp"
        android:text="DATA/HORA DO CANCELAMENTO: 18/03/2020 - 15:21"
        android:textSize="@dimen/text_normal"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.0"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/textView_cancellation" />

    <TextView
        android:id="@+id/textView_mastercard"
        android:layout_width="0dp"
        android:textStyle="bold"
        android:layout_height="wrap_content"
        android:layout_marginStart="8dp"
        android:layout_marginTop="8dp"
        android:text="MASTERCARD - *****5303"
        android:textSize="@dimen/text_normal"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/textView_date_hour" />

    <TextView
        android:id="@+id/textView_name"
        android:layout_width="0dp"
        android:textStyle="bold"
        android:layout_height="wrap_content"
        android:layout_marginStart="8dp"
        android:layout_marginTop="8dp"
        android:text="JORGE FABIO JUNIOR"
        android:textSize="@dimen/text_normal"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.0"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/textView_mastercard" />

    <View
        android:id="@+id/view2"
        android:layout_width="0dp"
        android:layout_height="1dp"
        android:textStyle="bold"
        android:layout_marginStart="8dp"
        android:layout_marginTop="12dp"
        android:layout_marginEnd="8dp"
        android:background="@android:color/darker_gray"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintHorizontal_bias="0.0"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/textView_name" />

    <TextView
        android:id="@+id/textView_company"
        android:layout_width="0dp"
        android:textStyle="bold"
        android:textSize="@dimen/text_name_company"
        android:layout_height="wrap_content"
        android:layout_marginStart="8dp"
        android:layout_marginTop="16dp"
        android:text="ITBAM TRANSIRE"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/view2" />

    <TextView
        android:id="@+id/textView_cnpj"
        android:layout_width="0dp"
        android:textStyle="bold"
        android:layout_height="wrap_content"
        android:layout_marginStart="8dp"
        android:layout_marginTop="8dp"
        android:text="CNPJ: 69.034.668/001-56"
        android:textSize="@dimen/text_normal"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/textView_company" />

    <TextView
        android:id="@+id/textView_serial"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginStart="8dp"
        android:layout_marginTop="8dp"
        android:textStyle="bold"
        android:text="SERIAL: 68889271|2.0"
        android:textSize="@dimen/text_normal"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/textView_cnpj" />

    <LinearLayout
        android:layout_width="0dp"
        android:layout_height="200dp"
        android:layout_marginStart="8dp"
        android:layout_marginTop="18dp"
        android:orientation="horizontal"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/textView_serial">

        <TextView
            android:id="@+id/textView_value"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:gravity="start"
            android:text="VALOR"
            android:textSize="@dimen/text_name_company"
            android:textStyle="bold" />

        <TextView
            android:id="@+id/textView_value_real"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:gravity="end"
            android:text="R$ 100,00"
            android:textSize="@dimen/text_name_company"
            android:textStyle="bold" />
    </LinearLayout>

    <TextView
        android:textStyle="bold"
        android:id="@+id/textView_aut"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginEnd="8dp"
        android:textSize="@dimen/text_normal"
        android:text="AUT: 2UP8IQ"
        app:layout_constraintBottom_toBottomOf="@+id/textView_cnpj"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintTop_toTopOf="@+id/textView_cnpj" />

</androidx.constraintlayout.widget.ConstraintLayout>
```
</div>
  </details>
</article>
 
  ### 4. Criar o arquivo dimens.xml
  
> Quando copiamos receipt.xml provalvemente terá alguns erros em  *android:textSize="@dimen/text_normal"*, isto ocorre devido a falta do arquivo *dimens.xml*, o mesmo serve para facilitar nossas manipulações de tamanho de texto em nosso layout.
{.is-info}

1. Vamos criar o arquivo *dimens.xml* , para isso  vá em *res/values/* e clique com botão direito em **values**, depois *New - Layout Resource File*  e crier um xml com nome dimens.xml.
1. Copie o código a seguir: 

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <dimen name="text_cancel">36sp</dimen>
    <dimen name="text_cielo">40sp</dimen>
    <dimen name="text_name_company">32sp</dimen>
    <dimen name="text_normal">30sp</dimen>
</resources>
```
### 5. Criaçao da classe PrinterBase.kt 
1. Para manipular as funções da interface *IPrinter*, será necessário criar uma classe que a chamaremos de PrinterBase.kt 
> apenas por questão de organização iremos criar um **Package**, para isso clique com botão direito no diretorio principal ex: *com/exemplo/getstartedprinter ->  New -> Package*, você pode dar o nome de **base**
{.is-info}

2. Vamos criar nossa classe PrinterBase.kt, para isso vá no diretório base e : *clique com botão direito -> New -> Koltin File/ Class-> escolha a opção Class-> e digite PrinterBase*

1. Com a classe criada precisaremos modificá-la para atender nossa demanda.
A classe *PrinterBase* precisa receber um context para podermos criar uma instância da Classe **IDAL**, esta é responsável por acessar todas as interfaces de hardware disponíveis ex: (CHIP, PRINTER,LEITOR DE CARTÃO MAGNÉTICO, ETC.).

1. No entanto para acessar a classe *IDAL*, também precisaremos usar a classe **NeptuneLiteUser**, será por meio desta que poderemos instanciar um objeto da classe IDAL.

1. E por fim precisaremos de uma instância da própria classe *IPrinter*, esta por sua vez possui todos os métodos diponíveis relacionados a impressão.
 ```kotlin
	class PrinterBase(private val context: Context){
 		 private var  printer: IPrinter? = null
  		 private var dal : IDAL? = null
  		 private var neptuneLiteUser : NeptuneLiteUser? = null
 ```

6. Agora vamos criar um método para criação dos objetos em si, o chamaremos de **setupPrinter()** segue o código:
 ```kotlin
 public fun setupPrinter(){
        neptuneLiteUser = NeptuneLiteUser.getInstance()
        neptuneLiteUser?.let {
            dal = neptuneLiteUser!!.getDal(context)
        }
        dal?.let {
            printer = dal!!.printer
       }
    }
```

7. A partir de agora iremos criar alguns métodos apenas para tratar as chamadas aos métodos da *IPrinter*:
 - Segue o código completo:

<article>
  <details>
    <summary>PrinterBase.kt</summary>    			
<div>

``` kotlin

class PrinterBase(private val context: Context){
    private var  printer: IPrinter? = null
    private var dal : IDAL? = null
    private var neptuneLiteUser : NeptuneLiteUser? = null

    public fun setupPrinter(){
        neptuneLiteUser = NeptuneLiteUser.getInstance()
        neptuneLiteUser?.let {
            dal = neptuneLiteUser!!.getDal(context)
        }
       dal?.let {
            printer = dal!!.printer
        }
    }

    public fun  print(bitmap: Bitmap, cutMode: Int, listener: IPrinter.IPinterListener){
        try {
            printer!!.print(bitmap, cutMode, listener )
        }catch (e: PrinterDevException){

        }
    }

    public fun  printBitmapWithMonoThreshold(bitmap: Bitmap, grayThreshold: Int){
        try {
            printer!!.printBitmapWithMonoThreshold(bitmap, grayThreshold )
        }catch (e: PrinterDevException){

        }
    }

    public fun init(){
        try {
            printer?.init()
        } catch (e: PrinterDevException) {
            e.printStackTrace()
            Log.d("init", e.toString())
        }
    }

    public  fun getStatus() : String{
        return try {
            val statusCode = printer!!.status
            statusCodeToString(statusCode)
        }catch (e: PrinterDevException){
            ""
        }
    }

    public fun setFont(asciiFontType: EFontTypeAscii, cFontType: EFontTypeExtCode){

        try {
            printer!!.fontSet(asciiFontType,cFontType )
        }catch (e : PrinterDevException){
            e.printStackTrace()
            Log.e("SETFONT", e.printStackTrace().toString())
        }
    }

    public fun setFontPath(path: String){

       try {
            printer!!.setFontPath(path )
        }catch (e : PrinterDevException){
            e.printStackTrace()
        }
    }

    public fun spaceSet(wordSpace: Byte, lineSpace: Byte){
        try {
           printer!!.spaceSet(wordSpace, lineSpace)
        }catch (e: PrinterDevException){

        }
    }

    public fun printText(text: String, charset: String?){
        try {
           printer!!.printStr(text, charset)
        }catch (e: PrinterDevException){

        }
    }

    public fun step(pixel : Int ){
       try {
            printer!!.step(pixel)
       }catch (e: PrinterDevException){

        }
    }

    public fun printImage(image : Bitmap){
        try{
            printer!!.printBitmap(image)
       }catch (e: PrinterDevException){

        }
    }

    public fun start() : String{
       return try {
            val code = printer!!.start()
          statusCodeToString(code)
        }catch (e: PrinterDevException){
           ""
        }
    }

    public fun leftIntent(intent : Int){
        try {
            printer!!.leftIndent(intent)
        }catch (e: PrinterDevException){

        }
    }

    public fun getDotLine(): Int{
       return try {
                 printer!!.dotLine
        }catch (e: PrinterDevException){
            -2
        }
    }

    public fun setGray(level : Int){
        try {
            printer!!.setGray(level)
        }catch (e: PrinterDevException){

        }
    }

    public fun setDoubleWidth(isAscDouble: Boolean, isLocalDouble: Boolean){
       try {
            printer!!.doubleWidth(isAscDouble, isAscDouble)
        }catch (e: PrinterDevException){
            e.printStackTrace()
        }
    }

    public fun setDoubleHeight(isAscDouble: Boolean, isLocalDouble: Boolean){
        try {
            printer!!.doubleHeight(isAscDouble, isAscDouble)
        }catch (e: PrinterDevException){
            e.printStackTrace()
        }
    }

    public fun setInvert(isInvert : Boolean){
        try {
           printer!!.invert(isInvert)
        } catch (e: PrinterDevException) {
            e.printStackTrace()
        }
    }

   public  fun cutPaper(mode : Int): String{
       return try {
           printer!!.cutPaper(mode)
           "Cut paper sucessful"
        }catch (e: PrinterDevException){
            e.toString()
        }
    }

    public  fun getCutMode(): String{
       return try {

         return when(printer!!.cutMode){
              0 -> "Only support full paper cut"
              1 -> "Only support partial paper cutting"
              2 -> "support partial paper and full paper cutting "
             -1-> "No cutting knife,not support"
              else -> {
                  "unknown"
             }
          }
        }catch (e: PrinterDevException){
                e.toString()
       }
    }


   private fun statusCodeToString(code: Int): String{
       return when(code){
            StatusPrinter.SUCCESS.codeStatus -> "Success"
            StatusPrinter.PRINTER_IS_BUSY.codeStatus -> "Printer is busy"
            StatusPrinter.OUT_OF_PAPER.codeStatus -> "Out of paper"
            StatusPrinter.THE_FORMAT_OF_PRINT_DATA_PACKER_ERROR.codeStatus -> "The format of print data packet error"
            StatusPrinter.PRINTER_MALFUCTIONS.codeStatus -> "Printer malfunctions"
            StatusPrinter.PRINTER_OVER_HEATS.codeStatus -> "Success"
            StatusPrinter.VOLTAGE_IS_TOO_LOW.codeStatus -> "Printer voltage is too low"
            StatusPrinter.PRINTING_IS_UNFINISHED.codeStatus -> "Printing is unfinished "
            StatusPrinter.NOT_INSTALLED_FONT_LIBRARY.codeStatus -> "The printer has not installed font library"
            StatusPrinter.DATA_PACKAGE_IS_TOO_LONG.codeStatus -> "Data package is too long"
           else ->{
                ""
           }
        }
    }
}
 ```
</div>
  </details>
</article>  
  
8. Apenas para melhorar o retorno das mensagens, crie um package com nome **enum** e crie um *Enum class* com nome *StatusPrinter*
- Segue o código: 
 ```kotlin
 package com.exemplo.getstartedprinter.base.enum
 
 enum class StatusPrinter(val codeStatus: Int) {
     SUCCESS(0),
     PRINTER_IS_BUSY(1),
     OUT_OF_PAPER(2),
     THE_FORMAT_OF_PRINT_DATA_PACKER_ERROR(3),
     PRINTER_MALFUCTIONS(4),
     PRINTER_OVER_HEATS(8),
     VOLTAGE_IS_TOO_LOW(9),
     PRINTING_IS_UNFINISHED(240),
     NOT_INSTALLED_FONT_LIBRARY(252),
     DATA_PACKAGE_IS_TOO_LONG(254)
 }
 ```

> Nem todos os métodos criados na classe PrinterBase.kt serão usados nessa aplicação, porém essa classe poderá te auxiliar caso queira utilizar os demais recursos da *IPrinter* 
>{.is-info}

### 6. Atualização da MainActivity.kt
1. Vamos iniciar, criando um método para coverter uma View em um Bitmap, dessa forma poderemos usar a função *printImage() ou printBitmapWithMonoThreshold()* para imprimir nosso comprovante.
você pode cunsultar : [View.MeasureSpec](https://developer.android.com/reference/android/view/View.MeasureSpec), [Measure](https://developer.android.com/reference/android/icu/util/Measure), [Canvas](https://developer.android.com/reference/android/graphics/Canvas)
- segue o código:
```kotlin
private fun createBitmapFromView(): Bitmap {
        val mInflate = LayoutInflater.from(this).inflate(R.layout.receipt, null)
        val constraintLayout = mInflate.constraintLayout as ConstraintLayout
        
        constraintLayout.measure(
            View.MeasureSpec.makeMeasureSpec(convertDpToPixels(650), View.MeasureSpec.EXACTLY),
            View.MeasureSpec.makeMeasureSpec(0, View.MeasureSpec.UNSPECIFIED)
        )
        constraintLayout.layout(
            0,
            0,
            constraintLayout.measuredWidth,
            constraintLayout.measuredHeight
        )

        val bitmap = Bitmap.createBitmap(
            constraintLayout.measuredWidth,
            constraintLayout.measuredHeight,
            Bitmap.Config.ARGB_8888
        )
        val canvas = Canvas(bitmap)
        constraintLayout.draw(canvas)
        return bitmap
    }
```
2. Como podem perceber, deveremos implementar o método: **convertDpToPixels(dp: Int)**
- segue o código: 
```kotlin
private fun convertDpToPixels(dp: Int): Int {
        return Math.round(
            TypedValue.applyDimension(
                TypedValue.COMPLEX_UNIT_DIP,
                dp.toFloat(),
                Resources.getSystem().displayMetrics
            )
        )
    }
```
3. Feito o passo anterior, vamos setar o recibo gerado em nossa ImageView para visualizarmos em nosso app;
- Esse código ficará em nosso **onCreate()**
```kotlin
				 val bitmap = createBitmapFromView()
        imageView_preview.setImageBitmap(bitmap)
```
4. Por fim, vamos criar nossa função para imprimir comprovante:

> Para que  a impressão ocorra sempre é necessário iniciar com uma Thread e chamar os médodos init(), método para impressão (printStr(), printBitmap() ou printBitmapWithMonoThreshold()) e start(), para mais informações [clique aqui]() 
>{.is-info}
```kotlin
private fun printReceipt(printBase: PrinterBase, bitmap: Bitmap) {
        Thread(Runnable {
            printBase.init()
            printBase.printBitmapWithMonoThreshold(bitmap, 200)
            printBase.step(70)
            printBase.start()
        }).start()
    }
```

5. Agora é só chamar no evento de clique do botão nosso método *printReceipt()*

> É necessário instanciar a classe PrinterBase passando o context e configurar a printer com o método *setupPrinter()*
>{.is-info}
```koltin

   button_print.setOnClickListener {
            val printBase = PrinterBase(this)
            printBase.setupPrinter()
            printReceipt(printBase, bitmap)
        }
```

6. Tudo pronto, era pra funcionar....
- segue o código completo da MainActivity.kt:



<article>
  <details>
    <summary>Código completo:</summary>    			
<div> 
  
  ```kotlin

class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        val bitmap = createBitmapFromView()
        imageView_preview.setImageBitmap(bitmap)

        button_print.setOnClickListener {
            val printBase = PrinterBase(this)
            printBase.setupPrinter()
            printReceipt(printBase, bitmap)
        }

    }

    private fun printReceipt(printBase: PrinterBase, bitmap: Bitmap) {
        Thread(Runnable {
            printBase.init()
            printBase.printBitmapWithMonoThreshold(bitmap, 200)
            printBase.step(70)
            printBase.start()
        }).start()
    }

    private fun createBitmapFromView(): Bitmap {
        val mInflate = LayoutInflater.from(this).inflate(R.layout.receipt, null)

        val constraintLayout = mInflate.constraintLayout as ConstraintLayout
        constraintLayout.measure(
            View.MeasureSpec.makeMeasureSpec(convertDpToPixels(650), View.MeasureSpec.EXACTLY),
            View.MeasureSpec.makeMeasureSpec(0, View.MeasureSpec.UNSPECIFIED)
        )
        constraintLayout.layout(
            0,
            0,
            constraintLayout.measuredWidth,
            constraintLayout.measuredHeight
        )

        val bitmap = Bitmap.createBitmap(
            constraintLayout.measuredWidth,
            constraintLayout.measuredHeight,
            Bitmap.Config.ARGB_8888
        )
        val canvas = Canvas(bitmap)
        constraintLayout.draw(canvas)

        return bitmap
    }

    private fun convertDpToPixels(dp: Int): Int {
        return Math.round(
            TypedValue.applyDimension(
                TypedValue.COMPLEX_UNIT_DIP,
                dp.toFloat(),
                Resources.getSystem().displayMetrics
            )
        )
    }

}

```
</div>
  </details>
</article>
 
 

> você precisará importar seu própria package
>{.is-warning}

> Se preferir consultar o código fonte desenvolvido, segue o link: 
{.is-info}
- [Printer *GitLab*](https://git.transire.com.br/SDK/sample-apps-printer/getting-started)
{.links-list}



