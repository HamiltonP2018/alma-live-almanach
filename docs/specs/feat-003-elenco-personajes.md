# RFC-003: Elenco de personajes para la anfitriona IA

**Type:** feat
**Status:** implemented
**Created:** 2026-12-03
**Slug:** elenco-personajes
**Plan:** [Plan-003](plan-003-elenco-personajes.md)
**Depende de:** [RFC-002](feat-002-anfitriona-ia.md)

## Problem

Hoy el bot tiene **una sola cara**: Alma holográfica, con sus clips en `anfitriona/avatar/clips/`. Lo que se elige en el panel son solo personalidades (`anfitriona/personajes/*.md`), y todas hablan como Alma y se describen como holograma.

Ya hay dos personajes nuevos con aspecto de persona real, con su imagen de referencia lista:

- **Celeste**: chica colombiana de 25 años, con buzo azul cielo, mechón lila y estrellas doradas, en un rincón de streamer.
- **Don Aurelio**: viejito colombiano cascarrabias de 75 años, con sombrero, ruana y gafas, en una sala antigua.

Queremos poder cambiar de personaje en el bot, **también en pleno live**. Cada personaje tiene su cara, sus clips y su voz. Cualquier personaje puede usar cualquier personalidad, y se cambia al gusto desde el panel.

## Conceptos

| Concepto | Qué es | Dónde vive |
|---|---|---|
| **Personaje** | Quién se ve y quién suena: nombre, ficha (cómo es), imagen de referencia, clips, voz, estilo visual y personalidad predeterminada | `anfitriona/elenco/<id>/` |
| **Personalidad** | Cómo habla: tono, humor y repertorio de chistes | `anfitriona/personalidades/<id>.md` (hoy es `personajes/`) |

Lo que se transmite es la combinación **personaje × personalidad**, y las dos cosas se pueden cambiar en vivo de forma independiente. Por ejemplo: Alma × Ácida, Celeste × Chispa o Don Aurelio × Cascarrabias.

**Alma es el personaje base**: es el de por defecto, el que se carga si falta algo, y es holograma.

## Decisiones (3 dic 2026)

| Tema | Decisión |
|---|---|
| Cambio de personaje | **Se puede en pleno live**, desde el panel |
| Personalidades | **Todas disponibles para todos**, se cambian en vivo. No hay lista de permitidas |
| Personalidad predeterminada | La que se pone al elegir el personaje. **Don Aurelio → Cascarrabias**; **Celeste → Chispa**; **Alma → `alma`** (la base actual) |
| Voces | Cada personaje tiene la suya y **se cambia desde el panel** (voz, velocidad y tono), y se guarda en su `personaje.json`. Alma y Celeste se quedan por ahora con la voz actual (`es-PE-CamilaNeural`, +5 %). Don Aurelio, con una voz masculina adulta que se elige de las muestras |

### Personalidades nuevas

- **Cascarrabias** (para Don Aurelio): sale de **Parche** y es igual de grosera y **sin filtro**, pero con la voz de un viejo amargado. Es muy grosero y muy sarcástico, con quejas de «en mis tiempos…», y regaña al chat por todo. Agradece los regalos a regañadientes, sin dejar de insultar.
- **Chispa** (para Celeste): está **entre Charla y Ácida normal**. Es amable y conversadora como Charla, con el picante y las burlas suaves de Ácida, y respeta las normas de TikTok.

### «Sin filtro» deja de ser una sola personalidad

Hoy `parche()` compara la personalidad activa con `personaje_parche`, así que solo hay una personalidad sin filtro. Como Cascarrabias también lo es, pasa a ser una lista en `config.json`: `personalidades_sin_filtro: ["parche", "cascarrabias"]`. Con cualquiera de ellas, el bot usa `REGLAS_PARCHE`, `modelos_parche` y solo filtra autolesión, como hoy con Parche. **El riesgo en TikTok es el mismo que el de Parche, ya avisado**: limita el live a mayores de 18 y el 🔇 pitido sigue disponible.

## Propuesta

### Estructura

```
anfitriona/
  elenco/
    alma/          personaje.json, ref.jpg, clips/, prompts-veo.md   ← se mueve de avatar/
    celeste/       personaje.json, ref.jpg, clips/, prompts-veo.md
    don-aurelio/   personaje.json, ref.jpg, clips/, prompts-veo.md
  personalidades/  alma.md, acida.md, parche.md, chispa.md, cascarrabias.md, …   ← hoy personajes/
  muestras-voz/aurelio/   muestras para elegir su voz
```

Los `prompts-veo.md` de Celeste y Don Aurelio **ya están escritos**, con los 8 clips básicos de cada uno.

### `personaje.json`

```json
{
  "nombre": "Don Aurelio",
  "ficha": "Hombre colombiano de 75 años, cascarrabias, de sombrero y ruana; vive en una sala antigua con el Sagrado Corazón en la pared.",
  "genero": "m",
  "voz": "es-CO-GonzaloNeural",
  "velocidad": "-12%",
  "tono": "-15Hz",
  "estilo": "real",
  "personalidad": "cascarrabias"
}
```

- **`estilo`**: `holograma` usa la mezcla `screen` y las líneas de escaneo del overlay sobre negro, como hoy. `real` muestra el clip a pantalla completa sin mezcla, porque con `screen` el pelo oscuro y las sombras de una persona real se vuelven transparentes.
- **`personalidad`**: es la predeterminada. Al cambiar de personaje en vivo se pone esta; después se puede cambiar a cualquier otra.
- **`genero`**: sirve para concordar el texto fijo del bot («lista», «listo»…) y la ficha.
- **`voz`, `velocidad` y `tono`**: los edita el panel. Si faltan, se usan los de `config.json`. El tono (pitch) es lo que le baja la voz al viejito.

### Personalidades compartibles

Hoy las personalidades dicen «Alma» y «holográfica» dentro del texto. Para que sirvan con cualquier personaje:

1. **Lo físico sale de la personalidad y pasa a la `ficha` del personaje.** El bot arma el prompt de sistema así: `Te llamas {nombre}. {ficha}` + personalidad + reglas.
2. En el texto de la personalidad, «Alma» pasa a ser **`{nombre}`**, y el bot lo reemplaza.
3. Ácida 2.0 se burla de ser holograma. Se puede usar con cualquiera porque todo es libre, pero con Celeste o Don Aurelio va a sonar raro. Se deja así y se avisa en el panel.

### Cambio de personaje en el live

- El overlay toma los clips de `/clips/<personaje>/…`. Las claves de los clips son las mismas para todos (`reposo`, `hablando-*`, `agradecida`…), aunque el personaje sea hombre. Así no hay una lógica distinta por personaje.
- Al cambiar de personaje en vivo: suena el `despedida` del que sale, luego el `aparicion` del que entra, se pone su personalidad predeterminada y saluda con la voz nueva. La respuesta que estaba en cola se descarta para que no la diga el personaje equivocado.
- Si un clip le falta a un personaje, se usa reposo o hablando, como ya pasa hoy. Si le falta reposo, se muestra `ref.jpg` quieto.
- **Hay una sola memoria** (SQLite): el público es el mismo y la gente recuerda lo que contó en el live, no a quién se lo contó. En el historial del chat, el prefijo «Alma:» pasa a ser el nombre del personaje que habló.

### TikTok y transparencia

Celeste y Don Aurelio **parecen personas reales**, y eso sube el riesgo con las reglas de medios sintéticos de TikTok:

- La etiqueta **«Personaje IA»** se queda siempre en pantalla, con cualquier personaje.
- La regla «eres un personaje de IA y lo dices si te preguntan; nunca digas que eres una persona» va en `REGLAS` **y en `REGLAS_PARCHE`**, así que aplica también a Cascarrabias. **No se puede quitar desde una personalidad.**
- Se activa la etiqueta AIGC de TikTok si está disponible.

## Fuera de alcance

- Generar los clips: lo hace el usuario en Flow con los `prompts-veo.md`.
- Dos personajes a la vez en pantalla (dúos o conversaciones entre ellos). Puede ser un RFC futuro.
- Clonar voces: se usan las voces de edge-tts. ElevenLabs solo si se renuevan los créditos.

## Preguntas abiertas

1. ¿Qué voz es la de Don Aurelio? Hay que escuchar las muestras de `anfitriona/muestras-voz/aurelio/`.
