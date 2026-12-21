# Sprint 1 · Montaje

**Subgrupo 1B · Entrega individual** · Máquinas virtuales: `g01b-grafica` (Kubuntu 24.04) y `g01b-consola` (Debian 13)

- **Video de demostración (YouTube):** [https://youtu.be/d89MGlPl4Uw](https://youtu.be/d89MGlPl4Uw) *(duración: 2 min 34 s)*
- **Archivo de comandos:** [`Capturas Sprint ! Corregidas/código_sprint1.txt`](Capturas%20Sprint%20!%20Corregidas/c%C3%B3digo_sprint1.txt)

## Resumen del trabajo realizado

- **Máquinas virtuales y usuario:** VMs `g01b-grafica` (Kubuntu 24.04, lanzamiento 25 de abril de 2024) y `g01b-consola` (Debian 13) configuradas en VirtualBox con usuario `emma`.
- **Particiones y snapshots:** Esquema de particiones (`/`, `swap`, `/home` en Kubuntu y `/var` de más en Debian), adaptadores de red configurados (Adaptador 1 en NAT y Adaptador 2 en Solo-anfitrión) e instantáneas en VirtualBox, incluyendo `instalacion-limpia` en la consola (corrigiendo el nombre anterior *«Instantánea 1»*).
- **Verificación en terminal:** Comprobación de identidad, discos, particiones, memoria y red en ambas máquinas (`hostnamectl`, `whoami`, `lsblk`, `df -h`, `free -h`, `cat /etc/fstab`, gestor de particiones, herramientas `make`, `rsync`, `curl`, `git`, `wget`, `date`, `ip -br a`, `ping` en ambos sentidos y sesión `ssh` abierta desde `g01b-grafica`).

## Comparativa de evidencias del Sprint 1

### Recuadro 1 · Capturas anteriores (`sprint 1 capturas`)

| Captura 1 | Captura 2 | Captura 3 |
| --- | --- | --- |
| ![Captura 1 del Sprint 1](sprint%201%20capturas/1795563075590-c1aecd66-892a-416c-be16-d90ef3702f1f_1.jpg) | ![Captura 2 del Sprint 1](sprint%201%20capturas/1795563075590-c1aecd66-892a-416c-be16-d90ef3702f1f_2.jpg) | ![Captura 3 del Sprint 1](sprint%201%20capturas/1795563075590-c1aecd66-892a-416c-be16-d90ef3702f1f_3.jpg) |

### Recuadro 2 · Capturas corregidas (`Capturas Sprint ! Corregidas`)

| Captura corregida 1 | Captura corregida 2 | Captura corregida 3 | Captura corregida 4 |
| --- | --- | --- | --- |
| ![Nueva captura 1](Capturas%20Sprint%20!%20Corregidas/imagen01.jpeg) | ![Nueva captura 2](Capturas%20Sprint%20!%20Corregidas/imagen02.jpeg) | ![Nueva captura 3](Capturas%20Sprint%20!%20Corregidas/imagen03.jpeg) | ![Nueva captura 4](Capturas%20Sprint%20!%20Corregidas/imagen04.jpeg) |

| Captura corregida 5 | Captura corregida 6 | Captura corregida 7 | Captura corregida 8 |
| --- | --- | --- | --- |
| ![Nueva captura 5](Capturas%20Sprint%20!%20Corregidas/imagen05.jpeg) | ![Nueva captura 6](Capturas%20Sprint%20!%20Corregidas/imagen06.jpeg) | ![Nueva captura 7](Capturas%20Sprint%20!%20Corregidas/imagen07.jpeg) | ![Nueva captura 8](Capturas%20Sprint%20!%20Corregidas/imagen08.jpeg) |

[← Volver al inicio](README.md)
