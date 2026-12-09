<div class="nav-bar">
  <a href="https://lubosebastian-dot.github.io/so-proyecto-final/"> Inicio 🏠 </a>
  <a href="https://lubosebastian-dot.github.io/so-proyecto-final/plan/plan-de-trabajo.html"> Plan de trabajo 📋 </a>
  <a href="https://lubosebastian-dot.github.io/so-proyecto-final/plan/ficha-version.html"> Ficha de versión 🖥️ </a>
  <a href="https://lubosebastian-dot.github.io/so-proyecto-final/sprint-1.html"> Sprint 1: Montaje 🚀 </a>
  <a href="https://lubosebastian-dot.github.io/so-proyecto-final/sprint-3.html"> Sprint 3: Cierre 🚪 </a>
</div>



# Evidencias de Administración 

## 1. Usuarios y grupo 

![Creación del grupo](img/grupo_proyecto.png)


### ¿Qué se hizo?
Creamos el grupo `proyecto` con los miembros del equipo y configuramos el directorio `/srv/proyecto` con permisos `drwxrws---` para que los integrantes puedan crear archivos mientras otros usuarios tienen el acceso bloqueado.

### Comandos
```bash
date
id emmanuel
getent group proyecto
ls -ld /srv/proyecto
sudo -u emmanuel touch /srv/proyecto/prueba_emmanuel.txt
ls -ld /srv/proyecto
sudo -u invitado touch /srv/proyecto/prueba_invitado.txt
