# Implementación de AFD

## Descripción

Se implementó un **Autómata Finito Determinista (AFD)** que reconoce los siguientes patrones definidos por expresiones regulares:

* `+=`  → **SUMA**
* `++`  → **INCREMENTO**
* `[A-Z][a-z0-9]*` → **ID**

El autómata analiza una entrada desde un archivo de texto y clasifica cada token leído.
Si un token no pertenece al lenguaje definido, se muestra **NO ACEPTA**.

---

## Funcionamiento

1. El programa lee los tokens desde un archivo llamado `entrada.txt`.
2. Cada token es procesado carácter por carácter simulando las transiciones del AFD.
3. Para cada token se imprime su resultado en pantalla en el formato:

```
token : TIPO
```

Donde `TIPO` puede ser:

* `SUMA`
* `INCREMENTO`
* `ID`
* `NO ACEPTA`

---

## Estructura del Proyecto

El archivo `.zip` subido al repositorio incluye:

* `AFD.py` → Implementación del AFD en **Python**
* `afd.c` → Implementación del AFD en **C**
* `entrada.txt` → Archivo de entrada

---
