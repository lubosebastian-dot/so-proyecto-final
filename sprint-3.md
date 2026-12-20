<div class="nav-bar">
  <a href="https://lubosebastian-dot.github.io/so-proyecto-final/"> Inicio 🏠 </a>
  <a href="https://lubosebastian-dot.github.io/so-proyecto-final/plan/plan-de-trabajo.html"> Plan de trabajo 📋 </a>
  <a href="https://lubosebastian-dot.github.io/so-proyecto-final/plan/ficha-version.html"> Ficha de versión 🖥️ </a>
  <a href="https://lubosebastian-dot.github.io/so-proyecto-final/sprint-1.html"> Sprint 1: Montaje 🚀 </a>
  <a href="https://lubosebastian-dot.github.io/so-proyecto-final/sprint-2.html"> Sprint 2: Servicios ⚙️ </a>
</div>
## Sprint 3 — Evidencias

### 1. Dockerfile final del Grupo 07 con Alpine 3.20
![Dockerfile final del Grupo 07](img/(Dockerfile).png)

Muestra el `Dockerfile` corregido con `FROM alpine:3.20`, la instalación de `git`, `curl`, `nano` y `build-base`, la creación del usuario `estudiante`, el `WORKDIR /home/estudiante` y el comando inicial `CMD ["sh"]`.

### 2. Imágenes locales (`emmaj9/g07-alpine:1.0`) y conflicto de nombre `g07`
![Imágenes locales y conflicto de nombre g07](img/(imagenes%20contenedor).png)

Confirma que las imágenes `emmaj9/g07-alpine:1.0` y `g07-alpine:1.0` están presentes en Docker; el error de conflicto evidencia que ya existía un contenedor `g07` y que hay que detenerlo/eliminarlo antes de reutilizar ese nombre.

### 3. Verificación de `codigo_sprint3.txt` en la VM
![Verificación de codigo_sprint3.txt](img/Captura%20de%20pantalla%202026-12-15%20151015.png)

Muestra la escritura y lectura de `codigo_sprint3.txt` (`ND07-A3WB`) en el directorio `home` del usuario `eortiz` junto con la fecha y hora de verificación.



Documenta el entorno de la máquina virtual (`Rocky Linux 10.3 Red Quartz`, familia RHEL/CentOS/Fedora y soporte hasta `2035-05-31`).

### 4. Estado activo de Docker y Minikube (Control Plane)
![Estado activo de Docker y Minikube](img/docker%20active.png)

Verifica que `docker.service` está `active` y que Minikube tiene `host`, `kubelet` y `apiserver` en `Running` con `kubeconfig` configurado.



## Video final — Aporte Emmanuel Ortiz
- Archivo / evidencia: `VID_20261220_131552.mp4` (versión final)
- Enlace de entrega: [Ver video en GitHub Release](https://github.com/lubosebastian-dot/so-proyecto-final/releases/download/v1.0-Ortiz/VID_20261220_131552.mp4)
- Aclaración técnica del relato: se documentan las VMs de **Rocky Linux** (2 GB RAM) y **Xubuntu** (ampliada a 4 GB RAM), particionamiento (`swap`, `/`, `/home`), resolución de IP dinámica y comandos de verificación (`df -h`, inspección de archivos en `/etc`).

## Captura del código exigido
- **Respaldo de verificación en consola:**
![Ortiz Aporte](img/IMG-20261220-WA0006.jpg)
Se adjunta esta captura limpia en consola como respaldo por si en el video (`VID_20261220_131552.mp4`) la salida resulta difícil de leer.

