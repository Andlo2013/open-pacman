# SPEC 02 — Salida correcta de fantasmas del pen

> **Status:** Implemented
> **Depends on:** SPEC 01
> **Date:** 2026-12-15
> **Objective:** Hacer que los fantasmas salgan del pen por la puerta al ser liberados, en lugar de quedar atrapados dentro.

## Alcance

**Entra:**

- Agregar estado de runtime `inPen` y `spawnX` a cada fantasma en `src/js/game.js`.
- Definir un punto de salida sobre la puerta (`y: 11`, `x: 13` para fantasmas del lado izquierdo, `x: 14` para los del lado derecho) y usarlo como objetivo mientras el fantasma esté saliendo.
- Marcar al fantasma como fuera del pen (`inPen: false`) cuando alcance `y <= 11`.
- Aplicar la misma lógica a Blinky (`releaseIn: 0`) al iniciar la partida y al reiniciar posiciones.
- Reiniciar `inPen`/`spawnX` junto con el resto de estado en `createGame()` y `resetPositions()`.

**Fuera de alcance (para specs futuras):**

- Cambiar tiempos, orden o posiciones de liberación definidos en SPEC 01.
- Cambiar comportamientos `hunter`, `ambusher`, `patrol`, `random` fuera de la salida del pen.
- Power pellets, modo frightened, scatter/chase o animaciones.
- Cambios de puntuación, vidas, HUD, velocidad o condiciones de victoria/derrota.
- Cambios en `src/js/maze.js`, `src/js/render.js`, `src/js/main.js`, `src/index.html` o `src/css/style.css`.

## Modelo de datos

Se reutiliza el modelo existente de SPEC 01 y se extiende el fantasma en runtime (`src/js/game.js`).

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
  spawnX: number,       // x inicial (de GHOST_STARTS) para calcular salida
  inPen: true,          // true mientras no haya salido del pen
}
```

Convenciones:

- `inPen` se inicializa en `true` en `createGame()` y se reinicia en `true` en `resetPositions()`.
- `spawnX` se inicializa con `GHOST_STARTS[i].x` en `createGame()` y `resetPositions()`.
- Mientras `releaseIn > 0`, el fantasma no se mueve (comportamiento actual).
- Cuando `releaseIn === 0` y `inPen === true`, el fantasma usa como objetivo de salida `{ x: exitX, y: 11 }`, donde `exitX` es `13` si `spawnX <= 13` y `14` si `spawnX >= 14`.
- Mapeo con datos actuales: blinky/pinky (`spawnX` 11/12) -> `{x:13, y:11}`; inky/clyde (`spawnX` 15/16) -> `{x:14, y:11}`.
- Cuando un fantasma está alineado a celda y su `y <= 11`, se marca `inPen = false` y a partir de ahí usa su `kind` normal (`hunter`/`ambusher`/`patrol`/`random`).
- Durante la salida se mantienen las reglas existentes: movimiento por celdas alineadas, no retroceder salvo callejón, `canMove` para `ghost` (puede pasar por la puerta `3`), túnel en fila 14 y colisión con Pac-Man activa.

## Plan de implementación

1. **Extender estado inicial de fantasmas en `src/js/game.js`.** En `createGame()` agregar `spawnX: ghost.x` e `inPen: true` a cada fantasma. Verificación manual: inspeccionar `game.ghosts` en consola y confirmar que los 4 tienen `inPen: true` y `spawnX` 11/12/15/16.
2. **Reiniciar estado de salida en `resetPositions()` (`src/js/game.js`).** Al resetear por colisión/reinicio de vida, asignar `g.spawnX = GHOST_STARTS[i].x` y `g.inPen = true` junto con los campos existentes. Verificación manual: perder una vida y confirmar en consola que los fantasmas vuelven a `inPen: true` con sus timers reiniciados.
3. **Agregar objetivo de salida en la decisión (`src/js/game.js`).** En `decideGhost()` (o helper equivalente), si `g.inPen` es `true`, usar el objetivo de salida `{x: exitX, y: 11}` en lugar del objetivo normal del `kind`; mantener la selección por distancia Manhattan y la regla de no retroceder. Verificación manual: iniciar partida y observar que Blinky se dirige al centro/puerta y sale del pen.
4. **Marcar fin de salida en `moveGhost()` (`src/js/game.js`).** Cuando el fantasma esté alineado y `inPen` sea `true`, si `g.y <= 11` poner `g.inPen = false`; mantener el decremento de `releaseIn` y el movimiento existente. Verificación manual: confirmar que tras salir, Blinky/Pinky/Inky/Clyde retoman su comportamiento normal y no vuelven a entrar al pen.
5. **Verificación manual completa.** Abrir `src/index.html`, jugar y validar los criterios de aceptación (salida escalonada, sin atrapados, colisiones, túnel, overlays y reinicio).

## Criterios de aceptación

- [ ] El juego carga sin errores en la consola al abrir `src/index.html`.
- [ ] Al iniciar la partida, Blinky (`releaseIn: 0`) sale del pen por la puerta y no queda atrapado dentro.
- [ ] Pinky, Inky y Clyde salen del pen uno por uno cuando su `releaseIn` llega a 0 (salida escalonada de ~2 s entre ellos, como en SPEC 01).
- [ ] Los fantasmas del lado izquierdo (blinky/pinky) salen apuntando a `x:13, y:11`; los del lado derecho (inky/clyde) salen apuntando a `x:14, y:11`.
- [ ] Una vez fuera (`y <= 11`), cada fantasma retoma su comportamiento normal (`hunter`, `ambusher`, `patrol`, `random`).
- [ ] Ningún fantasma se queda circulando indefinidamente dentro del pen después de ser liberado.
- [ ] Al perder una vida, los 4 fantasmas vuelven al pen con `inPen: true` y timers de salida reiniciados; luego vuelven a salir correctamente.
- [ ] Al reiniciar la partida, los 4 fantasmas vuelven a salir del pen correctamente.
- [ ] La colisión Pac-Man/fantasma sigue funcionando (incluye el momento de salida del pen).
- [ ] No hay regresiones visibles: Pac-Man se mueve con flechas, come dots (+10), usa el túnel y se muestran overlays de GANASTE/PERDISTE.

## Decisiones

- **Sí:** corregir solo la salida del pen y mantener tiempos/orden/posiciones de SPEC 01. El bug reportado es el encierro, no la cadencia de liberación.
- **Sí:** usar un objetivo fijo sobre la puerta mientras `inPen` sea `true` (opción target). Reutiliza `decideGhost`/movimiento existente y evita rutas hardcodeadas frágiles.
- **Sí:** condición de salida `y <= 11`. Es simple, verificable y corresponde a la zona jugable sobre la puerta.
- **Sí:** punto de salida por lado (`x:13` para spawn izquierdo, `x:14` para spawn derecho). Respeta la geometría del pen y evita cruces innecesarios.
- **Sí:** Blinky también sale por la puerta al inicio/reinicio aunque `releaseIn` sea 0. Comportamiento consistente para los 4.
- **Sí:** modelar el estado con `inPen: boolean` y `spawnX` en runtime. Hace explícita la transición esperando -> saliendo -> en juego.
- **Sí:** mantener colisión activa durante la salida. No agrega casos especiales y conserva el riesgo actual.
- **No:** teletransportar fantasmas fuera del pen. Oculta el problema y se ve brusco.
- **No:** cambiar IA normal, velocidades o mapa. Fuera del defecto reportado.

## Riesgos

| Riesgo                                                                                | Mitigación                                                                                                                                              |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| El target de salida deja un empate de direcciones y el fantasma oscila dentro del pen | Usar la misma regla existente (no retroceder + Manhattan al objetivo de salida) y verificar manualmente los 4 fantasmas desde sus posiciones iniciales. |
| La condición `y <= 11` se evalúa en mal momento y corta la salida antes de tiempo     | Evaluarla solo cuando el fantasma está alineado a celda (después del snap), igual que el resto de decisiones.                                           |
| Blinky vuelve a quedar atrapado por tener `releaseIn: 0`                              | Tratar `releaseIn === 0 && inPen === true` como estado de salida activo en el primer frame.                                                             |

## Qué **no** entra en esta spec

- Cambios de tiempos, orden o posiciones de liberación de SPEC 01.
- Cambios de comportamiento de los fantasmas fuera de la salida del pen.
- Power pellets, frightened, scatter/chase o nuevas animaciones.
- Ajustes de dificultad, velocidad, puntuación, HUD o mapa.

Cada uno de esos puntos, si se hace, va en su propia spec.
