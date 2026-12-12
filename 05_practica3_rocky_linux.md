# 05. Práctica 3: Rocky Linux

Documentación técnica de la **Práctica 3 (Administración de sistemas basados en RHEL)** realizada sobre **Rocky Linux 10.3 (`x86_64` minimal)** en VirtualBox (`Rocky-Arturo`).

---

## 1. Despliegue de la máquina virtual e instalación

Se crea la máquina virtual `Rocky-Arturo` en Oracle VirtualBox a partir de la imagen `Rocky-10.3-x86_64-minimal.iso` con la siguiente configuración:

| Parámetro | Valor configurado |
| :--- | :--- |
| **Nombre de la VM** | `Rocky-Arturo` |
| **Tipo de SO** | `RedHat_64` (Rocky Linux 10.3 Red Quartz) |
| **CPU y RAM** | `2` vCPU, `3072 MB` RAM |
| **Disco virtual** | `20 GB` VDI (controlador SATA, particionado automático) |
| **Red** | **Adaptador Puente (Bridged)** — `enp0s3` (`192.168.0.157/16`) |
| **Hostname** | `Arturo` |
| **Cuentas y SSH** | `root` (contraseña `usuario`, SSH permitido) y `usuario` (contraseña `usuario`, grupo `wheel`) |

---

## 2. Verificación del sistema y hostname (`Arturo`)

Tras completar la instalación y extraer la ISO, accedemos por SSH como `root@192.168.0.157` y comprobamos el nombre del host, la versión del sistema operativo y la versión del kernel:

```bash
hostnamectl
cat /etc/os-release
uname -r
```

- **Static hostname:** `Arturo`
- **Sistema operativo:** `Rocky Linux 10.3 (Red Quartz)` (`PLATFORM_ID="platform:el10"`, soporte hasta `2035-05-31`)
- **Kernel:** `6.12.0-264.16.1.el10_3.x86_64`

![Comprobación de hostnamectl, /etc/os-release y kernel en Rocky Linux 10.3](img/p3_01_sistema_hostname.png)

---

## 3. Gestión de paquetes con DNF y RPM

### 3.1. Repositorios activos y comprobación de actualizaciones

Listamos los repositorios configurados por defecto (`baseos`, `appstream`, `extras`) y consultamos los paquetes con actualizaciones disponibles mediante `dnf check-update` (código de salida `100` cuando existen actualizaciones pendientes):

```bash
dnf repolist
dnf check-update
```

![Repositorios activos y comprobación de actualizaciones con dnf](img/p3_02_dnf_repolist_update.png)

### 3.2. Habilitación del repositorio EPEL

Instalamos el paquete `epel-release` para habilitar **Extra Packages for Enterprise Linux (EPEL 10)** y verificamos que aparece en `dnf repolist`:

```bash
dnf install -y epel-release
dnf repolist
```

![Instalación de epel-release y verificación en dnf repolist](img/p3_03_epel_repo.png)

### 3.3. Búsqueda, inspección, instalación y eliminación de `tree` (`dnf` y `rpm`)

Buscamos el paquete `tree` en los repositorios, consultamos su ficha técnica con `dnf info`, lo instalamos y comprobamos su versión:

```bash
dnf search tree
dnf info tree
dnf install -y tree
tree --version
```

- **Paquete instalado:** `tree-2.1.0-8.el10.x86_64` desde el repositorio `baseos` (`56 k`).

![Búsqueda, información e instalación del paquete tree con dnf](img/p3_04_dnf_instalacion.png)

A continuación consultamos los metadatos del paquete instalado en la base de datos local RPM (`rpm -qi`), listamos los ficheros que aporta (`rpm -ql`), lo desinstalamos con `dnf remove` y verificamos su eliminación con `rpm -q`:

```bash
rpm -qi tree
rpm -ql tree
dnf remove -y tree
rpm -q tree
```

![Consultas rpm -qi, rpm -ql y desinstalación con dnf remove](img/p3_05_rpm_consultas.png)

---

## 4. Configuración de red con NetworkManager (`nmcli` y `nmtui`)

### 4.1. Estado de red, perfiles e IP (`nmcli` e `ip`)

Comprobamos el estado global de NetworkManager, los dispositivos físicos, los perfiles de conexión, la dirección IPv4 de `enp0s3` y la tabla de rutas:

```bash
nmcli general status
nmcli device status
nmcli connection show
ip -4 a show enp0s3
ip r
```

- **Interfaz activa:** `enp0s3` (`ethernet`, estado `conectado`), IPv4 `192.168.0.157/16` (DHCP).
- **Puerta de enlace predeterminada:** `192.168.0.1` (`metric 100`).

![Estado de NetworkManager, perfiles nmcli e IP/rutas en Arturo](img/p3_06_nmcli_estado.png)

### 4.2. Configuración interactiva con `nmtui`

Abrimos la herramienta en modo texto **NetworkManager TUI** (`nmtui`) para inspeccionar el menú principal y acceder a la edición del perfil `enp0s3`:

```bash
nmtui
```

![Menú principal de NetworkManager TUI (nmtui) en Arturo](img/p3_07_nmtui_menu.png)

Dentro de **Modificar una conexión → `enp0s3`** verificamos el dispositivo asociado (`08:00:27:E5:39:14`), el método IPv4/IPv6 automático y las opciones de arranque automático:

![Edición de la conexión enp0s3 en nmtui](img/p3_08_nmtui_red.png)

### 4.3. Configuración de DNS y verificación de conectividad

Configuramos los servidores DNS públicos (`1.1.1.1` y `8.8.8.8`) sobre el perfil `enp0s3`, reactivamos la conexión y comprobamos `/etc/resolv.conf`, el `ping` a la puerta de enlace (`192.168.0.1`), el `ping` exterior (`rockylinux.org`) y la resolución de nombres con `getent hosts`:

```bash
nmcli con mod enp0s3 ipv4.dns "1.1.1.1 8.8.8.8"
nmcli con up enp0s3
nmcli dev show enp0s3 | grep -i DNS
cat /etc/resolv.conf
ping -c 3 192.168.0.1
ping -c 3 rockylinux.org
getent hosts rockylinux.org
```

![Verificación de DNS configurado, /etc/resolv.conf, ping y getent hosts](img/p3_09_red_verificacion.png)
