<div class="nav-bar">
 <div class="nav-bar">
  <a href="https://lubosebastian-dot.github.io/so-proyecto-final/"> Inicio 🏠 </a>
  <a href="https://lubosebastian-dot.github.io/so-proyecto-final/plan/plan-de-trabajo.html"> Plan de trabajo 📋 </a>
  <a href="https://lubosebastian-dot.github.io/so-proyecto-final/plan/ficha-version.html"> Ficha de versión 🖥️ </a>
  <a href="https://lubosebastian-dot.github.io/so-proyecto-final/sprint-1.html"> Sprint 1: Montaje 🚀 </a>
  <a href="https://lubosebastian-dot.github.io/so-proyecto-final/sprint-2.html"> Sprint 2: Servicios ⚙️ </a>
  <a href="https://lubosebastian-dot.github.io/so-proyecto-final/sprint-3.html"> Sprint 3: Cierre 🚪 </a>
</div>

# Plan de trabajo - Grupo 07

<style>
  table, thead, tbody, tr, th, td {
    background-color: #0b1324 !important;
    background: #0b1324 !important;
    color: #e2e8f0 !important;
    border-color: #1e3a8a !important;
  }
  th {
    background-color: #172554 !important;
    background: linear-gradient(90deg, #0f172a, #1e3a8a) !important;
    color: #ffffff !important;
  }
  tr:nth-child(even), tr:nth-child(even) td {
    background-color: #09101f !important;
    background: #09101f !important;
  }
  tr:hover, tr:hover td {
    background-color: #132242 !important;
    background: #132242 !important;
  }
  code {
    background-color: #0f172a !important;
    color: #7dd3fc !important;
    border: 1px solid #1e3a8a !important;
  }
</style>

| Integrante | Código | Rol | Qué hace y archivos asignados |
|---|---|---|---|
| Adian Camilo Balanta Gómez | 2565171 | Coordinación, repositorio y VMs/red | Crea el repositorio público en GitHub, entrega el enlace en el campus, mantiene `plan/plan-de-trabajo.md`, instala `g07-grafica` (Xubuntu) y `g07-consola` (Rocky Linux), configura la red (NAT y solo-anfitrión), SSH e instantáneas `instalacion-limpia`. |
| Seabstian Lubo Mejia | 2565066 | Seguridad, scripts y procesos | Crea usuarios, grupo `proyecto` y `/srv/proyecto`, configura `sudo`, permisos (`chmod`/`chown`), firewall, llave SSH y actualización del sistema; desarrolla el script gráfico (`.desktop`) y el script de consola; realiza las pruebas de procesos (`zombi.py`) y mantiene `plan/ficha-version.md`. |
| Emanuel Ortiz Flor | 2564959 | Docker, Kubernetes y sitio web | Instala Docker Engine, construye y publica la imagen basada en Alpine en Docker Hub, despliega en Minikube/Kubernetes, configura el sitio en GitHub Pages (`_config.yml` con `lang: es`), integra capturas, cuadro comparativo, conclusiones y videos. |

*Nota: todos los integrantes participan en los videos y realizan al menos 2 commits propios en cada sprint (sprints 1, 2 y 3) en sus archivos correspondientes.*

## Fechas de cierre de los sprints (11:55 p. m., salvo sustentación)
- **Sprint 0 (Arranque):** jueves 19 de noviembre de 2026
- **Sprint 1 (Montaje):** jueves 26 de noviembre de 2026
- **Sprint 2 (Servicios):** jueves 10 de diciembre de 2026
- **Sprint 3 (Cierre):** jueves 17 de diciembre de 2026
- **Sustentación:** viernes 18 de diciembre de 2026
