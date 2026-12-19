# 📚 Resumo 06 - Estruturas condicionais

---

## 🎯 Objetivos da Aula

* Compreender como romper o fluxo puramente sequencial para permitir que programas tomem decisões
* Dominar o funcionamento lógico do C (onde `0` é falso e qualquer valor `!= 0` é verdadeiro)
* Aplicar as estruturas `if`, `else if` e `else`, respeitando a ordem de avaliação e a validação de intervalos
* Utilizar `switch` e `case` com constantes inteiras, dominando o papel de `break` (prevenção de *fall-through*) e `default`
* Empregar o operador ternário (`? :`) para decisões e atribuições simples
* Combinar operadores relacionais e lógicos (`&&`, `||`, `!`), aproveitando a avaliação de curto-circuito (*short-circuit*)
* Consolidar a teoria em programas práticos de validação, paridade e menus interativos

---

## 📜 Fluxo de Decisão Condicional

```mermaid
flowchart TD
    A["Execução Sequencial"] --> B{"Avaliação da Condição<br>(Expressão inteira)"}
    B -->|"Resultado == 0<br>(Falso)"| C["Ignora bloco if /<br>Testa else if ou entra no else"]
    B -->|"Resultado != 0<br>(Verdadeiro)"| D["Executa bloco correspondente<br>e ignora o restante da cadeia"]
    C --> E["Continua fluxo do programa"]
    D --> E

```

---

## 🧩 A Lógica Booleana em C e a Estrutura `if`

### Como o C Avalia Condições (`0` vs. `!= 0`)

Diferente de outras linguagens, o C não exige um tipo booleano estrito para tomar decisões: **toda expressão condicional é avaliada como um número inteiro**:

* **`0`** representa **falso** (*false*).
* **Qualquer valor diferente de `0`** (positivos ou negativos, como `1`, `10` ou `-1`) representa **verdadeiro** (*true*).

```c
if (10 > 5) {
    printf("Verdadeiro (expressão resulta em 1)\n");
}

if (0) {
    printf("Nunca será exibido\n");
}

if (-1) {
    printf("Será exibido, pois -1 é diferente de zero\n");
}

```

### Estrutura Simples (`if`)

Permite executar um bloco de código apenas quando a condição for verdadeira; caso contrário, o bloco é simplesmente ignorado.

```c
#include <stdio.h>

int main(void) {
    int idade = 20;

    if (idade >= 18) {
        printf("Maior de idade.\n");
    }

    return 0;
}

```

---

## 🌱 Cadeias de Decisão: `if`, `else if` e `else`

### Caminhos Alternativos e Ordem de Avaliação

* **`if` + `else`**: define dois caminhos mutuamente exclusivos (um para verdadeiro, outro para falso).
* **`else if`**: encadeia múltiplas verificações em sequência. Assim que o programa encontra a **primeira condição verdadeira**, executa seu bloco e **ignora todas as seguintes**.

```c
#include <stdio.h>

int main(void) {
    int nota;
    printf("Digite a nota: ");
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

| Nota | Resultado | Caminho Avaliado |
| --- | --- | --- |
| `19` | Excelente! | Para logo na 1.ª condição (`19 >= 18`). |
| `16` | Muito bom! | Falha em `>= 18`, entra em `>= 14` e ignora o resto. |
| `12` | Aprovado. | Falha nas duas primeiras, entra em `>= 10`. |
| `8` | Reprovado. | Falha em todas as condições e cai no `else`. |

> ⚠️ **Cuidado com a ordem das condições**: Se você colocar `nota >= 10` antes de `nota >= 18`, uma nota `19` satisfaz logo a primeira condição e nunca alcançará `"Excelente!"`.

### Validação de Intervalos

Para verificar se um valor está dentro de uma faixa específica, combinamos operadores relacionais com `&&`:

```c
if (nota >= 10 && nota <= 20) {
    printf("Nota válida.\n");
} else {
    printf("Nota inválida.\n");
}

```

---

## 🔄 Seleção Múltipla: `switch`, `case`, `break` e `default`

### Comparando Valores Constantes

O `switch` seleciona um bloco com base no valor exato de uma expressão inteira.

* **Regra dos `case`**: aceitam apenas **constantes inteiras** (números inteiros ou valores de `enum`). Não é possível escrever intervalos ou condições como `case nota >= 10:`.
* **`default`**: opcional, mas recomendado como boa prática para tratar entradas inesperadas quando nenhum `case` corresponde.

```c
switch (dia) {
    case 1:
        printf("Domingo\n");
        break;
    case 2:
        printf("Segunda-feira\n");
        break;
    // ... outros dias ...
    default:
        printf("Número inválido.\n");
}

```

### O Efeito *Fall-Through* (Ausência de `break`)

O comando `break` encerra o `switch` imediatamente. Sem ele, ocorre o ***fall-through***: assim que um `case` coincide, o C continua executando todas as instruções dos `case` seguintes até encontrar um `break` ou o fim do bloco.

```c
int numero = 1;
switch (numero) {
    case 1:
        printf("Um\n");   // Executa
    case 2:
        printf("Dois\n"); // Também executa por falta de break!
    case 3:
        printf("Três\n"); // Também executa e só para aqui
        break;
}

```

---

## 🚀 Operador Ternário (`? :`)

### Expressões Condicionais Compactas

Formado por três partes (`condicao ? valor_se_verdadeiro : valor_se_falso;`), é uma alternativa enxuta ao `if/else`, especialmente útil para **atribuir valores a variáveis**:

```c
#include <stdio.h>

int main(void) {
    int idade = 20;

    // Atribuição direta com base na condição
    char *classificacao = (idade >= 18) ? "Maior de idade" : "Menor de idade";
    printf("%s\n", classificacao);

    // Também pode executar expressões diretamente
    idade >= 18 ? printf("Acesso livre\n") : printf("Bloqueado\n");

    return 0;
}

```

> 💡 **Quando evitar**: Use o ternário apenas para decisões simples de uma linha. Para múltiplas instruções ou condições complexas, `if` e `else` mantêm o código muito mais legível.

---

## 📊 Expressões Compostas e Operadores Lógicos

### Relacionais, Lógicos e Tabelas-Verdade

| Operador | Categoria | Significado | Exemplo |
| --- | --- | --- | --- |
| `==` / `!=` | Relacional | Igual a / Diferente de | `idade == 18`, `autorizado != 0` |
| `>` / `<` / `>=` / `<=` | Relacional | Maior, menor, maior/menor ou igual | `saldo >= 50.0f` |
| `&&` | Lógico (AND) | Exige que **todas** as condições sejam verdadeiras | `idade >= 18 && autorizado == 1` |
| `||` | Lógico (OR) | Exige **pelo menos uma** condição verdadeira | `dia == 6 || dia == 7` |
| `!` | Lógico (NOT) | Inverte o resultado lógico (`0` vira `1`; `!= 0` vira `0`) | `!autorizado` |

| `A` | `B` | `A && B` | `A || B` | `A` | `!A` |
| --- | --- | --- | --- | --- | --- |
| `0` | `0` | `0` | `0` | `0` | `1` |
| `0` | `1` | `0` | `1` | `1` | `0` |
| `1` | `0` | `0` | `1` | — | — |
| `1` | `1` | `1` | `1` | — | — |

### Combinando Condições e Curto-Circuito (*Short-Circuit*)

Podemos agrupar expressões complexas com parênteses para deixar a prioridade explícita:

```c
// Acesso permitido se tiver >= 18 anos E saldo >= 50, OU se tiver autorização especial
if ((idade >= 18 && saldo >= 50.0f) || autorizado == 1) {
    printf("Acesso permitido.\n");
}

```

> 🌐 **Curto-circuito (*short-circuit*)**: Em `&&` e `||`, o C interrompe a avaliação assim que o resultado final já está garantido pela primeira expressão. Se `idade >= 18` for falso em `idade >= 18 && autorizado == 1`, a segunda parte nem chega a ser avaliada.

---

## 💻 Aplicações Práticas em C

### 1. Sinal do Número (Positivo, Negativo ou Zero)

```c
if (numero > 0) {
    printf("Número positivo.\n");
} else if (numero < 0) {
    printf("Número negativo.\n");
} else {
    printf("O número é zero.\n");
}

```

### 2. Paridade com Módulo (`%`) e Validação de Faixa

```c
// Par ou ímpar
if (numero % 2 == 0) {
    printf("Número par.\n");
} else {
    printf("Número ímpar.\n");
}

// Validação de faixa (0 a 20)
if (nota < 0 || nota > 20) {
    printf("Nota inválida.\n");
} else if (nota >= 10) {
    printf("Aprovado.\n");
} else {
    printf("Reprovado.\n");
}

```

### 3. Menu de Opções com `switch`

```c
switch (opcao) {
    case 1: printf("Iniciando o programa...\n"); break;
    case 2: printf("Abrindo configurações...\n"); break;
    case 3: printf("Versão 1.0\n"); break;
    case 4: printf("Saindo...\n"); break;
    default: printf("Opção inválida.\n");
}

```

---

## 🎓 Resumo para Consulta Rápida e Conceitos-Chave

| Estrutura / Operador | Finalidade | Exemplo |
| --- | --- | --- |
| `if` / `else if` / `else` | Decisões sequenciais e faixas de valores | `if (nota >= 10) { ... } else { ... }` |
| `switch` / `case` | Seleção direta por constantes inteiras | `switch (opcao) { case 1: ... }` |
| `break` / `default` | Encerra o `switch` / trata casos não previstos | `break;` / `default:` |
| `? :` | Operador condicional ternário | `idade >= 18 ? "Sim" : "Não"` |
| `&&` / `||` / `!` | Combinação e negação lógica (com curto-circuito) | `idade >= 18 && !bloqueado` |

**Pontos essenciais para memorizar:**

* Em C, `0` é falso e qualquer valor diferente de zero é verdadeiro.
* Numa cadeia `if / else if / else`, apenas o **primeiro** bloco verdadeiro é executado.
* O `switch` não avalia intervalos (`>` ou `<`), apenas constantes inteiras, e exige `break` para evitar o *fall-through*.

---

## 📈 Exercícios de Fixação

1. **[Fácil] Verificador de maioridade**: solicite a idade do usuário e informe se é maior ou menor de idade usando `if` e `else`.
2. **[Fácil] Número positivo, negativo ou zero**: receba um inteiro e identifique se é positivo, negativo ou zero usando `if`, `else if` e `else`.
3. **[Fácil] Par ou ímpar**: receba um inteiro e verifique se é par ou ímpar usando o operador `%`.
4. **[Médio] Classificação de notas**: receba uma nota de 0 a 20 e classifique em Excelente (18–20), Muito bom (14–17), Aprovado (10–13) ou Reprovado (0–9), validando valores fora do intervalo.
5. **[Médio] Calculadora com `switch`**: receba dois números e uma opção (1 - soma, 2 - subtração, 3 - multiplicação, 4 - divisão), tratando a divisão por zero.
6. **[Médio] Validação de acesso**: solicite idade e autorização (`0` ou `1`). Permita o acesso apenas se `idade >= 18` e `autorizado == 1`.
7. **[Médio] Maior entre três números**: receba três inteiros e identifique o maior, considerando também a possibilidade de números iguais.
8. **[Fácil] Classificação com operador ternário**: receba a idade e use `? :` para atribuir a uma variável a mensagem indicando se é maior ou menor de idade.

---

### 💎 Curiosidade Final

Para nunca mais esquecer como o C trata condições numéricas e o *fall-through* do `switch`, pense nesta analogia:

> "Em C, o `if` funciona como um detector de energia: `0` significa 'desligado' (falso), e qualquer outra carga (`1`, `42`, `-5`) significa 'ligado' (verdadeiro). Já o `switch` é como um trem expresso que salta direto para a estação escolhida (`case`): se você não puxar o freio (`break`), o trem não para naquela estação e continua atravessando todas as plataformas seguintes até o fim da linha!"