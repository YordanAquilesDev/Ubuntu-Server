# Ubuntu-Server-Linux(Debian)

Cuaderno de notas y prácticas de administración de **Ubuntu Server** (basado en la familia Debian), enfocado en mantener sistemas seguros, estables, observables y reproducibles en una máquina virtual (VM).

## Mapa de capas del cuaderno

* **00-comandos-y-utilidades/**: anatomía de comandos, tuberías (`|`), filtros (`grep`), lectura rápida y comandos anotados.
* **01-hardware-mv-acceso/**: recursos de la VM (`uptime`, `lscpu`, `free -h`, `lsblk`), creación de usuarios (`useradd`, `passwd`), propiedad/permisos iniciales (`chown`, `chmod`) y privilegios administrativos (`usermod -aG sudo`).
* **02-os-kernel-y-permisos/**: versión del kernel (`uname -r`), jerarquía de directorios (`/`, `/etc`, `/var`, `/home`, `/root`, `/tmp`, `/opt`, `/srv`, `/proc`, `/sys`), permisos (`rwx`, `chmod`, `chown -R`, `umask`) y gestión de paquetes (`apt`, `dpkg`).
* **03-red-y-firewall/**: direcciones IP, rutas, puertos/sockets, configuración de red y reglas de firewall.
* **04-servicios-y-procesos/**: demonios en segundo plano, unidades de servicio, configuraciones en `/etc/<servicio>/` y registros.
* **05-almacenamiento-y-respaldos/**: discos, particiones, montajes, espacio y copias de seguridad/automatización.
* **06-aplicaciones-y-contenedores/**: servicios web/APIs, bases de datos, contenedores y verificación de servicios.

## Lo aprendido hasta el momento

* **Recursos y diagnóstico base de la VM:** inspección de tiempo encendido y carga (`uptime`), procesador (`lscpu | head -n 15`), memoria RAM (`free -h`) y discos/particiones (`lsblk`).
* **Gestión de usuarios y privilegios:** creación de usuarios con directorio personal (`useradd -m`), asignación de contraseña (`passwd`) y concesión de permisos administrativos mediante el grupo `sudo` (`usermod -aG sudo`).
* **Permisos, propiedad y `umask`:** control de lectura (`r`), escritura (`w`) y ejecución (`x`) para dueño (`u`), grupo (`g`) y otros (`o`) con `chmod` (numérico como `640` o `750`, y simbólico como `+x`), cambio de propietario/grupo recursivo con `chown -R usuario:grupo`, inspección con `ls -la` y `stat`, y revisión de máscara por defecto con `umask`.
* **Gestión de paquetes (`apt` y `dpkg`):** actualización del índice local de repositorios (`sudo apt update`), actualización de paquetes instalados (`sudo apt upgrade -y`), instalación de paquetes desde repositorios (`sudo apt install <paquete>`), búsqueda en repositorios (`apt search <palabra>`) y consulta de paquetes instalados (`dpkg -l | grep <paquete>`).
