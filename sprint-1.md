 <div class="nav-bar">
  <a href="https://lubosebastian-dot.github.io/so-proyecto-final/"> Inicio 🏠 </a>
  <a href="https://lubosebastian-dot.github.io/so-proyecto-final/plan/plan-de-trabajo.html"> Plan de trabajo 📋 </a>
  <a href="https://lubosebastian-dot.github.io/so-proyecto-final/plan/ficha-version.html"> Ficha de versión 🖥️ </a>
  <a href="https://lubosebastian-dot.github.io/so-proyecto-final/sprint-2.html"> Sprint 2: Servicios ⚙️ </a>
  <a href="https://lubosebastian-dot.github.io/so-proyecto-final/sprint-3.html"> Sprint 3: Cierre 🚪 </a>
</div>



# (Xubuntu) parte grafica



## Particionamiento y `lsblk`
**Comando ejecutado:** `date && lsblk`

![Particionamiento manual](img/Particiones-graficas.png)  
![Arbol de bloques lsblk](img/lsblk-grafica.png)

En `Particiones-graficas.png` se muestra el particionamiento manual del disco virtual `sda` durante la instalación de Xubuntu, y en `lsblk grafica.png`  se verifica el árbol de bloques y puntos de montaje ya activos.

* `sda1` (ext4 / `/`, ~14-15 GB): Asignada al sistema base, librerías y paquetes con margen para actualizaciones.
* `sda2` (FAT32 / `/boot/efi`, ~1.1 GB): Destinada al arranque EFI en modo UEFI.
* `sda3` (`swap`, ~2 GB): Espacio de intercambio para respaldar la memoria RAM.
* `sda4` (ext4 / `/home`, ~8-8.7 GB): Separada para datos y configuraciones de usuario.
  

## Espacio en disco (`df -h`)
**Comando ejecutado:** `date && df -h`

![Uso de disco df -h](img/df-h-grafica.png)

Captura con el uso y espacio libre de las particiones montadas: `/dev/sda1` en `/` (14G total, 9.4G usado, 3.6G libre), `/dev/sda2` en `/boot/efi` (1.1G total, 6.4M usado, 1.1G libre) y `/dev/sda4` en `/home` (7.9G total, 336M usado, 7.1G libre), además de `tmpfs` y `loop`.



## Montajes persistentes (`/etc/fstab`)
**Comando ejecutado:** `date && cat /etc/fstab`

![Archivo fstab](img/cat-etc-fstab-grafica.png)

Captura que evidencia el montaje persistente mediante `UUID` para `/`, `/boot/efi`, `swap` y `/home`.



## Navegadores y editores
**Comando ejecutado:** `date && dpkg -l | grep -E "firefox|chromium|mousepad|geany"`

![Navegadores y editores instalados](img/Navegadores-edit-grafica.png)

Captura que confirma la instalación de `chromium-browser`, `firefox`, `mousepad` y `geany` en `g07-grafica`.


## Conexión SSH de `g07-grafica` hacia `g07-consola`
**Comandos ejecutados:** `ssh eortiz@192.168.1.20` y `date`

![Conexion SSH de grafica a consola](img/Conexion-de-grafica-a-consola.png)

Captura que muestra la sesión remota iniciada desde `g07-grafica` hacia `192.168.1.20` con cambio de prompt y marca de tiempo en el host destino.



## Rocky Linux consola

## Discos, particiones y volúmenes LVM
**Comando ejecutado:** `date && lsblk`

![Arbol de bloques lsblk](img/1.jpeg)

Captura que muestra la estructura del disco virtual `sda` (25 GB) en `g07-consola` con particionado manual y volúmenes lógicos LVM (`rlm_10-root`, `rlm_10-swap`, `rlm_10-var` y `rlm_10-home`), además de `/boot/efi`, `/boot` y `sr0`[cite: 1, 10].

- `rlm_10-root` (`/`): asignada para el sistema base y paquetes principales con margen suficiente.
- `rlm_10-swap` (`[SWAP]`): espacio de intercambio para apoyar la memoria RAM.
- `rlm_10-var` (`/var`): dimensionada con mayor capacidad para datos variables, registros y contenedores/imágenes.
- `rlm_10-home` (`/home`): destinada a los directorios y archivos de usuario[cite: 1, 10, 19].


## Espacio en disco (`df -h`)
**Comando ejecutado:** `date && df -h`

![Uso de disco df -h](img/espacio%20y%20montajes.jpeg)

Captura con el tamaño total, espacio usado, disponible y porcentaje de ocupación de los sistemas de archivos montados en `g07-consola` (`/` con 27% usado, `/boot`, `/boot/efi`, `/home`, `/var` y `tmpfs`)[cite: 2, 10].


## Montajes persistentes (`/etc/fstab`)
**Comando ejecutado:** `date && cat /etc/fstab`

![Archivo fstab](img/montajes%20persistentes.jpeg)

Captura que evidencia la configuración de montajes persistentes por `UUID` al inicio del sistema en `g07-consola` (`xfs`, `vfat` en `/boot/efi` y `swap`)[cite: 3, 10].


## Herramientas instaladas en consola
**Comando ejecutado:** `date && for cmd in make rsync curl git wget; do echo "=== $cmd ==="; $cmd --version | head -n 1; done`

![Herramientas CLI instaladas](img/Verificación%20de%20herramientas.jpeg)

Captura que comprueba la disponibilidad y versión de `make`, `rsync`, `curl`, `git` y `wget` en `g07-consola`[cite: 4, 10].


## Conexión SSH hacia Ubuntu 26.10
**Comandos ejecutados:** `ssh eortizflor@192.168.1.10` y `date`

![Conexion SSH a Ubuntu 26.10](img/conexión%20hacia%20ubuntu.jpeg)

Captura que muestra la sesión remota iniciada por SSH hacia el host con Ubuntu 26.10 y la verificación de fecha y hora (`date`) en el equipo remoto[cite: 5].


## instalación limpia 


## instalación consola
![Instantánea instalacion-limpia en g07-consola](img/instalacion%20consola%20.jpeg)

## instalación grafica
![Instantánea instalacion-limpia en g07-grafica](img/instalacion%20grafica%20.jpeg)
