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



## ROCKY LYNUX CONSOLA


## Discos, particiones y volúmenes LVM

