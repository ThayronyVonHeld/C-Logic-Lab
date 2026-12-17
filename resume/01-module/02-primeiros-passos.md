# 📚 Resumo 02 - Ambiente de desenvolvimento e primeiro programa

---

## 🎯 Objetivos da Aula

* Compreender o que é um ambiente de desenvolvimento e as ferramentas essenciais para programar em C
* Conhecer e comparar os principais compiladores (GCC, Clang e MSVC)
* Distinguir entre editores de código e IDEs
* Entender como instalar, configurar e validar o compilador no sistema operativo
* Analisar a estrutura básica do primeiro programa em C (`Hello, World!`)
* Compreender o ciclo de construção de um programa: código-fonte, compilação, ligação e execução
* Aprender a utilizar comandos básicos do terminal para compilar e executar programas

---

## 📜 Fluxo de Construção de um Programa em C

```mermaid
flowchart LR
    A["1. Código-fonte<br>(main.c)"] -->|"Pré-processamento<br>e Compilação"| B["2. Assembly<br>(main.s)"]
    B -->|"Assembly"| C["3. Código-objeto<br>(main.o)"]
    C -->|"Linker<br>(Ligação)"| D["4. Executável<br>(programa.exe)"]
    D --> E["5. Execução<br>(SO / CPU)"]

```

---

## 🧩 O Que é um Ambiente de Desenvolvimento?

### Ferramentas Essenciais

* Um ambiente de desenvolvimento é o conjunto de ferramentas usadas para **escrever, compilar, testar e executar** programas.
* Para desenvolver em C, precisamos principalmente de:
* **Editor de código ou IDE**: ferramenta para escrever e organizar o código.
* **Compilador**: transforma o código-fonte em código de máquina.
* **Terminal**: permite executar comandos, compilar programas e interagir com o sistema operativo.
* **Depurador (Debugger)**: permite acompanhar a execução e identificar erros.



> 💡 **Curiosidade**: Ao contrário de linguagens como o Kotlin ou o Java, o C não depende de uma máquina virtual (como a JVM). O código é normalmente compilado diretamente para **código de máquina nativo** da arquitetura de destino.

---

## 🌱 Compiladores: O Coração do C

### GCC, Clang e MSVC

O compilador traduz o código escrito pelo programador para instruções que o processador consegue executar.

| Compilador | Desenvolvedor | Principais Ambientes | Características Principais |
| --- | --- | --- | --- |
| **GCC** | GNU Project | Linux, Windows e macOS | Código aberto; suporta C, C++ e outras linguagens; muito usado em sistemas operativos, servidores e sistemas embebidos. |
| **Clang** | LLVM Project | Linux, Windows e macOS | Código aberto baseado em LLVM; conhecido pela excelente qualidade das mensagens de erro; suporta C, C++ e Objective-C. |
| **MSVC** | Microsoft | Windows | Integrado ao ecossistema Visual Studio; suporta C e C++; muito utilizado no desenvolvimento para Windows. |

> 🌐 **Nota**: O compilador escolhido influencia as opções de compilação e as mensagens de erro. Por isso, é importante especificar e conhecer o padrão C utilizado (como `C11`, `C17` ou `C23`).

---

## 🔄 Editores de Código vs. IDEs

### Escolhendo a Ferramenta Certa

* **Editor de Código**: foca-se principalmente na escrita e edição do código. Um bom exemplo é o **Visual Studio Code (VS Code)**, que é leve, extensível e adquire funcionalidades de IDE através de extensões.
* **IDE (Ambiente Integrado de Desenvolvimento)**: integra várias ferramentas num só lugar (editor, compilador, depurador e gestão de projetos). Exemplos incluem:
* **Code::Blocks**: gratuita, focada em C/C++ e pode integrar o GCC.
* **Visual Studio**: IDE completa da Microsoft com suporte ao MSVC.
* **CLion**: IDE avançada da JetBrains com integração com CMake, compiladores e depuradores.



---

## 🚀 Instalação e Configuração

### Compiladores por Sistema Operativo

| Sistema Operativo | Opções de Compilador |
| --- | --- |
| **Windows** | GCC (MSYS2), Clang ou MSVC |
| **Linux** | GCC ou Clang |
| **macOS** | Clang (Xcode Command Line Tools) ou GCC |

### Configuração Recomendada para Começar

* **Visual Studio Code** (editor) + **MSYS2 / GCC** (compilador no Windows, através do ambiente UCRT64) + **Extensão C/C++ da Microsoft** (IntelliSense e depuração).
* No Windows, após instalar o MSYS2/GCC, é necessário adicionar o diretório `bin` correspondente ao **`PATH`** do sistema.
* Para validar se a instalação funcionou, basta executar no terminal:

```bash
gcc --version

```

> ⚠️ **Atenção**: A extensão C/C++ do VS Code **não** instala o compilador. São ferramentas independentes.

---

## 📊 Estrutura Básica de um Programa em C

### Primeiro Programa — `Hello, World!`

```c
#include <stdio.h>

int main(void) {
    printf("Hello, World!\n");

    return 0;
}

```

| Elemento | Função |
| --- | --- |
| `#include` | Diretiva que inclui um ficheiro de cabeçalho com declarações necessárias. |
| `<stdio.h>` | Biblioteca padrão de entrada e saída (disponibiliza `printf()` e `scanf()`). |
| `int main(void)` | Função principal e ponto de entrada do programa (`int` indica retorno inteiro; `void` indica ausência de argumentos). |
| `{ }` | Delimitam o bloco de código da função. |
| `printf()` | Apresenta informações no terminal. |
| `\n` | Representa uma quebra de linha. |
| `return 0;` | Indica ao sistema operativo que o programa terminou com sucesso. |
| `;` | Finaliza uma instrução. |

> 🌐 **Boa Prática**: Em C, a forma recomendada e padrão para declarar a função principal sem argumentos é `int main(void)`. Evite usar `void main()`, pois não segue o padrão da linguagem.

---

## 🔄 Código-Fonte, Compilação, Ligação e Execução

### Os Principais Ficheiros do Processo

| Extensão | Descrição |
| --- | --- |
| `.c` | Código-fonte em C. |
| `.h` | Ficheiro de cabeçalho (Header). |
| `.i` | Código após o pré-processamento. |
| `.s` | Código em Assembly. |
| `.o` / `.obj` | Ficheiro de código-objeto. |
| `.exe` | Executável do Windows. |

---

## 🌍 Utilização do Terminal e Compilação

### Comandos Básicos do Terminal

| Comando | Função |
| --- | --- |
| `cd` | Navegar entre diretórios. |
| `mkdir` | Criar diretórios. |
| `dir` / `ls` | Listar ficheiros (`dir` no Windows CMD; `ls` no Linux/macOS). |
| `pwd` | Mostrar o diretório atual. |
| `clear` / `cls` | Limpar o terminal (`clear` no Linux/macOS; `cls` no Windows CMD). |

### Compilar e Executar o Primeiro Programa

Para uma compilação simples de `main.c`:

```bash
gcc main.c -o programa

```

Para definir explicitamente o padrão da linguagem e ativar avisos importantes (recomendado):

```bash
gcc -std=c17 -Wall -Wextra -Wpedantic main.c -o programa

```

* `-std=c17`: utiliza o padrão C17.
* `-Wall` e `-Wextra`: ativam avisos comuns e adicionais.
* `-Wpedantic`: sinaliza utilizações fora da conformidade estrita com o padrão.

Para executar:

* **Windows**: `.\programa.exe`
* **Linux ou macOS**: `./programa`

---

## 📈 Exercício Prático de Fixação

1. Criar um ficheiro chamado `main.c`.
2. Escrever o programa `Hello, World!`.
3. Compilar utilizando o GCC.
4. Executar o programa pelo terminal.
5. Alterar a mensagem apresentada e compilar novamente.
6. Experimentar compilar utilizando `-std=c17 -Wall -Wextra -Wpedantic`.

---

## 🎓 Resumo para Consulta Rápida

* C necessita de um **compilador** (como GCC, Clang ou MSVC) para gerar um executável nativo.
* Uma **IDE não é um compilador**; é apenas o ambiente que integra várias ferramentas.
* `main()` é o ponto de entrada, `printf()` vem de `<stdio.h>` e `return 0` sinaliza término sem erros.
* O processo de construção envolve **pré-processamento, compilação, assembly e linking**.

---



