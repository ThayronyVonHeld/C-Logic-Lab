# 📚 Resumo 09 - Estruturas, Organização e Fundamentos de Dados

> Neste módulo aprendemos a organizar informação de forma estruturada, criar tipos de dados personalizados e dividir um programa em vários ficheiros.

Até agora trabalhámos com variáveis individuais (`int`, `float`, `char`). Em programas maiores, precisamos de representar entidades com várias características — e é aqui que entram as `struct`.

---

## 🎯 Objetivos da Aula

* Compreender o que é uma `struct` e como a definir
* Declarar, inicializar e manipular instâncias de estruturas
* Distinguir os operadores `.` e `->`
* Utilizar `typedef` para simplificar declarações
* Combinar estruturas com arrays
* Compreender `enum` e `union`
* Organizar código em múltiplos ficheiros (`.c` e `.h`)
* Aplicar princípios de programação modular e encapsulamento

---

## 🗺️ Mapa Mental do Módulo

```mermaid
flowchart TD
    A[Estruturas e Organização de Dados] --> B[struct]
    A --> C[Operadores]
    A --> D[typedef]
    A --> E[Arrays de estruturas]
    A --> F[enum]
    A --> G[union]
    A --> H[Organização em ficheiros]
    A --> I[Programação modular]

    B --> B1[Definição]
    B --> B2[Instância]
    B --> B3[Inicialização]

    C --> C1[. ponto]
    C --> C2[-> seta]

    H --> H1[.c implementação]
    H --> H2[.h declarações]
    H --> H3[include guard]
    H --> H4[static / internal linkage]
```

---

## 1️⃣ O que são Estruturas (`struct`)?

> 🌐 Uma `struct` é um **tipo de dado definido pelo programador** que agrupa várias variáveis, potencialmente de tipos diferentes, numa única estrutura. Cada variável dentro dela chama-se **membro** ou **campo**.

### Exemplo — Representar um Equipamento

```c
struct Equipamento {
    char nome[50];
    int codigo;
    float tensao;
    float corrente;
};
```

| Membro | Tipo | Finalidade |
| --- | --- | --- |
| `nome` | `char[50]` | Nome do equipamento |
| `codigo` | `int` | Código identificador |
| `tensao` | `float` | Tensão elétrica |
| `corrente` | `float` | Corrente elétrica |

> ⚠️ **Importante**: Definir uma `struct` **não cria** automaticamente uma variável. Estamos apenas a definir um novo **formato de dados**.

### 1.1 Declaração de uma instância

Depois de definir a estrutura, criam-se variáveis desse tipo — chamadas **instâncias da estrutura**.

```c
struct Equipamento equipamento1;
struct Equipamento equipamento2;
struct Equipamento equipamento3;
```

Cada instância tem os **seus próprios valores**, independentemente das outras.

### 1.2 Inicialização de estruturas

**Por ordem dos membros:**

```c
struct Equipamento equipamento1 = {
    "Multimetro",
    101,
    12.0,
    2.5
};
```

**Com inicializadores designados** (mais legível, menos erros de ordem):

```c
struct Equipamento equipamento1 = {
    .nome = "Multimetro",
    .codigo = 101,
    .tensao = 12.0,
    .corrente = 2.5
};
```

### 1.3 Alterar valores dos membros

```c
equipamento1.codigo = 101;
equipamento1.tensao = 12.0;
equipamento1.corrente = 2.5;
```

> 💡 Para membros **array de caracteres**, não podemos usar `=` diretamente depois da declaração. É necessário `strcpy()` da biblioteca `string.h`:

```c
#include <string.h>

strcpy(equipamento1.nome, "Multimetro");
```

---

## 2️⃣ Acesso aos Membros: `.` e `->`

### 2.1 Operador ponto (`.`)

Acede diretamente aos membros de uma **instância**.

```c
struct Pessoa pessoa1 = { .nome = "Carlos", .idade = 25 };

printf("Nome: %s\n", pessoa1.nome);
printf("Idade: %d\n", pessoa1.idade);
pessoa1.idade = 26;
```

### 2.2 Operador seta (`->`)

Acede aos membros através de um **ponteiro para estrutura**.

```c
struct Pessoa pessoa1 = { .nome = "Carlos", .idade = 25 };
struct Pessoa *ptr = &pessoa1;

printf("Nome: %s\n", ptr->nome);
printf("Idade: %d\n", ptr->idade);
ptr->idade = 30;
```

> 🌐 O operador `->` é uma forma abreviada de `(*ptr).idade`. Os parênteses são obrigatórios porque o `.` tem precedência superior ao `*`.

### 📌 Diferença para memorizar

| Operador | Utilização |
| --- | --- |
| `.` | Acesso direto à estrutura (instância) |
| `->` | Acesso através de um ponteiro para estrutura |

```c
pessoa1.idade       // Instância
ptr->idade          // Ponteiro
(*ptr).idade        // Equivalente a ptr->idade
```

> ⚠️ **Atenção**: O ponteiro precisa de apontar para uma estrutura **válida**. Aceder a membros através de um ponteiro inválido ou nulo provoca **comportamento indefinido**.

---

## 3️⃣ Introdução a `typedef`

> 🌐 `typedef` cria um **alias (nome alternativo)** para um tipo de dado existente. Muito útil com estruturas para evitar repetir `struct`.

### Sem `typedef`

```c
struct Pessoa {
    char nome[50];
    int idade;
};

struct Pessoa pessoa1;
```

### Com `typedef`

```c
typedef struct {
    char nome[50];
    int idade;
} Pessoa;

Pessoa pessoa1;
```

### 3.1 `typedef` com estruturas nomeadas

```c
typedef struct Pessoa {
    char nome[50];
    int idade;
} Pessoa;
```

* `struct Pessoa` → identificação da estrutura
* `Pessoa` → alias criado pelo `typedef`

Ambas as formas funcionam:

```c
struct Pessoa pessoa1;
Pessoa pessoa2;
```

### 3.2 `typedef` com outros tipos

```c
typedef unsigned int Codigo;
Codigo equipamento = 100;

typedef int* PonteiroInt;
PonteiroInt ptr;
```

> ⚠️ **Importante**: `typedef` **não cria um tipo novo** — apenas um nome alternativo para um tipo existente.

---

## 4️⃣ Arrays de Estruturas

> 🌐 Combinar `struct` + arrays permite armazenar vários **registos do mesmo tipo**.

```c
typedef struct {
    char nome[50];
    int codigo;
    float tensao;
} Equipamento;

Equipamento equipamentos[3] = {
    {"Multimetro", 101, 12.0},
    {"Osciloscopio", 102, 24.0},
    {"Fonte", 103, 5.0}
};
```

| Índice | Nome | Código | Tensão |
| --- | --- | --- | --- |
| 0 | Multimetro | 101 | 12.0 |
| 1 | Osciloscopio | 102 | 24.0 |
| 2 | Fonte | 103 | 5.0 |

**Sintaxe de acesso:** primeiro o índice, depois o membro.

```c
equipamentos[0].nome
equipamentos[1].codigo
equipamentos[2].tensao
```

### 4.1 Percorrer arrays de estruturas

```c
for (int i = 0; i < 3; i++) {
    printf("Nome: %s\n", equipamentos[i].nome);
    printf("Codigo: %d\n\n", equipamentos[i].codigo);
}
```

> 💡 Muito utilizado em sistemas de gestão, inventários, cadastros e aplicações com conjuntos de registos.

---

## 5️⃣ Introdução a `enum`

> 🌐 `enum` define um **conjunto de constantes inteiras com nomes associados**. Útil para representar estados ou opções limitadas.

```c
enum Estado {
    DESLIGADO,
    LIGADO,
    MANUTENCAO
};
```

**Valores atribuídos automaticamente:**

| Constante | Valor |
| --- | --- |
| `DESLIGADO` | 0 |
| `LIGADO` | 1 |
| `MANUTENCAO` | 2 |

### Utilização

```c
enum Estado estado = LIGADO;

if (estado == LIGADO) {
    printf("Equipamento ligado!\n");
}
```

### 5.1 Definir valores manualmente

```c
enum Estado {
    DESLIGADO = 0,
    LIGADO = 1,
    MANUTENCAO = 5,
    ERRO              // = 6 (anterior + 1)
};
```

> 💡 Quando não especificamos um valor, o elemento seguinte recebe o valor do anterior **mais um**.

### 5.2 `enum` com `typedef`

```c
typedef enum {
    DESLIGADO,
    LIGADO,
    MANUTENCAO
} Estado;

Estado estado = MANUTENCAO;
```

> ⚠️ **Importante**: Em C, os valores de um `enum` são **constantes inteiras**. Não há validação rigorosa de valores como noutras linguagens.

---

## 6️⃣ Introdução a `union`

> 🌐 A `union` é outro tipo de estrutura definida pelo programador. A diferença principal está na **forma como os membros ocupam a memória**.

* **`struct`** → cada membro tem o **seu próprio espaço** de armazenamento
* **`union`** → todos os membros **partilham a mesma região** de memória

### 6.1 Exemplo de `union`

```c
union Dado {
    int inteiro;
    float decimal;
    char caractere;
};

union Dado valor;

valor.inteiro = 100;
printf("Inteiro: %d\n", valor.inteiro);

valor.decimal = 10.5;
printf("Decimal: %.2f\n", valor.decimal);
```

> ⚠️ Ao atribuir um valor a um membro, **estamos a usar essa região para esse membro**. Não devemos assumir que os valores anteriores dos outros membros continuam disponíveis.

### 6.2 Diferença visual

```mermaid
flowchart LR
    subgraph Struct["Struct: membros em espaços separados"]
        direction TB
        S1[int<br>inteiro]
        S2[float<br>decimal]
        S3[char<br>caractere]
    end

    subgraph Union["Union: membros partilham o mesmo espaço"]
        direction TB
        U1[int / float / char<br>mesma região de memória]
    end
```

Uma `union` ocupa espaço suficiente para armazenar o seu **maior membro**, considerando alinhamento.

### 6.3 Quando utilizar `union`?

| Contexto | Exemplo |
| --- | --- |
| **Sistemas embebidos** | Otimização de memória |
| **Protocolos de comunicação** | Representação de dados em formatos diferentes |
| **Formatos binários** | Interpretar a mesma região de formas distintas |

> ⚠️ **Atenção**: Ler um membro diferente daquele que foi escrito tem **regras específicas** na linguagem C e **não deve** ser usado como conversão genérica de tipos.

---

## 7️⃣ Organização em Múltiplos Ficheiros (`.c` e `.h`)

> 🌐 Em projetos maiores, dividir o código facilita a **manutenção, leitura e reutilização**.

| Extensão | Finalidade |
| --- | --- |
| **`.c`** | Implementações de funções e lógica do programa |
| **`.h`** | Declarações, protótipos, tipos e definições partilhadas |

### 7.1 Ficheiro header (`.h`)

```c
#ifndef MATEMATICA_H
#define MATEMATICA_H

int somar(int a, int b);
int subtrair(int a, int b);

#endif
```

> 💡 `#ifndef`, `#define` e `#endif` formam um **include guard**, que evita processar o mesmo header repetidamente na mesma unidade de compilação.

### 7.2 Implementação no `.c`

```c
#include "matematica.h"

int somar(int a, int b) {
    return a + b;
}

int subtrair(int a, int b) {
    return a - b;
}
```

> 💡 **Aspas** `"..."` → headers do próprio projeto. **Sinais de menor/maior** `<...>` → bibliotecas padrão.

### 7.3 Utilização no `main.c`

```c
#include <stdio.h>
#include "matematica.h"

int main(void) {
    int resultado = somar(10, 5);
    printf("Resultado: %d\n", resultado);
    return 0;
}
```

### 7.4 Organização dos ficheiros

```text
Projeto
├── main.c          → Programa principal
├── matematica.c    → Implementações
└── matematica.h    → Declarações
```

### 7.5 Compilação de múltiplos ficheiros

**Tudo de uma vez:**

```bash
gcc -std=c17 -Wall -Wextra -Wpedantic main.c matematica.c -o programa
```

**Compilação separada (mais controlo):**

```bash
gcc -c main.c -o main.o
gcc -c matematica.c -o matematica.o
gcc main.o matematica.o -o programa
```

| Comando | Função |
| --- | --- |
| `-c` | Compila sem criar o executável final |
| `main.o` / `matematica.o` | Ficheiros objeto |
| Último comando | Realiza a **ligação** (*linking*) |

---

## 8️⃣ Encapsulamento e Organização de Dados em C

> 🌐 C **não possui** modificadores de acesso (`private`, `protected`, `public`) como Java. Mas podemos **controlar como os dados são utilizados** através da organização do código.

### 8.1 Encapsulamento através de funções

**`contador.h`**

```c
#ifndef CONTADOR_H
#define CONTADOR_H

void incrementar(void);
void reiniciar(void);
int obterValor(void);

#endif
```

**`contador.c`**

```c
#include "contador.h"

static int valor = 0;

void incrementar(void) { valor++; }
void reiniciar(void)   { valor = 0; }
int  obterValor(void)  { return valor; }
```

**`main.c`**

```c
#include <stdio.h>
#include "contador.h"

int main(void) {
    incrementar();
    incrementar();
    printf("Contador: %d\n", obterValor());  // 2

    reiniciar();
    printf("Contador: %d\n", obterValor());  // 0
    return 0;
}
```

> 🌐 **`static int valor = 0;`** → ligação **interna** (*internal linkage*): só pode ser acedida **dentro de `contador.c`**. O `main.c` não consegue aceder diretamente a `valor`.

> 💡 **Não é encapsulamento idêntico ao de Java**, mas é uma forma de **ocultar detalhes de implementação** e controlar o acesso aos dados.

---

## 9️⃣ Introdução à Programação Modular

> 🌐 A programação modular divide o programa em **partes menores**, organizadas por responsabilidades. Cada módulo concentra funcionalidades relacionadas.

### 9.1 Exemplo de organização

| Módulo | Responsabilidade |
| --- | --- |
| `main.c` | Controlar a execução principal |
| `equipamento.c` | Gerir os equipamentos |
| `equipamento.h` | Disponibilizar as declarações do módulo |
| `menu.c` | Apresentar e gerir menus |
| `menu.h` | Disponibilizar as funções do menu |
| `ficheiro.c` | Gerir leitura e gravação de dados |
| `ficheiro.h` | Disponibilizar as funções de ficheiros |

### 9.2 Vantagens da programação modular

| Vantagem | Descrição |
| --- | --- |
| 🗂️ **Organização** | Cada ficheiro tem uma responsabilidade |
| 🔧 **Manutenção** | Mais fácil encontrar e corrigir problemas |
| ♻️ **Reutilização** | Um módulo pode ser usado em diferentes projetos |
| 👁️ **Legibilidade** | Código mais fácil de compreender |
| 👥 **Trabalho em equipa** | Diferentes programadores em módulos distintos |
| 📈 **Escalabilidade** | Facilita o crescimento do projeto |

### 9.3 Relação com a programação orientada a objetos

Embora C **não seja orientada a objetos nativa**, podemos usar ideias semelhantes:

| Em C | Conceito OOP aproximado |
| --- | --- |
| `struct` | Agrupar dados (atributos) |
| Funções | Operações sobre dados (métodos) |
| Headers | Interfaces públicas |
| `static` | Ocultação (privacidade) |

> 💡 Esta organização aproxima-se de classes, métodos e encapsulamento — mas **não implementa diretamente** os mecanismos OOP de Java ou C++.

---

## 📌 Resumo para Consulta Rápida

| Conceito | Descrição |
| --- | --- |
| `struct` | Agrupa diferentes variáveis num único tipo de dado |
| **Instância** | Variável criada a partir de uma estrutura |
| `.` | Acede diretamente aos membros de uma estrutura |
| `->` | Acede aos membros através de um ponteiro |
| `typedef` | Cria um nome alternativo para um tipo existente |
| **Array de estruturas** | Armazena várias instâncias de uma estrutura |
| `enum` | Define constantes inteiras com nomes associados |
| `union` | Permite que diferentes membros partilhem a mesma região de memória |
| `.c` | Ficheiro com implementações em C |
| `.h` | Ficheiro com declarações e interfaces |
| **Include guard** | Evita inclusões repetidas de um header |
| `static` (global) | Restringe a ligação do identificador ao ficheiro atual |
| **Programação modular** | Divide o programa em módulos com responsabilidades específicas |

---

## 🧠 Conceitos que Deves Memorizar

1. `struct` permite agrupar dados de diferentes tipos.
2. Uma **estrutura** é um tipo de dado; uma **instância** é uma variável desse tipo.
3. O operador `.` é utilizado para aceder diretamente aos membros.
4. O operador `->` é utilizado para aceder aos membros através de ponteiros.
5. `typedef` cria um nome alternativo para um tipo.
6. `enum` representa conjuntos de constantes inteiras nomeadas.
7. `union` permite que diferentes membros partilhem a mesma região de memória.
8. Arrays podem armazenar várias estruturas do mesmo tipo.
9. Ficheiros `.h` disponibilizam declarações e ficheiros `.c` contêm implementações.
10. A programação modular divide o programa em partes organizadas e reutilizáveis.
11. C **não possui** modificadores de acesso como `private` e `public`, mas permite ocultar detalhes de implementação através da organização dos módulos e de `static`.

---

## 🏋️ Exercícios de Fixação

> Progresso: **0 / 10**

| # | Título | Descrição |
| --- | --- | --- |
| 1 | **Criar uma estrutura** | Cria `Pessoa` com `nome`, `idade`, `altura`. Declara uma instância e inicializa. |
| 2 | **Aceder aos membros** | Usa `.` para mostrar nome e idade. Depois altera a idade. |
| 3 | **Ponteiros com estruturas** | Cria um ponteiro para `Pessoa` e usa `->` para consultar/modificar. |
| 4 | **Utilizar `typedef`** | Cria alias `Produto` para estrutura com `nome`, `codigo`, `preco`. |
| 5 | **Array de estruturas** | Cria 3 instâncias de `Produto` num array e apresenta os dados. |
| 6 | **Criar um `enum`** | Define `EstadoEquipamento` com `DESLIGADO`, `LIGADO`, `MANUTENCAO`. Testa com `if`. |
| 7 | **Criar uma `union`** | Define `Valor` com `inteiro`, `decimal`, `caractere`. Atribui um de cada vez. |
| 8 | **Separar ficheiros** | Cria `main.c`, `operacoes.c` e `operacoes.h` com soma e subtração. Compila com GCC. |
| 9 | **Encapsulamento** | Cria módulo `contador` com variável `static` e funções para incrementar/reiniciar/consultar. |
| 10 | **Mini projeto** | Sistema de inventário de equipamentos eletrónicos usando `struct`, `typedef`, `enum` e múltiplos ficheiros. |

---

## 💎 Recomendação Final

> Antes de avançar, tenta implementar o **mini projeto de inventário**. É um excelente exercício para juntar `struct`, `typedef`, `enum`, funções e organização modular num único programa.

---