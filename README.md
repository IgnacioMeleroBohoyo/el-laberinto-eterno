# El Laberinto Eterno

Juego de progresión en el navegador: escapa de un laberinto gigante de cinco
sectores. Cada sector exige algo distinto — una llave, placas de presión, una
palanca tras una zona de parkour sobre lava, cristales de luz — mientras los
que patrullan entre los muros te buscan por la vista y el oído.

Gratis, sin registro y sin descargar nada. El progreso se guarda en el
navegador (localStorage).

## Cómo jugar

Abre `docs/index.html` (o la versión publicada en GitHub Pages) y pulsa
**Nueva partida**. Se juega con teclado y ratón:

| Tecla | Acción |
|---|---|
| W A S D + ratón | Moverse y mirar |
| Shift | Correr (gasta resistencia y hace ruido) |
| Espacio | Saltar |
| C | Agacharse (te ven y oyen menos) |
| E | Interactuar |
| Clic | Destello de luz (aturde monstruos) |
| F | Encender/apagar la antorcha |
| Q | Dejar una marca de tiza |
| M | Mapa del sector (solo lo explorado) |
| Esc | Pausa |
| N | Silencio |

## Los cinco sectores

1. **La Piedra Dormida** — encuentra la llave de bronce.
2. **El Jardín Hundido** — pisa las 3 placas de presión.
3. **La Galería de Fuego** — parkour sobre el foso de lava, palanca y llave.
4. **La Cripta Azul** — enciende los 4 cristales de luz.
5. **El Corazón del Laberinto** — 2 llaves, palanca y la puerta final.

Hay santuarios que curan y guardan, pinchos, pociones, runas doradas
opcionales, marcas de tiza y minimapa con niebla de guerra.

## Tecnología

- Three.js (CDN) en un único `index.html`: muros instanciados, niebla,
  sombras de luna, antorchas con luz solo en las más cercanas.
- Laberinto generado por semilla fija (mismo mundo en cada partida,
  preparado para un futuro cooperativo con código).
- Texturas y sonido 100 % procedurales en código: no se descarga ningún
  asset, así que no hay licencias de terceros que cumplir.
- Colisiones por rejilla con subpasos: no se atraviesan muros ni corriendo.
