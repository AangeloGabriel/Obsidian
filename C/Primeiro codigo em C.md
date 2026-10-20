
> [!NOTE] Explicação
> Parte explicando como funciona o primeiro código em C, além de desmembrar cada parte do código e explicar seu funcionamento por trás, dessa forma se tem como entender não apenas o retorno do código mas também como funciona toda a cadeia de eventos até o resultado 'Ola, Mundo'


O primeiro código em C é no mesmo estilo de todos os 'primeiro código' de diferentes linguagens, o famoso 'Hello Word'. 

```
#include <stdio.h>

int main(void){
    printf("Ola, mundo");
    return 0;

}
```

# Explicação sobre o código

## Diretiva de Pré Processamento
### Include
O include faz parte das [[Diretivas de pré processamento]], não é em si uma instrução normal da linguagem de C mas uma instrução para o pré processador de qual arquivo utilizar antes da compilação do código, de forma geral, linhas iniciadas por  `#` representam diretivas de pré-processamento.

### <stdio.h>
O `stdio.h` é o arquivo que será incluído através da diretiva `#include`. Ele é um arquivo de cabeçalho (_header_) da biblioteca padrão de C.
Durante o pré-processamento, o conteúdo de `stdio.h` é processado/incluído, disponibilizando declarações de funções, tipos e macros. Depois disso, o compilador consegue interpretar corretamente funções declaradas nesse header, como `printf` e `scanf`.

## Estrutura do Código

A estrutura geral de uma função em C é:
```
tipo_de_retorno nome_da_funcao(parametros) {
    // corpo da função
}
```

Então, no nosso caso:
```
int main(void){
    printf("Ola, mundo");
    return 0;
}
```

* **int:** Serve indicando que será retornado um valor Inteiro;
* **main**: É o nome da função principal do programa. Em um programa C comum, a execução começa por ela;
* **void:** nessa forma, significa que a função não recebe parâmetros.
* **return 0:** O valor a ser retornado se o código funcionar.
