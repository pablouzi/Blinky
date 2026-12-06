# Blinky — Mascota 3D para Realidad Aumentada (AR)

Modelo 3D, rig completo optimizado para glTF/AR y 3 animaciones estilo cartoon listas para exportar y reproducir en AR.

## Archivos incluidos

- **`blinky.blend`** — Escena de Blender con el modelo, texturas optimizadas `1024 × 1024` en WebP empaquetadas, rig `Blinky_Rig` (IK en piernas, controles faciales de parpadeo y mirada, cadena de mechón de 3 huesos y controles individuales para los 4 dedos y sus 3 falanges) y las 3 acciones protegidas con *Fake User*:
  - **`Idle`** (`8.00 s` en loop exacto): reposo vivo con respiración, parpadeos, miradas curiosas, malabarismo en cascada con 3 esferas brillantes y remate cómico con triple golpe en la cabeza.
  - **`BallSpin_Jump`** (`3.08 s`): gesto de lanzamiento hacia adelante, transformación en bola con giros a ras de suelo con ojos cerrados, salto con el puño arriba y vuelta exacta a `Idle`.
  - **`Cursor_Boomerang`** (`5.25 s`): agarra el triángulo azul de su frente, lo observa debajo de su mirada, lo lanza con fuerza haciendo un spin completo de 360° y equilibrio en un pie mientras vuelve como búmeran a su frente.
- **`blinky.glb`** — Exportación binaria glTF 2.0 optimizada para AR (**1.31 MB**, 49 huesos de deformación, texturas `1024 × 1024` JPEG/ORM, y las 3 animaciones horneadas con transición limpia a `Idle`).
- **`AGENTS.md`** — Reglas permanentes de estilo de animación cartoon (anticipación, *overlapping*, acción secundaria y compatibilidad AR/glTF).
