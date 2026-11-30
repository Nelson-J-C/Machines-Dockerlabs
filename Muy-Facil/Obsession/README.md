# DockerLabs - Máquina Obsession (Muy Fácil)

**Plataforma:** DockerLabs \
**Dificultad:** Muy Fácil \
**Fecha:** 2026-11-29 \
**Autor:** ghostface

---

## Resumen

Obsession es una máquina Linux de dificultad "Muy Fácil" enfocada en practicar la enumeración de rutas web, ataques contra protocolos de red como **SSH** y **FTP**, y el cracking de hashes.
Para resolverla, comenzamos escaneando los puertos y servicios expuestos, enumerando el servidor web y los protocolos de red disponibles para obtener información y credenciales de acceso inicial.
Una vez dentro del sistema, realizamos enumeración local para localizar archivos sensibles o hashes que, tras ser crackeados, nos permiten escalar privilegios hasta **root**.

**Conceptos trabajados:**

- Escaneo de puertos y servicios (Nmap)
- Enumeración de rutas web
- Hacking de protocolos de red (SSH y FTP)
- Cracking de hashes y escalada de privilegios

## 1. Desplegamos la máquina

Para levantar la máquina en nuestro entorno local con Docker, ejecutamos el script de despliegue con permisos de administrador pasándole el archivo `.tar`:

```bash
sudo bash auto_deploy.sh obsession.tar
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

El escaneo nos muestra tres puertos abiertos con los siguientes servicios y versiones:

- **21/tcp (`ftp`) — `vsftpd 3.0.5`:**
  - **Vulnerabilidad / Mala configuración detectada:** El script `ftp-anon` confirma que el servidor permite el inicio de sesión **anónimo** (`Anonymous FTP login allowed - FTP code 230`), lo que permite conectarse sin credenciales válidas (`anonymous`) y descargar archivos expuestos en el servidor.
  - Además, las conexiones de control y de datos viajan en **texto plano** (_plain text_) y ya se listan dos archivos accesibles desde la raíz del FTP: `chat-gonza.txt` y `pendientes.txt`.
- **22/tcp (`ssh`) — `OpenSSH 9.6p1 Ubuntu 3ubuntu13`:** Servicio de acceso remoto SSH (protocolo 2.0).
- **80/tcp (`http`) — `Apache httpd 2.4.58 ((Ubuntu))`:** Servidor web.

## 3. Enumeración del servicio FTP

Aprovechando que el servidor `vsftpd 3.0.5` tiene habilitado el acceso anónimo, nos conectamos por FTP utilizando el usuario `anonymous` (sin necesidad de contraseña):

```bash
ftp 172.17.0.2
```

![Acceso FTP anónimo](images/04-FTP-login.png)

Una vez dentro de la sesión FTP, listamos los archivos disponibles, los descargamos a nuestra máquina local y revisamos su contenido:

```text
ftp> ls
ftp> get chat-gonza.txt
ftp> get pendientes.txt
ftp> exit
```

![Descarga de los archivos FTP](images/05-FTP-descarga-contenido.png)

```bash
cat chat-gonza.txt
cat pendientes.txt
```

![Contenido de los archivos FTP](images/06-Contenido-archivos-FTP.png)

Al leer ambos archivos, identificamos posibles nombres de usuario del sistema (**`russoski`** y **`gonza`**), además de pistas sobre unas asesorías en la web y permisos inseguros en el equipo.

## 4. Enumeración web (HTTP)

### Revisión de la página principal

Al acceder a `http://172.17.0.2` desde el navegador, nos encontramos con la página de **Russoski Coaching**.

![Página principal del servidor web](images/07-Web-principal.png)

### Fuzzing de directorios y archivos ocultos

Para descubrir rutas o archivos ocultos en el servidor web, realizamos fuzzing con **Gobuster**:

```bash
gobuster dir -u http://172.17.0.2 -w /usr/share/wordlists/dirbuster/directory-list-2.3-small.txt -x php,html,txt
```

- `dir`: Modo de enumeración de directorios y archivos.
- `-u`: URL objetivo.
- `-w`: Ruta al diccionario utilizado para el fuzzing.
- `-x`: Extensiones de archivo a buscar (`php`, `html`, `txt`).

![Resultados de Gobuster](images/08-Gobuster.png)

El escaneo nos revela dos directorios interesantes:

- `/backup/` (Status: 301)
- `/important/` (Status: 301)

### Inspección de `/backup/`

Accedemos a `http://172.17.0.2/backup/` desde el navegador para ver los archivos listados en el directorio:

![Listado de archivos en /backup/](images/09-Backup-listado.png)

Al abrir el archivo `backup.txt` encontrado en esta ruta, revisamos su contenido:

```text
Usuario para todos mis servicios: russoski (cambiar pronto!)
```

![Contenido de backup.txt](images/10-Backup-contenido.png)

Con esto confirmamos que **`russoski`** es el usuario principal utilizado en los servicios de la máquina.

### Inspección de `/important/`

A continuación, accedemos a `http://172.17.0.2/important/` para comprobar qué archivos contiene:

![Listado de archivos en /important/](images/11-Important-listado.png)

Abrimos el archivo disponible en este directorio para ver su contenido:

![Contenido del archivo en /important/](images/12-Important-contenido.png)

## 5. Intrusión (Acceso inicial vía SSH)

### Fuerza bruta con Hydra

Con el usuario **`russoski`** confirmado, lanzamos un ataque de fuerza bruta por diccionario contra el servicio SSH utilizando **Hydra** y `rockyou.txt`:

```bash
hydra -l russoski -P /usr/share/wordlists/rockyou.txt ssh://172.17.0.2
```

- `-l russoski`: Especifica el nombre de usuario objetivo.
- `-P /usr/share/wordlists/rockyou.txt`: Indica la ruta al diccionario de contraseñas.
- `ssh://172.17.0.2`: Servicio y dirección IP objetivo del ataque.

![Fuerza bruta con Hydra](images/13-Hydra.png)

### Acceso por SSH

Una vez que Hydra encuentra la contraseña válida para `russoski`, iniciamos sesión en la máquina mediante SSH:

```bash
ssh russoski@172.17.0.2
```

![Acceso por SSH](images/14-Acceso-SSH.png)

## 6. Escalada de privilegios

### Enumeración de privilegios

Una vez dentro de la máquina como `russoski`, comprobamos qué comandos o binarios podemos ejecutar con privilegios de administrador mediante `sudo`:

```bash
sudo -l
```

La salida nos indica que `russoski` puede ejecutar **`/usr/bin/vim`** como `root` sin necesidad de contraseña:

![Comprobación de sudo -l como russoski](images/15-Sudo-l.png)

### Explotación con GTFOBins (`vim`)

Consultando [GTFOBins](https://gtfobins.gm7.org/gtfobins/vim/#sudo), podemos aprovechar el permiso sobre `vim` para invocar una shell interactiva con privilegios de superusuario:

```bash
sudo vim -c ':!/bin/sh'
```

- `-c ':!/bin/sh'`: Ejecuta el comando interno de Vim `:!` al iniciar para lanzar `/bin/sh`, heredando los privilegios de `root` otorgados por `sudo`.

![Escalada a root con vim](images/16-Escalada-root.png)

Con esto obtenemos privilegios como **`root`**.
