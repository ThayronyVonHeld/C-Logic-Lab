# 📚 Resumo 05 - Entrada e saída de dados (Input/Output)

---

## 🎯 Objetivos da Aula

* Compreender o conceito de Input/Output (I/O) e os fluxos padrão (`stdin`, `stdout`, `stderr`) da biblioteca `<stdio.h>`
* Dominar a apresentação de dados e formatação de saída com `printf()`
* Aprender a ler diferentes tipos de dados com `scanf()` e compreender o papel do operador `&`
* Distinguir entre o uso de especificadores de formato em `printf()` e `scanf()` (incluindo `%f` vs `%lf`)
* Utilizar `fgets()` para a leitura segura de strings com espaços e remover o `\n` com `strcspn()`
* Compreender o funcionamento do buffer de entrada e evitar problemas ao misturar `scanf()` e `fgets()`

---

## 🛠️ Introdução
A entrada e saída de dados, também conhecida como Input/Output (I/O), permite que um programa receba informações do utilizador e apresente resultados no ecrã.

Em C, as principais funções utilizadas para isso pertencem à biblioteca stdio.h (Standard Input/Output).

As duas funções fundamentais são:
- printf() — apresenta informações no ecrã.
- scanf() — recebe dados introduzidos pelo utilizador.

Também vamos conhecer fgets(), uma alternativa importante para ler textos e strings.

---

## 🧩 Saída de Dados com `printf()`

### Apresentar Mensagens e Variáveis

A função `printf()`, da biblioteca `<stdio.h>`, apresenta texto, variáveis e resultados formatados no terminal.

```c
#include <stdio.h>

int main(void) {
    int idade = 25;
    float altura = 1.85f;
    char inicial = 'T';

    printf("Idade: %d anos\n", idade);
    printf("Altura: %.2f metros\n", altura);
    printf("Inicial: %c\n", inicial);

    return 0;
}

```

* **`\n`**: caractere especial que representa uma quebra de linha. Sem ele, as mensagens surgem na mesma linha.
* **Controlo de formatação**:
* `%.2f` → limita a 2 casas decimais.
* `%10d` → reserva 10 posições (alinhado à direita).
* `%05d` → completa com zeros à esquerda até 5 dígitos.
* `%-10d` → reserva 10 posições (alinhado à esquerda).



---

## 🌱 Entrada de Dados com `scanf()`

### Receber Valores do Teclado

A função `scanf()` lê dados formatados introduzidos pelo utilizador e armazena-os nas variáveis indicadas.

```c
#include <stdio.h>

int main(void) {
    int idade;
    float altura;
    double peso;
    char inicial;

    printf("Idade: ");
    scanf("%d", &idade);

    printf("Altura: ");
    scanf("%f", &altura);

    printf("Peso: ");
    scanf("%lf", &peso);

    printf("Inicial do nome: ");
    scanf(" %c", &inicial); // Espaço ignora '\n' e espaços pendentes

    return 0;
}

```

> 💡 **Por que razão usar `&`?**: O operador `&` obtém o **endereço de memória** da variável, pois `scanf()` precisa de saber *onde* gravar o valor lido. **Exceção**: arrays de caracteres usados como strings normalmente são passados **sem** `&`.

> ⚠️ **Atenção ao espaço em `" %c"`**: Em leituras consecutivas, colocar um espaço antes de `%c` faz com que o `scanf()` ignore espaços em branco, tabulações e quebras de linha (`\n`) deixadas pela entrada anterior.

---

## 🔄 Especificadores de Formato

### `printf()` vs `scanf()`

| Especificador | Tipo | Em `printf()` | Em `scanf()` |
| --- | --- | --- | --- |
| **`%d`** / **`%i`** | `int` | Apresenta inteiro com sinal. | Recebe inteiro com sinal (`%i` aceita diferentes bases). |
| **`%u`** | `unsigned int` | Apresenta inteiro sem sinal. | Recebe inteiro sem sinal. |
| **`%f`** | `float` / `double` | Apresenta `float` (promovido a `double`) ou `double`. | Recebe **`float*`**. |
| **`%lf`** | `double` | — | Recebe **`double*`**. |
| **`%c`** | `char` | Apresenta um caractere. | Recebe um caractere. |
| **`%s`** | Array de `char` | Apresenta uma string. | Lê uma string (para no primeiro espaço). |
| **`%ld`** / **`%lld`** | `long` / `long long` | Inteiros longos / muito longos. | Inteiros longos / muito longos. |
| **`%zu`** | `size_t` | Tamanho de objetos (ex: `sizeof`). | Tamanho de objetos. |

---

## 🚀 Introdução ao&#x20;**`fgets()`**&#x20; - leitura de strings

Até agora, utilizámos `scanf()` para receber números e caracteres.

Mas e se quisermos receber o nome completo de uma pessoa?

Podemos tentar:

```
char nome[50];

scanf("%s", nome);
```

Entretanto, existe um problema: `%s` interrompe a leitura quando encontra um espaço em branco.

Se o utilizador introduzir:

```
João Silva
```

A variável receberá apenas:

```
João
```

Para resolver isso, podemos utilizar `fgets()`.

### 💡 Como funciona&#x20;**`fgets()`**?

A função `fgets()` lê uma linha de texto, incluindo espaços, até encontrar uma quebra de linha ou atingir o limite indicado.

Sintaxe:

```
fgets(variavel, tamanho, stdin);
```

- `variavel`: array onde o texto será armazenado.
- `tamanho`: quantidade máxima de caracteres a armazenar, incluindo o terminador `\0`.
- `stdin`: origem da leitura, neste caso a entrada padrão (teclado).

**Exemplo:**

```
#include <stdio.h>

int main(void) {
    char nome[50];

    printf("Introduza o seu nome completo: ");
    fgets(nome, sizeof(nome), stdin);

    printf("Olá, %s", nome);

    return 0;
}
```

Possível execução:

```
Introduza o seu nome completo: João Silva
Olá, João Silva
```
O que significa&#x20;**`stdin`**?**

`stdin` significa *Standard Input*, ou entrada padrão.

É o fluxo de dados utilizado pelo programa para receber informações. Normalmente, corresponde ao teclado.

Existem também:

- `stdout` — saída padrão, normalmente o terminal.
- `stderr` — saída de erro padrão, normalmente o terminal.

Esses três fluxos fazem parte da biblioteca `stdio.h`.

### 📜 O terminador&#x20;**`\0`**&#x20;e a quebra de linha

Quando `fgets()` consegue ler uma linha com espaço disponível, inclui o caractere `\n` se este couber no array e, em seguida, adiciona `\0` para terminar a string.

Por exemplo, a entrada:

```
João Silva
```

Pode ficar armazenada internamente assim:

```
J o ã o   S i l v a \n \0
```

Isso significa que, se utilizarmos `printf()` sem controlar a quebra de linha, podemos obter linhas adicionais inesperadas.

Uma forma comum de remover o `\n` é utilizar `strcspn()` da biblioteca `string.h`:

```
#include <stdio.h>
#include <string.h>

int main(void) {
    char nome[50];

    printf("Nome: ");
    fgets(nome, sizeof(nome), stdin);

    nome[strcspn(nome, "\n")] = '\0';

    printf("Olá, %s!\n", nome);

    return 0;
}
```

A expressão:

```
nome[strcspn(nome, "\n")] = '\0';
```

Encontra a posição da primeira quebra de linha e substitui-a pelo terminador da string.

---

## 📊 Comparação: `scanf()` vs `fgets()`

| Critério | `scanf()` | `fgets()` |
| --- | --- | --- |
| **Tipo de leitura** | Leitura formatada por especificadores. | Leitura de linhas completas de texto. |
| **Espaços em branco** | `%s` pára no primeiro espaço. | Lê espaços normalmente. |
| **Segurança de tamanho** | Requer largura explícita (ex: `%9s`) para não ultrapassar o array. | Limita automaticamente a quantidade de caracteres lidos. |
| **Quebra de linha (`\n`)** | Pode deixar o `\n` por ler no buffer. | Pode incluir o `\n` no final da string antes do `\0`. |
| **Uso recomendado** | Números (`int`, `float`, `double`) e caracteres isolados. | Nomes completos, frases e linhas de texto. |

---

## 🔄 Cuidados com Buffers e Limites de Memória

### O Problema de Misturar `scanf()` e `fgets()`

Quando o utilizador escreve `25` e carrega em **Enter**, o buffer `stdin` recebe `'2'`, `'5'` e `'\n'`. O `scanf("%d", &idade)` lê o número, mas deixa o `'\n'` para trás. Se chamares `fgets()` logo a seguir, ele consome esse `'\n'` imediatamente e parece "ignorar" a leitura do nome.

### Como Resolver?

Consome os caracteres restantes da linha usando `getchar()` antes do `fgets()`:

```c
int c;
scanf("%d", &idade);

while ((c = getchar()) != '\n' && c != EOF) {
    // Limpa o restante da linha no buffer
}

fgets(nome, sizeof(nome), stdin);

```

> 🌐 **Regra de Memória**: Nunca permitas que uma entrada ultrapasse a capacidade do array. Para `char nome[10]`, cabem no máximo **9 caracteres de texto + 1 terminador `\0`**.

---

## 🌍 Resumo das Funções de I/O (`<stdio.h>`)

| Função | Finalidade | Exemplo |
| --- | --- | --- |
| **`printf()`** | Apresentar dados formatados | `printf("%d", idade);` |
| **`scanf()`** | Receber dados formatados | `scanf("%d", &idade);` |
| **`fgets()`** | Ler uma linha de texto com limite | `fgets(nome, sizeof(nome), stdin);` |
| **`getchar()`** | Ler um único caractere | `getchar();` |
| **`puts()`** | Apresentar string com quebra de linha | `puts(nome);` |
| **`putchar()`** | Apresentar um único caractere | `putchar('A');` |

---
