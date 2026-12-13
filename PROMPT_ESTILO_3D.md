# Prompt maestro — Shorts narrados “mundo 3D + monitos 2D” (réplica 1 a 1, solo código)

> Basado en el análisis de 4 referencias (≈1 fotograma cada 2 s + transcripción con Whisper):
> *The Prisoner Who Tunneled Into a Bank* (55 s) · *The Job Nobody Wants in Japan* (60 s) ·
> *Why Cashiers Keep Winning The Lottery* (58 s) · *Your Brain's Secret Idea Zone* (39 s).
> Todo debe generarse **por código** (Three.js / WebGL, render offline a MP4). Nada de IA de video ni assets dibujados a mano.

---

## 0. Datos técnicos medidos

| Parámetro | Valor |
|---|---|
| Formato | **Vertical 9:16, 1080×1920**, ~30 fps |
| Duración | **39–60 s** (objetivo 50–58 s) |
| Narración | Una sola voz masculina, inglés/español conversacional, ritmo rápido (~170–185 ppm), sin pausas largas |
| Cortes duros | **Casi ninguno** (detector de escena: 0–1 por video). Todo se encadena con **movimientos de cámara continuos, match-cuts y transiciones por desplazamiento/zoom**: se siente como un plano-secuencia |
| Cambio de “plano” percibido | cada **1.5–3 s** (cada frase o media frase = nueva posición de cámara) |
| Subtítulos | **Palabra a palabra / 1–3 palabras**, centrados en el tercio medio-bajo (≈ y = 70 % de la altura) |

---

## 1. Fórmula del guion (idéntica en los 4 videos)

1. **Gancho paradójico (0–4 s)** — una frase que contradice la lógica:
   - “Cavó un túnel bajo su celda… pero no llevaba a la libertad.”
   - “Es imposible que te despidan en Japón, pero las empresas encontraron algo peor.”
   - “Escaneó un boleto, vio que ganaba un millón y dijo: lo siento, no ganó.”
   - “Si te duermes sosteniendo dos bolas de acero, podrías despertar siendo un genio.”
2. **Pregunta / objeción del espectador (4–10 s)** — “¿Pero por qué?”, “Suena a la peor siesta del mundo.” El narrador anticipa la duda.
3. **Narración en 2ª o 3ª persona, presente, con detalles concretos y cómicos** (feet up scrolling, fotos familiares de otro en tu escritorio, “already bought a boat, a mansion and a whole new set of friends… at least in his head”). Una mini-línea de diálogo de un personaje secundario por video (“Congrats, you're the first guy to ever break back in.” / “Clean.” / “Wow, congratulations! Just wait right here.”).
4. **Escalada con marcadores temporales**: “Then, one morning…”, “Every Friday…”, “Five minutes go by, then ten…”, “The next night…”.
5. **Giro / revelación con la frase fija “You see,” / “Verás,”** en el último 25 % (41 s de 55, 49 s de 60, 43 s de 58, 3 s y 23 s en el de 39). Explica el mecanismo real (sistema, ley, estafa, ciencia).
6. **Remate seco de una línea**, sin despedida, sin “suscríbete”: “Because nobody can do nothing forever.” / “…so you wake up holding the idea instead of the balls.” El video termina justo al acabar la frase (loop natural).

Reglas de escritura: frases cortas encadenadas con “and/so/then/until/except”, cero tecnicismos, números concretos ($4,850, 3 años, dos horas, cinco minutos), humor deadpan, el protagonista es siempre un “tipo común” que cree estar ganando.

---

## 2. Dirección de arte

### 2.1 Mundo (100 % 3D)
- Escenarios 3D completos y **ricos en props**: celda con literas y lavamanos, bóveda de banco con puerta circular dorada y pistones, calle de pueblo americano con iglesia y torre de agua, oficina japonesa open-space con cubículos rojos, cuarto “Career Development Room” de azulejo verde, tienda con pared de boletos de colores, oficina de lotería “STATE LOTTERY · PRIZE CLAIMS”, cuarto oscuro con bombilla y alfombra de anillos concéntricos.
- **Materiales**: PBR estilizado, texturas procedurales simples (ladrillo, azulejo, madera, asfalto, terrazo). Colores saturados pero no neón.
- **Contorno**: los objetos 3D llevan **outline negro tipo tinta** (inverted-hull o pase de bordes por normales/profundidad, 2–4 px) — más fuerte en Japón/Lotería, sutil en Prisión.
- **Iluminación cinematográfica**: un key light duro con sombras nítidas (rayos de sol por ventana, cono de bombilla), relleno de cielo azulado, **god rays/volumétrica** en ventanas, bloom suave en luces, viñeta.
- **Profundidad de campo** muy marcada en planos cercanos (fondo bokeh), estilo miniatura.
- **Paletas por escena** (cambiar de temperatura al cambiar de acto):
  - Día interior: cremas, verde menta, azul cobalto en suelos.
  - Noche/drama: azul-índigo profundo + puntos cálidos naranja (lámpara, agujero brillante).
  - Fantasía/sueño: magenta-violeta con luna gigante.
  - Revelación: luz cálida dorada sobre el “villano”.
- **Cortes transversales (cutaways)** de terreno: capas de tierra, grava, arena y tubería de ladrillo para mostrar el túnel; edificio de oficinas visto por fuera con ventanas como celdas de un diorama.

### 2.2 Personajes (2D dentro del 3D)
- **Monitos “stickman bean”**: torso en forma de frijol/gota (ancho abajo), cabeza circular blanca grande, **brazos y piernas de un solo trazo negro** con terminación redonda, sin manos ni pies dibujados (o pantuflas mínimas).
- Implementación: **planos billboard / sprites vectoriales** (SVG→CanvasTexture o shapes Three.js) con outline negro grueso (~6 px a 1080p), iluminados por la escena (MeshToon o shader que multiplica por la luz + rim light).
- Ropa = color plano del torso: naranja reo con botones, gris guardia con gorra y lentes de aviador espejados, traje azul marino + corbata roja (jefe japonés con pelo gris), polo rojo con gafete “KYLE”, chaleco amarillo y sombrero de pescador.
- **Caras intercambiables** (atlas de expresiones): ojos punto, ojos ^^ felices, ojos bien abiertos con pupila pequeña, dientes apretados en rejilla, gota de sudor, cejas inclinadas, lentes de sol, bigote. **Cambio de cara por palabra clave** (sin interpolación, corte de expresión).
- Pelo: casquete café con un **mechón/rulito** arriba (protagonista recurrente).
- Animación: brazos/piernas como curvas Bézier animadas por código (IK simple), *squash & stretch*, rebote al caminar, idle con respiración. Props sostenidos (pala, bolsa de $, lonchera de cuadros roja, celular, boleto) pegados al extremo del brazo.

### 2.3 Elementos gráficos diegéticos (en 3D, nunca como overlay plano)
Pantallas y papeles con texto legible que cuentan la historia: monitor CCTV “CAM 24 · CELL BLOCK C · REC”, rayos X “LANE 2 STAFF SCREENING · CURRENCY 97%”, app de banco “PAYROLL DEPOSIT +$4,850”, bandeja de entrada “Inbox (0) · No new mail”, calendario de pared “NOV FRI 11”, caja de breakers “HOPE / A/C / LUNCH / WI-FI / WORK / FRIENDS”, alarma “FIRE / LABOR LAW”, boleto “REEL BIG CASH”, lector de caja “WINNER! $1,000,000”, corcho con tarjetas y estambre rojo, gráfica “BRAIN WAVES: AWAKE / LIGHT SLEEP / ??? / DEEP SLEEP” como agua que se profundiza.

---

## 3. Dirección de cámara y montaje

- **Cámara siempre en movimiento** (nunca estática): dolly-in lento, push rápido hacia un objeto, órbita leve, *crane* descendente, travelling lateral. Easing `easeInOutCubic`; leve camera shake en impactos.
- **Una idea visual por frase** del guion; el cambio de cámara cae en la **palabra acentuada** (las que aparecen en subtítulos: “under”, “inside”, “the street”, “stares”, “nothing”).
- Encuadres recurrentes:
  1. **Gran angular a la altura del personaje** con el set detrás (establecimiento).
  2. **Close-up enorme de la cara** ocupando 60 % del cuadro para la reacción.
  3. **Insert macro** de un prop/pantalla (boleto, celular, calendario, plato con bola).
  4. **Corte transversal / diorama** (túnel bajo la calle, edificio de oficinas de noche).
  5. **POV** (las manos del personaje sosteniendo las bolas sobre el túnel de anillos).
  6. **Iris/viñeta circular** sobre fondo oscuro para el “momento de pensamiento” (cara del cajero en círculo).
- **Transiciones sin corte**: la cámara atraviesa un agujero (piso→túnel→bóveda), sale por una ventana hacia la fachada, hace whip-pan, o hace zoom a un objeto que se convierte en el siguiente set (match-cut por forma). Si hace falta corte, máx. 2–4 frames de *motion blur* direccional.
- **Elipsis temporales** con montaje visual: calendario que salta (APR MON 7 → APR MON 28), reloj de pared que avanza, luz que pasa de día a noche en la misma toma.
- Revelación final: la cámara se aleja y muestra el sistema completo (guardias con loncheras saliendo por la puerta, agente encubierto con placa, jefe frente a los breakers), con cambio de iluminación a cálida/dorada.

---

## 4. Subtítulos (réplica exacta)

- Fuente: **sans-serif bold redondeada** (Montserrat ExtraBold / Nunito Black), blanca, **contorno negro 6–8 px + sombra suave**, ~70 px de alto a 1080 ancho, minúsculas como se dicen (mantener puntuación: “the street.”, “it,”).
- **1–3 palabras a la vez**, sincronizadas por timestamp de palabra (Whisper word-level). Sin fondo, sin resaltado de color, sin animación de entrada (aparece/desaparece seco, a lo sumo pop 105 %→100 % en 3 frames).
- Posición fija: centro horizontal, ~70 % de altura, encima del personaje.

---

## 5. Sonido

- Voz al frente (-14 LUFS integrado), música de fondo **muy baja**, tipo lo-fi/pizzicato juguetón que cambia a suspenso en la revelación.
- SFX cartoon sincronizados a eventos: pala, clang metálico de bolas en platos, bip de escáner, ding de notificación, golpe de puerta, papeles, whoosh en cada movimiento de cámara rápido.

---

## 6. Prompt listo para usar (pegar a un agente de código)

```
Crea un Short vertical 1080x1920 a 30 fps, de 50–58 s, renderizado 100 % por código
con Three.js (render offline frame a frame a PNG y luego ffmpeg a MP4 H.264 + AAC).

HISTORIA: [TEMA]. Escribe el guion con esta estructura exacta:
 (1) gancho paradójico en 1 frase (0–4 s); (2) objeción del espectador ("¿Pero por qué?");
 (3) narración en presente, 2ª/3ª persona, detalles concretos y graciosos, 1 línea de diálogo
 de un personaje secundario; (4) escalada con "Luego, una mañana…", "Cada viernes…";
 (5) giro que empieza con "Verás," y revela el sistema oculto real; (6) remate de 1 línea, sin outro.
 130–170 palabras.

VOZ: TTS masculina natural, rápida. Obtén timestamps por palabra (Whisper word-level).

MUNDO 3D: sets completos con props detallados, PBR estilizado, texturas procedurales,
outline negro tipo tinta en todos los objetos, key light dura con sombras nítidas,
god rays por ventanas, bloom suave, DOF fuerte en close-ups, viñeta, grano ligero.
Una paleta por acto: día crema/menta/cobalto → noche índigo con acentos naranja →
revelación dorada. Incluye al menos un corte transversal (diorama) y un plano exterior.

PERSONAJES: monitos 2D tipo "frijol" (torso en gota con color de uniforme, cabeza circular
blanca, extremidades de un trazo negro con punta redonda, sin manos), como billboards
vectoriales con outline negro grueso, iluminados por la escena. Atlas de expresiones
(feliz ^^, sorpresa O_O, dientes apretados, sudor, lentes de sol, presumido) que
cambian en seco sobre palabras clave. Animación procedural: caminar con rebote, squash
& stretch, brazos Bézier sosteniendo props.

GRÁFICOS DIEGÉTICOS: todo texto informativo vive DENTRO del mundo 3D (pantallas,
calendarios, letreros, formularios, apps de celular, corcho con estambre rojo).

CÁMARA: nunca quieta. Un nuevo encuadre cada 1.5–3 s alineado con la palabra acentuada.
Mezcla: gran angular de establecimiento, close-up gigante de cara, insert macro de prop,
POV, diorama en corte, iris circular sobre negro. Encadena todo SIN cortes duros:
atravesar agujeros/ventanas, whip-pans con motion blur, zoom a objeto que se convierte en
el siguiente set. Elipsis con calendarios y relojes que avanzan. En la revelación,
pull-back que muestra el sistema completo y la luz vira a dorado.

SUBTÍTULOS: 1–3 palabras, Montserrat ExtraBold blanca, contorno negro 7 px + sombra,
~70 px, centrada a 70 % de altura, aparición seca sincronizada por palabra.

AUDIO: voz -14 LUFS, música lo-fi juguetona muy baja que pasa a suspenso en "Verás",
SFX cartoon en cada impacto y whoosh en cada movimiento rápido de cámara.

ENTREGA: shotlist con timestamps (frase → set → encuadre → movimiento → expresión → SFX),
código de escena por set, y MP4 final que termine exactamente al acabar la última palabra.
```

---

## 7. Shotlist de referencia (Prisión, para calibrar ritmo)

| t (s) | Frase | Plano |
|---|---|---|
| 0–2 | “He dug a tunnel **under**…” | Reo con pala y linterna frontal, ángulo bajo, rayo de sol cruzando la celda, agujero con escombros |
| 2–4 | “…didn't **lead** out to freedom” | Corte transversal: túnel bajo la calle, tubería de ladrillo, calle e iglesia arriba |
| 4–6 | “right **inside** the vault” | Reo asomando del piso con la tapa redonda en la cabeza, puerta de bóveda detrás, dientes apretados |
| 6–8 | “across **the street.**” | Plano aéreo del pueblo con el corte del túnel uniendo prisión y banco |
| 8–12 | “Even if he robs **it**… **tunnel**” | Bóveda: bolsa de $, carrito de fajos; luego plano general con el reo pequeño |
| 12–16 | “He **can't spend**… **first time**” | Comedor de presos jugando cartas; pasillo con guardias al fondo |
| 16–24 | “**every** bill… **all the cash**… **stares**” | Reo con lentes y cadena, sudando; vuelve a la bóveda; compañero de celda mira con taza |
| 24–30 | “**tucks** it… **next night**” | Reo en la litera con billetes; vuelve de noche, agujero brillando naranja |
| 30–40 | “**morning,**… **by bunk**… **nothing**” | Puertas de bloque se abren, guardia revisa celdas 23, 24; guardia con lonchera roja |
| 41–49 | “**You see,**… **figured**… **a shovel**… **count,**” | Sala CCTV con guardias y dona; reo sonriente; guardia pasa lista nocturna |
| 49–55 | “**out the** front gate… **for them**… **out.**” | Rayos X detectando “CURRENCY 97%”; guardias fuera con montón de loncheras; reo libre en traje con lluvia de hojas |
