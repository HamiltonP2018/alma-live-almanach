# RFC-001: Motor común de lives interactivos

**Type:** arch
**Status:** draft
**Created:** 2026-12-01
**Slug:** motor-lives-interactivos

## Problem

La Radio Almanach (`live/bot.py`, 1 214 líneas) ya resolvió lo difícil de un live automático: leer el chat, los regalos y los likes de TikTok con TikTokLive 7, el catálogo oficial de regalos (`regalos.json`), un overlay de 1080×1920 por WebSocket, el panel `/admin`, el simulador y la transmisión desde el celular (`--red` + «Juegos móviles»). Pero todo vive en un solo archivo pensado para música.

Vienen al menos dos formatos más: la anfitriona IA (RFC-002) y, más adelante, un bot de juegos. Si cada uno copia y adapta `bot.py`, los arreglos de conexión, regalos o red se repiten tres veces y se desincronizan.

## Proposed Solution

Un motor pequeño, compartido, con tres capas y un bus de eventos en medio. Cada formato de live es un «módulo» que se enchufa al bus.

```
TikTokLive / simulador ──► Entrada ──► Bus de eventos ──► Módulo (radio | anfitriona | juegos)
                                                              │
                              Overlay (navegador) ◄── WebSocket ◄┘   Panel /admin
```

- **Entrada**: normaliza cada evento de TikTok (comentario, regalo, like, seguir, compartir, entrar) a un dict común: `{tipo, usuario: {id, nick, nombre}, texto, regalo: {id, nombre, monedas, racha}, ts}`. El mismo formato lo produce el simulador, para probar sin estar en vivo.
- **Bus**: una `asyncio.Queue` por suscriptor. Nada de dependencias externas.
- **Módulo**: decide qué hacer con cada evento y manda mensajes al overlay (`{"accion": ..., ...}`). Un módulo no habla con TikTok directamente.
- **Salida**: el servidor aiohttp actual (overlay, `/admin`, `/simulador`, modo `--red` con 403 fuera de localhost) se reutiliza tal cual.
- **Estado persistente**: SQLite en el directorio del módulo (`estado.db`), sin servidor.

Reglas de diseño:

1. Mismo stack que la radio: Python 3 + aiohttp + TikTokLive; overlay en HTML/JS sin framework.
2. El motor no sabe nada de música, IA o juegos.
3. Todo módulo funciona con `--simular` antes de tocar un live real.
4. La radio no se reescribe ahora: el motor se extrae copiando sus piezas probadas, y la radio migra solo cuando se retome.

## Implementation Plan

1. Extraer de `live/bot.py` la conexión TikTokLive, el catálogo de regalos y el servidor aiohttp a un paquete `motor/` (dentro del nuevo proyecto de la anfitriona, que es el primer usuario).
2. Definir el formato común de evento y adaptar el simulador para emitirlo.
3. Implementar la anfitriona IA como primer módulo (RFC-002).
4. Cuando se retome la radio o se empiece el bot de juegos, moverlos al motor.

## Acceptance Criteria

- [ ] Un módulo de prueba recibe comentarios, regalos y likes del simulador con el formato común.
- [ ] El mismo módulo recibe eventos de un live real sin cambiar su código.
- [ ] El overlay y `/admin` siguen funcionando en `--red` desde el celular.

## Open Questions

- ¿El motor vive en un repositorio propio o dentro del de la anfitriona hasta que haya un segundo módulo? (Propuesta: dentro, hasta que exista el bot de juegos.)
