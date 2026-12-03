# 02 - OS Kernel y Permisos

## Objetivo de la capa
Comprender cómo funciona el núcleo de Linux y el entorno de Ubuntu por debajo, cómo se organiza el sistema de archivos, cómo funcionan los permisos y la propiedad, cómo operan las variables de entorno y cómo administrar paquetes del sistema.

---
## 1. Kernel, arquitectura y módulos del sistema
Revisa la versión del kernel, los mensajes del arranque, los módulos cargados y los parámetros activos del sistema.

- **Versión del kernel y sistema operativo:**
  ```bash
  uname -r
  uname -a
  cat /etc/os-release
  ```
  * `uname -r`: muestra solo la versión del kernel (núcleo) de Linux.
  * `uname -a`: muestra toda la información del sistema (kernel, nombre del equipo, arquitectura como `x86_64`, fecha, etc.).
  * `cat /etc/os-release`: muestra el nombre y versión de tu distribución (por ejemplo, Ubuntu).

  ![Captura de permisos](./images/uname.png)

- **Mensajes recientes del kernel:**
  ```bash
  sudo dmesg -T | tail -n 30
  ```
  * `dmesg`: muestra los mensajes del búfer del kernel (arranque, hardware, controladores).
  * `-T`: convierte las marcas de tiempo a fecha y hora legibles.
  * `|`: tubería (*pipe*); envía la salida del comando de la izquierda como entrada al de la derecha.
  * `tail -n 30`: se queda solo con las últimas 30 líneas.

  ![Captura de permisos](./images/dmesg.png)

- **Módulos del kernel (`lsmod`, `modinfo`, `modprobe`):**
  Listar los módulos (controladores/funciones) cargados actualmente en el kernel:
  ```bash
  lsmod
  ```
  ![Captura de permisos](./images/lsmod.png)

  Mostrar información detallada de un módulo (`veth` = *Virtual Ethernet*, interfaz de red virtual usada en contenedores/redes):
  ```bash
  modinfo veth
  ```
  ![Captura de permisos](./images/modinfo.png)

  Cargar el módulo `veth` en el kernel:
  ```bash
  sudo modprobe veth
  ```
  ![Captura de permisos](./images/modprobe.png)

  Comprobar que el módulo quedó cargado filtrando con `grep`:
  ```bash
  lsmod | grep veth
  ```
  * `grep veth`: filtra y muestra solo las líneas que contienen `veth`.

  ![Captura de permisos](./images/lsmodgrep.png)

- **Parámetros del kernel en tiempo de ejecución (`sysctl`):**
  Consultar un parámetro activo del kernel (`ip_forward` controla si el sistema reenvía paquetes entre interfaces de red):
  ```bash
  sysctl -a | grep ip_forward
  ```
  * `sysctl -a`: lista todos los parámetros del kernel disponibles en tiempo de ejecución.

  ![Captura de permisos](./images/sysctl.png)

  Cargar configuraciones desde `/etc/sysctl.conf` (y `/etc/sysctl.d/*.conf`):
  ```bash
  sudo sysctl -p
  ```
  *(Nota: `sysctl -p` aplica los cambios guardados en los archivos de configuración de `sysctl`. Si quieres cambiar un valor al vuelo en la sesión actual, por ejemplo activar `ip_forward`, se usa `sudo sysctl -w net.ipv4.ip_forward=1`).*

---

## 2. Jerarquía de directorios (FHS) y navegación
Conocer las rutas estándar evita perder tiempo buscando archivos y ayuda a no tocar rutas críticas sin cuidado.

- **Rutas clave:**
  - `/` : raíz del sistema de archivos (de aquí cuelga todo).
  - `/etc` : archivos de configuración del sistema y servicios.
  - `/var` : datos variables (registros en `/var/log`, caché, colas).
  - `/home` : directorios personales de usuarios normales.
  - `/root` : directorio personal del usuario `root`.
  - `/tmp` : archivos temporales.
  - `/opt` y `/srv` : software adicional y datos servidos por aplicaciones o servicios.
  - `/proc` y `/sys` : sistemas de archivos virtuales con información del kernel y del hardware en tiempo real.

- **Navegación y búsqueda:**
  Ver tu ubicación actual en el sistema de archivos:
  ```bash
  pwd
  ```
  ![Captura de permisos](./images/pwd.png)

  Listar archivos y carpetas, incluyendo los ocultos (los que empiezan con `.`):
  ```bash
  ls -la
  ```
  * `-l`: formato largo (permisos, dueño, tamaño, fecha).
  * `-a`: incluye archivos ocultos.

  ![Captura de permisos](./images/ls-la.png)

  Ver la ruta del ejecutable que se usará al correr un comando:
  ```bash
  which <comando>
  ```
  ![Captura de permisos](./images/which.png)

  Buscar archivos que terminen en `.conf` dentro de `/etc`:
  ```bash
  find /etc -name "*.conf" 2>/dev/null
  ```
  * `find /etc`: busca a partir de `/etc` y sus subcarpetas.
  * `-name "*.conf"`: filtra por nombre que termine en `.conf`.
  * `2>/dev/null`: oculta los mensajes de error (como "Permiso denegado") enviándolos al vacío.

  ![Captura de permisos](./images/find.png)

---


## 3. Permisos, propiedad y `umask`
En Linux, cada archivo o carpeta tiene permisos de lectura (`r`), escritura (`w`) y ejecución (`x`) para dueño (`u`), grupo (`g`) y otros (`o`).

- **Ver permisos, dueño y metadatos:**
  Listar de manera detallada la información de la carpeta o archivo:
  ```bash
  ls -la backends
  ```
  ![Captura de permisos](./images/ls-la-back.png)

  Ver el estado y metadatos del archivo o carpeta:
  ```bash
  stat /ruta/al/archivo
  ```
  ![Captura de permisos](./images/stat.png)

- **Cambiar permisos (`chmod`):**
  Crear un archivo de prueba con `sudo`:
  ```bash
  sudo touch test.txt
  ```
  Ver los permisos que tiene
  
  ![Captura de permisos](./images/test.png)

  Reasignar sus permisos en modo numérico:
  - `6`: lectura y escritura para el dueño (`u`)
  - `4`: lectura para el grupo (`g`)
  - `0`: sin permisos para otros (`o`)
  ```bash
  chmod 640 archivo.txt
  ```
  ![Captura de permisos](./images/chmod.png)

  Luego reasignar otros permisos en modo numérico:
  - `7`: lectura, escritura y ejecución para el dueño (`u`)
  - `5`: lectura y ejecución para el grupo (`g`)
  - `0`: nada para otros (`o`)
  ```bash
  chmod 750 test.txt
  ```
  ![Captura de permisos](./images/chmod750.png)

  Quitar o agregar un permiso (por ejemplo, dar permiso de ejecución con `+x`):
  ```bash
  chmod +x script.sh
  ```
  ![Captura de permisos](./images/+-x.png)

- **Cambiar dueño y grupo (`chown`):**
  Cambiar de dueño y grupo de `root` a `Aquiles`:
  ```bash
  sudo chown Aquiles:Aquiles test.txt
  ```
  ![Captura de permisos](./images/chown.png)

  La opción `-R` significa **recursivo**: aplica el cambio de dueño y grupo a una carpeta y a todo lo que haya dentro (en un solo archivo como `test.txt` no tiene subcarpetas que recorrer, pero es muy útil en directorios completos, por ejemplo: `sudo chown -R Aquiles:Aquiles /ruta/carpeta/`):
  ```bash
  sudo chown -R Aquiles:Aquiles test.txt
  ```
  ![Captura de permisos](./images/chown-R.png)

- **Permisos por defecto al crear archivos (`umask`):**
  Ver la máscara de permisos por defecto de la carpeta o sesión actual (en tu caso salió `0002`, que define qué permisos se restan por defecto al crear archivos o carpetas nuevas):
  ```bash
  umask
  ```
  ![Captura de permisos](./images/umask.png)

- **Permisos especiales:**
  - `setuid` (`4xxx`), `setgid` (`2xxx`) y `sticky bit` (`1xxx`, como en `/tmp`).

---

## 4. Variables de entorno y `PATH`
Definen dónde busca el shell los ejecutables y qué valores heredan los procesos.

```bash
echo $PATH
echo $USER
echo $HOME
env
export MI_VAR="valor"
```
![Captura de echo](./images/echo$.png)

---

## 5. Gestión de paquetes en Ubuntu (`apt` / `dpkg`)
Actualiza índices, instala herramientas base y consulta paquetes instalados mediante `apt` (*Advanced Package Tool*, el gestor de paquetes de Ubuntu) y `dpkg` (el gestor base de paquetes `.deb`).

* **Actualizar la lista de paquetes disponibles:**
  ```bash
  sudo apt update
  ```
  *Qué hace:* consulta los repositorios de Ubuntu y actualiza el índice local de versiones disponibles (no actualiza módulos del sistema ni instala programas todavía).

  ![Captura de apt update](./images/update.png)

* **Actualizar los paquetes instalados en el sistema:**
  ```bash
  sudo apt upgrade -y
  ```
  *Qué hace:* descarga e instala las versiones más recientes de todos los paquetes y servicios ya instalados en el sistema (`-y` responde "sí" automáticamente a la confirmación).

  ![Captura de apt upgrade](./images/upgrade.png)

* **Instalar paquetes desde los repositorios oficiales:**
  ```bash
  sudo apt install samba
  ```
  *Qué hace:* descarga e instala un paquete y sus dependencias desde los repositorios de Ubuntu (por ejemplo: `samba` para compartir archivos SMB, `cups` para impresión, `bind9` para DNS, `nginx` para servidor web o `docker.io` para contenedores).

  ![Captura de apt install](./images/smb.png)

* **Buscar paquetes disponibles por palabra clave:**
  ```bash
  apt search samba
  ```
  *Qué hace:* busca coincidencias en los nombres y descripciones de paquetes disponibles en los repositorios (por ejemplo, `apt search nginx`).*

  ![Captura de apt search](./images/search.png)

* **Consultar si un paquete está instalado (`dpkg` + `grep`):**
  ```bash
  dpkg -l | grep 3cpio
  ```
  *Qué hace:* `dpkg -l` lista todos los paquetes instalados en el sistema y `| grep <paquete>` filtra la salida para mostrar solo el paquete buscado.

  ![Captura de dpkg y grep](./images/dpkg.png)

