# Referencia de Comandos CLI de Vessel

Esta sección contiene el catálogo exhaustivo de subcomandos, banderas (*flags*), parámetros y especificaciones soportadas por la interfaz de línea de comandos de **Vessel**.

---

## 1. Comandos de Ciclo de Vida y Ejecución

### `vessel run`
Crea e inicializa inmediatamente un nuevo contenedor aislado dentro de sus propios namespaces y cgroups v2.

```Bash 
sudo ./vessel run [FLAGS] <IMAGEN> [COMANDO] [ARGUMENTOS...]
```

#### Banderas disponibles:
| Flag | Shorthand | Tipo | Por Defecto | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `--name` | — | `string` | Hash autogenerado | Nombre único para identificar al contenedor. |
| `--memory` | `-m` | `int64` | `0` (sin límite) | Límite máximo de RAM en MB (`memory.max` en cgroups v2). |
| `--pids-max` | — | `int64` | `0` (sin límite) | Límite de procesos/hilos simultáneos (`pids.max`). |
| `--port` | `-p` | `string` | `""` | Mapeo de puertos `hostPort:containerPort` (ej. `3306:3306`). |
| `--data-root` | — | `string` | `"/var/lib/minidocker/containers"` | Directorio donde se almacenan capas OverlayFS y metadatos. |
| `--ttl` | — | `duration`| `0` (desactivado) | Tiempo límite de vida tras el cual el contenedor se autodestruye. |

---

### `vessel start`
Arranca un contenedor previamente creado o detenido, conservando las capas de OverlayFS y su configuración de red.

```bash
sudo ./vessel start [FLAGS] <ID_o_Nombre>
```

#### Banderas disponibles:
| Flag | Shorthand | Tipo | Por Defecto | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `--command` | `-c` | `string` | `""` | Sobreescribe el comando de ejecución predeterminado. |

---

### `vessel stop`
Envía la señal de detención atómica al contenedor y limpia los subprocesos inscritos en su jerarquía de control groups.

```bash
sudo ./vessel stop <ID_o_Nombre>
```
---

### `vessel rm`
Elimina un contenedor detenido, desmonta sus capas de OverlayFS y purga los metadatos en disco.

```bash
sudo ./vessel rm <ID_o_Nombre>
```
---

### `vessel ps`
Lista los contenedores registrados en el sistema, mostrando su ID, nombre, imagen, estado, IP y mapeos de red.

```bash
sudo ./vessel ps [FLAGS]
```

#### Banderas disponibles:
| Flag | Shorthand | Tipo | Por Defecto | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `--all` | `-a` | `bool` | `false` | Muestra todos los contenedores (activos y finalizados). |
| `--data-root` | — | `string` | `"/var/lib/minidocker/containers"` | Directorio de consulta de metadatos. |

---

## 2. Comandos de Interacción y Observabilidad

### `vessel exec`
Inyecta dinámicamente un nuevo proceso dentro de los namespaces (`pid`, `net`, `mnt`, `ipc`, `uts`) de un contenedor en ejecución mediante la llamada al sistema `unix.Setns`.

```bash
sudo ./vessel exec [FLAGS] <ID_o_Nombre> <COMANDO> [ARGUMENTOS...]
```

#### Ejemplo de uso:
```bash
# Abrir una shell interactiva dentro de un contenedor en ejecución
sudo ./vessel exec mi_servidor /bin/sh

# Ejecutar un comando puntual dentro del namespace de red y filesystem del contenedor
sudo ./vessel exec database mysql -u root -p
```

---

### `vessel logs`
Realiza la lectura y volcado de las salidas estándar (`stdout`) y de errores (`stderr`) capturadas del contenedor.

```bash
sudo ./vessel logs [FLAGS] <ID_o_Nombre>
```bash

#### Banderas disponibles:
| Flag | Shorthand | Tipo | Por Defecto | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `--follow` | `-f` | `bool` | `false` | Mantiene la conexión abierta transmitiendo registros en tiempo real estilo `tail -f`. |
| `--data-root` | — | `string` | `"/var/lib/minidocker/containers"` | Ruta de almacenamiento de los logs. |

---

## 3. Orquestación con Compose

### `vessel compose up`
Parsea un archivo declarativo YAML, crea los puentes virtuales aislados (`Linux Bridges`), configura subredes con sus servidores DNS embebidos e inicializa los servicios declarados.

```bash
sudo ./vessel compose up [FLAGS]
```

#### Banderas disponibles:
| Flag | Shorthand | Tipo | Por Defecto | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `--file` | `-f` | `string` | `"docker-compose.yml"` | Ruta al archivo YAML de especificación. |

---

### `vessel compose down`
Detiene ordenadamente los contenedores asociados al archivo Compose, desmonta sus sistemas de archivos y desmantela los bridges y reglas de enrutamiento creadas.

```bash
sudo ./vessel compose down [FLAGS]
```

#### Banderas disponibles:
| Flag | Shorthand | Tipo | Por Defecto | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `--file` | `-f` | `string` | `"docker-compose.yml"` | Ruta al archivo YAML de especificación. |

---

## 4. Gestión de Redes

### `vessel network rm`
Desmantela y elimina manualmente un switch virtual Linux Bridge (`br_<nombre>`) y purga sus reglas de reenvío NAT e IP Forwarding.

```bash
sudo ./vessel network rm <NETWORK_NAME>
```

---

## 5. Tabla Resumen de Subcomandos

| Subcomando | Propósito Técnico | Requiere Contenedor Activo |
| :--- | :--- | :--- |
| **`run`** | Asignación de recursos, clonación de namespaces y arranque inmediato. | No (Crea nuevo) |
| **`start`** | Reactivación de proceso hijo sobre capas OverlayFS existentes. | No (Detenido) |
| **`stop`** | Envío de señal de detención y liquidación vía `cgroup.kill`. | Sí |
| **`rm`** | Limpieza atómica de OverlayFS y borrado de `config.json`. | No (Detenido) |
| **`ps`** | Lectura e inspección del estado y descriptores de red en disco. | N/A |
| **`exec`** | Enlace dinámico de hilos a descriptores en `/proc/<PID>/ns/` con `unix.Setns`. | Sí |
| **`logs`** | Streaming y lectura de descriptores redirigidos a `container.log`. | Opcional (`-f` requiere activo) |
| **`compose up`** | Orquestación declarativa, creación de bridges y despliegue multi-red. | N/A |
| **`compose down`** | Desmantelamiento de topología virtual y terminación de servicios. | N/A |
| **`network rm`** | Destrucción de interfaces virtuales Netlink en el host. | N/A |