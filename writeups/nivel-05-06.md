# Nivel 5 → Nivel 6

## Objetivo

Conectarse al servidor remoto del wargame mediante SSH como `bandit5`, navegar al directorio `inhere` y localizar un archivo específico (legible por humanos, de `1033` bytes de tamaño y no ejecutable) distribuido entre múltiples subdirectorios para obtener la contraseña de `bandit6`.

## Conceptos aplicados

* Conexión remota segura por **SSH** especificando el usuario `bandit5` y el puerto no estándar (`-p 2220`).
* Búsqueda recursiva avanzada de archivos con el comando **`find`**.
* Filtrado de resultados mediante atributos específicos: tipo de archivo (`-type f`), tamaño exacto en bytes (`-size 1033c`) y negación de permisos de ejecución (`! -executable`).

## Proceso de resolución

1. **Conexión al servidor:**
   Se inicia sesión en el entorno del reto utilizando el usuario `bandit5`, el puerto `2220` y la contraseña obtenida en el nivel anterior:

   ```bash
   ssh bandit5@bandit.labs.overthewire.org -p 2220
   ```

2. **Navegación y búsqueda filtrada:**
   Una vez dentro de la sesión remota (`bandit5@bandit:~$`), se accede al directorio `inhere` y se ejecuta `find` para filtrar recursivamente el archivo que cumple con las propiedades requeridas:

   ```bash
   cd inhere
   find . -type f -size 1033c ! -executable
   ```

   *Resultado:* El comando localiza exactamente el archivo oculto `./maybehere07/.file2`.

3. **Extracción de la credencial:**
   Se lee el contenido de la ruta descubierta utilizando `cat`:

   ```bash
   cat ./maybehere07/.file2
   ```

   *Resultado:* `********` *(contraseña censurada)*

## Lección de seguridad

Ocultar archivos sensibles dispersándolos en estructuras profundas de directorios o asignándoles nombres con punto inicial es ineficaz frente a herramientas de búsqueda automatizada como `find`, las cuales permiten indexar y filtrar todo un sistema de archivos en milisegundos según metadatos como tamaño, permisos o fecha de modificación.
