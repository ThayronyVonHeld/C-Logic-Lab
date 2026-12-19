# 📚 Resumo 08 - Funções

---

## 🎯 Objetivos da Aula

* Compreender a importância das funções na organização e reutilização do código.
* Distinguir entre **declaração (protótipo)**, **definição** e **chamada** de funções
* Diferenciar **parâmetros** de **argumentos** e dominar os tipos de retorno e `void`
* Entender a **passagem de argumentos por valor** em C e como ponteiros permitem alterar variáveis originais
* Compreender o **escopo de variáveis** (local vs. global) e seus impactos na previsibilidade do código
* Conhecer a **recursividade** (caso base + chamada recursiva) e seus cuidados com a pilha (*stack*)
* Aprender a modularizar projetos separando declarações em `.h` (*include guards*) e implementações em `.c`

---

## 📜 Fluxo de Execução e Modularização

```mermaid
flowchart LR
    A["1. Protótipo<br>int somar(int a, int b);"] --> B["2. Chamada em main()<br>somar(10, 20)"]
    B --> C["3. Execução da Definição<br>Copia argumentos e roda corpo"]
    C --> D["4. Retorno (return)<br>Devolve valor ao ponto de chamada"]

```

---

## 🧩 Declaração, Protótipo e Definição

### Os 4 Elementos de uma Função

Uma função possui **tipo de retorno**, **nome**, **parâmetros** e **corpo (`{ }`)**. Como o compilador C precisa conhecer a função antes de ela ser chamada, usamos **protótipos** para poder organizar as definições após a `main()`.

* **Declaração (Protótipo)**: informa o nome, parâmetros e tipo de retorno ao compilador.
* **Definição**: contém o código efetivo executado pela função.

```c
#include <stdio.h>

// Protótipo (declaração)
int somar(int a, int b);

int main(void) {
    int resultado = somar(10, 20); // chamada da função
    printf("Resultado: %d\n", resultado);
    return 0;
}

// Definição
int somar(int a, int b) {
    return a + b;
}

```

> ⚠️ **Atenção**: O protótipo deve corresponder exatamente ao tipo de retorno e aos tipos dos parâmetros da definição.

---

## 🌱 Parâmetros, Argumentos e Retorno (`void`)

### Comunicando Dados e Resultados

* **Parâmetros**: variáveis declaradas na definição da função para receber dados (`int numero1, int numero2`).
* **Argumentos**: valores efetivamente enviados durante a chamada (`somar(10, 20)`).
* **`return`**: devolve um valor compatível com o tipo declarado e encerra a função.
* **`void`**: indica que a função não retorna valor (ou não recebe parâmetros, como em `void iniciar(void)`). Em funções `void`, `return;` pode encerrar a execução antecipadamente.

| Tipo | Finalidade | Exemplo |
| --- | --- | --- |
| **`int`** | Devolve um inteiro | `int dobrar(int numero)` |
| **`float`** / **`double`** | Devolve um decimal simples / dupla precisão | `float calcularMedia(float a, float b)` |
| **`char`** | Devolve um caractere | `char obterInicial(void)` |
| **`void`** | Não devolve valor | `void apresentarMensagem(void)` |

```c
void verificarIdade(int idade) {
    if (idade < 0) {
        printf("Idade inválida.\n");
        return; // encerra antecipadamente a função void
    }
    printf("Idade válida.\n");
}

```

---

## 🔄 Passagem de Argumentos por Valor

### Cópia do Valor vs. Endereço de Memória

Em C, **todos os argumentos são passados por valor**: a função recebe uma **cópia** do dado enviado, portanto alterar o parâmetro dentro da função não modifica a variável original.

```c
void alterarCopia(int numero) {
    numero = 100; // altera apenas a cópia local
}

int main(void) {
    int valor = 10;
    alterarCopia(valor);
    printf("Fora da função: %d\n", valor); // continua 10
    return 0;
}

```

### Alterando a Variável Original com Ponteiros

C não possui passagem por referência nativa, mas podemos passar o **endereço de memória** (`&valor`) para um ponteiro (`int *numero`). Mesmo aqui, C continua passando por valor, o que é copiado é o endereço.

```c
void alterarOriginal(int *numero) {
    *numero = 100; // altera o conteúdo no endereço apontado
}

int main(void) {
    int valor = 10;
    alterarOriginal(&valor);
    printf("Valor atualizado: %d\n", valor); // exibe 100
    return 0;
}

```

---

## 🚀 Escopo de Variáveis: Local vs. Global

### Visibilidade e Tempo de Vida

| Característica | Variável Local | Variável Global |
| --- | --- | --- |
| **Declaração** | Dentro de uma função ou bloco `{ }`. | Fora de todas as funções (topo do arquivo). |
| **Acesso** | Apenas dentro do seu escopo. | Visível para as funções do arquivo após a declaração. |
| **Tempo de vida** | Duração do bloco ou função. | Durante toda a execução do programa. |
| **Valor inicial automático** | Indeterminado ("lixo") se não inicializada. | Inicializada com `0` se não houver inicializador. |

```c
int contador = 0; // global: acessível por várias funções

void incrementar(void) {
    int passo = 1; // local: existe apenas dentro de incrementar()
    contador += passo;
}

```

> 💡 **Boa prática**: Evite variáveis globais desnecessárias. Prefira comunicar dados entre funções por meio de **parâmetros e valores de retorno** para manter o código previsível e fácil de testar.

---

## 📊 Recursividade (Introdução)

### Quando uma Função Chama a Si Mesma

Toda função recursiva exige dois elementos essenciais:

1. **Caso base**: condição de parada que encerra a recursão.
2. **Chamada recursiva**: chamada da própria função com um problema progressivamente menor.

```c
// Fatorial: 5! = 5 * 4 * 3 * 2 * 1 = 120 | 0! = 1
int fatorial(int numero) {
    if (numero == 0 || numero == 1) {
        return 1; // caso base
    }
    return numero * fatorial(numero - 1); // chamada recursiva
}

```

> ⚠️ **Cuidado**: Sem um caso base alcançável, as chamadas infinitas esgotam a memória da pilha (*stack overflow*). Além disso, loops (`for`/`while`) costumam consumir menos memória para tarefas iterativas simples.

---

## 🔄 Organização Modular (`.h` e `.c`)

### Separando Declarações e Implementações

Dividir responsabilidades em funções melhora reutilização, manutenção, legibilidade e testes. Em projetos maiores, separamos protótipos e código em arquivos distintos:

* **`operacoes.h`** (protótipos protegidos por *include guard* `#ifndef` / `#define` / `#endif` contra inclusões duplicadas):

```c
#ifndef OPERACOES_H
#define OPERACOES_H

int somar(int a, int b);
int multiplicar(int a, int b);

#endif

```

* **`operacoes.c`** (implementações):

```c
#include "operacoes.h"

int somar(int a, int b) { return a + b; }
int multiplicar(int a, int b) { return a * b; }

```

* **`main.c`** (coordenação do programa) e compilação conjunta no GCC:

```bash
gcc -std=c17 -Wall -Wextra -Wpedantic main.c operacoes.c -o programa

```

---

## 📊 Resumo para Consulta Rápida

| Conceito | Finalidade | Exemplo |
| --- | --- | --- |
| Declaração / Protótipo | Informa que a função existe antes da chamada | `int somar(int a, int b);` |
| Definição | Contém o corpo e as instruções da função | `int somar(int a, int b) { ... }` |
| Chamada | Executa a função | `somar(10, 20);` |
| Parâmetros / Argumentos | Variáveis da função / valores enviados | `int n` / `dobrar(5)` |
| `return` | Devolve um resultado e encerra a função | `return resultado;` |
| `void` | Indica ausência de retorno ou parâmetros | `void iniciar(void)` |
| Passagem por valor | Envia uma cópia do argumento para a função | `alterar(valor)` |
| Variável local / global | Escopo restrito ao bloco / escopo no arquivo | Dentro vs. fora das funções |
| Recursividade | Função que chama a si mesma até um caso base | `fatorial(n - 1)` |
| *Include guard* | Evita inclusão repetida de cabeçalhos `.h` | `#ifndef` / `#define` / `#endif` |

---

### 💡 Dica Final

> Domine bem **funções** e **estruturas de repetição** agora: elas são a base direta para manipular **arrays e matrizes** nos próximos módulos e serão essenciais quando avançarmos para **ponteiros e gestão de memória**.