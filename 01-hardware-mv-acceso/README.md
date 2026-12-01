# 01 - Hardware / Máquina Virtual y Acceso

## Objetivo de la capa
Entender los recursos físicos/virtuales de tu servidor (CPU, RAM, disco, red) y dominar **cómo entrar de forma segura**, gestionar usuarios/privilegios y auditar quién se conecta.

---

## 1. Recursos de la Máquina Virtual (Hardware base)
Antes de instalar servicios, verifica qué "fierros" tiene asignados tu VM:

* **CPU y tiempo encendido:**
  ```bash
  uptime
Muestra el tiempo encendido del servidor 
```bash
  lscpu | head -n 15
 
