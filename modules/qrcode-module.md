---
title: Leitor de QRcode
description: Definição do modulo de leitura do QRcode
published: true
date: 2020-07-07T12:57:34.790Z
tags: 
editor: undefined
---

# Módulo QRcode
Módulo que ultiliza a biblioteca [Zxing](https://zxing.github.io/zxing/project-info.html), de licença free fornecidade pela [Apache 2.0](http://www.apache.org/licenses/LICENSE-2.0).

`class ModuloDeQrCode`
Classe para acesso as funcionalidades de Qr Code.

# Sumário de Métodos

Tipo de retorno | Método | Descrição |
:------------------|:-------|:----------|
**void** | **iniciarScanner(activity: Activity)** | Abre a câmera para leitura, chamada feita numa Activity
**void** | **iniciarScanner(fragment: Fragment)** | Abre a câmera para leitura, chamada feita num Fragment
**String?**| **fun lerQrCode(requestCode: Int, resultCode: Int, data: Intent?)**| Faz a decodificação após a leitura
**Bitmap?** |  **fun gerarQrCode(dado: String, largura: Int = 400, altura: Int = 400)** | Gera Qr code a partir de um texto (string)
**Bitmap?** |  **fun gerarQrCode(objeto: Any, largura: Int = 400, altura: Int = 400)** | Gera Qr code a partir de um objeto, valor será convertido em Json.

# Detalhe dos Métodos

## iniciarScanner
`fun iniciarScanner(activity: Activity)`

### Descrição
- Método responsável em abrir a câmera para leitura de qr code. Método usado quando for chamado em uma **Activity**

### Parâmetros
- **activity**  :  *Activity --> Representa a activity da qual está sendo chamada* **(OBRIGATÓRIO)**.
{.grid-list}

> Para caso de chamada feita a partir de um fragment, pode ser chamado o método `iniciarScanner(fragment: Fragment)`, terá o mesmo comportamento.
{.is-info}


## lerQrCode
`fun lerQrCode(requestCode: Int, resultCode: Int, data: Intent?):String?`

### Descrição

- Este método deve ser chamado, dentro do bloco de código **onActivityResult**, tanto numa Activity quanto num Fragment.
- Após iniciar a câmera para leitura, esse método deve ser chamado para decodificar e trazer o resultado numa string, o mesmo retornará `null`, caso a leitura não tenha sido realizado com sucesso. 

```kotlin
  override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {

        val codigo =
            ModuloDeQrCode().lerQrCode(requestCode, resultCode, data)

        super.onActivityResult(requestCode, resultCode, data)

    }
```
### Parâmetros
- **requestCode**: *Int --> código que representa o código de requisição da chamada para o scanner por padrão é **49374***
- **resultCode**: *Int --> código que retorna após a leitura*
- **data**: *Intent --> Intent que contém os dados lidos*.
{.grid-list}

### Retorno

- **String?** --> *retorna o valor do dado lido, caso contrário retornará null*
{.grid-list}

## gerarQrCode (Texto)
`fun gerarQrCode(dado: String, largura: Int = 400, altura: Int = 400): Bitmap?`

### Descrição
- Método para converter um texto qualquer em Qr code

### Parâmetros
- **dado**: *String --> valor que deverá ser codificado* **(OBRIGATÓRIO)**
- **largura**: *Int --> valor da largura do qr code, por padrão é 400* **(OPCIONAL)**
- **altura**: *Int --> valor da altura do qr code, por padrão é 400* **(OPCIONAL)**
{.grid-list}

### Retorno

- **Bitmap?** --> tipo de objeto para imagem, caso haja algum erro retornará null 
{.grid-list}

## gerarQrCode (Objeto genérico)
`fun gerarQrCode(objeto: Any, largura: Int = 400, altura: Int = 400): Bitmap?`

### Descrição
- Método para converter um objeto qualquer em Qr code

### Parâmetros
- **objeto**: *Any --> objeto que deverá ser codificado* **(OBRIGATÓRIO)**
- **largura**: *Int --> valor da largura do qr code, por padrão é 400* **(OPCIONAL)**
- **altura**: *Int --> valor da altura do qr code, por padrão é 400* **(OPCIONAL)**
{.grid-list}

### Retorno

- **Bitmap?** --> tipo de objeto para imagem, caso haja algum erro retornará null 
{.grid-list}




