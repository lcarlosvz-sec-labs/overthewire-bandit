# Nivel 2 → Nivel 3

## Objetivo

Conectarse al servidor remoto del wargame mediante SSH como `bandit2` y leer un archivo cuyo nombre contiene espacios y guiones iniciales (`--spaces in this filename--`) para obtener la contraseña de `bandit3`.

## Conceptos aplicados

* Conexión remota segura por **SSH** especificando el usuario `bandit2` y el puerto no estándar (`-p 2220`).
* Manejo de nombres de archivo con **espacios en blanco**, los cuales Bash interpreta como separadores de argumentos si no se delimitan.
* Uso de comillas dobles (`""`) combinadas con rutas relativas (`./`) para evitar que los espacios dividan el nombre del archivo o que los guiones iniciales (`--`) sean tratados como opciones de comando.

## Proceso de resolución

1. **Conexión al servidor:**
   Se inicia sesión en el entorno del reto utilizando el usuario `bandit2`, el puerto `2220` y la contraseña obtenida en el nivel anterior:

   ```bash
   ssh bandit2@bandit.labs.overthewire.org -p 2220
   ```

2. **Enumeración del directorio:**
   Una vez dentro de la sesión remota (`bandit2@bandit:~$`), se listan los elementos del directorio actual:

   ```bash
   ls
   ```

   *Resultado:* Se identifica un archivo llamado `--spaces in this filename--`.

3. **Extracción de la credencial:**
   Al intentar leerlo únicamente con ruta relativa (`cat ./--spaces in this filename--`), la shell interpreta cada palabra separada por espacios como un archivo distinto y devuelve errores de archivo no encontrado. Para pasarlo como un único argumento válido, se encierra la ruta completa entre comillas dobles:

   ```bash
   cat "./--spaces in this filename--"
   ```

   *Resultado:* `********` *(contraseña censurada)*

## Lección de seguridad

En entornos Linux/Unix, los espacios en blanco funcionan como delimitadores de argumentos en la línea de comandos. No entrecomillar adecuadamente rutas o nombres de archivo que contienen espacios (especialmente en scripts de automatización) puede provocar fallos de ejecución o vulnerabilidades de inyección de argumentos.
