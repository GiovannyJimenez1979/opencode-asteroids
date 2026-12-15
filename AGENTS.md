# AGENTS.md

## Ejecutar / verificar
- No hay gestor de paquetes, compilación, lint ni pruebas automáticas. Ejecutar abriendo `index.html` directamente, o con servidor local: `npx serve .` y luego abrir `http://localhost:3000` (según `README.md`).
- Prueba manual rápida tras cambios: cargar el juego, rotar/propulsar (`←/→/↑`), disparar (`Space`), confirmar división de asteroides/puntaje/pérdida de vida, avance de nivel y `Game Over` -> reinicio con `Space`.

## Arquitectura (juego en un solo archivo)
- App estática con HTML5 Canvas (sin empaquetador ni dependencias). `index.html` define el `<canvas id="canvas">` de 800x600 y carga `game.js`; `game.js` contiene toda la lógica.
- Estructura de `game.js`: entrada (`keys`/`justPressed`/`pressed`), utilidades (`wrap`/`dist`/`rand`), clases `Bullet`/`Asteroid`/`Ship`/`Particle`, estado global (`ship, bullets, asteroids, particles, score, lives, level, state, deadTimer`), luego `initGame`/`spawnAsteroids`/`nextLevel`/`explode`/`killShip`/`update`/`draw`/bucle.

## Convenciones / detalles no obvios
- Bucle principal: `requestAnimationFrame` con `dt` limitado a `0.05s`; cada frame ejecuta `update(dt)` y luego `draw()`. El estado es global con strings: `'playing' | 'dead' | 'gameover'`.
- La semántica de entrada es distinta: `keys[code]` = tecla mantenida (movimiento); `pressed(code)` detecta el flanco y consume la pulsación (disparo/reinicio). Mantener esta distinción.
- El mundo es toroidal vía `wrap(v, max)`. Las constantes de canvas `W`/`H` en `game.js` deben mantenerse sincronizadas con `<canvas width="800" height="600">` en `index.html`.
- Las tablas indexadas por tamaño `RADII/SPEEDS/POINTS` usan índices `1..3` (pequeño/mediano/grande); el índice `0` no se usa. `Asteroid.split()` devuelve dos asteroides de `size-1`; el de tamaño 1 desaparece.
- La colisión de la nave se omite mientras es invencible (`invincible` / parpadeo al reaparecer). El disparo está limitado por `shootCooldown`.
- UI/texto en español. `README.md` menciona potenciadores (power-ups) y un asteroide "estrella fugaz", pero el `game.js` actual solo implementa nave, balas, asteroides y partículas: no asumir que esas funciones existan salvo que se agreguen.
- 
