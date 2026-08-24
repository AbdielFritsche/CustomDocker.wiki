# Arquitectura de Red y Conectividad Virtual

Esta sección detalla el diseño y la implementación de la pila de red virtual de **Vessel**, explicando cómo se logra el aislamiento en Capa 2 y Capa 3, la salida a Internet, la publicación de puertos y la resolución de nombres entre contenedores.

---

## 1. Topología General de Red

Vessel implementa un modelo de red basado en switches virtuales por software (**Linux Bridges**) e interfaces punto a punto (**veth pairs**). Cada red declarada (o la red por defecto `vessel0`) opera como un dominio de colisión y broadcast aislado en el host.

```text 
[ Host / WSL Root Network Namespace ]
   │
   ├── Linux Bridge (br_backend / 192.100.200.1/24)
   │      ├── veth0_1234 (extremo host) ───[ veth pair ]───► eth0 (192.100.200.20) [ Container: db ]
   │      └── veth0_5678 (extremo host) ───[ veth pair ]───► eth0 (192.100.200.50) [ Container: api ]
   │
   ├── User-Space TCP Proxy (:3306 ──► 192.100.200.20:3306)
   ├── Embedded DNS Server (192.100.200.1:53)
   └── Reglas iptables (NAT / MASQUERADE hacia eth0 física del Host)
```

---

## 2. Creación y Conexión de Interfaces Virtuales

El ciclo de aprovisionamiento de red para cada contenedor sigue una secuencia estricta coordinada mediante `vishvananda/netlink` y `vishvananda/netns`:

1. **Creación del Linux Bridge:** Se inicializa la interfaz bridge (`netlink.Bridge`) en el host con su IP de Gateway (ej. `192.100.200.1/24`) y se levanta (`LinkSetUp`).
2. **Generación del par `veth`:** Se crea un par de interfaces virtuales interconectadas (`veth0_<PID>` y `veth1_<PID>`).
3. **Anclaje al Switch Virtual:** El extremo maestro (`veth0_<PID>`) se asocia como esclavo del bridge (`LinkSetMaster`) y se activa en el host.
4. **Migración de Namespace:** El extremo esclavo (`veth1_<PID>`) se traslada al namespace de red del subproceso usando `LinkSetNsPid(vethCont, containerPID)`.
5. **Configuración Interna del Contenedor:**
   * La goroutine se bloquea a su hilo del SO (`runtime.LockOSThread()`).
   * Se ingresa al netns del contenedor (`netns.Set(containerNs)`).
   * Se renombra `veth1_<PID>` a `eth0`.
   * Se asigna la dirección IP estática o calculada por PID (`AddrAdd`).
   * Se levantan `eth0` y la interfaz loopback `lo`.
   * Se define la ruta predeterminada (`default via <Gateway_IP> dev eth0`).
   * Se restaura el namespace del host (`netns.Set(hostNs)`).

---

## 3. Aislamiento entre Redes y Salida a Internet

Para permitir que los contenedores accedan a Internet sin comprometer el aislamiento mutuo entre diferentes servicios, Vessel configura reglas de filtrado y enrutamiento con `sysctl` e `iptables`:

### A. Habilitación de Reenvío
Se habilita el reenvío de paquetes en el kernel del host:
```bash
sysctl -w net.ipv4.ip_forward=1
sysctl -w net.ipv4.conf.all.route_localnet=1
```
### B. Salida a Internet (NAT / Masquerade)
El tráfico originado en las subredes virtuales con destino a Internet se enmascara tras la IP pública o local del host:
```bash
iptables -t nat -A POSTROUTING -s 192.100.200.0/24 ! -o br_backend -j MASQUERADE
```

### C. Aislamiento Estricto entre Redes de Compose
Para evitar que un contenedor en `br_frontend` alcance a un contenedor en `br_backend`, se descartan los paquetes cruzados en la cadena `FORWARD`:
```bash
# Bloquear tráfico entre bridges de Compose (br_*)
iptables -I FORWARD -i br_frontend -o br_+ ! -s 192.100.100.0/24 -j DROP
iptables -I FORWARD -i br_frontend -o br_+ ! -d 192.100.100.0/24 -j DROP

# Bloquear tráfico con el bridge por defecto
iptables -I FORWARD -i br_frontend -o vessel0 -j DROP
iptables -I FORWARD -i vessel0 -o br_frontend -j DROP
```
---

## 4. Publicación de Puertos (User-Space TCP Proxy)

A diferencia de los entornos Linux tradicionales que pueden depender únicamente de reglas DNAT en `iptables`, entornos como WSL 2 requieren que un proceso en espacio de usuario mantenga un socket activo en estado `LISTEN` para que el tráfico externo (ej. Windows Relay) sea redirigido con éxito.

Vessel implementa un patrón **TCP Proxy**:
* Abre un listener en el host en `0.0.0.0:<HostPort>`.
* Al recibir una conexión entrante, establece una conexión TCP hacia `<ContainerIP>:<ContainerPort>`.
* Canaliza los bytes en ambas direcciones concurrentemente utilizando goroutines y `io.Copy`.
* Cierra adecuadamente los canales de escritura mediante `CloseWrite()` cuando un extremo finaliza la transmisión.

---

## 5. Resolución de Nombres (Embedded DNS Server)

Para permitir el descubrimiento de servicios por nombre (`ping db`, `mysql -h database`), Vessel incluye un servidor DNS interno embebido:

* **Listener UDP:** Se ejecuta en el puerto 53 del Gateway de cada bridge (ej. `192.100.200.1:53`).
* **Tabla de Registros:** Mantiene un mapa sincronizado en memoria (`map[string]string`) que asocia nombres de contenedores, IDs y alias del archivo Compose con sus direcciones IP.
* **Configuración del Contenedor:** Al iniciar, se inyecta la IP del Gateway en `/etc/resolv.conf`:
```bash
  nameserver 192.100.200.1
  nameserver 8.8.8.8
```

* **Resolución Recursiva (Fallback):** Si una consulta no coincide con un contenedor local (ej. `google.com`), el servidor reenvía la petición mediante UDP a los servidores DNS públicos (`8.8.8.8:53`).

---

## 6. Sincronización de Arranque de Red

Dado que `CLONE_NEWNET` crea un espacio de red vacío sin interfaces, el proceso hijo debe esperar a que el host configure el par `veth` antes de ejecutar el comando final. Esto se resuelve con un **Unix Pipe**:

1. El host arranca el subproceso con `cmd.Start()`.
2. El subproceso hijo queda bloqueado leyendo el descriptor de archivo del Pipe.
3. El host configura el bridge, el par `veth`, los cgroups y el proxy TCP.
4. El host escribe `"ready"` en el Pipe.
5. El hijo desbloquea la ejecución, realiza `pivot_root` y reemplaza el proceso mediante `unix.Execve`.