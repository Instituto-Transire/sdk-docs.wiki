---
title: Leitor de Tarja Magnética
description: 
published: true
date: 2020-05-25T13:31:18.200Z
tags: 
editor: undefined
---

# App Leitor de Tarja Magnética


 Antes de iniciar os passos a seguir, você deve ter configurado com sucesso seu ambiente pelo link  [configurar novo projeto](http://172.100.10.11:8082/pt-br/tutorial/project-config).

## Informações relevantes
Para o entedimento do código é necessário haver conhecimento básico sobre tarjas magnéticas.
De forma resumida, o conteúdo inserido na gravação da tarja magnética é distribuído em três linhas de dados alfanuméricos. Quando esses dados são decodificados em seu leitor específico, transmitem informações importantes, como nomes, números, identificação de um crachá, senhas codificadas de um cartão de crédito, entre tantas outras possibilidades de registro.
Para uma leitura mais aprofundada seguem os link:

- [Como funciona a tarja magnética dos cartões de crédito ](http://dpsti.blogspot.com/2009/05/como-funciona-tarja-magnetica-dos.html)
- [How does a magnetic stripe on the back of a credit card work?](https://money.howstuffworks.com/personal-finance/debt-management/magnetic-stripe-credit-card1.htm)
{.links-list}
 ## Aplicativo que iremos desenvolver
 > Nosso objetivo é desenvolver uma aplicação que realize a leitura de uma **Tarja Magnética** e mostre os dados na tela. (**IMag, IDal e NeptuneLiteUser**).
 
 > A aplicação foi executada na máquina de modelo **A920, A910**
{.is-warning}

## Desenvolvimento
> O código a seguir faz uso das bibliotecas forncecidas pela pax. 
{.is-warning}

### 1. Criar Projeto
O projeto já deve ter sido criado  [criar projeto](/tutorial/project-config). 
Nome do Projeto: Ex. **Mag_Test**

> Adicione a permissão de acesso ao leitor de tarja no arquivo AndroidManifest.xml: 
{.is-warning}

```xml
  <uses-permission android:name="android.permission.MAGCARD"/>
```


### 2. Alterar layout da activity_main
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

    <Button
        android:id="@+id/main_button"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="64dp"
        android:text="Read"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

    <TextView
        android:id="@+id/main_text"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginStart="16dp"
        android:layout_marginLeft="16dp"
        android:layout_marginTop="32dp"
        android:layout_marginEnd="16dp"
        android:layout_marginRight="16dp"
        android:text="swipe the card and press the button"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/main_button" />

</androidx.constraintlayout.widget.ConstraintLayout>
```
</div>
  </details>
</article>

### 3. Criação da classe MagTester.kt
> Para manipular as funções da interface *IMag*, será necessário criar uma classe que a chamaremos de MagTester.kt.
{.is-info}

> Apenas por questão de organização iremos criar um **Package**, para isso clique com botão direito no diretorio principal ex: *com/exemplo/mag_test ->  New -> Package*, você pode dar o nome de **base**
{.is-info}

>1. Vamos criar nossa classe MagTester.kt, para isso vá no diretório base e : *clique com botão direito -> New -> Koltin File/ Class-> escolha a opção Class-> e digite MagTester*

>2. Com a classe criada precisaremos modificá-la para atender nossa demanda.

> 2.1 A classe *MagTester* é uma classe que segue o padrão singleton, pelo fato de nós precisarmos criarmos unicamente apenas um objeto da mesma. Será preciso fazer uso da classe **IDAL**, esta é responsável por acessar todas as interfaces de hardware disponíveis ex: (CHIP, PRINTER,LEITOR DE CARTÃO MAGNÉTICO, ETC.).
 
 > 2.2 No entanto para acessar a classe *IDAL*, também precisaremos usar a classe **NeptuneLiteUser**, será por meio desta que poderemos instanciar um objeto da classe IDAL.
  
 > 2.3 E por fim precisaremos de uma instância da própria classe *IMag*, esta por sua vez possui todos os métodos diponíveis relacionados a leitura e decodificação de qrcode, barcode.

> 2.4 Agora vamos criar um método para criação dos objetos em si, o chamaremos de **setupIMag()** segue o código:
```
    fun setupIMag(context: Context) {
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
            iMag = dal!!.mag
        } else {
            Log.e("dal", "dal NULL")
        }
    }

```

> 2.5 A partir de agora iremos criar alguns métodos apenas para tratar as chamadas aos métodos da *IMag*:
> Segue o código completo:

 <article>
  <details>
    <summary>Código completo:</summary>    			
<div> 

```kotlin
object MagTester {

    private var iMag: IMag? = null;
    private var dal: IDAL? = null
    private var neptuneLiteUser: NeptuneLiteUser? = null

    fun setupIMag(context: Context) {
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
            iMag = dal!!.mag
        } else {
            Log.e("dal", "dal NULL")
        }
    }


    fun open() {
        try {
            iMag!!.open()
        } catch (e: MagDevException) {
            e.printStackTrace()
        }
    }

    fun close() {
        try {
            iMag!!.close()
        } catch (e: MagDevException) {
            e.printStackTrace()
        }
    }

    fun reset() {
        try {
            iMag!!.reset()
        } catch (e: MagDevException) {
            e.printStackTrace()
        }
    }

    fun isSwiped(): Boolean {
        var b = false
        try {
            b = iMag!!.isSwiped
        } catch (e: MagDevException) {
            e.printStackTrace()
        }
        return b
    }

    fun read(): TrackData? {
        return try {
            val trackData = iMag!!.read()
            trackData
        } catch (e: MagDevException) {
            e.printStackTrace()
            null
        }
    }
}
```
</div>
  </details>
</article>

**4. Atualização da MainActivity.kt** 

> 1. A aplicação posui um estrutura bem simples, onde o leitor é iniciado junto com o aplicativo e desligado junto com o mesmo. 
O fluxo para a leitura também é bem simples: após o click do botão verifica-se se houve leitura de cartão e se positivo extari-se os dados para uma variável do tipo [TrackData](/pax-docs/TrackData) e então verifica-se quais dados estão disponíveis e o resultado é impresso na tela.
O  código completo pode ser visto abaixo:

 <article>
  <details>
    <summary>Código completo:</summary>    			
<div> 

``` kotlin
class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
        MagTester.setupIMag(applicationContext)

        MagTester.open()
        MagTester.reset()

        main_button.setOnClickListener {
            if(MagTester.isSwiped()){
                val trackData = MagTester.read()
                trackData?.let {
                    var responseString = ""
                    Toast.makeText(this@MainActivity, "result code: "+ trackData.resultCode, Toast.LENGTH_SHORT).show();

                    if(trackData.resultCode == 0){
                        responseString = "Erro"
                    }
                    if((trackData.resultCode and 0x01) == 0x01 ){
                        responseString += "track data 1 : " + trackData.track1+"\n"
                    }
                    if((trackData.resultCode and 0x02) == 0x02 ){
                        responseString += "track data 2 : " + trackData.track2+"\n"
                    }
                    if((trackData.resultCode and 0x04) == 0x04 ){
                        responseString += "track data 3 : " + trackData.track3+"\n"
                    }
                    main_text.text = responseString
                }
            }
        }
    }

    override fun onDestroy() {
        super.onDestroy()
        MagTester.close()
    }


}

```
</div>
  </details>
</article>  
  
> Se preferir consultar o código fonte desenvolvido, segue o link: 
{.is-info}
- [Leitor de Tarja Magnética *GitLab*](https://git.transire.com.br/SDK/sample-apps-magnetic-stripe/reader-magnetic-stripe)
{.links-list}





  







