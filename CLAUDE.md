# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Proyecto

Tetris clásico en JavaScript vanilla con HTML5 Canvas. Sin dependencias, sin build, sin framework.

## Ejecutar

Abrir `index.html` directamente en el navegador, o con servidor local:

```bash
python3 -m http.server 8000
# o
npx serve .
```

## Arquitectura

Tres archivos, todo en la raíz:

- **`index.html`** — Estructura DOM: canvas principal (300×600px, 10×20 celdas de 30px), canvas de preview (120×120px), panel lateral (score/lines/level), overlay de pausa/game over.
- **`style.css`** — Tema dark arcade. Flexbox para layout. Overlay con backdrop-filter.
- **`game.js`** — Toda la lógica (~300 líneas). Estado global mutable (board, current, next, score, lines, level, etc.).

### Modelo de datos en game.js

- **Tablero**: matriz `ROWS×COLS` de enteros (0=vacío, 1-7=tipo de pieza/color).
- **Piezas**: matrices cuadradas en `PIECES[]`, indexadas 1-7 (I,O,T,S,Z,J,L). Los valores de las celdas son el índice de color en `COLORS[]`.
- **Pieza activa** (`current`): `{ type, shape, x, y }` donde shape es la matriz mutable (se rota in-place).

### Flujo principal

`init()` → `spawn()` → `requestAnimationFrame(loop)`. El loop acumula delta time y baja la pieza cada `dropInterval` ms. Al colisionar abajo: `lockPiece()` → `merge()` + `clearLines()` + `spawn()`. Si la pieza nueva colisiona al aparecer → `endGame()`.

### Parámetros clave

Si se modifican `COLS`, `ROWS` o `BLOCK` en game.js, hay que actualizar `width`/`height` del canvas en index.html para que coincida (`COLS×BLOCK` y `ROWS×BLOCK`).

Velocidad de caída: `max(100, 1000 - (level-1) * 90)` ms. Nivel sube cada 10 líneas.

### Rotación

`rotateCW()` hace transposición + reverso. `tryRotate()` aplica wall kicks simples (offsets 0, ±1, ±2).
