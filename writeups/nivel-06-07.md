# Nivel 6 → Nivel 7

## Objetivo
Localizar y leer el archivo que contiene la contraseña para el usuario `bandit7` recorriendo el sistema de archivos del servidor según criterios específicos de propiedad y tamaño.

## Conceptos aplicados
- Búsqueda avanzada en el sistema de archivos con `find` filtrando por propietario (`-user`), grupo (`-group`) y tamaño exacto (`-size`).
- Redirección de errores (`2>/dev/null`) para limpiar salidas de `Permission denied` durante recorridos amplios.
- Lectura de archivos fuera del directorio personal (`home`).

## Proceso de resolución

1. **Conexión y búsqueda dirigida en el sistema:**
   Tras iniciar sesión como `bandit6`, se ejecuta `find` desde la raíz (`/`) buscando un archivo perteneciente al usuario `bandit7`, grupo `bandit6` y con tamaño de `33` bytes (`33c`), enviando los errores de acceso denegado a `/dev/null`:
   ```bash
   find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
   ```
   *Resultado:* Se localiza `/var/lib/dpkg/info/bandit7.password`.

2. **Extracción de la credencial:**
   Se lee el archivo encontrado mediante `cat`:
   ```bash
   cat /var/lib/dpkg/info/bandit7.password
   ```
   *Resultado:* `********` *(contraseña censurada)*

## Lección de seguridad
En auditorías de sistemas y post-explotación, combinar filtros de `find` (usuario, grupo, permisos o tamaño) y descartar `stderr` permite ubicar secretos o configuraciones mal ubicadas en rutas no obvias del sistema. A nivel defensivo, los secretos y credenciales nunca deberían residir junto a metadatos de paquetes del gestor (`dpkg`) ni en rutas con permisos de lectura cruzados entre cuentas de servicio.
