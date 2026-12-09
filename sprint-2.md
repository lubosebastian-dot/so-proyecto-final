<style>
  pre,
  pre code,
  .highlight,
  .highlight pre,
  .highlight code,
  div.highlighter-rouge .highlight {
    background-color: #0d0d12 !important;
    color: #c084fc !important;
    border-radius: 6px;
  }

  pre code span,
  .highlight code span {
    color: #c084fc !important;
    background: transparent !important;
  }
</style>

<div class="nav-bar">
  <a href="https://lubosebastian-dot.github.io/so-proyecto-final/"> Inicio 🏠 </a>
  <a href="https://lubosebastian-dot.github.io/so-proyecto-final/plan/plan-de-trabajo.html"> Plan de trabajo 📋 </a>
  <a href="https://lubosebastian-dot.github.io/so-proyecto-final/plan/ficha-version.html"> Ficha de versión 🖥️ </a>
  <a href="https://lubosebastian-dot.github.io/so-proyecto-final/sprint-1.html"> Sprint 1: Montaje 🚀 </a>
  <a href="https://lubosebastian-dot.github.io/so-proyecto-final/sprint-3.html"> Sprint 3: Cierre 🚪 </a>
</div>



# Evidencias de Administración 

## 1. Usuarios y grupo 

![Creación del grupo](img/grupo-proyecto.png)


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
```

## 2. Sudo y permisos 


![Sudo y permisos en archivo de prueba](img/s2-p2-sudo.png)

### ¿Qué se hizo?
Copiamos un archivo de prueba a `/tmp/prueba_sudo.txt`, asignamos su propietario y grupo (`eortiz:proyecto`) y ajustamos los permisos a `640` con `sudo` para comprobar el contraste entre lectura permitida y denegada.

### Comandos
```bash
date && sudo cp ~/archivo_prueba.txt /tmp/prueba_sudo.txt && sudo chown eortiz:proyecto /tmp/prueba_sudo.txt && sudo chmod 640 /tmp/prueba_sudo.txt && ls -l /tmp/prueba_sudo.txt
sudo -u emmanuel cat /tmp/prueba_sudo.txt ; echo "Exit permitido: $?" ; sudo -u invitado cat /tmp/prueba_sudo.txt ; echo "Exit denegado: $?"
```

## 3. Firewall 

![Cortafuegos](img/s2-p3-firewall.png)

### ¿Qué se hizo?
Verificamos que el servicio de cortafuegos estuviera en ejecución, abrimos el puerto `8080/tcp` y consultamos la lista de puertos habilitados.

### Comandos
```bash
date
sudo firewall-cmd --state
sudo firewall-cmd --add-port=8080/tcp
sudo firewall-cmd --list-ports
```

## 4. Llave SSH y actualización 

![SHH](img/s2-p4-ssh-update.png)

### ¿Qué se hizo?
Mostramos la clave pública SSH (`ed25519`) generada para el Sprint 2 y ejecutamos la actualización de caché de metadatos de paquetes.

### Comandos
```bash
date
cat ~/.ssh/id_ed25519_s2.pub
sudo dnf makecache -q
```

## 5. Procesos 

![Proces](img/procesos.png)

### ¿Qué se hizo?
Consultamos los primeros procesos activos del sistema con `ps aux` y filtramos los procesos de terminal y shell (`xfce4-terminal` y `bash`) mediante `ps -ef` y `grep`.

### Comandos
```bash
date && ps aux | head -n 15
date && ps -ef | grep -E "bash|xfce4-terminal" | grep -v grep
```

## 6. Script gráfico 

![aviso](img/aviso_grafica.png)

### ¿Qué se hizo?
Creamos el script gráfico, configuramos su ícono en el escritorio y lo ejecutamos mostrando la ventana de aviso junto a la terminal con fecha y listado del directorio de scripts.

### Comandos
```bash
date
ls -la ~/scripts ~/Desktop
```

## 7. Script de consola 

![aviso de consola](img/aviso_consola.png)

### ¿Qué se hizo?
Creamos el script `~/scripts/aviso_consola.sh`, le asignamos permisos de ejecución con `chmod +x` y probamos una ejecución válida y otra fallida mostrando sus códigos de salida (`$?`).

### Comandos
```bash
mkdir -p ~/scripts && cat << 'EOF' > ~/scripts/aviso_consola.sh
#!/usr/bin/env bash
echo "=== Sprint 2 - Script de Consola ==="
echo "Usuario: $USER \vert{} Host:$(hostname)"
date
EOF
chmod +x ~/scripts/aviso_consola.sh
date && ~/scripts/aviso_consola.sh ; echo "Código éxito: $?" ; ~/scripts/script_inexistente.sh ; echo "Código fallo: $?"
```

## 8. Docker Engine

![docker](img/docker-vm.png)

### ¿Qué se hizo?
Activamos el grupo `docker` en la sesión con `newgrp docker`, verificamos la versión de Docker y el listado de contenedores, y ejecutamos el contenedor `hello-world`.

### Comandos
```bash
newgrp docker
date && docker --version && docker ps -a
docker run --rm hello-world && docker ps -a
```
