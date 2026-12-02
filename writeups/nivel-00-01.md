# Nivel 0 → Nivel 1

## Objetivo
Conectarse al servidor remoto del wargame mediante SSH utilizando las credenciales iniciales (`bandit0`) y obtener la contraseña para el usuario `bandit1` alojada en el directorio personal.

## Conceptos aplicados
- Conexión remota segura por **SSH** especificando un puerto no estándar (`-p 2220`).
- Exploración básica de directorios y lectura de archivos de texto plano en Bash.

## Proceso de resolución

1. **Conexión inicial al servidor:**
   Por defecto, SSH intenta conectar al puerto `22` utilizando el usuario local del sistema. Para acceder al entorno del reto se especifica el usuario `bandit0` y el puerto `2220`:
   ```bash
   ssh bandit0@bandit.labs.overthewire.org -p 2220
   ```

2. **Enumeración del directorio:**
   Una vez dentro de la sesión remota (`bandit0@bandit:~$`), se listan los elementos del directorio actual:
   ```bash
   ls
   ```
   *Resultado:* Se identifica un archivo llamado `readme`.

3. **Extracción de la credencial:**
   Se lee el contenido del archivo utilizando `cat`:
   ```bash
   cat readme
   ```
   *Resultado:* `********` *(contraseña censurada)*

## Lección de seguridad
En entornos reales, el almacenamiento de credenciales en archivos de texto plano dentro de directorios accesibles (`readme`, notas de configuración o historiales) representa un fallo crítico de exposición de información sensible.
