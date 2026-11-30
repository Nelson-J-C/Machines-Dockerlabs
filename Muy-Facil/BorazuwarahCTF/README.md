# DockerLabs - Máquina BorazuwarahCTF (Muy Fácil)

**Plataforma:** DockerLabs \
**Dificultad:** Muy Fácil \
**Fecha:** 2026-11-29 \
**Autor:** ghostface

---

## Resumen

BorazuwarahCTF es una máquina Linux de dificultad "Muy Fácil" enfocada en practicar técnicas básicas de esteganografía y ataques de fuerza bruta contra protocolos de red.
Expone los servicios **SSH** y **HTTP**. Para resolverla, primero se realiza un escaneo de puertos y se inspecciona el servicio web en busca de archivos o imágenes que permitan extraer información oculta mediante análisis de metadatos o esteganografía.
Con los datos obtenidos se lleva a cabo un ataque de fuerza bruta contra el servicio SSH para conseguir acceso al sistema y, posteriormente, se revisan los permisos de administración (`sudo`) para escalar privilegios hasta **root**.

**Conceptos trabajados:**

- Escaneo de puertos y servicios (Nmap)
- Análisis de metadatos y esteganografía
- Fuerza bruta contra protocolos de red (SSH / Hydra)
- Escalada de privilegios mediante `sudo`

## 1. Desplegamos la máquina

Para levantar la máquina en nuestro entorno local con Docker, ejecutamos el script de despliegue con permisos de administrador pasándole el archivo `.tar`:

```bash
sudo bash auto_deploy.sh borazuwarahctf.tar
```

Este script importa la imagen en Docker, inicia el contenedor y nos muestra la dirección IP asignada a la máquina objetivo (`172.17.0.2`).

![Despliegue de la máquina vulnerable](images/01-Despliegue.png)

## 2. Reconocimiento

### Escaneo de puertos y enumeración de servicios

Lanzamos un escaneo completo con `nmap` para descubrir todos los puertos abiertos e identificar los servicios y versiones que corren en ellos:

```bash
nmap -p- -sS -sC -sV 172.17.0.2
```

- `-p-`: Escanea los 65.535 puertos TCP.
- `-sS`: Realiza un escaneo _SYN_ (sigiloso y rápido).
- `-sC`: Ejecuta los scripts por defecto de Nmap (NSE) para recopilar información adicional.
- `-sV`: Detecta la versión de los servicios en los puertos abiertos.

![Escaneo de puertos](images/02-Escaneo-de-puertos.png)

#### Servicios expuestos

El escaneo nos muestra dos puertos abiertos:

- **22/tcp (`ssh`):** Servicio de acceso remoto SSH.
- **80/tcp (`http`):** Servidor web Apache.

## 3. Enumeración web y análisis de metadatos

### Inspección de la web y descarga de la imagen

Al acceder directamente desde el navegador a la raíz del servidor (`http://172.17.0.2/`), vemos que la página muestra una imagen llamada `imagen.jpeg`. La descargamos a nuestra máquina para analizarla en detalle.

![Página principal del servidor web](images/03-Web-imagen.png)

### Análisis de metadatos con ExifTool

Revisamos los metadatos de `imagen.jpeg` utilizando **ExifTool**:

```bash
exiftool imagen.jpeg
```

![Metadatos de imagen.jpeg](images/04-Exiftool.png)

En la salida de los metadatos encontramos una pista clave con el nombre de usuario del sistema: **`borazuwarah`**.

## 4. Intrusión (Acceso inicial vía SSH)

### Fuerza bruta con Hydra

Con el usuario **`borazuwarah`** identificado, realizamos un ataque de fuerza bruta por diccionario contra el servicio SSH utilizando **Hydra** y el diccionario `rockyou.txt`:

```bash
hydra -l borazuwarah -P /usr/share/wordlists/rockyou.txt ssh://172.17.0.2
```

- `-l borazuwarah`: Especifica el nombre de usuario objetivo.
- `-P /usr/share/wordlists/rockyou.txt`: Indica la ruta al diccionario de contraseñas.
- `ssh://172.17.0.2`: Servicio y dirección IP objetivo del ataque.

![Fuerza bruta con Hydra](images/05-Hydra.png)

Hydra encuentra rápidamente la contraseña del usuario: **`123456`**.

### Acceso por SSH

Con las credenciales obtenidas (`borazuwarah` / `123456`), nos conectamos a la máquina mediante SSH:

```bash
ssh borazuwarah@172.17.0.2
```

![Acceso por SSH](images/06-Acceso-SSH.png)

## 5. Escalada de privilegios

### Enumeración de privilegios

Una vez dentro de la máquina, comprobamos qué comandos o binarios podemos ejecutar con privilegios de administrador mediante `sudo`:

```bash
sudo -l
```

![Enumeración de privilegios con sudo -l](images/07-Sudo-l.png)

La salida de `sudo -l` nos muestra que el usuario `borazuwarah` tiene permisos para ejecutar comandos como `root` (`/bin/bash`).

### Escalada a root

Para obtener una shell con privilegios de administrador, simplemente ejecutamos:

```bash
sudo bash
```

![Escalada a root con sudo bash](images/08-Escalada-root.png)

Con esto ya somos **`root`**.
