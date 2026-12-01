<p align="center">
  <a href="https://angel-jasg.vercel.app/">
    <img src="assets/hero.svg" alt="Angel Flores — software local-first en Rust, fundador de Alpyr" width="100%">
  </a>
</p>

<p align="center">
  <a href="https://angel-jasg.vercel.app/"><b>sitio</b></a>
  &nbsp;·&nbsp;
  <a href="https://git.alpyr.net/Angel-JASG"><b>gitea</b></a>
  &nbsp;·&nbsp;
  <a href="https://www.youtube.com/@Angel_JASG"><b>youtube</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Angel-JASG?tab=repositories"><b>repos</b></a>
</p>

<br>

## Lo que estoy construyendo

<table>
<tr>
<td width="54%" valign="top">

<h3>klic</h3>

<p>Autoclicker de terminal: 1.8 MB, atajo global que se registra solo y backend Wayland
nativo sin root. Sin instalador, sin telemetría, sin red.</p>

<a href="https://github.com/Angel-JASG/klic">
  <img src="assets/klic.svg" alt="Interfaz de klic" width="100%">
</a>

<p><sub><a href="https://github.com/Angel-JASG/klic">código</a> · MIT</sub></p>

</td>
<td width="46%" valign="top">

<h3>Notas</h3>

<p>Notas Markdown con historial de versiones, búsqueda instantánea y sincronización P2P por
la red local. CRDT para ediciones concurrentes y fusión a tres bandas al guardar.</p>

<img src="assets/notas.png" alt="Notas en escritorio" width="100%">

<p><sub><a href="https://git.alpyr.net/Alpyr/Notas">código</a> · AGPL-3.0</sub></p>

</td>
</tr>
</table>

### analizy

CLI determinista que explica un código base: lenguajes, métricas, grafo de dependencias e
impacto de un cambio. Cada hallazgo cita su evidencia, sin IA en el pipeline y sin subir
tu código a ningún sitio.

```console
$ analizy .                            # análisis del proyecto actual
$ analizy assess                       # evaluación basada en evidencia
$ analizy affected src/db/client.ts    # qué depende de este archivo
```

<sub><a href="https://git.alpyr.net/Alpyr/analizy">código</a> · GPL-3.0</sub>

---

## Stack

<p align="center">
  <img alt="Rust" src="https://img.shields.io/badge/Rust-171c23?style=flat-square&logo=rust&logoColor=dea584">
  <img alt="Tauri" src="https://img.shields.io/badge/Tauri_2-171c23?style=flat-square&logo=tauri&logoColor=24c8db">
  <img alt="Svelte" src="https://img.shields.io/badge/Svelte-171c23?style=flat-square&logo=svelte&logoColor=ff3e00">
  <img alt="Astro" src="https://img.shields.io/badge/Astro-171c23?style=flat-square&logo=astro&logoColor=ff5d01">
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-171c23?style=flat-square&logo=sqlite&logoColor=44aadd">
  <img alt="Wayland" src="https://img.shields.io/badge/Wayland-171c23?style=flat-square&logo=wayland&logoColor=ffbc00">
  <img alt="Linux" src="https://img.shields.io/badge/Linux-171c23?style=flat-square&logo=linux&logoColor=e8eeff">
  <img alt="Gitea" src="https://img.shields.io/badge/Gitea-171c23?style=flat-square&logo=gitea&logoColor=609926">
</p>

---

## Cómo trabajo

- **Local-first por defecto.** Si una función necesita un servidor mío para funcionar, no
  está terminada.
- **Evidencia antes que opinión.** La misma entrada da la misma salida, y cada afirmación se
  puede rastrear hasta un dato.
- **Verificar, no suponer.** Compilar, ejecutar y medir. "Debería funcionar" no es un estado.

<br>

<p align="center">
  <sub>
    Alpyr — software local-first, productos GPL/AGPL e infraestructura self-hosted.<br>
    <a href="https://git.alpyr.net/Alpyr">git.alpyr.net/Alpyr</a>
  </sub>
</p>
