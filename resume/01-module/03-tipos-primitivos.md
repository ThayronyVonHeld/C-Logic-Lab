# 📚 Resumo 03 - Variáveis, tipos de dados e comentários

---

## 🎯 Objetivos da Aula

* Compreender o conceito de variáveis, declaração, inicialização e alteração de valores
* Distinguir entre constantes com `const` e macros com `#define`
* Entender o funcionamento da tipagem estática e da declaração explícita de tipos em C
* Conhecer os tipos básicos (`int`, `float`, `double`, `char`) e os seus modificadores (`short`, `long`, `signed`, `unsigned`)
* Utilizar o operador `sizeof` para consultar o tamanho de tipos e variáveis em memória
* Aplicar comentários de linha (`//`) e de bloco (`/* */`) como boa prática
* Compreender como funcionam strings (arrays de caracteres terminados em `\0`) e os especificadores de formato em `printf()` e `scanf()`

---

## 🧩 O Que São Variáveis?

### Declaração, Inicialização e Alteração

* Uma **variável** é um espaço de memória identificado por um nome, utilizado para armazenar dados durante a execução do programa.
* Em C, toda variável precisa de um **tipo definido**, que determina o que pode armazenar, quanto espaço ocupa em memória e que operações são permitidas.

```c
int idade;                      // Declaração (valor indeterminado se for local)
int ano = 2026, quantidade = 10; // Declaração e inicialização múltipla
float altura = 1.85f;           // Inicialização de float (com sufixo f)
char inicial = 'T';             // Inicialização de caractere

idade = 25;                     // Atribuição de valor
idade = 26;                     // Alteração de valor compatível com o tipo

```

> 💡 **Atenção**: Uma variável local declarada dentro de uma função **sem inicialização explícita** possui um **valor indeterminado** ("lixo" de memória). Nunca utilizes o seu conteúdo antes de lhe atribuir um valor.

---

## 🌱 Constantes: `const` e `#define`

### Protegendo Valores Imutáveis

Constantes são valores que não devem ser alterados durante a execução do programa. Em C, definem-se de duas formas principais:

| Aspeto | `const` | `#define` |
| --- | --- | --- |
| **Natureza** | Declara um objeto constante. | Cria uma macro de substituição textual. |
| **Tipo** | Possui um tipo definido (ex: `const float PI = 3.14f;`). | Não possui tipo próprio (ex: `#define PI 3.14`). |
| **Escopo** | Segue as regras de escopo da linguagem. | Atua globalmente através do pré-processador. |
| **Memória** | Pode ocupar espaço de armazenamento. | Não cria necessariamente um objeto em memória. |

> 🌐 **Quando utilizar?**: Usa `const` quando precisares de um valor tipado que não deve ser modificado. Usa `#define` para macros, configurações e constantes simbólicas tratadas antes da compilação.

---

## 🔄 Tipagem Estática e Tipos Básicos

### Os Quatro Pilares de Dados

C utiliza **tipagem estática** sem inferência automática para declarações comuns: o tipo é definido na declaração e não muda durante a execução (mesmo que haja conversões implícitas, como atribuir `3.5` a um `int`, o que descarta a parte decimal e guarda `3`).

| Tipo | Descrição | Exemplo | Nota Importante |
| --- | --- | --- | --- |
| **`int`** | Números inteiros (sem casas decimais) | `int idade = 25;` | Pode ser positivo, negativo ou zero. |
| **`float`** | Números reais de precisão simples | `float altura = 1.85f;` | O sufixo `f` indica literal do tipo `float`. |
| **`double`** | Números reais de precisão dupla | `double pi = 3.14159;` | Literais decimais sem sufixo são `double` por padrão. |
| **`char`** | Um único caractere | `char letra = 'A';` | Ocupa exatamente **1 byte**. Usa aspas simples (`'A'`), diferente de strings (`"A"`). |

---

## 🚀 Modificadores de Tipos

### Ajustando Sinal e Capacidade

Os modificadores alteram a capacidade de representação e o suporte a valores negativos dos tipos inteiros:

| Tipo | Característica |
| --- | --- |
| **`short int`** | Inteiro com capacidade não superior à de `int`. |
| **`int`** | Inteiro padrão. |
| **`long int`** | Inteiro com capacidade não inferior à de `int`. |
| **`long long int`** | Inteiro com capacidade não inferior à de `long int`. |
| **`signed int`** | Inteiro com sinal (negativos e positivos; equivalente a `int`). |
| **`unsigned int`** | Inteiro sem sinal (apenas valores $\ge 0$, dobrando a faixa positiva). |

> 🌐 **Portabilidade**: Os tamanhos exatos dependem da arquitetura e do compilador. Não assumas que `int` tem sempre 4 bytes ou `long` tem sempre 8 bytes.

---

## 📊 Tipos Derivados e o Operador `sizeof`

### Descobrindo o Tamanho em Memória

Além dos tipos básicos, C permite criar **tipos derivados** (arrays, ponteiros, funções, `struct` e `union`). Para saber exatamente quantos bytes um tipo ou variável ocupa, utilizamos o operador **`sizeof`**:

```c
#include <stdio.h>

int main(void) {
    printf("int: %zu bytes\n", sizeof(int));
    printf("float: %zu bytes\n", sizeof(float));
    printf("double: %zu bytes\n", sizeof(double));
    printf("char: %zu byte\n", sizeof(char));
    return 0;
}
```

* `sizeof` devolve um valor do tipo **`size_t`** (inteiro sem sinal para representar tamanhos).
* O especificador **`%zu`** é o correto para imprimir valores `size_t` com `printf()`.
* Por definição da linguagem, **`sizeof(char)` é sempre igual a 1 byte**.

---

## 📜 Ciclo de Vida e Memória de uma Variável

```mermaid
flowchart LR
    A["1. Declaração<br>(int idade;)"] --> B["2. Inicialização<br>(idade = 25;)"]
    B --> C["3. Utilização / Leitura<br>(printf('%d', idade))"]
    C --> D["4. Alteração<br>(idade = 26;)"]

```

---

## 🔄 Comentários e Boas Práticas

### Documentando o Código

| Tipo | Sintaxe | Utilização |
| --- | --- | --- |
| **Linha** | `// comentário` | Notas curtas numa única linha. |
| **Bloco** | `/* comentário */` | Explicações mais longas que ocupam várias linhas. |

* Usa comentários para explicar a **intenção** do código, evita repetir o óbvio e mantém-nos atualizados.

---

## 🌍 Arrays de Caracteres e Strings em C

Uma diferença importante entre C e linguagens como Kotlin é que C não possui um tipo String nativo.

Em C, uma string é representada normalmente por um array de caracteres (char) terminado por um caractere especial chamado terminador nulo (\0), que indica exatamente onde a palavra termina:

```c
char nome[] = "Thayrony"; // Ocupa 9 posições: 8 letras + '\0' no índice 8
```

```mermaid
flowchart LR
    C0["0: 'T'"] --- C1["1: 'h'"] --- C2["2: 'a'"] --- C3["3: 'y'"] --- C4["4: 'r'"] --- C5["5: 'o'"] --- C6["6: 'n'"] --- C7["7: 'y'"] --- C8["8: '\\0'"]

```

* `'A'` é um **caractere** (`char`), enquanto `"A"` é uma **string** (`'A'` + `'\0'`).
* O tamanho do array deve comportar sempre todos os caracteres **mais 1 posição para o `\0`** (ex: `char nome[4] = "Ana";`).


- Também podemos inicializar um array caractere por caractere:
```c
char palavra[] = {'C', 'a', 's', 'a', '\0'};
```

- Diferença entre caractere e string:
```c
char letra = 'A';
char palavra[] = "Ana";
```

-> char letra: armazena um único caractere.
-> char palavra[]: armazena vários  caracteres e o terminador nulo.

> Atenção: o tamanho do array precisa comportar todos os caracteres e o \0.
> char nome[4] = "Ana"; // Correto
---

## 📈 Especificadores de Formato (`printf` e `scanf`)

### Comunicando com o Terminal

| Tipo | `printf()` | `scanf()` | Utilização / Nota |
| --- | --- | --- | --- |
| `int` | `%d` | `%d` | Números inteiros |
| `float` | `%f` | `%f` | Decimais simples (ex: `%.2f` limita a 2 casas decimais) |
| `double` | `%f` | `%lf` | Decimais de precisão dupla |
| `char` | `%c` | ` %c` | O espaço antes de `%c` no `scanf` ignora quebras de linha pendentes |
| String | `%s` | `%s` | Para linhas completas, prefere-se `fgets()` |
| `unsigned int` / `long` / `long long` | `%u` / `%ld` / `%lld` | `%u` / `%ld` / `%lld` | Inteiros modificados |
| `size_t` | `%zu` | — | Resultado do operador `sizeof` |

> ⚠️ **Regra de Ouro no `scanf()`**: Utiliza sempre **`&`** antes do nome das variáveis (ex: `scanf("%d", &idade);`) para indicar o **endereço de memória** onde o valor lido deve ser guardado.

---

>💡 **Dica**: Dê atenção especial ao sizeof, aos arrays de caracteres e à diferença entre float e double. São conceitos que voltarão a aparecer frequentemente quando começarmos a trabalhar com memória e ponteiros.