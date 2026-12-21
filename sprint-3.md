# Sprint 3 · Cierre

**Subgrupo 1B · Entrega individual** (cierre tardío: lunes 21 de diciembre de 2026, 11:55 p. m.) · Código de verificación: `ND01-KXJ8`

- **Repositorio:** [Emma202525/proyecto-so-g01b](https://github.com/Emma202525/proyecto-so-g01b)
- **Docker Hub:** `emmaalvarez/so2026-p2:1.0`
- **Video de demostración (YouTube):** [https://youtu.be/dHk_SD0S10k?si=BCJmT3XYAl0vp1LS](https://youtu.be/dHk_SD0S10k?si=BCJmT3XYAl0vp1LS)
- **Archivos en repositorio:** [`Dockerfile`](sprint3docker/Dockerfile) · [`deploy-g01b.yaml`](sprint3docker/deploy-g01b.yaml) · [`codigo_sprint3.txt`](sprint3docker/codigo_sprint3.txt) · [`comandos_sprint3.txt`](sprint3docker/comandos_sprint3.txt)

## Evidencias (`capturas sprint3`)

| Captura 1 | Captura 2 | Captura 3 | Captura 4 |
| --- | --- | --- | --- |
| ![Captura 1](capturas%20sprint3/cap1.jpeg) | ![Captura 2](capturas%20sprint3/cap2.jpeg) | ![Captura 3](capturas%20sprint3/cap3.jpeg) | ![Captura 4](capturas%20sprint3/cap4.jpeg) |

| Captura 5 | Captura 6 | Captura 7 | Captura 8 |
| --- | --- | --- | --- |
| ![Captura 5](capturas%20sprint3/cap5.jpeg) | ![Captura 6](capturas%20sprint3/cap6.jpeg) | ![Captura 7](capturas%20sprint3/cap7.jpeg) | ![Captura 8](capturas%20sprint3/cap8.jpeg) |

## Comandos utilizados

```bash
docker build -t emmaalvarez/so2026-p2:1.0 .
docker run -dit --name prueba-g01b emmaalvarez/so2026-p2:1.0 bash
docker ps -a && docker logs prueba-g01b
docker inspect --format '{{.Name}} {{.State.Status}} {{.Config.User}}' prueba-g01b
docker stop prueba-g01b && docker rm prueba-g01b
docker push emmaalvarez/so2026-p2:1.0 && docker rmi emmaalvarez/so2026-p2:1.0 && docker pull emmaalvarez/so2026-p2:1.0
minikube start --driver=docker --cpus=2 --memory=2048
kubectl get nodes && kubectl apply -f ~/sprint3-docker/deploy-g01b.yaml && kubectl get pods -o wide
kubectl scale deployment g01b-app --replicas=4 && kubectl get pods -o wide
kubectl delete $(kubectl get pods -l app=g01b-app -o name | head -n1) && kubectl get pods -o wide

