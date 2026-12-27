# Nivel 7 → Nivel 8

## Objetivo
Localizar y extraer la contraseña para el usuario `bandit8` dentro del archivo `data.txt`, buscando la línea asociada a la palabra clave `millionth`.

## Conceptos aplicados
- Búsqueda de patrones de texto en archivos grandes mediante `grep`.
- Filtrado rápido de credenciales o datos relevantes sin necesidad de inspeccionar el archivo línea por línea.

## Proceso de resolución

1. **Conexión y búsqueda dirigida:**
   Tras iniciar sesión como `bandit7`, se utiliza `grep` sobre `data.txt` para filtrar la entrada vinculada a `millionth`:
   ```bash
   grep "millionth" data.txt
   ```
   *Resultado:* Se obtiene la línea `millionth       ********` *(contraseña censurada)*.

## Lección de seguridad
En análisis de logs, respuesta a incidentes y auditorías, `grep` permite aislar indicadores o secretos en archivos extensos de forma eficiente. En el plano defensivo, almacenar credenciales en archivos de texto plano (incluso mezcladas con datasets o logs) expone información sensible ante cualquier lectura no autorizada.
