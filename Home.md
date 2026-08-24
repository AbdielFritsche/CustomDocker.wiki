# Vessel Engine — Documentación Técnica

Bienvenido a la documentación técnica y guía de arquitectura de **Vessel Engine**. Esta Wiki detalla el diseño de bajo nivel, las decisiones de ingeniería de sistemas y los mecanismos del kernel de Linux utilizados para construir un runtime y orquestador de contenedores desde cero en Go.

---

## Misión y Filosofía de Diseño

Vessel fue concebido para desmitificar la contenerización moderna interactuando directamente con las primitivas del sistema operativo. Sin intermediarios como Docker, containerd o runc, el motor gestiona el ciclo de vida completo del contenedor gobernando hardware, almacenamiento en capas, redes virtuales y procesos aislados.

### Stack Tecnológico Base
* **Lenguaje:** Go (Golang) — llamadas al sistema (`golang.org/x/sys/unix`) y concurrencia con goroutines y canales.
* **Aislamiento de Procesos:** Linux Namespaces (`PID`, `NET`, `UTS`, `IPC`, `Mount`).
* **Confinamiento de Raíz:** `syscall.PivotRoot` y aislamiento `MS_PRIVATE`.
* **Gobernanza de Recursos:** `cgroups v2` (`memory.max`, `pids.max`, `cpu.max`).
* **Almacenamiento:** Driver modular para Copy-on-Write (OverlayFS).
* **Networking:** Linux Bridges virtuales (`netlink`), interfaces virtuales punto a punto (`veth`), proxies TCP de espacio de usuario y DNS embebido.

---

## Diagrama del Flujo de Ejecución

El siguiente esquema resume la secuencia de eventos de bajo nivel ejecutada cuando el usuario invoca un contenedor mediante `run` o mediante el orquestador Compose:

```text
Host Linux ($ vessel run / compose up)
   │
   ├── 1. Almacenamiento (OverlayFS)
   │      ├── LowerDir (RootFS inmutable)
   │      ├── UpperDir (Capa R/W efímera/persistente) ──► MergedDir (/var/lib/vessel/...)
   │      └── WorkDir  (Kernel scratchpad)
   │
   ├── 2. Bifurcación Aislada (sys_clone / fork)
   │      ├── CLONE_NEWPID  (Árbol de procesos aislado: PID 1)
   │      ├── CLONE_NEWNET  (Pila de red independiente: eth0, lo)
   │      ├── CLONE_NEWUTS  (Hostname independiente)
   │      ├── CLONE_NEWNS   (Puntos de montaje privados)
   │      └── CLONE_NEWIPC  (Segmentos IPC y memoria compartida)
   │
   ├── 3. Sincronización e Infraestructura (Host Parent)
   │      ├── Asignación a cgroups v2 (/sys/fs/cgroup/vessel/<ID>)
   │      ├── Creación de par veth (veth0 <-> veth1) y anclaje al bridge
   │      ├── Configuración de Proxy TCP y registro DNS
   │      └── Señal 'ready' por Unix Pipe hacia el subproceso
   │
   └── 4. Encarcelamiento y Ejecución (Child Init)
          ├── Lectura de Pipe de sincronización
          ├── PivotRoot (Sustitución atómica de raíz / por MergedDir)
          ├── Montaje de /proc, /dev/pts y configuración de /etc/resolv.conf
          └── unix.Execve(command) ──► Proceso final activo
```
---

## Mapa de Navegación de la Wiki

Para explorar cada área técnica del motor, consulta los siguientes módulos de documentación:

* 📖 **[Arquitectura e Internals del Kernel](Architecture-and-Kernel-Internals)**
  * Desglose exhaustivo de llamadas al sistema (`sys_clone`, `pivot_root`, `setns`).
  * Jerarquía de `cgroups v2`, controladores de subárbol y mitigación de fork-bombs.
  * Ciclo de vida y ensamblado de capas Copy-on-Write con OverlayFS.

* 📖 **[Arquitectura de Red y Conectividad](Networking-Deep-Dive)**
  * Configuración y manipulación de switches virtuales (`netlink.Bridge`).
  * Migración de interfaces `veth` entre namespaces de red.
  * Reglas de enrutamiento NAT (`iptables`), Proxies TCP bidireccionales y Demonio DNS embebido.

* 📖 **[Referencia Completa del CLI y Compose](CLI-and-Compose-Reference)**
  * Catálogo de subcomandos (`run`, `start`, `stop`, `exec`, `logs`, `stats`, `ps`, `rm`, `network`).
  * Especificación del parser y motor declarativo `compose.yaml`.
  * Guía paso a paso del caso de validación con MySQL Server.

* 📖 **[Pruebas y Validación Técnica](Testing-and-Validation)**
  * Procedimientos de prueba para verificar PID 1 e inmutabilidad del sistema de archivos.
  * Pruebas de estrés y saturación de recursos (`memory.max` y `pids.max`).
  * Inyección dinámica de procesos en caliente con `exec` (`unix.Setns`).

---

## Requisitos de Ejecución

1. **Kernel de Linux:** Versión 5.8 o superior con soporte unificado para `cgroups v2`.
2. **Entorno:** Linux Nativo o WSL 2 (Ubuntu 22.04 LTS recomendado).
3. **Privilegios:** Requiere permisos de superusuario (`sudo`) para interactuar con descriptores de red del kernel, tablas de montaje y control groups.