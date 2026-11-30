# DockerLabs - Máquina Acme (Muy Fácil)

**Plataforma:** DockerLabs \
**Dificultad:** Muy Fácil \
**Fecha:** 2026-11-30 \
**Autor:** ghostface

---

## Resumen

Acme es una máquina Linux de dificultad "Muy Fácil" en la que comenzamos obteniendo un acceso inicial sencillo al servicio **SSH**.
Una vez dentro del sistema, debemos explorar los servicios web internos que corren de forma local en la máquina, analizar su funcionamiento e intentar explotarlos para escalar privilegios hasta obtener acceso como **root**.

**Conceptos trabajados:**

- Escaneo de puertos y servicios (Nmap)
- Acceso inicial mediante SSH
- Enumeración de servicios web internos (port forwarding / inspección local)
- Explotación web y escalada de privilegios

## 1. Desplegamos la máquina

Para levantar la máquina en nuestro entorno local con Docker, ejecutamos el script de despliegue con permisos de administrador pasándole el archivo `.tar`:

```bash
sudo bash auto_deploy.sh acme.tar
```

Este script importa la imagen en Docker, inicia el contenedor y nos muestra la dirección IP asignada a la máquina objetivo (`172.17.0.2`).

![Despliegue de la máquina vulnerable](images/01-Despliegue.png)

## 2. Reconocimiento

### Verificación de conectividad

Comprobamos que tenemos conectividad con la máquina objetivo enviando cuatro paquetes ICMP:

```bash
ping -c 4 172.17.0.2
```

![Verificación de conectividad](images/02-Verificar-conectividad.png)

Al obtener un `TTL = 64`, confirmamos que se trata de una máquina Linux.

### Escaneo de puertos y enumeración de servicios

Lanzamos un escaneo completo con `nmap` para descubrir todos los puertos abiertos e identificar los servicios y versiones que corren en ellos:

```bash
nmap -p- -sC -sV 172.17.0.2
```

- `-p-`: Escanea los 65.535 puertos TCP.
- `-sC`: Ejecuta los scripts por defecto de Nmap (NSE) para recopilar información adicional.
- `-sV`: Detecta la versión de los servicios en los puertos abiertos.

![Escaneo de puertos](images/03-Escaneo-de-puertos.png)

#### Servicios expuestos

El escaneo nos muestra los puertos abiertos en la máquina:

- **22/tcp (`ssh`):** Servicio de acceso remoto SSH.
- **80/tcp (`http`):** Servidor web Apache.

## 3. Enumeración web (HTTP)

### Revisión de la página principal

Al acceder desde el navegador a `http://172.17.0.2`, nos encontramos con el portal **ACME Infrastructure Portal** en modo mantenimiento, el cual nos indica que podemos conectarnos por SSH con cualquier usuario (`ssh cualquier_usuario@<IP_OBJETIVO>`) para consultar el banner de bienvenida con las instrucciones de acceso.

![Página principal del servidor web](images/04-Web-principal.png)

## 4. Acceso inicial por SSH

### Consulta del banner SSH

Siguiendo el aviso del portal web, probamos a conectarnos por SSH utilizando un usuario cualquiera, por ejemplo `admin`:

```bash
ssh admin@172.17.0.2
```

![Banner de bienvenida SSH](images/05-Banner-SSH.png)

El banner nos muestra las credenciales de acceso para un usuario sin privilegios:

- **Usuario:** `usuario`
- **Contraseña:** `P@ssw0rd2026_CTF!`

### Inicio de sesión como `usuario`

Nos conectamos por SSH utilizando estas credenciales:

```bash
ssh usuario@172.17.0.2
```

![Acceso por SSH como usuario](images/06-Acceso-SSH.png)

### Obtención de la flag de usuario

Una vez dentro de la sesión SSH, listamos los archivos del directorio personal del usuario:

```bash
ls -las
cat user.txt
```

![Flag de usuario](images/07-Flag-usuario.png)

En `user.txt` encontramos la primera flag: `FLAG{nmap_recon_ssh_foothold_7a9f24e1}`.

## 5. Enumeración interna y escalada de privilegios

### Comprobación de permisos con `sudo`

Para ver si `usuario` tiene algún permiso para ejecutar comandos con privilegios elevados, ejecutamos:

```bash
sudo -l
```

![Comprobación de sudo -l](images/08-Sudo-l.png)

Al ejecutar el comando e introducir la contraseña de `usuario`, el sistema nos devuelve el mensaje `Sorry, user usuario may not run sudo on 4adbb7133828`, confirmando que el usuario no tiene privilegios para utilizar `sudo` en la máquina.

### Búsqueda de binarios con permisos SUID

Ante esta restricción, buscamos binarios en el sistema que tengan activo el bit **SUID** (_Set User ID_). Este permiso especial hace que, cuando un usuario sin privilegios ejecuta el archivo, el proceso se ejecute con los permisos efectivos de su propietario (generalmente `root`), lo que representa una vía clásica de escalada de privilegios si alguno de estos binarios permite ejecutar comandos o leer archivos restringidos:

```bash
find / -perm -4000 2>/dev/null
```

- `find`: Herramienta de Linux utilizada para buscar archivos y directorios dentro de una ruta específica según criterios determinados.
- `/`: Inicia la búsqueda desde la raíz del sistema de archivos.
- `-perm -4000`: Filtra únicamente los archivos que tienen establecido el bit SUID.
- `2>/dev/null`: Redirige los errores de permiso denegado para limpiar la salida.

![Búsqueda de binarios SUID](images/09-Busqueda-SUID.png)

Entre los resultados obtenidos, identificamos un binario crítico que no debería tener el bit SUID activo en una configuración segura: `/usr/bin/bash`.

### Escalada de privilegios mediante `/usr/bin/bash` (SUID)

Al contar `/usr/bin/bash` con permisos SUID y pertenecer a `root`, podemos invocarlo en modo privilegiado para obtener una consola con los permisos efectivos de su propietario:

```bash
/usr/bin/bash -p
whoami
```

- `/usr/bin/bash`: Ruta absoluta del binario de intérprete de comandos al que se le asignó el bit SUID.
- `-p`: Indica a `bash` que conserve el identificador de usuario efectivo (`EUID=0`) con el que se lanza el proceso, evitando que descarte los privilegios elevados por seguridad.
- `whoami`: Muestra el nombre de usuario efectivo de la sesión actual, devolviendo `root` y confirmando que la escalada de privilegios tuvo éxito.

![Escalada de privilegios a root](images/10-Escalada-root.png)

### Obtención de la flag de `root`

Con privilegios de administrador activos, nos desplazamos al directorio personal de `root` (`/root`), listamos su contenido y leemos el archivo de la bandera final:

```bash
cd /root
ls -las
cat root.txt
```

- `cd /root`: Cambia el directorio de trabajo actual a la carpeta personal del superusuario.
- `ls -las`: Lista todos los archivos del directorio (incluidos los ocultos) junto con sus permisos y propietarios.
- `cat root.txt`: Muestra en pantalla el contenido del archivo que almacena la flag de `root`.

![Flag de root](images/11-Flag-root.png)

De esta manera completamos la máquina **Acme**, obteniendo tanto la flag de `usuario` como la de `root`.
