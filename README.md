# JavaLexerForC

Analizador léxico (*scanner*) escrito en Java para un subconjunto del lenguaje **C**.
Lee un archivo fuente `.c` carácter por carácter y muestra en consola cada **token** que reconoce, con su categoría y su lexema.

Proyecto académico de la asignatura **Compiladores**, Universidad del Magdalena (UNIMAG), periodo **2025-2**.

## Categorías de tokens reconocidas

| Categoría | Token(s) que imprime | Ejemplos |
|---|---|---|
| Palabras reservadas | El nombre de la palabra en mayúsculas (`INT`, `RETURN`, `WHILE`, `FLOAT`, …) | `int`, `return`, `while` |
| Palabras con nombre especial | `MAIN`, `WRITE`, `READ` | `main`, `printf`, `scanf` |
| Directivas de preprocesador (como palabras) | `INCLUDE`, `DEFINE`, `IFDEF`, … | `include`, `define` |
| Identificadores | `ID` | `a`, `contador`, `_tmp1` |
| Números enteros | `INT_NUM` | `0`, `42` |
| Números con punto decimal | `FLOAT_NUM` | `3.14`, `2.` |
| Cadenas | `STRING_LITERAL` | `"hola"` |
| Caracteres | `CHAR_LITERAL` | `'a'`, `'\n'` |
| Delimitadores | `LBRACE`, `RBRACE`, `LBRACKET`, `RBRACKET`, `LPAREN`, `RPAREN`, `SEMI`, `COMMA`, `DOT` | `{ } [ ] ( ) ; , .` |
| Aritméticos | `PLUS`, `MINUS`, `MUL_OP`, `DIV_OP`, `PERCENT`, `INC_OP`, `DEC_OP` | `+ - * / % ++ --` |
| Lógicos | `AND`, `OR`, `NOT` | `&& \|\| !` |
| A nivel de bits | `BIT_AND`, `BIT_OR`, `BIT_XOR`, `BIT_NOT`, `SHL_OP`, `SHR_OP` | `& \| ^ ~ << >>` |
| Relacionales | `GT`, `GEQ`, `LT`, `LEQ`, `EQ`, `NEQ` | `> >= < <= == !=` |
| Asignación | `ASSIGN` | `=` |
| Otros símbolos | `ARROW`, `HASH` | `-> #` |

Además:

- Los **espacios en blanco** y los **comentarios** (`// ...` y `/* ... */`) se descartan.
- Cualquier carácter que no encaje en las categorías anteriores se informa como `Token desconocido: 'x'` y el análisis continúa.

Las palabras reservadas son las 32 de C89 (`auto`, `break`, `case`, …, `while`), más las directivas `define`, `elif`, `endif`, `error`, `ifdef`, `ifndef`, `include`, `message`, `undef`, y los nombres `main`, `printf` y `scanf`.

## Ejemplo

Entrada ([src/entrada.c](src/entrada.c)):

```c
int main() {
 int a;
 int b;
 a = b + 1;
 return 0;
 }
```

Salida real del programa:

```text
=== ANALIZADOR LÉXICO ===
Leyendo archivo ✓
Analizando tokens....... ✓

--- TOKENS DETECTADOS ---

Token: INT "int"
Token: MAIN "main"
Token: LPAREN "("
Token: RPAREN ")"
Token: LBRACE "{"
Token: INT "int"
Token: ID "a"
Token: SEMI ";"
Token: INT "int"
Token: ID "b"
Token: SEMI ";"
Token: ID "a"
Token: ASSIGN "="
Token: ID "b"
Token: PLUS "+"
Token: INT_NUM "1"
Token: SEMI ";"
Token: RETURN "return"
Token: INT_NUM "0"
Token: SEMI ";"
Token: RBRACE "}"

--- FIN DEL ANÁLISIS ---
```

> Antes de mostrar los tokens, el programa muestra dos animaciones de carga en consola que tardan unos 5 segundos en total.

## Requisitos

- JDK 8 o superior (probado con JDK 21).

## Compilar y ejecutar desde la terminal

Desde la raíz del repositorio:

```bash
javac -encoding UTF-8 -d out src/Main.java src/Scanner_Lexer/*.java
java -cp out Main
```

El programa siempre lee `src/entrada.c`, con una ruta relativa al directorio desde el que se ejecuta, así que debe lanzarse desde la raíz del repositorio. Para analizar otro código, edita ese archivo.

En Windows, si los acentos o el símbolo ✓ se ven mal en la consola, ejecuta `chcp 65001` antes, o, con JDK 19 o superior, usa `java -Dstdout.encoding=UTF-8 -cp out Main`.

## Estructura del proyecto

```text
JavaLexerForC/
├── src/
│   ├── Main.java                 # Punto de entrada: abre src/entrada.c y llama al lexer
│   ├── entrada.c                 # Programa C de ejemplo que se analiza
│   └── Scanner_Lexer/
│       ├── Lexer.java            # Escáner: recorre el archivo y emite los tokens
│       └── TokenMapper.java      # Nombres de token para las palabras reservadas
└── README.md
```

## Cómo funciona

`Lexer.scan` lee el archivo con un `BufferedReader`, un carácter a la vez, y decide según el primer carácter:

1. **Letra o `_`**: acumula letras, dígitos y `_`. Si el lexema está en el conjunto de palabras reservadas, `TokenMapper` le da nombre; si no, es un `ID`.
2. **Dígito**: acumula dígitos y como máximo un punto. Con punto es `FLOAT_NUM`; sin punto, `INT_NUM`.
3. **`"` o `'`**: lee hasta la comilla de cierre, respetando escapes con `\`.
4. **Cualquier otro carácter**: mira un carácter adelante (`mark`/`reset`) para detectar comentarios y operadores de dos caracteres (`==`, `<=`, `&&`, `->`, …). Si no hay coincidencia doble, prueba con el símbolo simple.

## Limitaciones

Es un lexer didáctico y tiene limitaciones conocidas:

- **Archivo de entrada fijo**: la ruta `src/entrada.c` está escrita en el código; no se aceptan argumentos por línea de comandos.
- **Solo imprime**: los tokens no se guardan en una lista ni se devuelven para una etapa posterior (por ejemplo, un parser).
- **Sin posición**: no se informa la línea ni la columna de cada token ni de los errores.
- **Operadores que faltan**: no reconoce las asignaciones compuestas (`+=`, `-=`, `*=`, …), que salen como dos tokens (`PLUS` y `ASSIGN`), ni `<<=`, `>>=` o `...`. El operador ternario (`?`, `:`) sale como token desconocido.
- **Números limitados**: no hay hexadecimales, octales, exponentes (`1e5`) ni sufijos (`10L`, `2.0f`). `.5` se separa en `DOT` + `INT_NUM`, `1.2.3` se divide en varios tokens, y `12abc` da `INT_NUM` + `ID` en vez de un error.
- **Preprocesador como texto normal**: `#include <stdio.h>` se parte en `HASH`, `INCLUDE`, `LT`, `ID`, `DOT`, `ID`, `GT`; no se trata como una directiva completa.
- **Palabras reservadas que no lo son en C**: `main`, `printf`, `scanf` y los nombres de directivas (`include`, `define`, …) se tratan como reservadas en cualquier contexto, así que no pueden usarse como identificadores.
- **Errores léxicos no detectados**: una cadena o un comentario `/* ...` sin cerrar se consume hasta el final del archivo sin avisar.
- **Identificadores Unicode**: se aceptan letras no ASCII (por ejemplo `año`), que no son válidas en C estándar.
- **Animaciones**: la salida tarda unos 5 segundos por las animaciones de carga de `Main`.

## Contexto académico

Desarrollado como trabajo de la asignatura **Compiladores**, Universidad del Magdalena (UNIMAG), Santa Marta, Colombia, periodo académico **2025-2**.

## Autor

**Robert González**
