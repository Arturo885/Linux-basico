# 04. Práctica 2: Discos, Red y Administración Remota

Documentación técnica de la **Práctica 2 (Almacenamiento, Redes y OpenSSH)** ejecutada sobre el servidor **Debian 13.8.0 (`amd64`)** en VirtualBox (`Debian-Arturo`, hostname **`Arturo`**, IP `192.168.0.207/16`).

---

## 1. Objetivos de la práctica

- Inspeccionar la estructura física y lógica de discos, particiones y puntos de montaje (`lsblk`, `fdisk`, `df`, `du`, `/etc/fstab`).
- Crear, formatear (`ext4`), etiquetar (`VOL_ARTURO`), montar y verificar un volumen virtual en archivo (`loop device`) de **150 MiB** en `/mnt/volumen_arturo`, con limpieza posterior.
- Analizar la configuración de red, tablas de enrutamiento, resolución DNS y puertos en escucha (`ip`, `nmcli`, `/etc/resolv.conf`, `ping`, `dig`, `getent`, `ss`).
- Verificar el estado, parámetros efectivos y registros del servicio **OpenSSH** (`systemctl`, `sshd -T`, `ssh-keygen`, `journalctl`).

---

## 2. Administración de discos y sistemas de ficheros

### 2.1. Inspección de discos, particiones y montaje persistente (`/etc/fstab`)

Comprobamos los dispositivos de bloques con sus sistemas de ficheros y UUIDs (`lsblk -f`), la tabla de particiones MBR/DOS del disco `/dev/sda` (`fdisk -l`), el uso de espacio por sistema de ficheros (`df -hT`), el tamaño ocupado por directorios clave (`du -sh`) y los montajes estáticos en `/etc/fstab`:

```bash
hostname
lsblk -f
fdisk -l /dev/sda
df -hT -x tmpfs -x devtmpfs
du -sh /var/log /home /etc
grep -v '^#' /etc/fstab | sed '/^$/d'
```

Resumen de resultados obtenidos en **`Arturo`**:

| Dispositivo / Punto | Tipo / FS | Tamaño | Uso / Disponibilidad | Observaciones |
| :--- | :--- | :--- | :--- | :--- |
| `/dev/sda1` → `/` | `ext4` | `10G` (`10.2G`) | `4.0G` usados / `5.6G` disp. (`42%`) | Partición raíz con flag de arranque (`*`) |
| `/dev/sda2` → `/home` | `ext4` | `7.3G` (`7.5G`) | `2.2M` usados / `6.9G` disp. (`1%`) | Directorios personales de usuarios |
| `/dev/sda3` → `[SWAP]` | `swap` | `2.3G` | Activa (`sw` en `/etc/fstab`) | Área de intercambio |
| `/var/log`, `/home`, `/etc` | — | — | `42M`, `252K`, `11M` | Consumo real medido con `du -sh` |

En `/etc/fstab` todas las particiones de `/dev/sda` se referencian mediante su **UUID** para evitar problemas si cambia el orden de detección de discos en el arranque.

![Inspección de discos, particiones, uso de espacio y fstab en Arturo](img/p2_01_discos_particiones.png)

---

### 2.2. Creación y montaje de volumen virtual de 150 MiB (`VOL_ARTURO`)

Para practicar la creación de sistemas de ficheros sin alterar las particiones del sistema, generamos una imagen de disco virtual de **150 MiB** en `/tmp/volumen_arturo.img`, la formateamos como `ext4` con la etiqueta **`VOL_ARTURO`**, la montamos mediante un dispositivo *loop* (`/dev/loop0`) en `/mnt/volumen_arturo`, escribimos un archivo de prueba y realizamos la limpieza completa:

```bash
# 1. Crear imagen de 150 MiB rellena de ceros
dd if=/dev/zero of=/tmp/volumen_arturo.img bs=1M count=150

# 2. Formatear en ext4 con etiqueta VOL_ARTURO
mkfs.ext4 -L VOL_ARTURO /tmp/volumen_arturo.img

# 3. Crear punto de montaje y montar como dispositivo loop
mkdir -p /mnt/volumen_arturo
mount -o loop /tmp/volumen_arturo.img /mnt/volumen_arturo

# 4. Verificar montaje, etiqueta y prueba de escritura
df -hT /mnt/volumen_arturo
lsblk -f | grep -E 'NAME|loop|VOL_ARTURO'
echo 'Prueba de volumen virtual ext4 en Arturo' > /mnt/volumen_arturo/prueba_arturo.txt
cat /mnt/volumen_arturo/prueba_arturo.txt

# 5. Desmontaje y limpieza posterior
umount /mnt/volumen_arturo
rmdir /mnt/volumen_arturo
rm -f /tmp/volumen_arturo.img
```

- El volumen montado en `/dev/loop0` muestra `136M` útiles (`125M` disponibles tras reservar el *journal* y metadatos `ext4`).
- Tras comprobar la lectura/escritura de `prueba_arturo.txt`, se desmonta con `umount`, se elimina el directorio `/mnt/volumen_arturo` y se borra la imagen temporal.

![Creación, formateo ext4, montaje loop y limpieza del volumen virtual VOL_ARTURO](img/p2_02_volumen_virtual.png)

---

## 3. Red, enrutamiento, DNS y puertos en escucha

### 3.1. Interfaces, rutas y configuración DNS

Consultamos el estado de las interfaces (`ip -br a`, `ip a show enp0s3`), la tabla de enrutamiento (`ip r`), los perfiles de NetworkManager (`nmcli con show`) y los servidores DNS activos (`/etc/resolv.conf`):

```bash
ip -br a
ip a show enp0s3
ip r
nmcli con show
cat /etc/resolv.conf
```

- **Interfaz principal:** `enp0s3` (MAC `08:00:27:a2:b0:08`), estado `UP`, dirección IPv4 **`192.168.0.207/16`** asignada dinámicamente por DHCP (`Wired connection 1`).
- **Puerta de enlace por defecto:** `192.168.0.1` vía `enp0s3` (`metric 100`).
- **Servidores DNS (`/etc/resolv.conf`):** `192.168.0.1` y `fdbb:64a4:62a6:1::1` (gestionados automáticamente por NetworkManager).

![Interfaces de red, tabla de rutas, perfiles nmcli y resolv.conf en Arturo](img/p2_03_red_interfaces_rutas.png)

### 3.2. Conectividad, resolución DNS y sockets abiertos (`ss -tulnp`)

Verificamos la conectividad hacia la puerta de enlace y el exterior, consultamos registros DNS con `dig` y `getent` (que usa `/etc/nsswitch.conf`), y listamos todos los puertos TCP/UDP en escucha con sus procesos asociados:

```bash
ping -c 3 192.168.0.1
ping -c 3 debian.org
dig +short debian.org
getent hosts debian.org
ss -tulnp
```

Resultados observados:

- **Conectividad:** `0% packet loss` tanto hacia `192.168.0.1` como hacia `debian.org` (`151.101.130.132`).
- **Resolución DNS:** `dig +short debian.org` devuelve las IPs IPv4 (`151.101.66.132`, `151.101.194.132`, `151.101.2.132`, `151.101.130.132`) y `getent hosts debian.org` resuelve los registros AAAA IPv6 (`2a04:4e42::644`, etc.).
- **Puertos en escucha (`ss -tulnp`):**
  - `TCP 22` (`0.0.0.0:22` y `[::]:22`): `sshd` (administración remota SSH).
  - `TCP 80` (`*:80`): `apache2` (servidor web instalado en la Práctica 1).
  - `TCP 631` (`127.0.0.1:631` y `[::1]:631`): `cupsd` (impresión local).
  - `UDP 5353`: `avahi-daemon` (descubrimiento mDNS en red local).

![Pruebas de conectividad, resolución DNS y puertos en escucha con ss -tulnp](img/p2_04_red_dns_puertos.png)

---

## 4. Administración remota con OpenSSH

### 4.1. Estado del servicio y parámetros efectivos (`sshd -T`)

Comprobamos que el demonio `ssh.service` está habilitado y activo, y auditamos la configuración efectiva en tiempo de ejecución mediante `sshd -T`:

```bash
systemctl status ssh --no-pager
sshd -T | grep -E '^(port|permitrootlogin|pubkeyauthentication|passwordauthentication|x11forwarding|maxauthtries)'
```

Parámetros relevantes verificados en **`Arturo`**:

| Directiva `sshd -T` | Valor activo | Significado técnico |
| :--- | :--- | :--- |
| `port` | `22` | Puerto estándar de escucha TCP |
| `permitrootlogin` | `without-password` (`prohibit-password`) | Permite acceso `root` solo mediante clave pública, bloqueando contraseña |
| `pubkeyauthentication` | `yes` | Autenticación mediante pares de claves SSH habilitada |
| `passwordauthentication` | `yes` | Autenticación por contraseña habilitada para usuarios estándar |
| `maxauthtries` | `6` | Máximo de intentos de autenticación por conexión |
| `x11forwarding` | `yes` | Reenvío de aplicaciones gráficas X11 permitido |

![Estado del servicio OpenSSH y parámetros efectivos con sshd -T](img/p2_05_ssh_estado_config.png)

### 4.2. Generación de par de claves Ed25519 y auditoría de logs (`journalctl`)

Generamos un par de claves criptográficas **Ed25519** para el usuario `root` en `/root/.ssh/id_ed25519_arturo` (con permisos `600` para la clave privada y `644` para la pública), verificamos su huella digital (`SHA256`) e inspeccionamos los eventos recientes de autenticación en el diario de `systemd`:

```bash
ssh-keygen -t ed25519 -C 'arturo@Arturo' -f /root/.ssh/id_ed25519_arturo -N ''
ls -l /root/.ssh/id_ed25519_arturo*
ssh-keygen -lf /root/.ssh/id_ed25519_arturo.pub
journalctl -u ssh -n 8 --no-pager
```

En `journalctl -u ssh` quedan registradas todas las sesiones SSH aceptadas por clave pública (`Accepted publickey for root from 192.168.0.217 ... ssh2: ED25519`) y la apertura/cierre de sesión PAM (`pam_unix(sshd:session)`).

![Generación de clave Ed25519, huella SHA256 y logs SSH en journalctl](img/p2_06_ssh_claves_logs.png)
