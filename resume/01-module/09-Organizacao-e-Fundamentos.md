# 📚 Resumo 09 - Estruturas, organização e fundamentos de dados

---

## 🎯 Objetivos da Aula

* Agrupar dados relacionados em tipos personalizados com `struct`, `enum` e `union`
* Dominar o acesso aos membros via operador ponto (`.`) e ponteiros (`->`)
* Simplificar declarações de tipos com `typedef` e manipular arrays de estruturas
* Estruturar projetos em múltiplos arquivos (`.h` com *include guards* e `.c`)
* Aplicar encapsulamento básico com `static` e princípios de programação modular

---

## 🌱 Introdução

> Neste módulo aprendemos a organizar informação de forma estruturada, criar tipos de dados personalizados e dividir um programa em vários ficheiros.

Até agora trabalhámos com variáveis individuais (`int`, `float`, `char`). Em programas maiores, precisamos de representar entidades com várias características — e é aqui que entram as `struct`.

---

## 📜 Visão Geral da Organização de Dados e Módulos

```mermaid
flowchart LR
    A["Tipos Compostos<br>struct / enum / union"] --> B["Simplificação<br>typedef + Arrays"]
    B --> C["Modularização<br>headers (.h) + código (.c)"]
    C --> D["Encapsulamento<br>static + interfaces públicas"]

```

---

## 🧩 O que são Estruturas (`struct`)

 Uma `struct` é um **tipo de dado definido pelo programador** que agrupa várias variáveis, potencialmente de tipos diferentes, numa única estrutura. Cada variável dentro dela chama-se **membro** ou **campo**.

### Exemplo - Representar um Equipamento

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

### Declaração de uma instância

Depois de definir a estrutura, criam-se variáveis desse tipo — chamadas **instâncias da estrutura**.

```c
struct Equipamento equipamento1;
struct Equipamento equipamento2;
struct Equipamento equipamento3;
```

Cada instância tem os **seus próprios valores**, independentemente das outras.

### Inicialização de estruturas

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

### Alterar valores dos membros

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

## 🌱 Acesso aos Membros: `.` e `->`

### Operador ponto (`.`)

Acede diretamente aos membros de uma **instância**.

```c
struct Pessoa pessoa1 = { .nome = "Carlos", .idade = 25 };

printf("Nome: %s\n", pessoa1.nome);
printf("Idade: %d\n", pessoa1.idade);
pessoa1.idade = 26;
```

### Operador seta (`->`)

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

## 🔄 Introdução a `typedef`

### Criando Aliases e Conjuntos de Registros

* **`typedef`**: cria um nome alternativo (*alias*) para um tipo existente, evitando repetir `struct` em cada declaração. Também funciona com tipos primitivos e ponteiros (`typedef unsigned int Codigo;`).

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
> ⚠️ **Importante**: `typedef` **não cria um tipo novo** — apenas um nome alternativo para um tipo existente.

---

## 🗂️ Arrays de Estruturas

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

## 🚀 Introdução a Enumerações (`enum`) e Uniões (`union`)

### 1️⃣ Constantes Nomeadas (`enum`)

Define um **conjunto de constantes inteiras com nomes associados**. Útil para representar estados ou opções limitadas. Por padrão inicia em `0`, mas aceita valores manuais (os seguintes incrementam `+1` a partir do anterior).

```c
enum Estado {
    DESLIGADO = 0, // 0
    LIGADO,        // 1
    MANUTENCAO = 5,// 5
    ERRO           // 6
}
```

> 💡 Quando não especificamos um valor, o elemento seguinte recebe o valor do anterior **mais um**.

### Utilização

```c
enum Estado estado = LIGADO;

if (estado == LIGADO) {
    printf("Equipamento ligado!\n");
}
```

### `enum` com `typedef`

```c
typedef enum {
    DESLIGADO,
    LIGADO,
    MANUTENCAO
} Estado;

Estado estado = MANUTENCAO;
```

> ⚠️ **Importante**: Em C, os valores de um `enum` são **constantes inteiras**. Não há validação rigorosa de valores como noutras linguagens.


### 2️⃣ Partilha de Memória (`union`)

A `union` é outro tipo de estrutura definida pelo programador. A diferença principal está na **forma como os membros ocupam a memória**.

* **`struct`** → cada membro tem o **seu próprio espaço** de armazenamento
* **`union`** → todos os membros **partilham a mesma região** de memória

```c
union Dado {
    int inteiro;
    float decimal;
    char caractere;
};

union Dado valor;
valor.inteiro = 100;
valor.decimal = 10.5f; // sobrescreve a mesma região de memória
```

> ⚠️ **Atenção**: Ao escrever em um membro da `union`, os valores anteriores dos outros membros deixam de estar disponíveis. Não use `union` como conversão genérica de tipos.

### Quando utilizar `union`?

| Contexto | Exemplo |
| --- | --- |
| **Sistemas embebidos** | Otimização de memória |
| **Protocolos de comunicação** | Representação de dados em formatos diferentes |
| **Formatos binários** | Interpretar a mesma região de formas distintas |


---

## 📊 Múltiplos Arquivos (`.h` e `.c`) 

Em projetos maiores, dividir o código facilita a manutenção, leitura e reutilização.

### Separando Interface e Implementação

| Arquivo | Papel no Projeto | Inclusão |
| --- | --- | --- |
| **`.h` (*Header*)** | Declarações, protótipos e tipos partilhados (protegidos por *include guard*: `#ifndef` / `#define` / `#endif`). | `#include "arquivo.h"` (projeto) / `#include <stdio.h>` (biblioteca) |
| **`.c` (*Source*)** | Implementação das funções e lógica interna. | Compilado em conjunto ou separado (`gcc -c`) |

* #### Ficheiro header (`.h`)
 
```c
#ifndef MATEMATICA_H
#define MATEMATICA_H

int somar(int a, int b);
int subtrair(int a, int b);

#endif
```

> 💡 `#ifndef`, `#define` e `#endif` formam um **include guard**, que evita processar o mesmo header repetidamente na mesma unidade de compilação.

* #### Implementação no `.c`

```c
#include "matematica.h"

int somar(int a, int b) {
    return a + b;
}

int subtrair(int a, int b) {
    return a - b;
}
```

* #### Utilização no `main.c`

```c
#include <stdio.h>
#include "matematica.h"

int main(void) {
    int resultado = somar(10, 5);
    printf("Resultado: %d\n", resultado);
    return 0;
}
```

### Organização dos ficheiros

```text
Projeto
├── main.c          → Programa principal
├── matematica.c    → Implementações
└── matematica.h    → Declarações
```

### Compilação de múltiplos ficheiros

* Tudo de uma vez:

```bash
gcc -std=c17 -Wall -Wextra -Wpedantic main.c matematica.c -o programa
```

* Compilação separada (mais controle):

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

## 📦 Encapsulamento com `static`

C não possui `private` ou `public`, mas podemos ocultar dados declarando variáveis globais com **`static`** dentro do arquivo `.c` (ligação interna - inacessível fora daquele arquivo) e expondo apenas funções públicas no `.h`:

### Encapsulamento através de funções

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

## 🧱 Introdução à Programação Modular

A programação modular divide o programa em partes menores, organizadas por responsabilidades. Cada módulo concentra funcionalidades relacionadas.

Exemplo de organização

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

## 📊 Resumo para Consulta Rápida

| Conceito | Finalidade |
| --- | --- |
| `struct` | Agrupa diferentes variáveis numa única estrutura de dados. |
| `.` / `->` | Acede membros diretamente (`.`) ou via ponteiro (`->`). |
| `typedef` | Cria um nome alternativo (*alias*) para um tipo existente. |
| Array de `struct` | Armazena várias instâncias em sequência (`lista[i].campo`). |
| `enum` | Define constantes inteiras com nomes associados. |
| `union` | Faz todos os membros partilharem a mesma região de memória. |
| `.h` / `.c` | Separa declarações/protótipos (`.h`) de implementações (`.c`). |
| *Include guard* | Evita inclusão duplicada de um `.h` (`#ifndef` / `#define` / `#endif`). |
| `static` (global) | Restringe a visibilidade da variável/função ao arquivo `.c` atual. |

---

### 💡 Dica Final

> Implemente o **mini projeto de inventário (exercício 10)** antes de avançar: juntar `struct`, `typedef`, `enum` e múltiplos arquivos (`.h`/`.c`) consolida toda a base estrutural antes de mergulharmos em arrays, matrizes e gestão de memória.