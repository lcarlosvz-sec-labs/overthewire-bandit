# Nivel 9 → Nivel 10

## Objetivo
Extraer las cadenas de texto legibles contenidas en `data.txt` y localizar la línea marcada con `===` donde se encuentra la contraseña para el usuario `bandit10`.

## Conceptos aplicados
- Extracción de cadenas ASCII/imprimibles desde archivos mixtos o binarios con `strings`.
- Filtrado selectivo de líneas con `grep` mediante tuberías (`|`).
- Reducción de ruido al inspeccionar archivos extensos sin depender de lectura manual.

## Proceso de resolución

1. **Conexión y extracción de cadenas legibles:**
   Tras iniciar sesión como `bandit9`, se analiza `data.txt` con `strings` para descartar bytes no imprimibles y se encadena la salida hacia `grep "==="` para aislar únicamente las líneas con el separador esperado:
   ```bash
   strings data.txt | grep "==="
   ```
   *Resultado:* Se muestran varias líneas decoradas con `=` y, al final, la entrada que contiene la credencial (`********`, contraseña censurada).

## Lección de seguridad
En análisis forense, ingeniería inversa y auditoría de software, los secretos o comentarios olvidados dentro de archivos o binarios suelen aflorar con utilidades básicas como `strings`. A nivel defensivo, no se deben incrustar contraseñas, tokens ni claves en archivos distribuidos o repositorios, incluso si parecen "ocultas" entre datos basura.
