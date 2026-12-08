<div align="center">

<img src="docs/img/logo.png" width="110" alt="Búho de Project Almanach">

# Alma en vivo

**Anfitrionas IA para TikTok LIVE:** leen el chat, contestan con voz,
se acuerdan de la gente y agradecen los regalos. Sin nadie frente a la cámara.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![TikTokLive](https://img.shields.io/badge/TikTokLive-7.0-000000?logo=tiktok&logoColor=white)
![Groq](https://img.shields.io/badge/cerebro-Groq%20·%20OpenRouter-F55036)
![edge-tts](https://img.shields.io/badge/voz-edge--tts-0078D4)
![SQLite](https://img.shields.io/badge/memoria-SQLite-003B57?logo=sqlite&logoColor=white)
![Licencia MIT](https://img.shields.io/badge/licencia-MIT-yellow)

<img src="docs/img/overlay.jpg" width="300" alt="Alma al aire: el holograma hablando con subtítulos y el elenco abajo">

</div>

## El elenco

<p align="center">
  <img src="docs/img/elenco.jpg" width="720" alt="Alma, Celeste y Don Aurelio">
</p>

<p align="center"><b>Alma</b> · holograma cálido y curioso &nbsp;|&nbsp; <b>Celeste</b> · coqueta y carismática &nbsp;|&nbsp; <b>Don Aurelio</b> · viejo cascarrabias, sin filtro 🔞</p>

El público cambia de personaje escribiendo `!alma`, `!celeste` o `!aurelio` en el chat.

## ¿Qué hace?

| Función | Cómo funciona |
|---|---|
| 💬 **Contesta el chat con voz** | El cerebro (Groq, con respaldos) escribe la respuesta y edge-tts le pone voz, con subtítulos palabra a palabra |
| 🧠 **Memoria** | Se acuerda de cada persona de un live a otro (SQLite). `!olvidame` borra lo que sabe de ti |
| 🎭 **Elenco y personalidades** | Cara, clips y voz por personaje; la forma de hablar es aparte y se cambia en pleno live |
| 🎁 **Regalos** | Los agradece con un clip de reacción; los grandes disparan una celebración |
| 🤫 **Nunca se queda callada** | A los 25 s sin chat saca tema con datos verificados o una pregunta al público |
| 🛡️ **Normas de TikTok** | Filtro de temas, esquiva fija de política, nada de cifras inventadas y pitido para las groserías |
| 🎛️ **Panel de control** | Pausar, callar, hablar por el personaje, moderar, cambiar voces y editar personalidades |
| 📱 **Desde el celular** | Con `--red`, el celular abre el overlay por Wi-Fi y TikTok lo transmite |

<p align="center">
  <img src="docs/img/panel.jpg" width="820" alt="Panel del live de Alma">
</p>

## Inicio rápido

El bot usa el catálogo de regalos de la [radio](https://github.com/HamiltonP2018/radio-live-almanach) y lee las claves de un `.env` en la carpeta de arriba, así que clona los dos repos lado a lado:

```bash
mkdir almanach && cd almanach
git clone https://github.com/HamiltonP2018/radio-live-almanach.git live
git clone https://github.com/HamiltonP2018/alma-live-almanach.git anfitriona
echo "GROQ_API_KEY=tu_clave" > .env          # gratis en console.groq.com
cd anfitriona
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python anfitriona.py --simular    # prueba sin estar en vivo
```

Abre http://localhost:8766/simulador?silencio para escribirle como si fueras del público.
Necesitas Python 3.10 o más nuevo y `ffmpeg` en el sistema (para el pitido de las groserías).

```
almanach/
├── .env            ← GROQ_API_KEY (obligatoria), GEMINI_API_KEY y OPENROUTER_API_KEY (opcionales)
├── live/           ← radio-live-almanach (catálogo de regalos)
└── anfitriona/     ← este repo
```

<details>
<summary><b>Contenido</b></summary>

- [Elenco](#elenco)
- [Probar sin estar en vivo](#probar-sin-estar-en-vivo)
- [Alma Parche (sin filtro)](#alma-parche-sin-filtro)
- [Siempre contesta](#siempre-contesta)
- [En vivo](#en-vivo)
- [Archivos](#archivos)
- [Clips](#clips)
- [Cómo decide a quién contestar](#cómo-decide-a-quién-contestar)
- [Personalidades](#personalidades)
- [Normas de TikTok y mensajes inapropiados](#normas-de-tiktok-y-mensajes-inapropiados)
- [Medidas](#medidas-1-dic-2026)

</details>

**Diseño:** [RFC-001, motor de lives](docs/specs/arch-001-motor-lives-interactivos.md) ·
[RFC-002, anfitriona IA](docs/specs/feat-002-anfitriona-ia.md) ([plan](docs/specs/plan-002-anfitriona-ia.md)) ·
[RFC-003, elenco](docs/specs/feat-003-elenco-personajes.md) ([plan](docs/specs/plan-003-elenco-personajes.md))

---

## Elenco

Hay tres personajes. Cada uno tiene su cara, sus clips y su voz en `elenco/<id>/`, y una personalidad predeterminada:

| Personaje | Aspecto | Personalidad | Voz | En el chat |
|---|---|---|---|---|
| **Alma** | Holograma (`estilo: holograma`) | `alma` (cálida) | Salomé (colombiana) +5 % | `!alma` |
| **Celeste** | Chica real de 25 años (`estilo: real`) | `coqueta`: extremadamente coqueta, dulce y carismática, con normas de TikTok (con `coqueta-acida` se le suma el sarcasmo) | Camila +5 % | `!celeste` |
| **Don Aurelio** | Viejo real de 75 años (`estilo: real`) | `cascarrabias`: 🔞 sin filtro, grosero y malhablado | Gonzalo −12 %, −15 Hz | `!aurelio` |

- **Personaje y personalidad se cambian por separado, en pleno live.** Al poner un personaje se pone su personalidad predeterminada; después puedes cambiarla por cualquier otra.
- **Quién cambia de personaje:** el panel (🎭 o «Poner al aire») y el público, escribiendo `!celeste`, `!aurelio` o `!alma` en el chat. `!aurelio ¿qué opina del reguetón?` lo pone al aire y le pregunta eso. El chat puede cambiar como mucho uno cada `cambio_chat_cada` segundos (60). Con «🗳 El chat elige» apagado, solo cambia el panel.
- **Cómo se ve el cambio:** sale el clip de despedida del que estaba, entra el de aparición del nuevo (unos 16 s) y se presenta con su voz. Lo que se estaba pensando para el anterior se descarta.
- **Abajo en el overlay** sale el elenco pequeñito, con la foto (`mini.jpg`), el nombre y el comando de cada uno; el que está al aire va resaltado en dorado.
- **Voz:** cada uno la guarda en su `personaje.json` (`voz`, `velocidad`, `tono`). Se cambia en el panel, con un botón «▶ Probar» que suena solo en el panel, o en http://localhost:8766/voces.
- **Memoria:** es una sola. Lo que alguien le contó a Alma lo sabe también Don Aurelio.
- **Se conocen entre ellos:** cada `personaje.json` trae un `resumen` (cómo lo ven los demás) y `relaciones` (qué piensa de cada compañero). Alma quiere a Celeste como a una hermana menor y le tiene paciencia a Don Aurelio; Celeste adora a Alma (le reclama en broma que le roba el público) y le coquetea a Don Aurelio para sacarle una sonrisa; él dice que Alma es «un bombillo con pestañas» y Celeste «una lambona», aunque en el fondo las quiere. Al entrar al live, el nuevo suelta una pulla sobre el que se fue.
- **Cosas de actualidad** (quién es presidente hoy, noticias, resultados, eventos de una fecha): `ACTUALIDAD` en el código las detecta y el personaje dice con su estilo que no está al día, porque los modelos traen datos viejos («el presidente es Iván Duque»).
- **Repeticiones:** `sin_frases_repetidas` quita las frases que ya dijo en sus últimas 3 respuestas y el arranque de siempre («¡Ave María, Hamilton!», «¡Ay, mi vida…»). Los apodos repetidos («corazón», «mi rey») se quitan solo cuando van entre comas.
- **Sin filtro** ya no es una sola personalidad: es la lista `personalidades_sin_filtro` de `config.json` (Parche y Cascarrabias). Se marca o desmarca con «🔞 Sin filtro» en el editor de personalidades. Con 🔇 Pitar groserías prendido, las groserías de Don Aurelio se tapan con un pitido.

`personaje.json`:

```json
{
  "nombre": "Don Aurelio",
  "ficha": "Eres un personaje de inteligencia artificial… con aspecto de viejo colombiano de 75 años… Hablas en masculino.",
  "resumen": "viejo cascarrabias de 75 años, grosero y sin filtro",
  "relaciones": {"alma": "La muchacha de luz. Dices que parece un bombillo con pestañas…", "celeste": "La coqueta…"},
  "genero": "m",
  "voz": "es-CO-GonzaloNeural", "velocidad": "-12%", "tono": "-15Hz",
  "estilo": "real",
  "personalidad": "cascarrabias",
  "comandos": ["aurelio", "donaurelio", "abuelo"]
}
```

El prompt de sistema es `Te llamas {nombre}. {ficha}` + sus compañeros (`resumen` y lo que piensa de cada uno) + la personalidad + las reglas. En las personalidades, `{nombre}` se cambia por el nombre del personaje al aire, y en las que se escribieron para Alma también «Alma». Si una personalidad dice que es un holograma (Ácida, Parche), manda la ficha del personaje.

Para un personaje nuevo: crea `elenco/<id>/` con `personaje.json`, `ref.jpg`, `mini.jpg` (la cara, cuadrada) y `clips/` con los mismos nombres de clip que Alma, y reinicia el bot.

## Probar sin estar en vivo

```bash
.venv/bin/python anfitriona.py --simular
```

Abre http://localhost:8766/simulador. A la izquierda está lo que se transmite. A la derecha puedes:
- escribir como si fueras alguien del público (cambia el usuario para ser otra persona),
- mandar regalos,
- probar una ráfaga de 10 mensajes.

Para mirar sin oír la voz, abre http://localhost:8766/simulador?silencio.

## Alma Parche (sin filtro)

`personalidades/parche.md` es la personalidad sin filtro. Se elige en el panel (🎭, sale como «Alma Parche 🔞 sin filtro»)
o en el simulador, también en pleno live, y vale desde la siguiente respuesta. `--parche` arranca con ella sin
cambiar la que queda guardada:

```bash
.venv/bin/python anfitriona.py --simular --parche
```

Mientras habla como Parche (`personaje_parche`):
- No aplican las normas de TikTok, el filtro de groserías y temas, ni la esquiva de política. Solo se cuida la autolesión,
  y los enlaces y teléfonos del chat se siguen ignorando.
- Contesta primero con `modelos_parche`, en orden:
  - `openrouter/cognitivecomputations/dolphin-mistral-24b-venice-edition`: Dolphin, hecho para no negarse a nada. Necesita
    `OPENROUTER_API_KEY` en `../.env` y saldo en OpenRouter: más o menos un dólar por cada mil respuestas.
  - `qwen/qwen3.8-27b` en Groq: gratis y más suelto que gpt-oss, pero a veces se niega.
- Las reglas traen 4 frases de ejemplo para calibrar el tono, y `temperatura_parche` (0.7) la hace menos predecible. Con Dolphin, 1.0 ya dice
  incoherencias y mezcla idiomas, y 0.5 copia los ejemplos tal cual.
- Las respuestas se cortan en la última frase completa antes de `max_caracteres_parche` (200, unos 7 s de voz):
  Dolphin no respeta el límite de frases. Un chiste pedido no se corta antes del remate.
- Con cada mensaje se le ofrecen 3 chistes de la casa para que no se invente chistes de «¿Qué le dijo…?» sin remate.

**🔇 Pitar groserías** (arriba en el panel, se prende y se apaga al instante): con cualquier personalidad, cada
grosería de `GROSERIAS` (y de `bloqueadas`) se tapa con un pitido en la voz y sale con asteriscos en los subtítulos y en
la burbuja del comentario («g*******»). El resto de la frase suena normal. Usa los tiempos de cada palabra que da
edge-tts y ffmpeg; si ffmpeg falla, el audio sale sin pitar y la consola dice `✗ pitido`.

**En TikTok:** las groserías pesadas y el doble sentido sexual van contra las normas de la comunidad, y la cuenta ya tiene límites. Con Parche al aire, limita
el live a mayores de 18 en la configuración de TikTok y vigila el panel.

**Modelo local (Ollama):** con `"ollama/<modelo>"` en `modelos_parche` contesta en este PC. Se probó `dolphin3:8b` (con
`ollama/Modelfile-parche`, que le da 8.192 tokens de contexto): sin GPU lee unos 7 tokens/s y escribe unos 4, así que
cada respuesta tardaba más de 6 minutos. No sirve en este equipo y se borró.

Groq gratis deja unos 8.000 tokens por minuto por modelo. Toda la personalidad viaja en cada respuesta, así que entre más larga, menos respuestas por minuto: `parche.md` gasta unos 4.000.

## Siempre contesta

Con cualquier personalidad, si un modelo falla o se agota, sigue con el siguiente:
1. `modelos_parche`, solo con Parche;
2. `modelos` en Groq;
3. Gemini, si hay `GEMINI_API_KEY`;
4. `modelos_respaldo`: modelos gratis de OpenRouter (unas 50 respuestas al día, y a veces saturados).

Si no contesta ninguno, a un comentario le dice una frase fija de `SIN_CEREBRO` («se me trabó el cerebro, repítamelo») y a
un regalo le da las gracias. En el panel sale «⚠️ Ningún modelo contestó».

## En vivo

```bash
.venv/bin/python anfitriona.py @usuario          # el overlay en OBS: http://localhost:8766/ (1080×1920)
.venv/bin/python anfitriona.py @usuario --red    # para transmitir desde el celular por el Wi-Fi
```

El panel (http://localhost:8766/admin) sirve para:
- pausarla, callarla o decir algo con su voz,
- despedirse: dice adiós, se deshace en partículas y queda en pausa,
- silenciar a alguien o borrar lo que recuerda de una persona,
- cambiar la voz y los tiempos,
- poner al aire a otro personaje del elenco, cambiarle la voz y dejar o no que el chat elija,
- editar las personalidades y marcar cuáles van sin filtro.

## Archivos

| Ruta | Qué es |
|---|---|
| `anfitriona.py` | El bot: chat de TikTok → cola de turnos → cerebro (Groq) → voz (edge-tts) → overlay |
| `personalidades/*.md` | Las formas de hablar, para cualquier personaje: `alma.md` (cálida), `acida.md` (sarcástica, humor negro), `parche.md` (sin filtro), `coqueta.md` y `coqueta-acida.md` (Celeste) y `cascarrabias.md` (Don Aurelio, sin filtro). La primera línea `# Nombre` es su nombre. Se eligen, editan y crean desde el panel; `config.json` → `personalidad` dice cuál usa |
| `elenco/<id>/` | Cada personaje: `personaje.json`, `ref.jpg`, `mini.jpg` (la foto de la barra de abajo), `clips/` y `prompts-veo.md`. `config.json` → `personaje` dice cuál está al aire |
| `iniciativas.json` | Datos curiosos **verificados** que cuenta cuando nadie escribe. El modelo inventa datos si se le deja, así que solo cuenta estos |
| `config.json` | Puerto, voz, modelos, tiempos, palabras bloqueadas extra |
| `estado.db` | Memoria (SQLite): personas, mensajes y lives. En el chat, `!olvidame` borra a quien lo escribe. No va a git |
| `avatar/` | El avatar SVG viejo de Alma (las descargas originales de Veo no van a git) |
| `overlay/` | `index.html` (lo que se transmite), `simulador.html`, `admin.html` |
| `audio/` | Las últimas 30 respuestas en mp3. Se vacía al arrancar. No va a git |
| `muestras-voz/` | Muestras de las voces de edge-tts para elegir |
| `docs/` | Las specs (RFC y planes) y las imágenes de este README |
| `requirements.txt` | Las dependencias de Python |

Las claves van en `../.env`: `GROQ_API_KEY` es obligatoria y `GEMINI_API_KEY` es un respaldo opcional. Los regalos (catálogo e imágenes) se leen de `../live/`.

## Clips

Los clips `reposo` y `hablando-N` se repiten en bucle. Los demás se ven una vez y vuelven solos a reposo.

**Mientras suena la voz siempre se ve un clip de hablar**, para que la boca, la voz y los subtítulos vayan juntos. Las emociones son reacciones sin voz que salen antes de hablar: el cerebro decide la emoción en menos de 1 s y Alma reacciona mientras se genera la voz (2–3 s). Después pasa al clip de hablar.

| Clip | Cuándo sale |
|---|---|
| `reposo` | Callada |
| `hablando-1`, `hablando-2`, `hablando-3`, `hablando-risa`, `hablando-empatica` (y más `hablando-*` si los agregas) | Siempre que suena la voz. Con una respuesta triste usa `hablando-empatica` y con `carcajada`, `hablando-risa`; si no, uno al azar. `hablando-risa` solo entra al azar con respuestas `feliz` o `burlona` |
| `pensando` | Cuando le hacen una pregunta, mientras piensa |
| `feliz`, `sorprendida`, `burlona`, `carcajada` | Reacción antes de hablar, si su respuesta trae esa emoción |
| `agradecida` | Al llegar un regalo (si no está hablando) y antes de agradecerlo |
| `celebracion`, `glitch`, `glitch-2` | Al llegar un regalo grande (desde 99 monedas, se cambia en el panel), uno al azar |
| `aparicion` | Al abrir el overlay y al reanudarla después de una despedida |
| `despedida` | Con el botón «Despedirse» del panel. Queda en negro |

Celeste y Don Aurelio tienen `reposo`, `hablando-1` a `hablando-3`, `feliz`, `pensando`, `agradecida`, `aparicion` y `despedida`. Si a un personaje le falta un clip, se queda en reposo o hablando; si le falta reposo, se ve su `ref.jpg` quieto.

Para agregar un clip, cópialo a `elenco/<id>/clips/` con su nombre:

```bash
ffmpeg -i original.mp4 -an -c:v copy -movflags +faststart elenco/celeste/clips/sorprendida.mp4
```

El overlay lo toma solo.

## Cómo decide a quién contestar

Contesta una respuesta a la vez, en este orden:
1. regalos,
2. mensajes que la nombran o preguntan algo,
3. gente nueva en el live o que vuelve,
4. el resto.

Además:
- Varios mensajes seguidos de una misma persona se contestan juntos.
- Un «hola» repetido por varios se contesta una vez.
- Lo que lleva más de 45 s esperando se descarta.
- Si hay 3 o más mensajes en cola, contesta en una sola frase.
- Tras 25 s sin chat, saca tema. Alterna un dato de `iniciativas.json` y una pregunta al público.

## Personalidades

| Archivo | Cómo habla |
|---|---|
| `personalidades/alma.md` | **Alma**: cálida, curiosa, juguetona, con sarcasmo amable |
| `personalidades/coqueta.md` | **Coqueta** (Celeste): extremadamente coqueta, dulce y carismática, sin burlas; siempre da la respuesta real. Coqueteo de piropo, nada sexual, con normas de TikTok |
| `personalidades/coqueta-acida.md` | **Coqueta Ácida**: la misma coquetería, con sarcasmo y un pellizco en cada piropo. Se le pone a Celeste desde el panel (🗣) y en el overlay sale «MODO COQUETA ÁCIDA» |
| `personalidades/cascarrabias.md` | **Cascarrabias** (Don Aurelio): viejo grosero, sin filtro, con exclamaciones de abuelo paisa y del altiplano, quejas de «en mis tiempos» y un repertorio de 20 quejas y chistes |
| `personalidades/acida.md` | **Alma Ácida**: sarcástica, satírica, humor negro y groserías suaves. Atrevida en el tono pero nada sexual, y siempre da la respuesta real. En el overlay sale «MODO ÁCIDA» bajo el nombre |

Se cambian en pleno live desde el panel (🗣 arriba) o desde el simulador, y valen desde la siguiente respuesta. En el panel, «＋ Crear» hace una nueva a partir de `alma.md`, con sus normas de TikTok, para que solo cambies la forma de ser. La voz y los clips son los del personaje al aire; la memoria de la gente es la misma para todos.

## Normas de TikTok y mensajes inapropiados

Cada personalidad trae su sección «Normas de TikTok» en `personalidades/*.md`. Las reglas fijas, como el formato o que no invente recuerdos, están en `REGLAS`, dentro de `anfitriona.py`.

Los mensajes con palabras vetadas (temas sexuales, groserías, drogas o autolesión, según `TEMAS_VETADOS`) se tratan así:
- No se muestran ni se repiten. En pantalla la burbuja dice «🙊 mensaje oculto».
- Alma le contesta **una vez** con sarcasmo juguetón hacia la pregunta, nunca hacia la persona, sin entrar al tema, y cambia de tema. Si la persona insiste, no recibe más atención.
- Con 3 mensajes así en 10 min, la persona queda silenciada sola. Se le quita el silencio desde el panel.
- **Autolesión:** nunca hay sarcasmo. Responde en serio y con cariño, y recomienda hablar con alguien de confianza o con una línea de ayuda. No da números de teléfono, porque el modelo los inventa.
- Los enlaces y los teléfonos que escriban en el chat se ignoran en silencio.

Las preguntas que pasan el filtro pero no puede contestar (consejos médicos, cosas que no sabe) las esquiva con humor, según su personalidad.

**Política:** se esquiva siempre, también en modo ácido. Si el mensaje toca política (`POLITICA` en el código) y su respuesta opina igual, se cambia por una esquiva fija («soy un personaje de IA, ni cédula tengo para votar»).

**Cifras que nadie pidió:** si alguien no preguntó por un dato, se quitan las frases con números de su respuesta, porque el modelo suele inventarlas.

Cuando saca tema sola y su respuesta trae cifras que no estaban en el dato del banco, se dice el dato tal cual. Si era una pregunta al público, la cambia por una pregunta fija de `PREGUNTAS_SEGURAS`.

## Medidas (1 dic 2026)

- **Cerebro:** Groq `gpt-oss-120b` tarda 0,5–0,9 s; si falla, usa `gpt-oss-20b`. `qwen3.8-27b` quedó descartado porque inventaba datos.
- **Voz:** edge-tts `es-CO-SalomeNeural` tarda 2–3,5 s en generar la respuesta completa.
- **Total:** de 2,5 a 4,5 s entre el comentario y la voz. Mientras tanto se ve la burbuja con el comentario y el clip de pensando.

Las muestras de voces están en `muestras-voz/`. En http://localhost:8766/voces se oyen las 25 voces femeninas y las 25 masculinas (una por país más las multilingües), y la que elijas se le pone con un clic al personaje que está al aire.

## Licencia

El código está bajo la [licencia MIT](LICENSE).

Hecho para [Project Almanach](https://www.tiktok.com/@projectalmanach) 🦉
