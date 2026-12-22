C — Fundamentos da Programação

01 — Introdução à programação e à linguagem C
- Origem e contexto histórico da linguagem C.
- Evolução da linguagem e principais padrões (C89, C99, C11, C17 e C23).
- Características fundamentais da linguagem.
- Importância do C no desenvolvimento atual.
- Aplicações: sistemas operativos, drivers, firmware e sistemas embebidos.

02 — Ambiente de desenvolvimento e primeiro programa
- Compiladores: GCC, Clang e MSVC.
- IDEs e editores de código: Visual Studio Code, Code::Blocks e outros.
- Instalação e configuração do ambiente de desenvolvimento.
- Escrita, compilação e execução de programas em C.
- Estrutura básica de um programa: #include, main() e return.
- Diferenças entre código-fonte, compilação, ligação (linking) e execução.
- Introdução ao terminal e à utilização do compilador.

03 — Variáveis, tipos de dados e comentários
- Declaração e inicialização de variáveis.
- Constantes com const e #define.
- Tipagem estática e declaração explícita de tipos.
- Tipos básicos: int, float, double e char.
- Modificadores: short, long, signed e unsigned.
- Tipos derivados e noções de tamanho em memória (sizeof).
- Comentários de linha (//) e bloco (/* */).
- Introdução aos arrays de caracteres e às strings em C.
- Especificadores de formato: %d, %f, %lf, %c e %s.

04 — Operadores e conversão de tipos
- Operadores aritméticos.
- Operadores relacionais e lógicos.
- Operadores de atribuição e incremento/decremento.
- Operadores bit a bit (bitwise).
- Precedência e associatividade dos operadores.
- Conversão implícita e explícita de tipos (casting).
- Promoção de tipos em expressões.
- Introdução aos ponteiros e ao conceito de NULL.

05 — Entrada e saída de dados
- Saída de dados com printf().
- Entrada de dados com scanf().
- Utilização de especificadores de formato.
- Armazenamento de entradas em variáveis.
- Introdução ao fgets() para leitura de strings.
- Diferenças entre scanf() e fgets().
- Cuidados com buffers e leitura de dados.
- Pequenos programas interativos.

06 — Estruturas condicionais
- Estruturas if, else if e else.
- Estrutura switch e case.
- Utilização de break e default.
- Operador ternário (? :).
- Expressões condicionais e tomada de decisão.
- Operadores lógicos aplicados a condições.
- Exercícios práticos de validação e tomada de decisão.

07 — Estruturas de repetição
- Estrutura for.
- Estrutura while.
- Estrutura do-while.
- Contadores e acumuladores.
- Utilização de break e continue.
- Loops aninhados.
- Percorrer arrays com estruturas de repetição.
- Condições de paragem e loops infinitos.
- Exercícios práticos de repetição e processamento de dados.

08 — Funções
- Declaração e definição de funções.
- Protótipos de funções.
- Chamada de funções.
- Parâmetros e argumentos.
- Valores de retorno e tipo void.
- Passagem de argumentos por valor.
- Escopo de variáveis: local e global.
- Recursividade (introdução).
- Organização do código em funções.

09 — Estruturas, organização e fundamentos de dados
- Criação de estruturas com struct.
- Declaração e utilização de instâncias.
- Acesso aos membros com . e ->.
- Introdução a typedef.
- Arrays de estruturas.
- Introdução a enum e union.
- Organização de código em múltiplos ficheiros (.c e .h).
- Encapsulamento e organização de dados em C.
- Introdução aos fundamentos de programação modular.

C intermediário e avançado

10 — Arrays e matrizes
- Introdução aos arrays e à organização de conjuntos de dados.
- Declaração, inicialização e acesso aos elementos.
- Indexação e posições dos elementos.
- Arrays unidimensionais e multidimensionais.
- Percorrer arrays com estruturas de repetição.
- Manipulação, atualização e pesquisa de elementos.
- Passagem de arrays como argumentos para funções.
- Relação entre arrays e memória.
- Introdução às matrizes e operações básicas.

11 — Ponteiros
- Introdução aos ponteiros e aos endereços de memória.
- Declaração e inicialização de ponteiros.
- Operadores de endereço (&) e desreferenciação (*).
- Acesso e modificação de valores através de ponteiros.
- Relação entre ponteiros e variáveis.
- Ponteiros e arrays.
- Aritmética de ponteiros.
- Passagem de ponteiros como argumentos para funções.
- Ponteiros para ponteiros (**).
- Ponteiros nulos (NULL).
- Introdução a void* e ponteiros genéricos.
- Cuidados com ponteiros inválidos e memória.

12 — Strings e manipulação de memória
- Representação de strings em C através de arrays de caracteres.
- Caractere terminador nulo (\0).
- Declaração e inicialização de strings.
- Manipulação de strings com string.h.
- Funções strlen(), strcpy(), strncpy(), strcat() e strcmp().
- Pesquisa de caracteres e substrings.
- Manipulação de caracteres com ctype.h.
- Funções de memória: memcpy(), memmove(), memset() e memcmp().
- Diferenças entre strings, arrays de caracteres e ponteiros.
- Cuidados com buffers, limites e buffer overflow.

13 — Alocação dinâmica de memória
- Introdução à gestão dinâmica de memória.
- Diferenças entre memória estática, automática e dinâmica.
- Introdução à stack e à heap.
- Alocação de memória com malloc().
- Alocação e inicialização com calloc().
- Redimensionamento de memória com realloc().
- Libertação de memória com free().
- Alocação dinâmica de arrays e matrizes.
- Gestão de memória através de ponteiros.
- Memory leaks e libertação incorreta de memória.
- Dangling pointers e double free.
- Boas práticas de gestão e utilização de memória.

14 — Estruturas de dados
- Introdução às estruturas de dados e à organização de informações.
- Revisão de struct, typedef e ponteiros.
- Arrays e estruturas de dados sequenciais.
- Listas ligadas (Linked Lists).
- Listas simplesmente e duplamente ligadas.
- Inserção, remoção, pesquisa e percurso de elementos.
- Pilhas (Stacks) e operações push/pop.
- Filas (Queues) e operações enqueue/dequeue.
- Introdução a listas circulares.
- Introdução a árvores e árvores binárias.
- Noções de complexidade algorítmica (Big O).

15 — Ficheiros e operações de entrada e saída (I/O)
- Introdução à manipulação de ficheiros.
- Abertura e fecho de ficheiros com fopen() e fclose().
- Modos de abertura: r, w, a, r+, w+ e a+.
- Leitura e escrita com fgetc(), fputc(), fgets() e fputs().
- Formatação de dados com fprintf() e fscanf().
- Leitura e escrita binária com fread() e fwrite().
- Verificação de erros e fim de ficheiro com ferror() e feof().
- Manipulação da posição no ficheiro com fseek(), ftell() e rewind().
- Armazenamento e recuperação de estruturas de dados.
- Introdução à persistência de dados.

16 — Pré-processador e compilação
- Introdução ao pré-processador da linguagem C.
- Diretivas #include e #define.
- Macros e macros parametrizadas.
- Compilação condicional com #ifdef, #ifndef, #if, #else e #endif.
- Proteção de ficheiros de cabeçalho (Include Guards).
- Organização do código em ficheiros .c e .h.
- Separação entre declarações e implementações.
- Bibliotecas padrão e bibliotecas externas.
- Etapas de compilação: pré-processamento, compilação, assembly e linking.
- Compilação de projetos com GCC e Clang.
- Introdução ao Makefile e à ferramenta Make.
- Noções de bibliotecas estáticas (.a) e dinâmicas (.so / .dll).

17 — Depuração e boas práticas
- Introdução à depuração (Debugging).
- Utilização do GDB.
- Breakpoints e execução passo a passo (Step Into, Step Over e Step Out).
- Inspeção de variáveis, ponteiros e memória.
- Identificação e correção de erros de compilação e execução.
- Warnings e utilização de opções de compilação como -Wall, -Wextra e -Wpedantic.
- Introdução aos sanitizers: AddressSanitizer e UndefinedBehaviorSanitizer.
- Identificação de memory leaks e acessos inválidos à memória.
- Tratamento de erros e validação de entradas.
- Boas práticas de programação e organização do código.
- Introdução a testes e validação de funções.
- Escrita de código seguro, legível e sustentável.

Especialização em sistemas de baixo nível e sistemas embebidos - Aplicação prática e sistemas embebidos

18 — Representação de dados e operações bitwise
- Introdução aos sistemas numéricos: decimal, binário e hexadecimal.
- Conversão entre bases numéricas.
- Representação de números inteiros na memória.
- Bits, bytes e organização dos dados.
- Operadores bitwise: AND (&), OR (|), XOR (^), NOT (~).
- Operadores de deslocamento: left shift (<<) e right shift (>>).
- Máscaras de bits (Bit Masks).
- Definição, leitura, ativação e desativação de bits.
- Manipulação de registos (Registers).
- Aplicações de operações bitwise no controlo de hardware.

19 — Gestão de memória e programação de baixo nível
- Organização da memória de um programa.
- Stack, Heap, Data Segment e Text Segment.
- Endereços de memória e representação hexadecimal.
- Ponteiros e acesso direto à memória.
- Qualificadores const e volatile.
- Introdução ao qualificador static.
- Alinhamento de memória (Memory Alignment).
- Padding e organização de estruturas na memória.
- Endianness: Little Endian e Big Endian.
- Introdução aos Memory-Mapped Registers.
- Cuidados com acessos à memória e comportamento indefinido (Undefined Behavior).

20 — Arquitetura de microcontroladores e programação de hardware
- Diferenças entre microprocessadores e microcontroladores.
- Introdução à arquitetura de um microcontrolador.
- CPU, memória RAM, Flash e EEPROM.
- Ciclo de execução de instruções.
- Clock, frequência e ciclos de processamento.
- Introdução à arquitetura de microcontroladores AVR e ARM.
- Periféricos integrados e registos de controlo.
- Programação de microcontroladores em C.
- Introdução à programação de baixo nível (Bare-Metal Programming).
- Interação entre software, processador e componentes eletrónicos.
- Introdução a datasheets e documentação técnica de hardware.

21 — Periféricos e comunicação com hardware
- Introdução aos periféricos de entrada e saída (I/O).
- GPIO (General Purpose Input/Output).
- Configuração de pinos como entrada e saída.
- Leitura de sensores e controlo de atuadores.
- Controlo de LEDs, botões e relés.
- Pull-up e Pull-down resistors.
- Interrupções (Interrupts).
- Rotinas de tratamento de interrupções (ISR).
- Timers e contadores.
- PWM (Pulse Width Modulation).
- Comunicação serial UART.
- Comunicação SPI (Serial Peripheral Interface).
- Comunicação I²C (Inter-Integrated Circuit).
- Introdução à conversão analógico-digital (ADC).
- Noções de sincronização e temporização de hardware.

22 — Desenvolvimento com microcontroladores e sistemas embebidos
- Introdução aos sistemas embebidos (Embedded Systems).
- Diferenças entre programação convencional e programação embebida.
- Configuração de ambientes de desenvolvimento para microcontroladores.
- Introdução ao PlatformIO e ao toolchain de compilação cruzada (Cross-Compilation).
- Desenvolvimento com Arduino utilizando C/C++.
- Introdução à programação de microcontroladores AVR.
- Introdução à plataforma STM32 e arquitetura ARM Cortex-M.
- Compilação, gravação e execução de firmware.
- Introdução ao ciclo de inicialização (Boot Process).
- Organização e estrutura de projetos de firmware.
- Gestão de recursos limitados: memória, processamento e energia.
- Introdução a sistemas operativos de tempo real (RTOS).
- Noções de concorrência, tarefas e escalonamento.
- Depuração de firmware e diagnóstico de problemas de hardware.
- Desenvolvimento de pequenos projetos práticos com microcontroladores.