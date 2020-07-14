---
title: Módulos disponíveis
description: App para mostrar os módulos disponíveis do device
published: true
date: 2020-06-10T15:17:04.084Z
tags: 
editor: undefined
---

# App para mostrar informações do dispositivo
Antes de iniciar os passos a seguir, você deve ter configurado com sucesso seu ambiente pelo link  [configurar novo projeto](http://172.100.10.11:8082/pt-br/tutorial/project-config).

 ## Aplicativo que iremos desenvolver
 
 - Nosso objetivo é desenvolver uma aplicação que busca os módulos suportados do dispositivo e os mostra na tela. (**IDeviceInfo, IDal e NeptuneLiteUser**)
 
 > A aplicação foi executada na máquina de modelo A50
{.is-warning}

## Desenvolvimento
> O código a seguir faz uso das bibliotecas forncecidas pela pax. 
{.is-warning}

### 1. Criar Projeto

O projeto já deve ter sido criado  [criar projeto](/tutorial/project-config). 
Nome do Projeto: Ex. **ShowInfoModules**

### 2. Alterar layout da Main principal

Após o projeto criado, vá no diretório *res/activity_main.xml*, e modifique-o para o código a seguir:
<article>
  <details>
    <summary>activity_main.xml</summary>    			
<div>
  
```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <Button
        android:id="@+id/button_show_modules"
        android:layout_width="0dp"
        android:layout_height="59dp"
        android:layout_marginStart="16dp"
        android:layout_marginTop="16dp"
        android:layout_marginEnd="16dp"
        android:text="Mostrar módulos"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

    <ScrollView
        android:id="@+id/scrollView2"
        android:layout_width="match_parent"
        android:layout_height="205dp"
        android:layout_marginStart="16dp"
        android:layout_marginEnd="16dp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/button_show_modules">

        <TextView
            android:id="@+id/textView_modules"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="Aguardando..." />

    </ScrollView>

    <TextView
        android:id="@+id/textView"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginStart="16dp"
        android:layout_marginTop="48dp"
        android:text="Modulo: "
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/scrollView2" />

    <Spinner
        android:id="@+id/spinner"
        android:layout_width="196dp"
        android:layout_height="47dp"
        android:layout_marginStart="16dp"
        android:layout_marginTop="30dp"
        android:layout_marginEnd="108dp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toEndOf="@+id/textView"
        app:layout_constraintTop_toBottomOf="@+id/scrollView2" />

    <TextView
        android:textSize="18sp"
        android:gravity="center"
        android:id="@+id/textView_result"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:text="RESULTADO"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/spinner"
        app:layout_constraintVertical_bias="0.191" />
</androidx.constraintlayout.widget.ConstraintLayout>
```
</div>
  </details>
</article>
    
### 3. Criação da classe Module.kt
> Para simplificar nossa manipulação de dados no futuro iremos criar uma classe modelo chamada **Module.kt**.
{.is-info}

1. Vamos criar nossa classe Module.kt, para isso vá no diretório principal. Ex. *com.exemplo.showinfodevice*  : *`clique com botão direito` :arrow_right: `New` :arrow_right: `Koltin File/ Class`  :arrow_right: `escolha a opção Class` :arrow_right: e digite Module*

2. Feito isso copie o código a seguir:
```kotlin
class Module(val code: Int, val name: String ){
    override fun toString(): String {
        return name
    }
}

```

### 4. Criação da classe DeviceInfoBase.kt

> Para manipular as funções da interface *IDeviceInfo*, será necessário criar uma classe que a chamaremos de DeviceInfoBase.kt.
{.is-info}

1. Vamos criar nossa classe DeviceInfoBase.kt, para isso vá no diretório principal. Ex. *com.exemplo.showinfodevice*  : *`clique com botão direito` :arrow_right: `New` :arrow_right: `Koltin File/ Class` :arrow_right: `escolha a opção Class`:arrow_right: e digite DeviceInfoBase*

1. Com a classe criada precisaremos modificá-la para atender nossa demanda.

- 2.1 A classe *DeviceInfoBase* é uma classe que segue o padrão singleton, pelo fato de nós precisarmos criarmos unicamente apenas um objeto da mesma. Será preciso fazer uso da classe **IDAL**, esta é responsável por acessar todas as interfaces de hardware disponíveis ex: (CHIP, PRINTER,LEITOR DE CARTÃO MAGNÉTICO, ETC.).
 
- 2.2 No entanto para acessar a classe *IDAL*, também precisaremos usar a classe **NeptuneLiteUser**, será por meio desta que poderemos instanciar um objeto da classe IDAL.
 
 - 2.3 E por fim precisaremos de uma instância da própria classe *IDeviceInfo*, esta por sua vez possui todos os métodos diponíveis que busca os módulos suportados.
  
```kotlin
object DeviceInfoBase {
    var deviceInfo: IDeviceInfo? = null
    var dal: IDAL? = null
    var neptuneLiteUser: NeptuneLiteUser? = null    
    
```
- 2.4 Agora vamos criar um método para criação dos objetos em si, o chamaremos de **setup()** segue o código:

```kotlin
    fun setup(context: Context) {
        neptuneLiteUser =
            NeptuneLiteUser.getInstance()
        neptuneLiteUser.let {
            dal = neptuneLiteUser!!.getDal(context)
            dal.let {
                deviceInfo = dal!!.deviceInfo
            }
        }
    }
```

- 2.5 Agora iremos criar alguns métodos apenas para tratar as chamadas aos métodos da *IDeviceInfo*:
- Segue o código completo:
```kotlin
package com.aplicativo.showinfodevice

import android.content.Context
import com.pax.dal.IDAL
import com.pax.dal.IDeviceInfo
import com.pax.neptunelite.api.NeptuneLiteUser

object DeviceInfoBase {
    var deviceInfo: IDeviceInfo? = null
    var dal: IDAL? = null
    var neptuneLiteUser: NeptuneLiteUser? = null

    val listModules = listOf(
        Module(IDeviceInfo.MODULE_BT, "BLUETOOTH"),
        Module(IDeviceInfo.MODULE_ETHERNET, "ETHERNET"),
        Module(IDeviceInfo.MODULE_FINGERPRINT_READER, "LEITOR DIGITAL"),
        Module(IDeviceInfo.MODULE_G_SENSOR, "SENSOR DE GRAVIDADE"),
        Module(IDeviceInfo.MODULE_HDMI, "HDMI"),
        Module(IDeviceInfo.MODULE_ICC, "LEITOR DE CHIP"),
        Module(IDeviceInfo.MODULE_MAG, "TARJA MAGNÉTICA"),
        Module(IDeviceInfo.MODULE_PICC, "NFC"),
        Module(IDeviceInfo.MODULE_PRINTER, "IMPRESSORA"),
        Module(IDeviceInfo.MODULE_SM, "MÓDULO DE ESTADO"),
        Module(IDeviceInfo.MODULE_ID_CARD_READER, "LEITOR DE ID DE CARTÃO"),
        Module(IDeviceInfo.MODULE_SCANNER_HW, "SCANNER HARDWARE"),
        Module(IDeviceInfo.MODULE_KEYBOARD, "TECLADO FÍSICO")
    )


    fun setup(context: Context) {
        neptuneLiteUser =
            NeptuneLiteUser.getInstance()
        neptuneLiteUser.let {
            dal = neptuneLiteUser!!.getDal(context)
            dal.let {
                deviceInfo = dal!!.deviceInfo
            }
        }
    }

    fun getModuleSupported(): String {
        val moduleSupported =
            deviceInfo!!.moduleSupported
        var supportString = ""
        supportString += "BLUETOOTH : ${moduleSupported[IDeviceInfo.MODULE_BT]!!.name}\n"
        supportString += "ETHERNET : ${moduleSupported[IDeviceInfo.MODULE_ETHERNET]!!.name}\n"
        supportString += "LEITOR DIGITAL : ${moduleSupported[IDeviceInfo.MODULE_FINGERPRINT_READER]!!.name}\n"
        supportString += "SENSOR DE GRAVIDADE : ${moduleSupported[IDeviceInfo.MODULE_G_SENSOR]!!.name}\n"
        supportString += "HDMI : ${moduleSupported[IDeviceInfo.MODULE_HDMI]!!.name}\n"
        supportString += "LEITOR DE CHIP : ${moduleSupported[IDeviceInfo.MODULE_ID_CARD_READER]!!.name}\n"
        supportString += "TARJA MAGNÉTICA : ${moduleSupported[IDeviceInfo.MODULE_MAG]!!.name}\n"
        supportString += "NFC : ${moduleSupported[IDeviceInfo.MODULE_PICC]!!.name}\n"
        supportString += "IMPRESSORA : ${moduleSupported[IDeviceInfo.MODULE_PRINTER]!!.name}\n"
        supportString += "MÓDULO DE ESTADO : ${moduleSupported[IDeviceInfo.MODULE_SM]!!.name}\n"
        supportString += "LEITOR DE ID DE CARTÃO : ${moduleSupported[IDeviceInfo.MODULE_ID_CARD_READER]!!.name}\n"
        supportString += "SCANNER HARDWARE : ${moduleSupported[IDeviceInfo.MODULE_SCANNER_HW]!!.name}\n"
        supportString += "TECLADO FÍSICO : ${moduleSupported[IDeviceInfo.MODULE_KEYBOARD]!!.name}\n"

        return supportString
    }

    fun isModuleSupported(module: Int): Boolean {
        val validate = deviceInfo!!.getModuleSupported(module).name
        return validate == "YES"      
    }

}
```
### 4. Atualização da MainActivity.kt
>Segue o código:

<article>
  <details>
    <summary>MainActivity.kt</summary>    			
<div>
  
```kotlin
  import android.os.Bundle
import android.view.View
import android.widget.AdapterView
import android.widget.ArrayAdapter
import androidx.appcompat.app.AppCompatActivity
import kotlinx.android.synthetic.main.activity_main.*

class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        DeviceInfoBase.setup(this)

        val adapter = ArrayAdapter(
            this,
            android.R.layout.simple_dropdown_item_1line,
            DeviceInfoBase.listModules
        )
        spinner.adapter = adapter

        spinner.onItemSelectedListener = object : AdapterView.OnItemSelectedListener {
            override fun onNothingSelected(parent: AdapterView<*>?) {

            }

            override fun onItemSelected(
                parent: AdapterView<*>?,
                view: View?,
                position: Int,
                id: Long
            ) {
                val module = DeviceInfoBase.listModules[position].code
                if (DeviceInfoBase.isModuleSupported(module)) {
                    textView_result.text = "SUPORTADO!"
                } else {
                    textView_result.text = "NÃO SUPORTADO!"
                }
            }

        }

        button_show_modules.setOnClickListener {
            textView_modules.text = DeviceInfoBase.getModuleSupported()
        }
    }
}

``` 
  
</div>
  </details>
</article>
    
 > Se preferir consultar o código fonte desenvolvido, segue o link: 
{.is-info} 
    
  - [InforDevice *GitLab*](https://git.transire.com.br/SDK/sample-apps-infoDevice/showInfoDevice)
{.links-list}


 


