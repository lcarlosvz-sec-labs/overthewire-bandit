# Nivel 4 → Nivel 5

## Objetivo
Localizar e inspeccionar el único archivo legible por humanos (`ASCII text`) dentro del directorio `inhere`, donde se encuentra almacenada la contraseña para el usuario `bandit5`.

## Conceptos aplicados
- Inspección de tipos de archivo mediante números mágicos (*magic bytes*) con el comando `file`.
- Manejo de rutas relativas (`./`) para evitar que los nombres de archivo que comienzan con guion (`-`) sean interpretados como opciones o banderas por los comandos de Bash.
- Uso de comodines (*wildcards*) para analizar múltiples archivos simultáneamente.

## Proceso de resolución

1. **Conexión y exploración inicial:**
   Tras iniciar sesión como `bandit4`, se inspecciona el directorio personal y se accede a `inhere`:
   ```bash
   ssh bandit4@bandit.labs.overthewire.org -p 2220
   ls
   cd inhere
   ```

2. **Enumeración de archivos:**
   Se listan los archivos dentro de `inhere` con sus permisos y tamaños:
   ```bash
   ls -la
   ```
   *Resultado:* Se observan 10 archivos nombrados desde `-file00` hasta `-file09`, todos con un tamaño idéntico de `33` bytes.

3. **Identificación del tipo de archivo:**
   Dado que todos empiezan con `-` y la mayoría contienen datos binarios no imprimibles, se utiliza `file` junto con el prefijo `./*` para determinar el formato real de cada archivo sin que Bash confunda los nombres con argumentos:
   ```bash
   file ./*
   ```
   *Resultado:* Nueve archivos aparecen clasificados como `data`, mientras que únicamente `./-file07` figura como `ASCII text`.

4. **Extracción de la credencial:**
   Se lee el contenido del archivo de texto identificado utilizando su ruta relativa:
   ```bash
   cat ./-file07
   ```
   *Resultado:* `********` *(contraseña censurada)*

## Lección de seguridad
En análisis forense y auditoría de sistemas, la extensión o el nombre de un archivo no garantiza su contenido real; herramientas como `file` permiten identificar rápidamente archivos de texto, binarios o ejecutables ocultos entre grandes volúmenes de datos. Asimismo, validar rutas explícitas (`./`) previene la inyección de argumentos (*Argument Injection*) cuando se procesan nombres de archivo no confiables mediante *wildcards* en scripts de Bash.
