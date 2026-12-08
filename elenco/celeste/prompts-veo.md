# Celeste — prompts para los clips básicos (Veo)

Chica colombiana real, de 25 años, con pecas, un lunar junto al labio, un mechón lila, un gancho de estrella dorada, un dije de estrella y un buzo azul cielo. Está en su rincón de streamer con LED cian-violeta. Es la versión «persona real» del look de Alma; Alma sigue siendo el personaje base holográfico.

Es un personaje del elenco del bot (ver [RFC-003](../../../specs/feat/feat-003-elenco-personajes.md)). Mientras el bot no sepa cambiar de personaje, estos clips **no se usan en el live**. Guárdalos aquí, en `elenco/celeste/clips/`.

Los prompts van en inglés porque Veo los sigue mejor así.

## Cómo usarlos

1. **La imagen de referencia ya existe** (la versión con buzo, sin escote). Guárdala como `elenco/celeste/ref.jpg`. Si hay que rehacerla, usa el bloque **Imagen** de abajo en Gemini y añade «vertical image 9:16».
2. **Haz los clips en Flow** con «Frames to Video». Pega el **bloque base** y después la línea **ACTION** del clip.
3. Usa `ref.jpg` como **primer y último fotograma**, salvo en la aparición y la despedida, que tienen su propia nota. Así el clip se repite sin salto.
4. Clips de 8 s, en 9:16, sin cortes. En el live van sin sonido, porque la voz la pone el bot.

## Lo que ya sabemos que Veo bloquea

- La versión con escote combinada con «flirty», «bites her lower lip» o el guiño se rechazó por política. Con el buzo pasa bien, pero **no hay que pedir gestos sensuales**: nada de morderse el labio, mirada seductora ni la palabra «flirty».
- Decir **«adult woman (25 years old)»** ayuda, porque la cara se ve joven y Veo es más estricto si duda de la edad.
- Las **manos cerca de la cara** son lo que más la deforma. Si un clip sale con la cara cambiada, quita el gesto de la mano.
- **En los clips donde habla, dale una frase para decir.** Si le pides que mueva la boca pero no le das un texto, Veo intenta inventar la voz, falla y sale «No se ha podido generar el audio». Con una frase corta en español, pasa. En el live el clip va sin sonido, así que da igual lo que diga. Por eso el bloque base no menciona el audio.

## Bloque «Imagen» (solo para rehacer la referencia)

```
CHARACTER: Celeste, an original fictional live-stream host: a real-looking young Latina woman, about 25, from Colombia. Warm light-brown skin with natural texture: visible pores, a few faint freckles across her nose, a small beauty mark near the left corner of her lips, light everyday makeup, no beauty filter. Long, slightly wavy dark-brown hair past her shoulders, with one thin lilac-dyed streak on the left side, held back on that side by a small gold star-shaped hair clip. Expressive dark-brown eyes and natural full eyebrows. She wears an oversized sky-blue hoodie and a thin gold necklace with a tiny star pendant. Warm, friendly, curious personality; she smiles easily.

FRAME: Vertical 9:16. Medium close-up from the chest up, centered, facing the camera at eye level, as if sitting at her desk talking to her phone on a tripod. Some empty space below her chest. Static locked-off camera. Background: her cozy bedroom streaming corner, softly out of focus: a shelf with a few books and a small plant, warm fairy lights, and a soft cyan-and-violet LED strip glow on the wall behind her.

STYLE: Photorealistic, indistinguishable from a real live stream recorded with a modern smartphone front camera. Soft frontal ring-light lighting with small round catchlights in her eyes, warm practical lights behind her. Natural skin texture, real hair strands with a few flyaways, subtle shallow depth of field.

AVOID: hologram, glowing skin, CGI, 3D render, cartoon, plastic or airbrushed skin, uncanny smooth face, text, logos, watermarks, extra people.
```

## Bloque base (va al inicio de TODOS los clips)

```
Use the reference image as the exact starting and ending frame. Keep the same adult woman (25 years old), face, hair, makeup, hoodie, necklace, hair clip, lighting and background exactly as in the image.

FRAME: Vertical 9:16, 8 seconds. Static locked-off camera, no camera movement, no zoom, no cuts. The background stays completely still.

STYLE: Photorealistic, indistinguishable from a real live stream recorded with a smartphone front camera. Natural real-time motion, natural blinking and breathing, natural skin texture, no slow motion.

AVOID: changing her face or outfit, morphing, distorted hands, extra fingers, plastic skin, text, subtitles, logos, watermarks, extra people, camera movement.
```

## Clips básicos (8)

### 1. Reposo → `reposo.mp4` (el que más se usa)

```
ACTION: She waits calmly, looking at the camera with a soft closed-mouth smile. She breathes slowly, blinks naturally twice and tilts her head very slightly. She starts and ends in the same pose, so the clip loops seamlessly.
```

### 2. Hablando, tranquila → `hablando-1.mp4`

```
ACTION: She talks to the camera in a relaxed, friendly way, as if answering a viewer in her live chat, with small head nods, expressive eyebrows and a warm smile. She says in Spanish, with a soft Colombian accent: "¡Hola, parce! ¿Cómo va todo? Cuéntenme qué están haciendo hoy." She ends in the same pose as the first frame, looking at the camera.
```

### 3. Hablando, contando algo → `hablando-2.mp4`

Una segunda boca para que no se repita siempre la misma. El overlay escoge al azar entre los `hablando-*`.

```
ACTION: She talks to the camera with energy, as if telling a story to her live chat. She uses both hands in front of her chest to explain, opening them and bringing them together, with lively eyebrows and small shoulder movements. She says in Spanish, with a soft Colombian accent: "Y entonces, ¿saben qué pasó? ¡No me lo van a creer!" She ends in the same pose as the first frame, hands down, looking at the camera.
```

### 4. Feliz → `feliz.mp4`

```
ACTION: She reads something funny on her phone screen just below the camera and laughs warmly, eyes squinting with joy and her shoulders bouncing lightly twice. Then she looks back at the camera and returns to the same pose as the first frame, smiling.
```

### 5. Pensando → `pensando.mp4`

```
ACTION: She looks up to the side, thinking, pressing her lips together and tilting her head slightly, as if trying to remember something. Then her eyes light up as if she found the answer, and she looks back at the camera with a curious smile, ending in the same pose as the first frame.
```

### 6. Agradecida (regalos) → `agradecida.mp4`

```
ACTION: She looks surprised and delighted, puts both hands over her heart, then makes a heart shape with her hands toward the camera and smiles brightly. She lowers her hands and ends in the same pose as the first frame, smiling at the camera.
```

### 7. Aparición (inicio del live) → `aparicion.mp4`

Usa `ref.jpg` solo como **último** fotograma. En la primera línea del bloque base cambia «as the exact starting and ending frame» por **«as the exact ending frame»**.

```
ACTION: The clip starts very close to her face, slightly out of focus, as if she has just finished setting up her phone on the tripod: she checks the screen, smiles, then sits back in her chair as the image comes into focus, fixes her hair once and ends in the pose of the reference image, smiling at the camera.
```

### 8. Despedida (cierre del live) → `despedida.mp4`

Usa `ref.jpg` solo como **primer** fotograma. En la primera línea del bloque base cambia «as the exact starting and ending frame» por **«as the exact starting frame»**.

```
ACTION: She smiles and gives a small cheerful wave goodbye to the camera, blows a quick kiss with her hand, then leans forward and reaches toward the camera to switch the phone off. Her hand covers the lens and the screen goes black.
```

Si Veo bloquea el beso, quita «blows a quick kiss with her hand».

## Después de los básicos

Los extras de Alma (`sorprendida`, `burlona`, `carcajada`, `celebracion`, `glitch`, `hablando-risa`, `hablando-empatica`) son opcionales: si un clip falta, el overlay se queda en reposo o en hablando y no se rompe. Las ACTION de Alma sirven casi igual si les quitas lo del holograma (líneas de datos, anillo dorado, partículas de luz). El `glitch` se puede reinventar como una falla de conexión del stream.
