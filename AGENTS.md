# Reglas del proyecto — Animación de personajes (Blinky)

## Estilo de animación obligatorio
Para todas las animaciones de personajes en este proyecto, animar siempre con **estilo cartoon** y movimiento **natural, dinámico y orgánico** (nunca mecánico ni robótico), aplicando de forma consistente los principios clásicos de animación:

1. **Anticipación (*Anticipation*)**: preceder cada acción principal (salto, giro, lanzamiento, saludo, cambio de pose) con un impulso o preparación clara (agachada/*squash*, torsión o retroceso).
2. **Acción superpuesta y desfase (*Overlapping Action & Follow-Through*)**: evitar que todas las partes del cuerpo inicien o terminen en el mismo frame. Escalonar el movimiento de raíz a extremos (`Body` → `Head`/extremidades → `Forearm` → `Hand`/dedos → cadena de mechón `Hair_01/02/03`) con curvas asimétricas y *overshoot* amortiguado.
3. **Acción secundaria (*Secondary Action*)**: acompañar siempre el gesto principal con vida en el resto del cuerpo: acomodo/pivote de pies, respiración continua, movimiento orgánico del mechón por inercia, parpadeos naturales, mirada activa de pupilas (`CTRL_LookAt`) y reacciones de la ceja cursor (`Eyebrow_Cursor`).
4. **Compatibilidad AR / glTF 2.0**: mantener todas las animaciones 100% basadas en transformaciones de huesos del rig (`use_deform = True`, ≤ 4 influencias por vértice, sin geometría extra ni modificadores incompatibles) y con transición limpia desde/hacia `Idle` frame 1.
