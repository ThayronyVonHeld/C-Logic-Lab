# **08 — Funções**


As funções permitem dividir um programa em pequenos blocos de código, cada um responsável por executar uma determinada tarefa.

Em vez de escrever todas as instruções dentro da função `main()`, podemos criar funções independentes para organizar melhor o programa, reutilizar código e facilitar a manutenção.

Por exemplo, num programa de gestão de equipamentos, poderíamos criar funções específicas para:

- Registar um equipamento.
- Consultar informações.
- Calcular valores.
- Validar dados.
- Apresentar resultados.

Em C, a função `main()` é o ponto de entrada do programa, mas podemos criar quantas outras funções forem necessárias.

## **1. Declaração e definição de funções**

Uma função é um bloco de código identificado por um nome, que pode receber dados, executar instruções e devolver um resultado.

Uma função normalmente possui quatro elementos:

1. Tipo de retorno.
2. Nome da função.
3. Parâmetros.
4. Corpo da função.

**Sintaxe geral:**

```
tipo_retorno nome_funcao(parametros) {
    // Instruções da função

    return valor;
}
```

Vamos analisar cada elemento:

| Elemento       | Finalidade                                           |
| -------------- | ---------------------------------------------------- |
| `tipo_retorno` | Define o tipo de valor que a função devolve.         |
| `nome_funcao`  | Identifica a função.                                 |
| `parametros`   | Dados que a função pode receber.                     |
| `{ }`          | Delimitam o corpo da função.                         |
| `return`       | Devolve um resultado e termina a execução da função. |

### **1.1. Exemplo de uma função simples**

```
#include <stdio.h>

void apresentarMensagem(void) {
    printf("Bem-vindo ao programa!\n");
}

int main(void) {
    apresentarMensagem();

    return 0;
}
```

Resultado:

```
Bem-vindo ao programa!
```

Neste exemplo:

- `void` indica que a função não devolve um valor.
- `apresentarMensagem` é o nome da função.
- Os parênteses vazios de parâmetros, representados por `(void)`, indicam que não recebe argumentos.
- O código dentro das chavetas representa o corpo da função.
- `main()` chama a função através de `apresentarMensagem()`.

### **1.2. Declaração vs. definição**

É importante compreender a diferença entre declarar e definir uma função.

**Declaração:** informa ao compilador que determinada função existe, indicando o seu nome, os parâmetros e o tipo de retorno.

**Definição:** contém efetivamente o código que será executado pela função.

Exemplo:

```
// Declaração
int somar(int a, int b);

// Definição
int somar(int a, int b) {
    return a + b;
}
```

A declaração também é conhecida como protótipo de função, que veremos a seguir.

## **2. Protótipos de funções**

Um protótipo informa ao compilador como uma função está definida, mesmo que o corpo da função apareça posteriormente no código.

Isso permite chamar funções antes de apresentar as respetivas definições.

**Exemplo:**

```
#include <stdio.h>

// Protótipo
int somar(int a, int b);

int main(void) {
    int resultado;

    resultado = somar(10, 20);

    printf("Resultado: %d\n", resultado);

    return 0;
}

// Definição
int somar(int a, int b) {
    return a + b;
}
```

Resultado:

```
Resultado: 30
```

### **2.1. Por que utilizar protótipos?**

Em C, o compilador precisa de conhecer a função antes de uma chamada que a utilize.

Os protótipos permitem organizar o código sem obrigar a colocar todas as definições antes da função `main()`.

Por exemplo, podemos organizar um programa assim:

```
#include <stdio.h>

// Protótipos
void apresentarMensagem(void);
int multiplicar(int a, int b);
float calcularMedia(float a, float b);

int main(void) {

    apresentarMensagem();

    int resultado = multiplicar(5, 4);
    printf("Multiplicação: %d\n", resultado);

    float media = calcularMedia(15, 18);
    printf("Média: %.2f\n", media);

    return 0;
}

// Definições
void apresentarMensagem(void) {
    printf("Programa iniciado!\n");
}

int multiplicar(int a, int b) {
    return a * b;
}

float calcularMedia(float a, float b) {
    return (a + b) / 2;
}
```

**Atenção:** o protótipo deve corresponder à definição da função. O tipo de retorno e os tipos dos parâmetros precisam de estar corretos.

## **3. Chamada de funções**

A chamada de uma função acontece quando solicitamos a sua execução através do nome seguido de parênteses.

Exemplo:

```
apresentarMensagem();
```

Se a função receber parâmetros, os valores são colocados dentro dos parênteses:

```
int resultado = somar(10, 20);
```

Quando o programa encontra uma chamada:

1. A execução passa para a função chamada.
2. Os argumentos são utilizados para inicializar os parâmetros.
3. As instruções da função são executadas.
4. Quando a função termina, a execução regressa ao ponto onde foi chamada.

### **3.1. Exemplo com várias chamadas**

```
#include <stdio.h>

void apresentarSeparador(void) {
    printf("--------------------\n");
}

int main(void) {

    apresentarSeparador();
    printf("Sistema de gestão\n");
    apresentarSeparador();

    printf("Programa terminado.\n");

    return 0;
}
```

Resultado:

```
--------------------
Sistema de gestão
--------------------
Programa terminado.
```

A mesma função foi chamada duas vezes, evitando repetir as instruções que apresentam o separador.

## **4. Parâmetros e argumentos**

Parâmetros e argumentos estão relacionados, mas representam conceitos diferentes.

- **Parâmetros:** variáveis declaradas na definição da função, utilizadas para receber dados.
- **Argumentos:** valores efetivamente enviados durante a chamada da função.

### **4.1. Exemplo**

```
#include <stdio.h>

int somar(int numero1, int numero2) {
    return numero1 + numero2;
}

int main(void) {
    int resultado = somar(10, 20);

    printf("Resultado: %d\n", resultado);

    return 0;
}
```

Neste exemplo:

```
int somar(int numero1, int numero2)
```

`numero1` e `numero2` são os parâmetros.

Já nesta chamada:

```
somar(10, 20);
```

`10` e `20` são os argumentos.

### **4.2. Funções com diferentes quantidades de parâmetros**

Uma função pode receber nenhum, um ou vários parâmetros.

**Sem parâmetros:**

```
void iniciarSistema(void) {
    printf("Sistema iniciado.\n");
}
```

**Com um parâmetro:**

```
void apresentarIdade(int idade) {
    printf("Idade: %d\n", idade);
}
```

**Com vários parâmetros:**

```
float calcularArea(float largura, float altura) {
    return largura * altura;
}
```

A quantidade e os tipos dos argumentos devem corresponder aos parâmetros esperados pela função.

## **5. Valores de retorno e tipo&#x20;**`void`

Uma função pode devolver um resultado ao local onde foi chamada.

O tipo de retorno é definido antes do nome da função.

### **5.1. Funções com retorno**

Exemplo:

```
#include <stdio.h>

int dobrar(int numero) {
    return numero * 2;
}

int main(void) {
    int resultado = dobrar(5);

    printf("Resultado: %d\n", resultado);

    return 0;
}
```

Resultado:

```
Resultado: 10
```

A função `dobrar()` recebe um número inteiro e devolve outro inteiro.

A instrução:

```
return numero * 2;
```

Encerra a execução da função e devolve o resultado.

Podemos utilizar o retorno diretamente numa expressão:

```
printf("%d\n", dobrar(10));
```

### **5.2. Funções com&#x20;**`void`

O tipo `void` indica que a função não devolve um valor.

Exemplo:

```
void apresentarMensagem(void) {
    printf("Operação concluída!\n");
}
```

Não precisamos de escrever `return` obrigatoriamente no final de uma função `void`. A execução termina naturalmente quando chega ao fim do bloco.

Também podemos utilizar `return;` para terminar antecipadamente uma função `void`.

```
void verificarIdade(int idade) {
    if (idade < 0) {
        printf("Idade inválida.\n");
        return;
    }

    printf("Idade válida.\n");
}
```

### **5.3. Diferença entre os tipos de retorno**

| Tipo     | Finalidade                           | Exemplo                  |
| -------- | ------------------------------------ | ------------------------ |
| `int`    | Devolve um inteiro                   | `int somar()`            |
| `float`  | Devolve um número decimal            | `float calcularMedia()`  |
| `double` | Devolve um decimal de maior precisão | `double calcularValor()` |
| `char`   | Devolve um caractere                 | `char obterInicial()`    |
| `void`   | Não devolve um valor                 | `void iniciarSistema()`  |

**Importante:** uma função cujo tipo de retorno não é `void` deve devolver um valor compatível com o tipo declarado, nos caminhos de execução em que termina normalmente.

## **6. Passagem de argumentos por valor**

Em C, os argumentos são passados por valor.

Isso significa que a função recebe uma cópia do valor enviado, e não a variável original.

Consequentemente, modificar o parâmetro dentro da função não altera diretamente a variável utilizada na chamada.

### **6.1. Exemplo prático**

```
#include <stdio.h>

void alterarNumero(int numero) {
    numero = 100;
    printf("Dentro da função: %d\n", numero);
}

int main(void) {
    int valor = 10;

    alterarNumero(valor);

    printf("Fora da função: %d\n", valor);

    return 0;
}
```

Resultado:

```
Dentro da função: 100
Fora da função: 10
```

**Por que acontece isso?**

1. A variável `valor` possui o número `10`.
2. Chamamos `alterarNumero(valor)`.
3. A função recebe uma cópia do valor `10` no parâmetro `numero`.
4. A função altera a sua própria cópia para `100`.
5. A variável original `valor` continua com `10`.

### **6.2. Passagem por valor vs. alteração da variável original**

É importante esclarecer um conceito: C não possui passagem de argumentos por referência nativa, como acontece em algumas outras linguagens.

Entretanto, podemos utilizar ponteiros para permitir que uma função altere uma variável original.

Exemplo introdutório:

```
#include <stdio.h>

void alterarNumero(int *numero) {
    *numero = 100;
}

int main(void) {
    int valor = 10;

    alterarNumero(&valor);

    printf("Valor: %d\n", valor);

    return 0;
}
```

Resultado:

```
Valor: 100
```

Aqui:

- `&valor` fornece o endereço da variável.
- `int *numero` recebe esse endereço através de uma cópia do ponteiro.
- `*numero = 100` altera o conteúdo da posição de memória apontada.

**Importante:** mesmo quando utilizamos ponteiros, C continua a passar argumentos por valor. Neste caso, o que é copiado é o endereço de memória.

Vamos aprofundar este mecanismo no módulo de ponteiros.

## **7. Escopo de variáveis: local e global**

O escopo define a região do código onde uma variável pode ser utilizada.

Em C, podemos trabalhar com variáveis locais e globais.

### **7.1. Variáveis locais**

Uma variável local é declarada dentro de uma função ou de um bloco de código.

Só pode ser utilizada dentro da região em que foi declarada, respeitando as regras de escopo.

Exemplo:

```
#include <stdio.h>

void apresentarMensagem(void) {
    int numero = 10;

    printf("Número: %d\n", numero);
}

int main(void) {
    apresentarMensagem();

    return 0;
}
```

A variável `numero` pertence à função `apresentarMensagem()`.

Não podemos utilizá-la diretamente dentro de `main()`:

```
int main(void) {
    apresentarMensagem();

    printf("%d\n", numero); // Erro: variável fora do escopo

    return 0;
}
```

### **7.2. Variáveis globais**

Uma variável global é declarada fora de qualquer função, normalmente no início do ficheiro.

Pode ser acedida pelas funções do mesmo ficheiro após a sua declaração, respeitando as regras de visibilidade.

Exemplo:

```
#include <stdio.h>

int contador = 0; // Variável global

void incrementar(void) {
    contador++;
}

int main(void) {
    incrementar();
    incrementar();
    incrementar();

    printf("Contador: %d\n", contador);

    return 0;
}
```

Resultado:

```
Contador: 3
```

Como `contador` é global, tanto `incrementar()` como `main()` conseguem aceder à mesma variável.

### **7.3. Diferenças entre variáveis locais e globais**

| Característica           | Local                                                        | Global                                          |
| ------------------------ | ------------------------------------------------------------ | ----------------------------------------------- |
| Declaração               | Dentro de uma função ou bloco                                | Fora das funções                                |
| Acesso                   | Dentro do seu escopo                                         | Conforme a visibilidade, em várias funções      |
| Tempo de vida            | Depende da duração do bloco ou função, conforme a declaração | Durante toda a execução do programa             |
| Valor inicial automático | Indeterminado para variáveis automáticas não inicializadas   | Inicializada a zero se não houver inicializador |
| Utilização               | Dados específicos de uma operação                            | Dados partilhados                               |

**Boa prática:** evita utilizar variáveis globais desnecessariamente. Sempre que possível, utiliza parâmetros e valores de retorno para comunicar informações entre funções.

Isso torna o código mais previsível, organizado e fácil de testar.

## **8. Recursividade (introdução)**

A recursividade acontece quando uma função chama a si própria para resolver um problema.

É uma técnica utilizada em diferentes algoritmos, especialmente quando um problema pode ser dividido em versões menores do mesmo problema.

Uma função recursiva precisa de dois elementos fundamentais:

1. **Caso base:** condição que determina quando a recursividade deve terminar.
2. **Chamada recursiva:** chamada da própria função com um problema progressivamente mais simples.

### **8.1. Exemplo: contagem regressiva**

```
#include <stdio.h>

void contagem(int numero) {
    if (numero == 0) {
        printf("Fim!\n");
        return;
    }

    printf("%d\n", numero);

    contagem(numero - 1);
}

int main(void) {
    contagem(5);

    return 0;
}
```

Resultado:

```
5
4
3
2
1
Fim!
```

**Como funciona?**

1. `contagem(5)` apresenta 5.
2. Chama `contagem(4)`.
3. A nova chamada apresenta 4 e chama `contagem(3)`.
4. O processo continua até chegar a `contagem(0)`.
5. O caso base é atingido e a função termina.

### **8.2. Exemplo: cálculo de fatorial**

O fatorial de um número inteiro não negativo é o produto de todos os inteiros positivos até esse número.

Por exemplo:

\\[ 5! = 5 \times 4 \times 3 \times 2 \times 1 = 120 \\]

Também sabemos que:

\\[ 0! = 1 \\]

Implementação recursiva:

```
#include <stdio.h>

int fatorial(int numero) {
    if (numero == 0 || numero == 1) {
        return 1;
    }

    return numero * fatorial(numero - 1);
}

int main(void) {
    int resultado = fatorial(5);

    printf("Fatorial: %d\n", resultado);

    return 0;
}
```

Resultado:

```
Fatorial: 120
```

Neste exemplo, cada chamada aguarda o resultado da chamada seguinte até atingir o caso base.

### **8.3. Cuidados com a recursividade**

A recursividade deve possuir uma condição de paragem.

Se uma função continuar a chamar a si própria sem alcançar o caso base, poderá ocorrer um número excessivo de chamadas, provocando esgotamento da stack (*stack overflow*).

Além disso, a recursividade nem sempre é a solução mais eficiente. Em alguns casos, um ciclo `for` ou `while` pode consumir menos memória.

## **9. Organização do código em funções**

Uma das maiores vantagens das funções é permitir organizar programas maiores em partes menores e independentes.

Em vez de colocar todas as instruções dentro de `main()`, podemos distribuir as responsabilidades.

### **9.1. Exemplo sem organização**

Imagine um programa que calcula a média de duas notas:

```
#include <stdio.h>

int main(void) {
    float nota1, nota2, media;

    printf("Primeira nota: ");
    scanf("%f", &nota1);

    printf("Segunda nota: ");
    scanf("%f", &nota2);

    media = (nota1 + nota2) / 2;

    printf("Média: %.2f\n", media);

    if (media >= 10) {
        printf("Aprovado!\n");
    } else {
        printf("Reprovado!\n");
    }

    return 0;
}
```

Este programa funciona, mas todas as responsabilidades estão concentradas em `main()`.

### **9.2. Exemplo organizado com funções**

Podemos separar a leitura, o cálculo e a classificação:

```
#include <stdio.h>

// Protótipos
float calcularMedia(float nota1, float nota2);
void apresentarResultado(float media);

int main(void) {
    float nota1, nota2, media;

    printf("Primeira nota: ");
    scanf("%f", &nota1);

    printf("Segunda nota: ");
    scanf("%f", &nota2);

    media = calcularMedia(nota1, nota2);

    apresentarResultado(media);

    return 0;
}

// Definições
float calcularMedia(float nota1, float nota2) {
    return (nota1 + nota2) / 2;
}

void apresentarResultado(float media) {
    printf("Média: %.2f\n", media);

    if (media >= 10) {
        printf("Aprovado!\n");
    } else {
        printf("Reprovado!\n");
    }
}
```

Agora, cada função possui uma responsabilidade específica:

| Função                  | Responsabilidade                     |
| ----------------------- | ------------------------------------ |
| `main()`                | Controlar a execução do programa     |
| `calcularMedia()`       | Calcular a média das notas           |
| `apresentarResultado()` | Apresentar e classificar o resultado |

### **9.3. Vantagens da organização em funções**

- **Reutilização:** podemos chamar a mesma função várias vezes.
- **Organização:** cada função possui uma responsabilidade.
- **Manutenção:** alterações podem ser feitas numa função sem modificar todo o programa.
- **Legibilidade:** o código fica mais fácil de compreender.
- **Testes:** podemos verificar cada função individualmente.

### **9.4. Separação em ficheiros&#x20;**`.c`**&#x20;e&#x20;**`.h`

Em projetos maiores, podemos separar as declarações e definições das funções em diferentes ficheiros.

Por exemplo:

**projeto/**

`main.c`

Programa principal

`operacoes.c`

Implementações

`operacoes.h`

Protótipos

**Ficheiro&#x20;**`operacoes.h`**:**

```
#ifndef OPERACOES_H
#define OPERACOES_H

int somar(int a, int b);
int multiplicar(int a, int b);

#endif
```

**Ficheiro&#x20;**`operacoes.c`**:**

```
#include "operacoes.h"

int somar(int a, int b) {
    return a + b;
}

int multiplicar(int a, int b) {
    return a * b;
}
```

**Ficheiro&#x20;**`main.c`**:**

```
#include <stdio.h>
#include "operacoes.h"

int main(void) {
    printf("Soma: %d\n", somar(10, 20));
    printf("Multiplicação: %d\n", multiplicar(5, 4));

    return 0;
}
```

Para compilar os três ficheiros com GCC:

```
gcc -std=c17 -Wall -Wextra -Wpedantic main.c operacoes.c -o programa
```

Os ficheiros `.h` disponibilizam as declarações das funções, enquanto os ficheiros `.c` contêm as respetivas implementações.

Os comandos `#ifndef`, `#define` e `#endif` formam uma proteção chamada *include guard*, que evita que o conteúdo do cabeçalho seja incluído repetidamente na mesma unidade de compilação.

Vamos aprofundar esta organização no módulo dedicado ao pré-processador e à compilação.

## **10. Resumo para consulta rápida**

| Conceito           | Finalidade                               | Exemplo                         |
| ------------------ | ---------------------------------------- | ------------------------------- |
| Declaração         | Informa que a função existe              | `int somar(int a, int b);`      |
| Definição          | Contém o código da função                | `int somar(...) { ... }`        |
| Protótipo          | Declaração da função antes da utilização | `void iniciar(void);`           |
| Chamada            | Executa uma função                       | `iniciar();`                    |
| Parâmetros         | Variáveis que recebem dados              | `int numero`                    |
| Argumentos         | Valores enviados à função                | `dobrar(5)`                     |
| `return`           | Devolve um valor e termina a função      | `return resultado;`             |
| `void`             | Indica ausência de retorno ou parâmetros | `void iniciar(void)`            |
| Passagem por valor | A função recebe uma cópia do argumento   | `somar(10, 20)`                 |
| Variável local     | Existe dentro do seu escopo              | Declarada dentro de uma função  |
| Variável global    | Declarada fora das funções               | Declarada no início do ficheiro |
| Recursividade      | Função chama a si própria                | `fatorial(n - 1)`               |

## **11. Conceitos que deves memorizar**

1. Funções permitem dividir programas em blocos reutilizáveis.
2. A declaração informa o compilador sobre a existência de uma função.
3. A definição contém as instruções executadas pela função.
4. O protótipo é uma declaração que permite utilizar uma função antes da sua definição.
5. Parâmetros são variáveis da função; argumentos são os valores enviados na chamada.
6. `return` devolve um resultado e termina a execução da função.
7. `void` indica que uma função não devolve um valor.
8. Em C, os argumentos são sempre passados por valor.
9. Ponteiros permitem modificar variáveis originais através dos seus endereços.
10. Variáveis locais pertencem ao seu escopo; variáveis globais podem ser partilhadas entre funções visíveis no ficheiro.
11. Recursividade acontece quando uma função chama a si própria.
12. Toda a função recursiva precisa de um caso base para evitar chamadas intermináveis.
13. Separar responsabilidades em funções melhora a organização, reutilização e manutenção do código.

## **12. Exercícios de fixação**

Os exercícios começam com funções simples e avançam gradualmente para passagem de argumentos, retornos, escopo e recursividade.

**Progresso dos exercícios**

0/9

**1. Função de boas-vindas**

Cria uma função chamada apresentarMensagem() que apresente uma mensagem de boas-vindas. Chama-a três vezes a partir de main().

Fácil

**2. Calculadora de soma**

Cria uma função somar() que receba dois números inteiros e devolva a soma. Apresenta o resultado em main().

Fácil

**3. Verificador de par ou ímpar**

Cria uma função que receba um inteiro e devolva 1 se for par e 0 se for ímpar. Utiliza o resultado em main() para apresentar a mensagem.

Fácil

**4. Conversor de temperatura**

Cria uma função que receba uma temperatura em Celsius e devolva o equivalente em Fahrenheit.

Fácil

**5. Calculadora com funções**

Cria funções separadas para soma, subtração, multiplicação e divisão. Recebe dois números e uma opção de operação. Trata a divisão por zero.

Médio

**6. Alteração por valor**

Cria uma função que receba um inteiro, altere a cópia do parâmetro e apresente o resultado. Depois, apresenta o valor da variável original em main() e explica a diferença.

Médio

**7. Maior entre três números**

Cria uma função que receba três números inteiros e devolva o maior deles.

Médio

**8. Fatorial recursivo**

Cria uma função recursiva que calcule o fatorial de um número inteiro não negativo. Utiliza um caso base e apresenta o resultado em main().

Desafio

**9. Organização em funções**

Cria um programa de registo de notas com funções separadas para ler as notas, calcular a média e apresentar a classificação. Mantém main() responsável por coordenar a execução.

Desafio



dica: aprender funções e estruturas de repetição é fundamental para começar a trabalhar com conjuntos de dados como arrays e matrizes, e futuramente esses conceitos serão importantes para ponteiros e gestão de memoria.