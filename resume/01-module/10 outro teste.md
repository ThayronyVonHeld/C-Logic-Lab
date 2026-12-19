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

Este resumo tem como objetivo aprender a como organizar informações de forma mais estruturada, criar tipos de dados personalizados e dividir um programa em vários ficheiros.

Até agora, trabalhámos principalmente com variáveis individuais, como int, float e char. Entretanto, em programas maiores, é comum precisarmos de representar entidades que possuem várias características.

Por exemplo, um equipamento eletrónico pode ter nome, código, tensão e corrente. Em vez de criar várias variáveis independentes, podemos agrupá-las numa estrutura utilizando struct.

---

## 📜 Visão Geral da Organização de Dados e Módulos

```mermaid
flowchart LR
    A["Tipos Compostos<br>struct / enum / union"] --> B["Simplificação<br>typedef + Arrays"]
    B --> C["Modularização<br>headers (.h) + código (.c)"]
    C --> D["Encapsulamento<br>static + interfaces públicas"]

```

---

## 🧩 Estruturas (`struct`)

### Agrupando Dados de Tipos Diferentes

Uma `struct` cria um novo formato de dado que reúne várias variáveis (**membros** ou **campos**) sob um mesmo nome. Definir a `struct` cria apenas o molde; as variáveis criadas a partir dela são chamadas de **instâncias**.

```c
#include <stdio.h>
#include <string.h>

struct Equipamento {
    char nome[50];
    int codigo;
    float tensao;
    float corrente;
};

int main(void) {
    // Inicialização designada (mais legível e evita erros de ordem)
    struct Equipamento eq1 = {
        .nome = "Multimetro",
        .codigo = 101,
        .tensao = 12.0f,
        .corrente = 2.5f
    };

    // Para alterar strings após a declaração, usamos strcpy() de <string.h>
    strcpy(eq1.nome, "Osciloscopio");
    eq1.codigo = 102;

    return 0;
}

```

> ⚠️ **Atenção**: Strings (`char[]`) dentro de uma `struct` não aceitam atribuição direta com `=` após a declaração; utilize `strcpy()`.

---

## 🌱 Acesso aos Membros: `.` e `->`

### Instância Direta vs. Ponteiro para Estrutura

| Operador | Utilização | Exemplo |
| --- | --- | --- |
| **`.`** | Acesso direto aos membros de uma instância. | `pessoa1.idade = 26;` |
| **`->`** | Acesso aos membros através de um ponteiro (`(*ptr).idade`). | `ptr->idade = 30;` |

```c
struct Pessoa {
    char nome[50];
    int idade;
};

int main(void) {
    struct Pessoa p1 = { .nome = "Carlos", .idade = 25 };
    struct Pessoa *ptr = &p1;

    printf("Direto: %s (%d)\n", p1.nome, p1.idade);
    ptr->idade = 30; // equivalente a (*ptr).idade = 30;

    return 0;
}

```

> ⚠️ **Cuidado**: O ponteiro deve apontar para uma estrutura válida antes de usar `->`. Acessar membros via ponteiro nulo ou inválido gera comportamento indefinido.

---

## 🔄 `typedef` e Arrays de Estruturas

### Criando Aliases e Conjuntos de Registros

* **`typedef`**: cria um nome alternativo (*alias*) para um tipo existente (sem criar um novo tipo independente), evitando repetir `struct` em cada declaração. Também funciona com tipos primitivos e ponteiros (`typedef unsigned int Codigo;`).

```c
typedef struct {
    char nome[50];
    int codigo;
    float tensao;
} Equipamento;

```

* **Arrays de estruturas**: combinam `[]` (índice do array) com `.` (membro da `struct`) para armazenar e percorrer listas de registros.

```c
Equipamento equipamentos[3] = {
    {"Multimetro", 101, 12.0f},
    {"Osciloscopio", 102, 24.0f},
    {"Fonte", 103, 5.0f}
};

for (int i = 0; i < 3; i++) {
    printf("%s - Código: %d\n", equipamentos[i].nome, equipamentos[i].codigo);
}

```

---

## 🚀 Enumerações (`enum`) e Uniões (`union`)

### Constantes Nomeadas (`enum`)

Define um conjunto de constantes inteiras com nomes associados. Por padrão inicia em `0`, mas aceita valores manuais (os seguintes incrementam `+1` a partir do anterior).

```c
typedef enum {
    DESLIGADO = 0, // 0
    LIGADO,        // 1
    MANUTENCAO = 5,// 5
    ERRO           // 6
} Estado;

Estado atual = LIGADO;

```

### Partilha de Memória (`union`)

Enquanto na `struct` cada membro tem seu próprio espaço, na `union` **todos os membros partilham a mesma região de memória** (com tamanho suficiente para o maior membro, considerando alinhamento). Muito usada em sistemas embebidos e protocolos para economizar memória.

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

---

## 📊 Múltiplos Arquivos (`.h` e `.c`) e Encapsulamento

### Separando Interface e Implementação

| Arquivo | Papel no Projeto | Inclusão |
| --- | --- | --- |
| **`.h` (*Header*)** | Declarações, protótipos e tipos partilhados (protegidos por *include guard*: `#ifndef` / `#define` / `#endif`). | `#include "arquivo.h"` (projeto) / `#include <stdio.h>` (biblioteca) |
| **`.c` (*Source*)** | Implementação das funções e lógica interna. | Compilado em conjunto ou separado (`gcc -c`) |

```bash
# Compilação direta ou separada em arquivos objeto (.o)
gcc -std=c17 -Wall -Wextra -Wpedantic main.c matematica.c -o programa

```

### Encapsulamento com `static` e Programação Modular

C não possui `private` ou `public`, mas podemos ocultar dados declarando variáveis globais com **`static`** dentro do arquivo `.c` (ligação interna — inacessível fora daquele arquivo) e expondo apenas funções públicas no `.h`:

```c
// contador.c
#include "contador.h"

static int valor = 0; // visível apenas dentro de contador.c

void incrementar(void) { valor++; }
int obterValor(void) { return valor; }

```

* **Programação modular**: divide o sistema por responsabilidades (`main.c`, `equipamento.h/.c`, `menu.h/.c`, `ficheiro.h/.c`), facilitando manutenção, trabalho em equipe, testes e escalabilidade — aproximando-se conceitualmente de classes e encapsulamento.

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

## 📈 Exercícios de Fixação

1. **Criar uma estrutura**: defina `struct Pessoa` (`nome`, `idade`, `altura`), declare uma instância e inicialize seus valores.
2. **Aceder aos membros**: exiba `nome` e `idade` usando `.` e depois altere a idade.
3. **Ponteiros com estruturas**: crie um ponteiro para `Pessoa` e use `->` para consultar e modificar a idade.
4. **Utilizar `typedef`**: crie o alias `Produto` para uma estrutura com `nome`, `código` e `preço`.
5. **Array de estruturas**: armazene 3 instâncias de `Produto` em um array e exiba os dados de cada uma.
6. **Criar um `enum`**: defina `EstadoEquipamento` (`DESLIGADO`, `LIGADO`, `MANUTENCAO`) e teste uma variável com `if`.
7. **Criar uma `union`**: defina `Valor` (`inteiro`, `decimal`, `caractere`) e atribua valores a cada membro um de cada vez.
8. **Separar arquivos**: crie `main.c`, `operacoes.c` e `operacoes.h` (soma e subtração) e compile com GCC.
9. **Encapsulamento**: crie um módulo `contador` com uma variável `static` e funções para incrementar, reiniciar e consultar.
10. **Mini projeto**: construa um sistema de inventário de equipamentos eletrônicos unindo `struct`, `typedef`, `enum` e funções em múltiplos arquivos.

---

### 💡 Dica Final

> Implemente o **mini projeto de inventário (exercício 10)** antes de avançar: juntar `struct`, `typedef`, `enum` e múltiplos arquivos (`.h`/`.c`) consolida toda a base estrutural antes de mergulharmos em arrays, matrizes e gestão de memória.