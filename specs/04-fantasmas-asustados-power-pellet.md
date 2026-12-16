# SPEC 04 — Fantasmas asustados al comer power pellet

> **Status:** Implemented
> **Depends on:** SPEC 02, SPEC 03
> **Date:** 2026-12-15
> **Objective:** Hacer que al comer un power pellet Pac-Man pueda comerse a los fantasmas durante 15 segundos, mientras estos huyen y cambian de apariencia.

## Alcance

**Entra:**

- En `src/js/game.js`, agregar estado de modo asustado en la partida: `frightenTimer` (frames restantes; `0` = inactivo) inicializado en `0` en `createGame()`.
- En `src/js/game.js`, al comer un power pellet (`tile === 4`, comportamiento existente de SPEC 03: `+50`, `grid` a `0`, `dotsRemaining--`), activar/reiniciar `game.frightenTimer = 900` (15 s a 60 fps) e invertir la dirección (`OPPOSITE[dir]`) de cada fantasma que esté fuera del pen (`inPen === false`).
- En `src/js/game.js`, durante cada `update()`, decrementar `game.frightenTimer` en 1 mientras sea `> 0`.
- En `src/js/game.js`, cambiar la resolución de colisión Pac-Man/fantasma: si el modo asustado está activo (`frightenTimer > 0`) y el fantasma está fuera del pen (`inPen === false`), comer al fantasma (`score += 200`, fantasma vuelve a su posición inicial del pen con `inPen: true`, `releaseIn: 300` = 5 s, `dir: 'up'`, `x/y/spawnX` según `GHOST_STARTS`) y no perder vida; si no, mantener la colisión normal (pierde vida / reset / derrota).
- En `src/js/game.js`, en `decideGhost()`, mientras el modo asustado está activo y el fantasma no está en `inPen`, elegir la dirección válida (sin retroceder salvo callejón) que maximiza la distancia Manhattan a la celda actual de Pac-Man (huida). Mantener la lógica existente de salida del pen cuando `inPen === true` y la lógica normal por `kind` cuando no hay modo asustado.
- En `src/js/game.js`, mantener velocidad de fantasmas en `GHOST_SPEED` (sin cambios) y no hacer comestibles a fantasmas que aún no han salido del pen.
- En `src/js/game.js`, al perder una vida (`resetPositions()`) y al reiniciar partida (`createGame()`), cancelar el modo asustado (`frightenTimer = 0`) y dejar fantasmas en estado normal reiniciado.
- En `src/js/render.js`, dibujar fantasmas asustados (fuera del pen mientras `frightenTimer > 0`) en azul (`#2121de`); en los últimos 2 segundos (`frightenTimer <= 120`) alternar azul/blanco como aviso de parpadeo. Fantasmas en el pen o fuera de modo asustado se dibujan con su color normal.

**Fuera de alcance (para specs futuras):**

- Puntuación escalonada por fantasma comido en el mismo power pellet (`200/400/800/1600`).
- Animación de “ojos” regresando al pen, sonidos, o efectos de congelación/pausa al comer.
- Cambiar velocidad de fantasmas asustados o de Pac-Man.
- Cambiar el color de Pac-Man durante el modo asustado.
- Cambiar posiciones/valor de power pellets, cantidad de dots, mapa, HUD, controles, túnel o reglas de victoria/derrota fuera de lo necesario.
- IA de huida avanzada (pathfinding global); se usa solo la regla local de maximizar distancia Manhattan en la intersección.

## Modelo de datos

Se reutiliza el modelo existente (`game.grid`, `game.pacman`, `game.ghosts`, `game.score`, `game.lives`, `game.dotsRemaining`, `game.state`) y se agrega estado de asustado.

```js
// src/js/game.js (createGame)
{
  // ...existente...
  frightenTimer: 0, // frames restantes de modo asustado; 0 = inactivo
}

// src/js/game.js (fantasma en runtime; campos existentes + uso en esta spec)
{
  x, y, dir, speed, kind, name, color,
  releaseIn, // frames para salir; al ser comido se pone en 300 (5 s)
  spawnX,
  inPen,     // true en pen; un fantasma comido vuelve a true
}
```

Convenciones:

- `frightenTimer` se activa/reinicia a `900` al comer `tile === 4`.
- Un fantasma es comestible solo si `game.frightenTimer > 0` y `g.inPen === false`.
- Comer un fantasma asustado: `game.score += 200`; el fantasma pasa a `x = GHOST_STARTS[i].x`, `y = GHOST_STARTS[i].y`, `spawnX = GHOST_STARTS[i].x`, `dir = 'up'`, `inPen = true`, `releaseIn = 300`. No cambia `frightenTimer`.
- Al activarse el modo asustado, cada fantasma con `inPen === false` invierte dirección (`dir = OPPOSITE[dir]`).
- Al terminar `frightenTimer` (llega a `0`), los fantasmas fuera del pen vuelven a su IA normal en la siguiente decisión de intersección; no se requiere resetear posiciones.
- Al perder una vida o crear/reiniciar partida, `frightenTimer = 0`.

## Plan de implementación

1. **Estado y activación del modo asustado (`src/js/game.js`).** Agregar `frightenTimer: 0` en `createGame()`. En `movePacman()`, cuando se coma `tile === 4` (además del score/dot existente), poner `game.frightenTimer = 900` e invertir `dir` a los fantasmas con `inPen === false`. Verificación manual: comer un power pellet y confirmar en consola que `game.frightenTimer` vale 900 y baja.
2. **Temporizador y colisión comestible (`src/js/game.js`).** En `update()`, decrementar `frightenTimer` si `> 0`. En el bucle de colisión, si hay colisión y el fantasma es comestible (`frightenTimer > 0 && !g.inPen`), sumar 200 puntos y reubicar ese fantasma en el pen con `releaseIn = 300`, `inPen = true`, `dir = 'up'`, posición/spawn inicial; no restar vida ni llamar `resetPositions()`. Si no es comestible, mantener la lógica actual de vida/derrota/reset. Verificación manual: comer pellet, tocar fantasma y ver +200 y que reaparece en el pen.
3. **Huida y espera de 5 s (`src/js/game.js`).** En `decideGhost()`, después del caso `inPen` (salida al objetivo de puerta), agregar caso de huida cuando `game.frightenTimer > 0`: elegir entre direcciones válidas (sin opuesta salvo callejón) la que tenga mayor distancia Manhattan a Pac-Man. Mantener caso normal (`kind`) cuando no hay asustado. Confirmar que el fantasma comido (`inPen: true`, `releaseIn = 300`) no se mueve hasta agotar 300 frames y luego sale por la puerta con la lógica existente. Verificación manual: fantasma huye durante 15 s; fantasma comido espera ~5 s en pen y luego sale.
4. **Reset/render (`src/js/game.js`, `src/js/render.js`).** En `resetPositions()` poner `frightenTimer = 0` (o limpiar en el punto central usado por pérdida de vida) y asegurar que el estado reiniciado no quede asustado. En `drawGhost()`, recibir estado de asustado (por parámetro o leyendo `game`/timer según firma elegida en implementación) y dibujar azul `#2121de` cuando aplique; si `frightenTimer <= 120` alternar color azul/blanco por frame (parpadeo). Mantener ojos/pupilas y forma. Verificación manual: ver azul, parpadeo final, y vuelta a color normal.
5. **Verificación manual completa.** Abrir `src/index.html` y validar todos los criterios de aceptación; confirmar consola sin errores.

## Criterios de aceptación

- [ ] El juego carga sin errores en consola al abrir `src/index.html`.
- [ ] Al comer un power pellet, `score` sube 50 (comportamiento existente) y los fantasmas fuera del pen entran en modo asustado por 15 segundos.
- [ ] Durante el modo asustado, los fantasmas fuera del pen se ven azules y huyen de Pac-Man (se alejan en las intersecciones en lugar de perseguir).
- [ ] En los últimos 2 segundos del modo asustado los fantasmas asustados parpadean (alternan azul/blanco) antes de volver a normal.
- [ ] Si Pac-Man toca un fantasma asustado (fuera del pen), gana 200 puntos, no pierde vida, y ese fantasma reaparece en el pen.
- [ ] Un fantasma comido espera 5 segundos en el pen antes de volver a salir; al salir usa la salida normal por la puerta y luego retoma comportamiento normal.
- [ ] Un fantasma que aún no ha salido del pen no es comestible por estar activo el modo asustado.
- [ ] Comer otro power pellet mientras el modo asustado está activo reinicia el temporizador a 15 segundos.
- [ ] Al perder una vida o al reiniciar la partida, el modo asustado se cancela y los fantasmas vuelven a su estado/color normal.
- [ ] Al terminar los 15 segundos sin comer otro pellet, los fantasmas vuelven a su comportamiento y color normales.
- [ ] No hay regresiones: movimiento de Pac-Man, comer dots, túnel, colisión normal con fantasma no asustado, conteo de vidas y overlays GANASTE/PERDISTE funcionan como antes.

## Decisiones

- **Sí:** puntuación fija de `200` por fantasma comido (no escalonada). Razón: MVP simple, decidido en aclaración.
- **Sí:** fantasma comido reaparece en el pen y espera `5 s` (`releaseIn = 300`) antes de salir. Razón: pedido explícito; evita reentrada instantánea.
- **Sí:** huida local por intersección maximizando distancia Manhattan y misma velocidad (`GHOST_SPEED`). Razón: se percibe como huida y no rompe el sistema de alineación.
- **Sí:** invertir dirección al activarse el asustado para fantasmas fuera del pen. Razón: feedback clásico inmediato de cambio de modo.
- **Sí:** apariencia azul (`#2121de`) y parpadeo azul/blanco en los últimos 2 s; Pac-Man mantiene color amarillo. Razón: aviso claro sin confundir al jugador.
- **Sí:** comer otro power pellet reinicia el timer a 15 s. Razón: comportamiento esperado y confirmado.
- **No:** puntuación escalonada 200/400/800/1600. Razón: fuera del alcance acordado.
- **No:** animación de ojos / retorno “comido” visual. Razón: complejidad innecesaria para este MVP.
- **No:** cambiar velocidad de fantasmas asustados. Razón: requiere valores compatibles con el snap/alineación.

## Riesgos

| Riesgo                                                                              | Mitigación                                                                                                                                                              |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| La colisión come un fantasma que está en el pen o justo reapareciendo               | Condicionar comer fantasma a `frightenTimer > 0 && !g.inPen`; al comerlo se fuerza `inPen = true` y `releaseIn = 300`.                                                  |
| El parpadeo depende del frame global y se ve irregular                              | Usar un toggle determinista basado en `frame`/timer (por ejemplo `Math.floor(frame / 10) % 2`) en `render.js`.                                                          |
| Invertir dirección al activar asustado deja una dirección inválida en un caso borde | Aplicar inversión solo si la dirección opuesta es válida o dejar que la próxima decisión en celda alineada corrija; validar manualmente en pasillos y cerca de paredes. |
| El reset por pérdida de vida deja `frightenTimer` activo                            | Limpiar `frightenTimer = 0` en `resetPositions()`/flujo de vida perdida y verificar con prueba manual.                                                                  |

## Qué **no** entra en esta spec

- Puntuación escalonada 200/400/800/1600 por cadena de fantasmas.
- Animación de ojos, sonidos, o freeze-frame al comer fantasma.
- Cambios de velocidad, cambios de color de Pac-Man, o nuevo HUD.
- Cambios de mapa/pellets fuera de lo ya definido en SPEC 03.

Cada uno de esos puntos, si se hace, va en su propia spec.
