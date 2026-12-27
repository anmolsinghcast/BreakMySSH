> **Nota:** he usado Claude para maquetar este documento, pero la práctica y la documentación las he hecho yo.

## 1. Despliegue de la máquina

En primer lugar, descomprimo el archivo ZIP que contiene la máquina vulnerable. Una vez extraído su contenido, ejecuto el script `auto_deploy.sh` para desplegar el laboratorio mediante Docker.

![Descompresión de breakmyssh.zip](imagenes/01-descomprimir.png)

![Listado de los archivos extraídos](imagenes/02-listado.png)

![Despliegue de la máquina con auto_deploy.sh](imagenes/03-despliegue.png)

Una vez finalizado el despliegue, el script indica que la máquina está activa y proporciona su dirección IP: `172.17.0.2`.

## 2. Reconocimiento y escaneo de puertos

Compruebo primero que existe conectividad con la máquina objetivo mediante `ping`. A continuación, realizo un escaneo con Nmap para identificar los puertos abiertos y los servicios que se encuentran disponibles.

![Ping y escaneo con Nmap](imagenes/04-ping-nmap.png)

El escaneo permite identificar un puerto abierto:

**22/tcp (SSH):** servicio OpenSSH 7.7 (protocolo 2.0).

El resto de los puertos escaneados aparecen cerrados.

Por tanto, el servicio SSH constituye el principal punto de entrada identificado durante esta fase de reconocimiento.

## 3. Ataque de fuerza bruta con Hydra

Una vez identificado el servicio SSH, decido comprobar la robustez de las credenciales del usuario `root` mediante un ataque de fuerza bruta.

Para ello utilizo Hydra, una herramienta que permite realizar ataques de autenticación contra diferentes servicios de red. En este caso, utilizo el diccionario `rockyou.txt`, que contiene una colección de contraseñas habituales, para probar distintas combinaciones hasta encontrar una válida.

Ejecuto el siguiente comando:

![Ataque de fuerza bruta con Hydra](imagenes/05-hydra.png)

Tras probar las contraseñas del diccionario, Hydra consigue encontrar una credencial válida:

- Usuario: `root`
- Contraseña: `estrella`

## 4. Acceso mediante SSH

![Acceso por SSH como root](imagenes/06-acceso-ssh.png)

Confirmo que he conseguido acceso remoto al sistema con privilegios de administrador.

## 6. Conclusiones

Mediante el reconocimiento inicial con Nmap identifiqué el servicio SSH expuesto. Posteriormente, utilicé Hydra junto con el diccionario RockYou para realizar un ataque de fuerza bruta contra la cuenta `root`, consiguiendo descubrir su contraseña.

Finalmente, utilicé las credenciales obtenidas para acceder remotamente mediante SSH y comprobé que disponía de privilegios de superusuario.

**Resultado:** laboratorio completado correctamente, consiguiendo acceso remoto como root mediante la explotación de credenciales débiles.
