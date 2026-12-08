# Plan-002: Anfitriona IA para TikTok LIVE — Implementation Plan

**RFC:** RFC-002 (y RFC-001 para el motor)
**Status:** in progress
**Created:** 2026-12-01

## Overview

Construir la anfitriona en orden de riesgo: primero lo que se prueba solo con texto (cerebro, turnos, filtros) en el simulador; luego voz y avatar; después memoria y regalos; al final, un live real corto. Cada fase deja algo que se puede ver funcionando en `/simulador?silencio` (o con sonido cuando ya haya voz). Stack: Python 3 + aiohttp + TikTokLive 7 + SQLite; overlay HTML/JS sin framework, como la radio.

## Prerequisites

- Decisiones ya tomadas: ella sola, charla general, nube gratis y una cuenta de prueba nueva. Faltan el nombre y confirmar la herramienta del avatar.
- Cuenta de TikTok de prueba creada por el usuario, comprobando que puede transmitir.
- Cuenta gratis en Groq (y opcionalmente Google AI Studio) creada **por el usuario**; las claves van en `.env` (`GROQ_API_KEY`, `GEMINI_API_KEY`), nunca en el código.
- Python 3 con venv propio en `anfitriona/.venv`.

## Tasks

### Phase 0: Medir antes de construir

- [x] **Task 0.1** — Probar la latencia real de Groq y Gemini con un prompt de personaje de ~800 tokens (script de prueba en `herramientas/`, no en el proyecto).
- [x] **Task 0.2** — Probar edge-tts con `es-CO-SalomeNeural` (velocidad, tono) y Piper `es_MX` como respaldo; elegir con el usuario escuchando 3 frases.
- [ ] **Task 0.3** — Opcional: `ollama pull qwen2.5:3b` (~2 GB) y medir `ollama run --verbose` para saber si sirve de respaldo. Solo si hay RAM libre.

### Phase 1: Motor (RFC-001)

- [x] **Task 1.1** — Crear `anfitriona/motor/entrada.py`: conexión TikTokLive copiada de `live/bot.py` que emite el evento común `{tipo, usuario, texto, regalo, ts}`.
  - Notes: comentario, regalo (respetar rachas: contar solo al terminar la racha), like, seguir, compartir, entrar.
- [x] **Task 1.2** — `motor/servidor.py`: servidor aiohttp con overlay, `/admin`, `/simulador`, WebSocket y modo `--red` (403 a `/admin` y `/simulador` fuera de localhost), copiado de la radio.
- [x] **Task 1.3** — Simulador con botones para comentario, regalo (del catálogo), like, seguir y una ráfaga de N mensajes/s.
- [x] **Task 1.4** — Copiar `regalos.json` e imágenes del catálogo (o leerlos desde `live/`).

### Phase 2: Cerebro y turnos (solo texto)

- [x] **Task 2.1** — `personaje.md`: ficha editable (nombre, personalidad, forma de hablar, límites, muletillas, «soy un personaje IA»).
- [x] **Task 2.2** — `cerebro.py`: `responder(contexto) -> texto` con proveedores en cadena (Groq → Gemini → Ollama), timeout por proveedor (~4 s) y respuestas cortas (máx. ~2 frases).
  - Notes: API compatible con OpenAI para Groq y Ollama; detectar 429 y pasar al siguiente proveedor.
- [x] **Task 2.3** — `filtros.py`: lista de bloqueo (sexual, odio, menores, autolesión), enlaces, teléfonos; filtro de entrada y de salida.
- [x] **Task 2.4** — `turnos.py`: cola con prioridad (regalo > mención/pregunta > primera visita/regreso > resto), caducidad de 45 s, agrupación de mensajes repetidos, una sola respuesta a la vez.
- [x] **Task 2.5** — Iniciativa propia: tras N s sin chat, dato curioso (banco de datos de Project Almanach en `iniciativas.json`) o pregunta al público.
- [x] **Task 2.6** — Overlay provisional: muestra el mensaje que responde y el texto de la respuesta.

### Phase 3: Voz

- [x] **Task 3.1** — `voz.py`: texto → mp3 con edge-tts; respaldo local Piper/Kokoro; caché por texto para frases repetidas (saludos, gracias).
- [x] **Task 3.2** — El overlay reproduce el audio que le indica el bot, avisa al terminar (`fin_habla`) y el bot no empieza otro turno hasta ese aviso.
- [x] **Task 3.3** — Subtítulos palabra a palabra sincronizados por duración (edge-tts da marcas de palabra).

### Phase 4: Avatar

- [x] **Task 4.1** — Avatar SVG en capas, con expresiones, accesorios, bocas, parpadeo y respiración. Hecho en `anfitriona/avatar/alma.html` (prototipo con simulador).
- [x] **Task 4.1b** — El usuario rechazó el SVG y pidió un look holográfico futurista. Generar los clips con Veo usando `anfitriona/avatar/prompts-veo.md`: reposo, hablando ×2–3, feliz, pensando, agradecida, sorprendida, triste, aparición, despedida y glitch. Si se aprueban, el overlay alterna clips `<video>` por estado (con fusión «Pantalla» sobre negro) en lugar del SVG.
- [x] **Task 4.2** — Pasar el avatar del prototipo al overlay real: el bot manda `{accion: "decir", texto, emocion, audio}` y `{accion: "accesorio", id, on}`, y el overlay reproduce el audio y mueve la boca con su `AnalyserNode`.
- [ ] **Task 4.2b** — Medir los FPS del overlay en el celular (que es quien lo muestra) con el avatar animado.
- [x] **Task 4.3** — El cerebro devuelve una etiqueta de emoción (`[feliz]`, `[sorpresa]`…) que el overlay usa para cambiar la expresión; se quita del texto antes de la voz.
- [x] **Task 4.4** — Etiqueta fija «Personaje IA» en pantalla.

### Phase 5: Memoria

- [x] **Task 5.1** — `memoria.py`: SQLite con tablas `personas`, `mensajes`, `lives`; registrar todo evento con usuario.
- [x] **Task 5.2** — Incluir en el prompt la ficha de quien habla, los últimos ~10 intercambios y el resumen del live.
- [x] **Task 5.3** — Tarea en segundo plano que, cada N mensajes de una persona, extrae hasta 5 datos nuevos (LLM con salida JSON) y los fusiona en su ficha.
- [ ] **Task 5.4** — Resumen del live al cerrar (y cada 15 min) guardado en `lives`.
- [x] **Task 5.5** — `!olvidame`: borra ficha y mensajes de esa persona y lo confirma en voz.

### Phase 6: Regalos

- [ ] **Task 6.1** — Reglas `{id_regalo: {accion, animacion}}` en `config.json`: gracias, pregunta VIP, dato exclusivo, cambio de look.
- [x] **Task 6.2** — Muro de la fama (top 3 del live por monedas) en el overlay y mención al cerrar.
- [x] **Task 6.3** — Animaciones de regalo en el overlay (reutilizar las de la radio).

### Phase 7: Control y prueba real

- [x] **Task 7.1** — `/admin`: pausar anfitriona, saltar respuesta, silenciar persona, «tomo yo el micrófono», modo co-presentadora/sola, editar `personaje.md`, ver la cola y el proveedor activo con su cuota.
- [x] **Task 7.2** — `README.md` con arranque (`python anfitriona.py @usuario --red`) y pasos para el celular.
- [ ] **Task 7.3** — Live real de 30 min con ella sola, en una cuenta de prueba. Registrar latencias, errores, cuota usada, segundos de silencio y cualquier aviso de TikTok (no recomendable, limitado).
- [x] **Task 7.4** — Guardián del silencio: si pasan 20 s sin hablar, la anfitriona toma la iniciativa. Además, registro de frases dichas en el live para que no se repitan.

## Estado (1 dic 2026)

Hecho en `anfitriona/` (ver su README). Diferencias con lo planeado:
- El motor quedó en un solo archivo, `anfitriona.py`, copiado de la radio. Todavía no está separado en `motor/` como pide RFC-001.
- Cerebro: Groq `gpt-oss-120b` → `gpt-oss-20b` → Gemini (si hay clave). Ollama no está.
- Avatar: clips de Veo en lugar del SVG. Accesorios por regalo no hay.
- Iniciativas: datos de `iniciativas.json` (verificados) alternados con preguntas, porque el modelo inventaba datos.
- Voz: Camila (es-PE-CamilaNeural), elegida por el usuario en /voces; la puede cambiar cuando quiera.

Pendiente:
- 0.3 Ollama;
- 5.4 resumen del live;
- 6.1 reglas por regalo;
- 7.3 prueba real de 30 min;
- caché de frases repetidas;
- bajar la demora de la voz (2–3,5 s), por ejemplo diciendo la primera frase mientras se genera el resto.

## Verification

- `python anfitriona.py --simular` y abrir `http://localhost:8765/simulador?silencio`: un comentario produce texto en ≤ 2 s (fase 2) y voz en ≤ 4 s (fase 3).
- Ráfaga de 5 mensajes/s durante 60 s en el simulador: la cola nunca supera ~10 elementos y ningún regalo se pierde.
- Bloquear la clave de Groq (valor inválido en `.env`): responde Gemini u Ollama y el overlay no se cae.
- Simular a la misma persona en dos sesiones distintas: en la segunda la saluda por su nombre con un dato de la primera.
- Mensaje con palabra bloqueada: no aparece en pantalla ni se dice.
- `!olvidame` y luego consultar `estado.db`: no queda rastro de esa persona.
- Live real (Task 7.3) sin caídas en 30 min.
