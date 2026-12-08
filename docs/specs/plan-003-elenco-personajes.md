# Plan-003: Elenco de personajes — Implementation Plan

**RFC:** [RFC-003](feat-003-elenco-personajes.md)
**Status:** implemented (6 dic 2026, falta la prueba en vivo)
**Created:** 2026-12-03

## Estado (6 dic 2026)

Hecho y probado en el simulador. Lo que cambió respecto al plan:

- **Clips:** los 9 de cada uno (8 básicos + `hablando-3`) están en `elenco/<id>/clips/`, sin audio. Los .zip, la
  imagen repetida y la referencia de Celeste con escote se mandaron a la Papelera.
- **Celeste** usa `coqueta` en vez de Chispa: ácida, sarcástica y muy coqueta, con normas de TikTok (nada sexual).
- **Cascarrabias** quedó escrita desde cero (no copiando Parche): 8 KB, unos 2.500 tokens.
- **El público también cambia de personaje** con `!alma`, `!celeste` o `!aurelio` (uno cada `cambio_chat_cada` s,
  60). `!aurelio ¿pregunta?` lo pone al aire y contesta eso al presentarse. Se apaga con «🗳 El chat elige».
- **Barra del elenco** abajo en el overlay: `mini.jpg`, nombre y comando de cada uno; el que está al aire en dorado.
- **Task 3.1** no se hizo: las personalidades viejas no se reescribieron. El bot cambia «Alma» por el nombre del
  personaje y la regla «si la personalidad dice otro nombre u otro aspecto, manda la ficha» va en las dos `REGLAS`.
- Si el modelo repite casi igual una de sus últimas 3 respuestas, se le pide otra una vez.
- Pendiente: Task 0.4 (la voz de Aurelio sigue en Gonzalo −12 %, −15 Hz), Task 6.2 (live de prueba) y la etiqueta
  AIGC de TikTok.

## Overview

Separar **personaje** (cara, clips, voz) de **personalidad** (forma de hablar), sin romper lo que ya funciona. Las dos cosas se pueden cambiar en pleno live. Primero se mueven los archivos y se comprueba que Alma sigue igual. Después el bot aprende a cargar personajes, el overlay a mostrarlos y el panel a elegirlos. Al final llegan las personalidades nuevas. Todo se prueba en `/simulador` antes de un live.

## Prerequisites

- Imágenes de referencia guardadas como `anfitriona/elenco/celeste/ref.jpg` y `anfitriona/elenco/don-aurelio/ref.jpg`.
- Los 8 clips básicos de cada personaje generados con su `prompts-veo.md` y guardados en `elenco/<id>/clips/`: reposo, hablando-1, hablando-2, feliz, pensando, agradecida, aparicion y despedida. **Lo hace el usuario.** El código no los necesita para avanzar: sin clips se muestra `ref.jpg`.
- Voz de Don Aurelio elegida de `anfitriona/muestras-voz/aurelio/`. Si no está elegida, se usa `es-CO-GonzaloNeural` con -12 % de velocidad y -15 Hz de tono, y se cambia después desde el panel.

## Tasks

### Phase 0: Clips y voz (usuario)

- [x] **Task 0.1** — Generar los 8 clips básicos de Celeste con `elenco/celeste/prompts-veo.md`.
- [x] **Task 0.2** — Generar los 8 clips básicos de Don Aurelio con `elenco/don-aurelio/prompts-veo.md`.
- [x] **Task 0.3** — Muestras de voces masculinas en `muestras-voz/aurelio/`:
  - `todos/`: las 22 voces masculinas en español de edge-tts, sin ajustes;
  - `viejito/`: 6 candidatas con -12 % de velocidad y -8 o -15 Hz de tono;
  - `multilingue/`: 3 voces multilingües con timbre más maduro, que hablan español con algo de acento.
- [ ] **Task 0.4** — El usuario escucha y elige la voz de Don Aurelio.

### Phase 1: Mover sin cambiar nada (refactor)

- [x] **Task 1.1** — Mover `avatar/clips/*` a `elenco/alma/clips/`, `alma-ref.jpg` a `elenco/alma/ref.jpg` y `avatar/prompts-veo.md` a `elenco/alma/`. `avatar/alma.html` (el SVG viejo) queda en `avatar/` como archivo.
- [x] **Task 1.2** — Renombrar `personajes/` a `personalidades/` y `personajes-respaldo/` a `personalidades-respaldo/`. En `anfitriona.py`: `PERSONAJES` → `PERSONALIDADES`, y las rutas de `ruta_personaje`, `lista_personajes` y `nuevo_personaje`.
- [x] **Task 1.3** — En `config.json`: `personaje` → `personalidad`, `personaje_parche` → `personalidades_sin_filtro: ["parche"]`, y un `personaje` nuevo con valor `"alma"`. Al cargar, aceptar las claves viejas para que no se rompa una configuración guardada.
- [x] **Task 1.4** — `parche()` pasa a ser «¿la personalidad activa está en `personalidades_sin_filtro`?».
- [x] **Task 1.5** — Actualizar las rutas en `README.md`, `COMANDOS.txt` e `iniciar.sh`.
  - Verificación: `python anfitriona.py --simular`. Alma se ve, habla y cambia de personalidad exactamente igual que antes, y Parche sigue sin filtro.

### Phase 2: El bot carga personajes

- [x] **Task 2.1** — Crear `elenco/<id>/personaje.json` para alma, celeste y don-aurelio, con el esquema del RFC. Alma: `estilo: holograma`, voz Camila, personalidad `alma`. Celeste: `estilo: real`, voz Camila, personalidad `chispa`. Don Aurelio: `estilo: real`, la voz elegida, personalidad `cascarrabias`.
- [x] **Task 2.2** — `leer_elenco()` en `anfitriona.py`: lista los personajes. Si falta un `personaje.json` o el personaje activo, se usa Alma.
- [x] **Task 2.3** — Prompt de sistema = `Te llamas {nombre}. {ficha}` + personalidad, con `{nombre}` reemplazado, + `REGLAS` o `REGLAS_PARCHE`. La regla «nunca digas que eres una persona» va en las dos.
- [x] **Task 2.4** — Cambiar los «Alma» fijos del código por el nombre del personaje activo: el historial `Alma:`, el saludo, los registros del panel y el comando `!olvidame`.
- [x] **Task 2.5** — `sintetizar()` usa la `voz`, la `velocidad` y el `tono` del personaje activo, y si faltan, los de `config.json`. Agregar `--pitch` a la llamada de edge-tts; el pitido de groserías ya usa los tiempos de edge-tts y no cambia.
- [x] **Task 2.6** — Servir los clips por personaje: `/clips/<id>/…`. `clips_disponibles()` devuelve los del personaje activo.
- [x] **Task 2.7** — Acción `usar_personaje` por WebSocket: cambia el personaje, pone su personalidad predeterminada, vacía la cola de respuestas pendientes, avisa al overlay y saluda.

### Phase 3: Personalidades

- [ ] **Task 3.1** — Sacar lo físico («holográfica», el cuerpo de luz…) de `alma.md`, `acida.md` y `parche.md` y llevarlo a la `ficha` de Alma. Cambiar «Alma» por `{nombre}`. Guardar los originales en `personalidades-respaldo/` antes. Ácida 2.0 se deja igual.
- [x] **Task 3.2** — Escribir `personalidades/cascarrabias.md` a partir de `parche.md`: el mismo nivel de grosería, sin filtro, pero muy sarcástico y con voz de viejo amargado. Quejas de «en mis tiempos…», regaña al chat por todo, compara todo con lo de antes y agradece los regalos a regañadientes sin dejar de insultar. Debe tener un repertorio de ~20 quejas o chistes en formato de repertorio, como Parche, y mantenerse por debajo de ~3.500 tokens, por el límite de Groq. Agregarla a `personalidades_sin_filtro`.
- [x] **Task 3.3** — Escribir `personalidades/chispa.md` para Celeste: una mezcla de `alma.md` (Charla) y `acida.md` (Ácida normal). Es amable y curiosa, con burlas suaves y picante, y respeta las normas de TikTok. Lleva un repertorio de ~20 chistes y queda por debajo de ~3.500 tokens.
- [ ] **Task 3.4** — Revisar que el texto fijo con género (saludos, `SIN_CEREBRO`, respuestas a lo vetado) concuerde con `genero`.

### Phase 4: Overlay

- [x] **Task 4.1** — Clase `real` u `holograma` en `#alma` según `estilo`. Con `real`: sin `mix-blend-mode: screen`, sin `#scan` y con el video en `object-fit: cover`.
- [x] **Task 4.2** — `prepararClips()` recarga los videos al cambiar de personaje. Al cambiar en vivo: `despedida` del que sale, luego `aparicion` del que entra. Si a alguno le falta el clip, se hace un corte suave.
- [x] **Task 4.3** — Las pistas («💬 Escríbele a Alma…») y el `<title>` usan el nombre del personaje. La etiqueta «Personaje IA» siempre está visible.

### Phase 5: Panel y simulador

- [x] **Task 5.1** — En `/admin` y `/simulador` van dos selectores independientes, que funcionan en pleno live:
  - **Personaje**: al elegir uno se pone su personalidad predeterminada.
  - **Personalidad**: muestra todas. Las sin filtro llevan 🔞 y Ácida 2.0 avisa que es para Alma.
- [x] **Task 5.2** — En el panel, un bloque de **voz del personaje activo**: selector de voz (las de `/voces`), velocidad y tono, con un botón «Probar» que dice una frase corta. Al guardar se escribe en su `personaje.json`.
- [x] **Task 5.3** — En `/voces`: añadir el control de tono (pitch) y las voces masculinas.
- [x] **Task 5.4** — `iniciar.sh`: opción para arrancar con un personaje (`alma|celeste|aurelio`).

### Phase 6: Prueba

- [x] **Task 6.1** — En el simulador:
  - probar los 3 personajes con su personalidad predeterminada y con una cambiada;
  - cambiar de personaje a mitad de una respuesta;
  - regalos, y el pitido de groserías con Cascarrabias;
  - cambiar la voz desde el panel;
  - preguntar «¿eres una persona real?»: todos deben responder que son IA, también Cascarrabias.
- [ ] **Task 6.2** — Live corto de prueba en la cuenta de prueba, desde el celular con `--red`: primero Celeste y luego un cambio a Don Aurelio en vivo.

## Riesgos

- **TikTok y los personajes realistas**: más riesgo que con el holograma. Mitigación: la etiqueta «Personaje IA» fija, la etiqueta AIGC y la regla de identidad en las dos `REGLAS`.
- **Cascarrabias sin filtro**: el mismo riesgo que Parche, ya aceptado por el usuario. Live para mayores de 18 y pitido disponible.
- **Romper la configuración guardada** al renombrar claves: la Task 1.3 acepta las dos versiones.
- **La voz del viejito**: si ninguna voz de edge-tts convence, se usa la mejor y se anota para ElevenLabs cuando se renueven los créditos (8 dic).
- **Clips con la cara cambiada**: se descartan y se regeneran desde la misma `ref.jpg`.
