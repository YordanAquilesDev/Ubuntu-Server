# 04 - Servicios y Procesos

## Objetivo de la capa
Comprender cómo corren los procesos en Ubuntu Server, administrar demonios mediante `systemd` y diagnosticar fallos revisando registros con `journalctl`[cite: 1, 2].

---

## Conceptos clave antes de los comandos
* **Proceso vs. Servicio (demonio):** un **proceso** es cualquier programa en ejecución en la memoria y la CPU, identificado con un número único llamado **PID** (*Process ID*)[cite: 2]. Un **servicio** (o *demonio*) es un proceso que corre en segundo plano, normalmente sin depender de una sesión interactiva tuya, y que suele ser gestionado por `systemd` para arrancar, detenerse o reiniciarse de forma ordenada[cite: 2].
* **Señales al detener un proceso:** `kill <PID>` envía por defecto la señal `SIGTERM` (15), pidiendo al programa que cierre bien sus archivos y conexiones[cite: 2]. `sudo kill -9 <PID>` envía `SIGKILL` (9), que corta el proceso de inmediato sin darle tiempo a limpiar; úsalo solo cuando el proceso esté colgado y no responda[cite: 2].
* **Configuración vs. Logs:** los archivos de configuración de los servicios suelen estar en `/etc/<servicio>/`, mientras que los mensajes de actividad y errores quedan registrados para su diagnóstico[cite: 1, 2].

---

## 1. Procesos
- **Ver procesos en tiempo real:**
  ```bash
  top
  ```
  Abre una vista interactiva y actualizada en vivo de los procesos activos, el uso de CPU y memoria, y la carga general del sistema (útil para detectar picos de consumo; si tienes `htop` instalado, ofrece una interfaz más visual)[cite: 1, 2].
  ![](./images/top.png)

- **Listar procesos y filtrar por nombre:**
  ```bash
  ps aux | grep <nombre_proceso>
  ```
  `ps aux` muestra una fotografía instantánea de los procesos en ejecución (usuario, PID, %CPU, %MEM, estado y comando), y `| grep <nombre_proceso>` filtra solo las líneas que coinciden con el nombre que buscas (por ejemplo, `postgres` o `nginx`) para encontrar su PID[cite: 1, 2].
  ![](./images/pspostgres.png)

- **Detener un proceso por PID:**
  ```bash
  kill <PID>
  sudo kill -9 <PID>
  ```
  Primero intenta cerrar con `kill <PID>` para que el proceso termine limpiamente[cite: 2]. Si no se detiene o necesitas privilegios sobre un proceso de otro usuario/sistema, recurre a `sudo kill -9 <PID>` sabiendo que es una terminación forzada[cite: 1, 2].
  ![](./images/kill.png)

---

## 2. Servicios (`systemd`)
Las configuraciones de cada servicio suelen ubicarse en `/etc/<servicio>/`[cite: 1, 2]. Antes de cambiar un ajuste importante, conviene hacer una copia de respaldo del archivo de configuración y revisar su estado actual.

- **Consultar estado:**
  ```bash
  systemctl status <servicio>
  ```
  Muestra si el servicio está activo (`active (running)`), detenido o fallido (`failed`), su PID principal, si está habilitado en el arranque y las últimas líneas de registro recientes[cite: 1, 2].
  ![](./images/status.png)

- **Arrancar, detener, reiniciar y recargar:**
  ```bash
  sudo systemctl start <servicio>
  sudo systemctl stop <servicio>
  sudo systemctl restart <servicio>
  sudo systemctl reload <servicio>
  ```
  Usa `start` para iniciar un servicio detenido, `stop` para apagarlo y `restart` para detenerlo y volverlo a levantar (necesario cuando cambias parámetros que el demonio lee al iniciar)[cite: 1, 2]. Usa `reload` cuando solo modificaste configuración y el servicio soporta recargarla sin cortar conexiones activas[cite: 1, 2].
  ![](./images/systemctl.png)

- **Activar o desactivar en el arranque:**
  ```bash
  sudo systemctl enable <servicio>
  sudo systemctl disable <servicio>
  ```
  `enable` crea los enlaces necesarios para que el servicio inicie automáticamente cuando arranca Ubuntu Server; `disable` quita ese inicio automático (no detiene el servicio en ese momento, solo evita que arranque solo en el próximo inicio)[cite: 1, 2].
  ![](./images/enable-disable.png)

---

## 3. Logs y diagnóstico
Cuando un servicio no arranca, se cae o responde mal, revisar los registros evita adivinar qué está pasando[cite: 2].

- **Logs de un servicio y seguimiento en vivo:**
  ```bash
  sudo journalctl -u <servicio>
  sudo journalctl -u <servicio> -f  # Muestra los registros más recientes y sigue llegando nuevos
  ```
  Con `-u <servicio>` filtras los mensajes correspondientes a esa unidad de `systemd`, y con `-f` (*follow*) mantienes la consola escuchando nuevas líneas en tiempo real (muy útil mientras pruebas un `restart` o `reload` en otra terminal)[cite: 1, 2, 3].
  ![](./images/journalectl.png)

- **Errores de un servicio:**
  ```bash
  sudo journalctl -u <servicio> -p err
  ```
  Con `-p err` (*priority error*) acotas la salida a los mensajes de error de ese servicio para ir directo al fallo en lugar de leer todo el historial[cite: 1, 2].
  ![](./images/journalctl-p.png)