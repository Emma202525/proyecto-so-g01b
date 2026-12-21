# Proyecto Final · Sistemas Operativos 750001C

**Subgrupo 1B · Entrega individual.** Este sitio documenta el desarrollo del proyecto final de Sistemas Operativos (750001C) en la Universidad del Valle, Semestre 2026-2. No es un sitio oficial de la Universidad del Valle.

## Objetivo

Montar dos máquinas virtuales con Linux en VirtualBox, configurarlas, publicar en Docker Hub una imagen propia, desplegarla en Kubernetes y contar lo que hicimos en este sitio.

## Integrante y lo que hizo

| Integrante | Parte del proyecto |
| --- | --- |
| Emma D. Álvarez Orozco | Coordinación y repositorio, máquinas virtuales y red, seguridad y usuarios, scripts y procesos, Docker, Kubernetes y sitio web |

## Distribuciones asignadas y versiones (Subgrupo 1B)

| VM gráfica (`g01b-grafica`) | VM de consola (`g01b-consola`) | Imagen base del Dockerfile |
| --- | --- | --- |
| Kubuntu 24.04 (lanzamiento: 25 de abril de 2024) | Debian 13 | Ubuntu 24.04 |

La versión elegida y su verificación están en la [ficha de versión](plan/ficha-version.md). El reparto del trabajo y el cronograma están en el [plan de trabajo](plan/plan-de-trabajo.md).

## Páginas del proyecto

- [Sprint 0 · Arranque, plan de trabajo y ficha de versión](plan/plan-de-trabajo.md)
- [Sprint 1 · Montaje](sprint-1.md) *(capturas en `Capturas Sprint ! Corregidas`, comandos en [`código_sprint1.txt`](Capturas%20Sprint%20!%20Corregidas/c%C3%B3digo_sprint1.txt) y [video en YouTube](https://youtu.be/d89MGlPl4Uw))*
- [Sprint 2 · Servicios](sprint-2.md) *([PDF de evidencias](evidencias%20sprint%202/Sprint%202%20evidencia%20.pdf), [`datos sprint 2.txt`](evidencias%20sprint%202/datos%20sprint%202.txt) y [video en YouTube](https://youtu.be/kSDqRw3pHFQ))*
- [Sprint 3 · Cierre](sprint-3.md) *([`Dockerfile`](sprint3docker/Dockerfile), [`deploy-g01b.yaml`](sprint3docker/deploy-g01b.yaml), [`codigo_sprint3.txt`](sprint3docker/codigo_sprint3.txt) (`ND01-KXJ8`), capturas en [`capturas sprint3`](capturas%20sprint3) e imagen `emmaalvarez/so2026-p2:1.0` en Docker Hub)*

## Cuadro comparativo del instalador (Kubuntu 24.04 y Debian 13)

| Criterio | `g01b-grafica` (Kubuntu 24.04) | `g01b-consola` (Debian 13) |
| --- | --- | --- |
| **Instalador** | Calamares (entorno gráfico) | Debian Installer (modo texto) |
| **Herramienta de particionado** | Particionado manual desde el instalador (`/`, `swap`, `/home`) | Particionado manual desde el instalador (`/`, `swap`, `/home`, `/var`) |
| **Comando para instalar y actualizar paquetes** | `sudo apt update && sudo apt upgrade` | `sudo apt update && sudo apt upgrade` |
| **Firewall** | `ufw` (reglas para SSH `22/tcp` y pruebas en `8080/tcp`) | `ufw` (SSH permitido y pruebas en `8080/tcp`) |
| **Grupo de administradores** | `sudo` (usuario `emma`) | `sudo` (usuario `emma`) |
| **Comando para iniciar y detener servicios** | `systemctl start/stop <servicio>` | `systemctl start/stop <servicio>` |

## Conclusiones

**Emma D. Álvarez Orozco:** En este proyecto aprendí a integrar todo el ciclo de infraestructura Linux —desde el particionado manual y la red Host-Only hasta Docker Hub y Kubernetes— entendiendo por qué cada capa exige validación propia. La mayor dificultad fue mantener la coherencia de archivos y rutas entre las VMs, la edición en Windows y el repositorio (como corregir la sangría de `deploy-g01b.yaml` y evitar confusiones con la traducción automática del navegador), lo que resolví verificando el contenido real antes de cada carga. Si lo hiciera distinto, centralizaría desde el Sprint 0 el flujo de `git` y revisaría con mayor antelación los requisitos de RAM de Minikube para no llegar al cierre tardío.

## Uso de inteligencia artificial

Para el desarrollo de la estructura de este sitio web en GitHub Pages, la personalización de estilos y la orientación general en el seguimiento de las guías del proyecto, se utilizó el apoyo de la herramienta de inteligencia artificial Gemini. Todas las configuraciones en las máquinas virtuales, particionado, ejecución de comandos en terminal, evidencias gráficas y videos son de autoría propia.

## Repositorio

[https://github.com/Emma202525/proyecto-so-g01b](https://github.com/Emma202525/proyecto-so-g01b)

---

Basado en la estructura del ejemplo pedagógico del curso Sistemas Operativos 750001C.
