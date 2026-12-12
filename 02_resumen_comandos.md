# 02. Resumen de Comandos Linux

Guía rápida de referencia técnica para administración de sistemas **GNU/Linux** (orientada a **Debian** y **Rocky Linux**).

---

## 1. Navegación y búsqueda en el sistema de archivos

| Comando | Descripción | Opciones habituales |
| :--- | :--- | :--- |
| `pwd` | Muestra la ruta absoluta del directorio actual. | `-P` (resuelve enlaces simbólicos) |
| `ls` | Lista el contenido de un directorio. | `-l` (largo), `-a` (ocultos), `-h` (legible), `-t` (fecha), `-R` (recursivo) |
| `cd` | Cambia el directorio de trabajo. | `cd ~` (home), `cd -` (anterior), `cd ..` (padre) |
| `tree` | Muestra la estructura de directorios en forma de árbol. | `-L 2` (profundidad), `-a` (ocultos), `-d` (solo directorios) |
| `find` | Busca archivos y directorios en tiempo real según criterios. | `-name`, `-iname`, `-type f/d`, `-size`, `-mtime`, `-exec` |
| `which` | Muestra la ruta del ejecutable que se lanzará desde `$PATH`. | `-a` (todas las coincidencias) |

```bash
# Listar todos los archivos con permisos, tamaño legible y ordenados por fecha
ls -laht /var/log

# Buscar archivos .log mayores de 10 MB modificados en los últimos 7 días
find /var/log -type f -name "*.log" -size +10M -mtime -7
```

---

## 2. Gestión de archivos, directorios y visualización

| Comando | Descripción | Opciones habituales |
| :--- | :--- | :--- |
| `touch` | Crea un archivo vacío o actualiza su marca de tiempo. | `-t` (fecha específica) |
| `mkdir` | Crea uno o varios directorios. | `-p` (crea padres si no existen), `-m` (permisos) |
| `cp` | Copia archivos o directorios. | `-r` (recursivo), `-p` (preserva atributos), `-a` (archivo completo) |
| `mv` | Mueve o renombra archivos y directorios. | `-i` (confirmar), `-n` (no sobrescribir) |
| `rm` | Elimina archivos o directorios. | `-r` (recursivo), `-f` (forzar), `-i` (interactivo) |
| `ln` | Crea enlaces duros o simbólicos. | `-s` (enlace simbólico) |
| `cat` / `tac` | Muestra el contenido completo (normal / orden inverso). | `-n` (numera líneas) |
| `head` / `tail` | Muestra las primeras / últimas líneas de un archivo. | `-n 20` (N líneas), `tail -f` (seguimiento en vivo) |
| `less` | Paginador interactivo para leer archivos grandes. | `/texto` (buscar), `q` (salir), `G` (final) |

```bash
# Crear estructura de directorios de proyecto en un solo comando
mkdir -p /srv/proyecto/{conf,logs,backups}

# Crear un enlace simbólico al archivo de configuración
ln -s /etc/nginx/sites-available/web.conf /etc/nginx/sites-enabled/web.conf

# Seguir en tiempo real las últimas 50 líneas de un log
tail -n 50 -f /var/log/syslog
```

---

## 3. Permisos, propietarios y usuarios

Cada archivo tiene permisos para **usuario propietario (`u`)**, **grupo (`g`)** y **otros (`o`)**: lectura (`r` = 4), escritura (`w` = 2) y ejecución (`x` = 1).

| Comando | Descripción | Opciones habituales |
| :--- | :--- | :--- |
| `chmod` | Cambia los permisos de archivos o directorios. | `-R` (recursivo), modo octal (`755`, `640`) o simbólico (`u+x`) |
| `chown` | Cambia el usuario y/o grupo propietario. | `-R` (recursivo), `usuario:grupo` |
| `umask` | Muestra o define la máscara de permisos por defecto. | `umask 022` (archivos `644`, directorios `755`) |
| `id` / `whoami` | Muestra UID, GID y grupos del usuario / usuario actual. | `id usuario` |
| `su` / `sudo` | Cambia de usuario / ejecuta un comando con privilegios. | `su - usuario`, `sudo -i`, `sudo -u www-data cmd` |
| `useradd` / `usermod` | Crea o modifica cuentas de usuario. | `-m` (crear home), `-s` (shell), `-aG` (añadir a grupos) |
| `passwd` | Cambia o bloquea la contraseña de un usuario. | `-l` (bloquear), `-u` (desbloquear), `-S` (estado) |

```bash
# Asignar permisos 750 a un script y propietario root:admin
chmod 750 /usr/local/bin/backup.sh
chown root:admin /usr/local/bin/backup.sh

# Crear usuario técnico con home, shell bash y añadirlo al grupo sudo
sudo useradd -m -s /bin/bash -G sudo tecnico
sudo passwd tecnico
```

---

## 4. Redireccionamiento, tuberías y filtros de texto

| Operador / Comando | Función | Ejemplo / Uso habitual |
| :--- | :--- | :--- |
| `>` / `>>` | Redirige `stdout` sobrescribiendo / añadiendo al final. | `ls -l > listado.txt` |
| `2>` / `&>` | Redirige `stderr` / redirige `stdout` y `stderr` juntos. | `find / -name foo 2>/dev/null` |
| `<` | Redirige `stdin` desde un archivo. | `sort < nombres.txt` |
| `\|` (*pipe*) | Conecta la salida (`stdout`) de un comando a la entrada de otro. | `cat registros.log.txt \| grep ERROR` |
| `tee` | Lee de `stdin` y escribe simultáneamente en pantalla y en archivo. | `dmesg \| tee dmesg.log` |
| `grep` | Filtra líneas que coinciden con un patrón o expresión regular. | `-i` (sin mayús.), `-v` (invertir), `-r` (recursivo), `-E` (extendida) |
| `cut` | Extrae columnas o campos delimitados de cada línea. | `-d ':' -f 1,3` (delimitador y campos) |
| `sort` | Ordena líneas de texto o valores numéricos. | `-n` (numérico), `-r` (inverso), `-u` (único), `-k 2` (campo) |
| `uniq` | Elimina o cuenta líneas duplicadas consecutivas (usar tras `sort`). | `-c` (contar), `-d` (solo duplicadas) |
| `wc` | Cuenta líneas, palabras y bytes. | `-l` (líneas), `-w` (palabras), `-c` (bytes) |
| `tr` | Traduce o elimina caracteres de `stdin`. | `tr 'a-z' 'A-Z'`, `tr -d '\r'` |
| `sed` | Editor de flujo para sustituir o eliminar texto. | `sed -i 's/viejo/nuevo/g' archivo` |
| `awk` | Procesamiento avanzado por columnas y patrones. | `awk -F':' '{print $1, $3}' /etc/passwd` |

```bash
# Contar cuántas veces aparece cada dirección IP o usuario en un log
grep "Failed password" registros.log.txt | awk '{print $1}' | sort | uniq -c | sort -nr

# Extraer nombre y salario ordenados de mayor a menor (delimitador ':')
cut -d':' -f1,2 trabajadores.txt | sort -t':' -k2 -nr

# Contar líneas no vacías ni comentarios en un archivo de configuración
grep -Ev '^(#|$)' /etc/ssh/sshd_config | wc -l
```

---

## 5. Compresión y empaquetado

| Comando | Descripción | Opciones habituales |
| :--- | :--- | :--- |
| `tar` | Empaqueta (y comprime) archivos y directorios. | `-c` (crear), `-x` (extraer), `-t` (listar), `-v` (verbose), `-f` (archivo), `-z` (gzip), `-j` (bzip2), `-J` (xz) |
| `gzip` / `gunzip` | Comprime o descomprime archivos individuales (`.gz`). | `-k` (mantener original), `-9` (máxima compresión) |
| `zip` / `unzip` | Crea o extrae archivos `.zip` (compatible con Windows). | `zip -r`, `unzip -l` (listar), `unzip -d dir/` |

```bash
# Crear una copia de seguridad comprimida con gzip de /etc
sudo tar -czvf backup_etc_$(date +%F).tar.gz /etc

# Listar el contenido sin extraer
tar -tzvf backup_etc_2026-12-12.tar.gz

# Extraer en un directorio concreto
sudo tar -xzvf backup_etc_2026-12-12.tar.gz -C /tmp/restauracion
```

---

## 6. Red y administración remota

| Comando | Descripción | Opciones habituales |
| :--- | :--- | :--- |
| `ip` | Configura y consulta interfaces, direcciones IP y rutas. | `ip a` (direcciones), `ip r` (rutas), `ip link set eth0 up` |
| `ss` | Muestra sockets y puertos abiertos (sustituye a `netstat`). | `-tulnp` (TCP/UDP, escuchando, numérico, procesos) |
| `ping` | Comprueba conectividad ICMP con un host. | `-c 4` (enviar 4 paquetes) |
| `traceroute` | Traza la ruta de saltos hasta un destino. | `-n` (sin resolución DNS) |
| `dig` / `nslookup` | Realiza consultas de resolución DNS. | `dig +short dominio.com MX` |
| `curl` / `wget` | Transfiere datos desde URLs HTTP/HTTPS/FTP. | `curl -I` (cabeceras), `curl -O`, `wget -c` |
| `ssh` | Conexión remota cifrada a otro equipo. | `-p 2222` (puerto), `-i clave.pem`, `-L` (túnel) |
| `scp` | Copia segura de archivos por SSH. | `-r` (recursivo), `-P 2222` (puerto) |
| `rsync` | Sincronización incremental eficiente local o por SSH. | `-avz --progress`, `--delete` |
| `ufw` / `firewall-cmd` | Gestión de cortafuegos (Debian/Ubuntu vs. Rocky/RHEL). | `ufw status`, `firewall-cmd --list-all` |

```bash
# Ver puertos TCP/UDP en escucha y qué servicio los ocupa
sudo ss -tulnp

# Sincronizar una carpeta hacia un servidor remoto por SSH en puerto 22
rsync -avz -e "ssh -p 22" /var/www/html/ usuario@192.168.56.10:/backups/web/

# Abrir puerto HTTP/HTTPS en Rocky Linux de forma permanente
sudo firewall-cmd --permanent --add-service=http --add-service=https
sudo firewall-cmd --reload
```

---

## 7. Sistema, procesos y almacenamiento

| Comando | Descripción | Opciones habituales |
| :--- | :--- | :--- |
| `uname` | Información del kernel y arquitectura. | `-a` (toda la información), `-r` (versión kernel) |
| `hostnamectl` | Consulta o cambia el nombre del equipo. | `sudo hostnamectl set-hostname srv-debian` |
| `free` | Muestra el uso de memoria RAM y *swap*. | `-h` (formato legible) |
| `ps` | Lista procesos activos en un instante. | `ps aux`, `ps -ef` |
| `top` / `htop` | Monitor interactivo de procesos y CPU/RAM. | `k` (matar), `M` (ordenar por memoria), `P` (CPU) |
| `kill` / `pkill` | Envía señales a procesos (`SIGTERM` 15, `SIGKILL` 9). | `kill -9 PID`, `pkill -f nombre` |
| `systemctl` | Controla servicios y unidades de `systemd`. | `status`, `start`, `stop`, `restart`, `enable`, `disable` |
| `journalctl` | Consulta registros del sistema gestionados por `systemd`. | `-u ssh` (servicio), `-f` (tiempo real), `-xe` |
| `df` / `du` | Espacio libre en discos / tamaño ocupado por directorios. | `df -hT`, `du -sh /var/*` |
| `lsblk` | Lista dispositivos de bloque, particiones y puntos de montaje. | `-f` (muestra UUID y sistema de archivos) |
| `fdisk` / `parted` | Gestión de tablas de particiones MBR/GPT. | `sudo fdisk -l`, `sudo fdisk /dev/sdb` |
| `mkfs` / `mount` | Formatea una partición / monta un sistema de archivos. | `mkfs.ext4 /dev/sdb1`, `mount /dev/sdb1 /mnt/datos` |

```bash
# Comprobar discos, particiones, UUIDs y uso actual
lsblk -f
df -hT

# Revisar estado y logs recientes del servicio SSH
sudo systemctl status sshd
sudo journalctl -u sshd -n 30 --no-pager
```

---

## 8. Gestión de paquetes (`apt` vs. `dnf`)

| Acción | Debian / Ubuntu (`apt` / `dpkg`) | Rocky Linux / RHEL (`dnf` / `rpm`) |
| :--- | :--- | :--- |
| Actualizar índice de repositorios | `sudo apt update` | `sudo dnf check-update` |
| Actualizar paquetes instalados | `sudo apt upgrade -y` | `sudo dnf upgrade -y` |
| Buscar un paquete | `apt search nombre` | `dnf search nombre` |
| Instalar un paquete | `sudo apt install paquete` | `sudo dnf install paquete` |
| Eliminar un paquete | `sudo apt remove paquete` | `sudo dnf remove paquete` |
| Instalar archivo local | `sudo dpkg -i paquete.deb` | `sudo dnf install ./paquete.rpm` |
| Listar archivos de un paquete | `dpkg -L paquete` | `rpm -ql paquete` |
| Limpiar caché de paquetes | `sudo apt autoremove && sudo apt clean` | `sudo dnf autoremove && sudo dnf clean all` |
