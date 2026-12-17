# 🛠️ Guia de Instalação - C + VS Code + GCC no Windows

> Ambiente completo para desenvolver em **linguagem C no Windows 10/11**.

---

## 🎯 O que vais conseguir fazer

| Objetivo | Descrição |
| --- | --- |
| ✍️ **Escrever** | Programas em C |
| ⚙️ **Compilar** | Através do GCC |
| ▶️ **Executar** | Programas pelo terminal integrado |
| 💡 **IntelliSense** | Sugestões e completação automática |
| ⚠️ **Erros e avisos** | Identificação automática |
| 🐞 **Depurar** | Breakpoints e execução passo a passo |
| 📏 **C17** | Compilação com o padrão C17 |

---

## 🧰 Ferramentas Necessárias

| Ferramenta | Função | Link |
| --- | --- | --- |
| **Visual Studio Code** | Editor de código-fonte | [![VS Code](https://img.icons8.com/?size=100&id=i19Ns28h30P4&format=png&color=000000)](https://code.visualstudio.com/) |
| **MSYS2 — UCRT64** | Ambiente de desenvolvimento e gestão de pacotes | [![MSYS2](https://img.shields.io/badge/MSYS2-000000?style=for-the-badge&logo=windows-terminal&logoColor=white)](https://www.msys2.org/) |
| **GCC** | Compilador da linguagem C | [![GCC](https://img.shields.io/badge/GCC-00599C?style=for-the-badge&logo=gnu&logoColor=white)](https://gcc.gnu.org/) |
| **C/C++ — Microsoft** | IntelliSense, navegação e depuração | [![C/C++](https://img.icons8.com/?size=100&id=y7WGoWNuIWac&format=png&color=000000)](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools) |

---

## 🚀 Etapa 1 — Instalar o Visual Studio Code

[![Download VS Code](https://img.shields.io/badge/⬇️_Download_for_Windows-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)](https://code.visualstudio.com/Download)

1. Acede ao site oficial: [Visual Studio Code](https://code.visualstudio.com/)
2. Clica em **Download for Windows**.
3. Executa o instalador.
4. Aceita os termos de utilização.
5. Recomendo manter a localização de instalação padrão.
6. Na etapa de tarefas adicionais, seleciona:

| ✅ Opção | Descrição |
| --- | --- |
| ☑️ **Open with Code** (ficheiros) | Adiciona ao menu de contexto de ficheiros |
| ☑️ **Open with Code** (pastas) | Adiciona ao menu de contexto de pastas |
| ☑️ **Adicionar ao PATH** | Disponível após reiniciar o terminal |
| ☑️ **Registar como editor** | Para tipos de ficheiro suportados |

7. Termina a instalação e abre o VS Code.

> 💡 **Não precisas de instalar nenhum compilador nesta etapa.**

---

## 🚀 Etapa 2 — Instalar o MSYS2

> 🌐 O MSYS2 será responsável por disponibilizar o ambiente no qual vamos instalar o GCC e o GDB.

[![Download MSYS2](https://img.shields.io/badge/⬇️_Download_MSYS2-000000?style=for-the-badge&logo=windows-terminal&logoColor=white)](https://www.msys2.org/)

1. Acede ao site oficial: [MSYS2](https://www.msys2.org/)
2. Clica em **Download**.
3. Descarrega o instalador `.exe`.
4. Executa o instalador.
5. Mantém a localização padrão:

```text
C:\msys64
```

6. Continua a instalação até ao final.
7. Mantém selecionada a opção para **iniciar o MSYS2 após a instalação**.
8. Clica em **Finish**.

> ⚠️ **Atenção**: Não confundas **MSYS2** com **MSYS2 UCRT64**. São ambientes diferentes dentro da mesma instalação.

---

## 🚀 Etapa 3 — Configurar o ambiente UCRT64 e instalar o GCC

### 3.1 Abrir o terminal correto

No menu Iniciar do Windows, procura:

```text
MSYS2 UCRT64
```

Abre essa aplicação.

Deves ver algo semelhante a:

```text
UCRT64
```

### 3.2 Atualizar o MSYS2

```bash
pacman -Syu
```

> Se pedir para fechar o terminal, fecha-o, abre novamente o **MSYS2 UCRT64** e executa outra vez:
> ```bash
> pacman -Syu
> ```
> Repete até não existirem atualizações pendentes.

### 3.3 Instalar o conjunto completo de ferramentas

```bash
pacman -S --needed base-devel mingw-w64-ucrt-x86_64-toolchain
```

Quando aparecer a seleção dos pacotes:

- Pressiona `Enter` para aceitar a seleção padrão.
- Quando aparecer a confirmação, escreve `Y`.
- Pressiona `Enter` e aguarda a conclusão.

**Ferramentas incluídas:**

| Ferramenta | Função |
| --- | --- |
| **GCC** | Compilador C |
| **G++** | Compilador C++ |
| **GDB** | Depurador |
| **Binutils** | Ferramentas de montagem e ligação |
| **Make** | Automatização de compilações |

> 💡 É importante instalar o conjunto completo porque queremos utilizar também o **GDB** para depuração no VS Code.

### 3.4 Verificar a instalação

Ainda no terminal UCRT64, executa individualmente:

```bash
gcc --version
g++ --version
gdb --version
```

> ✅ Se os três comandos apresentarem informações de versão, as ferramentas foram instaladas corretamente.

---

## 🚀 Etapa 4 — Adicionar o GCC ao PATH do Windows

> 🌐 O PATH permite que o Windows encontre os executáveis do GCC, G++ e GDB a partir de qualquer terminal, sem que tenhas de indicar a localização completa dos ficheiros.

### 4.1 Encontrar a localização do diretório `bin`

Se mantiveste a instalação padrão, o caminho será:

```text
C:\msys64\ucrt64\bin
```

É dentro desta pasta que se encontram os executáveis: `gcc.exe`, `g++.exe`, `gdb.exe`.

### 4.2 Abrir as variáveis de ambiente

1. Abre o menu Iniciar.
2. Pesquisa por `Editar as variáveis de ambiente do sistema`.
3. Abre o resultado.
4. Na janela **Propriedades do Sistema**, seleciona **Variáveis de Ambiente**.

### 4.3 Editar o PATH

Na secção **Variáveis de utilizador**:

1. Procura a variável `Path`.
2. Seleciona-a.
3. Clica em **Editar**.
4. Clica em **Novo**.
5. Adiciona:

```text
C:\msys64\ucrt64\bin
```

6. Confirma todas as janelas com **OK**.

> 💡 Recomendo adicionar à variável `Path` do utilizador — não substituir nem apagar qualquer caminho já existente.

### 4.4 Testar o PATH

Fecha os terminais que estavam abertos e abre um novo PowerShell ou CMD.

```bash
gcc --version
gdb --version
```

Se os comandos forem reconhecidos, o PATH está configurado corretamente.

Também podes verificar a localização efetivamente utilizada:

```bash
where.exe gcc
```

Resultado esperado:

```text
C:\msys64\ucrt64\bin\gcc.exe
```

---

## 🚀 Etapa 5 — Instalar a extensão C/C++ da Microsoft

[![Instalar C/C++](https://img.shields.io/badge/⬇️_Instalar_C%2FC%2B%2B-0078D4?style=for-the-badge&logo=visualstudiocode&logoColor=white)](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)

1. Abre o Visual Studio Code.
2. Pressiona `Ctrl + Shift + X`.
3. Pesquisa por `C/C++`.
4. Procura a extensão publicada pela **Microsoft**.
5. Clica em **Install**.

**Funcionalidades disponibilizadas:**

| Funcionalidade | O que faz |
| --- | --- |
| **Syntax Highlighting** | Coloração e identificação dos elementos do código |
| **IntelliSense** | Sugestões e conclusão automática |
| **Error Checking** | Identificação de problemas no código |
| **Go to Definition** | Navegação até à definição de funções |
| **Debugging** | Depuração através do GDB |
| **Code Navigation** | Navegação entre funções, variáveis e ficheiros |

> ⚠️ **Observação importante**: A extensão **não instala o compilador**. É por isso que instalámos o GCC separadamente através do MSYS2.

---

## 🚀 Etapa 6 — Configurar o IntelliSense para C

### 6.1 Criar uma pasta para os teus estudos

```text
Documentos
└── Estudos-C
    └── Aula-01
```

Abre a pasta `Estudos-C` no VS Code através de: `File → Open Folder`.

### 6.2 Criar um ficheiro C

Cria um novo ficheiro chamado `main.c`.

### 6.3 Configurar o compilador

Pressiona `Ctrl + Shift + P` e pesquisa:

```text
C/C++: Edit Configurations (UI)
```

Preenche os campos:

| Campo | Configuração |
| --- | --- |
| **Configuration name** | `GCC` |
| **Compiler path** | `C:\msys64\ucrt64\bin\gcc.exe` |
| **IntelliSense mode** | `windows-gcc-x64` |
| **C standard** | `c17` |
| **C++ standard** | `c++17` |

> 💡 Como estamos a estudar C, o campo mais importante é o **C standard** → `c17`.

O VS Code guardará a configuração em `.vscode/c_cpp_properties.json`:

```json
{
    "configurations": [
        {
            "name": "GCC",
            "includePath": [
                "${workspaceFolder}/**"
            ],
            "compilerPath": "C:/msys64/ucrt64/bin/gcc.exe",
            "cStandard": "c17",
            "cppStandard": "c++17",
            "intelliSenseMode": "windows-gcc-x64"
        }
    ],
    "version": 4
}
```

> 💡 Não precisas de adicionar manualmente os diretórios das bibliotecas padrão do C. O IntelliSense obtém essas informações através do compilador configurado.

---

## 🚀 Etapa 7 — Configurar a compilação automática

### 7.1 Criar a configuração de tarefas

Dentro da pasta `Estudos-C`, cria:

```text
Estudos-C
├── .vscode
│   └── tasks.json
└── main.c
```

### 7.2 Adicionar a configuração

Coloca o seguinte conteúdo em `tasks.json`:

```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "Compilar C (GCC)",
            "type": "shell",
            "command": "gcc",
            "args": [
                "-g",
                "-std=c17",
                "-Wall",
                "-Wextra",
                "${file}",
                "-o",
                "${fileDirname}\\${fileBasenameNoExtension}.exe"
            ],
            "options": {
                "cwd": "${fileDirname}"
            },
            "problemMatcher": [
                "$gcc"
            ],
            "group": {
                "kind": "build",
                "isDefault": true
            }
        }
    ]
}
```

**Parâmetros configurados:**

| Parâmetro | Função |
| --- | --- |
| `gcc` | Utiliza o compilador GCC |
| `-g` | Inclui informações para depuração |
| `-std=c17` | Utiliza o padrão C17 |
| `-Wall` | Ativa avisos importantes |
| `-Wextra` | Ativa avisos adicionais |
| `-o` | Define o nome do executável |
| `$gcc` | Reconhece mensagens de erro do GCC |

### 7.3 Testar a compilação

Abre o ficheiro `main.c` e coloca:

```c
#include <stdio.h>

int main(void) {

    printf("Ola! Estou a programar em C.\n");

    return 0;
}
```

Guarda o ficheiro e pressiona `Ctrl + Shift + B`.

Se tudo estiver correto, será criado `main.exe` na mesma pasta do `main.c`.

Para executar, abre o terminal integrado (`Ctrl + '`) e escreve:

```bash
.\main.exe
```

Resultado:

```text
Ola! Estou a programar em C.
```

---

## 🚀 Etapa 8 — Configurar a depuração (GDB)

### 8.1 Criar o ficheiro `launch.json`

Estrutura final da pasta:

```text
Estudos-C
├── .vscode
│   ├── c_cpp_properties.json
│   ├── tasks.json
│   └── launch.json
└── main.c
```

### 8.2 Adicionar a configuração do GDB

Coloca o seguinte conteúdo em `launch.json`:

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Depurar C (GCC/GDB)",
            "type": "cppdbg",
            "request": "launch",
            "program": "${fileDirname}\\${fileBasenameNoExtension}.exe",
            "args": [],
            "stopAtEntry": false,
            "cwd": "${fileDirname}",
            "environment": [],
            "externalConsole": false,
            "MIMode": "gdb",
            "miDebuggerPath": "C:\\msys64\\ucrt64\\bin\\gdb.exe",
            "preLaunchTask": "Compilar C (GCC)",
            "setupCommands": [
                {
                    "description": "Ativar pretty printing",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ]
        }
    ]
}
```

**O que esta configuração estabelece:**

| Campo | Função |
| --- | --- |
| **GDB** | O depurador utilizado |
| **miDebuggerPath** | Localização do executável GDB |
| **program** | Programa que será executado |
| **preLaunchTask** | Compila o programa antes de iniciar a depuração |
| **stopAtEntry** | Determina se a execução deve parar logo no início |

### 8.3 Como utilizar a depuração

Substitui o conteúdo de `main.c` por:

```c
#include <stdio.h>

int main(void) {

    int numero1 = 10;
    int numero2 = 20;

    int resultado = numero1 + numero2;

    printf("Resultado: %d\n", resultado);

    return 0;
}
```

Agora:

1. Clica à esquerda do número de uma linha (ex.: `int resultado = numero1 + numero2;`).
2. Deverá aparecer um ponto vermelho — esse é o **Breakpoint**.
3. Pressiona `F5`.
4. Seleciona a configuração `Depurar C (GCC/GDB)`, caso seja solicitada.

O programa será compilado e a execução será interrompida no breakpoint.

**Atalhos de depuração:**

| Atalho | Função |
| --- | --- |
| `F5` | Continuar execução |
| `F10` | Executar próxima linha (Step Over) |
| `F11` | Entrar numa função (Step Into) |
| `Shift + F11` | Sair da função (Step Out) |
| `Shift + F5` | Parar depuração |

**Painéis disponíveis na lateral do VS Code:**

- **Variables** — valores das variáveis
- **Watch** — acompanhar expressões específicas
- **Call Stack** — sequência de chamadas de funções
- **Breakpoints** — gerir os pontos de interrupção

---

## 🚀 Etapa 9 — Verificação final da instalação

### ✅ Checklist de instalação

| # | Item | Estado |
| --- | --- | --- |
| 1 | VS Code instalado e a funcionar | ☐ |
| 2 | MSYS2 instalado na pasta `C:\msys64` | ☐ |
| 3 | Ambiente MSYS2 UCRT64 disponível | ☐ |
| 4 | GCC instalado e reconhecido no terminal | ☐ |
| 5 | G++ instalado e reconhecido no terminal | ☐ |
| 6 | GDB instalado e reconhecido no terminal | ☐ |
| 7 | Diretório `C:\msys64\ucrt64\bin` adicionado ao PATH | ☐ |
| 8 | Extensão C/C++ da Microsoft instalada | ☐ |
| 9 | IntelliSense configurado para GCC e C17 | ☐ |
| 10 | Compilação pelo `Ctrl + Shift + B` a funcionar | ☐ |
| 11 | Depuração pelo `F5` a funcionar | ☐ |

---

## 🚀 Etapa 10 — Como ficará o teu ambiente

```text
Estudos-C
├── .vscode
│   ├── c_cpp_properties.json
│   ├── tasks.json
│   └── launch.json
├── main.c
└── main.exe          (gerado após compilação)
```

---

## 🔗 Links oficiais para consulta

| Recurso | Link |
| --- | --- |
| **Visual Studio Code** | [![VS Code](https://img.shields.io/badge/Visual_Studio_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)](https://code.visualstudio.com/) |
| **MSYS2** | [![MSYS2](https://img.shields.io/badge/MSYS2-000000?style=for-the-badge&logo=windows-terminal&logoColor=white)](https://www.msys2.org/) |
| **Microsoft — GCC e MinGW no Windows** | [![Docs](https://img.shields.io/badge/Docs_Microsoft-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)](https://code.visualstudio.com/docs/cpp/config-mingw) |
| **Configuração do IntelliSense** | [![IntelliSense](https://img.shields.io/badge/IntelliSense_Schema-0078D4?style=for-the-badge&logo=visualstudiocode&logoColor=white)](https://code.visualstudio.com/docs/cpp/c-cpp-properties-schema-reference) |
| **Extensão C/C++ da Microsoft** | [![C/C++](https://img.shields.io/badge/Marketplace_C%2FC%2B%2B-0078D4?style=for-the-badge&logo=visualstudiocode&logoColor=white)](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools) |

---


>💡**Dica:** Utiliza **C17**, compila com `-Wall -Wextra` e habitua-te a utilizar o **terminal** e o **depurador**, em vez de depender exclusivamente de um botão para executar os programas.