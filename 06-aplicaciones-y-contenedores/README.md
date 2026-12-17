# 06 - Aplicaciones y Contenedores

## Objetivo de la capa
Desplegar y verificar aplicaciones y servicios (como servidores web o bases de datos) y gestionar cargas aisladas mediante **contenedores** en Ubuntu Server.

---

## 1. Aplicación web / servicio base (ejemplo con Nginx)
Las configuraciones de servicios tradicionales suelen encontrarse en `/etc/<servicio>/` (por ejemplo, `/etc/nginx/`).

### Instalar y verificar estado del servicio
```bash
sudo apt update
sudo apt install nginx
systemctl status nginx
```

### Validar sintaxis de configuración y recargar sin cortar conexiones
```bash
sudo nginx -t
sudo systemctl reload nginx
```

### Revisar logs del servicio o de la aplicación
```bash
sudo journalctl -u nginx -f
```

---

## 2. Contenedores con Docker

### Instalar Docker o verificar versión y servicio
```bash
sudo apt install docker.io
docker --version
systemctl status docker
```

### Buscar o descargar una imagen y listar imágenes locales
```bash
docker pull nginx:alpine
docker images
```

### Ejecutar un contenedor en segundo plano (`-d`), con nombre y mapeo de puerto (`host:contenedor`)
```bash
docker run -d --name web-demo -p 8080:80 nginx:alpine
```

### Listar contenedores activos o todos (incluidos detenidos)
```bash
docker ps
docker ps -a
```

### Ver logs, detener o eliminar un contenedor
```bash
docker logs -f web-demo
docker stop web-demo
docker rm web-demo
```