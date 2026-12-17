# 🐧 Guia de Instalação — C + VS Code + GCC no Linux

> No Linux, a configuração é **consideravelmente mais simples**! Não precisas do MSYS2 nem de configurar manualmente o PATH na maioria das distribuições.

O próprio Linux já possui um ambiente de desenvolvimento bastante adequado para C, e podemos utilizar exatamente o mesmo conjunto de ferramentas: **VS Code + GCC + GDB + extensão C/C++ da Microsoft**.

> 📌 **Referência utilizada**: Linux Mint / Ubuntu (os comandos são praticamente iguais nas duas distribuições).

---

## 🧰 Ferramentas Necessárias

| Ferramenta | Função | Link |
| --- | --- | --- |
| **Visual Studio Code** | Editor de código | [![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)](https://code.visualstudio.com/) |
| **GCC** | Compilador C | [![GCC](https://img.shields.io/badge/GCC-00599C?style=for-the-badge&logo=gnu&logoColor=white)](https://gcc.gnu.org/) |
| **GDB** | Depurador | [![GDB](https://img.shields.io/badge/GDB-A42E2B?style=for-the-badge&logo=gnu&logoColor=white)](https://www.sourceware.org/gdb/) |
| **C/C++ — Microsoft** | IntelliSense e depuração integrada | [![C/C++](https://img.shields.io/badge/C%2FC%2B%2B-0078D4?style=for-the-badge&logo=visualstudiocode&logoColor=white)](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools) |

---

## 🚀 Etapa 1 — Instalar o GCC, GDB e ferramentas essenciais

Abre o terminal do Linux (`Ctrl + Alt + T`).

### 1.1 Atualizar os repositórios e os pacotes

```bash
sudo apt update
sudo apt upgrade
```

### 1.2 Instalar as ferramentas de desenvolvimento

```bash
sudo apt install build-essential gdb
```

O pacote `build-essential` instala os componentes essenciais para desenvolvimento em C/C++:

| Ferramenta | Função |
| --- | --- |
| **GCC** | Compilador C |
| **G++** | Compilador C++ |
| **Make** | Automatização de compilações |
| **Binutils** | Ferramentas de montagem e ligação |
| **libc development headers** | Cabeçalhos necessários para desenvolvimento |

> 💡 O **GDB** é instalado separadamente (incluído no comando acima).

---

## 🚀 Etapa 2 — Verificar a instalação

No terminal, executa individualmente:

```bash
gcc --version
g++ --version
gdb --version
```

> ✅ Se todos apresentarem as respetivas versões, a instalação foi concluída.

### Verificar a localização dos executáveis

```bash
which gcc
```

Resultado habitual:

```text
/usr/bin/gcc
```

> 💡 **Não precisas de configurar o PATH manualmente**: `/usr/bin` já faz parte do PATH padrão do Linux.

---

## 🚀 Etapa 3 — Instalar o Visual Studio Code

> 🌐 Para Linux Mint e Ubuntu, recomendo instalar a versão `.deb` oficial da Microsoft, em vez de recorrer a pacotes de terceiros.

### 3.1 Descarregar o `.deb` oficial

1. Acede a [Download oficial do VS Code](https://code.visualstudio.com/download).
2. Na secção **Linux**, seleciona `.deb`.
3. Escolhe a arquitetura correspondente ao teu computador (normalmente `x64`).
4. Abre o ficheiro descarregado.
5. Instala através do gestor de aplicações do Linux Mint/Ubuntu.

### 3.2 Instalar pelo terminal

Caso o ficheiro esteja na pasta `Downloads`:

```bash
cd ~/Downloads
sudo apt install ./code_*.deb
```

### 3.3 Abrir o VS Code

Depois da instalação, abre o VS Code pelo menu de aplicações ou executa:

```bash
code
```

> 💡 O pacote `.deb` oficial pode configurar o **repositório da Microsoft** para receber atualizações através do gestor de pacotes.

---

## 🚀 Etapa 4 — Instalar a extensão C/C++ da Microsoft

O procedimento é **igual ao Windows**.

[![Instalar C/C++](https://img.shields.io/badge/⬇️_Instalar_C%2FC%2B%2B-0078D4?style=for-the-badge&logo=visualstudiocode&logoColor=white)](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)

1. Abre o VS Code.
2. Pressiona `Ctrl + Shift + X`.
3. Pesquisa `C/C++`.
4. Seleciona a extensão publicada pela **Microsoft**.
5. Clica em **Install**.

A extensão disponibiliza **IntelliSense**, **realce de sintaxe**, **navegação pelo código** e **integração com o GDB**.

---

## 🚀 Etapa 5 — Configurar o IntelliSense

### 5.1 Criar a pasta de estudos

```bash
mkdir -p ~/Documentos/Estudos-C
```

Abre-a no VS Code:

```bash
code ~/Documentos/Estudos-C
```

Cria um ficheiro `main.c`.

### 5.2 Configurar o compilador

1. Pressiona `Ctrl + Shift + P`.
2. Pesquisa `C/C++: Edit Configurations (UI)`.
3. Configura os seguintes campos:

| Campo | Valor |
| --- | --- |
| **Configuration name** | `GCC` |
| **Compiler path** | `/usr/bin/gcc` |
| **IntelliSense mode** | `linux-gcc-x64` |
| **C standard** | `c17` |
| **C++ standard** | `c++17` |

O VS Code criará o ficheiro `.vscode/c_cpp_properties.json`.

### 5.3 Configuração manual (opcional)

```json
{
    "configurations": [
        {
            "name": "GCC",
            "includePath": [
                "${workspaceFolder}/**"
            ],
            "compilerPath": "/usr/bin/gcc",
            "cStandard": "c17",
            "cppStandard": "c++17",
            "intelliSenseMode": "linux-gcc-x64"
        }
    ],
    "version": 4
}
```

---

## 🚀 Etapa 6 — Configurar a compilação

### 6.1 Criar a pasta `.vscode`

```bash
mkdir -p ~/Documentos/Estudos-C/.vscode
```

### 6.2 Criar o ficheiro `tasks.json`

Coloca este conteúdo em `.vscode/tasks.json`:

```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "Compilar C (GCC)",
            "type": "shell",
            "command": "/usr/bin/gcc",
            "args": [
                "-g",
                "-std=c17",
                "-Wall",
                "-Wextra",
                "${file}",
                "-o",
                "${fileDirname}/${fileBasenameNoExtension}"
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

> 💡 **Diferença em relação ao Windows**: não precisamos de gerar um ficheiro `.exe`. No Linux, o executável será simplesmente `main`.

### 6.3 Testar a compilação

Coloca no `main.c`:

```c
#include <stdio.h>

int main(void) {

    printf("Ola! Estou a programar em C no Linux.\n");

    return 0;
}
```

Guarda e pressiona `Ctrl + Shift + B`.

Para executar pelo terminal:

```bash
./main
```

---

## 🚀 Etapa 7 — Configurar a depuração (GDB)

### 7.1 Criar o ficheiro `launch.json`

Cria `.vscode/launch.json` e adiciona:

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Depurar C (GCC/GDB)",
            "type": "cppdbg",
            "request": "launch",
            "program": "${fileDirname}/${fileBasenameNoExtension}",
            "args": [],
            "stopAtEntry": false,
            "cwd": "${fileDirname}",
            "environment": [],
            "externalConsole": false,
            "MIMode": "gdb",
            "miDebuggerPath": "/usr/bin/gdb",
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

### 7.2 Diferenças em relação ao Windows

| Configuração | Windows | Linux |
| --- | --- | --- |
| **GCC** | `C:\msys64\ucrt64\bin\gcc.exe` | `/usr/bin/gcc` |
| **GDB** | `C:\msys64\ucrt64\bin\gdb.exe` | `/usr/bin/gdb` |
| **Executável** | `main.exe` | `main` |
| **Separador de pastas** | `\` | `/` |

### 7.3 Testar a depuração

1. Abre o `main.c`.
2. Coloca um **breakpoint** numa linha de execução.
3. Pressiona `F5`.
4. Seleciona `Depurar C (GCC/GDB)`.

Poderás acompanhar as variáveis, avançar linha a linha e entrar nas funções — **exatamente como no Windows**.

---

## 🚀 Etapa 8 — Estrutura final do ambiente

```text
Estudos-C
├── .vscode
│   ├── c_cpp_properties.json
│   ├── tasks.json
│   └── launch.json
├── main.c
└── main          (executável compilado)
```

---

## ⚖️ Windows vs. Linux: o que muda na prática?

Comparação das duas configurações que preparámos.

| Recurso | Windows | Linux Mint/Ubuntu |
| --- | --- | --- |
| **Editor** | VS Code | VS Code |
| **Compilador** | GCC | GCC |
| **Instalação GCC** | MSYS2 | APT |
| **Depurador** | GDB | GDB |
| **Extensão** | C/C++ Microsoft | C/C++ Microsoft |
| **Padrão** | C17 | C17 |
| **Compilação** | `Ctrl + Shift + B` | `Ctrl + Shift + B` |
| **Depuração** | `F5` | `F5` |
| **PATH manual** | Sim, neste método | Não |
| **Executável** | `.exe` | Sem extensão |

---

## 💎 Vantagem Interessante

> Podes manter a **mesma organização de projetos**, os **mesmos ficheiros C** e **praticamente a mesma configuração** de desenvolvimento nos dois sistemas. Só precisas de adaptar os **caminhos** e os **nomes dos executáveis**.

---

## 🔗 Links oficiais para consulta

| Recurso | Link |
| --- | --- |
| **Visual Studio Code** | [![VS Code](https://img.shields.io/badge/Visual_Studio_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)](https://code.visualstudio.com/) |
| **Download VS Code (Linux)** | [![Download](https://img.shields.io/badge/⬇️_Download_Linux-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)](https://code.visualstudio.com/download) |
| **Extensão C/C++ da Microsoft** | [![C/C++](https://img.shields.io/badge/Marketplace_C%2FC%2B%2B-0078D4?style=for-the-badge&logo=visualstudiocode&logoColor=white)](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools) |
| **Documentação GCC** | [![GCC Docs](https://img.shields.io/badge/GCC_Documentation-00599C?style=for-the-badge&logo=gnu&logoColor=white)](https://gcc.gnu.org/onlinedocs/) |
| **Documentação GDB** | [![GDB Docs](https://img.shields.io/badge/GDB_Documentation-A42E2B?style=for-the-badge&logo=gnu&logoColor=white)](https://sourceware.org/gdb/documentation/) |