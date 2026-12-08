# Don Aurelio — prompts para los clips básicos (Veo)

Viejito colombiano cascarrabias, de unos 75 años: sombrero de fieltro café, gafas caídas, bigote gris, ruana y camisa beige, en una sala antigua con el Sagrado Corazón en la pared. Su personalidad (malhumorado y grosero) va en el archivo de personalidad y en la voz. En los clips solo se ve en la cara: ceño, boca apretada, mirada por encima de las gafas.

Es un personaje del elenco del bot (ver [RFC-003](../../../specs/feat/feat-003-elenco-personajes.md)). Mientras el bot no sepa cambiar de personaje, estos clips **no se usan en el live**. Guárdalos aquí, en `elenco/don-aurelio/clips/`.

Los prompts van en inglés porque Veo los sigue mejor así.

## Cómo usarlos

1. **La imagen de referencia ya existe.** Guárdala como `elenco/don-aurelio/ref.jpg`. Si hay que rehacerla, usa el bloque **Imagen** de abajo en Gemini y añade «vertical image 9:16».
2. **Haz los clips en Flow** con «Frames to Video». Pega el **bloque base** y después la línea **ACTION** del clip.
3. Usa `ref.jpg` como **primer y último fotograma**, salvo en la aparición y la despedida, que tienen su propia nota. Así el clip se repite sin salto.
4. Clips de 8 s, en 9:16, sin cortes. En el live van sin sonido, porque la voz la pone el bot.
5. **En los clips donde habla, dale una frase para decir.** Si le pides que mueva la boca pero no le das un texto, Veo intenta inventar la voz, falla y sale «No se ha podido generar el audio». Con una frase corta en español, pasa. Por eso el bloque base no menciona el audio.
6. **El nombre del archivo es la clave que usa el overlay** y se queda en femenino aunque él sea hombre (`agradecida.mp4`). Así no hay que tocar el código para cada personaje.

## Bloque «Imagen» (solo para rehacer la referencia)

```
CHARACTER: Don Aurelio, an original fictional live-stream host: a real-looking grumpy Colombian grandfather, about 75, from the Andean region. Weathered tan skin with deep wrinkles, sun spots and natural texture, a big gray bushy mustache, thick unruly gray eyebrows, short messy white hair under a worn dark-brown felt hat. Small reading glasses sitting low on his nose, and he looks over them with a suspicious, unimpressed scowl. He wears a thick gray-and-brown wool ruana over a beige button-up shirt, with a pen in the shirt pocket. Grumpy, impatient and blunt personality: frowning, lips pressed tight, as if he is about to complain about everything.

FRAME: Vertical 9:16. Medium close-up from the chest up, centered, facing the camera at eye level, as if sitting in his armchair talking to a phone propped on a table. Some empty space below his chest. Static locked-off camera. Background: an old-fashioned Colombian living room, softly out of focus: floral wallpaper, a framed Sacred Heart picture on the wall, crocheted doilies, an old wooden radio on a side table, and a cup of black coffee next to it, lit by a warm yellow lamp.

STYLE: Photorealistic, indistinguishable from a real live stream recorded with a smartphone front camera. Warm indoor lighting from a lamp plus soft window light, slightly imperfect home-video look. Natural skin texture with pores and wrinkles, real gray hair strands, subtle shallow depth of field.

AVOID: cartoon, caricature, CGI, 3D render, plastic or airbrushed skin, uncanny smooth face, exaggerated features, text, logos, watermarks, extra people.
```

## Bloque base (va al inicio de TODOS los clips)

```
Use the reference image as the exact starting and ending frame. Keep the same elderly man, face, hat, glasses, mustache, ruana, shirt, lighting and background exactly as in the image.

FRAME: Vertical 9:16, 8 seconds. Static locked-off camera, no camera movement, no zoom, no cuts. The background stays completely still.

STYLE: Photorealistic, indistinguishable from a real live stream recorded with a smartphone front camera. Natural real-time motion of an old man, slightly slow and stiff, natural blinking and breathing, natural skin texture, no slow motion.

AVOID: changing his face or outfit, morphing, distorted hands, extra fingers, plastic skin, text, subtitles, logos, watermarks, extra people, camera movement.
```

## Clips básicos (8)

### 1. Reposo → `reposo.mp4` (el que más se usa)

```
ACTION: He sits still, glaring at the camera over his glasses with a grumpy frown, breathing slowly, blinking twice and twitching his mustache once in annoyance. He does not smile. He starts and ends in the same pose, so the clip loops seamlessly.
```

### 2. Hablando, regañando → `hablando-1.mp4`

```
ACTION: He stares at the camera with a grumpy frown, lets out a long annoyed sigh through his mustache, then starts complaining to his live chat. He grumbles in Spanish, with a raspy old Colombian voice: "¡Ay, Dios mío! ¿Otra vez ustedes? Hablen rápido, que se me enfría el tinto." His bushy eyebrows go up and down, he shakes his head slowly in disapproval and raises his index finger once as if scolding someone. He pushes his glasses up his nose with one finger, then lowers his hand and ends in the same pose as the first frame, frowning at the camera. He does not smile.
```

### 3. Hablando, contando «en mis tiempos» → `hablando-2.mp4`

Una segunda boca para que no se repita siempre el mismo regaño. El overlay escoge al azar entre los `hablando-*`.

```
ACTION: He talks to the camera in a slow, grumbling storytelling way, as if telling his live chat how things were better in his day. He says in Spanish, with a raspy old Colombian voice: "En mis tiempos la gente sí trabajaba, no se la pasaba pegada a esos aparatos." He looks briefly to the side as if remembering, makes a dismissive wave with one hand, then looks back at the camera with a skeptical raised eyebrow. He ends in the same pose as the first frame, frowning at the camera. He does not smile.
```

### 4. Feliz (risa a regañadientes) → `feliz.mp4`

Lo más alegre que se permite: se le escapa la risa y la esconde.

```
ACTION: He tries to stay serious, but the corners of his mustache lift into a small reluctant smile for a moment and he chuckles silently, his shoulders shaking once. Then he clears his throat, frowns again and ends in the same pose as the first frame, glaring at the camera.
```

### 5. Pensando → `pensando.mp4`

```
ACTION: He squints suspiciously, looks up and to the side, and slowly strokes his mustache with two fingers as if thinking hard about something he does not like. Then he lowers his hand, looks back at the camera over his glasses and ends in the same pose as the first frame.
```

### 6. Agradecida (regalos) → `agradecida.mp4`

El gesto clásico del abuelo: tocarse el ala del sombrero para dar las gracias, sin dejar de estar bravo.

```
ACTION: He raises his eyebrows in grudging surprise, gives a short approving nod and touches the brim of his hat with two fingers as a gentlemanly thank-you to the camera, with the faintest hint of a smile under his mustache. Then he lowers his hand and ends in the same pose as the first frame, frowning again.
```

### 7. Aparición (inicio del live) → `aparicion.mp4`

Usa `ref.jpg` solo como **último** fotograma.

```
ACTION: The clip starts very close to his face and slightly out of focus, as if he has just finished setting up the phone: he squints at the screen, grumbles, taps it once with his finger, then leans back into his armchair as the image comes into focus. He adjusts his ruana and ends in the pose of the reference image, glaring at the camera.
```

En la primera línea del bloque base cambia «as the exact starting and ending frame» por **«as the exact ending frame»**.

### 8. Despedida (cierre del live) → `despedida.mp4`

Usa `ref.jpg` solo como **primer** fotograma.

```
ACTION: He waves his hand at the camera in an annoyed "enough, goodbye" gesture, mutters something, then leans forward and reaches toward the camera to switch the phone off. His hand covers the lens and the screen goes black.
```

En la primera línea del bloque base cambia «as the exact starting and ending frame» por **«as the exact starting frame»**.

## Después de los básicos

Los extras de Alma (`sorprendida`, `burlona`, `carcajada`, `celebracion`, `glitch`, `hablando-risa`, `hablando-empatica`) son opcionales: si un clip falta, el overlay se queda en reposo o en hablando y no se rompe. Los que más le pegan a él son **burlona** (poner los ojos en blanco) y **sorprendida** (con una mano detrás de la oreja, como diciendo «¿ah? ¿qué dijo?»).
