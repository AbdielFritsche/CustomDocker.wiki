# Pruebas y Validación Técnica

Esta guía describe los procedimientos paso a paso para verificar el aislamiento del kernel, la gobernanza de hardware con **cgroups v2**, la inmutabilidad de capas con **OverlayFS**, la pila de red virtual y la inyección dinámica de procesos en **Vessel**.

---

## 1. Requisitos Previos

Antes de ejecutar las pruebas, compile el binario y asegúrese de contar con la imagen base de prueba:

```bash
# 1. Compilar el ejecutable
go build -o vessel cmd/vessel/main.go

# 2. Descargar y descomprimir rootfs base (Alpine Linux)
mkdir -p assets/alpine
curl -sL https://dl-cdn.alpinelinux.org/alpine/v3.19/releases/x86_64/alpine-minirootfs-3.19.1-x86_64.tar.gz | tar -xz -C assets/alpine
```

---

## 2. Aislamiento por Linux Namespaces

### A. Aislamiento de Procesos (PID Namespace)
Verifica que el proceso principal del contenedor se ejecute como PID 1 y no tenga visibilidad de los procesos del host.

1. Inicie una sesión interactiva:
   ```bash
   sudo ./vessel run --image assets/alpine /bin/sh
   ```

2. Dentro del contenedor, inspeccione la tabla de procesos:
   ```bash
   ps aux
   ```

* **Resultado esperado:** Únicamente se listan los procesos internos (`/bin/sh` como PID 1 y `ps aux`). Los cientos de procesos del sistema anfitrión permanecen invisibles.

---

### B. Aislamiento de Hostname (UTS Namespace)
Verifica que el cambio de nombre de host dentro de la jaula no afecte al sistema anfitrión.

1. Dentro de la sesión del contenedor:
   ```bash
   hostname
   ```
   * **Resultado esperado:** Retorna `minidocker` (o el hostname asignado al contenedor).

2. Compruebe en una terminal separada del host:
   ```bash
   hostname
   ```
   * **Resultado esperado:** Conserva intacto el nombre original de la máquina anfitriona.

---

### C. Confinamiento de Raíz (Mount Namespace y `pivot_root`)
Verifica que el árbol de directorios raíz (`/`) haya sido intercambiado atómicamente y no sea posible escapar hacia el filesystem del host.

1. Dentro del contenedor, intente acceder a rutas de configuración de Vessel en el host:
   ```bash
   ls -la /var/lib/minidocker/containers/
   ```
* **Resultado esperado:** `ls: /var/lib/minidocker/containers/: No such file or directory`. La jerarquía del host no existe dentro de la raíz aislada.

---

## 3. Gobernanza de Hardware con cgroups v2

### A. Restricción de Procesos y Protección Anti-Fork Bomb (`pids.max`)
Verifica que el contenedor bloquee la creación indiscriminada de subprocesos cuando se alcanza el límite configurado.

1. Inicie un contenedor restringido a un máximo de 10 tareas:
   ```bash
   sudo ./vessel run --pids-max 10 --image assets/alpine /bin/sh
   ```

2. Detone un bucle de subprocesos en segundo plano:
   ```bash
   for i in $(seq 1 20); do sleep 60 & done
   ```

* **Resultado esperado:** 
  ```bash
  /bin/sh: can't fork: Resource temporarily unavailable
  ```
  El kernel bloquea la llamada `clone`/`fork` inmediatamente al superar los 10 procesos, protegiendo la tabla de procesos del host.

---

### B. Límite de Memoria y Activación del OOM Killer (`memory.max`)
Verifica que el subsistema de memoria liquide de forma atómica a los procesos que intenten saturar la RAM por encima del umbral.

1. Inicie un contenedor con 50 MB de memoria máxima:
   ```bash
   sudo ./vessel run --memory 50 --image assets/alpine /bin/sh
   ```

2. Intente asignar 80 MB de memoria directamente en la memoria volátil compartida (`/dev/shm`):
   ```bash
   dd if=/dev/zero of=/dev/shm/test bs=1M count=80
   ```

* **Resultado esperado:** 
  ```bash
  Killed
  ```
  El kernel activa el *Out Of Memory Killer*, cerrando el proceso sin congelar el sistema host.

---

## 4. Inmutabilidad del Sistema de Archivos (OverlayFS)

Verifica que las modificaciones en caliente queden confinadas a la capa de escritura (`upperdir`) sin alterar la imagen base (`lowerdir`).

1. Inicie un contenedor y cree un archivo en la raíz:
   ```bash
   sudo ./vessel run --image assets/alpine /bin/sh
   ```
   Dentro de la jaula:
   ```bash
   echo "prueba de aislamiento" > /test_file.txt
   ls -la /test_file.txt
   exit
   ```

2. En la terminal del anfitrión, verifique el contenido de la carpeta base:
   ```bash
   ls assets/alpine/test_file.txt
   ```

* **Resultado esperado:** `ls: cannot access 'assets/alpine/test_file.txt': No such file or directory`. La imagen base permanece intacta e inmutable.

---

## 5. Inyección Dinámica de Procesos (`vessel exec`)

Verifica la capacidad de adjuntar nuevos procesos a los namespaces de un contenedor en ejecución en caliente usando `unix.Setns`.

1. **Terminal 1 (Host):** Inicie un contenedor en ejecución continua:
   ```bash
   sudo ./vessel run --name test_exec --image assets/alpine /bin/sh
   ```
   Dentro de la jaula, cree una marca en memoria y levante un proceso:
   ```bash
   echo "CONTEXTO_VESSEL_ACTIVO" > /tmp/token.txt
   sleep 9999 &
   ```

2. **Terminal 2 (Host):** Inyecte una nueva shell mediante `exec`:
   ```bash
   sudo ./vessel exec test_exec /bin/sh
   ```

3. **Validaciones en la nueva shell (Terminal 2):**
   * **Filesystem:** `cat /tmp/token.txt` $\longrightarrow$ Muestra `CONTEXTO_VESSEL_ACTIVO`.
   * **Procesos:** `ps aux` $\longrightarrow$ Muestra el PID 1 original, el subproceso `sleep 9999` y la nueva shell `/bin/sh`.

---

## 6. Conectividad de Red y Enrutamiento Virtual

Verifica la pila de red virtual (`veth`, Linux Bridge, NAT y DNS embebido).

1. Inicie un contenedor con reenvío de puertos TCP:
   ```bash
   sudo ./vessel run --name net_test -p 8080:80 --image assets/alpine /bin/sh
   ```

2. **Validaciones internas en el contenedor:**
   * **Interfaz Virtual:** `ip addr show eth0` $\longrightarrow$ Muestra interfaz en estado `UP` con IP privada asignada (ej. `172.19.0.2/16`).
   * **Ruta Predeterminada:** `ip route` $\longrightarrow$ Muestra `default via 172.19.0.1 dev eth0`.
   * **Comunicación con Host:** `ping -c 2 172.19.0.1` $\longrightarrow$ `0% packet loss`.
   * **Salida a Internet (NAT):** `ping -c 2 8.8.8.8` $\longrightarrow$ Paquetes transmitidos con éxito mediante reglas `MASQUERADE`.
   * **Resolución de Nombres:** `ping -c 2 google.com` $\longrightarrow$ Resuelve nombre de dominio a IP pública.

3. **Validación de Proxy TCP desde el Host:**
   * En el contenedor, levante un listener temporal:
     ```bash
     nc -l -p 80
     ```
   * En el host, compruebe la conectividad hacia el puerto publicado:
     ```bash
     nc -zv 127.0.0.1 8080
     ```
     * **Resultado esperado:** `Connection to 127.0.0.1 8080 port [tcp/http-alt] succeeded!`.

---

## 7. Telemetría de Recursos en Tiempo Real (`vessel stats`)

Verifica la recolección dinámica de métricas directamente desde `/sys/fs/cgroup/minidocker/<ID>/`.

1. **Terminal 1:** Inicie un contenedor con límite de memoria y genere carga de CPU:
   ```bash
   sudo ./vessel run --name stress_cpu -m 128 --image assets/alpine /bin/sh -c "while true; do :; done"
   ```

2. **Terminal 2:** Inspeccione el consumo en vivo:
   ```bash
   sudo ./vessel stats stress_cpu
   ```

* **Resultado esperado:** El monitor tabular se actualiza cada segundo reflejando:
  * **CPU %:** Crecimiento cercano al `100.00%`.
  * **MEM USAGE / LIMIT:** Uso actual en MB frente al límite de 128 MB.
  * **PIDS:** Conteo exacto de subprocesos activos en el cgroup.