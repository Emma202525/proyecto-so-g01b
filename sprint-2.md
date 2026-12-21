# Sprint 2 · Servicios

**Subgrupo 1B · Entrega individual** · Configuración en `g01b-consola` (Debian 13) y `g01b-grafica` (Kubuntu 24.04)

- **Video de demostración (YouTube):** [https://youtu.be/kSDqRw3pHFQ](https://youtu.be/kSDqRw3pHFQ)
- **Carpeta de evidencias:** [evidencias sprint 2](https://github.com/Emma202525/proyecto-so-g01b/tree/main/evidencias%20sprint%202)
- **PDF de capturas:** [Sprint 2 evidencia .pdf](https://github.com/Emma202525/proyecto-so-g01b/blob/main/evidencias%20sprint%202/Sprint%202%20evidencia%20.pdf)
- **Resumen técnico:** [datos sprint 2.txt](https://github.com/Emma202525/proyecto-so-g01b/blob/main/evidencias%20sprint%202/datos%20sprint%202.txt)

## Resumen del trabajo realizado

- **Enfoque de la fase:** Configuración de usuarios, grupos, permisos, firewall (`ufw`), acceso SSH por llave, red Host-Only y NAT, scripts en shell, inspección de procesos y Docker tanto en `g01b-consola` (Debian 13) como en `g01b-grafica` (Kubuntu 24.04).
- **Trabajo en `g01b-consola` (Debian 13):** Se crearon el grupo `proyecto` y los permisos sobre `/srv/proyecto` y `demo.txt`, se configuró `ufw` con SSH (`22/tcp`) y pruebas en `8080/tcp`, se actualizó el sistema, se dejó la interfaz Host-Only en `192.168.56.102/24` junto a NAT en `10.0.2.15/24`, se validó SSH desde `g01b-grafica`, se probó el script `respaldo.sh`, se revisaron procesos y se instaló Docker (`26.1.5`) con `hello-world`.
- **Trabajo en `g01b-grafica` (Kubuntu 24.04):** Se verificaron las interfaces NAT (`10.0.2.15/24`) y Host-Only (`192.168.56.101/24`), la respuesta HTTP en el puerto `8080`, el script `herramienta_so.sh` y la creación/guardado mediante `docker commit` de la imagen `conjunto-sprint2:v1` (`6ee06d8f44d6`, `159MB`) a partir del contenedor `contenedor-so` con `/mi_practica` (`nota.txt` e `info.sh`).

[← Volver al inicio](README.md)
