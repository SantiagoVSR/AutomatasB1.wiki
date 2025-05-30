## ¿Cómo funciona el código?

El analizador léxico lee el archivo línea por línea y procesa cada carácter usando un autómata finito.  
A medida que identifica tokens válidos (como palabras reservadas, números o símbolos), los clasifica y muestra un mensaje de éxito ✅ o error ❌.  
Se basa en transiciones definidas por estados y símbolos para validar la estructura léxica del lenguaje.

#  Definición del Lenguaje Reconocido por el Autómata

Este documento describe el lenguaje que reconoce el analizador léxico implementado mediante un autómata programado en Python. Está diseñado para interpretar una sintaxis básica de tipo imperativo con elementos comunes a lenguajes como Java, C o Python.

* Declaraciones de variables (int, string, double, boolean)

* Asignaciones de valores

* Expresiones aritméticas y lógicas

* Condicionales (if, else)

* Bucles (for, while, list)

* Impresión de texto (texto.imp)

* Comentarios de línea (//)

* Uso de símbolos y operadores comunes (=, +, -, *, ==, !=, ||, etc.)
##  Estructura General de un Programa

Un programa válido puede contener:

- Declaración de variables
- Asignaciones y expresiones
- Condicionales (`if`, `else`)
- Bucles (`for`, `while`, `list`)
- Instrucciones de impresión (`texto.imp`)
- Comentarios de una línea (`//`)
- Uso de operadores lógicos, aritméticos y relacionales

### Ejemplo simple

```txt
int edad;
edad = 25;
if edad > 18
  texto.imp "Mayor de edad";
else
  texto.imp "Menor de edad";
// Fin del programa
```

## ⚙️ Instrucciones que reconoce el lenguaje

| Categoría                 | Instrucciones / Tokens reconocidos                       | Descripción                                               |
|---------------------------|-----------------------------------------------------------|-----------------------------------------------------------|
| **Declaración de variables** | `int`, `string`, `double`, `boolean`                    | Define variables de distintos tipos                       |
| **Condicionales**         | `if`, `else`                                              | Control de flujo condicional                              |
| **Bucles / Repetitivas**  | `for`, `while`, `list`                                    | Iteraciones o repeticiones                                |
| **Impresión**             | `texto.imp`                                               | Imprime texto o valores en consola                        |
| **Operadores lógicos**    | `and`, `or`, `not`, `&&`, `||`, `!`                       | Operaciones lógicas con valores booleanos                 |
| **Operadores relacionales**| `==`, `!=`, `>`, `<`, `>=`, `<=`                          | Comparaciones entre valores                               |
| **Operadores aritméticos**| `+`, `-`, `*`, `/`                                        | Operaciones matemáticas básicas                           |
| **Asignación**            | `=`                                                       | Asignación de valores a variables                         |
| **Símbolos especiales**   | `;`, `,`, `.`, `:`, `(`, `)`, `[`, `]`, `{`, `}`           | Separadores, agrupadores y delimitadores de sintaxis      |
| **Comentarios**           | `//`                                                      | Comentarios de una sola línea                             |
| **Cadenas de texto**      | `"Texto entre comillas"`                                  | Texto que puede ser impreso o almacenado (versión básica) |

