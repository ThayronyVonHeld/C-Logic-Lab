# 📚 Resumo 07 - Estruturas de repetição

---

## 🎯 Objetivos da Aula

* Compreender como as estruturas de repetição (*loops*) evitam a duplicação de código
* Dominar o uso de `for`, `while` e `do-while`, sabendo escolher a ideal para cada situação
* Utilizar corretamente **contadores** e **acumuladores** dentro de ciclos
* Controlar o fluxo de repetição com `break` e `continue`
* Entender o funcionamento de **loops aninhados** e como percorrer **arrays** com índices
* Identificar condições de parada e evitar **loops infinitos** acidentais

---

## 📜 Fluxo de Comparação dos Loops

```mermaid
flowchart LR
    A["for<br>(qtd. conhecida)"] --> D["Verifica condição<br>antes de executar"]
    B["while<br>(condição variável)"] --> D
    C["do-while<br>(executa ao menos 1x)"] --> E["Executa o bloco primeiro<br>e verifica depois"]

```

---

## 🧩 Estrutura `for`

### Repetições com Quantidade Conhecida

A estrutura `for` reúne inicialização, condição e atualização em um só lugar — ideal quando você sabe antecipadamente quantas vezes o bloco deve repetir.

```c
#include <stdio.h>

int main(void) {
    // Sintaxe: for (inicializacao; condicao; atualizacao)
    for (int i = 1; i <= 5; i++) {
        printf("%d\n", i);
    }
    return 0;
}

```

* **Variações comuns**:
* **Decrescente**: `for (int i = 10; i >= 1; i--)`
* **De dois em dois**: `for (int i = 0; i <= 10; i += 2)`
* **De cinco em cinco**: `for (int i = 0; i <= 20; i += 5)`


* **Omitindo partes**: é possível deixar partes vazias (ex: `for (; i <= 5; )` ou `for (;;)` para um loop infinito).

---

## 🌱 Estrutura `while` e `do-while`

### Repetições Baseadas em Condição

* **`while`**: verifica a condição **antes** de executar. Se a condição já for falsa no início, o bloco não roda nenhuma vez. Ótimo para validações onde não sabemos quantas tentativas o usuário fará.

```c
// Exemplo while
 int contador = 1; 
 while (contador <= 3) { 
        printf("Volta %d\n", contador);
        contador++;
 }
```

* **`do-while`**: executa o bloco **pelo menos uma vez** e só verifica a condição no final. **O ponto e vírgula (`;`) após o `while (condicao);` é obrigatório.** Muito usado em menus interativos.

```c
// Exemplo de menu com do-while
int opcao;
do {
    printf("1 - Iniciar | 2 - Configurações | 3 - Sair\n");
    scanf("%d", &opcao);
} while (opcao != 3);

```

| Característica | `for` | `while` | `do-while` |
| --- | --- | --- | --- |
| **Verifica condição antes?** | Sim | Sim | Não |
| **Executa pelo menos uma vez?** | Não | Não | Sim |
| **Inicialização na estrutura?** | Sim | Não | Não |
| **Atualização na estrutura?** | Sim | Não | Não |
| **Indicado para** | Repetições conhecidas | Condições variáveis | Menus e validações |

---

## 🔄 Contadores e Acumuladores

### Registrando Quantidades e Somas

* **Contador**: registra *quantas vezes* uma operação acontece (ex: `contador++`).
* **Acumulador**: armazena progressivamente o *resultado* de uma operação, geralmente uma soma (ex: `soma += numero;`).

```c
int numero, soma = 0, contador = 0;

for (int i = 1; i <= 5; i++) {
    scanf("%d", &numero);
    soma += numero; // acumulador
    contador++;     // contador
}

float media = (float)soma / contador; // casting para manter casas decimais

```

---

## 🚀 Controle de Fluxo: `break` e `continue`

### Alterando o Comportamento do Loop

| Instrução | Comportamento | Atenção |
| --- | --- | --- |
| **`break`** | **Encerra** completamente o loop mais interno em execução. | Também usado para sair de loops infinitos intencionais (`while (1)`). |
| **`continue`** | **Pula** o restante da iteração atual e avança para a próxima. | No `while`/`do-while`, atualize a variável de controle *antes* do `continue` para evitar loop infinito. |

---

## 📊 Loops Aninhados e Percorrendo Arrays

### Ciclos Dentro de Ciclos

Um **loop aninhado** (*nested loop*) coloca uma estrutura de repetição dentro de outra — muito usado em matrizes, tabelas, padrões e algoritmos de ordenação.

```c
// Triângulo de asteriscos: i controla as linhas, j controla as colunas
for (int i = 1; i <= 5; i++) {
    for (int j = 1; j <= i; j++) {
        printf("* ");
    }
    printf("\n");
}

```

* **Total de repetições**: o bloco interno executa o produto das repetições (ex: um loop de `4` com um interno de `3` executa `4 × 3 = 12` vezes).

### Percorrendo Arrays com `for`

Em C, a indexação de arrays começa sempre em **0**.

```c
int numeros[5] = {12, 45, 7, 89, 23};
int maior = numeros[0];

for (int i = 1; i < 5; i++) {
    if (numeros[i] > maior) {
        maior = numeros[i];
    }
}
printf("Maior valor: %d\n", maior);

```

> ⚠️ **Cuidado com os limites**: Nunca acesse uma posição fora do tamanho do array (em um array de tamanho `5`, os índices válidos vão de `0` a `4`; `numeros[5]` é inválido).

---

## 🔄 Condições de Parada e Loops Infinitos

### Evitando Travamentos e Usando `while (1)`

* Um **loop infinito** ocorre quando a condição de parada nunca é atingida (geralmente por esquecer de atualizar o contador).
* Quando criado **intencionalmente** (ex: `while (1)` ou `for (;;)` para monitorar sensores ou manter um menu ativo), deve prever uma saída com `break` quando necessário.

---

## 📊  Resumo para consulta rápida

| Conceito | Finalidade | Exemplo |
| --- | --- | --- |
| `for` | Repetição controlada | `for (int i=0; i<5; i++)` |
| `while` | Repetição enquanto uma condição for verdadeira | `while (i < 5)` |
| `do-while` | Executa antes de verificar a condição | `do { ... } while (i < 5);` |
| `i++` | Incrementa uma unidade | `i++;` |
| `i--` | Decrementa uma unidade | `i--;` |
| `i += 2` | Incrementa duas unidades | `i += 2;` |
| Contador | Regista quantidade de repetições | `contador++;` |
| Acumulador | Soma ou acumula valores | `soma += numero;` |
| `break` | Termina o ciclo | `break;` |
| `continue` | Salta a repetição atual | `continue;` |
| Loop aninhado | Ciclo dentro de outro ciclo | `for` dentro de `for` |
| Loop infinito | Ciclo sem condição de término alcançável | `while (1)` |

---