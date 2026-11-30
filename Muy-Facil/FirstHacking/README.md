# DockerLabs - Máquina FirstHacking (Muy Fácil)

**Plataforma:** DockerLabs \
**Dificultad:** Muy Fácil \
**Fecha:** 2026-11-29 \
**Autor:** ghostface

---

## Resumen

FirstHacking es una máquina Linux de dificultad "Muy Fácil" orientada a practicar la identificación de servicios vulnerables y la explotación de una puerta trasera conocida.
Cuenta con el servicio FTP ejecutando **vsftpd 2.3.4**, una versión afectada por una vulnerabilidad crítica (CVE-2011-2523) que permite obtener acceso remoto directamente con privilegios de **root**.

**Conceptos trabajados:**

- Escaneo de puertos y servicios (Nmap)
- Identificación de versiones de servicios
- Explotación del backdoor de `vsftpd 2.3.4` (CVE-2011-2523)

## 1. Desplegamos la máquina

Para levantar la máquina en nuestro entorno local con Docker, ejecutamos el script de despliegue con permisos de administrador pasándole el archivo `.tar`:

```bash
sudo bash auto_deploy.sh firsthacking.tar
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

El escaneo nos muestra el puerto principal abierto:

- **21/tcp (`ftp`):** Servicio FTP ejecutando **vsftpd 2.3.4**.

## 3. Análisis de vulnerabilidad

La versión **2.3.4** de `vsftpd` contiene una puerta trasera (_backdoor_) conocida, registrada como **CVE-2011-2523**. Cuando un usuario intenta autenticarse incluyendo la secuencia `:)` al final del nombre de usuario, el servicio abre automáticamente una shell oculta en el puerto **6200/tcp** con privilegios de **root**.

## 4. Explotación de la vulnerabilidad

### Activar el backdoor en FTP

Nos conectamos al servicio FTP e introducimos un nombre de usuario que termine en **`:)`** (por ejemplo, `user:)`), junto con cualquier contraseña:

```bash
ftp 172.17.0.2
```

![Activar el backdoor en FTP](images/04-Activar-backdoor.png)

### Conectarse a la shell en el puerto 6200

Sin cerrar la sesión anterior (o desde otra terminal), nos conectamos al puerto **6200** utilizando **Netcat** (`nc`):

```bash
nc 172.17.0.2 6200
```

![Conectarse al puerto 6200](images/05-Shell-root.png)

Con esto obtenemos directamente una shell con privilegios de **`root`**, completando así la máquina FirstHacking.

## 3. Análisis de vulnerabilidad

La versión **2.3.4** de `vsftpd` contiene una puerta trasera (_backdoor_) conocida, registrada como **CVE-2011-2523**. Cuando un usuario intenta autenticarse incluyendo la secuencia `:)` al final del nombre de usuario, el servicio abre automáticamente una shell oculta en el puerto **6200/tcp** con privilegios de **root**.

## 4. Explotación de la vulnerabilidad

### Activar el backdoor en FTP

Nos conectamos al servicio FTP e introducimos un nombre de usuario que termine en **`:)`** (por ejemplo, `user:)`), junto con cualquier contraseña:

```bash
ftp 172.17.0.2
```

![Activar el backdoor en FTP](images/04-Activar-backdoor.png)

### Conectarse a la shell en el puerto 6200

Sin cerrar la sesión anterior (o desde otra terminal), nos conectamos al puerto **6200** utilizando **Netcat** (`nc`):

```bash
nc 172.17.0.2 6200
```

![Conectarse al puerto 6200](images/05-Shell-root.png)

Con esto obtenemos directamente una shell con privilegios de **`root`**.
