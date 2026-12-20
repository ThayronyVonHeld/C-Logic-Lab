# 📚 Resumo 02 - Ambiente de desenvolvimento e primeiro programa

## 📈 Exercício Prático de Fixação

1. Criar um ficheiro chamado `main.c`.
2. Escrever o programa `Hello, World!`.
3. Compilar utilizando o GCC.
4. Executar o programa pelo terminal.
5. Alterar a mensagem apresentada e compilar novamente.
6. Experimentar compilar utilizando `-std=c17 -Wall -Wextra -Wpedantic`.

---

# 📚 Resumo 03 - Variáveis, tipos de dados e comentários

## 🎓 Exercícios de Fixação

1. Criar variáveis dos quatro tipos básicos (`int`, `float`, `double`, `char`) e apresentá-las com `printf()`.
2. Declarar uma constante com `const` e outra com `#define`.
3. Utilizar `sizeof()` para comparar os tamanhos dos tipos básicos na tua máquina.
4. Criar um programa que receba nome, idade, altura e inicial do utilizador com `scanf()`.
5. Criar um array de caracteres e observar a importância do terminador `\0`.
6. Experimentar os modificadores `short`, `long`, `signed` e `unsigned`.

---

# 📚 Resumo 04 - Operadores e conversão de tipos

## 📈 Exercícios de Fixação

1. Criar uma calculadora simples utilizando os operadores aritméticos (`+`, `-`, `*`, `/`, `%`).
2. Criar um programa que verifique se uma pessoa está dentro de uma faixa etária com operadores relacionais e lógicos.
3. Experimentar pré e pós-incremento (`++x` vs `x++`) e comparar os resultados.
4. Converter números decimais para inteiros utilizando *casting* explícito `(int)`.
5. Realizar operações *bitwise* (`&`, `|`, `^`, `~`, `<<`, `>>`) com dois inteiros e verificar o resultado.
6. Criar uma variável inteira e um ponteiro que aponte para ela, exibindo o valor, o endereço (`%p`) e o valor acedido pelo ponteiro (`*ptr`).

---

# 📚 Resumo 05 - Entrada e saída de dados (Input/Output)

## 📈 Exercícios de Fixação

1. **[Fácil]** Cria um programa que solicite o nome e a idade do utilizador e apresente uma mensagem personalizada (`printf()`, `fgets()`, `scanf()`).
2. **[Fácil]** Cria uma calculadora que receba dois números `float` e apresente soma, subtração, multiplicação e divisão com duas casas decimais.
3. **[Médio]** Cria um programa que receba três notas com `scanf()` e calcule/apresente a média com `printf()`.
4. **[Médio]** Cria um pequeno cadastro com nome completo, idade e altura (`fgets()` para o nome e `scanf()` para os números), tratando a quebra de linha entre leituras.
5. **[Fácil]** Cria um programa que solicite um número inteiro e apresente o seu dobro, triplo e quadrado.

---

# 📚 Resumo 06 - Estruturas condicionais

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

# 📚 Resumo 07 - Estruturas de repetição

## 📈 Exercícios de Fixação

1. **[Fácil] Contagem crescente e decrescente**: use `for` para exibir os números de 1 a 20 e depois de 20 a 1.
2. **[Fácil] Tabuada**: solicite um número ao usuário e exiba a tabuada de 1 até 10.
3. **[Fácil] Soma de números**: use um loop para somar todos os números de 1 até 100 e exiba o resultado.
4. **[Fácil] Validação de entrada**: peça um número entre 1 e 10; enquanto estiver fora do intervalo, solicite novamente.
5. **[Médio] Média de notas**: solicite 5 notas, acumule os valores e exiba a média final e a quantidade de notas.
6. **[Médio] Identificar números pares**: solicite 10 inteiros e conte quantos são pares e quantos são ímpares.
7. **[Médio] Menu interativo**: crie um menu (*Iniciar*, *Informações* e *Sair*) com `do-while` até o usuário escolher *Sair*.
8. **[Médio] Padrão de asteriscos**: use loops aninhados para desenhar um triângulo de asteriscos com 5 linhas.
9. **[Médio] Processamento de array**: crie um array com 10 inteiros e calcule soma, média, maior e menor valor.
10. **[Desafio] Sistema de monitoramento**: simule a leitura contínua de um sensor até o usuário digitar `-1`. Exiba a quantidade de leituras e a média, sem incluir `-1` nos cálculos.

---

# 📚 Resumo 08 - Funções

## 📈 Exercícios de Fixação

1. **[Fácil] Função de boas-vindas**: crie `apresentarMensagem()` e chame-a três vezes a partir de `main()`.
2. **[Fácil] Calculadora de soma**: crie `somar()` que receba dois inteiros, retorne a soma e exiba em `main()`.
3. **[Fácil] Verificador de par ou ímpar**: crie uma função que receba um inteiro e retorne `1` se par e `0` se ímpar, exibindo a mensagem em `main()`.
4. **[Fácil] Conversor de temperatura**: crie uma função que receba Celsius e retorne o equivalente em Fahrenheit.
5. **[Médio] Calculadora com funções**: crie funções separadas para soma, subtração, multiplicação e divisão, tratando divisão por zero.
6. **[Médio] Alteração por valor**: crie uma função que altere a cópia de um parâmetro inteiro e mostre em `main()` que a variável original não mudou.
7. **[Médio] Maior entre três números**: crie uma função que receba três inteiros e retorne o maior deles.
8. **[Desafio] Fatorial recursivo**: implemente `fatorial()` recursivamente com caso base e exiba o resultado em `main()`.
9. **[Desafio] Organização em funções**: crie um sistema de notas com funções separadas para leitura, cálculo da média e classificação, mantendo `main()` apenas coordenando o fluxo.

---

# 📚 Resumo 09 - Estruturas, organização e fundamentos de dados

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
