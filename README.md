# 💻 C-Logic-Lab - Lógica de Programação e Fundamentos de C

 ![Linguagem](https://img.shields.io/badge/linguagem-C-blue) ![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-lightgrey)

Este repositório documenta a minha jornada de aprendizado em **programação em C**. Ele reúne:

- **+100 exercícios de lógica de programação;**
- **Resumos em Markdown** de cada tópico, com diagramas, tabelas e exercícios de fixação;
- **Guias** para montar o ambiente de desenvolvimento (VS Code + GCC);
- **Plano de estudos** que vai dos fundamentos até estruturas de dados e sistemas embarcados.

Ele é uma forma de registrar minha evolução e de compartilhar conhecimento com quem também está começando.


---

## 🗂️ Como o repositório está organizado

```text
C-Logic-Lab/
├── src/                      # código
│   ├── fundamentals/         # módulo 1: os 100 exercícios do curso
│   └── intermediario/        # módulo 2: exercícios extras (matrizes, em construção)
├── resume/                   # resumos de estudo em Markdown
│   ├── 01-module/            # resumos 01 a 09 + Exercises.md
│   └── 02-module/            # em produção
├── docs/                     # guias de ambiente e conceitos
│   └── C-Fundamentos da Programação.md   # plano de estudos (syllabus)
├── LICENSE
└── README.md
```

Dentro de `src/fundamentals`, os exercícios ficam em pastas por tema (sequência básica, estruturas condicionais, repetição, procedimentos, funções e vetores). Cada exercício tem a sua pasta, com o código em `A<número>.c`.

---

## 📖 Resumos
Cada resumo segue o mesmo formato: objetivos, diagrama, explicação com exemplos de código, tabela de consulta rápida e dica final.

### Resumos (módulo 1)

<details>
<summary>Lista dos Resumos</summary>

| # | Resumo | Assunto |
|---|---|---|
| 01 | [Introdução](resume/01-module/01-introducao.md) | O que é C, história, padrões e onde é usado |
| 02 | [Primeiros passos](resume/01-module/02-primeiros-passos.md) | Ambiente de desenvolvimento e primeiro programa |
| 03 | [Tipos primitivos](resume/01-module/03-tipos-primitivos.md) | Variáveis, tipos de dados, constantes e comentários |
| 04 | [Operadores](resume/01-module/04-operadores-aritmeticos.md) | Operadores, precedência, conversão de tipos e introdução a ponteiros |
| 05 | [Entrada e saída](resume/01-module/05-Entrada-e-saida-dados.md) | `printf`, `scanf`, `fgets` e buffers |
| 06 | [Estruturas condicionais](resume/01-module/06-estruturas-condicionais.md) | `if`, `else if`, `switch` e operador ternário |
| 07 | [Estruturas de repetição](resume/01-module/07-estruturas-de-repeticao.md) | `for`, `while`, `do-while`, `break` e `continue` |
| 08 | [Funções](resume/01-module/08-Funcoes.md) | Protótipos, parâmetros, escopo, recursividade e módulos `.h`/`.c` |
| 09 | [Estruturas e organização](resume/01-module/09-Organizacao-e-Fundamentos.md) | `struct`, `typedef`, `enum`, `union` e programação modular |
| — | [Exercícios de fixação](resume/01-module/Exercises.md) | Exercícios práticos de cada resumo |

</details>


### Resumos (módulo 2)

<details>
<summary>Lista dos Resumos</summary>

| # | Resumo | Assunto |
|---|---|---|
| 01 | [🚧 Em produção](resume/01-module/01-introducao.md) |  |

</details>

---

## 🛠️ Guias de ambiente e conceitos

- [Instalação no Windows](docs/Instalacao-ambiente-windows.md): VS Code, MSYS2/UCRT64, GCC e GDB
- [Instalação no Linux](docs/Instalacao-ambiente-Linux.md): GCC, GDB e VS Code (Debian/Ubuntu)
- [Linguagens compiladas × interpretadas](docs/Compiladas-x-Interpretadas.md)
- [Plano de estudos (syllabus)](C-Fundamentos%20da%20Programa%C3%A7%C3%A3o.md)

---

## ▶️ Como compilar e rodar

Com o `gcc` instalado (veja os guias acima):

```bash
gcc -std=c17 -Wall -Wextra -Wpedantic arquivo.c -o programa
./programa            # no Windows: programa.exe
```

Programas que usam `math.h` (como `sqrt` e `pow`) precisam do `-lm` no final do comando.

**Atenção:** o exercício 31 (Pedra, Papel e Tesoura) usa `conio.h` e só compila no Windows.


---

## 🚀 Próximos passos

- Refatorar os exercícios de `src/fundamentals` com a abordagem **Atualizada**.
- Concluir os resumos do módulo 2 e os exercícios de `src/intermediario`.
- Seguir o [plano de estudos](docs/C-Fundamentos-da-Programação.md): ponteiros, gestão de memória, estruturas de dados e sistemas embarcados.

---

## 📌 Objetivo

- Documentar minha evolução na programação em C.
- Compartilhar conhecimento com quem está iniciando.
- Manter um repositório **organizado, elegante e rico em conteúdo** para referência futura.

---

## 📄 Licença

Distribuído sob a licença MIT. Veja o arquivo [LICENSE](LICENSE).

---

### ✨ Autor

**Thayrony Kayke Ferreira Von Held**
- Computer Enginner  
- Entusiasta de tecnologia e desenvolvimento de software
- Compartilhando conhecimento e experiências
