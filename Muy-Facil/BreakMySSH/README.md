# DockerLabs - Máquina BreakMySSH (Muy Fácil)

**Plataforma:** DockerLabs \
**Dificultad:** Muy Fácil \
**Fecha:** 2026-11-29 \
**Autor:** ghostface

---

## Resumen

BreakMySSH es una máquina Linux de dificultad "Muy Fácil" pensada para practicar ataques de fuerza bruta contra el servicio **SSH** utilizando **Hydra**.
Al realizar el reconocimiento inicial de puertos y servicios, identificamos el servicio SSH expuesto y obtenemos credenciales válidas mediante ataques por diccionario, logrando acceso directo como **root** sin necesidad de escalar privilegios.

**Conceptos trabajados:**

- Escaneo de puertos y servicios (Nmap)
- Fuerza bruta contra el servicio SSH (Hydra)
- Acceso remoto mediante SSH

## 1. Desplegamos la máquina

Para levantar la máquina en nuestro entorno local con Docker, ejecutamos el script de despliegue con permisos de administrador pasándole el archivo `.tar`:

```bash
sudo bash auto_deploy.sh breakmyssh.tar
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
nmap -p- -sS -sC -sV 172.17.0.2
```

- `-p-`: Escanea los 65.535 puertos TCP.
- `-sS`: Realiza un escaneo _SYN_ (sigiloso y rápido).
- `-sC`: Ejecuta los scripts por defecto de Nmap (NSE) para obtener información adicional.
- `-sV`: Detecta la versión de los servicios en los puertos abiertos.

![Escaneo de puertos](images/03-Escaneo-de-puertos.png)

#### Servicios expuestos

El escaneo nos muestra que el puerto principal abierto es:

- **22/tcp (`ssh`):** Servicio de acceso remoto SSH.

## 3. Intrusión (Fuerza bruta con Hydra)

### Ataque por diccionario contra SSH

Al tener únicamente el servicio SSH expuesto, lanzamos un ataque de fuerza bruta con **Hydra** sobre el usuario `root` utilizando el diccionario `rockyou.txt`:

```bash
hydra -l root -P /usr/share/wordlists/rockyou.txt ssh://172.17.0.2 -t 4
```

- `-l root`: Especifica el usuario objetivo (`root`).
- `-P /usr/share/wordlists/rockyou.txt`: Indica la ruta al diccionario de contraseñas.
- `ssh://172.17.0.2`: Servicio y dirección IP objetivo del ataque.
- `-t 4`: Limita el número de hilos paralelos para evitar saturar el servicio SSH.

![Fuerza bruta con Hydra](images/04-Hydra.png)

### Acceso por SSH

Una vez que Hydra encuentra la contraseña válida, nos conectamos directamente a la máquina por SSH con el usuario `root`:

```bash
ssh root@172.17.0.2
```

![Acceso por SSH](images/05-Acceso-SSH.png)

Al iniciar sesión obtenemos directamente una shell como **`root`**.
