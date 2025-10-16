# Analisador Léxico - Linguagem Matemática

## 📋 Índice

1. [Visão Geral](#visão-geral)
2. [Fundamentos Teóricos](#fundamentos-teóricos)
3. [Especificação da Linguagem](#especificação-da-linguagem)
4. [Implementação](#implementação)
5. [Como Usar](#como-usar)
6. [Exemplos](#exemplos)
7. [Testes](#testes)
8. [Referências](#referências)
9. [Tabela de Tokens](#tabela-completa-de-tokens)
10. [Glossário](#glossário)

---

## 🎯 Visão Geral

Nosso analisador léxico (scanner/lexer) foi desenvolvido para a **Linguagem Matemática**, uma linguagem de programação
imperativa voltada para o domínio matemático. O objetivo é facilitar a modelagem de problemas matemáticos com uma
sintaxe próxima à notação matemática tradicional.

### Características Principais

- ✅ **Tipagem estática** com tipos matemáticos especializados
- ✅ **Indentação como delimitador** de blocos (estilo Python)
- ✅ **Suporte nativo** a números complexos, matrizes, conjuntos e grafos
- ✅ **Operadores matemáticos** especializados (@, ^, etc.)
- ✅ **Funções trigonométricas** e matemáticas embutidas
- ✅ **Análise de erros** com localização precisa (linha e coluna)

### Equipe

- Allane Emanoelle
- Franklin Oliveira
- Luís Henrique
- Mateus Santos
- Marcos 

**Disciplina:** DIM0548 - Engenharia de Linguagens  
**Instituição:** Universidade Federal do Rio Grande do Norte (UFRN)

---

## 📚 Fundamentos Teóricos

### O Que é Análise Léxica?

A **análise léxica** é a primeira fase do processo de compilação. Sua função é transformar uma sequência de caracteres (
código-fonte) em uma sequência de **tokens** (unidades léxicas com significado).

```
Código-fonte → [Analisador Léxico] → Stream de Tokens → [Analisador Sintático]
```

### Conceitos Fundamentais

#### 1. Lexema vs Token

| Conceito | Definição | Exemplo |
|----------|-----------|---------|
| **Lexema** | Sequência de caracteres no código-fonte | `"while"`, `"x123"`, `"42"` |
| **Token** | Categoria/classificação do lexema | `WHILE`, `IDENTIFIER`, `INT_LITERAL` |

**Analogia:** Se lexemas são palavras específicas ("João", "Maria"), tokens são categorias gramaticais ("substantivo
próprio").

#### 2. Expressões Regulares (ER)

Expressões regulares descrevem padrões de texto. São a ferramenta fundamental para especificar tokens.

**Operadores básicos:**

| Operador | Significado | Exemplo | Casa com |
|----------|-------------|---------|----------|
| `a` | Literal | `a` | "a" |
| `ab` | Concatenação | `ab` | "ab" |
| `a\|b` | Alternação (OU) | `a\|b` | "a" ou "b" |
| `a*` | Zero ou mais | `a*` | "", "a", "aa", "aaa"... |
| `a+` | Um ou mais | `a+` | "a", "aa", "aaa"... |
| `a?` | Opcional (0 ou 1) | `a?` | "" ou "a" |
| `[a-z]` | Classe de caracteres | `[0-9]` | "0", "1", ..., "9" |
| `[^a]` | Negação | `[^0-9]` | Qualquer não-dígito |

**Exemplos práticos para nossa linguagem:**

```regex
Identificador:     [a-zA-Z][a-zA-Z0-9_]*
Inteiro:           [0-9]+
Float:             [0-9]+\.[0-9]+
Complexo:          [0-9]+[+-][0-9]+i
String:            "([^"\\]|\\.)*"
Comentário:        //.*
```

#### 3. Autômatos Finitos

##### NFA (Non-deterministic Finite Automaton)

Um **autômato não-determinístico** que pode:

- Ter múltiplas transições para o mesmo símbolo
- Ter transições ε (vazias, sem consumir entrada)

**Vantagem:** Fácil de construir a partir de ERs  
**Desvantagem:** Difícil de implementar eficientemente

**Exemplo para ER `(ab|ba)`:**

```
         a        b
    → q0 → q1 → q2 → ((q3))
      |
      └─ b → q4 → a → ((q5))
```

##### DFA (Deterministic Finite Automaton)

Um **autômato determinístico** onde:

- Para cada estado e símbolo, há **exatamente uma** transição
- **Não há** transições ε

**Vantagem:** Eficiente para implementar (O(n) onde n = tamanho da entrada)  
**Desvantagem:** Pode ser mais complexo que o NFA equivalente

##### Conversão NFA → DFA

Usa o algoritmo de **construção de subconjuntos** (subset construction):

1. **Estado inicial do DFA** = ε-closure do estado inicial do NFA
2. Para cada estado do DFA e cada símbolo:
    - Calcule o conjunto de estados alcançáveis no NFA
    - Esse conjunto vira um novo estado do DFA
3. Repita até não haver novos estados

#### 4. Implementação com Lex/Flex

**Lex** (e seu sucessor **Flex**) são geradores de analisadores léxicos. Você escreve:

1. **Expressões regulares** para cada tipo de token
2. **Ações** (código C) a executar quando um padrão é reconhecido

Flex então gera código C otimizado que implementa um DFA.

**Estrutura de um arquivo .l:**

```lex
%{
/* Código C: includes, variáveis globais */
%}

/* Definições de padrões reutilizáveis */

%%

/* Regras: padrão { ação } */

%%

/* Código C: funções auxiliares, main() */
```

### Por Que Usar Flex?

1. **Automação:** Converte ERs em DFAs otimizados automaticamente
2. **Performance:** Código gerado é muito eficiente (tabelas de transição)
3. **Manutenibilidade:** Especificação declarativa é mais fácil de entender
4. **Testado e Confiável:** Usado em produção há décadas (GCC, etc.)

---

## 🔧 Especificação da Linguagem

### Tokens Reconhecidos

#### 1. Palavras-Chave (Keywords)

Palavras reservadas com significado especial na linguagem:

```
def, end, fun, if, elif, else, while, for, in, return,
break, continue, try, catch, finally, import, const, var,
this, new
```

**Exemplo:**

```python
def fun int soma(int a, int b)
    return a + b
end def
```

#### 2. Tipos Primitivos

| Tipo | Descrição | Exemplo |
|------|-----------|---------|
| `int` | Inteiro | `42`, `-10` |
| `float` | Ponto flutuante | `3.14`, `2.5e-3` |
| `bool` | Booleano | `true`, `false` |
| `complex` | Número complexo | `3+4i`, `2.5i` |
| `char` | Caractere | `'a'`, `'\n'` |
| `string` | Cadeia de caracteres | `"hello"` |
| `void` | Sem retorno | - |
| `matrix` | Matriz | `matrix[float]` |
| `set` | Conjunto | `set[int]` |
| `graph` | Grafo | `graph[int]` |

#### 3. Literais

##### Literais Numéricos

```c
// Inteiros
42
1000
0

// Float
3.14
2.5e10
1.5E-3

// Complexos
3+4i      // Parte real 3, imaginária 4
2.5-1i    // Parte real 2.5, imaginária -1
5i        // Imaginário puro
```

##### Literais de String e Char

```c
"Hello, World!"
"String com \"aspas\" escapadas"
"String com \n quebra de linha"

'a'
'\n'
'\t'
```

##### Literais Booleanos

```c
true
false
```

#### 4. Operadores

##### Operadores Aritméticos

| Operador | Descrição | Exemplo |
|----------|-----------|---------|
| `+` | Adição | `a + b` |
| `-` | Subtração | `a - b` |
| `*` | Multiplicação | `a * b` |
| `/` | Divisão | `a / b` |
| `//` | Divisão inteira | `7 // 2 = 3` |
| `%` | Módulo | `7 % 3 = 1` |
| `^` | Potência | `2 ^ 3 = 8` |
| `@` | Produto matricial | `A @ B` |

##### Operadores de Atribuição

```c
=       // Atribuição simples
+=      // a += b  equivale a  a = a + b
-=      // a -= b  equivale a  a = a - b
*=      // a *= b  equivale a  a = a * b
/=      // a /= b  equivale a  a = a / b
%=      // a %= b  equivale a  a = a % b
```

##### Operadores de Incremento/Decremento

```c
++      // Incremento: x++ ou ++x
--      // Decremento: x-- ou --x
```

##### Operadores Relacionais

```c
==      // Igual a
!=      // Diferente de
<       // Menor que
>       // Maior que
<=      // Menor ou igual
>=      // Maior ou igual
```

##### Operadores Lógicos

```c
and     // E lógico
or      // OU lógico
not     // NÃO lógico
&&      // E lógico (alternativa)
||      // OU lógico (alternativa)
!       // NÃO lógico (alternativa)
```

#### 5. Funções Matemáticas Embutidas

##### Trigonométricas

```c
sin, cos, tan          // Funções básicas
sec, csc, cot          // Secante, cossecante, cotangente
asin, acos, atan       // Funções inversas (arcoseno, etc.)
```

##### Outras Funções Matemáticas

```c
sqrt(x)      // Raiz quadrada
abs(x)       // Valor absoluto
log(x)       // Logaritmo (base 10)
ln(x)        // Logaritmo natural
exp(x)       // e^x
```

##### Funções de Arrays/Listas

```c
length()     // Tamanho da coleção
add(x)       // Adiciona elemento
push(x)      // Empilha elemento
pop()        // Desempilha elemento
remove(i)    // Remove elemento no índice i
insert(i, x) // Insere x no índice i
clear()      // Limpa a coleção
isEmpty()    // Verifica se está vazia
```

##### Funções de Matrizes

```c
transpose()     // Matriz transposta
determinant()   // Determinante
inverse()       // Matriz inversa
rows()          // Número de linhas
cols()          // Número de colunas
```

##### Funções de Grafos

```c
nodeCount()     // Número de nós
neighbors(v)    // Vizinhos do vértice v
weight(u, v)    // Peso da aresta u→v
```

##### Funções de I/O

```c
print(x)        // Imprime sem quebra de linha
println(x)      // Imprime com quebra de linha
read()          // Lê entrada do usuário
range(a, b)     // Gera sequência de a até b
```

#### 6. Delimitadores

```c
(  )    // Parênteses
[  ]    // Colchetes
{  }    // Chaves
,       // Vírgula
;       // Ponto e vírgula
:       // Dois pontos
.       // Ponto
```

#### 7. Tokens Especiais: Indentação

Nossa linguagem usa **indentação** para delimitar blocos (como Python):

```python
if (x > 0)          ← Início do bloco if
    print(x)        ← Dentro do bloco (INDENT)
    y = x * 2       ← Ainda dentro
                    ← Fim do bloco (DEDENT)
print("fim")        ← Fora do bloco
```

**Tokens gerados:**

- `INDENT`: Quando a indentação aumenta
- `DEDENT`: Quando a indentação diminui
- `NEWLINE`: Final de linha

**Regra:** Cada nível de indentação = 4 espaços (ou 1 tab)

---

## 💻 Implementação

### Arquitetura do Analisador

```
┌─────────────────────────────────────────┐
│   Código-fonte (arquivo .malf)          │
└────────────────┬────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────┐
│   Flex - lexer.l                        │
│   ├─ Expressões regulares               │
│   ├─ Ações (código C)                   │
│   └─ Tratamento de indentação           │
└────────────────┬────────────────────────┘
                 │
                 ▼ (gera)
┌─────────────────────────────────────────┐
│   lex.yy.c (código C gerado)            │
│   └─ DFA implementado com tabelas       │
└────────────────┬────────────────────────┘
                 │
                 ▼ (compila)
┌─────────────────────────────────────────┐
│   Executável (a.out / lexer)            │
└────────────────┬────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────┐
│   Stream de Tokens                      │
│   INT_TYPE | float | ASSIGN | ...       │
└─────────────────────────────────────────┘
```

### Estrutura do Arquivo lexer.l

#### Seção 1: Declarações C

```c
%{
#include <stdio.h>
#include <stdlib.h>

int line_number = 1;      // Contador de linhas
int column_number = 1;     // Contador de colunas

// Stack para gerenciar indentação
int indent_stack[100];
int indent_stack_ptr = 0;
%}
```

#### Seção 2: Definições de Padrões

```lex
DIGIT       [0-9]
LETTER      [a-zA-Z]
ID_START    {LETTER}
ID_CHAR     ({LETTER}|{DIGIT}|_)
```

#### Seção 3: Regras (Padrão → Ação)

```lex
%%

"int"       { report_token("INT_TYPE", yytext); }
{DIGIT}+    { report_token("INT_LITERAL", yytext); }
{ID_START}{ID_CHAR}*  { report_token("IDENTIFIER", yytext); }

%%
```

#### Seção 4: Código C Auxiliar

```c
int main() {
    yylex();  // Inicia a análise
    return 0;
}
```

### Destaques da Implementação

#### 1. Tratamento de Indentação

A indentação é gerenciada usando uma **pilha de níveis**:

```c
// Detecta mudança de indentação no início da linha
^[ \t]*  {
    int spaces = contar_espacos(yytext);
    int level = spaces / 4;
    
    if (level > nivel_atual) {
        empilhar(level);
        return INDENT;
    } else if (level < nivel_atual) {
        while (topo_pilha() > level) {
            desempilhar();
            emitir(DEDENT);
        }
    }
}
```

#### 2. Números Complexos

Reconhece várias formas de números complexos:

```lex
{DIGIT}+[+-]{DIGIT}+i       /* 3+4i, 5-2i */
{DIGIT}+"."{DIGIT}+[+-]{DIGIT}+"."{DIGIT}+i   /* 2.5+1.3i */
{DIGIT}+i                   /* 4i (imaginário puro) */
```

#### 3. Comentários

Suporta dois estilos:

```lex
"//".*                      /* Comentário de linha */
"/*"([^*]|"*"+[^*/])*"*"+"/"  /* Comentário de bloco */
```

#### 4. Strings com Escape Sequences

```lex
\"([^\"\\]|\\.)*\"

Explicação:
  [^\"\\]    - Qualquer caractere exceto " e \
  |          - OU
  \\.        - Barra invertida seguida de qualquer char
  *          - Zero ou mais vezes
```

Isso permite strings como: `"Olá\nMundo\t!""`

#### 5. Tratamento de Erros

Caracteres inválidos são reportados com localização:

```c
.  { 
    fprintf(stderr, "ERRO LÉXICO: Caractere inválido '%s' na linha %d, coluna %d\n",
            yytext, line_number, column_number);
}
```

---

## 🚀 Como Usar

### Pré-requisitos

- **Flex:** Gerador de analisadores léxicos
- **GCC:** Compilador C
- **Sistema:** Linux, macOS ou Windows (com WSL/MinGW)

### Instalação do Flex

#### Linux (Ubuntu/Debian)

```bash
sudo apt-get update
sudo apt-get install flex
```

#### macOS

```bash
brew install flex
```

#### Windows (WSL)

```bash
# No Ubuntu dentro do WSL
sudo apt-get install flex
```

### Compilação

```bash
# Passo 1: Gerar o código C a partir do lexer.l
flex lexer.l

# Passo 2: Compilar o código gerado
gcc lex.yy.c -o lexer -lfl

# Alternativa (se -lfl não funcionar):
gcc lex.yy.c -o lexer
```

### Execução

#### Opção 1: Ler de um arquivo

```bash
./lexer programa.malf
```

#### Opção 2: Entrada padrão (stdin)

```bash
./lexer
# Digite o código e pressione Ctrl+D (Linux/Mac) ou Ctrl+Z (Windows)
```

#### Opção 3: Redirecionamento

```bash
./lexer < entrada.txt
```

#### Opção 4: Pipeline

```bash
echo "int x = 42" | ./lexer
```

### Saída

O analisador produz uma tabela formatada:

```
============================================================================
ANALISADOR LÉXICO - LINGUAGEM MATEMÁTICA
============================================================================
TOKEN                | LEXEMA                         | Posição
----------------------------------------------------------------------------
INT_TYPE             | int                            | Line: 1, Col: 1
IDENTIFIER           | x                              | Line: 1, Col: 5
ASSIGN               | =                              | Line: 1, Col: 7
INT_LITERAL          | 42                             | Line: 1, Col: 9
============================================================================
Análise léxica concluída com sucesso!
Total de linhas processadas: 1
============================================================================
```

---

## 📝 Exemplos

### Exemplo 1: Programa Simples

**Arquivo:** `exemplo1.malf`

```python
def fun int soma(int a, int b)
    return a + b
end def
```

**Tokens gerados:**

```
DEF              | def
FUN              | fun
INT_TYPE         | int
IDENTIFIER       | soma
LPAREN           | (
INT_TYPE         | int
IDENTIFIER       | a
COMMA            | ,
INT_TYPE         | int
IDENTIFIER       | b
RPAREN           | )
NEWLINE          | \n
INDENT           |
RETURN           | return
IDENTIFIER       | a
PLUS             | +
IDENTIFIER       | b
NEWLINE          | \n
DEDENT           |
END              | end
FUN              | fun
```

### Exemplo 2: Números Complexos

**Entrada:**

```python
complex z1 = 3+4i
complex z2 = 2.5-1.2i
complex z3 = 5i
```

**Tokens:**

```
COMPLEX_TYPE     | complex
IDENTIFIER       | z1
ASSIGN           | =
COMPLEX_LITERAL  | 3+4i

COMPLEX_TYPE     | complex
IDENTIFIER       | z2
ASSIGN           | =
COMPLEX_LITERAL  | 2.5-1.2i

COMPLEX_TYPE     | complex
IDENTIFIER       | z3
ASSIGN           | =
COMPLEX_LITERAL  | 5i
```

### Exemplo 3: Operações Matriciais

**Entrada:**

```python
matrix[float] A = [[1.0, 2.0], [3.0, 4.0]]
matrix[float] B = A @ A.transpose()
float det = A.determinant()
```

**Tokens principais:**

```
MATRIX_TYPE      | matrix
LBRACKET         | [
FLOAT_TYPE       | float
RBRACKET         | ]
IDENTIFIER       | A
ASSIGN           | =
LBRACKET         | [
LBRACKET         | [
FLOAT_LITERAL    | 1.0
...
MATMUL           | @
DOT              | .
TRANSPOSE        | transpose
...
```

### Exemplo 4: Estruturas de Controle

**Entrada:**

```python
if (x > 0)
    print("Positivo")
elif (x < 0)
    print("Negativo")
else
    print("Zero")
```

**Análise de Indentação:**

```
IF               | if
LPAREN           | (
...
RPAREN           | )
NEWLINE          | \n
INDENT           |              ← Nível aumentou
PRINT            | print
...
NEWLINE          | \n
DEDENT           |              ← Nível diminuiu
ELIF             | elif
...
INDENT           |              ← Nível aumentou novamente
...
```

### Exemplo 5: Comentários

**Entrada:**

```python
// Isso é um comentário de linha
int x = 10  // Comentário no fim da linha

/* Isso é um
   comentário de
   bloco */
float y = 3.14
```

**Saída:** Comentários são ignorados, apenas os tokens do código são emitidos.

---

## 🧪 Testes

### Suite de Testes

Crie um arquivo `test_suite.malf` com diversos casos:

```python
// ==================== TESTE 1: Tipos Primitivos ====================
int inteiro = 42
float ponto_flutuante = 3.14159
bool booleano = true
complex complexo = 3+4i
char caractere = 'A'
string texto = "Hello, World!"

// ==================== TESTE 2: Operadores ====================
int soma = a + b
float divisao = x / y
int potencia = 2 ^ 10
matrix[float] produto = A @ B

// ==================== TESTE 3: Estruturas de Controle ====================
if (x > 0)
    print("positivo")
elif (x == 0)
    print("zero")
else
    print("negativo")

for (i in range(1, 10))
    print(i)

while (count < 100)
    count++

// ==================== TESTE 4: Funções ====================
def fun float area_circulo(float raio)
    const PI = 3.14159
    return PI * raio ^ 2
end def

// ==================== TESTE 5: Tipos Compostos ====================
int[] lista = [1, 2, 3, 4, 5]
matrix[float] matriz = [[1.0, 2.0], [3.0, 4.0]]
set[int] conjunto = {1, 2, 3}
graph[int] grafo = graph.new()

// ==================== TESTE 6: Funções Matemáticas ====================
float seno = sin(3.14 / 2)
float raiz = sqrt(16)
float logaritmo = log(100)

// ==================== TESTE 7: Exceções ====================
try
    float resultado = 10.0 / 0.0
catch (ArithmeticError e)
    print("Divisão por zero!")
finally
    print("Cleanup")

// ==================== TESTE 8: Números em Diferentes Bases ====================
int decimal = 42
float cientifico = 1.5e10
float cientifico_neg = 2.3e-5
complex imag_puro = 7i
complex completo = 2.5+3.7i
```

### Como Testar

```bash
# Execute o teste completo
./lexer test_suite.malf > saida.txt

# Verifique a saída
cat saida.txt

# Ou use diff para comparar com saída esperada
diff saida.txt saida_esperada.txt
```

### Casos de Teste Específicos

#### Teste de Erros Léxicos

```python
int x = 42
char c = 'ab'  // ERRO: char com mais de um caractere
float f = 3..14  // ERRO: dois pontos seguidos
$invalid  // ERRO: caractere $ inválido
```

**Saída esperada:**

```
ERRO LÉXICO: Caractere inválido ' na linha 4, coluna 1
```

#### Teste de Indentação Complexa

```python
if (a > 0)
    if (b > 0)
        print("ambos positivos")
    else
        print("a positivo, b não")
else
    print("a não positivo")
```

**Sequência de INDENT/DEDENT:**

```
IF, LPAREN, ..., NEWLINE
INDENT           ← Nível 1
IF, LPAREN, ..., NEWLINE
INDENT           ← Nível 2
PRINT, ...
DEDENT           ← Volta para nível 1
ELSE, NEWLINE
INDENT           ← Nível 2 novamente
PRINT, ...
DEDENT           ← Volta para nível 1
DEDENT           ← Volta para nível 0
ELSE, NEWLINE
INDENT           ← Nível 1
PRINT, ...
DEDENT           ← Volta para nível 0
```

---

## 📖 Referências

### Livros

1. **Sebesta, Robert W.** *Concepts of Programming Languages*, 11ª edição.
    - Capítulo 3: Describing Syntax and Semantics
    - Capítulo 4: Lexical and Syntax Analysis

2. **Appel, Andrew W.** *Modern Compiler Implementation in C* (Livro do Tigre).
    - Capítulo 2: Lexical Analysis

3. **Aho, Sethi, Ullman.** *Compilers: Principles, Techniques, and Tools* (Livro do Dragão).
    - Capítulo 3: Lexical Analysis

4. **Slonneger & Kurtz.** *Formal Syntax and Semantics of Programming Languages*.
    - Capítulo 1: Specifying Syntax

### Ferramentas

- **Flex:** https://github.com/westes/flex
- **GNU Flex Manual:** https://westes.github.io/flex/manual/

---

## 🔍Tabela Completa de Tokens

| Token | Lexema(s) | Categoria |
|-------|-----------|-----------|
| `DEF` | def | Palavra-chave |
| `END` | end | Palavra-chave |
| `FUN` | fun | Palavra-chave |
| `IF` | if | Palavra-chave |
| `ELIF` | elif | Palavra-chave |
| `ELSE` | else | Palavra-chave |
| `WHILE` | while | Palavra-chave |
| `FOR` | for | Palavra-chave |
| `IN` | in | Palavra-chave |
| `RETURN` | return | Palavra-chave |
| `BREAK` | break | Palavra-chave |
| `CONTINUE` | continue | Palavra-chave |
| `TRY` | try | Palavra-chave |
| `CATCH` | catch | Palavra-chave |
| `FINALLY` | finally | Palavra-chave |
| `IMPORT` | import | Palavra-chave |
| `CONST` | const | Palavra-chave |
| `VAR` | var | Palavra-chave |
| `THIS` | this | Palavra-chave |
| `NEW` | new | Palavra-chave |
| `INT_TYPE` | int | Tipo primitivo |
| `FLOAT_TYPE` | float | Tipo primitivo |
| `BOOL_TYPE` | bool | Tipo primitivo |
| `COMPLEX_TYPE` | complex | Tipo primitivo |
| `CHAR_TYPE` | char | Tipo primitivo |
| `STRING_TYPE` | string | Tipo primitivo |
| `VOID_TYPE` | void | Tipo primitivo |
| `MATRIX_TYPE` | matrix | Tipo composto |
| `SET_TYPE` | set | Tipo composto |
| `GRAPH_TYPE` | graph | Tipo composto |
| `TRUE` | true | Literal booleano |
| `FALSE` | false | Literal booleano |
| `NULL` | null | Literal especial |
| `AND` | and | Operador lógico |
| `OR` | or | Operador lógico |
| `NOT` | not | Operador lógico |
| `PLUS` | + | Operador aritmético |
| `MINUS` | - | Operador aritmético |
| `STAR` | * | Operador aritmético |
| `SLASH` | / | Operador aritmético |
| `FLOOR_DIV` | // | Operador aritmético |
| `MOD` | % | Operador aritmético |
| `POWER` | ^ | Operador aritmético |
| `MATMUL` | @ | Operador matricial |
| `ASSIGN` | = | Operador de atribuição |
| `PLUS_ASSIGN` | += | Operador de atribuição |
| `MINUS_ASSIGN` | -= | Operador de atribuição |
| `STAR_ASSIGN` | *= | Operador de atribuição |
| `SLASH_ASSIGN` | /= | Operador de atribuição |
| `MOD_ASSIGN` | %= | Operador de atribuição |
| `INCREMENT` | ++ | Operador unário |
| `DECREMENT` | -- | Operador unário |
| `EQUAL` | == | Operador relacional |
| `NOT_EQUAL` | != | Operador relacional |
| `LESS` | < | Operador relacional |
| `GREATER` | > | Operador relacional |
| `LESS_EQUAL` | <= | Operador relacional |
| `GREATER_EQUAL` | >= | Operador relacional |
| `LOGICAL_AND` | && | Operador lógico |
| `LOGICAL_OR` | \|\| | Operador lógico |
| `LOGICAL_NOT` | ! | Operador lógico |
| `LPAREN` | ( | Delimitador |
| `RPAREN` | ) | Delimitador |
| `LBRACKET` | [ | Delimitador |
| `RBRACKET` | ] | Delimitador |
| `LBRACE` | { | Delimitador |
| `RBRACE` | } | Delimitador |
| `COMMA` | , | Delimitador |
| `SEMICOLON` | ; | Delimitador |
| `COLON` | : | Delimitador |
| `DOT` | . | Delimitador |
| `IDENTIFIER` | [a-zA-Z][a-zA-Z0-9_]* | Identificador |
| `INT_LITERAL` | [0-9]+ | Literal numérico |
| `FLOAT_LITERAL` | [0-9]+\.[0-9]+ | Literal numérico |
| `COMPLEX_LITERAL` | [0-9]+[+-][0-9]+i | Literal numérico |
| `STRING_LITERAL` | "..." | Literal textual |
| `CHAR_LITERAL` | '.' | Literal textual |
| `INDENT` | (aumento de indentação) | Estrutural |
| `DEDENT` | (diminuição de indentação) | Estrutural |
| `NEWLINE` | \n | Estrutural |

---

## 🎓Glossário

- **ER (Expressão Regular):** Notação para descrever padrões de texto
- **NFA:** Autômato Finito Não-Determinístico
- **DFA:** Autômato Finito Determinístico
- **Flex:** Ferramenta geradora de analisadores léxicos
- **yytext:** Variável Flex que contém o lexema atual
- **yyleng:** Variável Flex com o tamanho do lexema atual
- **yyin:** Stream de entrada do Flex
- **yylex():** Função principal do analisador gerado pelo Flex

---
