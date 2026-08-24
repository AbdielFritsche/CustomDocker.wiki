# Arquitectura e Internals del Kernel de Vessel

Esta sección describe a bajo nivel cómo **Vessel** interactúa con las primitivas del kernel de Linux para crear jaulas de ejecución seguras, gestionar recursos de hardware y manipular sistemas de archivos sin depender de herramientas de usuario intermedias.

---

## 1. Ciclo de Aislamiento por Namespaces

Vessel aísla los recursos del sistema operativo invocando `sys_clone` a través de los atributos de proceso de Go (`SysProcAttr`):

*   **`CLONE_NEWPID`:** El proceso hijo se convierte en el PID 1 de su propio árbol de tareas. Todas las llamadas de introspección (`/proc`) quedan confinadas a sus subprocesos dependientes.
*   **`CLONE_NEWNS` (Mount):** Crea una tabla de montajes privada. Para evitar que las operaciones de montaje se propaguen al anfitrión, Vessel convierte recursivamente la raíz a privada (`MS_REC | MS_PRIVATE`)}.
*   **`CLONE_NEWNET`:** Desvincula al contenedor de las interfaces de red del host, otorgándole una interfaz de loopback `lo` aislada y un extremo de par virtual `veth` (`eth0`).
*   **`CLONE_NEWUTS`:** Permite asignar un hostname independiente (`minidocker`/`vessel`) sin alterar el nombre de red de la máquina anfitriona[cite: 1, 2, 3].
*   **`CLONE_NEWIPC`:** Confinamiento estricto de semáforos POSIX/SysV, colas de mensajes y segmentos de memoria compartida.

### Sincronización Padre-Hijo con Unix Pipes
Debido a que ciertas configuraciones (como el anclaje de interfaces de red y la asignación a control groups) deben ser realizadas por el proceso padre en el host antes de que el subproceso ejecute el binario final, se utiliza un canal de sincronización `os.Pipe()`:

```text
Host (Parent Process)                         Container Init (Child Process)
      │                                                     │
      ├── 1. cmd.Start() (sys_clone con flags) ────────────►│
      ├── 2. Escribe PID en cgroups v2                      ├── Espera lectura en pipe (Descriptor 3)
      ├── 3. Configura Bridge y traslada extremo veth       │   (Bloqueado)
      ├── 4. Inicia Port Proxy y DNS resolver               │
      └── 5. Envía señal "ready" por Unix Pipe ────────────►├── Despierta
                                                            ├── pivot_root y montaje de /proc
                                                            └── unix.Execve(comando_usuario)
```

---

## 2. Encarcelamiento del Sistema de Archivos (`pivot_root`)

A diferencia de `chroot` (el cual es vulnerable a fugas de directorio mediante descriptores abiertos), Vessel utiliza la llamada atómica `syscall.PivotRoot`:

1.  **Aislamiento de Montaje:** Convierte el espacio de montaje en privado mediante `syscall.Mount("", "/", "", syscall.MS_REC|syscall.MS_PRIVATE, "")`.
2.  **Auto Bind-Mount:** Ejecuta `syscall.Mount(newRoot, newRoot, "bind", syscall.MS_BIND|syscall.MS_REC, "")` para garantizar que la nueva raíz sea un punto de montaje válido para el kernel.
3.  **Pivoteo Atómico:** Invoca `syscall.PivotRoot(newRoot, putOld)`, moviendo la raíz actual del host a un directorio temporal `.oldroot` y estableciendo la carpeta combinada de OverlayFS como nueva `/`.
4.  **Limpieza del Host Viejo:** Cambia el directorio de trabajo a `/` (`os.Chdir("/")`), desmonta recursivamente `/.oldroot` con flag `syscall.MNT_DETACH` y remueve el directorio temporal del disco.
5.  **Montaje de Pseudofilesystems:** Monta un nuevo `procfs` en `/proc` y habilita terminales dinámicas montando `devpts` en `/dev/pts`.

---

## 3. Gobernanza de Recursos con cgroups v2

Vessel aprovecha la jerarquía unificada de **cgroups v2** montada en `/sys/fs/cgroup`:

*   **Habilitación de Controladores:** Antes de crear el grupo hijo, se asegura la delegación en `/sys/fs/cgroup/cgroup.subtree_control` escribiendo `+pids +memory +cpu`.
*   **Inscripción de Tareas (`cgroup.procs`):** Tras ejecutar `cmd.Start()`, el PID del contenedor en el host se inscribe inmediatamente en `/sys/fs/cgroup/minidocker/<ID>/cgroup.procs`.
*   **Límites Duros de Memoria (`memory.max`):** Define el techo de RAM en bytes. Si los procesos internos superan este valor, el kernel invoca al *OOM Killer* liquidando las tareas correspondientes.
*   **Protección Anti-Fork Bomb (`pids.max`):** Limita la cantidad máxima de subprocesos simultáneos dentro del contenedor, evitando ataques de saturación en la tabla de procesos del host.
*   **Terminación Atómica (`cgroup.kill`):** Para detener un contenedor por completo, Vessel escribe `1` en `cgroup.kill`, permitiendo que el kernel liquide atómicamente todos los procesos del subárbol.

---

## 4. Almacenamiento Copy-on-Write (OverlayFS)

El driver de almacenamiento monta un sistema de archivos apilado para evitar duplicación de datos en disco[cite: 1, 2]:

*   **`lowerdir`:** Capa base inmutable de solo lectura (ej. rootfs de Alpine o Ubuntu).
*   **`upperdir`:** Capa de lectura/escritura exclusiva del contenedor donde se guardan las modificaciones locales (`/var/lib/minidocker/containers/<ID>/upper`).
*   **`workdir`:** Directorio interno que el kernel utiliza como espacio auxiliar atómico para preparar archivos antes de escribirlos en el `upperdir`.
*   **`merged`:** Directorio unificado que se le entrega a `pivot_root` como sistema de archivos raíz (`lowerdir` + `upperdir` fusionados).

---

## 5. Inyección de Procesos Dinámicos (`vessel exec`)

Para acoplar un comando en caliente a un contenedor en ejecución sin recrear su entorno, Vessel ejecuta las siguientes operaciones a bajo nivel:

1.  **Fijación de Goroutine:** Se invoca `runtime.LockOSThread()` para impedir que el planificador de Go mueva la ejecución a otro hilo del sistema operativo mientras se alteran los descriptores de espacio de nombres.
2.  **Lectura de Descriptores de Namespaces:** Abre los archivos de enlace simbólico correspondientes al PID principal del contenedor en `/proc/<PID>/ns/` (`mnt`, `pid`, `net`, `ipc`, `uts`).
3.  **Llamada al Sistema `unix.Setns`:** Invoca secuencialmente `unix.Setns(fd, nstype)` para asociar el hilo actual a los namespaces del contenedor objetivo.
4.  **Ejecución en Caliente:** Ejecuta el comando solicitado compartiendo la memoria, el sistema de archivos montado y la interfaz de red del contenedor activo.