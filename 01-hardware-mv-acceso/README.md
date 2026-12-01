# 01 - Hardware / Máquina Virtual y Acceso

## Objetivo de la capa
Entender los recursos físicos/virtuales de tu servidor (CPU, RAM, disco, red) y dominar **cómo entrar de forma segura**, gestionar usuarios/privilegios y auditar quién se conecta.

---

## 1. Recursos de la Máquina Virtual (Hardware base)
Antes de instalar servicios, verifica qué "fierros" tiene asignados tu VM:

* **CPU y tiempo encendido:**
  ```bash
  uptime
  ```
  Muestra el tiempo encendido del servidor, así como también las sesiones activas en el servidor.

  ![Captura de uptime](./images/uptime.png)

  ```bash
  lscpu | head -n 15
  ```
  Obtén los datos de la CPU y quédate solo con las primeras 15 líneas.

  ![Captura de lscpu](./images/lscpu.png)

* **RAM y recursos:**
  ```bash
  free -h
  ```
  Muestra el estado de la memoria RAM.

  ![Captura de free](./images/free.png)

* **Disco y particiones:**
  ```bash
  lsblk
  ```
  Muestra las particiones del disco, tales como BIOS/EFI y almacenamiento.

  ![Captura de lsblk](./images/lsblk.png)

---

## 2. Acceso y gestión de usuarios

* **Crear usuario:**
  ```bash
  sudo useradd -m Aquiles
  ```
  *Nota:* al crear un usuario con `-m`, se genera su carpeta personal en `/home/Aquiles`. Como usas `sudo`, el sistema te pedirá tu contraseña actual para autenticarte; luego debes asignar la contraseña del nuevo usuario con `passwd`:

  ![Captura de useradd](./images/useradd.png)

  ```bash
  sudo passwd Aquiles
  ```

  ![Captura de passwd](./images/passwd.png)

* **Asignar dueño y permisos a su carpeta:**
  Luego de crear el usuario, se le asignan propiedad y permisos sobre su carpeta personal con `chown` y `chmod`:
  ```bash
  sudo chown -R Aquiles:Aquiles /home/Aquiles/
  sudo chmod 750 /home/Aquiles/
  ```
  * `chown`: cambia el propietario (y grupo) de un archivo o directorio.
  * `-R`: significa **recursivo**; aplica el cambio a la carpeta y a todo su contenido interno.
  * `Aquiles:Aquiles`: el primer `Aquiles` es el **usuario dueño** y el segundo `Aquiles` es el **grupo** (en Ubuntu, al crear el usuario suele crearse un grupo con su mismo nombre).
  * `chmod 750`: define los permisos con números (`7` = lectura/escritura/ejecución para el dueño, `5` = lectura/ejecución para el grupo, `0` = sin permisos para los demás).

  ![Captura de permisos](./images/permisos.png)

* **Dar permisos de administrador:**
  En caso de que el usuario sea un administrador (`admin`), se le agregan privilegios de `sudo` (`-aG` añade al grupo sin quitar los grupos anteriores):
  ```bash
  sudo usermod -aG sudo Aquiles
  ```

  ![Captura de usermod](./images/usermod.png)

## Sesiones activas en el servidor



* **Conexión remota con SSH:**
**SSH** (*Secure Shell*) es un protocolo de comunicación cifrada entre tu máquina local (por ejemplo, tu PC con PowerShell) y el servidor remoto para administrarlo de forma segura a distancia.
 ```bash
   ssh Aquiles@10.135.208.164
  ```
   ![Captura de usermod](./images/ssh.png)
* **Sesiones**

 ver las sesiones activas en el servidor
 ```bash
   sudo w
  ```
  ![Captura de usermod](./images/w.png)

