# Nivel 8 → Nivel 9

## Objetivo
Localizar la única línea no repetida dentro de `data.txt`, donde se encuentra la contraseña para el usuario `bandit9`.

## Conceptos aplicados
- Ordenamiento previo de entradas con `sort` (requisito para detectar duplicados adyacentes).
- Filtrado de líneas únicas con `uniq -u` mediante tuberías (`|`).

## Proceso de resolución

1. **Conexión y filtrado de duplicados:**
   Tras iniciar sesión como `bandit8`, se ordena `data.txt` y se extrae la línea que aparece exactamente una vez:
   ```bash
   sort data.txt | uniq -u
   ```
   *Resultado:* `********` *(contraseña censurada)*

## Lección de seguridad
En análisis de logs y depuración, combinar `sort` y `uniq` permite aislar anomalías o registros atípicos en conjuntos de datos repetitivos. En defensa, los archivos con información sensible deben restringirse mediante permisos y ubicaciones seguras, no mezclarse con datos operativos.
