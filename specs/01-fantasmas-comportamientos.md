# SPEC 01 — Cuatro fantasmas con comportamientos distintos

> **Status:** Approved
> **Depends on:** —
> **Date:** 2026-12-10
> **Objective:** Agregar 4 fantasmas con comportamientos distintos, incluyendo uno que persigue agresivamente a Pac-Man y una salida escalonada del pen.

## Alcance

**Entra:**

- Ampliar de 2 a 4 fantasmas en `src/js/maze.js` (`GHOST_STARTS`) con nombre, tipo y color definidos.
- Implementar 4 comportamientos de decisión en `src/js/game.js`: `hunter` (agresivo), `ambusher`, `patrol` y `random`.
- Salida escalonada del pen: cada fantasma sale 2 segundos después del anterior (basado en frames).
- Mantener los 2 comportamientos existentes (`hunter`, `random`) y ajustar `hunter` como el fantasma agresivo.
- Actualizar el render en `src/js/render.js` para dibujar los 4 fantasmas con el color correcto por fantasma.
- Reiniciar posiciones y timers de salida al perder una vida y al iniciar/reiniciar partida.

**Fuera de alcance (para specs futuras):**

- Power pellets y modo frightened (fantasmas vulnerables).
- Modos scatter/chase por temporizador global tipo arcade original.
- Animación de ojos al “comer” un fantasma o al regresar al pen.
- Sonidos, música y efectos.
- Nuevos niveles, cambios de velocidad por nivel o progresión.
- Cambios de puntuación, vidas, HUD o condiciones de victoria/derrota.

## Modelo de datos

Se reutiliza el modelo existente (`game.grid`, `game.pacman`, `game.ghosts`, `game.state/score/lives/dotsRemaining`) y se extiende la definición de fantasmas.

```js
// src/js/maze.js
const GHOST_STARTS = [
  { x: 11, y: 14, kind: "hunter", name: "blinky", color: "#ff0000" }, // rojo, agresivo
  { x: 12, y: 14, kind: "ambusher", name: "pinky", color: "#ffb8ff" }, // rosa
  { x: 15, y: 14, kind: "patrol", name: "inky", color: "#00ffff" }, // cian
  { x: 16, y: 14, kind: "random", name: "clyde", color: "#ffb852" }, // naranja
];
```

```js
// src/js/game.js (forma de cada fantasma en runtime)
{
  x, y,                 // float en unidades de celda
  dir: 'up',
  speed: GHOST_SPEED,   // 0.1 (sin cambios)
  kind: 'hunter' | 'ambusher' | 'patrol' | 'random',
  name: 'blinky' | 'pinky' | 'inky' | 'clyde',
  color: '#rrggbb',
  releaseIn: 0,         // frames restantes para salir; 0 = activo
}
```

Convenciones:

- El orden de `GHOST_STARTS` define el orden de salida: índice 0 sale en `frame 0`, índice 1 en `120`, índice 2 en `240`, índice 3 en `360` (120 frames ≈ 2 segundos a 60fps).
- `releaseIn` se inicializa como `index * 120` en `createGame()` y se reinicia igual en `resetPositions()`.
- Mientras `releaseIn > 0`, el fantasma no se mueve ni decide dirección; cada frame de juego decrementa `releaseIn` en 1.
- La “agresividad” de `hunter` es la del comportamiento actual: siempre elige la opción válida que minimiza la distancia Manhattan a Pac-Man (sin aleatoriedad). No cambia su velocidad.
- `ambusher` calcula objetivo `target = round(pacman) + 4 * DIRS[pacman.dir]` (4 celdas por delante). Si la celda objetivo está fuera de la grilla o es muro para fantasma (`isWall(..., 'ghost')`), usa `round(pacman)` como objetivo. Elige la dirección válida que minimiza distancia Manhattan al objetivo.
- `patrol` usa un objetivo fijo de patrulla `{ x: 26, y: 29 }` (esquina inferior derecha, celda transitable). Elige la dirección válida que minimiza distancia Manhattan a ese objetivo.
- `random` mantiene el comportamiento actual (elección aleatoria entre opciones válidas).
- Todos los fantasmas siguen las reglas existentes: solo deciden al estar alineados al centro de celda, no retroceden salvo callejón, respetan `canMove` para `ghost` (pueden pasar por puerta `3`) y usan el túnel de la fila 14.

## Plan de implementación

1. **Actualizar datos de fantasmas en `src/js/maze.js`.** Reemplazar `GHOST_STARTS` por los 4 fantasmas (blinky/pinky/inky/clyde) con `x, y, kind, name, color` según el modelo. Verificación manual: recargar y confirmar que no hay errores de consola (el juego aún puede comportarse con 2 lógicas hasta completar los pasos siguientes).
2. **Extender creación/reset de fantasmas en `src/js/game.js`.** En `createGame()` y `resetPositions()` crear/copiar `name`, `color` y `releaseIn = index * 120`; mantener `dir: 'up'` y `speed: GHOST_SPEED`. Verificación manual: inspeccionar `game.ghosts` en consola y confirmar 4 entradas con timers 0/120/240/360.
3. **Implementar salida escalonada en `src/js/game.js`.** En `update()` (o en `moveGhost`), decrementar `releaseIn` cuando sea > 0 y saltar movimiento/decisión de ese fantasma mientras no esté liberado. Verificación manual: iniciar partida y observar que el primer fantasma sale de inmediato y los otros salen aproximadamente cada 2 segundos.
4. **Agregar comportamientos `ambusher` y `patrol` en `src/js/game.js`.** Extraer/organizar la selección de dirección en `decideGhost()` para soportar `hunter`, `ambusher`, `patrol`, `random` con las reglas del modelo de datos. Mantener la regla de no retroceder y el fallback de callejón. Verificación manual: jugar una partida y confirmar que los 4 se mueven con patrones distinguibles (uno persigue directo, otro apunta por delante, otro ronda hacia la esquina inferior derecha, otro aleatorio).
5. **Actualizar render en `src/js/render.js`.** Dibujar cada fantasma usando su `color` (`g.color`) en lugar de depender solo del índice fijo; mantener compatibilidad visual con los 4 fantasmas. Verificación manual: ver en pantalla 4 fantasmas con colores rojo, rosa, cian y naranja.
6. **Ajuste de sincronización de tamaño/constantes si aplica.** Confirmar que no se requieren cambios en `src/index.html` ni `src/css/style.css` (canvas 560x620, `TILE=20` se mantienen). Verificación manual: el tablero se ve igual, sin desplazamientos.

## Criterios de aceptación

- [ ] El juego carga sin errores en la consola al abrir `src/index.html`.
- [ ] Aparecen exactamente 4 fantasmas en el tablero al iniciar la partida.
- [ ] Los 4 fantasmas tienen colores distintos y visibles: rojo (blinky), rosa (pinky), cian (inky) y naranja (clyde).
- [ ] Blinky (`hunter`) sale del pen al iniciar y persigue agresivamente a Pac-Man (elige la dirección válida que más lo acerca).
- [ ] Pinky (`ambusher`) no usa la misma lógica que Blinky: apunta 4 celdas por delante de Pac-Man cuando es posible.
- [ ] Inky (`patrol`) muestra un patrón de ronda hacia la esquina inferior derecha en lugar de perseguir directamente a Pac-Man.
- [ ] Clyde (`random`) se mueve de forma aleatoria en intersecciones.
- [ ] La salida es escalonada: el segundo fantasma sale ~2 s después del primero, el tercero ~2 s después del segundo y el cuarto ~2 s después del tercero.
- [ ] Al perder una vida (colisión), Pac-Man y los 4 fantasmas vuelven a sus posiciones iniciales y la salida escalonada se reinicia.
- [ ] Al reiniciar partida (ganar/perder y pulsar “Reiniciar”), los 4 fantasmas reaparecen con sus timers de salida reiniciados.
- [ ] Pac-Man sigue moviéndose con flechas, comiendo dots (+10), usando el túnel y mostrando overlays de GANASTE/PERDISTE como antes.

## Decisiones

- **Sí:** 4 comportamientos `hunter`, `ambusher`, `patrol`, `random` (opción 1A). Cubre variedad clara con complejidad baja.
- **Sí:** `hunter` se considera agresivo sin cambiar velocidad ni usar BFS (opción 2A). Reutiliza la lógica existente y evita riesgo en el movimiento por celdas.
- **Sí:** mapeo 3A (blinky rojo hunter, pinky rosa ambusher, inky cian patrol, clyde naranja random) en fila 14 cols 11/12/15/16. Es concreto y compatible con el pen actual.
- **Sí:** salida escalonada por frames (`index * 120`) con primer fantasma inmediato (opción 4B). Es simple, determinista y no requiere reloj externo.
- **Sí:** guardar `name` y `color` en la definición del fantasma para evitar mapeos implícitos por índice en el render.
- **No:** velocidades distintas por fantasma. Se difiere para no introducir desalineación/bugs de movimiento.
- **No:** IA tipo arcade completa (scatter/chase waves, target tiles originales exactos por modo). Complejidad fuera de alcance.
- **No:** liberar fantasmas por conteo de dots comidos. Se eligió tiempo fijo por ser más fácil de verificar.

## Riesgos

| Riesgo                                                            | Mitigación                                                                                                                    |
| ----------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| La salida escalonada se siente inconsistente si el frame rate cae | Usar intervalo en frames (consistente con el motor actual) y documentar que equivale a ~2 s a 60fps.                          |
| `ambusher` calcula un objetivo fuera del mapa o en muro           | Fallback explícito a la celda actual de Pac-Man cuando el objetivo no es válido.                                              |
| `patrol` queda oscilando en intersecciones                        | Mantener la regla de no retroceder y elegir por distancia Manhattan al objetivo fijo; en callejón usar el fallback existente. |
| Aumentar a 4 fantasmas sube dificultad de forma notable           | Mantener velocidades y reglas de colisión/vidas actuales; ajustar dificultad queda para una spec futura.                      |

## Qué **no** entra en esta spec

- Power pellets ni modo frightened.
- Temporizadores scatter/chase del arcade original.
- Sonidos, animaciones extra o efectos visuales nuevos.
- Nuevos niveles, puntuaciones especiales o cambios de HUD.

Cada uno de esos puntos, si se hace, va en su propia spec.
