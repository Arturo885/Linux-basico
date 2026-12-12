# 01. Introducción a Linux

## 1. ¿Qué es GNU/Linux?

**GNU/Linux** es un sistema operativo libre, multiusuario y multitarea inspirado en la filosofía y los estándares de **UNIX** (como POSIX). En sentido estricto, **Linux** es el núcleo (*kernel*), mientras que el sistema operativo completo se construye combinando dicho núcleo con las herramientas y bibliotecas del proyecto **GNU** (compilador GCC, biblioteca estándar `glibc`, utilidades *Coreutils*, intérprete `bash`, etc.) y otros componentes de software libre (servidor gráfico, gestor de arranque, servicios de red).

### Breve contexto histórico

- **1969 — UNIX:** Desarrollado originalmente en los laboratorios Bell de AT&T por Ken Thompson y Dennis Ritchie. Introdujo conceptos clave que siguen vigentes: jerarquía única de ficheros, *"todo es un archivo"*, tuberías (*pipes*) y portabilidad gracias al lenguaje C.
- **1983 — Proyecto GNU:** Iniciado por Richard Stallman para crear un sistema operativo completamente libre compatible con UNIX, amparado por la licencia **GPL** (*GNU General Public License*). A finales de los años 80 ya existían compiladores, editores y utilidades GNU, pero faltaba un núcleo maduro.
- **1991 — Núcleo Linux:** Linus Torvalds, estudiante de la Universidad de Helsinki, publicó la primera versión del núcleo Linux (`0.01`) bajo licencia GPL. Al integrarse con las herramientas GNU, dio lugar a distribuciones completas de GNU/Linux.

---

## 2. El Kernel Linux y sus funciones

El **kernel** es el componente central del sistema operativo que se ejecuta con privilegios máximos (**modo núcleo** o *kernel space*) y actúa como intermediario entre el hardware y las aplicaciones que se ejecutan en **modo usuario** (*user space*).

### Funciones principales del núcleo

1. **Gestión de procesos y planificación (CPU):** Crea, planifica y finaliza procesos e hilos (*threads*), asignando tiempos de CPU mediante planificadores como EEVDF/CFS y gestionando señales y cambios de contexto.
2. **Gestión de memoria:** Administra la memoria RAM física y la memoria virtual (paginación, intercambio/*swap*), aislando el espacio de direcciones de cada proceso para garantizar estabilidad y seguridad.
3. **Gestión del sistema de archivos (VFS):** Proporciona una capa de abstracción (*Virtual File System*) que permite trabajar de forma uniforme con múltiples sistemas de ficheros (`ext4`, `xfs`, `btrfs`, `vfat`, `nfs`, `tmpfs`, etc.).
4. **Gestión de entrada/salida (E/S) y controladores:** Controla discos, tarjetas de red, USB y periféricos mediante módulos del kernel cargables dinámicamente (`lsmod`, `modprobe`).
5. **Pila de red:** Implementa protocolos de red (TCP/IP, UDP, ICMP, Netfilter/nftables) directamente en el núcleo para ofrecer alto rendimiento y filtrado de paquetes.
6. **Seguridad y control de acceso:** Hace cumplir permisos POSIX, capacidades (*capabilities*), espacios de nombres (*namespaces*), `cgroups` y módulos LSM como **SELinux** o **AppArmor**.

### Espacio de núcleo vs. Espacio de usuario

- **Espacio de núcleo (*Kernel Space*):** Acceso directo al hardware y a toda la memoria. Solo ejecutan aquí el propio kernel y sus módulos/controladores.
- **Espacio de usuario (*User Space*):** Donde se ejecutan la *shell*, los demonios (`sshd`, `httpd`) y las aplicaciones del usuario. Para interactuar con el hardware, deben realizar **llamadas al sistema** (*syscalls*) a través de la biblioteca estándar (`glibc`).

---

## 3. Arquitectura básica de un sistema Linux

```text
+-------------------------------------------------------------------+
|  ESPACIO DE USUARIO (User Space)                                  |
|  +-------------------------------------------------------------+  |
|  | Aplicaciones y Servicios: bash, sshd, httpd, dnf/apt, vim   |  |
|  +-------------------------------------------------------------+  |
|  | Bibliotecas del sistema: glibc, OpenSSL, zlib, PAM          |  |
|  +-------------------------------------------------------------+  |
+------------------------------|------------------------------------+
                               | Llamadas al sistema (syscalls)
+------------------------------v------------------------------------+
|  ESPACIO DE NÚCLEO (Kernel Space)                                 |
|  +-------------------------------------------------------------+  |
|  | Kernel Linux: Planificador, Memoria, VFS, Red, Controladores|  |
|  +-------------------------------------------------------------+  |
+------------------------------|------------------------------------+
                               | Interrupciones / Registros / DMA
+------------------------------v------------------------------------+
|  HARDWARE: CPU, Memoria RAM, Discos (NVMe/SATA), NIC, GPU         |
+-------------------------------------------------------------------+
```

En los sistemas modernos basados en `systemd` (como **Debian 13** y **Rocky Linux 10**), el kernel arranca el proceso con **PID 1** (`/sbin/init` → `systemd`), que se encarga de inicializar los servicios del sistema, montar los sistemas de archivos, configurar la red y gestionar los *targets* (equivalentes a los antiguos *runlevels*).

---

## 4. Estructura jerárquica del sistema de archivos (FHS)

En Linux existe un único árbol de directorios que parte de la raíz **`/`**, siguiendo el estándar **FHS** (*Filesystem Hierarchy Standard*):

| Directorio | Propósito principal |
| :--- | :--- |
| `/` | Directorio raíz del sistema; origen de toda la jerarquía. |
| `/bin` | Binarios esenciales de usuario (`ls`, `cp`, `cat`). En sistemas modernos suele ser enlace a `/usr/bin`. |
| `/sbin` | Binarios esenciales de administración del sistema (`ip`, `fdisk`, `fsck`). Suele enlazar a `/usr/sbin`. |
| `/boot` | Kernel (`vmlinuz`), imagen inicial de RAM (`initramfs`/`initrd`) y gestor de arranque (**GRUB**). |
| `/dev` | Archivos especiales de dispositivos de bloque y carácter (`/dev/sda`, `/dev/nvme0n1`, `/dev/null`). |
| `/etc` | Archivos de configuración del sistema y servicios (`/etc/fstab`, `/etc/ssh/sshd_config`, `/etc/passwd`). |
| `/home` | Directorios personales de los usuarios estándar (`/home/usuario`). |
| `/root` | Directorio personal del superusuario (`root`). |
| `/lib`, `/lib64` | Bibliotecas compartidas esenciales y módulos del kernel (`/lib/modules`). |
| `/mnt` y `/media` | Puntos de montaje temporales (`/mnt`) y para medios extraíbles automáticos (`/media`). |
| `/opt` | Software adicional o de terceros instalado fuera del gestor de paquetes estándar. |
| `/proc` | Sistema de archivos virtual con información en tiempo real de procesos y parámetros del kernel. |
| `/sys` | Sistema de archivos virtual (`sysfs`) que expone dispositivos, buses y controladores del kernel. |
| `/tmp` | Archivos temporales (generalmente limpiados al reiniciar o periódicamente). |
| `/usr` | Programas, bibliotecas y documentación compartida de usuario (`/usr/bin`, `/usr/share`). |
| `/var` | Datos variables: registros del sistema (`/var/log`), colas, cachés y bases de datos/sitios web (`/var/www`). |

---

## 5. Distribuciones Linux y familias principales

Una **distribución Linux** empaqueta el kernel Linux junto con un gestor de paquetes, un instalador, un conjunto de software preconfigurado y una política de actualizaciones y soporte.

### Familias principales

1. **Familia Debian (`.deb` / `apt`):** Incluye **Debian**, **Ubuntu**, **Linux Mint** y **Kali Linux**. Destaca por su estabilidad, enorme repositorio de paquetes y ciclos de soporte predecibles.
2. **Familia Red Hat (`.rpm` / `dnf`):** Incluye **Red Hat Enterprise Linux (RHEL)**, **Rocky Linux**, **AlmaLinux** y **Fedora**. Estándar de facto en entornos corporativos y servidores empresariales.
3. **Familia Arch (`pacman`):** Incluye **Arch Linux** y **Manjaro**. Modelo *rolling release* (actualización continua) orientado a usuarios avanzados.
4. **Familia SUSE (`.rpm` / `zypper`):** Incluye **openSUSE** y **SUSE Linux Enterprise (SLES)**, muy extendida en entornos SAP y europeos.

### Comparativa del entorno de laboratorio: Debian 13 vs. Rocky Linux 10

| Característica | Debian 13 (*Trixie*) | Rocky Linux 10 |
| :--- | :--- | :--- |
| **Familia / Origen** | Independiente (comunitaria) | Derivada binaria 100% compatible con RHEL |
| **Formato de paquete** | `.deb` | `.rpm` |
| **Gestor de paquetes** | `apt` / `dpkg` | `dnf` / `rpm` |
| **Control de acceso MAC** | AppArmor (por defecto) | SELinux (en modo `enforcing` por defecto) |
| **Cortafuegos habitual** | `nftables` / `ufw` | `firewalld` (sobre `nftables`) |
| **Configuración de red** | `/etc/network/interfaces`, `systemd-networkd` o NetworkManager | NetworkManager (`nmcli`, `/etc/NetworkManager/system-connections/`) |
| **Uso habitual en ASIR** | Servidores versátiles, servicios web, contenedores y escritorio | Servidores empresariales, infraestructura crítica y certificaciones RHEL |
