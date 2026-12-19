# 📚 Resumo 07 - Estruturas de repetição

---

## 🎯 Objetivos da Aula

* Compreender como as estruturas de repetição (*loops*) permitem executar blocos de código múltiplas vezes sem duplicação
* Dominar o funcionamento e a escolha adequada entre `for`, `while` e `do-while`
* Utilizar **contadores** e **acumuladores** (incluindo *casting* para cálculo de médias)
* Controlar a execução interna dos ciclos com `break` e `continue`, evitando armadilhas de loop infinito
* Compreender **loops aninhados** e o cálculo total de execuções
* Aprender a percorrer, somar e buscar valores em **arrays** usando índices e ciclos
* Identificar condições de parada e criar ou interromper **loops infinitos** com segurança

---

## 📜 Fluxo de Execução das Estruturas de Repetição

```mermaid
flowchart LR
    A["for<br>(qtd. conhecida)"] --> D["Avalia condição ANTES<br>(pode rodar 0 vezes)"]
    B["while<br>(condição variável)"] --> D
    C["do-while<br>(execução garantida)"] --> E["Executa bloco PRIMEIRO<br>e avalia condição DEPOIS"]

```

---

## 🧩 Estrutura `for`

### Repetições Controladas (Quantidade Conhecida)

Ideal quando sabemos antecipadamente quantas vezes o bloco deve repetir. Reúne três partes: **inicialização** (valor inicial do contador), **condição** (critério de continuidade) e **atualização** (alteração após cada repetição).

```c
// Crescente: 1 a 5
for (int i = 1; i <= 5; i++) {
    printf("%d\n", i);
}

// Decrescente (10 a 1) e saltos (0 a 20 de 5 em 5)
for (int i = 10; i >= 1; i--) { /* ... */ }
for (int i = 0; i <= 20; i += 5) { /* ... */ }

```

* **Omissão de partes**: qualquer uma das três partes pode ser omitida (ex: `int i = 1; for (; i <= 5;) { printf("%d\n", i); i++; }`), e omitir a condição (`for (;;)`) cria um loop infinito.

---

## 🌱 Estruturas `while` e `do-while`

### Repetições Baseadas em Condição

* **`while`**: avalia a condição **antes** de executar o bloco (pode não rodar nenhuma vez se a condição já iniciar falsa). Ideal quando não sabemos quantas tentativas serão necessárias (ex: validar uma senha).
* **`do-while`**: executa o bloco **pelo menos uma vez** e verifica a condição somente no final (**o `;` após `while (condicao);` é obrigatório**). Muito usado em menus interativos.

```c
// Diferença na prática quando numero = 10 e condição é (numero < 5):
while (numero < 5) { printf("Não executa\n"); }

do {
    printf("Executa pelo menos uma vez!\n");
} while (numero < 5);

```

| Característica | `for` | `while` | `do-while` |
| --- | --- | --- | --- |
| **Verifica condição antes?** | Sim | Sim | Não |
| **Executa pelo menos uma vez?** | Não | Não | Sim |
| **Inicialização e atualização na estrutura?** | Sim | Não | Não |
| **Indicado para** | Repetições conhecidas | Condições variáveis | Menus e validações |

---

## 🔄 Contadores e Acumuladores

### Registrando Quantidades e Somas Progressivas

* **Contador**: registra *quantas vezes* uma operação ocorre (`contador++`, `contador--`, `contador += 2`).
* **Acumulador**: armazena progressivamente o *resultado* de operações, como uma soma (`soma += numero;`).

```c
int numero, soma = 0, contador = 0;

for (int i = 1; i <= 5; i++) {
    scanf("%d", &numero);
    soma += numero; // acumula os valores
    contador++;     // conta as entradas
}

float media = (float)soma / contador; // casting garante precisão decimal

```

---

## 🚀 Controle de Fluxo: `break` e `continue`

### Interrompendo ou Saltando Iterações

| Instrução | Comportamento | Atenção |
| --- | --- | --- |
| **`break`** | Encerra imediatamente o loop (ou `switch`) **mais interno**. | Útil para sair de loops infinitos intencionais. |
| **`continue`** | Pula o restante da repetição atual e avança para a próxima. | No `for`, vai para a atualização; no `while`/`do-while`, vai direto para a condição (atualize o contador *antes* do `continue` para não travar em loop infinito). |

```c
for (int i = 1; i <= 5; i++) {
    if (i == 3) continue; // pula o 3 (exibe 1, 2, 4, 5)
    if (i == 5) break;    // para antes de exibir o 5
    printf("%d\n", i);
}

```

---

## 📊 Loops Aninhados e Percorrendo Arrays

### Ciclos Dentro de Ciclos

Um **loop aninhado** (*nested loop*) coloca um ciclo dentro de outro (usado em matrizes, tabelas, padrões e ordenação). O total de execuções do bloco interno é o **produto** das repetições (ex: externo `4x` e interno `3x` = $4 \times 3 = 12$ execuções).

```c
// Triângulo de asteriscos: i controla linhas, j controla colunas
for (int i = 1; i <= 5; i++) {
    for (int j = 1; j <= i; j++) {
        printf("* ");
    }
    printf("\n");
}

```

### Percorrendo Arrays com `for`

Um array armazena elementos do mesmo tipo em sequência, com **indexação iniciando em `0`** (para `int numeros[5]`, os índices válidos vão de `0` a `4`; acessar `numeros[5]` é inválido).

```c
int numeros[5] = {12, 45, 7, 89, 23};
int soma = 0, maior = numeros[0];

for (int i = 0; i < 5; i++) {
    soma += numeros[i];
    if (numeros[i] > maior) maior = numeros[i];
}

```

---

## 🔄 Condições de Parada e Loops Infinitos

### Acidentais vs. Intencionais

* **Loop infinito acidental**: ocorre quando a condição de parada nunca é alcançada (ex: esquecer `contador++` dentro de um `while (contador <= 5)`).
* **Loop infinito intencional**: criado com `while (1)` ou `for (;;)` para sistemas contínuos (como leitura de sensores ou menus), sendo encerrado por uma condição interna com `break`.

```c
while (1) {
    scanf("%d", &opcao);
    if (opcao == 0) break; // condição de parada explícita
}

```

---

## 🎓 Resumo para Consulta Rápida e Conceitos-Chave

| Conceito | Finalidade | Exemplo |
| --- | --- | --- |
| `for` / `while` / `do-while` | Estruturas de repetição (controlada, condicional, pós-testada) | `for (int i=0; i<5; i++)` |
| Contador / Acumulador | Registra quantidade / soma progressiva | `contador++;` / `soma += n;` |
| `break` / `continue` | Encerra o ciclo / pula a iteração atual | `break;` / `continue;` |
| Loop aninhado / infinito | Ciclo dentro de ciclo / ciclo sem parada automática | `for` no `for` / `while (1)` |

**Pontos essenciais para memorizar:**

* `for` é ideal para quantidade conhecida; `while` testa antes; `do-while` executa ao menos uma vez e exige `;` no final.
* Sempre atualize as variáveis de controle corretamente (especialmente antes de um `continue` no `while`) e respeite os limites de índice dos arrays (`0` até `tamanho - 1`).

---

## 📈 Exercícios de Fixação

1. **[Fácil] Contagem crescente e decrescente**: use `for` para exibir de 1 a 20 e depois de 20 a 1.
2. **[Fácil] Tabuada**: solicite um número e exiba sua tabuada de 1 até 10.
3. **[Fácil] Soma de números**: some todos os números de 1 até 100 usando um ciclo.
4. **[Fácil] Validação de entrada**: peça um número entre 1 e 10 repetidamente enquanto estiver fora do intervalo.
5. **[Médio] Média de notas**: solicite 5 notas, acumule e exiba a média final e a quantidade lida.
6. **[Médio] Identificar números pares**: leia 10 inteiros e conte quantos são pares e quantos são ímpares.
7. **[Médio] Menu interativo**: crie um menu (*Iniciar*, *Informações*, *Sair*) com `do-while` até escolher *Sair*.
8. **[Médio] Padrão de asteriscos**: use loops aninhados para desenhar um triângulo de asteriscos com 5 linhas.
9. **[Médio] Processamento de array**: crie um array com 10 inteiros e calcule soma, média, maior e menor valor.
10. **[Desafio] Sistema de monitoramento**: leia valores de um sensor continuamente até o usuário digitar `-1`, exibindo a quantidade de leituras e a média (sem incluir `-1` no cálculo).

---

### 💡 Dica Final

> **Escolha o loop certo logo na leitura do problema:** se você já sabe *quantas vezes* vai repetir (ou vai percorrer um array do início ao fim), vá direto de **`for`**. Se a repetição depende de um evento externo sem número fixo de tentativas, use **`while`**. E se precisar exibir algo *antes* de testar a resposta (como um menu), use **`do-while`** — e nunca se esqueça do ponto e vírgula no final!