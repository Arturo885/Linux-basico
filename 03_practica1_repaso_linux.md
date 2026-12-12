# 03. Práctica 1: Repaso de Linux

Documentación de la **Práctica 1 (Administración Básica de Linux)** realizada sobre **Debian 13.8.0 (`amd64`)** en VirtualBox.

- **Nombre de la VM en VirtualBox:** `Debian-Arturo` (2 CPU, 4096 MB RAM, disco 20 GB VDI, red en **Adaptador Puente / Bridged**).
- **Hostname inicial:** `Debian-Hanoi` → **Hostname final:** `Arturo`
- **IP asignada por DHCP:** `192.168.0.207/16` (interfaz `enp0s3`)

---

## 1. Instalación de Debian

### 1.1 – 1.5. Proceso de instalación
Se crea la máquina virtual `Debian-Arturo` usando la ISO `debian-13.8.0-amd64-netinst.iso` y se inicia la instalación:

![Inicio del instalador de Debian 13](img/p1_01_instalacion_inicio.png)

1. **Idioma, ubicación y teclado:** Español, España y distribución de teclado español.
2. **Nombre de la máquina:** `Debian-Hanoi` (dominio vacío).

![Configuración del nombre de máquina Debian-Hanoi](img/p1_01_hostname.png)

3. **Usuarios:**
   - Superusuario `root` (contraseña `peque`).
   - Usuario estándar `usuario` (contraseña `usuario`).

![Creación del usuario estándar usuario](img/p1_01_usuarios.png)

4. **Particionado manual (3 particiones primarias en `/dev/sda`, 20 GB):**
   - `/dev/sda1`: `11.0 GB`, `ext4`, punto de montaje `/`, marca de arranque activada (`B`).
   - `/dev/sda2`: `8.0 GB`, `ext4`, punto de montaje `/home`.
   - `/dev/sda3`: `2.5 GB`, área de intercambio (`swap`).

5. **Software instalado (`tasksel`):** Entorno de escritorio Debian (`Xfce`), **SSH server** y utilidades estándar del sistema.
   - **¿Para qué se utiliza el servidor SSH?** Permite administrar el sistema de forma remota mediante una sesión de consola cifrada (y transferir archivos de forma segura con `scp` o `sftp`) a través del puerto TCP 22.

Tras instalar GRUB en `/dev/sda` y reiniciar sin la ISO, el sistema arranca en el gestor de sesión gráfico:

![Arranque gráfico de Debian 13](img/p1_01_escritorio.png)

### 1.6. ¿Cuántos usuarios se crean en la instalación? ¿Cuáles?
Se crean **2 usuarios** interactivos durante la instalación:
1. `root` (administrador del sistema, UID `0`).
2. `usuario` (usuario estándar sin privilegios administrativos por defecto, UID `1000`, añadido al grupo `sudo`).

### 1.7. Cambio de nombre del host a `Arturo`
Como `root`, se cambia el hostname permanente y se actualiza `/etc/hosts` para que resuelva el nuevo nombre:

```bash
hostnamectl set-hostname Arturo
sed -i 's/Debian-Hanoi/Arturo/g' /etc/hosts
```

![Comprobación del cambio de hostname a Arturo](img/p1_01_cambio_hostname.png)

---

## 2. Acceso remoto

Desde Windows (equipo anfitrión) nos conectamos por SSH al servidor `Arturo` (`192.168.0.207`), creamos el usuario `heidi`, comprobamos los usuarios conectados con `who`, cerramos sesión y entramos como `heidi` para ver la terminal asignada con `tty`:

```bash
ssh usuario@192.168.0.207
su -
adduser heidi
who
exit
ssh heidi@192.168.0.207
whoami
tty
```

- **Resultado de `tty`:** `/dev/pts/3` (pseudoterminal de red asignada a la sesión SSH).

![Acceso remoto por SSH y creación de heidi](img/p1_02_acceso_remoto.png)

---

## 3. Características del servidor remoto

Consultamos la información real del sistema desde consola:

| Dato | Comando | Resultado |
| :--- | :--- | :--- |
| Fecha (`Día-mes-año`) | `date +%d-%m-%Y` | `12-12-2026` |
| Versión de Debian | `cat /etc/debian_version` | `13.8` (Trixie) |
| Núcleo (kernel) | `uname -r` | `6.12.121+deb13-amd64` |
| Memoria RAM libre | `free -h` | Total: `3.8Gi` / Libre: `3.1Gi` / Disponible: `3.3Gi` |
| CPU y núcleos | `lscpu \| grep -E "Model name\|CPU\(s\):"` | `AMD Ryzen 7 5700X 8-Core Processor` (`2` vCPU asignados) |
| Disco duro y particiones | `lsblk` | `sda` (`20G`): `sda1` (`10.2G` `/`), `sda2` (`7.5G` `/home`), `sda3` (`2.3G` `[SWAP]`) |
| Espacio libre en `/` | `df -h /` | `5.5G` disponibles (`43%` usado de `10G`) |
| Espacio libre en `/home` | `df -h /home` | `6.9G` disponibles (`1%` usado de `7.3G`) |
| Tamaño ocupado en `/home` | `du -sh /home/usuario /home/heidi` | `120K` (`/home/usuario`) y `68K` (`/home/heidi`) |

![Características del servidor remoto Arturo](img/p1_03_caracteristicas.png)

---

## 4. Red

Comprobamos la configuración de red y la conectividad hacia la puerta de enlace y el exterior:

- **IP:** `192.168.0.207/16` en la interfaz `enp0s3`.
- **¿Estática o dinámica (DHCP)?** **Dinámica (DHCP)** (`dynamic noprefixroute` en `ip -4 a`, gestionada por NetworkManager; `/etc/network/interfaces` solo define `lo`).
- **Puerta de enlace:** `192.168.0.1` (`ip route`).
- **DNS:** `192.168.0.1` y `fdbb:64a4:62a6:1::1` (`/etc/resolv.conf`).
- **Pruebas de `ping`:**
  - `ping -c 2 192.168.0.1` → `0% packet loss` (respuesta correcta del router).
  - `ping -c 2 8.8.8.8` → `0% packet loss` (salida a Internet correcta).
  - `ping -c 2 google.es` → `0% packet loss` (resolución DNS correcta).

![Configuración de red y pruebas de conectividad](img/p1_04_red.png)

---

## 5. Directorios, ficheros y permisos

### 5.1. Bloque `heidi`: entorno Bash, alias, historial y prompt

Al listar `ls -la ~` en `/home/heidi` aparecen los ficheros ocultos de inicio de sesión:

- **`.profile`:** se lee al iniciar una shell de inicio de sesión (*login shell*) para configurar variables de entorno y PATH.
- **`.bashrc`:** se ejecuta en cada shell Bash interactiva (alias, colores, prompt, funciones).
- **`.bash_logout`:** se ejecuta al cerrar una shell de inicio de sesión (p. ej. para limpiar la pantalla).
- **Flujo de arranque:** `/etc/profile` → `~/.profile` → `~/.bashrc` → (al salir) `~/.bash_logout`.

1. Hacemos copia de seguridad y añadimos el saludo dinámico, la fecha y los alias `Fecha` y `Limpiar` en `~/.bashrc`:

```bash
cp ~/.bashrc ~/.bashrc.ORIGINAL
cat << 'EOF' >> ~/.bashrc
echo "Hola, $USER. ¿Cómo estás?"
echo "Bienvenido al servidor $(hostname)"
echo "Hoy es $(date +%d/%m/%Y)"

alias Fecha='date +%d-%m-%Y'
alias Limpiar='clear && history -c'
EOF
source ~/.bashrc
```

![Configuración de .bashrc y alias de heidi](img/p1_05_heidi_bashrc.png)

2. **Historial y prompt (`PS1`):**
   - Al cerrar sesión y volver a entrar, aparece el fichero oculto `.bash_history`, donde Bash guarda los comandos ejecutados al salir de la sesión.
   - Si ejecutamos `history -c` y salimos sin guardar, al volver a entrar siguen apareciendo los comandos previos porque estaban guardados en `~/.bash_history`. Con `history -c && history -w` sí se sobrescribe el fichero en disco y queda vacío.
   - Prompt inicial: `heidi@Arturo:~$` (usuario `heidi`, máquina `Arturo`, directorio actual `~` y `$` de usuario sin privilegios).
   - Localizamos `PS1` con `grep -rn "PS1" ~/.bashrc /etc/bash.bashrc /etc/profile` (líneas `60`, `62` y `69` de `/home/heidi/.bashrc`, línea `21` de `/etc/bash.bashrc`, etc.) y añadimos al final de `~/.bashrc`:

```bash
# Mi prompt personalizado
PS1='[\u@\h \W]\$ '
```

Al ejecutar `source ~/.bashrc`, el prompt cambia a `[heidi@Arturo ~]$ `.

![Historial de Bash, búsqueda de PS1 y prompt personalizado](img/p1_05_heidi_history_prompt.png)

### 5.2. Bloque `root`: copias de seguridad con `tar`

1. Creamos `/root/basesDatos/` (`bd1.sql`, `bd2.sql`, `bd3.sql` con sentencias SQL de prueba) y `/root/CopiasSeguridad/`.
2. Creamos el script `/root/crearCopias.sh`:

```bash
#!/bin/bash
# Realizar una copia de seguridad de las bases de datos
tar -czvf /root/CopiasSeguridad/copia-$(date +%H-%M-%d-%m-%Y).tar.gz /root/basesDatos/
```

3. **Permisos e interpretación:**
   - Inicialmente el fichero tiene `-rw-r--r--` (lectura y escritura para el propietario `root`, solo lectura para el grupo y otros; sin permiso de ejecución `x`).
   - Tras `chmod +x /root/crearCopias.sh` pasa a `-rwxr-xr-x`, permitiendo ejecutarlo directamente con `./crearCopias.sh`.
4. Borramos los archivos de `/root/basesDatos/*.sql`, comprobamos el contenido del archivo comprimido (`tar -tzvf`) y restauramos con:

```bash
tar -xzvf /root/CopiasSeguridad/copia-*.tar.gz -C /
```

- **Importancia de `-C /`:** al crear la copia con ruta absoluta (`/root/basesDatos/`), `tar` elimina la `/` inicial por seguridad (`Removing leading '/' from member names`). Indicar `-C /` sitúa la extracción en la raíz del sistema para que `root/basesDatos/...` se restaure exactamente en `/root/basesDatos/`.

![Script de copias de seguridad y restauración en root](img/p1_05_root_backups.png)

---

## 6. Filtros (`registros.log`)

Trabajamos sobre `registros.log` en `/home/usuario/practica1/` (normalizando previamente los saltos de línea CRLF):

1. **Cinco primeras y cinco últimas líneas:**
   ```bash
   head -n 5 registros.log
   tail -n 5 registros.log
   ```
2. **Conteo por tipo (`INFO`, `WARNING`, `ERROR`):**
   ```bash
   grep -oE "INFO|WARNING|ERROR" registros.log | sort | uniq -c
   ```
   Resultado: `5 ERROR`, `7 INFO`, `3 WARNING`.
3. **Registros con errores de conexión SSH:**
   ```bash
   grep "ERROR" registros.log | grep "SSH"
   ```
4. **Mensajes de error sin fecha, hora ni tipo, ordenados y sin duplicados:**
   ```bash
   grep "ERROR" registros.log | cut -d" " -f4- | sort -u
   ```
   Resultado: `Error de autenticacion`, `Error de conexion SSH`, `Servicio web detenido`.
5. **Generación de `informe_errores.txt`:**
   ```bash
   {
     echo "Fecha: $(date +%d-%m-%Y)"
     echo "Total errores: $(grep -c ERROR registros.log)"
     echo "--- Mensajes unicos ---"
     grep ERROR registros.log | cut -d" " -f4- | sort -u
   } > informe_errores.txt
   ```

![Filtros sobre registros.log e informe_errores.txt](img/p1_06_filtros_log.png)

---

## 7. Filtros (`nombres.txt`, `correos.txt`, `trabajadores.txt`, `salarios.txt`)

1. **Combinar `nombres.txt` y `correos.txt` separados por `:` en `empleados.txt`:**
   ```bash
   paste -d":" nombres.txt correos.txt > empleados.txt
   ```
2. **Relacionar `trabajadores.txt` y `salarios.txt` por identificador común:**
   ```bash
   join -t":" trabajadores.txt salarios.txt > trabajadores_salarios.txt
   ```
3. **Mostrar solo nombres y salarios sin identificadores:**
   ```bash
   cut -d":" -f2,3 trabajadores_salarios.txt
   ```
4. **Ordenar por salario de mayor a menor:**
   ```bash
   cut -d":" -f2,3 trabajadores_salarios.txt | sort -t":" -k2 -nr
   ```
5. **Trabajadores que cobran más de 1750 €:**
   ```bash
   awk -F":" '$3 > 1750 {print $2 ":" $3}' trabajadores_salarios.txt
   ```
   Resultado: `Ana:1800` y `Lucia:1950`.

![Filtros sobre empleados y salarios](img/p1_07_filtros_trabajadores.png)

---

## 8. Instalación y puesta en marcha de un servidor web (Apache)

1. **Repositorios configurados:** en `/etc/apt/sources.list` están activos `trixie` (`main`, `non-free-firmware`), `trixie-security` y `trixie-updates` (`/etc/apt/sources.list.d/` está vacío).
2. **Actualización e inspección previa:** ejecutamos `apt update`, `apt list --upgradable` y consultamos el paquete antes de instalar con `apt show apache2`, `apt-cache policy apache2` (versión `2.4.72-1~deb13u1` desde `trixie-security`) y `apt-cache depends apache2`.
3. **Instalación y comprobación del servicio:**

```bash
apt install -y apache2
systemctl status apache2
```

![Repositorios, información de apache2 y estado del servicio](img/p1_08_apache_consola.png)

Al acceder a `http://192.168.0.207` desde el navegador del anfitrión aparece la página por defecto de Apache2 en Debian:

![Página por defecto de Apache2 en Debian](img/p1_08_apache_default.png)

4. **Página HTML sencilla personalizada:** guardamos copia en `/var/www/html/index.html.bak` y sustituimos `/var/www/html/index.html` por un documento HTML básico (solo `<h1>`, dos `<p>`, una lista `<ul>` de 3 elementos y CSS mínimo con fondo claro `#f2f9f2` y texto verde oscuro `#1b4d1b`):

![Página HTML sencilla personalizada en Apache](img/p1_08_apache_personalizada.png)

5. **Parada y arranque del servicio:** al ejecutar `systemctl stop apache2`, el navegador devuelve `ERR_CONNECTION_REFUSED`. Al iniciar de nuevo con `systemctl start apache2`, vuelve a responder correctamente.

![Error de conexión al detener el servicio Apache](img/p1_08_apache_detenido.png)

---

## 9. Despliegue de una página web

1. **Herramientas necesarias:** instalamos `wget`, `unzip`, `tree` y `file`:
   ```bash
   apt install -y wget unzip tree file
   ```
2. **Descarga, análisis y despliegue:**
   *(Nota: `freewebsitetemplates.com` devolvía timeout desde nuestra red en el momento de la prueba, por lo que se utilizó una plantilla libre equivalente de temática de viajes descargada con `wget` en formato ZIP).*

```bash
wget -O /root/plantilla.zip https://github.com/8bsite/travel-agency-website-template/archive/refs/heads/main.zip
file /root/plantilla.zip
unzip -o /root/plantilla.zip -d /root/plantilla
rm -rf /var/www/html/*
cp -r /root/plantilla/travel-agency-website-template-main/. /var/www/html/
tree -L 1 /var/www/html
```

3. **Personalización:** editamos `/var/www/html/index.html` para cambiar el título y textos principales a **Viajes Arturo**:

```bash
sed -i 's/Binario Tre/Viajes Arturo/g' /var/www/html/index.html
sed -i 's/slow rail journeys through Italy, three stops at a time/Rutas ferroviarias personalizadas por Arturo/g' /var/www/html/index.html
```

![Descarga, inspección con tree y personalización de la plantilla](img/p1_09_plantilla_consola.png)

Comprobamos en el navegador del anfitrión (`http://192.168.0.207`) que la plantilla carga con sus estilos e imágenes y muestra el nombre de **Viajes Arturo**:

![Plantilla web Viajes Arturo desplegada en Apache](img/p1_09_plantilla_web.png)

---

## 10. Instalación de software desde repositorios externos (Brave)

1. **Instalación siguiendo las instrucciones oficiales de `https://brave.com/linux/`:**

```bash
apt install -y curl
curl -fsSLo /usr/share/keyrings/brave-browser-archive-keyring.gpg https://brave-browser-apt-release.s3.brave.com/brave-browser-archive-keyring.gpg
curl -fsSLo /etc/apt/sources.list.d/brave-browser-release.sources https://brave-browser-apt-release.s3.brave.com/brave-browser.sources
apt update
apt install -y brave-browser
```

- **Función de cada paso:** `curl` descarga los archivos por HTTPS; el `.gpg` guarda la clave pública para verificar la firma de los paquetes; el `.sources` registra el repositorio externo en APT; `apt update` descarga el índice de paquetes del nuevo origen; `apt install` instala `brave-browser` (`1.101.63`).
- Comprobamos el origen y la versión con `apt-cache policy brave-browser` (`https://brave-browser-apt-release.s3.brave.com stable/main`) y `brave-browser --version` (`Brave Browser 159.1.101.63`).

![Instalación de Brave desde repositorio externo](img/p1_10_brave_instalacion.png)

2. **Eliminación del repositorio:**
   ```bash
   rm /etc/apt/sources.list.d/brave-browser-release.sources
   apt update
   dpkg -l brave-browser
   ```
   - **¿Continúa instalado el navegador?** **Sí.** Eliminar el repositorio y ejecutar `apt update` solo quita la fuente de futuras actualizaciones; los paquetes ya instalados permanecen en el sistema.

3. **Desinstalación completa, purga y limpieza:**
   ```bash
   apt purge -y brave-browser
   rm /usr/share/keyrings/brave-browser-archive-keyring.gpg
   apt autoremove --dry-run
   apt autoremove -y
   apt clean
   ```
   - `apt purge` elimina el paquete y sus ficheros de configuración.
   - `apt autoremove` elimina la dependencia huérfana detectada (`brave-keyring`).
   - `apt clean` vacía la caché de paquetes `.deb` descargados en `/var/cache/apt/archives/`.

![Desinstalación completa y limpieza de Brave](img/p1_10_brave_desinstalacion.png)
