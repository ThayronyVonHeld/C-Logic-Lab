# **09 — Estruturas, organização e fundamentos de dados**

Fundamentos de C Organização de dados

Neste módulo, vamos aprender a organizar informações de forma mais estruturada, criar tipos de dados personalizados e dividir um programa em vários ficheiros.

Até agora, trabalhámos principalmente com variáveis individuais, como `int`, `float` e `char`. Entretanto, em programas maiores, é comum precisarmos de representar entidades que possuem várias características.

Por exemplo, um equipamento eletrónico pode ter nome, código, tensão e corrente. Em vez de criar várias variáveis independentes, podemos agrupá-las numa estrutura utilizando `struct`.

## **1. O que são estruturas (**`struct`**)?**

Uma `struct` (structure) é um tipo de dado definido pelo programador que permite agrupar várias variáveis, potencialmente de tipos diferentes, dentro de uma única estrutura.

Cada variável dentro da estrutura é chamada de **membro** ou **campo**.

Imagine que queremos representar um equipamento eletrónico:

```
struct Equipamento {
    char nome[50];
    int codigo;
    float tensao;
    float corrente;
};
```

Neste exemplo, criámos uma estrutura chamada `Equipamento` que contém quatro membros:

| Membro     | Tipo       | Finalidade           |
| ---------- | ---------- | -------------------- |
| `nome`     | `char[50]` | Nome do equipamento  |
| `codigo`   | `int`      | Código identificador |
| `tensao`   | `float`    | Tensão elétrica      |
| `corrente` | `float`    | Corrente elétrica    |

**Importante:** definir uma `struct` não significa criar automaticamente uma variável. Estamos apenas a definir um novo formato de dados que poderá ser utilizado posteriormente.

### **1.1. Declaração de uma instância**

Depois de definir a estrutura, podemos criar variáveis desse tipo. Essas variáveis são chamadas de **instâncias da estrutura**.

```
struct Equipamento {
    char nome[50];
    int codigo;
    float tensao;
    float corrente;
};

int main(void) {

    struct Equipamento equipamento1;

    return 0;
}
```

Agora, `equipamento1` é uma variável que possui todos os membros definidos na estrutura `Equipamento`.

Podemos criar várias instâncias:

```
struct Equipamento equipamento1;
struct Equipamento equipamento2;
struct Equipamento equipamento3;
```

Cada instância possui os seus próprios valores, independentemente das outras.

### **1.2. Inicialização de estruturas**

Podemos atribuir valores aos membros no momento da declaração:

```
struct Equipamento equipamento1 = {
    "Multimetro",
    101,
    12.0,
    2.5
};
```

Os valores são atribuídos pela ordem em que os membros foram declarados.

Também podemos utilizar inicializadores designados (*designated initializers*):

```
struct Equipamento equipamento1 = {
    .nome = "Multimetro",
    .codigo = 101,
    .tensao = 12.0,
    .corrente = 2.5
};
```

Esta abordagem identifica explicitamente cada membro, tornando o código mais legível e reduzindo erros de ordem.

### **1.3. Alterar valores dos membros**

Podemos modificar os membros de uma estrutura individualmente:

```
struct Equipamento equipamento1;

equipamento1.codigo = 101;
equipamento1.tensao = 12.0;
equipamento1.corrente = 2.5;
```

Para membros do tipo array de caracteres, como `nome`, não podemos atribuir uma nova string utilizando diretamente o operador `=` depois da declaração.

Uma possibilidade é utilizar `strcpy()`:

```
#include <stdio.h>
#include <string.h>

struct Equipamento {
    char nome[50];
    int codigo;
};

int main(void) {

    struct Equipamento equipamento1;

    strcpy(equipamento1.nome, "Multimetro");
    equipamento1.codigo = 101;

    printf("Equipamento: %s\n", equipamento1.nome);
    printf("Codigo: %d\n", equipamento1.codigo);

    return 0;
}
```

Neste exemplo, utilizamos `strcpy()` da biblioteca `string.h` para copiar o texto para o array `nome`.

## **2. Acesso aos membros: operadores&#x20;**`.`**&#x20;e&#x20;**`->`

Em C, existem duas formas principais de aceder aos membros de uma estrutura, dependendo de estarmos a trabalhar diretamente com uma instância ou através de um ponteiro.

### **2.1. Operador ponto (**`.`**)**

O operador `.` permite aceder diretamente aos membros de uma instância de estrutura.

```
struct Pessoa {
    char nome[50];
    int idade;
};

int main(void) {

    struct Pessoa pessoa1 = {
        .nome = "Carlos",
        .idade = 25
    };

    printf("Nome: %s\n", pessoa1.nome);
    printf("Idade: %d\n", pessoa1.idade);

    pessoa1.idade = 26;

    return 0;
}
```

Observe:

- `pessoa1.nome` acede ao membro `nome`.
- `pessoa1.idade` acede ao membro `idade`.
- `pessoa1.idade = 26` altera o valor da idade.

### **2.2. Operador seta (**`->`**)**

O operador `->` é utilizado quando temos um **ponteiro para uma estrutura**.

Observe:

```
struct Pessoa {
    char nome[50];
    int idade;
};

int main(void) {

    struct Pessoa pessoa1 = {
        .nome = "Carlos",
        .idade = 25
    };

    struct Pessoa *ptr = &pessoa1;

    printf("Nome: %s\n", ptr->nome);
    printf("Idade: %d\n", ptr->idade);

    ptr->idade = 30;

    return 0;
}
```

Neste caso:

- `ptr` guarda o endereço de `pessoa1`.
- `ptr->nome` acede ao membro `nome` através do ponteiro.
- `ptr->idade` acede ao membro `idade`.
- `ptr->idade = 30` modifica a idade da estrutura original.

O operador `->` é uma forma abreviada de escrever:

```
(*ptr).idade
```

Os parênteses são necessários porque o operador `.` tem precedência superior à desreferenciação `*`.

**Diferença para memorizar**

| Operador | Utilização                                   |
| -------- | -------------------------------------------- |
| `.`      | Acesso direto à estrutura                    |
| `->`     | Acesso através de um ponteiro para estrutura |

```
pessoa1.idade       // Instância
ptr->idade          // Ponteiro
(*ptr).idade        // Equivalente a ptr->idade
```

**Atenção:** o ponteiro precisa de apontar para uma estrutura válida. Aceder a membros através de um ponteiro inválido ou nulo provoca comportamento indefinido.

## **3. Introdução a&#x20;**`typedef`

A palavra-chave `typedef` permite criar um **alias (nome alternativo)** para um tipo de dado existente.

É especialmente útil quando trabalhamos com estruturas, pois evita repetir a palavra `struct` sempre que declaramos uma variável.

Sem `typedef`:

```
struct Pessoa {
    char nome[50];
    int idade;
};

int main(void) {

    struct Pessoa pessoa1;

    return 0;
}
```

Com `typedef`:

```
typedef struct {
    char nome[50];
    int idade;
} Pessoa;

int main(void) {

    Pessoa pessoa1;

    return 0;
}
```

Agora podemos declarar uma variável utilizando apenas `Pessoa`.

### **3.1.&#x20;**`typedef`**&#x20;com estruturas nomeadas**

Também podemos combinar `typedef` com uma estrutura que possui um nome próprio:

```
typedef struct Pessoa {
    char nome[50];
    int idade;
} Pessoa;
```

Neste caso:

- `struct Pessoa` é a identificação da estrutura.
- `Pessoa` é o alias criado pelo `typedef`.

Ambas as formas podem ser utilizadas para declarar variáveis:

```
struct Pessoa pessoa1;
Pessoa pessoa2;
```

### **3.2.&#x20;**`typedef`**&#x20;com outros tipos**

O `typedef` não é exclusivo das estruturas.

```
typedef unsigned int Codigo;

Codigo equipamento = 100;
```

Também pode ser utilizado com ponteiros:

```
typedef int* PonteiroInt;

PonteiroInt ptr;
```

Aqui, `PonteiroInt` passa a ser um nome alternativo para `int *`.

**Importante:** `typedef` não cria um tipo completamente novo com comportamento independente. Cria apenas um nome alternativo para um tipo existente.

## **4. Arrays de estruturas**

Podemos combinar estruturas com arrays para armazenar vários registos do mesmo tipo.

Por exemplo, imagine um sistema que precisa de armazenar informações de vários equipamentos eletrónicos.

```
#include <stdio.h>

typedef struct {
    char nome[50];
    int codigo;
    float tensao;
} Equipamento;

int main(void) {

    Equipamento equipamentos[3] = {
        {"Multimetro", 101, 12.0},
        {"Osciloscopio", 102, 24.0},
        {"Fonte", 103, 5.0}
    };

    printf("Equipamento: %s\n", equipamentos[0].nome);
    printf("Codigo: %d\n", equipamentos[0].codigo);

    return 0;
}
```

Criámos um array chamado `equipamentos` com três elementos do tipo `Equipamento`.

Podemos compreender a sua organização desta forma:

| Índice | Nome         | Código | Tensão |
| ------ | ------------ | ------ | ------ |
| 0      | Multimetro   | 101    | 12.0   |
| 1      | Osciloscopio | 102    | 24.0   |
| 2      | Fonte        | 103    | 5.0    |

Observe a sintaxe:

```
equipamentos[0].nome
equipamentos[1].codigo
equipamentos[2].tensao
```

Primeiro selecionamos a posição do array com `[]` e depois acedemos ao membro da estrutura com `.`.

### **4.1. Percorrer arrays de estruturas**

Podemos utilizar estruturas de repetição para percorrer todos os elementos:

```
#include <stdio.h>

typedef struct {
    char nome[50];
    int codigo;
} Equipamento;

int main(void) {

    Equipamento equipamentos[3] = {
        {"Multimetro", 101},
        {"Osciloscopio", 102},
        {"Fonte", 103}
    };

    for (int i = 0; i < 3; i++) {
        printf("Nome: %s\n", equipamentos[i].nome);
        printf("Codigo: %d\n\n", equipamentos[i].codigo);
    }

    return 0;
}
```

Esta combinação é bastante utilizada em sistemas de gestão, inventários, cadastros e aplicações que trabalham com conjuntos de registos.

No próximo módulo, aprofundaremos os arrays e a sua manipulação.

## **5. Introdução a&#x20;**`enum`

O `enum` (enumeration) permite definir um conjunto de constantes inteiras com nomes associados.

É útil quando queremos representar um conjunto limitado de opções ou estados.

Por exemplo, imagine um equipamento que pode estar ligado, desligado ou em manutenção.

```
enum Estado {
    DESLIGADO,
    LIGADO,
    MANUTENCAO
};
```

Por padrão, os valores são atribuídos automaticamente a partir de zero:

| Constante    | Valor |
| ------------ | ----- |
| `DESLIGADO`  | 0     |
| `LIGADO`     | 1     |
| `MANUTENCAO` | 2     |

Podemos utilizar esse tipo de dado numa variável:

```
#include <stdio.h>

enum Estado {
    DESLIGADO,
    LIGADO,
    MANUTENCAO
};

int main(void) {

    enum Estado estado = LIGADO;

    if (estado == LIGADO) {
        printf("Equipamento ligado!\n");
    }

    return 0;
}
```

### **5.1. Definir valores manualmente**

Também podemos definir os valores explicitamente:

```
enum Estado {
    DESLIGADO = 0,
    LIGADO = 1,
    MANUTENCAO = 5
};
```

Quando não especificamos um valor, o elemento seguinte recebe o valor do anterior mais um.

Por exemplo:

```
enum Estado {
    DESLIGADO = 0,
    LIGADO,
    MANUTENCAO = 5,
    ERRO
};
```

Neste caso:

- `DESLIGADO` = 0
- `LIGADO` = 1
- `MANUTENCAO` = 5
- `ERRO` = 6

### **5.2. Utilizar&#x20;**`enum`**&#x20;com&#x20;**`typedef`

Podemos combinar `enum` com `typedef` para simplificar as declarações:

```
typedef enum {
    DESLIGADO,
    LIGADO,
    MANUTENCAO
} Estado;

int main(void) {

    Estado estado = MANUTENCAO;

    return 0;
}
```

Agora podemos declarar variáveis do tipo `Estado` sem escrever `enum`.

**Importante:** em C, os valores de um `enum` são constantes inteiras. Não se trata de uma enumeração com validação rigorosa de valores como acontece em algumas outras linguagens.

## **6. Introdução a&#x20;**`union`

A `union` (união) é outro tipo de estrutura definida pelo programador.

A diferença principal entre `struct` e `union` está na forma como os membros ocupam a memória.

- Em `struct`, cada membro possui o seu próprio espaço de armazenamento.
- Em `union`, todos os membros partilham a mesma região de memória.

### **6.1. Exemplo de&#x20;**`union`

```
#include <stdio.h>

union Dado {
    int inteiro;
    float decimal;
    char caractere;
};

int main(void) {

    union Dado valor;

    valor.inteiro = 100;

    printf("Inteiro: %d\n", valor.inteiro);

    valor.decimal = 10.5;

    printf("Decimal: %.2f\n", valor.decimal);

    return 0;
}
```

Neste exemplo, os membros `inteiro`, `decimal` e `caractere` partilham a mesma região de memória.

Quando atribuímos um valor a um membro, estamos a utilizar essa região para representar esse membro. Por isso, não devemos assumir que os valores anteriores dos outros membros continuam disponíveis.

### **6.2. Diferença entre&#x20;**`struct`**&#x20;e&#x20;**`union`

**Visualização simplificada da memória**

**Struct: membros em espaços separados**

**int**

inteiro

**float**

decimal

**char**

caractere

**Union: membros partilham o mesmo espaço**

**int**

**float**

**char**

Os membros representam interpretações diferentes da mesma região de memória, não espaços independentes.

Uma `union` ocupa espaço suficiente para armazenar o seu maior membro, considerando também os requisitos de alinhamento da implementação.

Exemplo:

```
union Dado {
    int inteiro;
    float decimal;
    char texto[20];
};
```

O tamanho da `union` será suficiente para acomodar o maior membro, podendo incluir padding.

### **6.3. Quando utilizar&#x20;**`union`**?**

É especialmente útil quando precisamos de representar diferentes tipos de informação que não precisam de estar armazenados simultaneamente.

Alguns exemplos:

- Sistemas embebidos.
- Protocolos de comunicação.
- Representação de dados em formatos diferentes.
- Otimização do uso de memória.

**Atenção:** a utilização de `union` exige cuidado, principalmente quando interpretamos a memória através de membros diferentes. A leitura de um membro diferente daquele que foi escrito tem regras específicas na linguagem C e não deve ser utilizada como uma conversão genérica de tipos.

## **7. Organização de código em múltiplos ficheiros (**`.c`**&#x20;e&#x20;**`.h`**)**

Até agora, os nossos programas foram escritos praticamente todos dentro de um único ficheiro.

Em projetos maiores, isso pode dificultar a manutenção, leitura e reutilização do código.

A linguagem C permite dividir um programa em vários ficheiros, separando declarações e implementações.

Os dois tipos de ficheiros mais comuns são:

| Extensão | Finalidade                                                      |
| -------- | --------------------------------------------------------------- |
| `.c`     | Contém implementações de funções e lógica do programa.          |
| `.h`     | Contém declarações, protótipos, tipos e definições partilhadas. |

### **7.1. O que é um ficheiro header (**`.h`**)?**

Um ficheiro header é utilizado para disponibilizar declarações que podem ser utilizadas por outros ficheiros do programa.

Por exemplo, podemos criar um ficheiro chamado `matematica.h`:

```
#ifndef MATEMATICA_H
#define MATEMATICA_H

int somar(int a, int b);
int subtrair(int a, int b);

#endif
```

Neste ficheiro temos:

- Protótipos das funções.
- `#ifndef`, `#define` e `#endif`.

Essas diretivas formam um mecanismo chamado **include guard**, que evita que o mesmo header seja processado repetidamente na mesma unidade de compilação.

### **7.2. Implementação no ficheiro&#x20;**`.c`

Agora criamos `matematica.c`:

```
#include "matematica.h"

int somar(int a, int b) {
    return a + b;
}

int subtrair(int a, int b) {
    return a - b;
}
```

Este ficheiro contém a implementação das funções declaradas no header.

Observe:

```
#include "matematica.h"
```

As aspas são normalmente utilizadas para incluir headers do próprio projeto.

Já os sinais de menor e maior são normalmente utilizados para incluir headers das bibliotecas:

```
#include <stdio.h>
```

### **7.3. Utilização no ficheiro principal**

Criamos agora `main.c`:

```
#include <stdio.h>
#include "matematica.h"

int main(void) {

    int resultado = somar(10, 5);

    printf("Resultado: %d\n", resultado);

    return 0;
}
```

O ficheiro `main.c` consegue utilizar a função `somar()` porque inclui o header que contém o seu protótipo.

### **7.4. Organização dos ficheiros**

O projeto fica organizado da seguinte forma:

**Projeto**

`main.c`

Programa principal

`matematica.c`

Implementações

`matematica.h`

Declarações

### **7.5. Compilação de múltiplos ficheiros**

Quando temos vários ficheiros `.c`, precisamos de os compilar e ligar para gerar o executável.

Com GCC:

```
gcc -std=c17 -Wall -Wextra -Wpedantic main.c matematica.c -o programa
```

O compilador processa os ficheiros `.c` e o linker reúne os resultados num único executável.

Também podemos compilar separadamente:

```
gcc -c main.c -o main.o
gcc -c matematica.c -o matematica.o
gcc main.o matematica.o -o programa
```

Neste segundo exemplo:

- `-c` compila sem criar o executável final.
- `main.o` e `matematica.o` são ficheiros objeto.
- O último comando realiza a ligação (*linking*).

## **8. Encapsulamento e organização de dados em C**

Em linguagens como Java, existem mecanismos próprios de encapsulamento, como `private`, `protected` e `public`.

C não possui esses modificadores de acesso para membros de estruturas.

Entretanto, podemos organizar o código de forma a controlar como os dados são utilizados.

Uma abordagem comum é disponibilizar apenas as funções necessárias através de um header e manter determinados detalhes de implementação dentro do ficheiro `.c`.

### **8.1. Exemplo de encapsulamento através de funções**

Imagine que queremos criar um contador cujo valor só pode ser alterado através de funções específicas.

**contador.h**

```
#ifndef CONTADOR_H
#define CONTADOR_H

void incrementar(void);
void reiniciar(void);
int obterValor(void);

#endif
```

**contador.c**

```
#include "contador.h"

static int valor = 0;

void incrementar(void) {
    valor++;
}

void reiniciar(void) {
    valor = 0;
}

int obterValor(void) {
    return valor;
}
```

**main.c**

```
#include <stdio.h>
#include "contador.h"

int main(void) {

    incrementar();
    incrementar();

    printf("Contador: %d\n", obterValor());

    reiniciar();

    printf("Contador: %d\n", obterValor());

    return 0;
}
```

Resultado:

```
Contador: 2
Contador: 0
```

Observe a declaração:

```
static int valor = 0;
```

Neste contexto, `static` faz com que a variável tenha ligação interna (*internal linkage*): só pode ser acedida diretamente dentro do ficheiro `contador.c`.

O ficheiro `main.c` não consegue aceder diretamente a `valor`, pois essa variável não foi disponibilizada através do header.

Para consultar ou alterar o valor, o programa precisa de utilizar as funções disponibilizadas.

**Importante:** isto não é um encapsulamento idêntico ao de Java, mas é uma forma de ocultar detalhes de implementação e controlar o acesso aos dados.

## **9. Introdução à programação modular**

A programação modular consiste em dividir um programa em partes menores, organizadas por responsabilidades.

Cada módulo deve concentrar funcionalidades relacionadas.

Por exemplo, num sistema de gestão de equipamentos eletrónicos, poderíamos ter:

| Módulo          | Responsabilidade                         |
| --------------- | ---------------------------------------- |
| `main.c`        | Controlar a execução principal.          |
| `equipamento.c` | Gerir os equipamentos.                   |
| `equipamento.h` | Disponibilizar as declarações do módulo. |
| `menu.c`        | Apresentar e gerir menus.                |
| `menu.h`        | Disponibilizar as funções do menu.       |
| `ficheiro.c`    | Gerir leitura e gravação de dados.       |
| `ficheiro.h`    | Disponibilizar as funções de ficheiros.  |

### **9.1. Vantagens da programação modular**

- **Organização:** cada ficheiro possui uma responsabilidade.
- **Manutenção:** é mais fácil encontrar e corrigir problemas.
- **Reutilização:** podemos utilizar um módulo em diferentes projetos.
- **Legibilidade:** o código fica mais fácil de compreender.
- **Trabalho em equipa:** diferentes programadores podem trabalhar em módulos distintos.
- **Escalabilidade:** facilita o crescimento do projeto.

### **9.2. Relação com a programação orientada a objetos**

Embora C não seja uma linguagem orientada a objetos nativa, podemos utilizar algumas ideias semelhantes.

Por exemplo:

- `struct` permite agrupar dados.
- Funções permitem definir operações sobre esses dados.
- Headers permitem disponibilizar interfaces.
- `static` permite ocultar determinados elementos dentro de um ficheiro.

Esta organização pode aproximar-se de conceitos como classes, métodos e encapsulamento, mas não implementa diretamente os mecanismos de orientação a objetos de linguagens como Java ou C++.

# **10. Resumo para consulta rápida**

| Conceito            | Descrição                                                              |
| ------------------- | ---------------------------------------------------------------------- |
| `struct`            | Agrupa diferentes variáveis num único tipo de dado.                    |
| Instância           | Variável criada a partir de uma estrutura.                             |
| `.`                 | Acede diretamente aos membros de uma estrutura.                        |
| `->`                | Acede aos membros através de um ponteiro.                              |
| `typedef`           | Cria um nome alternativo para um tipo existente.                       |
| Array de estruturas | Armazena várias instâncias de uma estrutura.                           |
| `enum`              | Define constantes inteiras com nomes associados.                       |
| `union`             | Permite que diferentes membros partilhem a mesma região de memória.    |
| `.c`                | Ficheiro com implementações em C.                                      |
| `.h`                | Ficheiro com declarações e interfaces.                                 |
| Include guard       | Evita inclusões repetidas de um header na mesma unidade de compilação. |
| `static` (global)   | Restringe a ligação do identificador ao ficheiro atual.                |
| Programação modular | Divide o programa em módulos com responsabilidades específicas.        |

## **11. Conceitos que deves memorizar**

1. `struct` permite agrupar dados de diferentes tipos.
2. Uma estrutura é um tipo de dado; uma instância é uma variável desse tipo.
3. O operador `.` é utilizado para aceder diretamente aos membros.
4. O operador `->` é utilizado para aceder aos membros através de ponteiros.
5. `typedef` cria um nome alternativo para um tipo.
6. `enum` representa conjuntos de constantes inteiras nomeadas.
7. `union` permite que diferentes membros partilhem a mesma região de memória.
8. Arrays podem armazenar várias estruturas do mesmo tipo.
9. Ficheiros `.h` disponibilizam declarações e ficheiros `.c` contêm implementações.
10. A programação modular divide o programa em partes organizadas e reutilizáveis.
11. C não possui modificadores de acesso como `private` e `public`, mas permite ocultar detalhes de implementação através da organização dos módulos e de `static`.

# **12. Exercícios de fixação**

Os exercícios seguintes servem para consolidar os conceitos antes de avançarmos para arrays e matrizes.

**Progresso dos exercícios**

0/10

**1. Criar uma estrutura**

Cria uma estrutura chamada Pessoa com os membros nome, idade e altura. Declara uma instância e inicializa os seus valores.

**2. Aceder aos membros**

Utiliza o operador ponto para apresentar o nome e a idade de uma pessoa. Depois altera a idade.

**3. Utilizar ponteiros com estruturas**

Cria um ponteiro para uma estrutura Pessoa e utiliza o operador -> para consultar e modificar a idade.

**4. Utilizar typedef**

Cria um alias chamado Produto para uma estrutura com nome, código e preço.

**5. Array de estruturas**

Cria três instâncias de Produto dentro de um array e apresenta os dados de cada uma.

**6. Criar um enum**

Define um enum EstadoEquipamento com os estados DESLIGADO, LIGADO e MANUTENCAO. Cria uma variável e testa o seu valor com if.

**7. Criar uma union**

Define uma union chamada Valor com membros inteiro, decimal e caractere. Experimenta atribuir valores a cada membro, um de cada vez.

**8. Separar ficheiros**

Cria um projeto com main.c, operacoes.c e operacoes.h. Implementa funções de soma e subtração e compila os ficheiros com GCC.

**9. Encapsulamento**

Cria um módulo contador com uma variável static e funções para incrementar, reiniciar e consultar o valor.

**10. Mini projeto**

Cria um pequeno sistema de inventário de equipamentos eletrónicos utilizando struct, typedef, enum e funções organizadas em múltiplos ficheiros.

Reiniciar progresso


**Recomendação:** antes de avançar, tenta implementar o mini projeto de inventário. É um bom exercício para juntar `struct`, `typedef`, `enum`, funções e organização modular num único programa.