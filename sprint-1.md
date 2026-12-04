 <div class="nav-bar">
  <a href="https://lubosebastian-dot.github.io/so-proyecto-final/"> Inicio 🏠 </a>
  <a href="https://lubosebastian-dot.github.io/so-proyecto-final/plan/plan-de-trabajo.html"> Plan de trabajo 📋 </a>
  <a href="https://lubosebastian-dot.github.io/so-proyecto-final/plan/ficha-version.html"> Ficha de versión 🖥️ </a>
  <a href="https://lubosebastian-dot.github.io/so-proyecto-final/sprint-2.html"> Sprint 2: Servicios ⚙️ </a>
  <a href="https://lubosebastian-dot.github.io/so-proyecto-final/sprint-3.html"> Sprint 3: Cierre 🚪 </a>
</div>






![Particionamiento manual](img/Particiones-graficas.png)
## Particionamiento y `lsblk`
**Comando ejecutado:** `date && lsblk`

![Particionamiento manual](img/Particiones-graficas.png)
![Arbol de bloques lsblk](img/lsblk grafica.png)

En `Particiones-graficas.png` se muestra el particionamiento manual del disco virtual `sda` durante la instalación de Xubuntu, y en `lsblk grafica.png` (`jue 03 dic 2026 22:50:22 -05`) se verifica el árbol de bloques y puntos de montaje ya activos.

* `sda1` (ext4 / `/`, ~14-15 GB): Asignada al sistema base, librerías y paquetes con margen para actualizaciones.
* `sda2` (FAT32 / `/boot/efi`, ~1.1 GB): Destinada al arranque EFI en modo UEFI.
* `sda3` (`swap`, ~2 GB): Espacio de intercambio para respaldar la memoria RAM.
* `sda4` (ext4 / `/home`, ~8-8.7 GB): Separada para datos y configuraciones de usuario.

  
![Arbol de bloques lsblk](img/lsblk-grafica.png)
