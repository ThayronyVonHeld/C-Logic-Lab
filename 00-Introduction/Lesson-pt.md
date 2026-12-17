# 00 – Introdução

## O que é programar

Programar é descrever, passo a passo, como resolver um problema para que o computador execute. Esse conjunto de passos se chama **algoritmo**. Uma receita de bolo é um algoritmo: tem ingredientes (entrada), modo de preparo (processamento) e o bolo pronto (saída).

## Lógica de programação

Quase todo programa deste repositório segue o mesmo caminho:

1. **Entrada:** o programa pede um dado (`scanf`).
2. **Processamento:** faz contas e decisões (operadores, `if`, laços).
3. **Saída:** mostra o resultado (`printf`).

Antes de escrever código, descreva os passos em português. Exemplo da média de um aluno: ler nota 1, ler nota 2, somar as duas, dividir por 2, mostrar o resultado. Escrever o código fica bem mais fácil depois disso (veja o [Ex. 5](../01-Fundamentals/Exercises%20-%20Basic%20Sequence/Passo%201%20-%20Sequencias%20Basicas/Exercicio%205%20-%20Media%20entre%20notas/A5.c)).

## Seu primeiro programa em C

```c
#include <stdio.h>

int main() {
    printf("Ola, Mundo!\n");
    return 0;
}
```

- `#include <stdio.h>` traz as funções de entrada e saída, como `printf` e `scanf`.
- `int main()` é onde o programa começa a rodar.
- `printf` escreve na tela. O `\n` pula de linha.
- `return 0;` avisa ao sistema que o programa terminou sem erro.

Este é o [exercício 1](../01-Fundamentals/Exercises%20-%20Basic%20Sequence/Passo%201%20-%20Sequencias%20Basicas/Exercicio%201%20-%20Ola%20Mundo/A1.c).

## Compilar e executar

O C precisa ser **compilado**: um programa (o compilador) traduz o código em um executável.

```bash
gcc -Wall programa.c -o programa     # compila
./programa                           # executa (no Windows: programa.exe)
```

- **Linux:** instale com `sudo apt install build-essential`.
- **macOS:** `xcode-select --install`.
- **Windows:** instale o MinGW (ou use o WSL).

Se o programa usa `math.h` (como `sqrt` e `pow`), acrescente `-lm` ao final do comando.

Neste repositório, os scripts da pasta `scripts/` fazem isso por você: `./scripts/run.sh 34` compila e roda o exercício 34.

## Como ler um erro do compilador

```text
A24.c:19:59: error: 'valor_viagem2' undeclared (first use in this function)
```

Leia da esquerda para a direita: **arquivo**, **linha**, **coluna** e a **mensagem**. Comece sempre pelo primeiro erro, porque os seguintes costumam ser consequência dele.

## Como usar este repositório

1. Leia a lição do tópico (`Lesson-pt.md`).
2. Tente resolver os exercícios do Passo sem olhar o código pronto. O README de cada Passo tem o resumo do que cada um pede.
3. Compare com a sua solução, rode e teste com valores diferentes (inclusive os extremos).
4. Consulte os guias em `docs/` quando travar.

Próximo tópico: [01 – Fundamentos](../01-Fundamentals/Lesson-pt.md).
