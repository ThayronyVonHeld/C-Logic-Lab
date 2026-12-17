# 📚 Resumo 04 - Operadores e conversão de tipos

---

## 🎯 Objetivos da Aula

* Dominar os operadores aritméticos, relacionais, lógicos, de atribuição e de incremento/decremento
* Compreender a avaliação de curto-circuito (`&&` e `||`) e a diferença entre pré e pós-incremento
* Entender o funcionamento dos operadores bit a bit (*bitwise*) e a sua importância em sistemas embebidos
* Aplicar regras de precedência e associatividade na avaliação de expressões
* Distinguir entre conversão implícita, conversão explícita (*casting*) e promoção de tipos
* Introduzir o conceito de ponteiros (`&` e `*`) e a constante `NULL`

---

## 📜 Ordem Simplificada de Precedência

```mermaid
flowchart LR
    A["1. Agrupamento<br>() [] . ->"] --> B["2. Unários<br>++ -- ! ~ sizeof"]
    B --> C["3. Aritméticos<br>* / % depois + -"]
    C --> D["4. Comparação<br>&lt; &lt;= &gt; &gt;= == !="]
    D --> E["5. Bitwise e Lógicos<br>&amp; ^ | depois &amp;&amp; ||"]
    E --> F["6. Atribuição<br>= += -= *= /= %="]

```

---

## 🧩 Operadores Aritméticos

### Matemática Básica em C

| Operador | Operação | Exemplo |
| --- | --- | --- |
| **`+`** | Adição | `10 + 5` = `15` |
| **`-`** | Subtração | `10 - 5` = `5` |
| **`*`** | Multiplicação | `10 * 5` = `50` |
| **`/`** | Divisão | `10 / 5` = `2` |
| **`%`** | Resto da divisão (módulo) | `10 % 3` = `1` |

> ⚠️ **Atenção à divisão inteira**: Dividir dois inteiros descarta a parte decimal (`10 / 3` resulta em `3`). Para obter decimais, usa pelo menos um operando decimal (`10.0f / 3.0f`). Além disso, o operador `%` só funciona com **tipos inteiros**.

---

## 🌱 Operadores Relacionais e Lógicos

### Comparando Valores e Combinando Condições

Em C, o resultado de qualquer comparação é um inteiro: **`1`** (verdadeiro) ou **`0`** (falso).

| Categoria | Operadores | Função / Nota |
| --- | --- | --- |
| **Relacionais** | `==`, `!=`, `>`, `<`, `>=`, `<=` | Comparam dois valores (ex: `idade >= 18`). **Não confundir `=` (atribuição) com `==` (comparação)**. |
| **Lógicos** | `&&` (AND), `||` (OR), `!` (NOT) | Combinam ou invertem condições. |

### Tabela-Verdade Básica

| `A` | `B` | `A && B` | `A || B` |
| --- | --- | --- | --- |
| `0` | `0` | `0` | `0` |
| `0` | `1` | `0` | `1` |
| `1` | `0` | `0` | `1` |
| `1` | `1` | `1` | `1` |

> 💡 **Curiosidade (Curto-circuito)**: Os operadores `&&` e `||` evitam avaliar a segunda condição quando o resultado já é conhecido. Exemplo: em `if (numero != 0 && 10 / numero > 2)`, se `numero` for `0`, a divisão nunca é executada, evitando um erro de divisão por zero.

---

## 🔄 Atribuição, Incremento e Decremento

### Simplificando Atualizações de Variáveis

* **Atribuição composta**: `+=`, `-=`, `*=`, `/=`, `%=` (ex: `x += 5` equivale a `x = x + 5`).
* **Incremento (`++`) e Decremento (`--`)**: aumentam ou diminuem uma variável em 1 unidade.

| Forma | Nome | Comportamento | Exemplo (com `a = 5`) |
| --- | --- | --- | --- |
| **`++a`** / **`--a`** | Pré-incremento / decremento | Altera primeiro e utiliza o novo valor depois. | `b = ++a;` → `a = 6`, `b = 6` |
| **`a++`** / **`a--`** | Pós-incremento / decremento | Utiliza o valor atual primeiro e altera depois. | `b = a++;` → `a = 6`, `b = 5` |

---

## 🚀 Operadores Bit a Bit (Bitwise)

### Manipulação Direta de Bits

Diferentemente dos operadores lógicos, os operadores *bitwise* atuam diretamente na representação binária de números inteiros — essenciais em **sistemas embebidos**, microcontroladores e comunicação com hardware.

| Operador | Nome | Funcionamento | Exemplo (`a = 5 [0101]`, `b = 3 [0011]`) |
| --- | --- | --- | --- |
| **`&`** | AND | Bit será `1` se ambos forem `1`. | `5 & 3` = `1` (`0001`) |
| **`|`** | OR | Bit será `1` se pelo menos um for `1`. | `5 | 3` = `7` (`0111`) |
| **`^`** | XOR | Bit será `1` se os bits forem diferentes. | `5 ^ 3` = `6` (`0110`) |
| **`~`** | NOT | Inverte todos os bits. | `~5` = `-6` (em complemento de dois) |
| **`<<`** | Left Shift | Desloca bits para a esquerda. | `5 << 1` = `10` (`1010`) |
| **`>>`** | Right Shift | Desloca bits para a direita. | `8 >> 1` = `4` (`0100`) |

---

## 📊 Precedência e Associatividade

### Controlando a Ordem das Operações

* **Precedência**: define quais operadores são avaliados primeiro (ex: `2 + 3 * 4` resulta em `14`, enquanto `(2 + 3) * 4` resulta em `20`).
* **Associatividade**: define a direção quando há empate de precedência (ex: `20 - 5 - 3` é avaliado da esquerda para a direita → `12`; já atribuições `=` e unários vão da direita para a esquerda).

> 🌐 **Boa Prática**: Sempre que uma expressão tiver vários operadores, usa parênteses `()` para tornar o código legível e evitar erros subtis de interpretação.

---

## 🔄 Conversão de Tipos (Casting) e Promoção

### Transformando Valores Entre Tipos

| Tipo de Conversão | Como Funciona | Exemplo |
| --- | --- | --- |
| **Implícita** | Realizada automaticamente pelo compilador em atribuições ou expressões com tipos diferentes. | `int a = 5; float b = 2.5f; float r = a + b;` |
| **Explícita (*Casting*)** | Indicada pelo programador com a sintaxe `(tipo) valor`. | `float r = (float)10 / 3;` → `3.333333` |

* **Truncamento**: converter `double` para `int` (ex: `(int)15.75`) resulta em `15` — descarta a parte decimal sem arredondar.
* **Promoção de tipos**: tipos inteiros menores que `int` (como `char` e `short`) são geralmente promovidos para `int` ou `unsigned int` antes de operações aritméticas. Em expressões mistas, a referência didática de precisão segue `int → float → double`.

---

## 🌍 Introdução aos Ponteiros e `NULL`

### Acedendo a Endereços de Memória

Um **ponteiro** é uma variável que armazena o **endereço de memória** de outro objeto ou função.

```c
#include <stdio.h>

int main(void) {
    int numero = 10;
    int *ptr = &numero; // ptr guarda o endereço de 'numero'

    printf("Valor: %d\n", numero);
    printf("Endereco: %p\n", (void*)ptr);
    printf("Valor apontado: %d\n", *ptr); // desreferenciação

    return 0;
}

```

| Operador / Constante | Significado |
| --- | --- |
| **`&`** | Obtém o endereço de memória de uma variável. |
| **`*`** | Declara um ponteiro ou acede ao valor apontado (*dereference*). |
| **`NULL`** | Constante de ponteiro nulo (indica que o ponteiro não aponta para um objeto válido). |

> ⚠️ **Regra de Segurança**: Inicializa sempre os teus ponteiros e **nunca desreferencies um ponteiro `NULL`**.

---
