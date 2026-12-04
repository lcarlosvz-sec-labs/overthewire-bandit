# Nivel 1 → Nivel 2

## Objetivo
Conectarse al servidor remoto del wargame mediante SSH como `bandit1` y leer el archivo llamado `-` ubicado en el directorio personal para obtener la contraseña de `bandit2`.

## Conceptos aplicados
- Conexión remota segura por **SSH** especificando el usuario `bandit1` y el puerto no estándar (`-p 2220`).
- Manejo de nombres de archivo especiales (`-`), que la consola suele interpretar como entrada estándar (`stdin`) o inicio de una opción.
- Uso de rutas relativas explícitas (`./`) para referenciar archivos sin ambigüedades.

## Proceso de resolución

1. **Conexión al servidor:**
   Se inicia sesión en el entorno del reto utilizando el usuario `bandit1`, el puerto `2220` y la contraseña obtenida en el nivel anterior:
   ```bash
   ssh bandit1@bandit.labs.overthewire.org -p 2220
   ```

2. **Enumeración del directorio:**
   Una vez dentro de la sesión remota (`bandit1@bandit:~$`), se listan los elementos del directorio actual:
   ```bash
   ls
   ```
   *Resultado:* Se identifica un archivo cuyo nombre es únicamente un guion (`-`).

3. **Extracción de la credencial:**
   Ejecutar `cat -` haría que el comando quede a la espera de entrada por teclado (`stdin`). Para indicarle que se trata de un archivo en el directorio actual, se utiliza la ruta relativa `./-`:
   ```bash
   cat ./-
   ```
   *Resultado:* `********` *(contraseña censurada)*

## Lección de seguridad
El uso de nombres de archivo que coinciden con argumentos o metacaracteres de la shell (como `-`) puede provocar comportamientos inesperados en comandos y scripts si no se especifican rutas explícitas (`./`) o separadores de opciones (`--`).
