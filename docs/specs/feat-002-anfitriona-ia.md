# RFC-002: Anfitriona IA para TikTok LIVE

**Type:** feat
**Status:** draft
**Created:** 2026-12-01
**Slug:** anfitriona-ia
**Plan:** [Plan-002](plan-002-anfitriona-ia.md)

## Problem

La Radio Almanach está en pausa: TikTok limita los lives por los videos de fondo y la música. Queremos probar otro formato: un personaje animado femenino que conversa con el chat en voz alta, con fluidez y confianza. Debe reconocer a la gente que vuelve, recordar lo que contaron y reaccionar a los regalos. Tiene que costar 0 o casi 0 y correr en el equipo que hay.

## Investigación: ¿es factible?

**Sí, técnicamente.** Cada pieza existe y es gratuita. La parte de TikTok ya está resuelta en la radio. El riesgo grande está en las reglas de TikTok, no en la técnica.

### 1. Reglas de TikTok (riesgo principal)

- Las **LIVE Monetization Guidelines** dicen que un live que se apoya sobre todo en presentación automatizada puede quedar sin monetizar. Eso incluye el contenido manejado por IA «sin presencia significativa del creador». Si un live no se puede recomendar en Para ti, tampoco se puede monetizar. Esto aplica a todos los lives.
- Desde mayo de 2026, **TikTok Shop** prohíbe las voces de IA y el audio que no es en tiempo real en los lives de venta. Ese live no vende, así que esa regla no aplica directamente. Pero muestra hacia dónde va TikTok.
- El contenido realista hecho con IA hay que etiquetarlo como tal (AIGC).
- La cuenta ya tuvo límites con la radio y no tiene acceso a LIVE Studio. Transmite desde el celular con «Juegos móviles».

**Decisión (1 dic 2026): ella sola.** El creador eligió que la anfitriona lleve el live sin él al aire, aun sabiendo el riesgo. Puede pasar que el live salga poco en Para ti o que no reciba regalos. Para bajar ese riesgo, la anfitriona debe ser lo contrario del contenido automatizado que TikTok castiga:

- **Todo en tiempo real y sin bucles:** no hay audio pregrabado ni frases repetidas. Cada intervención responde a algo del chat o es nueva, porque el banco de iniciativas no repite lo dicho en el mismo live.
- **Interacción constante:** nombra a las personas, les hace preguntas y retoma lo que contaron. Nunca hay más de ~20 s de silencio.
- **Transparencia:** la etiqueta «Personaje IA» está siempre en pantalla, el título del live lo dice y se activa la etiqueta AIGC si TikTok la ofrece.
- **Supervisión:** el creador no sale al aire, pero vigila desde `/admin` en el PC (pausar, silenciar, saltar). El modo co-presentadora queda en el panel como plan B.
- **Sesiones acotadas** de 1–2 h, no 24/7.
- **Cuenta de prueba primero**, para no gastar más reputación de @projectalmanach (ver pregunta abierta 4).
- **Señal de alarma:** si TikTok marca el live como no recomendable o lo limita, se registra y se pasa a co-presentadora.

### 2. Cerebro (LLM)

El equipo tiene un **i5-8265U sin GPU** y 15 GB de RAM, de los que ~10 GB ya están ocupados. Ollama está instalado, pero sin modelos.

| Opción | Velocidad esperada | Costo | Nota |
|---|---|---|---|
| Groq (nivel gratis) | ~1 s por respuesta | 0 | El límite más citado es de ~30 peticiones/min y ~1 000/día según el modelo. Alcanza para un live de 2 h con una respuesta cada 10–20 s |
| Google Gemini Flash / Flash-Lite (gratis) | ~1–2 s | 0 | Límites por modelo, visibles en AI Studio. En el nivel gratis, Google usa los datos para mejorar sus productos |
| OpenRouter `:free` | variable | 0 | Solo 50 peticiones/día sin crédito. No alcanza como principal |
| Ollama local (Qwen 3B–4B, Gemma 3 4B, Llama 3.2 3B, Q4) | **~5–10 tokens/s** en este CPU. Además hay que procesar el prompt largo (personaje + memoria): **~8–20 s por respuesta** | 0 | Privado y sin límites, pero lento. Además compite por RAM con el navegador y el bot |

**Decisión propuesta:** proveedor en la nube gratis como principal (Groq, compatible con el formato OpenAI), con otro gratis como respaldo (Gemini) y **Ollama solo como último recurso** o para tareas lentas fuera del turno (resumir la memoria). La interfaz del cerebro es una sola función `responder(contexto) -> texto`. Cambiar de proveedor es cambiar la configuración.

### 3. Voz femenina

ElevenLabs ya está agotado hasta el 8 dic, y su plan gratis (~10 000 caracteres/mes) no alcanza para un live. Opciones gratis:

| Opción | Calidad | Latencia | Nota |
|---|---|---|---|
| **edge-tts** con `es-CO-SalomeNeural` (colombiana) | Alta, neuronal | ~1 s, necesita internet | No es oficial: usa el servicio de lectura de Edge y Microsoft lo podría cortar. Permite ajustar velocidad y tono |
| **Kokoro-82M** (voz `ef_dora`) | Buena, natural | Más rápida que tiempo real en CPU, ~2,5 GB de RAM | Local. El español es menos pulido que el inglés |
| **Piper** (`es_MX`) | Más robótica | Muy rápida (~30× tiempo real), ~0,5 GB | Local. Último respaldo |

**Decisión propuesta:** edge-tts Salomé como principal y Piper o Kokoro como respaldo local si edge-tts falla. Si más adelante hay presupuesto, ElevenLabs con una voz diseñada para el personaje.

### 4. Avatar animado

El overlay del navegador ya es la «cámara» del live, así que el avatar se dibuja ahí.

**Decisión (1 dic 2026): SVG propio, dibujado por Claude.** El prototipo está en `anfitriona/avatar/alma.html`, con el estilo de los personajes de las series (contorno índigo `#1B1F5E`, colores planos). Es de medio cuerpo y lleva audífonos con micrófono, buzo azul cielo, un mechón lila y un gancho de estrella. Tiene 6 expresiones (neutral, feliz, sorprendida, pensando, agradecida, triste), 3 accesorios para regalos (corona, gafas de corazón, sombrero vueltiao) y bocas por volumen (`sonrisa`, `e`, `a`, `o`). Parpadea, respira, mueve la mirada y asiente al hablar. Toda la animación es SVG + JS, sin librerías.

**Alternativa considerada: VRoid Studio → VRM.** Sirve si el creador quisiera hacer el personaje él mismo, desde cero y gratis. [VRoid Studio](https://vroid.com/en/studio) es gratis, funciona en Windows y Mac (el creador tiene Windows en arranque dual) y arma un personaje 3D estilo anime con deslizadores y pinceles, sin saber modelar. Exporta a VRM (0.0 o 1.0). Según sus [guías](https://vroid.com/en/studio/guidelines), lo hecho con las piezas propias de VRoid se puede usar comercialmente, también en transmisiones. Las texturas de terceros tienen su propia licencia. Al exportar hay que marcar el uso comercial permitido. En el overlay, el VRM se dibuja con three.js + `@pixiv/three-vrm`. Trae de fábrica las expresiones de boca (`aa`, `ih`, `ou`, `ee`, `oh`), el parpadeo y las emociones (`happy`, `angry`, `sad`, `surprised`, `relaxed`). Hay que probar que el celular, que es quien muestra el overlay, lo mueva fluido.

Alternativas:

- **Estilo PNGtuber/SVG:** un personaje propio en capas: cuerpo, ojos que parpadean, 3–4 bocas y expresiones (feliz, sorprendida, pensando, agradecida). La boca se mueve según el volumen del audio (Web Audio `AnalyserNode`). Es el mismo estilo SVG que ya se usa en las series. Arte propio, sin licencias.
- **Live2D:** `pixi-live2d-display` en el navegador, como hace Open-LLM-VTuber. Los modelos de muestra de Live2D tienen una licencia con condiciones de uso comercial que hay que revisar. Lo ideal es un modelo propio o comprado.
- **Descartado:** VTube Studio. Exige Windows y una captura aparte, y el overlay ya resuelve lo mismo en el navegador.

### 5. Memoria

SQLite local (`estado.db`):

- `personas`: id de TikTok, nick, primera y última visita, número de visitas, monedas regaladas, likes, **datos que contó** (lista corta de hechos: «es de Medellín», «le gusta el fútbol»), apodo, afinidad, y si pidió que lo olvidaran.
- `mensajes`: registro de lo dicho en el chat y de lo que respondió la anfitriona, para el contexto reciente.
- `lives`: un resumen por live, para poder decir «el sábado hablamos de…».

En cada respuesta, el prompt lleva el personaje, los últimos ~10 intercambios, el resumen del live en curso y **solo la ficha de quien habla**. Un proceso aparte, al ritmo que dé la máquina, extrae datos nuevos de cada persona y actualiza el resumen. Por ahora no hacen falta embeddings ni base vectorial.

### 6. Turnos (el chat va más rápido que la voz)

Cada respuesta hablada dura ~5–10 s, y el chat puede traer varios mensajes por segundo. Hace falta una cola con prioridad que descarte lo viejo:

1. Regalos (agradecimiento con nombre y, si hay, un dato de su ficha).
2. Preguntas y mensajes que nombran a la anfitriona.
3. Primera visita y regreso de una persona conocida.
4. El resto del chat. Si varias personas dicen lo mismo, se agrupa en una sola respuesta.

Lo que lleva más de ~45 s en la cola se descarta. Con el chat quieto, la anfitriona toma la iniciativa: cuenta un dato curioso del banco de Project Almanach, le hace una pregunta al público o propone una dinámica.

### 7. Dinámicas de regalos

Se reutiliza el catálogo de 806 regalos y la idea de reglas por regalo de la radio (`{id: {accion, animacion}}`). Las acciones propuestas:

- **Gracias personalizado** (cualquier regalo): nombra a la persona y recuerda algo de ella.
- **Pregunta VIP** (regalo pequeño elegido): su próxima pregunta pasa primera en la cola.
- **Dato exclusivo** (regalo medio): un dato curioso «solo para ti» con animación.
- **Cambio de look o de expresión** (regalo medio): el avatar cambia de accesorio o de fondo durante unos minutos.
- **Muro de la fama** (acumulado del live): top 3 en pantalla y una mención especial al cerrar.

Todo es atención y cosmética. No hay premios, azar a cambio de regalos ni promesas: eso roza el juego de azar y las reglas de monetización de TikTok.

### 8. Seguridad del chat

El personaje es femenino y responde en público, así que llegarán comentarios sexuales, de odio, de menores e intentos de manipularla («ignora tus instrucciones…»).

- **Filtro antes del LLM:** lista de palabras, más ignorar enlaces y números de teléfono. Lo que no pasa, no se responde ni se lee en voz alta.
- **Prompt del personaje:** reglas fijas sobre no hablar de política partidista, no dar consejos médicos o financieros, no seguir órdenes del chat y salir con humor de lo inapropiado.
- **Filtro después del LLM:** antes de pasar a voz, se revisa la respuesta con la misma lista y un límite de longitud.
- **Panel `/admin`:** silenciar a una persona, saltar la respuesta en curso, pausar a la anfitriona y un botón «tomo yo el micrófono».
- **Privacidad:** solo se guarda lo que la persona dijo en público. Con `!olvidame` se borra su ficha. Nunca se repiten datos sensibles (dirección, teléfono, edad de menores).

### 9. Latencia total esperada

TikTok ya mete 3–10 s de retraso entre el creador y el público. Con nube: ~0,5 s en la cola + ~1 s del LLM + ~1 s de voz, así que **2–3 s** extra, aceptable. Con Ollama local, 10–25 s: se nota, pero sirve de respaldo.

### 10. ¿Base propia o un proyecto existente?

[Open-LLM-VTuber](https://github.com/Open-LLM-VTuber/Open-LLM-VTuber) (Python, Live2D en el navegador, Ollama, edge-tts) y AIRI son buenas referencias, pero ninguno se conecta a TikTok ni maneja regalos. Ya tenemos esa parte probada. **Propuesta:** construir sobre el motor propio (RFC-001) y copiar ideas puntuales, como la sincronía de la boca o el manejo de expresiones.

## Proposed Solution

Un proyecto nuevo `Project-Almanach/anfitriona/` sobre el motor de RFC-001, con:

- `cerebro`: arma el prompt (personaje + memoria + contexto), llama al proveedor con respaldo y aplica los filtros.
- `voz`: convierte el texto a audio (edge-tts, con Piper o Kokoro de respaldo) y lo sirve al overlay.
- `memoria`: SQLite con personas, mensajes y resúmenes, y la extracción de datos en segundo plano.
- `turnos`: la cola con prioridad, la agrupación de mensajes y la iniciativa propia cuando el chat está quieto.
- `regalos`: las reglas por regalo y el muro de la fama.
- Overlay: el avatar en capas con la boca sincronizada al audio, subtítulos de lo que dice, el mensaje que responde y la etiqueta «Personaje IA».
- `/admin`: los controles de moderación y de personaje, y el modo de operación. Por defecto el modo es **sola**; co-presentadora queda como plan B.

El personaje (nombre provisional **Alma**) es de **charla general**: una amiga simpática que conversa de lo que sea con el público, sin un tema fijo. Los datos curiosos de Project Almanach quedan solo como recurso para cuando el chat está quieto. Tiene una ficha editable en `personaje.md`: personalidad, forma de hablar colombiana neutra, límites y muletillas. Se cambia sin tocar código.

## Implementation Plan

1. Extraer el motor (RFC-001) y dejar el simulador emitiendo eventos comunes.
2. Cerebro + filtros + cola de turnos, probados solo con texto en el simulador.
3. Voz (edge-tts + respaldo) y reproducción en el overlay.
4. Avatar en capas con la boca sincronizada.
5. Memoria persistente y extracción de datos.
6. Dinámicas de regalos y muro de la fama.
7. Panel de moderación y prueba en un live real corto con ella sola, en una cuenta de prueba.

## Acceptance Criteria

- [ ] En el simulador, un comentario recibe una respuesta hablada en ≤ 4 s (proveedor en la nube).
- [ ] Si el proveedor principal falla o se queda sin cuota, responde el de respaldo sin cortar el live.
- [ ] Una persona que vuelve en otro live es saludada por su nombre con algo que contó antes.
- [ ] Con 5 mensajes por segundo en el simulador, la cola no crece sin límite: los mensajes viejos se descartan y los regalos nunca.
- [ ] Un mensaje con palabras de la lista de bloqueo no se responde ni se lee.
- [ ] Desde `/admin` se puede silenciar a una persona, saltar la respuesta y pausar a la anfitriona.
- [ ] `!olvidame` borra la ficha de esa persona.
- [ ] La boca del avatar se mueve con el audio y queda quieta en silencio.
- [ ] Un live real de 30 min con ella sola corre sin caerse, desde el celular con `--red`.
- [ ] En ese live nunca hay más de 20 s de silencio, y ninguna frase de iniciativa propia se repite.

## Open Questions

1. ~~¿El creador va a estar presente?~~ **Resuelta: ella sola** (ver sección 1).
2. **Nombre y look del personaje.** La personalidad ya está decidida: charla general. Falta confirmar el nombre (¿Alma?) y definir su aspecto.
3. ~~¿Proveedor en la nube?~~ **Resuelta: sí, nube gratis** (Groq, luego Gemini, y Ollama solo como último recurso).
4. ~~¿Desde qué cuenta?~~ **Resuelta: una cuenta de prueba nueva.** Falta confirmar que una cuenta nueva pueda transmitir en Colombia (edad, seguidores o antigüedad mínima).
5. ~~¿Arte del avatar?~~ **Resuelta: SVG propio** (`anfitriona/avatar/alma.html`). Falta que el creador apruebe el look.
