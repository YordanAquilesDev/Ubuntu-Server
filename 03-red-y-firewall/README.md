# RED Y FIREWAL 
## 1. Interfaces de red, IP y rutas
Entender cómo se llama tu tarjeta de red, qué IP tiene asignada y por dónde salen los paquetes hacia otros equipos o internet.

Ver interfaces, estado (UP/DOWN) y direcciones IP:
```bash
ip a
```
![Captura de ipa](./images/ipa.png)
- `lo`: interfaz *loopback* (red local interna de la propia máquina, `127.0.0.1`).
- `enp0s3` enp0s` : interfaz de red principal / salida hacia la red o internet.
- `br-044a0b3d8eb6`: interfaz *bridge* (puente virtual) creada automáticamente por Docker para una red personalizada de contenedores.
- `docker0`: interfaz *bridge* predeterminada de Docker para la red de contenedores.


Ver las interfaces en modo simplificado:
```bash
ip -br a
```
![Captura de ip-bra](./images/ip-bra.png)


Mostrar el estado de enlace (capa 2) y las direcciones MAC de las interfaces:
```bash
ip link show
```
![Captura de ip link](./images/iplink.png)


Ver tabla de enrutamiento y puerta de enlace (*gateway*):
Como se aprecia en este caso, el *default gateway* de las interfaces es la IP `10.40.177.20`.
```bash
ip r
```
![Captura de ip r](./images/ipr.png)


Activar una interfaz de red:
```bash
sudo ip link set docker0 up
```
![Captura de link set](./images/linkset.png)

Desactivar una interfaz de red:
```bash
sudo ip link set docker0 down
```
![Captura de link set down](./images/linksetdown.png)


## 2. Configuración de red en Ubuntu (Netplan)
En versiones modernas de Ubuntu Server, la configuración persistente de red suele gestionarse con Netplan (archivos YAML en `/etc/netplan/`).

Revisar archivos de configuración:
```bash
ls -la /etc/netplan/
```
![Captura de netplan](./images/netplan.png)


Revisar el contenido del archivo en la terminal (`cat` lee e imprime directamente en pantalla lo que tiene adentro el archivo, sin abrir un editor):
```bash
cat /etc/netplan/*.yaml
```
![Captura de cat](./images/cat.png)

Probar cambios de forma segura cuando escribes alguna configuración nueva:
```bash
sudo netplan try
```
![Captura de netplan try](./images/netplantry.png)


Aplicar los cambios de configuración:
```bash
sudo netplan apply
```
![Captura de netplan apply](./images/netplanapply.png)

*(Tip: `netplan try` aplica la configuración temporalmente y revierte si no confirmas, evitando quedarte sin conexión).*

## 3. Diagnóstico de conectividad y DNS
Cuando "no hay internet" o no responde un servicio, aislar el problema por capas ahorra muchísimo tiempo.

Comprobar alcance básico (ICMP) y latencia:
Test de conectividad entre equipos por IP:
```bash
ping -c 4 8.8.8.8
```
![Captura de ping](./images/ping.png)

Test de conectividad entre equipos por dominio:
```bash
ping -c 4 google.com
```
![Captura de ping dominio](./images/pingD.png)


Trazar la ruta que siguen los paquetes:
```bash
traceroute 8.8.8.8
```
![Captura de traceroute](./images/traceroute.png)

Diagnóstico continuo de ruta y pérdida de paquetes (`mtr` combina `ping` y `traceroute`; `-r` genera un reporte en texto al terminar y `-c 5` envía 5 paquetes por salto):
```bash
mtr -r -c 5 8.8.8.8
```
![Captura de mtr](./images/mtr.png)

Revisar resolución DNS y servidores de nombres:
```bash
resolvectl status
```
![Captura de resolvectl](./images/resolvectl.png)

Ver el archivo de configuración `resolv.conf`:
```bash
cat /etc/resolv.conf
```
![Captura de cat resolv.conf](./images/catresolvectl.png)

Ver las IP asociadas a un dominio con `dig` (consulta los registros DNS de un dominio; `+short` muestra solo la respuesta resumida):
```bash
dig google.com +short
```
![Captura de dig](./images/dig.png)

Similar al anterior, pero muestra el servidor DNS que respondió y la resolución del dominio (`nslookup` consulta registros DNS de forma rápida):
```bash
nslookup google.com
```
![Captura de nslookup](./images/nslookup.png)

---

## 4. Puertos abiertos, sockets y conexiones activas
Saber qué servicios están escuchando en qué puertos y qué conexiones existen en el servidor.

Ver puertos en escucha (TCP/UDP) y procesos asociados:
```bash
ss -tulnp
```
![Captura de ss](./images/ss.png)
- `-t`: sockets TCP.
- `-u`: sockets UDP.
- `-l`: solo sockets en estado de escucha (*listening*).
- `-n`: muestra direcciones IP y puertos en formato numérico (sin resolver nombres de host o servicio).
- `-p`: muestra el proceso y PID asociado al socket (suele requerir `sudo` para ver procesos de otros usuarios/root).

Ver conexiones activas y estado de sockets (resumen estadístico):
```bash
ss -s
```
![Captura de ss-s](./images/ss-s.png)

Listar sockets TCP y conexiones activas en formato numérico (`-t`: TCP, `-a`: todos los estados —escucha y establecidos—, `-n`: numérico):
```bash
ss -tan
```

Probar si un puerto remoto está abierto (desde el cliente/servidor):
```bash
nc -zv <IP_O_HOST> <PUERTO>
```
![Captura de nc](./images/nc.png)
- `-z`: modo de escaneo (*zero-I/O*), comprueba si el puerto acepta conexión sin enviar datos.
- `-v`: modo detallado (*verbose*) para ver el resultado de la prueba.
- `<IP_O_HOST>` y `<PUERTO>`: reemplaza por la dirección IP o dominio y el puerto a probar (por ejemplo, `nc -zv 127.0.0.1 22`).

---
## 5. Firewall en Ubuntu (`ufw` y `nftables`)
Controlar qué tráfico entra y sale del servidor para exponer solo lo necesario (por ejemplo, SSH y los puertos de tu aplicación).

### Firewall simplificado de Ubuntu (`ufw`)

Ver el estado del servicio de firewall (*cortafuegos*):
```bash
sudo ufw status verbose
```
![Captura de ufwstatus](./images/ufwstatus.png)

Bloquear por defecto las conexiones entrantes no permitidas explícitamente:
```bash
sudo ufw default deny incoming
```

Permitir por defecto las conexiones salientes (`outgoing`, del servidor hacia el exterior):
```bash
sudo ufw default allow outgoing
```

Permitir conexiones por *Secure Shell* (`OpenSSH`, puerto 22/TCP por defecto — hazlo antes de activar `ufw` para no perder el acceso remoto):
```bash
sudo ufw allow OpenSSH
```

Permitir conexiones entrantes al puerto `80` por protocolo `tcp` (tráfico HTTP):
```bash
sudo ufw allow 80/tcp
```

Finalmente, activar el firewall:
```bash
sudo ufw enable
```
![Captura de ufw](./images/uf.png)

### Inspeccionar reglas de bajo nivel (`nftables` / `iptables`)

Ver el conjunto completo de reglas activas en `nftables` (el *backend* moderno de filtrado de paquetes en el kernel de Linux):
```bash
sudo nft list ruleset
```
![Captura de nft](./images/nft.png)

Listar las reglas en `iptables` en formato numérico (`-n`), detallado (`-v`) y por cadenas (`-L`):
```bash
sudo iptables -L -n -v
```
![Captura de iptables](./images/iptables.png)

---

## 6. Parámetros de red en el kernel (`sysctl`)
Conectar lo que ya viste en la capa anterior con el comportamiento de red del kernel (reenvío de paquetes, protección básica, etc.).

¿Qué hace `net.ipv4.ip_forward`? Controla si el kernel de Linux reenvía paquetes IPv4 recibidos por una interfaz de red hacia otra interfaz (es decir, si actúa como *router* o puerta de enlace). Por defecto suele estar desactivado (`0`) en un servidor normal; activarlo (`1`) es necesario en escenarios como *routers*, VPN, balanceadores o redes de contenedores/NAT que enrutan tráfico entre interfaces.

Consultar el valor actual de `net.ipv4.ip_forward` (`0` = desactivado, `1` = activado):
```bash
sysctl net.ipv4.ip_forward
```

Activar el reenvío de paquetes IPv4 en caliente (en memoria; se pierde al reiniciar si no se guarda en `/etc/sysctl.conf` o `/etc/sysctl.d/`):
```bash
sudo sysctl -w net.ipv4.ip_forward=1
```
![Captura de sysctl](./images/sysctl.png)

---