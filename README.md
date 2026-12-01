# Angel Flores

Fundador de **Alpyr** — *José Ángel Serrano Gándara*.

Construyo software **local-first** en Rust: los datos viven en tu máquina, sin cuentas,
sin telemetría y sin suscripciones. No es una postura de marketing — es la restricción
con la que diseño cada proyecto, y la que decide qué no se construye.

[**Sitio**](https://angel-jasg.vercel.app/) · [**YouTube**](https://www.youtube.com/@Angel_JASG) · [**Gitea**](https://git.alpyr.net/Alpyr)

---

## Lo que estoy construyendo

### Notas — tus ideas, siempre a mano

Aplicación de notas Markdown con historial de versiones, búsqueda instantánea (FTS5) y
sincronización directa entre dispositivos por la red local. Rust + Tauri 2 + Svelte 5.
Sin cuentas, sin nube obligatoria.

Las ediciones concurrentes se resuelven con CRDT y, al guardar, con fusión a tres bandas.
Si no hay forma segura de fusionar, la app lo dice: nunca sobrescribe en silencio.

![Notas en escritorio](assets/notas.png)

→ [Código y releases](https://git.alpyr.net/Alpyr/Notas)

### analizy — entender un proyecto antes de tocarlo

CLI determinista que identifica, mide y explica un código base: lenguajes, métricas,
historial de Git, grafo de dependencias e impacto de un cambio. Cada hallazgo cita la
evidencia que lo sostiene. Sin IA en el pipeline, sin subir tu código a ningún sitio, sin
puntuaciones inventadas.

```console
$ analizy .                 # análisis completo del proyecto actual
$ analizy assess            # evaluación basada en evidencia
$ analizy affected src/db/client.ts   # qué depende de este archivo
$ analizy audit             # red, autenticación, telemetría, modelos
```

→ [Código y releases](https://git.alpyr.net/Alpyr/analizy)

**Otros repos:**

- [Wallpapers-Interactivos](https://git.alpyr.net/Angel-JASG/Wallpapers-Interactivos) — wallpapers hechos con HTML, CSS y JS.
- [Auto-Click](https://github.com/Angel-JASG/Auto-Click) — autoclicker en Python para granjas de Minecraft.
- [Border-Controller](https://github.com/Angel-JASG/Border-Controller) — generador visual de `border-radius`.

---

## Cómo trabajo

- **Evidencia antes que opinión.** La misma entrada da la misma salida, y cada afirmación
  se rastrea hasta un dato.
- **Verificar, no suponer.** Compilar, ejecutar y medir. "Debería funcionar" no es un estado.

## Stack

`Rust` · `Tauri 2` · `Svelte` · `Astro` · `SQLite` · `Linux` (Arch + Hyprland) · `Gitea` autoalojado

---

<sub>Alpyr — software local-first, productos GPL/AGPL e infraestructura self-hosted.</sub>
