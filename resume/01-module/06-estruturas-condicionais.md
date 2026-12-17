# 📚 Resumo 06 - Estruturas condicionais

---

## 🎯 Objetivos da Aula

* Compreender como as estruturas condicionais permitem que um programa tome decisões em vez de seguir apenas um fluxo sequencial
* Dominar o uso de `if`, `else if` e `else`, além da regra de verdadeiro (`!= 0`) e falso (`0`) em C
* Entender o funcionamento do `switch` e `case`, bem como o papel de `break` (evitando *fall-through*) e `default`
* Utilizar o operador ternário (`? :`) de forma limpa para decisões simples
* Combinar operadores relacionais e lógicos (`&&`, `||`, `!`) na validação de condições e intervalos

---

## 📜 Fluxo de Decisão Condicional

```mermaid
flowchart TD
    A["Início / Entrada"] --> B{"condição 1<br>(if)"}
    B -->|"Verdadeira (!= 0)"| C["Executa bloco if"]
    B -->|"Falsa (0)"| D{"condição 2<br>(else if)"}
    D -->|"Verdadeira (!= 0)"| E["Executa bloco else if"]
    D -->|"Falsa (0)"| F["Executa bloco else"]
    C --> G["Continua o programa"]
    E --> G
    F --> G

```

---

## 🧩 Estrutura `if`, `else if` e `else`

### Condições Verdadeiras e Falsas em C

Em C, uma expressão condicional é avaliada como um número inteiro:

* **`0`** representa **falso** (*false*).
* **Qualquer valor diferente de `0`** (como `1`, `10` ou `-1`) representa **verdadeiro** (*true*).

### Avaliando Múltiplas Possibilidades

```c
#include <stdio.h>

int main(void) {
    int nota;

    printf("Digite a nota (0 a 20): ");
    scanf("%d", &nota);

    if (nota >= 18) {
        printf("Excelente!\n");
    } else if (nota >= 14) {
        printf("Muito bom!\n");
    } else if (nota >= 10) {
        printf("Aprovado.\n");
    } else {
        printf("Reprovado.\n");
    }

    return 0;
}

```

> ⚠️ **Atenção à ordem das condições**: As expressões são avaliadas em sequência. Assim que a primeira condição verdadeira é encontrada, seu bloco é executado e todo o restante é ignorado. Se `nota >= 10` viesse antes de `nota >= 18`, uma nota `19` nunca chegaria em `"Excelente!"`.

---

## 🌱 Estrutura `switch` e `case`

### Comparando Valores Constantes

O `switch` é ideal para menus e seleções quando você precisa comparar uma mesma variável com vários valores constantes inteiros (não é usado para intervalos como `case nota >= 10:`).

```c
#include <stdio.h>

int main(void) {
    int opcao;

    printf("1 - Iniciar | 2 - Configurações | 3 - Sair\n");
    printf("Escolha uma opção: ");
    scanf("%d", &opcao);

    switch (opcao) {
        case 1:
            printf("Iniciando o programa...\n");
            break;

        case 2:
            printf("Abrindo configurações...\n");
            break;

        case 3:
            printf("Saindo...\n");
            break;

        default:
            printf("Opção inválida.\n");
    }

    return 0;
}

```

* **`break`**: interrompe o `switch` e impede o **fall-through** (comportamento em que o C continua executando os `case` seguintes até encontrar um `break` ou o fim do bloco).
* **`default`**: opcional, mas recomendado para tratar valores que não correspondem a nenhum `case`.

---

## 🔄 Operador Ternário (`? :`)

### Decisões Simples e Compactas

É chamado de ternário porque utiliza três elementos: condição, valor se verdadeiro e valor se falso.

```c
// Sintaxe: condicao ? valor_se_verdadeiro : valor_se_falso;
int idade = 20;
char *classificacao = (idade >= 18) ? "Maior de idade" : "Menor de idade";
printf("%s\n", classificacao);

```

> 💡 **Boa prática**: Use o ternário apenas para decisões simples e atribuições diretas. Para condições complexas ou blocos com várias instruções, prefira `if` e `else`.

---

## 🚀 Combinando Condições e Operadores Lógicos

### Relacionais, Lógicos e Curto-Circuito

| Operador | Tipo | Significado / Uso | Exemplo |
| --- | --- | --- | --- |
| **`==` / `!=`** | Relacional | Igual a / Diferente de | `idade == 18`, `opcao != 0` |
| **`>` / `<` / `>=` / `<=`** | Relacional | Comparações de ordem | `nota >= 10 && nota <= 20` |
| **`&&`** | Lógico (AND) | Verdadeiro apenas se **todas** as condições forem verdadeiras | `idade >= 18 && autorizado == 1` |
| **`\|\|`** | Lógico (OR) | Verdadeiro se **pelo menos uma** condição for verdadeira | `dia == 6 || dia == 7` |
| **`!`** | Lógico (NOT) | Inverte o valor lógico | `!autorizado` |

> 🌐 **Curto-circuito (*short-circuit*)**: Em `&&` e `||`, o C deixa de avaliar a segunda condição se o resultado já estiver definido pela primeira (ex: se `idade >= 18` for falso no `&&`, `autorizado == 1` nem chega a ser avaliado).

---

## 📊 Resumo para Consulta Rápida

| Estrutura | Finalidade | Exemplo |
| --- | --- | --- |
| **`if`** | Executa um bloco se a condição for verdadeira | `if (idade >= 18)` |
| **`else`** | Executa um bloco se a condição do `if` for falsa | `else { ... }` |
| **`else if`** | Avalia condições alternativas em sequência | `else if (nota >= 10)` |
| **`switch`** | Seleciona blocos com base em um valor constante | `switch (opcao)` |
| **`case`** | Define uma possibilidade dentro do `switch` | `case 1:` |
| **`break`** | Interrompe o `switch` (evita *fall-through*) | `break;` |
| **`default`** | Caso padrão quando nenhum `case` corresponde | `default:` |
| **`? :`** | Operador condicional ternário | `idade >= 18 ? "Sim" : "Não"` |

---
