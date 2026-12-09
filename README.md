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

- [Sprint 0 · Plan de trabajo](plan/plan-de-trabajo.md) y [Ficha de versión](plan/ficha-version.md)
- **[Sprint 1 · Montaje](sprint-1.md)** *(completado — configuración de `g01b-grafica` y `g01b-consola`, capturas corregidas en `Capturas Sprint ! Corregidas`, registro de comandos y [video de demostración en YouTube](https://youtu.be/d89MGlPl4Uw))*
- **Sprint 2 · Servicios** *(en preparación — consolidación de servicios y comparativa técnica)*
- **Sprint 3 · Cierre** *(pendiente)*

## Avances del Sprint 1 (`g01b-grafica` · Kubuntu 24.04 y `g01b-consola` · Debian 13)

- **Máquinas virtuales y usuario:** VMs `g01b-grafica` (Kubuntu 24.04) y `g01b-consola` (Debian 13) configuradas en VirtualBox con usuario `emma`.
- **Particiones y snapshots:** Esquema de particiones (`/`, `swap`, `/home` en Kubuntu; `/var` y particiones en Debian 13), adaptadores de red configurados (Adaptador 1 en NAT y Adaptador 2 en Solo-anfitrión) e instantáneas en VirtualBox, incluyendo `instalacion-limpia` en la consola.
- **Verificación en terminal y red:** Comprobación de particiones (`df -h`, `cat /etc/fstab` y gestor de particiones), herramientas (`make`, `rsync`, `curl`, `git`, `wget`), direcciones IP (`ip -br a`), `ping` en ambos sentidos entre las VMs, sesión `ssh` abierta desde `g01b-grafica` hacia `g01b-consola` y fecha (`date`) en las evidencias.
- **Evidencias, comandos, video y repositorio:** Se conservan las capturas anteriores en `sprint 1 capturas` y se agregaron las evidencias individuales en `Capturas Sprint ! Corregidas` junto con el archivo de comandos [`código_sprint1.txt`](Capturas%20Sprint%20!%20Corregidas/c%C3%B3digo_sprint1.txt). Revisa el detalle completo en la página **[Sprint 1 · Montaje](sprint-1.md)** y el video de demostración en YouTube: [https://youtu.be/d89MGlPl4Uw](https://youtu.be/d89MGlPl4Uw).

### Capturas del Sprint 1 (`g01b-consola` · Debian 13 — carga inicial en `sprint 1 capturas`)

Evidencias iniciales de verificación en `g01b-consola` (se mantienen visibles junto con las nuevas evidencias en `Capturas Sprint ! Corregidas`):

| Captura 1 | Captura 2 | Captura 3 |
| --- | --- | --- |
| ![Captura 1 del Sprint 1](sprint%201%20capturas/1795563075590-c1aecd66-892a-416c-be16-d90ef3702f1f_1.jpg) | ![Captura 2 del Sprint 1](sprint%201%20capturas/1795563075590-c1aecd66-892a-416c-be16-d90ef3702f1f_2.jpg) | ![Captura 3 del Sprint 1](sprint%201%20capturas/1795563075590-c1aecd66-892a-416c-be16-d90ef3702f1f_3.jpg) |
| *Verificación 1 en `g01b-consola` (Debian 13)* | *Verificación 2 en `g01b-consola` (Debian 13)* | *Verificación 3 en `g01b-consola` (Debian 13)* |

## Sprint 2 · Servicios *(en preparación)*

- **Enfoque de la fase:** Consolidación de servicios en las máquinas virtuales y completado de la comparativa técnica entre las distribuciones del proyecto (Kubuntu 24.04 en `g01b-grafica`, Debian 13 en `g01b-consola` y base Ubuntu 24.04).
- **Base del Sprint 1:** Se apoya en las máquinas virtuales creadas en VirtualBox, los adaptadores de red y snapshots configurados, las evidencias en `sprint 1 capturas` y `Capturas Sprint ! Corregidas`, el archivo [`código_sprint1.txt`](Capturas%20Sprint%20!%20Corregidas/c%C3%B3digo_sprint1.txt), el video del Sprint 1 ([https://youtu.be/d89MGlPl4Uw](https://youtu.be/d89MGlPl4Uw)) y la documentación en [Sprint 1 · Montaje](sprint-1.md).

## Cuadro comparativo (Sprint 1 y Sprint 2 · Kubuntu 24.04 y Debian 13)

| Criterio / Concepto | Sprint 1 · Montaje (`g01b-grafica` · Kubuntu 24.04 y `g01b-consola` · Debian 13) | Sprint 2 · Servicios y comparativa (Kubuntu 24.04 / Debian 13) |
| --- | --- | --- |
| Distribución y versión | Debian 13 (`g01b-consola`) / Kubuntu 24.04 (lanzamiento: 25 de abril de 2024, `g01b-grafica`) | Contrastar comportamiento y servicios entre Kubuntu 24.04 y Debian 13 (con base Ubuntu 24.04 en Dockerfile para etapas posteriores) |
| Estado de la fase | Completado: evidencias en `sprint 1 capturas` y `Capturas Sprint ! Corregidas`, archivo `código_sprint1.txt`, página [Sprint 1 · Montaje](sprint-1.md) y [video en YouTube](https://youtu.be/d89MGlPl4Uw) | En preparación (consolidación de servicios y criterios comparativos) |
| Instalador y ficha de versión | Documentación de versión actualizada en `plan/ficha-version.md` | Completar y contrastar instaladores de Kubuntu 24.04 y Debian 13 |
| Herramienta de particionado | Particiones (`/`, `swap`, `/home`, `/var`), gestor de particiones en Kubuntu, `df -h`, `cat /etc/fstab` y snapshots en VirtualBox (`instalacion-limpia`) | Documentar y comparar herramientas de particionado en ambas distribuciones |
| Comando para instalar y actualizar paquetes | Verificación de `make`, `rsync`, `curl`, `git` y `wget` en `g01b-consola` | Documentar y comparar comandos de gestión de paquetes entre Kubuntu 24.04 y Debian 13 |
| Red y firewall | Adaptador 1 (NAT), Adaptador 2 (Solo-anfitrión), `ip -br a` en ambas VMs, `ping` en ambos sentidos y sesión `ssh` abierta desde `g01b-grafica` | Detallar y comparar configuración de firewall y servicios de red |
| Grupo de administradores | Usuario `emma` configurado y verificado en `g01b-grafica` y `g01b-consola` | Verificar y comparar grupos de administración en Kubuntu 24.04 y Debian 13 |
| Comando para iniciar y detener servicios | Verificación de entorno y servicios en terminal (`systemctl`) | Profundizar gestión y control de servicios (`systemctl`) en el Sprint 2 |
| Gestión web, rutas y control de cambios | Sitio en GitHub Pages (`README.md`, `sprint-1.md`, `plan/`, `_config.yml`, `assets/ css/style.scss`), evidencias en `Capturas Sprint ! Corregidas` y `sprint%201%20capturas` | Mantener actualizada la documentación de servicios y evidencias en el sitio web |

## Conclusiones

*(Se redactará al finalizar el proyecto, detallando lo aprendido, una dificultad con su solución y qué haría distinto).*

## Repositorio

[https://github.com/Emma202525/proyecto-so-g01b](https://github.com/Emma202525/proyecto-so-g01b)


