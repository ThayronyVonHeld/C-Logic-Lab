# 📚 Resumo 01 - Introdução à programação e à linguagem C

---

## 🎯 Objetivos da Aula

* Conhecer a origem e o contexto histórico da linguagem C
* Compreender a evolução e os principais padrões da linguagem ao longo do tempo
* Identificar as principais características e os princípios da sua criação
* Compreender o conceito de linguagem de nível médio e o controlo de memória
* Reconhecer a importância do C no ecossistema atual de desenvolvimento
* Identificar os principais contextos de utilização, com destaque para sistemas embebidos

---

## 📜 Linha do Tempo da Linguagem C

```mermaid
timeline
    title Evolução Histórica da Linguagem C
    1969-1973 : Início e consolidação<br>nos Bell Labs (1.ª versão em 1972)
    1973 : Reescrita do sistema<br>operativo UNIX em C
    1978 : Publicação do K&R C<br>(Kernighan e Ritchie)
    1989/1990 : Primeira padronização<br>oficial ANSI/ISO (C89 / C90)
    1999 : Lançamento do C99<br>(//, inline, long long, VLA)
    2011 : Lançamento do C11<br>(concorrência, _Atomic, _Generic)
    2018 : Lançamento do C17<br>(revisão corretiva do C11)
    2024 : Lançamento do C23<br>(revisão moderna mais recente)

```

---

## 🧩 Origem e Contexto Histórico

### O Início nos Bell Labs

* **1969–1973** – A linguagem C foi desenvolvida por **Dennis Ritchie**, nos **Bell Labs**, com a sua primeira versão estável consolidada em **1972**.
* A sua criação esteve diretamente ligada à evolução dos sistemas operativos e à necessidade de criar programas **eficientes e portáveis**.
* Evoluiu a partir de uma linhagem clara de linguagens:
* **Assembly** – Próximo do hardware, mas dependente da arquitetura do processador.
* **BCPL** – Criada por Martin Richards, serviu de influência para linguagens posteriores.
* **B** – Desenvolvida por Ken Thompson, nos Bell Labs, a partir do BCPL.
* **C** – Evolução da linguagem B por Dennis Ritchie, introduzindo tipos de dados e maior capacidade de expressão.



> 💡 **Curiosidade**: A linguagem C não surgiu apenas como uma nova ferramenta académica, mas como uma solução prática para resolver um problema real: construir software de sistema que fosse rápido como o Assembly, mas sem ficar preso a uma única arquitetura de processador.

---

## 🌱 Primeiros Passos e Definição

### O Que é a Linguagem C?

* Uma linguagem de **propósito geral**, compilada e estruturada, desenvolvida com foco em **eficiência, controlo e proximidade com o hardware**.
* **Estaticamente tipada**: os tipos das variáveis (`int`, `float`, `double`, `char`) são definidos e verificados durante a compilação.
* **Linguagem de nível médio**: combina recursos de alto nível (condicionais, funções, ciclos) com recursos de baixo nível (ponteiros e manipulação direta de memória).

---

## 🔄 Os Desafios do Ecossistema

### Por que razão surgiu a Linguagem C?

* **Dependência de Hardware no Assembly**: desenvolver sistemas diretamente em Assembly obrigava a reescrever o código para cada arquitetura de processador diferente.
* **Limitações da Linguagem B**: faltavam recursos essenciais, como tipos de dados mais ricos e maior capacidade de expressão.
* **Necessidade de Eficiência e Portabilidade**: era preciso criar sistemas operativos e programas de baixo nível que consumissem poucos recursos e pudessem ser compilados em diferentes máquinas.

> 🌐 **Contexto**: Com o crescimento da computação nos anos 70, tornou-se insustentável manter sistemas complexos escritos exclusivamente em linguagem de máquina. A solução passava por uma linguagem estruturada, rápida e portável.

---

## 🚀 Consolidação e Adoção em Massa

### A Revolução do UNIX

* **1973** – O sistema operativo **UNIX**, originalmente escrito em Assembly, começou a ser **reescrito em C**.
* Este marco demonstrou na prática que era possível desenvolver um sistema operativo inteiro utilizando uma linguagem de nível superior ao Assembly, mantendo **elevada eficiência e portabilidade**.
* A partir daí, o C consolidou-se como a base estrutural da programação de sistemas e influenciou praticamente todas as linguagens modernas que se seguiram.

---

## 📊 Padrões e Evolução da Linguagem

### Padronização Oficial

Ao longo das décadas, a linguagem C passou por diversas revisões para padronizar funcionalidades e garantir compatibilidade:

| Padrão | Ano | Características |
| --- | --- | --- |
| **K&R C** | 1978 | Referência inicial publicada por Kernighan e Ritchie (não é um padrão ISO, mas é um marco histórico). |
| **C89 / C90** | 1989 / 1990 | Primeira padronização oficial, publicada por ANSI e ISO, respetivamente. |
| **C99** | 1999 | Introdução de `//`, `inline`, `long long` e arrays de tamanho variável (VLA). |
| **C11** | 2011 | Introdução de funcionalidades de concorrência, `_Atomic` e `_Generic`. |
| **C17** | 2018 | Revisão corretiva, focada em esclarecimentos e correções do C11. |
| **C23** | 2024 | Revisão mais recente, modernizando tipos, constantes e sintaxe. |

---

## 🔄 Nova Fase: C no Desenvolvimento Atual

### Muito Além da Origem

Apesar de ter mais de cinco décadas, o C continua indispensável em áreas críticas da computação:

* **Sistemas Operativos**: desenvolvimento de componentes centrais de sistemas como o Linux e outros SOs.
* **Drivers e Firmware**: comunicação direta entre o sistema operativo e o hardware, bem como código executado diretamente em equipamentos eletrónicos.
* **Redes, Bibliotecas e Ferramentas**: implementação de protocolos de comunicação, compiladores, utilitários e bibliotecas de baixo nível.

---

## 🌍 Exemplos de Uso da Linguagem C

### Onde o C é Utilizado

```mermaid
flowchart TD
    A["Principais Áreas de Aplicação do C"]
    A --> B["Sistemas Operativos"]
    A --> C["Sistemas Embebidos"]
    A --> D["Drivers e Firmware"]
    A --> E["Bases de Dados"]
    A --> F["Redes e Infraestrutura"]
    A --> G["Software de Alto Desempenho"]
```

### Casos de Uso Específicos

- **Sistemas Operativos:** desenvolvimento de kernels e componentes fundamentais dos sistemas operativos. Exemplo: kernel do Linux.
- **Sistemas Embebidos e IoT:** programação de microcontroladores utilizados em eletrodomésticos, automóveis, sensores, equipamentos médicos e sistemas de automação industrial.
- **Drivers e Firmware:** desenvolvimento de componentes de software responsáveis pela comunicação entre o sistema operativo e os dispositivos de hardware, bem como pelo controlo interno de equipamentos eletrónicos.
- **Bases de Dados:** desenvolvimento de motores de armazenamento e gestão de dados. Exemplos: SQLite e PostgreSQL.
- **Redes e Infraestrutura:** implementação de bibliotecas de comunicação, protocolos de rede, servidores e ferramentas de infraestrutura.
- **Software de Alto Desempenho:** desenvolvimento de bibliotecas, compiladores, ferramentas gráficas e componentes que exigem utilização eficiente do processador e da memória.

**Em resumo:** C é particularmente relevante quando o software precisa de desempenho, controlo de memória, portabilidade e interação direta com os recursos do computador ou dispositivo.

---

## 📈 Principais Características da Linguagem

| Característica | Significado |
| --- | --- |
| **Linguagem compilada** | O código-fonte é transformado em código executável por um compilador. |
| **Tipagem estática** | Os tipos das variáveis são definidos e verificados durante a compilação. |
| **Programação estruturada** | Organiza programas em funções e blocos lógicos, facilitando a manutenção. |
| **Ponteiros e endereços** | Permite aceder e manipular diretamente endereços de memória. |
| **Gestão de memória** | Controlo explícito sobre alocação e libertação (ex: `malloc()` e `free()`). |
| **Portabilidade e eficiência** | Baixo consumo de recursos e compilável para diferentes arquiteturas. |

---

## 🎓 C e Sistemas Embebidos

### Proximidade com o Hardware

* **Controlo direto**: permite manipular periféricos e registos de hardware sem camadas de abstração pesadas.
* **Recursos limitados**: ideal para microcontroladores e dispositivos com pouca memória e poder de processamento.
* **Suporte universal**: amplamente adotada e suportada pelos principais fabricantes de hardware e microcontroladores (como em plataformas STM32, Arduino e IoT).

---

### 💎 Curiosidade Final

Para entender facilmente o papel do C e o seu estatuto de linguagem de nível médio, pense nesta analogia:

> "Imagina que o hardware é o motor de um carro de competição. Enquanto as linguagens de alto nível funcionam como uma caixa automática confortável, o C é uma caixa manual direta: exige maior precisão e responsabilidade de quem conduz, especialmente na gestão da memória, mas entrega o máximo controlo e desempenho."