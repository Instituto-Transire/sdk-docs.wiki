---
title: Leitor QrCode
description: Aplicação para leitura de QrCode
published: true
date: 2020-06-10T14:03:29.757Z
tags: 
editor: undefined
---

# App Leitor de QrCode


 Antes de iniciar os passos a seguir, você deve ter configurado com sucesso seu ambiente pelo link  [configurar novo projeto](http://172.100.10.11:8082/pt-br/tutorial/project-config).
 
 > Para leitura de QrCode, você poderá utilizar outras bibliotecas disponíveis o que pode ser ainda mais simples a implementação, nesse documento você verá como ler qrcode com a biblioteca `Neptune`.
 **Sugestões:**  [ZXing-barcodescanner](https://github.com/dm77/barcodescanner),  [zxing-android-embedded](https://github.com/journeyapps/zxing-android-embedded)
 {.is-success}
 ## Aplicativo que iremos desenvolver
 > Nosso objetivo é desenvolver uma aplicação que dado um **QR Code** consiga decodificar os dados e mostrá-los na tela. (**IScanCodec, IDal e NeptuneLiteUser**)
 
 > A aplicação foi executada nas máquinas de modelos **A920, A910 e A50**
{.is-warning}

## Desenvolvimento
> O código a seguir faz uso das bibliotecas forncecidas pela pax. 
{.is-warning}

### 1. Criar Projeto
O projeto já deve ter sido criado  [criar projeto](/tutorial/project-config). 
Nome do Projeto: Ex. **ReaderQrCode**

> Adicione a permissão de acesso a câmera no arquivo AndroidManifest.xml: 
{.is-warning}

```xml
  <uses-permission android:name="android.permission.CAMERA"/>
```


### 2. Alterar layout da Main principal
 Após o projeto ser criado, vá no diretório *res/activity_main.xml*, e modifique-o para o código a seguir: 
 ```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <Switch
        android:id="@+id/switch_off_on"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="8dp"
        android:layout_marginEnd="32dp"
        android:text="OFF"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

    <SurfaceView
        android:id="@+id/surfaceView_scan"
        android:layout_width="0dp"
        android:layout_height="180dp"
        android:layout_marginStart="32dp"
        android:layout_marginTop="40dp"
        android:layout_marginEnd="32dp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/switch_off_on" />

    <ScrollView
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="32dp"
        app:layout_constraintTop_toBottomOf="@+id/surfaceView_scan">

        <androidx.cardview.widget.CardView
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_gravity="center"
            android:layout_marginTop="32dp"
            app:cardCornerRadius="5dp">

            <TextView
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="Result :"
                android:textSize="20sp" />

            <TextView
                android:id="@+id/textView_code_readed"
                android:layout_width="match_parent"
                android:layout_height="match_parent"
                android:layout_marginTop="20dp"
                android:gravity="center"
                android:text="..."
                android:textSize="45sp" />

        </androidx.cardview.widget.CardView>
    </ScrollView>


</androidx.constraintlayout.widget.ConstraintLayout>
```
> Você da instalar o cardView adicionando em build.gradle(app):
{.is-warning}
```
 implementation 'androidx.cardview:cardview:1.0.0'
```

### 3. Criação da classe ScanCodecBase.kt
> Para manipular as funções da interface *IScanCodec*, será necessário criar uma classe que a chamaremos de ScanCodecBase.kt.
{.is-info}

> Apenas por questão de organização iremos criar um **Package**, para isso clique com botão direito no diretorio principal ex: *com/exemplo/qrCodeReader ->  New -> Package*, você pode dar o nome de **base**
{.is-info}

>1. Vamos criar nossa classe ScanCodecBase.kt, para isso vá no diretório base e : *clique com botão direito -> New -> Koltin File/ Class-> escolha a opção Class-> e digite ScanCodecBase*

>2. Com a classe criada precisaremos modificá-la para atender nossa demanda.

 > 2.1 A classe *ScanCodecBase* é uma classe que segue o padrão singleton, pelo fato de nós precisarmos criarmos unicamente apenas um objeto da mesma. Será preciso fazer uso da classe **IDAL**, esta é responsável por acessar todas as interfaces de hardware disponíveis ex: (CHIP, PRINTER,LEITOR DE CARTÃO MAGNÉTICO, ETC.).
 
  > 2.2 No entanto para acessar a classe *IDAL*, também precisaremos usar a classe **NeptuneLiteUser**, será por meio desta que poderemos instanciar um objeto da classe IDAL.
  
  > 2.3 E por fim precisaremos de uma instância da própria classe *IScanCodec*, esta por sua vez possui todos os métodos diponíveis relacionados a leitura e decodificação de qrcode, barcode.
 > ```kotlin
>object ScanCodecBase {
>    var scanCodec: IScanCodec? = null
>    var dal: IDAL? = null
>    var contextObject: Context?= null
> ```

> 2.4 Agora vamos criar um método para criação dos objetos em si, o chamaremos de **setupScanner()** segue o código:
> ```kotlin
>   fun setupScanner(context: Context){
>        contextObject = context
>        dal = >NeptuneLiteUser.getInstance().getDal(contextObject)
>        dal?.let {
>            scanCodec = dal!!.scanCodec
>        }
>   } 
> ```

> 2.5 A partir de agora iremos criar alguns métodos apenas para tratar as chamadas aos métodos da *IScanCodec*:
> Segue o código completo:
>```kotlin 
>import android.content.Context
>import com.pax.dal.IDAL
>import com.pax.dal.IScanCodec
>import com.pax.dal.entity.DecodeResult
>import com.pax.neptunelite.api.NeptuneLiteUser
>
>object ScanCodecBase {
>    var scanCodec: IScanCodec? = null
>    var dal: IDAL? = null
>    var contextObject: Context? = null
>
>    fun setupScanner(context: Context) {
>        contextObject = context
>        dal = NeptuneLiteUser.getInstance().getDal(contextObject)
>        dal?.let {
>            scanCodec = dal!!.scanCodec
>        }
>    }
>
>    fun disableFormat(format: Int) {
>        scanCodec!!.disableFormat(format)
>    }
>
>    fun enableFormat(format: Int) {
>        scanCodec!!.enableFormat(format)
>    }
>
>    fun init(width: Int, height: Int) {
>        scanCodec!!.init(contextObject, width, height)
>    }
>
>    fun decode(data: ByteArray): DecodeResult {
>        return scanCodec!!.decode(data)
>    }
>
>    fun release() {
>        scanCodec!!.release()
>    }
>}

### 4. Atualização da MainActivity.kt

> 1. Vamos iniciar criando um método chamado **initCamera()** que faz toda a configuração da camera, além de validar se a aplicação tem permissão para acessar a mesma.
>Segue o código:

 ```kotlin 
 private fun initCamera(): Boolean {
        val res = ContextCompat.checkSelfPermission(this, android.Manifest.permission.CAMERA)
        if (res == PackageManager.PERMISSION_DENIED) {
            Toast.makeText(this, "PERMISSION_DENIED", Toast.LENGTH_LONG).show()
            ActivityCompat.requestPermissions(
                this,
                arrayOf(Manifest.permission.CAMERA),
                REQUEST_CODE
            )
            return false
        }

        camera = Camera.open(0)
        camera?.let {
            val parameters = camera!!.parameters
            parameters.setPreviewSize(WIDTH, HEIGHT)
            parameters.setPictureSize(WIDTH, HEIGHT)
            parameters.exposureCompensation = -3
            parameters.zoom = parameters.zoom + 15

            camera!!.parameters = parameters

            try {
                camera!!.cancelAutoFocus()
                >camera!!.autoFocus(Camera.AutoFocusCallback { success, camera ->

                })
            } catch (ex: Exception) {
                ex.printStackTrace()
            }
            previewBuf = ByteArray(10 * WIDTH * HEIGHT)>>

            var x = parameters.previewFormat;
            val bytesPerPixel = >ImageFormat.getBitsPerPixel(parameters.previewFormat )/ 8

            data = ByteArray(bytesPerPixel * WIDTH * HEIGHT)

        }

        return true
    }
```  

> 2. Segue o código completo da MainActivity:
<article>
  <details>
    <summary>MainActivity.kt</summary>    			
<div>
  
``` kotlin
import android.Manifest
import android.content.pm.PackageManager
import android.graphics.ImageFormat
import android.hardware.Camera
import android.hardware.Camera.PreviewCallback
import android.os.Bundle
import android.view.SurfaceHolder
import android.widget.Toast
import androidx.appcompat.app.AppCompatActivity
import androidx.core.app.ActivityCompat
import androidx.core.content.ContextCompat
import kotlinx.android.synthetic.main.activity_main.*
import java.io.IOException

class MainActivity : AppCompatActivity(), SurfaceHolder.Callback, PreviewCallback {

    private var previewBuf: ByteArray? = null
    private var data: ByteArray? = null

    var camera: Camera? = null
    private var surfaceHolder: SurfaceHolder? = null


    companion object {
        const val REQUEST_CODE = 1
        const val WIDTH = 640
        const val HEIGHT = 480
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        ScanCodecBase.setupScanner(this)

        switch_off_on.setOnCheckedChangeListener { _, isChecked ->
            if (isChecked) {
                if (!initCamera()) {
                    return@setOnCheckedChangeListener
                }

                ScanCodecBase.init(WIDTH, HEIGHT)
                enableFormat()
                surfaceHolder = surfaceView_scan!!.holder
                surfaceHolder!!.addCallback(this)
  							
                camera!!.setDisplayOrientation(90);
                camera!!.addCallbackBuffer(data)
                camera!!.setPreviewCallback(this)

                try {
                    camera!!.setPreviewDisplay(surfaceHolder)
                } catch (e: IOException) {
                    e.printStackTrace()
                }
                startPreview()
                switch_off_on.text = "ON"

            } else {
                releaseRes()
                switch_off_on.text = "OFF"
            }
        }
    }

    private fun releaseRes() {
        ScanCodecBase.release()
        stopPreview()
  			camera!!.release();
        camera = null;

    }

    private fun stopPreview() {
        if (camera != null) {
            camera!!.setPreviewCallbackWithBuffer(null)
            camera!!.stopPreview()
        }
    }

    private fun startPreview() {
        if (camera != null) {
            camera!!.setPreviewCallbackWithBuffer(this)
            camera!!.addCallbackBuffer(previewBuf)
            camera!!.startPreview()
        }
    }

    private fun enableFormat() {
        for (i in 1..24) {
            ScanCodecBase.enableFormat(i)
        }
    }


    private fun initCamera(): Boolean {
        val res = ContextCompat.checkSelfPermission(this, android.Manifest.permission.CAMERA)
        if (res == PackageManager.PERMISSION_DENIED) {
            Toast.makeText(this, "PERMISSION_DENIED", Toast.LENGTH_LONG).show()
            ActivityCompat.requestPermissions(
                this,
                arrayOf(Manifest.permission.CAMERA),
                REQUEST_CODE
            )
            return false
        }

        camera = Camera.open(0)
        camera?.let {
            val parameters = camera!!.parameters
            parameters.setPreviewSize(WIDTH, HEIGHT)
            parameters.setPictureSize(WIDTH, HEIGHT)
            parameters.exposureCompensation = -3
            parameters.zoom = parameters.zoom + 15

            camera!!.parameters = parameters

            try {
                camera!!.cancelAutoFocus()
                camera!!.autoFocus(Camera.AutoFocusCallback { success, camera ->

                })
            } catch (ex: Exception) {
                ex.printStackTrace()
            }
            previewBuf = ByteArray(10 * WIDTH * HEIGHT)

            var x = parameters.previewFormat;
            val bytesPerPixel = ImageFormat.getBitsPerPixel(parameters.previewFormat )/ 8

            data = ByteArray(bytesPerPixel * WIDTH * HEIGHT)

        }

        return true
    }

    override fun surfaceChanged(holder: SurfaceHolder?, format: Int, width: Int, height: Int) {
        synchronized(this) {
            try {
                camera!!.setPreviewDisplay(surfaceHolder)
            } catch (e: IOException) {
                e.printStackTrace()
            }
            camera!!.setPreviewCallbackWithBuffer(this)
            camera!!.addCallbackBuffer(previewBuf)
            camera!!.startPreview()
        }
    }

    override fun onStop() {
        super.onStop()

        stopPreview()
    }

    override fun onDestroy() {
        if (switch_off_on.isChecked) {
            releaseRes()
        }
        super.onDestroy()
    }

    override fun surfaceDestroyed(holder: SurfaceHolder?) {

    }

    override fun surfaceCreated(holder: SurfaceHolder?) {

    }

    override fun onPreviewFrame(data: ByteArray?, camera: Camera?) {
        if (data!== null){
            val startTime = System.currentTimeMillis()
            val decodeResult = ScanCodecBase.decode(data)

            val timeCost = System.currentTimeMillis() - startTime

            val decodeStr = if (decodeResult == null || decodeResult.content == null) "null" else decodeResult.content!!

            val res = "timeCost: ${timeCost}, result: ${decodeStr}"
            textView_code_readed.text = res
            camera!!.addCallbackBuffer(data)
        }
    }
}

```
</div>
  </details>
</article>

> Se preferir consultar o código fonte desenvolvido, segue o link: 
{.is-info}
- [Qr Code Reader *GitLab*](https://git.transire.com.br/SDK/sample-apps-scanner/reader-qr-code)
{.links-list}





  







