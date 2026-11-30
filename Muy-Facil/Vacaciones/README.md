# DockerLabs - Máquina Vacaciones (Muy Fácil)

**Plataforma:** DockerLabs \
**Dificultad:** Muy Fácil \
**Fecha:** 2026-11-29 \
**Autor:** ghostface

---

## Resumen

Vacaciones es una máquina Linux de dificultad "Muy Fácil" diseñada para practicar ataques de fuerza bruta contra **SSH** y escalada de privilegios en Linux.
Expone los servicios **SSH** y **HTTP**. Para resolverla, tras escanear los puertos abiertos, se analiza el servicio web para obtener información que permita realizar un ataque de fuerza bruta por diccionario sobre SSH y conseguir acceso inicial.
Una vez dentro del sistema, mediante enumeración local y movimiento lateral entre usuarios, se revisan los permisos de `sudo` para escalar privilegios hasta obtener control como **root**.

**Conceptos trabajados:**

- Escaneo de puertos y servicios (Nmap)
- Enumeración web básica
- Fuerza bruta contra SSH (Hydra)
- Enumeración local y movimiento lateral
- Escalada de privilegios mediante `sudo`

## 1. Desplegamos la máquina

Para levantar la máquina en nuestro entorno local con Docker, ejecutamos el script de despliegue con permisos de administrador pasándole el archivo `.tar`:

```bash
sudo bash auto_deploy.sh vacaciones.tar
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

El escaneo nos muestra dos puertos abiertos:

- **22/tcp (`ssh`):** Servicio de acceso remoto SSH.
- **80/tcp (`http`):** Servidor web Apache.

## 3. Enumeración web (HTTP)

Al acceder a `http://172.17.0.2` desde el navegador, no vemos ningún contenido visible en la página. Por ello, inspeccionamos el código fuente en busca de comentarios o información oculta.

Al revisarlo, encontramos el siguiente mensaje oculto:

```html
<!-- De : Juan Para: Camilo , te he dejado un correo es importante... -->
```

![Inspección del código fuente web](images/04-Web-codigo-fuente.png)

Con esto obtenemos dos posibles nombres de usuario del sistema (**`juan`** y **`camilo`**) además de una pista sobre un correo dirigido a `camilo` dentro de la máquina.

## 4. Intrusión (Acceso inicial vía SSH)

### Fuerza bruta con Hydra

Con los posibles usuarios identificados, lanzamos un ataque de fuerza bruta por diccionario contra el servicio SSH sobre **`camilo`** utilizando **Hydra** y `rockyou.txt`:

```bash
hydra -l camilo -P /usr/share/wordlists/rockyou.txt ssh://172.17.0.2
```

- `-l camilo`: Especifica el nombre de usuario objetivo.
- `-P /usr/share/wordlists/rockyou.txt`: Indica la ruta al diccionario de contraseñas.
- `ssh://172.17.0.2`: Servicio y dirección IP objetivo del ataque.

![Fuerza bruta con Hydra](images/05-Hydra.png)

### Acceso por SSH

Una vez que Hydra nos devuelve la contraseña válida, iniciamos sesión en la máquina mediante SSH con el usuario `camilo`:

```bash
ssh camilo@172.17.0.2
```

![Acceso por SSH](images/06-Acceso-SSH.png)

## 5. Movimiento lateral (de `camilo` a `juan`)

### Comprobación de permisos de `camilo`

Antes de buscar otras vías, comprobamos si el usuario `camilo` tiene permisos para ejecutar comandos con `sudo`:

```bash
sudo -l
```

![Comprobación de sudo -l como camilo](images/07-Sudo-camilo.png)

Al ver que `camilo` no cuenta con permisos de `sudo` útiles para escalar directamente, pasamos a revisar la pista del correo.

### Revisión del correo local

Recordando la pista del comentario HTML en la web sobre un correo dirigido a `camilo`, revisamos el directorio donde se almacenan los correos locales en Linux (`/var/mail`):

```bash
cd /var/mail
ls -las
cd camilo
ls
cat correo.txt
```

![Lectura del correo en /var/mail](images/08-Correo-camilo.png)

En `correo.txt`, **`juan`** le indica a `camilo` que se va de vacaciones y le deja su contraseña (`2k84dicb`), lo que nos permite acceder a su cuenta.

### Cambio al usuario `juan`

Con la contraseña obtenida en el correo, cambiamos de usuario ejecutando:

```bash
su juan
```

![Cambio de usuario a juan](images/09-Cambio-juan.png)

## 6. Escalada de privilegios (de `juan` a `root`)

### Enumeración de privilegios

Una vez dentro de la sesión de `juan`, comprobamos qué binarios o comandos puede ejecutar con `sudo`:

```bash
sudo -l
```

![Comprobación de sudo -l como juan](images/10-Sudo-juan.png)

La salida nos muestra que `juan` tiene permiso para ejecutar **`/usr/bin/ruby`** como `root` sin necesidad de contraseña:

### Explotación con GTFOBins (`ruby`)

Consultando [GTFOBins](https://gtfobins.gm7.org/gtfobins/ruby/#sudo), aprovechamos el permiso sobre `ruby` para lanzar una shell interactiva con privilegios de superusuario:

```bash
sudo ruby -e 'exec "/bin/sh"'
```

- `-e 'exec "/bin/bash"'`: Ejecuta una instrucción en Ruby que reemplaza el proceso actual por una shell `/bin/bash`, heredando los privilegios de `root` otorgados por `sudo`.

![Escalada a root con ruby](images/11-Escalada-root.png)

Con esto obtenemos una shell como **`root`**.
