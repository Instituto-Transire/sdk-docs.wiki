---
title: Interface IIDReaderEx.IDReaderExListener
description: 
published: true
date: 2020-04-02T17:46:54.242Z
tags: 
editor: undefined
---

# IIDReaderEx.IDReaderExListener

`public static interface IIDReaderEx.IDReaderExListener`

> Interface que atua como listener para o IIDReaderEx.

# Sumário de Métodos

Modificador e Tipo | Método | Descrição |
-----------|----------|-------|
`void`    | `onError(int errCode)`   |Retorno de chamada quando falha falha|
`void`    | `onSuccess(IDReadResult result)`   |Retorno de chamada quando sucesso|

## onError(int errCode)
`void onError(int errCode)`

Retorno de chamada quando falha falha.

**Parâmetros**
> errCode - código de erro.
- 1: nenhum leitor encontrado.
- 2: o leitor está ocupado.
- 3: erro de rede.
- 4: sem cartão de identidade.
- 5: tempo limite com transferência em segundo plano,tente novamente com uma rede melhor.
- 6: erro ao ler a identidade,favor não mover a identidade.
- 7: ocorreu um erro, favor tentar novamente.
- 8: erro na identidade.
- 9: não é possível conectar com o servidor.
- 10: nenhum servidor disponível.
- 11: falha na conexão com servidor.
- 12: servidores ocupados.
- 13: equipamento não autorizado.
- 14: o número de série do dispositivo não está no sistema.
- 15: erro desconhecido.
---

