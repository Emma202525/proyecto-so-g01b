# Imagen base de Ubuntu asignada al Grupo 1
FROM ubuntu:24.04
# Evita preguntas interactivas al instalar paquetes
ENV DEBIAN_FRONTEND=noninteractive
# Instala git, curl, editor nano y compilador gcc
RUN apt-get update && apt-get install -y --no-install-recommends git curl nano gcc && rm -rf /var/lib/apt/lists/*
# Crea usuario sin permisos de admin
RUN useradd -m -s /bin/bash appuser
# Usa el usuario no privilegiado por defecto
USER appuser
#Define la carpeta de trabajo del usuario 
WORKDIR /home/appuser
