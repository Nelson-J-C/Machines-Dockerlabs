# DockerLabs - Máquina Trust (Muy Fácil)

**Plataforma:** DockerLabs \
**Dificultad:** Muy Fácil \
**Fecha:** 2026-11-29 \
**Autor:** ghostface

---

## Resumen

Trust es una máquina Linux de dificultad "Muy Fácil" orientada a practicar conceptos básicos de enumeración y explotación.
Cuenta con los servicios **SSH** y **HTTP** expuestos. Para resolverla, es necesario realizar un escaneo de puertos y
una enumeración del servicio web con el fin de recopilar información útil para acceder por SSH mediante un ataque de fuerza bruta.
Una vez dentro del sistema, se debe revisar la configuración de permisos con `sudo` para escalar privilegios y conseguir acceso como **root**.

**Conceptos trabajados:**

- Escaneo de puertos y servicios (Nmap)
- Enumeración web y fuzzing (Gobuster)
- Fuerza bruta contra SSH (Hydra)
- Escalada de privilegios mediante `sudo` (GTFOBins)

## 1. Desplegamos la máquina

Para levantar la máquina en nuestro entorno local con Docker, ejecutamos el script con privilegios de administrador pasándole el archivo `.tar`:

```bash
sudo bash auto_deploy.sh trust.tar
```

Este script se encarga de importar la imagen en Docker, iniciar el contenedor y mostrarnos en la terminal la dirección IP asignada a la máquina objetivo (por defecto suele ser `172.17.0.2`).

![Despliegue de la máquina vulnerable](images/01-Despliegue.png)

## 2. Reconocimiento

### Verificación de conectividad

Antes de comenzar con el escaneo, comprobamos que tenemos conectividad con la máquina objetivo enviando cuatro paquetes ICMP:

```bash
ping -c 4 172.17.0.2
```

![Verificación de conectividad](images/02-Verificar-conectividad.png)

Al obtener un `TTL = 64`, confirmamos que se trata de una máquina Linux.

### Escaneo de puertos y enumeración de servicios

A continuación, lanzamos un escaneo completo con `nmap` para descubrir todos los puertos abiertos y enumerar los servicios y versiones que corren en ellos:

```bash
nmap -p- -sC -sV 172.17.0.2
```

- `-p-`: Escanea los 65.535 puertos TCP.
- `-sC`: Ejecuta los scripts por defecto de Nmap (NSE) para obtener información adicional.
- `-sV`: Detecta la versión de los servicios en los puertos abiertos.

![Escaneo de puertos](images/03-Escaneo-de-puertos.png)

#### Servicios expuestos

El escaneo nos muestra dos puertos abiertos:

- **22/tcp (`ssh`):** Servicio de acceso remoto SSH.
- **80/tcp (`http`):** Servidor web Apache.

## 3. Enumeración web (HTTP)

Al acceder desde el navegador a `http://172.17.0.2`, nos encontramos con la página por defecto de Apache (sin información relevante a simple vista, incluso tras revisar el código fuente).

![Página principal del servidor web](images/04-Web-principal.png)

### Fuzzing de directorios y archivos con Gobuster

Para descubrir rutas o archivos ocultos dentro del servidor web, utilizamos **Gobuster** haciendo fuerza bruta con un diccionario común:

```bash
gobuster dir -u http://172.17.0.2 -w /usr/share/wordlists/dirbuster/directory-list-2.3-small.txt -x php,html,txt --exclude-length 10701
```

- `dir`: Modo de enumeración de directorios y archivos.
- `-u`: URL objetivo.
- `-w`: Ruta al diccionario de palabras utilizado para el fuzzing.
- `-x`: Extensiones de archivo a buscar (`php`, `html`, `txt`).
- `--exclude-length 10701`: Excluye respuestas con un tamaño de 10701 bytes para filtrar falsos positivos.

![Resultados de Gobuster](images/05-Gobuster.png)

Al acceder a `http://172.17.0.2/secret.php`, vemos el siguiente mensaje:

![Contenido de secret.php](images/06-Secret-php.png)

Al inspeccionar los recursos encontrados durante el escaneo, obtenemos una pista que nos revela un posible nombre de usuario válido en el sistema, el cual utilizaremos en el siguiente paso para atacar el servicio SSH.

## 4. Intrusión (Acceso inicial vía SSH)

### Fuerza bruta con Hydra

Con el usuario **`mario`** identificado, lanzamos un ataque de fuerza bruta por diccionario contra el servicio SSH utilizando **Hydra** y el diccionario `rockyou.txt`:

```bash
hydra -l mario -P /usr/share/wordlists/rockyou.txt ssh://172.17.0.2
```

- `-l mario`: Especifica el nombre de usuario objetivo.
- `-P /usr/share/wordlists/rockyou.txt`: Indica la ruta al diccionario de contraseñas.
- `ssh://172.17.0.2`: Servicio y dirección IP objetivo del ataque.

![Fuerza bruta con Hydra](images/07-Hydra.png)

### Acceso por SSH

Una vez que Hydra nos devuelve la contraseña válida para `mario`, nos conectamos a la máquina mediante SSH:

```bash
ssh mario@172.17.0.2
```

![Acceso por SSH](images/08-Acceso-SSH.png)

## 5. Escalada de privilegios

### Enumeración de privilegios

Una vez dentro de la máquina, confirmamos el usuario con el que estamos operando:

```bash
whoami
```

![Resultado de whoami](images/09-Whoami.png)

A continuación, comprobamos qué binarios o comandos podemos ejecutar con privilegios de administrador mediante `sudo`:

```bash
sudo -l
```

![Enumeración de privilegios con sudo -l](images/10-Sudo-l.png)

La salida de `sudo -l` nos indica que el usuario `mario` puede ejecutar **`vim`** como `root` sin necesidad de contraseña.

### Explotación con GTFOBins (`vim`)

Consultando [GTFOBins](https://gtfobins.github.io/gtfobins/vim/#sudo), podemos aprovechar el permiso sobre `vim` para lanzar una shell interactiva con privilegios de superusuario ejecutando:

```bash
sudo vim -c ':!/bin/sh'
```

- `-c ':!/bin/sh'`: Ejecuta el comando interno de Vim `:!` al iniciar para invocar `/bin/sh`, heredando los privilegios de `root` otorgados por `sudo`.

![Escalada a root con vim](images/11-Escalada-root.png)

Con esto obtenemos privilegios como **`root`**.
