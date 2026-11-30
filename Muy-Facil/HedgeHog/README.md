# DockerLabs - Máquina HedgeHog (Muy Fácil)

**Plataforma:** DockerLabs \
**Dificultad:** Muy Fácil \
**Fecha:** 2026-11-30 \
**Autor:** ghostface

---

## Resumen

HedgeHog es una máquina Linux de dificultad "Muy Fácil" orientada a practicar ataques de fuerza bruta contra **SSH** y escalada de privilegios mediante movimiento lateral entre usuarios.
Expone los servicios **SSH** y **HTTP**. Para resolverla, tras escanear los puertos y revisar el servicio web para identificar un usuario válido, se realiza un ataque por diccionario contra SSH para obtener acceso inicial.
Una vez dentro, se analizan los permisos de `sudo` para ir escalando entre distintos usuarios del sistema hasta conseguir acceso como **root**.

**Conceptos trabajados:**

- Escaneo de puertos y servicios (Nmap)
- Enumeración web básica
- Fuerza bruta contra SSH (Hydra)
- Movimiento lateral entre usuarios y escalada de privilegios con `sudo`

## 1. Desplegamos la máquina

Para levantar la máquina en nuestro entorno local con Docker, ejecutamos el script de despliegue con permisos de administrador pasándole el archivo `.tar`:

```bash
sudo bash auto_deploy.sh hedgehog.tar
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

Al acceder a `http://172.17.0.2` desde el navegador, únicamente se observa una referencia al nombre **`tails`**, sin encontrar directorios ni archivos ocultos adicionales en el servidor web.

![Página principal del servidor web](images/04-Web-principal.png)

Con esta pista, tomamos **`tails`** como posible nombre de usuario válido en el sistema para intentar acceder mediante fuerza bruta al servicio SSH.

## 4. Intrusión (Acceso inicial vía SSH)

### Fuerza bruta con Hydra

Con el usuario **`tails`** identificado, el propio nombre nos da una pista (_tails_ hace referencia al final de un archivo, como el comando `tail`). Por ello, en lugar de recorrer `/usr/share/wordlists/rockyou.txt` desde el principio, invertimos su orden con `tac` para volcarlo en una lista auxiliar y comenzar el ataque desde el final:

```bash
tac /usr/share/wordlists/rockyou.txt | sed 's/^[[:space:]]*//' > rockyou_invertido.txt
```

- `tac /usr/share/wordlists/rockyou.txt`: Invierte el orden de las líneas del diccionario para empezar desde el final.
- `|`: Envía la salida de `tac` como entrada al comando `sed`.
- `sed 's/^[[:space:]]*//'`: Elimina los espacios en blanco o tabulaciones al inicio de cada línea (habituales en las últimas entradas de `rockyou.txt`) para evitar fallos en la autenticación.
- `> rockyou_invertido.txt`: Guarda el diccionario invertido y limpio en el archivo auxiliar `rockyou_invertido.txt`.

![Invertir diccionario rockyou.txt](images/05-Invertir-diccionario.png)

Ahora sí, ejecutamos **Hydra** utilizando esta lista auxiliar contra el servicio SSH:

```bash
hydra -l tails -P rockyou_invertido.txt ssh://172.17.0.2
```

- `-l tails`: Especifica el nombre de usuario objetivo.
- `-P rockyou_invertido.txt`: Indica la ruta a la lista auxiliar invertida.
- `ssh://172.17.0.2`: Servicio y dirección IP objetivo del ataque.

![Fuerza bruta con Hydra](images/06-Hydra.png)

### Acceso por SSH

Una vez que Hydra encuentra la contraseña válida para `tails`, nos conectamos a la máquina mediante SSH:

```bash
ssh tails@172.17.0.2
```

![Acceso por SSH](images/07-Acceso-SSH.png)

## 5. Movimiento lateral (de `tails` a `sonic`)

### Comprobación de permisos con `sudo`

Una vez dentro de la máquina como `tails`, comprobamos qué comandos podemos ejecutar mediante `sudo`:

```bash
sudo -l
```

La salida nos muestra que `tails` puede ejecutar cualquier comando como el usuario **`sonic`** sin necesidad de contraseña:

![Comprobación de sudo -l como tails](images/08-Sudo-tails.png)

### Cambio al usuario `sonic`

Aprovechamos este permiso para lanzar una shell interactiva como `sonic`:

```bash
sudo -u sonic bash
```

- `-u sonic`: Indica a `sudo` que ejecute el comando como el usuario `sonic` en lugar de `root`.

![Cambio de usuario a sonic](images/09-Cambio-sonic.png)

## 6. Escalada de privilegios (de `sonic` a `root`)

### Comprobación de permisos con `sudo`

Ya dentro de la sesión de `sonic`, volvemos a comprobar los privilegios disponibles con `sudo`:

```bash
sudo -l
```

La salida nos muestra que `sonic` puede ejecutar cualquier comando con privilegios de administrador sin contraseña:

![Comprobación de sudo -l como sonic](images/10-Sudo-sonic.png)

### Escalada a `root`

Para obtener directamente una shell como `root`, ejecutamos:

```bash
sudo bash
```

![Escalada a root](images/11-Escalada-root.png)

Con esto obtenemos privilegios de **`root`**.
