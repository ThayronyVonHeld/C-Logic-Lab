# 📚 Resumo 07 - Estruturas de repetição

---

## 🎯 Objetivos da Aula

* Compreender como as estruturas de repetição (*loops*) evitam a duplicação de código
* Dominar o funcionamento e a escolha adequada entre `for`, `while` e `do-while`
* Utilizar **contadores** e **acumuladores** dentro de ciclos
* Controlar o fluxo interno das repetições com `break` e `continue`
* Compreender **loops aninhados** e como percorrer **arrays** com índices
* Identificar condições de parada e lidar com **loops infinitos** com segurança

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

A estrutura `for` reúne **inicialização**, **condição** e **atualização** em um só lugar, ideal quando você sabe antecipadamente quantas vezes o bloco deve repetir.

```c
// Crescente: 1 a 5
for (int i = 1; i <= 5; i++) {
    printf("%d\n", i);
}

// Variações: decrescente e saltos
for (int i = 10; i >= 1; i--) { printf("%d\n", i); }
for (int i = 0; i <= 20; i += 5) { printf("%d\n", i); }

```

* **Omissão de partes**: qualquer parte pode ficar vazia (ex: `int i = 1; for (; i <= 5;) { printf("%d\n", i); i++; }`), e omitir a condição (`for (;;)`) gera um loop infinito.

---

## 🌱 Estruturas `while` e `do-while`

### Repetições Baseadas em Condição

* **`while`**: verifica a condição **antes** de executar. Se a condição já for falsa no início, o bloco não roda nenhuma vez. Ótimo para validações onde não sabemos quantas tentativas o usuário fará.

```c
int contador = 1;
while (contador <= 3) {
    printf("Volta %d\n", contador);
    contador++;
}

```

* **`do-while`**: executa o bloco **pelo menos uma vez** e só verifica a condição no final. **O ponto e vírgula (`;`) após `while (condicao);` é obrigatório.** Muito usado em menus interativos.

```c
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
| **Inicialização e atualização na estrutura?** | Sim | Não | Não |
| **Indicado para** | Repetições conhecidas | Condições variáveis | Menus e validações |

---

## 🔄 Contadores e Acumuladores

### Registrando Quantidades e Somas

* **Contador**: registra *quantas vezes* uma operação acontece (`contador++`, `contador--`, `contador += 2`).
* **Acumulador**: armazena progressivamente o *resultado* de uma operação, geralmente uma soma (`soma += numero;`).

```c
int numero, soma = 0, contador = 0;

for (int i = 1; i <= 5; i++) {
    scanf("%d", &numero);
    soma += numero; // acumulador
    contador++;     // contador
}

float media = (float)soma / contador; // casting garante casas decimais

```

---

## 🚀 Controle de Fluxo: `break` e `continue`

### Interrompendo ou Saltando Iterações

| Instrução | Comportamento | Atenção |
| --- | --- | --- |
| **`break`** | Encerra imediatamente o ciclo (ou `switch`) **mais interno**. | Também usado para sair de loops infinitos intencionais. |
| **`continue`** | Pula o restante da repetição atual e avança para a próxima. | No `for`, vai para a atualização; no `while`/`do-while`, vai direto para a condição (atualize o contador *antes* do `continue` para não gerar loop infinito). |

```c
for (int i = 1; i <= 5; i++) {
    if (i == 3) continue; // pula o 3 (exibe 1, 2, 4, 5)
    if (i == 5) break;    // encerra antes de exibir o 5
    printf("%d\n", i);
}

```

---

## 📊 Loops Aninhados e Percorrendo Arrays

### Ciclos Dentro de Ciclos

Um **loop aninhado** (*nested loop*) coloca uma estrutura de repetição dentro de outra muito usado em matrizes, tabelas, padrões e algoritmos de ordenação.

```c
// Triângulo de asteriscos: i controla as linhas, j controla as colunas
for (int i = 1; i <= 5; i++) {
    for (int j = 1; j <= i; j++) {
        printf("* ");
    }
    printf("\n");
}

```

* **Total de repetições**: o bloco interno executa o produto das repetições (ex: um loop de `4` com um interno de `3` executa $4 \times 3 = 12$ vezes).

### Percorrendo Arrays com `for`

Em C, a indexação de arrays começa sempre em **`0`**.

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

* **Loop infinito acidental**: acontece quando a condição de parada nunca é alcançada (ex: esquecer `contador++` dentro de um `while (contador <= 5)`).
* **Loop infinito intencional**: criado com `while (1)` ou `for (;;)` para sistemas contínuos (como leitura de sensores ou menus), sendo encerrado por uma condição interna com `break`.

```c
while (1) {
    scanf("%d", &opcao);
    if (opcao == 0) break; // saída explícita do ciclo
}

```

---

## 📊 Resumo para Consulta Rápida

| Conceito | Finalidade | Exemplo |
| --- | --- | --- |
| `for` | Repetição controlada | `for (int i = 0; i < 5; i++)` |
| `while` | Repetição enquanto uma condição for verdadeira | `while (i < 5)` |
| `do-while` | Executa antes de verificar a condição | `do { ... } while (i < 5);` |
| `i++` | Incrementa uma unidade | `i++;` |
| `i--` | Decrementa uma unidade | `i--;` |
| `i += 2` | Incrementa duas unidades | `i += 2;` |
| Contador | Registra quantidade de repetições | `contador++;` |
| Acumulador | Soma ou acumula valores | `soma += numero;` |
| `break` | Termina o ciclo | `break;` |
| `continue` | Salta a repetição atual | `continue;` |
| Loop aninhado | Ciclo dentro de outro ciclo | `for` dentro de `for` |
| Loop infinito | Ciclo sem condição de término alcançável | `while (1)` |


---

### 💡 Dica Final

> Quantidade fixa ou arrays? Use **`for`**. Condição imprevisível? Use **`while`**. Precisa rodar antes de testar (como um menu)? Use **`do-while`** e nunca esqueça o `;` no final!