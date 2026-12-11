**Subgrupo 1B · Entrega individual.** Este sitio documenta el desarrollo del proyecto final de Sistemas Operativos (750001C) en la Universidad del Valle, Semestre 2026-2. No es un sitio oficial de la Universidad del Valle.

## Objetivo

Montar dos máquinas virtuales con Linux en VirtualBox, configurarlas, publicar en Docker Hub una imagen propia, desplegarla en Kubernetes y documentar todo el proceso en este sitio web.

## Integrante y lo que hizo

| Integrante | Parte del proyecto |
| --- | --- |
| Emma D. Álvarez Orozco | Coordinación y repositorio, máquinas virtuales y red, seguridad y usuarios, scripts y procesos, Docker, Kubernetes y sitio web |

## Distribuciones asignadas y versiones (Subgrupo 1B)

| VM gráfica (`g01b-grafica`) | VM de consola (`g01b-consola`) | Imagen base del Dockerfile |
| --- | --- | --- |
| Kubuntu 24.04 (lanzamiento: 25 de abril de 2024) | Debian 13 | Ubuntu 24.04 |

La versión elegida y su verificación están en la [ficha de versión](plan/ficha-version.md). La planeación y cronograma están en el [plan de trabajo](plan/plan-de-trabajo.md).

## Páginas del proyecto

- [Sprint 0 · Plan de trabajo](plan/plan-de-trabajo.md) y [Ficha de versión](plan/ficha-version.md) *(ficha completada el 20 y tomada sin descuento; fechas exactas de cierre de sprints: Sprint 0 `[DD/MM/AAAA]`, Sprint 1 `[DD/MM/AAAA]`, Sprint 2 `[DD/MM/AAAA]`, Sprint 3 `[DD/MM/AAAA]`)*
- **[Sprint 1 · Montaje](sprint-1.md)** *(completado — configuración de `g01b-grafica` y `g01b-consola`, capturas cargadas, [archivo de comandos `código_sprint1.txt`](Capturas%20Sprint%20!%20Corregidas/c%C3%B3digo_sprint1.txt) y [video de demostración en YouTube](https://youtu.be/d89MGlPl4Uw) publicado)*
- **[Sprint 2 · Servicios](sprint-2.md)** *(completado — usuarios, permisos, `ufw`, SSH, scripts, procesos, redes, Docker, [PDF de evidencias](evidencias%20sprint%202/Sprint%202%20evidencia%20.pdf), [resumen técnico `datos sprint 2.txt`](evidencias%20sprint%202/datos%20sprint%202.txt) y [video en YouTube](https://youtu.be/kSDqRw3pHFQ) publicados)*
- **Sprint 3 · Cierre** *(pendiente)*

## Avances del Sprint 1 (`g01b-grafica` · Kubuntu 24.04 y `g01b-consola` · Debian 13)

- **Máquinas virtuales y usuario:** VMs `g01b-grafica` (Kubuntu 24.04, lanzamiento 25 de abril de 2024) y `g01b-consola` (Debian 13) configuradas en VirtualBox con usuario `emma`.
- **Particiones y snapshots:** Esquema de particiones (`/`, `swap`, `/home` en Kubuntu y `/var` de más en Debian), adaptadores de red configurados (Adaptador 1 en NAT y Adaptador 2 en Solo-anfitrión) e instantáneas en VirtualBox, incluyendo `instalacion-limpia` en la consola (corrigiendo el nombre anterior *«Instantánea 1»*).
- **Verificación en terminal:** Comprobación de identidad, discos, particiones, memoria y red en ambas máquinas (`hostnamectl`, `whoami`, `lsblk`, `df -h`, `free -h`, `cat /etc/fstab`, gestor de particiones, herramientas `make`, `rsync`, `curl`, `git`, `wget`, `date`, `ip -br a`, `ping` en ambos sentidos y sesión `ssh` abierta desde `g01b-grafica`).
- **Evidencias, comandos, video y repositorio:** Capturas iniciales subidas a `sprint 1 capturas` y evidencias individuales corregidas en `Capturas Sprint ! Corregidas` junto con el archivo de comandos usados en las máquinas virtuales ([`Capturas Sprint ! Corregidas/código_sprint1.txt`](Capturas%20Sprint%20!%20Corregidas/c%C3%B3digo_sprint1.txt)), documentación actualizada (`plan/ficha-version.md`, `assets/ css/style.scss`, `_config.yml`, `sprint-1.md`) y video de demostración del Sprint 1 publicado en YouTube: [https://youtu.be/d89MGlPl4Uw](https://youtu.be/d89MGlPl4Uw) (duración: 2 minutos y 34 segundos).

### Registro de comandos usados en las máquinas virtuales (`código_sprint1.txt`)

> **Ir al archivo de comandos:** Consulta aquí el archivo [`código_sprint1.txt`](Capturas%20Sprint%20!%20Corregidas/c%C3%B3digo_sprint1.txt) con los comandos ejecutados en las máquinas virtuales (`g01b-grafica` y `g01b-consola`).

### Comparativa de evidencias del Sprint 1: capturas anteriores vs. capturas corregidas

#### Recuadro 1 · Capturas anteriores (`sprint 1 capturas` — observaciones: collages de baja resolución y puntos pendientes de la tabla del Sprint 1)

| Captura 1 | Captura 2 | Captura 3 |
| --- | --- | --- |
| ![Captura 1 del Sprint 1](sprint%201%20capturas/1795563075590-c1aecd66-892a-416c-be16-d90ef3702f1f_1.jpg) | ![Captura 2 del Sprint 1](sprint%201%20capturas/1795563075590-c1aecd66-892a-416c-be16-d90ef3702f1f_2.jpg) | ![Captura 3 del Sprint 1](sprint%201%20capturas/1795563075590-c1aecd66-892a-416c-be16-d90ef3702f1f_3.jpg) |
| *Verificación 1 en `g01b-consola` (Debian 13) — captura anterior* | *Verificación 2 en `g01b-consola` (Debian 13) — captura anterior* | *Verificación 3 en `g01b-consola` (Debian 13) — captura anterior* |

#### Recuadro 2 · Capturas nuevas corregidas (`Capturas Sprint ! Corregidas` — evidencias individuales con `date`, particiones/fstab/herramientas, red solo-anfitrión, ping en ambos sentidos, SSH desde la gráfica e instantánea `instalacion-limpia`)

| Captura corregida 1 | Captura corregida 2 | Captura corregida 3 | Captura corregida 4 |
| --- | --- | --- | --- |
| ![Nueva captura 1](Capturas%20Sprint%20!%20Corregidas/imagen01.jpeg) | ![Nueva captura 2](Capturas%20Sprint%20!%20Corregidas/imagen02.jpeg) | ![Nueva captura 3](Capturas%20Sprint%20!%20Corregidas/imagen03.jpeg) | ![Nueva captura 4](Capturas%20Sprint%20!%20Corregidas/imagen04.jpeg) |

| Captura corregida 5 | Captura corregida 6 | Captura corregida 7 | Captura corregida 8 |
| --- | --- | --- | --- |
| ![Nueva captura 5](Capturas%20Sprint%20!%20Corregidas/imagen05.jpeg) | ![Nueva captura 6](Capturas%20Sprint%20!%20Corregidas/imagen06.jpeg) | ![Nueva captura 7](Capturas%20Sprint%20!%20Corregidas/imagen07.jpeg) | ![Nueva captura 8](Capturas%20Sprint%20!%20Corregidas/imagen08.jpeg) |

## Sprint 2 · Servicios

- **Enfoque de la fase:** Configuración de usuarios, grupos, permisos, firewall (`ufw`), acceso SSH por llave, red Host-Only y NAT, scripts en shell, inspección de procesos y Docker tanto en `g01b-consola` (Debian 13) como en `g01b-grafica` (Kubuntu 24.04)[cite: 3, 4, 7, 8, 9, 10, 12, 13, 14, 15, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29].
- **Trabajo realizado:** En `g01b-consola` se crearon el grupo `proyecto` y los permisos sobre `/srv/proyecto` y `demo.txt`, se configuró `ufw` con SSH (`22/tcp`) y pruebas en `8080/tcp`, se actualizó el sistema, se dejó la interfaz Host-Only en `192.168.56.102/24` junto a NAT en `10.0.2.15/24`, se validó SSH desde `g01b-grafica`, se probó el script `respaldo.sh`, se revisaron procesos y se instaló Docker (`26.1.5`) con `hello-world`. En `g01b-grafica` se verificaron las interfaces NAT (`10.0.2.15/24`) y Host-Only (`192.168.56.101/24`), la respuesta HTTP en el puerto `8080`, el script `herramienta_so.sh` y la creación/guardado mediante `docker commit` de la imagen `conjunto-sprint2:v1` (`6ee06d8f44d6`, `159MB`) a partir del contenedor `contenedor-so` con `/mi_practica` (`nota.txt` e `info.sh`)[cite: 1, 2, 3, 4, 7, 8, 9, 10, 12, 13, 14, 15, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29].
- **Evidencias y video en el repositorio:** Los archivos del Sprint 2 se encuentran cargados en la carpeta `evidencias sprint 2` del repositorio (`Sprint 2 evidencia .pdf` y `datos sprint 2.txt`), acompañados del video de demostración publicado en YouTube (`https://youtu.be/kSDqRw3pHFQ`)[cite: 43, 44, 45].

### Acceso directo a evidencias y video del Sprint 2

<a href="https://github.com/Emma202525/proyecto-so-g01b/tree/main/evidencias%20sprint%202" target="_blank" rel="noopener noreferrer">Ir a la carpeta de evidencias del Sprint 2 en GitHub</a> · <a href="https://github.com/Emma202525/proyecto-so-g01b/blob/main/evidencias%20sprint%202/Sprint%202%20evidencia%20.pdf" target="_blank" rel="noopener noreferrer">Ir al PDF de capturas del Sprint 2</a> · <a href="https://github.com/Emma202525/proyecto-so-g01b/blob/main/evidencias%20sprint%202/datos%20sprint%202.txt" target="_blank" rel="noopener noreferrer">Ir al archivo datos sprint 2.txt</a> · <a href="https://youtu.be/kSDqRw3pHFQ" target="_blank" rel="noopener noreferrer">Ver video de evidencia del Sprint 2 en YouTube</a>[cite: 43, 44, 45]

## Cuadro comparativo (Sprint 1 y Sprint 2 · Kubuntu y Debian 13)

| Criterio / Concepto | Sprint 1 · Montaje (`g01b-grafica` · Kubuntu 24.04 y `g01b-consola` · Debian 13) | Sprint 2 · Servicios y comparativa (Kubuntu 24.04 / Debian 13) |
| --- | --- | --- |
| Distribución y versión | Debian 13 (`g01b-consola`) / Kubuntu 24.04 (`g01b-grafica`, lanzamiento 25 de abril de 2024) | Contrastar comportamiento y servicios entre Kubuntu 24.04 y Debian 13 (con base Ubuntu 24.04 en Dockerfile para etapas posteriores) |
| Estado de la fase | Completado: configuración, capturas en `sprint 1 capturas` y `Capturas Sprint ! Corregidas`, archivo `código_sprint1.txt`, página [sprint-1.md](sprint-1.md) y [video en YouTube](https://youtu.be/d89MGlPl4Uw) (2:34) publicado | Completado: evidencias cargadas en `evidencias sprint 2` (`Sprint 2 evidencia .pdf` y `datos sprint 2.txt`), Docker y redes verificadas y [video en YouTube](https://youtu.be/kSDqRw3pHFQ) publicado[cite: 43, 44, 45] |
| Instalador y ficha de versión | Documentación de versión actualizada en `plan/ficha-version.md` y fechas exactas de cierre en `plan/plan-de-trabajo.md` | Completar y contrastar instaladores de Kubuntu 24.04 y Debian 13 |
| Herramienta de particionado | Particiones (`/`, `swap`, `/home`, `/var`), gestor de particiones, `df -h`, `cat /etc/fstab` y snapshot `instalacion-limpia` en VirtualBox | Documentar y comparar herramientas de particionado en ambas distribuciones |
| Comando para instalar y actualizar paquetes | Entorno base y verificación de `make`, `rsync`, `curl`, `git` y `wget` en `g01b-consola` | Actualización de paquetes en Debian 13 (`apt update` / `apt upgrade`) y gestión de paquetes entre Kubuntu 24.04 y Debian 13[cite: 12] |
| Red y firewall | Adaptador 1 (NAT), Adaptador 2 (Solo-anfitrión), `ip -br a` en ambas VMs, `ping` en ambos sentidos y sesión `ssh` abierta desde `g01b-grafica` | Configuración de `ufw` (`22/tcp` y pruebas en `8080/tcp`), interfaces NAT (`10.0.2.15/24`) y Host-Only (`192.168.56.101/24` y `192.168.56.102/24`) y acceso SSH por llave[cite: 3, 9, 10, 13, 14] |
| Grupo de administradores | Usuario `emma` configurado y verificado (`whoami`, `hostnamectl`) en `g01b-grafica` y `g01b-consola` | Grupo `proyecto`, permisos en `/srv/proyecto` y `demo.txt`, y pertenencia al grupo `docker` en `g01b-consola` y `g01b-grafica`[cite: 7, 8, 16, 21] |
| Comando para iniciar y detener servicios | Verificación de entorno y servicios en terminal (`systemctl`) | Control de servicios y demonios (`systemctl` / `docker`) y pruebas de procesos y scripts (`respaldo.sh` y `herramienta_so.sh`)[cite: 19, 21, 24, 27] |
| Gestión web, rutas y control de cambios | Sitio en GitHub Pages (`_config.yml`, `assets/ css/style.scss`, `README.md`, `sprint-1.md`), commits individuales (mínimo dos por sprint), enlace de video [https://youtu.be/d89MGlPl4Uw](https://youtu.be/d89MGlPl4Uw) y rutas en `sprint%201%20capturas` y `Capturas%20Sprint%20!%20Corregidas` | Carpeta `evidencias sprint 2` en GitHub (`Sprint 2 evidencia .pdf` y `datos sprint 2.txt`) y video en YouTube [https://youtu.be/kSDqRw3pHFQ](https://youtu.be/kSDqRw3pHFQ)[cite: 43, 44, 45] |

## Conclusiones

*(Se redactará al finalizar el proyecto, detallando lo aprendido, una dificultad con su solución y qué haría distinto).*

## Uso de inteligencia artificial

Para el desarrollo de la estructura de este sitio web en GitHub Pages, la personalización de estilos y la orientación general en el seguimiento de las guías del proyecto, se utilizó el apoyo de la herramienta de inteligencia artificial Gemini. Todas las configuraciones en las máquinas virtuales, particionado, ejecución de comandos en terminal, evidencias gráficas y videos son de autoría propia.

## Repositorio

[https://github.com/Emma202525/proyecto-so-g01b](https://github.com/Emma202525/proyecto-so-g01b)
