# 04 - Servicios y Procesos

## Objetivo de la capa
Comprender cómo corren los procesos en Ubuntu Server, administrar demonios mediante `systemd` y diagnosticar fallos revisando registros con `journalctl`.

---

## 1. Procesos
* **Ver procesos en tiempo real:**
  ```bash
  top
  ```
* **Listar procesos y filtrar por nombre:**
  ```bash
  ps aux | grep <nombre_proceso>
  ```
* **Detener un proceso por PID:**
  ```bash
  kill <PID>
  sudo kill -9 <PID>
  ```

---

## 2. Servicios (`systemd`)
Las configuraciones de cada servicio suelen ubicarse en `/etc/<servicio>/`.

* **Consultar estado:**
  ```bash
  systemctl status <servicio>
  ```
* **Arrancar, detener, reiniciar y recargar:**
  ```bash
  sudo systemctl start <servicio>
  sudo systemctl stop <servicio>
  sudo systemctl restart <servicio>
  sudo systemctl reload <servicio>
  ```
* **Activar o desactivar en el arranque:**
  ```bash
  sudo systemctl enable <servicio>
  sudo systemctl disable <servicio>
  ```

---

## 3. Logs y diagnóstico
* **Logs de un servicio y seguimiento en vivo:**
  ```bash
  sudo journalctl -u <servicio>
  sudo journalctl -u <servicio> -f
  ```
* **Errores de un servicio:**
  ```bash
  sudo journalctl -u <servicio> -p err
  ```
