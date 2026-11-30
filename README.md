# Casos paso a paso — Qué decir en la mesa

Westgate Sales Manager Training. Aplicación de práctica para Enrique.

Cada caso tiene su solución en audio, con opciones: entras al caso, oyes lo que
tienes que decir, y tocas lo que te contesta la familia para oír lo que sigue.

- **8 casos**, 41 pasos, con las frases exactas de Glenn (de la guía
  `guia-casos-paso-a-paso.pdf`, v2).
- **Audios en español y en inglés** en cada paso. El inglés va en voz de hombre
  (Helio, `avocado_v2:MAI_03`), a velocidad 90 — lenta lo justo para
  entenderla, hablando normal, con calma y seguridad. El español va en voz de
  Sacha (`avocado_v2:vd2_dusky_tambourine`).
- **La escalera de drops** al final de la página principal.
- Se instala en el teléfono como aplicación (manifest + iconos).

## Archivos

- `index.html` — la aplicación (una sola página, lee `cases.json`).
- `cases.json` — los 8 casos con sus pasos, frases y ramificaciones
  (fuente editable: `src/cases.json`).
- `manifest.json`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`.
- `audio/` — los audios de cada paso (español + inglés).
- `src/` — fuente editable y scripts de construcción/generación de audio.

Solo para Enrique. Esto NO es la aplicación de grabaciones de entrenamiento.
