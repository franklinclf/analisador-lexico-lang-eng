# 📖 Tutorial Completo: Análise Léxica do Zero

## Sumário

1. [Introdução: O Que é um Compilador?](#introdução-o-que-é-um-compilador)
2. [Por Que Análise Léxica?](#por-que-análise-léxica)
3. [Expressões Regulares: A Base de Tudo](#expressões-regulares-a-base-de-tudo)
4. [Autômatos Finitos: Máquinas de Reconhecimento](#autômatos-finitos-máquinas-de-reconhecimento)
5. [De ER para NFA para DFA](#de-er-para-nfa-para-dfa)
6. [Implementando com Flex](#implementando-com-flex)
7. [Exercícios Resolvidos](#exercícios-resolvidos)
8. [Debugging e Solução de Problemas](#debugging-e-solução-de-problemas)

---

## Introdução: O Que é um Compilador?

### A Jornada do Código-Fonte

Quando você escreve um programa, ele passa por várias etapas até virar um executável:

```
┌─────────────────────────┐
│  Código-fonte (.c)      │  ← Você escreve isso
│  "int x = 42;"          │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│  ANÁLISE LÉXICA         │  ← ESTAMOS AQUI!
│  Quebra em tokens       │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│  ANÁLISE SINTÁTICA      │  ← Próxima fase
│  Verifica gramática     │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│  ANÁLISE SEMÂNTICA      │
│  Verifica tipos, etc    │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│  GERAÇÃO DE CÓDIGO      │
│  Produz executável      │
└─────────────────────────┘
```

### Analogia: Aprendendo um Idioma

Imagine que você está aprendendo português:

1. **Análise Léxica** = Reconhecer **palavras** individuais
    - "O", "gato", "pulou", "."

2. **Análise Sintática** = Entender a **estrutura** da frase
    - Sujeito + Verbo + Complemento

3. **Análise Semântica** = Compreender o **significado**
    - "Gato pulou" faz sentido, "Pulou gato o" não faz

---

## Por Que Análise Léxica?

### Problema: Caracteres são Difíceis de Processar

**Sem análise léxica:**

```c
// O parser teria que processar isso:
'i', 'n', 't', ' ', 'x', ' ', '=', ' ', '4', '2', ';'
```

**Com análise léxica:**

```c
// O parser recebe isso (muito mais simples!):
[INT_TYPE, IDENTIFIER("x"), EQUALS, NUMBER(42), SEMICOLON]
```

### Vantagens

1. **Simplicidade**: Parser não precisa se preocupar com whitespace
2. **Eficiência**: Reconhecimento de padrões otimizado
3. **Modularidade**: Separação de responsabilidades
4. **Reutilização**: Mesmo lexer pode ser usado com diferentes parsers

---

## Expressões Regulares: A Base de Tudo

### O Que São?

Expressões regulares (ER) são **padrões** que descrevem conjuntos de strings.

**Exemplo:** A ER `a*b` descreve:

```
"b"      ← 0 'a's, seguido de 'b'
"ab"     ← 1 'a', seguido de 'b'
"aab"    ← 2 'a's, seguido de 'b'
"aaab"   ← 3 'a's, seguido de 'b'
...
```

### Operadores Básicos

#### 1. Concatenação (implícita)

```
ER:   ab
Casa: "ab"
Não:  "a", "b", "ba"
```

#### 2. Alternação (|)

```
ER:   a|b
Casa: "a" OU "b"
Não:  "ab", "ba"
```

#### 3. Estrela de Kleene (*)

```
ER:   a*
Casa: "", "a", "aa", "aaa", ...  (ZERO ou mais)
```

#### 4. Mais (+)

```
ER:   a+
Casa: "a", "aa", "aaa", ...  (UM ou mais)
Não:  ""  (precisa pelo menos um!)
```

#### 5. Opcional (?)

```
ER:   a?
Casa: "" OU "a"  (ZERO ou UM)
```

#### 6. Classes de Caracteres ([])

```
ER:   [0-9]
Casa: "0", "1", "2", ..., "9"

ER:   [a-zA-Z]
Casa: Qualquer letra maiúscula ou minúscula

ER:   [^0-9]
Casa: Qualquer coisa EXCETO dígitos
```

### Exercícios Práticos

**Exercício 1:** Escreva uma ER para números inteiros positivos.

<details>
<summary>Ver solução</summary>

```
ER: [0-9]+

Explicação:
- [0-9]  = um dígito
- +      = um ou mais dígitos

Casa: "42", "123", "7"
Não:  "abc", "", "-5"
```

</details>

**Exercício 2:** Escreva uma ER para números float (ex: 3.14, 0.5).

<details>
<summary>Ver solução</summary>

```
ER: [0-9]+\.[0-9]+

Explicação:
- [0-9]+  = uma ou mais dígitos (parte inteira)
- \.      = ponto literal (escapado)
- [0-9]+  = uma ou mais dígitos (parte decimal)

Casa: "3.14", "0.5", "123.456"
Não:  "3", ".5", "3."
```

</details>

**Exercício 3:** Escreva uma ER para identificadores (variáveis) que começam com letra e podem ter letras, dígitos ou
underscore.

<details>
<summary>Ver solução</summary>

```
ER: [a-zA-Z][a-zA-Z0-9_]*

Explicação:
- [a-zA-Z]        = primeira letra (obrigatória)
- [a-zA-Z0-9_]*   = zero ou mais letras, dígitos ou _

Casa: "x", "contador", "valor_total", "var123"
Não:  "123abc", "_privado", ""
```

</details>

### ERs para Nossa Linguagem

```regex
// Identificadores
[a-zA-Z][a-zA-Z0-9_]*

// Inteiros
[0-9]+

// Float
[0-9]+\.[0-9]+([eE][+-]?[0-9]+)?

// Complexos
[0-9]+[+-][0-9]+i

// Strings
"([^"\\]|\\.)*"

// Comentários de linha
//.*

// Comentários de bloco
/\*([^*]|\*+[^*/])*\*+/
```

---

## Autômatos Finitos: Máquinas de Reconhecimento

### O Que é um Autômato?

Um **autômato finito** é uma máquina abstrata que:

- Lê uma string caractere por caractere
- Muda de **estado** baseado no que lê
- Aceita ou rejeita a string no final

**Analogia:** É como um labirinto com regras:

- Você começa em uma sala (estado inicial)
- Cada porta tem uma letra (transição)
- Você só pode passar se ler aquela letra
- Algumas salas são "saídas" (estados finais)

### Componentes de um Autômato

1. **Estados** (círculos): Situações da máquina
2. **Transições** (setas): Como mudar de estado
3. **Estado Inicial** (seta entrando): Onde começa
4. **Estados Finais** (círculo duplo): Onde aceita

### Exemplo Visual: ER `ab|ba`

```
      a        b
 ──→ ● ──→ ● ──→ ((●))
      │
      └─ b → ● ─ a → ((●))
```

**Leitura:**

1. Começa no primeiro estado
2. Se lê 'a', vai para cima e depois 'b' → aceita
3. Se lê 'b', vai para baixo e depois 'a' → aceita
4. Qualquer outra sequência → rejeita

### NFA vs DFA

#### NFA (Não-Determinístico)

**Características:**

- Pode ter múltiplas transições para o mesmo símbolo
- Pode ter transições ε (sem consumir entrada)
- Pode "adivinhar" o caminho certo

**Vantagem:** Mais fácil de desenhar e entender  
**Desvantagem:** Difícil de implementar eficientemente

**Exemplo:** ER `a*b`

```
    ε      a      ε      b
 ──→ ● ──→ ● ←─── ● ──→ ((●))
      │           ↑
      └─────ε─────┘
```

#### DFA (Determinístico)

**Características:**

- Para cada estado e símbolo, **exatamente uma** transição
- Sem transições ε
- Sem ambiguidade

**Vantagem:** Fácil de implementar (O(n))  
**Desvantagem:** Pode ter muitos estados

**Exemplo:** ER `a*b` (convertido)

```
      a        b
 ──→ (●) ←─── ((●))
```

### Implementação de um DFA em C

```c
int estado = 0; // Estado inicial

for (int i = 0; input[i] != '\0'; i++) {
    char c = input[i];
    
    switch (estado) {
        case 0:
            if (c == 'a') estado = 0;
            else if (c == 'b') estado = 1;
            else return REJECT;
            break;
        case 1:
            return REJECT; // Estado final, não aceita mais
    }
}

if (estado == 1) return ACCEPT;
else return REJECT;
```

---

## De ER para NFA para DFA

### Passo 1: ER → NFA (Algoritmo de Thompson)

**Regras básicas:**

1. **Símbolo individual (a):**

```
    a
● ──→ ((●))
```

2. **Concatenação (ab):**

```
    a        b
● ──→ ● ──→ ((●))
```

3. **Alternação (a|b):**

```
       ε    a    ε
    ┌─────→ ● ──────┐
● ──┤              ├──→ ((●))
    └─────→ ● ──────┘
       ε    b    ε
```

4. **Estrela de Kleene (a*):**

```
       ε
    ┌─────────┐
    ↓         │
    ●    a    │
● ──┼──→ ● ──┤──→ ((●))
    └────ε────────→
```

### Passo 2: NFA → DFA (Construção de Subconjuntos)

**Algoritmo:**

1. **Estado inicial do DFA** = ε-closure(q0) do NFA
2. Para cada novo estado S do DFA:
    - Para cada símbolo a:
        - T = ε-closure(move(S, a))
        - Adicione T como novo estado
3. Continue até não haver novos estados

**Exemplo prático:** Converter NFA de `b*(ab|ba)b*` para DFA

**NFA original:**

```
Estados: 1,2,3,4,5,6,7,8,9,10
Transições:
  1 --b--> 1
  1 --ε--> 2
  2 --ε--> 3,5
  3 --a--> 4
  4 --b--> 6
  5 --b--> 7
  7 --a--> 6
  6 --ε--> 8
  8 --b--> 9
  9 --b--> 9
  8 --ε--> 10 (final)
```

**Passo a passo:**

```
Estado s1 (inicial):
  = ε-closure(1) = {1, 2, 3, 5}
  
  Transição 'a':
    move({1,2,3,5}, a) = {4}
    ε-closure({4}) = {4}
    → s2 = {4}
  
  Transição 'b':
    move({1,2,3,5}, b) = {1, 7}
    ε-closure({1,7}) = {1, 2, 3, 5, 6, 8, 10}
    → s3 = {1,2,3,5,6,8,10}

Estado s2:
  = {4}
  
  Transição 'a': ∅
  
  Transição 'b':
    move({4}, b) = {6}
    ε-closure({6}) = {6, 8, 10}
    → s4 = {6,8,10}

Estado s3:
  = {1,2,3,5,6,8,10}
  
  Transição 'a':
    move({1,2,3,5,6,8,10}, a) = {4}
    ε-closure({4}) = {4}
    → s2 = {4} (já existe!)
  
  Transição 'b':
    move({1,2,3,5,6,8,10}, b) = {1, 7, 9}
    ε-closure({1,7,9}) = {1,2,3,5,6,8,9,10}
    → s5 = {1,2,3,5,6,8,9,10}

... (continue até não haver novos estados)
```

**DFA resultante:**

```
Tabela de transições:

Estado    | a      | b
----------|--------|--------
s1 (ini)  | s2     | s3*
s2        | -      | s4*
s3*       | s2     | s5*
s4*       | -      | s6*
s5*       | s2     | s5*
s6*       | -      | s6*

* = estados finais (contêm estado final do NFA)
```

### Otimização: Minimização de DFA

Um DFA pode ter estados redundantes. Podemos **minimizá-lo**:

1. Separe estados em dois grupos: finais e não-finais
2. Para cada grupo, separe estados com transições diferentes
3. Continue até não poder separar mais
4. Cada grupo final vira um estado do DFA mínimo

---

## Implementando com Flex

### Estrutura de um Arquivo .l

```lex
%{
/* ================== SEÇÃO 1: DECLARAÇÕES C ================== */
#include <stdio.h>

int contador_tokens = 0;
%}

/* ================== SEÇÃO 2: DEFINIÇÕES ================== */
DIGIT    [0-9]
LETTER   [a-zA-Z]

%%
/* ================== SEÇÃO 3: REGRAS ================== */

{DIGIT}+        { printf("INTEGER: %s\n", yytext); }
{LETTER}+       { printf("WORD: %s\n", yytext); }
[ \t\n]+        { /* ignora whitespace */ }
.               { printf("UNKNOWN: %s\n", yytext); }

%%
/* ================== SEÇÃO 4: CÓDIGO AUXILIAR ================== */

int main() {
    yylex();
    return 0;
}

int yywrap() {
    return 1;
}
```

### Variáveis Especiais do Flex

| Variável | Tipo | Descrição |
|----------|------|-----------|
| `yytext` | `char*` | Lexema atual (string casada) |
| `yyleng` | `int` | Tamanho do lexema |
| `yyin` | `FILE*` | Arquivo de entrada |
| `yyout` | `FILE*` | Arquivo de saída |
| `yylineno` | `int` | Número da linha atual |

### Funções Especiais

| Função | Descrição |
|--------|-----------|
| `yylex()` | Função principal do scanner |
| `yywrap()` | Chamada no fim do arquivo (retorne 1 para terminar) |
| `yyrestart(FILE*)` | Reinicia com novo arquivo |
| `yymore()` | Adiciona próximo token ao atual |
| `yyless(n)` | Devolve caracteres ao buffer |

### Padrões Avançados

#### 1. Contexto Inicial (Start Conditions)

```lex
%x COMENTARIO

%%

"/*"            { BEGIN(COMENTARIO); }
<COMENTARIO>"*/" { BEGIN(INITIAL); }
<COMENTARIO>.   { /* ignora */ }
<COMENTARIO>\n  { /* ignora */ }
```

#### 2. Lookahead (/)

```lex
/* Casa "ab" apenas se seguido por "c" */
ab/c            { printf("ab antes de c\n"); }
```

#### 3. Prioridade de Regras

Flex escolhe:

1. **Mais longa** casa primeiro
2. **Primeira** regra em caso de empate

```lex
if              { return IF; }
[a-z]+          { return ID; }

/* "if" casa com IF, não com ID (mais específico) */
```

### Exemplo Completo: Mini Calculator Lexer

```lex
%{
#include <stdio.h>
#include <stdlib.h>

int line = 1;
%}

%%

[0-9]+          { printf("NUMBER(%s)\n", yytext); }
"+"             { printf("PLUS\n"); }
"-"             { printf("MINUS\n"); }
"*"             { printf("STAR\n"); }
"/"             { printf("SLASH\n"); }
"("             { printf("LPAREN\n"); }
")"             { printf("RPAREN\n"); }
[ \t]+          { /* ignora espaços */ }
\n              { line++; printf("NEWLINE\n"); }
.               { fprintf(stderr, "Erro linha %d: '%s'\n", line, yytext); }

%%

int main() {
    printf("Digite expressões (Ctrl+D para sair):\n");
    yylex();
    return 0;
}

int yywrap() { return 1; }
```

**Teste:**

```
Entrada: 3 + 4 * (2 - 1)

Saída:
NUMBER(3)
PLUS
NUMBER(4)
STAR
LPAREN
NUMBER(2)
MINUS
NUMBER(1)
RPAREN
```

---

## Exercícios Resolvidos

### Exercício 1: NFA para DFA

**Problema:** Converter o NFA para `b*(ab|ba)b*` em DFA.

**Solução:** (Já mostrado acima na seção "De ER para NFA para DFA")

### Exercício 2: Lexer para Números

**Problema:** Criar lexer que reconheça:

- Inteiros: `42`, `-10`
- Floats: `3.14`, `-0.5`
- Científicos: `1e10`, `2.5e-3`

**Solução:**

```lex
%{
#include <stdio.h>
%}

%%

-?[0-9]+                        { printf("INT: %s\n", yytext); }
-?[0-9]+\.[0-9]+                { printf("FLOAT: %s\n", yytext); }
-?[0-9]+(\.[0-9]+)?[eE][+-]?[0-9]+ { printf("SCI: %s\n", yytext); }
[ \t\n]+                        { /* ignora */ }
.                               { printf("ERRO: %s\n", yytext); }

%%

int main() { yylex(); return 0; }
int yywrap() { return 1; }
```

### Exercício 3: Contar Palavras

**Problema:** Criar lexer que conte palavras, linhas e caracteres.

**Solução:**

```lex
%{
#include <stdio.h>

int palavras = 0;
int linhas = 0;
int caracteres = 0;
%}

%%

[a-zA-Z]+       { palavras++; caracteres += yyleng; }
\n              { linhas++; caracteres++; }
.               { caracteres++; }

%%

int main() {
    yylex();
    printf("\nEstatísticas:\n");
    printf("Palavras:    %d\n", palavras);
    printf("Linhas:      %d\n", linhas);
    printf("Caracteres:  %d\n", caracteres);
    return 0;
}

int yywrap() { return 1; }
```

### Exercício 4: Remover Comentários

**Problema:** Lexer que remove comentários C (`/* */` e `//`).

**Solução:**

```lex
%{
#include <stdio.h>
%}

%x COMENTARIO_BLOCO

%%

"//".*                  { /* ignora comentário de linha */ }
"/*"                    { BEGIN(COMENTARIO_BLOCO); }
<COMENTARIO_BLOCO>"*/"  { BEGIN(INITIAL); }
<COMENTARIO_BLOCO>.     { /* ignora */ }
<COMENTARIO_BLOCO>\n    { /* ignora */ }
.                       { printf("%s", yytext); }
\n                      { printf("\n"); }

%%

int main() { yylex(); return 0; }
int yywrap() { return 1; }
```

---

## Debugging e Solução de Problemas

### Problemas Comuns

#### 1. "Undefined reference to yywrap"

**Causa:** Função `yywrap()` não definida.

**Solução 1:** Adicione ao final do arquivo .l:

```c
int yywrap() {
    return 1;
}
```

**Solução 2:** Compile com `-lfl`:

```bash
gcc lex.yy.c -o lexer -lfl
```

#### 2. "Conflicting rule"

**Causa:** Duas regras podem casar a mesma string.

**Exemplo:**

```lex
if          { return IF; }
[a-z]+      { return ID; }
```

**Solução:** Flex escolhe a **mais longa**. Isso está correto! `if` casa com IF, não ID.

#### 3. "Default rule can be matched"

**Causa:** Falta regra para alguns caracteres.

**Solução:** Adicione regra catch-all:

```lex
.   { fprintf(stderr, "Caractere inválido: %s\n", yytext); }
```

#### 4. Tokens não reconhecidos

**Problema:** Algumas strings não são reconhecidas.

**Debug:** Adicione verbose:

```lex
.   { 
    printf("DEBUG: char='%s' (ASCII=%d)\n", yytext, yytext[0]); 
}
```

#### 5. Espaços causando problemas

**Causa:** Esqueceu de ignorar whitespace.

**Solução:**

```lex
[ \t\r\n]+  { /* ignora */ }
```

### Técnicas de Debug

#### 1. Imprimir Todos os Tokens

```lex
%%

{PATTERN}   { 
    printf("TOKEN: %s, LEXEMA: '%s', LINHA: %d\n", 
           "TYPE", yytext, yylineno); 
}
```

#### 2. Rastrear Estado (para Start Conditions)

```c
#define DEBUG 1

#if DEBUG
#define TRACE(msg) printf("ESTADO: %s\n", msg)
#else
#define TRACE(msg)
#endif

%%

"/*"            { BEGIN(COMMENT); TRACE("Entrou em COMMENT"); }
```

#### 3. Verificar ERs com Ferramenta Online

Use: https://regex101.com/ para testar expressões regulares

#### 4. Gerar Código Verbose

```bash
flex -d lexer.l  # Modo debug
```

### Checklist de Verificação

- [ ] Todas as palavras-chave estão listadas?
- [ ] Identificadores têm padrão correto?
- [ ] Números (int, float, científico) reconhecidos?
- [ ] Strings com escape sequences (`\"`, `\n`)?
- [ ] Comentários ignorados corretamente?
- [ ] Whitespace tratado?
- [ ] Operadores (aritméticos, lógicos, relacionais)?
- [ ] Delimitadores (`(`, `)`, `{`, `}`, etc.)?
- [ ] Caracteres inválidos geram erro?
- [ ] Indentação tratada (se aplicável)?

---

## Resumo Final

### O Que Você Aprendeu

1. **Análise Léxica** transforma caracteres em tokens
2. **Expressões Regulares** descrevem padrões de texto
3. **NFA** e **DFA** são máquinas que reconhecem padrões
4. **Flex** automatiza a criação de lexers
5. Processo completo: ER → NFA → DFA → Código C

### Próximos Passos

1. **Análise Sintática**: Usar tokens para verificar gramática
2. **Análise Semântica**: Verificar tipos, escopos, etc.
3. **Geração de Código**: Produzir código intermediário/final

### Recursos Adicionais

- **Livros:**
    - Sebesta: Chapters 3-4
    - Appel (Tiger Book): Chapter 2
    - Aho (Dragon Book): Chapter 3

- **Online:**
    - Flex Manual: https://westes.github.io/flex/manual/
    - Regex Tester: https://regex101.com/
    - Visualizador de Autômatos: https://www.jflap.org/

---

**Boa sorte com seu compilador!** 🚀