# O que são diretivas de pré processamento?

Quando escrevemos um programa em C, ele não vai direto para a compilação, antes existe uma etapa chamada de **Pré Processamento.** 

Uma diretiva de pré-processamento é introduzida pelo caractere `#`, seguido pelo nome da diretiva.
```
# → Simbolo de indicação
include → Diretiva
<stdio.h> → Argumento

#include <stdio.h>
```
Utilizando essa instrução para o pré processador, o pré processador interpreta/processa essa diretiva e realiza a operação correspondente.

Após a diretiva temos o [[Argumento de diretiva]], que pode ser entendido como o complemento daquela instrução ao pré processador.
# Lista de diretivas

Uma pequena lista de diretivas, pelo menos as mais comuns de serem usadas:

| Diretiva   | Função                                                     |
| ---------- | ---------------------------------------------------------- |
| `#include` | Inclui o conteúdo de um header                             |
| `#define`  | Define uma macro                                           |
| `#undef`   | Remove uma macro definida                                  |
| `#if`      | Inicia uma condição de pré-processamento                   |
| `#ifdef`   | Verifica se uma macro está definida                        |
| `#ifndef`  | Verifica se uma macro **não** está definida                |
| `#elif`    | “Senão se” do pré-processador                              |
| `#else`    | Alternativa de uma condição                                |
| `#endif`   | Encerra uma condição                                       |
| `#error`   | Força um erro durante a compilação                         |
| `#line`    | Altera informações de linha/arquivo usadas pelo compilador |
| `#pragma`  | Envia uma instrução específica para o compilador           |

# Pontos a lembrar

* Nem todo código em C precisa ter uma diretiva, porem, basicamente 90% terão uma diretiva, normalmente a stdio.h pois é a mais comum por se tratar de Output e Input de informações, podendo ser usada também como parte de debug de código.

* Vale ressaltar que diretivas podem assim como bibliotecas de Python ser declaradas em qualquer linha de código, mas é uma boa prática sempre coloca-los nas primeiras linhas para evitar certos tipos de problemas com interpretação do código.



