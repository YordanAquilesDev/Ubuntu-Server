# 05 - Almacenamiento y Respaldo

## Objetivo de la capa
Administrar discos, particiones y sistemas de archivos en Ubuntu Server, configurar montajes persistentes para que no se pierdan al reiniciar, controlar el uso de espacio en disco y automatizar copias de seguridad seguras y reproducibles.

---

## 1. Inspección de discos, particiones y espacio
Antes de tocar cualquier disco o diagnosticar un servidor lleno, hay que saber qué dispositivos existen y cuánto espacio ocupan.

- **Listar discos, particiones y puntos de montaje (`lsblk`):**
  ```bash
  lsblk
  lsblk -f
  ```
  *Qué hace:* muestra en forma de árbol los discos (`sda`, `sdb`, `nvme0n1`), sus particiones, su tamaño, tipo de sistema de archivos (`ext4`, `xfs`, `swap`) y su `UUID`.

  ![Captura de lsblk](../01-hardware-mv-acceso/images/lsblk.png)

- **Ver el espacio libre y usado por partición (`df`):**
  ```bash
  df -h
  ```
  *Qué hace:* muestra el espacio disponible y usado en formato legible (`-h`: MB, GB) de todos los sistemas de archivos montados.

  ![Captura de df -h](./images/df-h.png)

- **Calcular cuánto pesa una carpeta o archivo (`du`):**
  ```bash
  du -sh /var/log
  du -sh /* 2>/dev/null | sort -hr | head -n 10
  ```
  *Qué hace:* `-s` resume el total y `-h` lo muestra en GB/MB. El segundo comando encuentra los 10 directorios más pesados del sistema.

  ![Captura de du](./images/du.png)

---

## 2. Particionado y formateo de discos nuevos
Cuando agregas un disco virtual nuevo a tu VM, Linux lo detecta como un dispositivo sin formato hasta que creas su tabla de particiones y su sistema de archivos.

- **Ver tablas de particiones y crear particiones (`fdisk` / `parted`):**
  ```bash
  sudo fdisk -l
  sudo fdisk /dev/sdb
  ```
  *Qué hace:* `sudo fdisk -l` lista los discos y particiones existentes, mientras que `sudo fdisk /dev/sdb` abre el menú interactivo para crear o gestionar particiones en un disco secundario (nunca ejecutes `fdisk` sobre el disco del sistema operativo sin saber qué haces). *(Nota de práctica: para ejecutar sudo fdisk /dev/sdb necesitas tener un disco físico o virtual adicional conectado —en este caso, en tu máquina virtual—. Al crear las particiones dentro del disco /dev/sdb, el sistema las irá numerando como /dev/sdb1, /dev/sdb2, etc., según el tamaño que asignes a cada una).*

  ![Captura de fdisk](./images/fdisk.png)

  ![Captura de fdisk /dev/sdb](./images/fdisk-dsdb1.png)

- **Dar formato a una partición (`mkfs`):**
  ```bash
  sudo mkfs.ext4 /dev/sdb1
  ```
  *Qué hace:* crea un sistema de archivos `ext4` (el estándar en Ubuntu) sobre la partición `/dev/sdb1`.

  ![Captura de mkfs](./images/mkfs.png)

- **Obtener el UUID único de la partición (`blkid`):**
  ```bash
  sudo blkid /dev/sdb1
  ```
  *Qué hace:* devuelve el identificador único (`UUID`) de la partición para montarla de forma segura sin depender de si cambia de letra (`sdb` a `sdc`).

  ![Captura de blkid](./images/blkid.png)

---

## 3. Montaje temporal y permanente (`/etc/fstab`)
En Linux, los discos no usan letras como `C:` o `D:`; se "montan" dentro de una carpeta vacía (por ejemplo `/mnt/datos` o `/srv/backups`).

- **Montaje y desmontaje manual (temporal, se pierde al reiniciar):**
  ```bash
  sudo mkdir -p /mnt/datos
  sudo mount /dev/sdb1 /mnt/datos
  sudo umount /mnt/datos
  ```
  *(Nota de práctica: puedes omitir este paso temporal si vas directo a configurar el montaje persistente en `/etc/fstab` cuando dispongas del disco).*

  ![Captura de mkdir y mount](./images/mkdirmnt.png)

- **Montaje automático al arrancar (`/etc/fstab`):**
  1. Edita el archivo de configuración de montajes:
     ```bash
     sudo nano /etc/fstab
     ```
  2. Agrega la línea usando el `UUID` obtenido con `blkid`:
     ```text
     UUID=tu-uuid-aqui   /mnt/datos   ext4   defaults,nofail   0   2
     ```
     *(Nota: `nofail` evita que el servidor se quede bloqueado al arrancar si el disco secundario falla o se desconecta).*
  3. **Comprobar que `/etc/fstab` no tiene errores antes de reiniciar:**
     ```bash
     sudo mount -a
     ```
     *Qué hace:* monta todo lo declarado en `/etc/fstab`. Si no devuelve ningún error, es seguro reiniciar.

---

## 4. Empaquetado, compresión y copias de seguridad (`tar`, `rsync`, `scp`)
Herramientas esenciales para respaldar configuraciones (`/etc`), bases de datos o carpetas web.

- **Empaquetar y comprimir con `tar`:**
  ```bash
  # Crear respaldo comprimido (.tar.gz) de todo el sistema de servicios/configuraciones
  sudo tar -czvf backup-etc.tar.gz /etc

  # Listar contenido sin descomprimir
  tar -tzvf backup-etc.tar.gz

  # Extraer respaldo en una ruta específica
  sudo tar -xzvf backup-etc.tar.gz -C /tmp/restauracion
  ```
  *Banderas clave:* `-c` (crear), `-x` (extraer), `-t` (listar), `-z` (comprimir con gzip), `-v` (mostrar progreso), `-f` (nombre de archivo).

  ![Captura de respaldo con tar](./images/tar-bakcup.png)

- **Sincronización incremental con `rsync`:**
  ```bash
  # Cuando se encuentran cambios, actualiza automáticamente el respaldo en la ruta especificada
  rsync -avh --delete /srv/web/ /mnt/datos/backup-web/
  ```
  *Qué hace:* copia únicamente los archivos nuevos o modificados (mucho más rápido que `cp`). `-a` conserva permisos, dueños y fechas; `--delete` borra en el destino lo que ya se borró en el origen.

- **Copiar respaldos hacia otro servidor por SSH (`scp` / `rsync` remoto):**
  ```bash
  # Enviar el backup hacia un directorio específico de un servidor externo (o traerlo invirtiendo origen y destino)
  scp backup-etc.tar.gz usuario@192.168.1.50:/home/usuario/backups/
  ```
  *Qué hace:* transfiere de forma cifrada por SSH el archivo de respaldo hacia otro equipo de la red.

---

## 5. Automatización de respaldos (`cron`)
Un respaldo que depende de que te acuerdes de hacerlo manualmente no es un respaldo confiable.

- **Editar tareas programadas del usuario o de `root`:**
  ```bash
  crontab -e
  # O para tareas con permisos de administrador:
  sudo crontab -e
  ```

- **Listar tareas programadas activas:**
  ```bash
  crontab -l
  ```

- **Ejemplo de programación en `crontab`:**
  ```text
  # Formato: minuto hora día_mes mes día_semana comando
  0 2 * * * /usr/bin/rsync -av --delete /srv/web/ /mnt/datos/backup-web/ >> /var/log/backup-web.log 2>&1
  ```
  *Qué hace:* ejecuta el respaldo automáticamente todos los días a las **02:00 AM** y guarda el registro de lo ocurrido en `/var/log/backup-web.log`.