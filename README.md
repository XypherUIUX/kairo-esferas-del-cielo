# KAIRO: Esferas del Cielo

Plataformero 2D pixel art de estética anime shonen, con personajes, historia y
arte 100 % originales dibujados por código. MVP jugable en un solo
`index.html`, listo para GitHub Pages e instalable en Android como PWA.

## Historia

El tirano **Vexar** robó las **7 Esferas del Cielo** para pedir un deseo
prohibido. Tú eres **Kairo**, un joven guerrero de pelo negro puntiagudo y
traje naranja/azul. En este primer nivel —la **Montaña del Amanecer**— debes
cruzar plataformas, derrotar robots patrulla y murciélagos de energía,
recuperar la primera Esfera del Cielo y llegar al Portal del Cielo.

## Cómo jugar

| Acción | Teclado | Celular |
| --- | --- | --- |
| Correr | `←` `→` o `A` / `D` | Botones `◀` `▶` |
| Saltar (×2 doble salto) | `Espacio`, `↑` o `W` | Botón `▲` |
| Golpe cuerpo a cuerpo | `J` | Botón `PUÑO` |
| Disparo de Ki | `K` (cuesta 12 de Ki) | Botón `KI` |
| Cargar Ki / transformarse | Mantén `L` | Botón `AURA` |
| Pausa | `P` | — |
| Silencio | Botón 🔊 | Botón 🔊 |

- Salta encima de los enemigos o golpéalos para derrotarlos.
- Los bloques con estrella se rompen de un golpe, con Ki o saltando contra
  ellos desde abajo; a veces sueltan energía.
- Mantén `L` para cargar Ki; si sigues manteniendo con 50+ de Ki, Kairo se
  transforma con **aura dorada**: más velocidad y daño durante 12 segundos.
- Recoge orbes de energía, encuentra la **Esfera del Cielo** y llega a la
  meta antes de que se acabe el tiempo.

## Probarlo en el navegador

- **Enlace publicado (GitHub Pages):** abre la URL del juego en cualquier
  navegador moderno. Funciona en PC y celular.
- **En local:** abre `index.html` directamente, o sirve la carpeta con
  cualquier servidor estático, por ejemplo:

  ```bash
  python3 -m http.server 8000
  # luego abre http://localhost:8000
  ```

  Nota: la instalación como app y el modo offline requieren HTTPS
  (GitHub Pages ya lo cumple) o `localhost`.

## Instalar en Android

1. Abre el enlace del juego en **Chrome** en tu Android.
2. Si aparece el botón **⬇ Instalar** en el menú del juego, tócalo y acepta.
3. Si no aparece, toca el menú **⋮** de Chrome → **Instalar app** (o
   **Añadir a pantalla de inicio**).
4. KAIRO quedará como una app más, a pantalla completa, en horizontal y
   jugable sin conexión después de la primera carga.

## Descargar

Desde GitHub puedes descargar el proyecto con **Code → Download ZIP**, o
clonarlo:

```bash
git clone <url-del-repositorio>
```

## Archivos

- `index.html` — el juego completo (HTML/CSS/JS autocontenido, sin
  dependencias ni archivos externos).
- `manifest.webmanifest` — datos de la PWA instalable.
- `sw.js` — service worker con caché offline.
- `icon.svg` — icono pixel art original.
- `README.md` — este archivo.

## Estado

MVP: menú, 1 nivel completo, enemigos patrulla y voladores, Ki,
transformación, HUD, sonidos generados con WebAudio y pantallas de victoria
y derrota. Siguientes pasos sugeridos: más mundos y jefes, guardado de
progreso y música.
