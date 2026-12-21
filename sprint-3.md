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


## 5. Inicio de Minikube y verificación del clúster

![Inicio de Minikube y nodo](img/minikube%20y%20nodo.png)

* **Configuración del clúster:** Se confirma que `kubectl` quedó configurado para trabajar con el clúster local `minikube` y el namespace `default` por defecto.
* **Verificación de nodos (`kubectl get nodes`):** Muestra que el nodo principal `minikube` (con rol `control-plane`) está activo en estado `Ready` con Kubernetes `v1.37.0`.
* **Pods del sistema (`kubectl get pods -A`):** Lista los componentes esenciales del clúster en el namespace `kube-system` (como `etcd-minikube`, `kube-apiserver`, `kube-controller-manager`, `kube-scheduler`, `kube-proxy`, `kindnet`, `storage-provisioner` y `coredns`), verificando que se encuentran en ejecución (`Running`).

---

## 6. Creación, exposición y escalado del Deployment

![Creación y escalado del deployment](img/deployment.png)

* **Creación del despliegue (`kubectl create deployment demo-nginx --image=nginx:alpine`):** Despliega la aplicación `demo-nginx` usando la imagen ligera `nginx:alpine`.
* **Exposición del servicio (`kubectl expose deployment demo-nginx --port=80 --target-port=80`):** Crea un servicio interno de tipo `ClusterIP` en el puerto `80/TCP` para enrutar el tráfico hacia los pods.
* **Escalado (`kubectl scale deployment/demo-nginx --replicas=2`):** Aumenta el despliegue a 2 réplicas para mejorar la disponibilidad y valida su estado con `kubectl rollout status deployment/demo-nginx` (`successfully rolled out`).
* **Verificación de pods y servicio (`kubectl get pods -o wide` y `kubectl get svc demo-nginx`):** Confirma que ambos pods están en estado `Running` (`1/1`) con sus respectivas IPs internas (`10.244.0.3` y `10.244.0.4`), y que el servicio `demo-nginx` tiene asignada la `CLUSTER-IP` `10.105.70.122`.

---

## 7. Prueba de conectividad con un Pod temporal

![Prueba con pod temporal](img/pod%20temporal.png)

* **Ejecución de pod efímero (`kubectl run curl-test --rm -i --tty --image=curlimages/curl -- curl -sI http://demo-nginx`):** Levanta un contenedor temporal con `curl` para probar la conectividad interna contra el nombre DNS del servicio `demo-nginx`.
* **Petición HTTP:** El parámetro `-sI` realiza una consulta silenciosa para obtener únicamente las cabeceras de respuesta del servidor web.
* **Resultado exitoso:** La respuesta `HTTP/1.1 200 OK` (con `Server: nginx/1.31.11`) valida que tanto el DNS interno como el enrutamiento del servicio funcionan correctamente.
* **Autoeliminación:** Al incluir la bandera `--rm`, el pod de prueba se elimina automáticamente al terminar (`pod "curl-test" deleted`).

---

## 8. Limpieza de recursos

<img width="862" height="110" alt="eliminacion de prueba " src="https://github.com/user-attachments/assets/2408d74b-23b1-4c8a-a5d5-c4f3da26e111" />


* **Eliminación del servicio (`kubectl delete svc demo-nginx`):** Borra el servicio interno expuesto para la prueba.
* **Eliminación del despliegue (`kubectl delete deployment demo-nginx`):** Elimina el despliegue `demo-nginx` junto con sus réplicas (pods) asociadas.
* **Optimización de recursos:** Esta limpieza libera memoria RAM y CPU en el clúster para no sobrecargar la máquina virtual.



## Video final — Aporte Emmanuel Ortiz
- Archivo / evidencia: `VID_20261220_131552.mp4` (versión final)
- Enlace de entrega: [Ver video en GitHub Release](https://github.com/lubosebastian-dot/so-proyecto-final/releases/download/v1.0-Ortiz/VID_20261220_131552.mp4)
- Aclaración técnica del relato: se documentan las VMs de **Rocky Linux** (2 GB RAM) y **Xubuntu** (ampliada a 4 GB RAM), particionamiento (`swap`, `/`, `/home`), resolución de IP dinámica y comandos de verificación (`df -h`, inspección de archivos en `/etc`).

## Captura del código exigido
- **Respaldo de verificación en consola:**
![Ortiz Aporte](img/IMG-20261220-WA0006.jpg)
Se adjunta esta captura limpia en consola como respaldo por si en el video (`VID_20261220_131552.mp4`) la salida resulta difícil de leer.


### Video Final - Aporte Adrián Balanta 
- Archivo /evidencia: `video_adrian.mp4` (Versión final)
- Enlace de entrega:** [Ver video en GitHub Relase](https://github.com/lubosebastian-dot/so-proyecto-final/releases/download/v1.0-balanta/video_adrian.mp4)
- Aclaración técnica del relato:** Gestión del reposito en GitHub y publicación del sitio en GitHub Pages (`https://lubosebastian-dot.github.io/so-proyecto-final/`), Organización de sprints, navegacion, estilos visuales en axul y negro, registro de cambios mediante commits, y desarollo de los 3 primeros puntos del sprint 3 (Dockerfile comentado desde la imagen base, ciclo de vida del contenedor y publicación en Docker Hub con README).

## Captura del código exigido
- **Respaldo de verificación en consola:**
![balanta aporte](img/evidencia_adrian1.jpeg)
Se adjunta esta captura limpia en consola como respaldo por si en el video (`video_adrian.mp4`) la salida resulta difícil de leer.

### Video Final - Aporte Sebastián Lubo Mejía
- Archivo / evidencia: `video_sebastian.mp4` (Versión final)
- Integridad (SHA-256): `ded0fd378469288bf02c6f353ad5817f8ce8248020e3a25d8339f9b560d4ce6f`
- Enlace de entrega: https://github.com/lubosebastian-dot/so-proyecto-final/releases/download/v1.0-lubo/sustentacion.mp4
- Aclaración técnica del relato: Participación en la organización del repositorio (Sprint 0), configuración de máquinas virtuales en VirtualBox (Xubuntu y Rocky Linux 10.3), documentación de SSH y particionamiento, activación de Docker (`docker.service` con `iptables-nft` y `/usr/bin/systemctl`), despliegue de clúster Kubernetes con `minikube` (driver `docker`, `--memory=2048mb --cpus=2`), validación con `demo-nginx` (despliegue, escalado, servicio y prueba interna con `curl`) y limpieza de recursos.

## Captura del código exigido
- **Respaldo de verificación en consola:**
<img width="1278" height="523" alt="WhatsApp Image 2026-12-21 at 12 21 41 PM" src="https://github.com/user-attachments/assets/fcca3824-3c56-4196-86b1-25f7efec8abc" />

Se adjunta esta captura limpia en consola como respaldo por si en el video (`video_sebastian.mp4`) la salida resulta difícil de leer.

