# AGENTS.md (Asteroids)

## Resumen del proyecto
- Juego Asteroids en **HTML5 Canvas + JS puro** (sin bundler, dependencias, ni backend).
- Archivos reales: `index.html` (shell + canvas 800x600 + carga `game.js`), `game.js` (toda la lógica), `favicon.svg`, `README.md`.
- No hay `package.json`, scripts, CI, linter, formatter, tests ni configuración de build.

## Comandos / ejecución
- Ejecutar localmente: abrir `index.html` directamente en el navegador, **o** servir la carpeta estática (ej. `npx serve .` y abrir `http://localhost:3000`, como indica `README.md`).
- Verificación: manual en navegador (mover/rotar con flechas, disparar con `Espacio`, colisiones, pérdida de vida, game over/reinicio, paso de nivel). No existe comando automatizado de test/lint/build.

## Arquitectura (dónde tocar)
- `index.html`: solo estructura mínima; el tamaño del canvas (`800x600`) y el estilo base están aquí. El juego asume esas dimensiones.
- `game.js`: punto único de lógica.
  - Entrada: `keys`/`justPressed` + listeners de teclado (`Space`/flechas).
  - Utilidades: `wrap/dist/rand`; el mundo es toroidal (envolvimiento con `wrap`).
  - Entidades: `Bullet`, `Asteroid` (tamaños 1-3, `split()`, puntos en `POINTS`), `Ship`, `Particle`.
  - Estado global/juego: `initGame()`, `spawnAsteroids()`, `nextLevel()`, `killShip()`, `update(dt)`, `draw()/drawHUD()`, loop con `requestAnimationFrame`.
  - Estados: `playing` | `dead` | `gameover`; reinicio con `Space` en game over.
- Al agregar mecánicas, intégralas en este flujo (estado/clase + `update` + `draw` + colisiones/spawn) en `game.js`; no hay módulos separados.

## Convenciones y gotchas
- Mantén el código simple/vanilla y consistente con el estilo actual (clases + funciones globales, ES6 sin imports).
- La UI/texto visible del juego está en español (`SCORE`, `NIVEL`, `GAME OVER`, `PUNTAJE...`); conserva coherencia.
- `README.md` menciona "power-ups" y "estrella fugaz", pero **no están implementados en `game.js`** (verificado por búsqueda en código). No asumas esas features; confía en el código como fuente de verdad.
- No hay pasos de generación/migración/assets pipeline; cambios son estáticos y se prueban recargando el navegador.
