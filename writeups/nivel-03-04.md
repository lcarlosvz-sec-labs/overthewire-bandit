# Nivel 3 → Nivel 4

## Objetivo

Conectarse al servidor remoto del wargame mediante SSH como `bandit3`, acceder al directorio `inhere` y localizar un archivo oculto (`...Hiding-From-You`) para extraer la contraseña de `bandit4`.

## Conceptos aplicados

* Conexión remota segura por **SSH** especificando el usuario `bandit3` y el puerto no estándar (`-p 2220`).

* Navegación entre directorios en Bash mediante `cd`.

* Enumeración de **archivos ocultos** (aquellos cuyo nombre comienza con un punto `.`) utilizando la opción `-a` o `-la` del comando `ls`.

## Proceso de resolución

1. **Conexión al servidor:**
   Se inicia sesión en el entorno del reto utilizando el usuario `bandit3`, el puerto `2220` y la contraseña obtenida en el nivel anterior:

   ```bash
   ssh bandit3@bandit.labs.overthewire.org -p 2220
   ```

2. **Navegación y enumeración del directorio:**
   Una vez dentro de la sesión remota (`bandit3@bandit:~$`), se accede al directorio `inhere` y se listan los archivos incluyendo los ocultos:

   ```bash
   cd inhere
   ls -la
   ```

   *Resultado:* Un listado estándar con `ls` no muestra elementos, pero `ls -la` revela un archivo oculto llamado `...Hiding-From-You`.

3. **Extracción de la credencial:**
   Al referenciar el archivo es indispensable incluir los puntos iniciales exactos que forman parte de su nombre:

   ```bash
   cat ...Hiding-From-You
   ```

   *Resultado:* `********` *(contraseña censurada)*

## Lección de seguridad

En sistemas Unix/Linux, anteponer un punto (`.`) al nombre de un archivo o directorio únicamente lo oculta de las vistas estándar de exploración, pero no constituye un mecanismo real de cifrado ni de control de acceso; cualquier usuario con permisos de lectura puede descubrirlo y leerlo fácilmente.
