# Alma holográfica — prompts para Veo (Google)

Personaje original de estilo «IA holográfica de ciencia ficción». No se nombra a Cortana ni a Halo: Veo suele bloquear personajes con marca registrada, y así el personaje es tuyo. Se diferencia por el pelo largo que flota, la chaqueta de paneles de luz, el anillo dorado y los ojos dorados.

Los prompts están en inglés porque Veo los sigue con más precisión.

## Cómo usarlos

1. **Fija la cara primero.** En Gemini (generar imagen), pega el bloque **PERSONAJE + ENCUADRE + ESTILO** y pide «vertical image 9:16». Repite hasta que te guste. Esa imagen es la referencia de Alma.
2. **Haz los clips en Flow** (labs.google/flow) con «Frames to Video». Pon **la misma imagen como primer y último fotograma** y pega el prompt del clip. Al empezar y terminar igual, el clip se repite sin salto.
3. Clips de 8 s, en 9:16, sin cortes.
4. **Fondo negro puro.** En OBS se pone con modo de fusión «Pantalla» (Screen): el negro desaparece y el brillo del holograma queda encima de lo que haya. Funciona mejor que un fondo verde con algo transparente.
5. Si Veo mete voz aunque se le diga que no, no importa: en el live el clip va sin sonido y la voz es la del bot.

## Bloque base (va al inicio de TODOS los prompts)

```
CHARACTER: Alma, an original holographic AI host: a young adult woman (around 25) made entirely of light. Translucent luminous skin in a soft cyan-to-violet gradient, with faint horizontal scanlines and thin geometric light lines that slowly flow across her cheek and neck like streams of data. Long hair made of glowing strands that float gently as if underwater, mostly ice-blue with one lilac streak. Her eyes glow warm white with gold irises. A thin gold ring of light slowly orbits behind her head like a halo. She wears a high-collar futuristic jacket built from semi-transparent light panels, with a small gold star emblem on the chest. Warm, friendly, curious personality.

FRAME: Vertical 9:16. Medium close-up from the chest up, centered, facing the camera, with some empty space below her chest. Static locked-off camera, no camera movement, no cuts. Pure black background with nothing else in the scene.

STYLE: Photorealistic cinematic sci-fi hologram, self-illuminated, soft bloom glow, subtle chromatic aberration on the edges, very light hologram flicker. Sharp detail, smooth natural motion.

AUDIO: No dialogue, no music, only a very soft electronic hum.

AVOID: text, subtitles, logos, watermarks, extra people, background objects.
```

## Clips

Pega el bloque base y después la línea **ACTION** del clip.

### 1. Reposo (el que más se usa)

```
ACTION: She waits calmly, looking at the camera with a soft closed-mouth smile. She breathes slowly, blinks naturally twice, and tilts her head very slightly. Her floating hair drifts and the gold ring keeps orbiting. She starts and ends in the same neutral pose, so the clip loops seamlessly.
```

### 2. Hablando (haz 2 o 3 versiones)

```
ACTION: She talks to the camera in a relaxed, friendly way, as if answering a viewer in a live chat. Her mouth moves naturally as if speaking, with small head nods, expressive eyebrows and one light hand gesture near her chest. Her voice is silent. The data lines on her skin pulse softly with the rhythm of her speech. She starts and ends in the same neutral pose, looking at the camera.
```

### 3. Feliz / riéndose

```
ACTION: She reads something funny and laughs warmly, closing her eyes for a moment and tilting her head back slightly. Her glow gets brighter and a few small gold sparkles float around her. Then she settles back into the same neutral pose, smiling at the camera.
```

### 4. Pensando

```
ACTION: She looks up to the side, thinking, with one finger touching her chin. Small blue holographic symbols and tiny dots appear and rotate slowly next to her head, then fade. She returns to the same neutral pose, looking at the camera with a curious smile.
```

### 5. Agradecida (para regalos)

```
ACTION: She looks surprised and delighted, puts both hands over her heart, and then forms a heart shape with her hands toward the camera. A gentle burst of pink and gold light particles rises around her. She bows her head slightly in thanks and returns to the same neutral pose, smiling.
```

### 6. Sorprendida

```
ACTION: She reacts with a happy surprise: eyes widen, eyebrows rise, her mouth opens in a small "oh", and her hair lifts briefly as a soft pulse of light ripples through her body. Then she relaxes back into the same neutral pose, looking at the camera.
```

### 7. Triste / empática

```
ACTION: She listens with empathy: her eyebrows draw together softly, she lowers her gaze for a moment and her glow dims slightly toward violet. Then she looks back up at the camera with a small comforting smile and returns to the same neutral pose.
```

### 8. Aparición (inicio del live)

Usa la imagen solo como **último** fotograma.

```
ACTION: The black screen is empty. Thousands of tiny cyan light particles swirl in and assemble into her body from the chest up, scanlines sweep down over her once, the gold ring ignites behind her head, she opens her eyes and smiles at the camera.
```

### 9. Despedida (cierre del live)

Usa la imagen solo como **primer** fotograma.

```
ACTION: She smiles and waves goodbye to the camera, then her body gently dissolves from the edges into floating cyan and gold particles that drift upward and fade, leaving the black screen empty.
```

### 10. Glitch (transición corta o reacción a un regalo grande)

```
ACTION: Her hologram glitches for a moment: horizontal slices shift sideways, the colors split into cyan and magenta, and she flickers. Then the image snaps back to normal and she gives a playful wink at the camera, returning to the same neutral pose.
```

## Cómo se usan en el live

El overlay pone **Reposo** cuando está callada, **Hablando** mientras suena la voz y salta a la emoción que diga el cerebro (`[feliz]`, `[pensando]`…), volviendo a Reposo al terminar. La boca no va sincronizada sílaba por sílaba con la voz, pero así funcionan muchos avatares de live, y se nota poco a tamaño de celular.

Si Flow deja que una cara cambie entre clips, genera todos a partir de la misma imagen de referencia y descarta los que salgan distintos.

## Lote 2 (2 dic): 6 clips más

Igual que antes: **bloque base + ACTION**, con `clips/alma-ref.jpg` como primer y último fotograma. Guárdalos en `clips/` con el nombre que va al lado del título.

Los tres primeros entran solos: el overlay toma al azar cualquier clip que empiece por `hablando`, así que no se repite tanto la misma boca. Los otros tres son gestos nuevos y necesitan conectarse en el código (emoción nueva en `EMOCIONES` y en `REACCIONES` del overlay).

### 11. Hablando con las manos → `hablando-2.mp4`

```
ACTION: She talks to the camera with energy, as if telling a story to her live chat. Her mouth moves naturally as if speaking, and she uses both hands in front of her chest to explain, opening them and bringing them together, with lively eyebrows and small shoulder movements. Her voice is silent. The data lines on her skin pulse softly with the rhythm of her speech. She starts and ends in the same neutral pose, hands down, looking at the camera.
```

### 12. Hablando en confianza → `hablando-3.mp4`

Pensado para Ácida y Parche: cara de chisme y de burla.

```
ACTION: She leans slightly toward the camera and talks in a playful, gossipy way, as if sharing a secret with her live chat. Her mouth moves naturally as if speaking, she raises one eyebrow, gives a mischievous half smile and a small knowing nod, and once glances to the side as if checking nobody is listening. Her voice is silent. The data lines on her skin pulse softly with her speech. She leans back and ends in the same neutral pose, looking at the camera.
```

### 13. Hablando entre risas → `hablando-risa.mp4`

La primera versión falló en Gemini con «No se ha podido generar el audio»: las risitas le piden a Veo un sonido de risa que no logra hacer. Esta versión describe solo lo que se ve. Si vuelve a fallar, activa los videos silenciosos en la configuración de Gemini o Flow. En el live el clip va sin sonido, así que no se pierde nada.

```
ACTION: She speaks to the camera with a big amused smile, as if telling a funny story. Her lips move as if forming words, the corners of her mouth keep curling up, her eyes squint with joy, and her shoulders bounce lightly twice. For one moment she lifts her fingertips to cover her smile, then lowers her hand. Her glow gets slightly brighter. She ends in the same neutral pose, smiling at the camera.

AUDIO: Completely silent video. No voice, no laughter, no music, no sound effects.
```

### 14. Burlona → `burlona.mp4` (necesita código)

La reacción para cuando alguien escribe una burrada.

```
ACTION: She reads something silly, slowly rolls her eyes upward, lets out a small silent sigh and gives the camera an unimpressed, sarcastic half smile with one eyebrow raised. Her gold ring briefly spins faster. Then she relaxes back into the same neutral pose, looking at the camera.
```

#### 14b. Burlona, versión 2

La primera salió de lado y mirando hacia abajo, como si leyera un celular, y con el anillo encima de la cabeza como una aureola. Esta versión la deja de frente todo el clip, con las manos abajo.

Esta versión también falló en Gemini con «No se ha podido generar el audio». Se ajustó así: se quitó lo de «oír algo del chat» y se volvió al audio del bloque base (el zumbido suave), que funcionó con los 10 clips originales. Aquí se deja el bloque base tal cual, con su línea `AUDIO:`. Lo que lo arregla de verdad es activar los videos silenciosos en la configuración (el enlace que trae el mismo error).

```
ACTION: She starts in the same neutral pose, facing the camera, hands down and out of frame. She slowly rolls her eyes up and to the side, then looks back straight at the camera with one eyebrow raised and a sarcastic, unimpressed half smile, and tilts her head slowly to one side. She keeps facing the camera the whole time; her hands do not appear and she holds nothing. The gold ring stays vertical behind her head, like in the reference image, and briefly spins a little faster. She ends in the same neutral pose, looking at the camera.
```

### 15. Carcajada → `carcajada.mp4` (necesita código)

Más fuerte que «feliz»: para los chistes buenos del chat.

```
ACTION: She bursts into a big laugh, throws her head back, holds her stomach with one hand and wipes an imaginary tear from her eye with the other. Her hologram flickers with each laugh and small gold sparkles burst around her. Then she catches her breath and settles back into the same neutral pose, smiling at the camera.
```

### 16. Celebración → `celebracion.mp4` (necesita código)

Para regalos grandes, en vez de (o después de) «glitch».

```
ACTION: She gasps with excitement, raises both arms and does a short happy dance from the shoulders up, moving to an imaginary beat. Bright confetti made of cyan, pink and gold light bursts around her, her hair lifts and the gold ring behind her head spins and flares. Then the lights fade and she returns to the same neutral pose, smiling at the camera.
```
