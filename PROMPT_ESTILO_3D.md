# Prompt maestro: Shorts narrados "mundo 3D + monitos frijol" (réplica 1 a 1, solo código)

Análisis de 4 referencias, revisadas **segundo a segundo** (1 fotograma/s) y con las transiciones **cuadro a cuadro** (10 fps), más la transcripción con marcas de tiempo (Whisper):

| # | Video | Duración | Paleta dominante |
|---|---|---|---|
| A | *The Prisoner Who Tunneled Into a Bank* | 55.3 s | Día frío (blanco/azul cárcel) → noche índigo → día cálido calle |
| B | *The Job Nobody Wants in Japan* | 60.5 s | Blanco oficina + azul cobalto → verde menta → azul-violeta noche |
| C | *Why Cashiers Keep Winning The Lottery* | 57.8 s | Verde/madera tienda → magenta-violeta sueño → turquesa/amarillo oficina |
| D | *Your Brain's Secret Idea Zone* | 39.1 s | Sepia/marrón oscuro con bombilla → azul agua profunda → corcho cálido |

Todo se genera **por código** (Three.js/WebGL, render cuadro a cuadro y ffmpeg). Sin IA de video ni ilustraciones hechas a mano.

---

## 1. Especificaciones técnicas medidas

- **1080×1920 (9:16)**, ~30 fps, 39–61 s.
- **Ritmo de cambio de plano: ~1 plano cada 1.3–2.5 s** (A: ~30 planos en 55 s; B: ~32 en 60 s; C: ~30 en 58 s; D: ~22 en 39 s).
- **Transición estándar: disolvencia cruzada muy corta, de 3 a 4 cuadros (0.10–0.15 s)**. Se ve como un "fantasma" de un solo cuadro (A 12 s, A 26 s, B 9 s, B 17 s, B 21 s, B 33 s, B 36 s, C 32 s, D 31 s). Por eso el detector de escenas casi no encuentra cortes: **no hay cortes secos**, todo se funde rápido.
- **Dentro de cada plano la cámara nunca está quieta**: deriva o empuje lento (dolly-in del 3 al 8 %, o paneo de 2 a 5°), con *ease-in-out*.
- **Transiciones especiales** (1 o 2 por video, en momentos clave):
  - *Escala/espacio*: la cámara baja de la celda al hoyo y se funde con un corte transversal del subsuelo (A 2–3 s).
  - *Lanzamiento*: un asiento eyector sale por el techo; la cámara sigue la acción hacia arriba (B 1–2 s).
  - *Iris*: un círculo con viñeta negra sobre la cara para el "pensamiento" (C 12–13 s).
  - *Agua*: el personaje "se hunde" en una gráfica de capas de sueño y la textura de cáusticas pasa a su cara (D 24–28 s).
  - *Exterior*: de la ventana del cuarto a la fachada del edificio de noche, que funciona como diorama (B 36–39 s).
- **Final**: el último plano dura justo la última palabra y corta a negro. No hay pantalla final ni llamada a suscribirse.

---

## 2. Guion: estructura medida en los 4 videos

| Bloque | A (prisión) | B (Japón) | C (lotería) | D (cerebro) |
|---|---|---|---|---|
| **Gancho paradójico** | 0–7 s "Cavó un túnel… salió dentro de la bóveda del banco." | 0–4 s "Es imposible que te despidan en Japón, pero encontraron algo peor." | 0–9 s "Vio que ganaba un millón y dijo: lo siento, no ganó." | 0–4 s "Si te duermes con dos bolas de acero, podrías despertar genio." |
| **Objeción** | 7 s "¿Pero por qué?" + por qué no tiene sentido | 16 s "Espera, ¿me pagan por esto?" | — (la intriga es la acción misma) | 19 s "Suena a la peor siesta del mundo." |
| **Desarrollo con detalles cómicos** | Vuelve cada noche; compañero: "Felicidades, eres el primero que entra de vuelta." | Paraíso → miradas → bandeja vacía → fotos familiares de otro en tu escritorio | Rescata el boleto de la basura; "a medianoche ya se había comprado un barco… al menos en su cabeza" | Instrucciones paso a paso |
| **Escalada temporal** | "Then, one morning…" redada celda por celda | "Every Friday…", "Then, one Monday… he's gone." | "Five minutes go by, then ten…" | "Here's the weird part." |
| **Giro con "You see,"** | 41.6 s (75 %) | 49.1 s (81 %) | 43.6 s (75 %) | 3.8 s y "That's because" 23 s |
| **Remate** | "…half for him to collect the day he gets out." | "Because nobody can do nothing forever." | "…pretending to be regular customers." | "…holding the idea instead of the balls." |

**Reglas de escritura:**
- 130–180 palabras, ~3 palabras/s.
- Tiempo presente y frases encadenadas con *and / so / then / until / except*.
- Segunda persona ("Imagine your boss…") o tercera ("He…").
- Un solo personaje secundario dice **una línea textual** con remate deadpan.
- Números concretos (dos horas, tres años, $4,850, 1,000,000).
- **Cierre circular**: la última imagen devuelve al protagonista al inicio o lo convierte en el "otro":
  - B: termina solo, visto por la ventanilla de la misma puerta.
  - C: aparece un nuevo cajero "TRAINEE".
  - D: vuelve a la silla con la idea en la mano.

---

## 3. Personajes: hoja de modelo

**Construcción común:**
- Cuerpo **frijol/huevo** (más ancho abajo), **3D real** con sombreado suave, *rim light* y contorno negro de tinta de 5–7 px.
- **Cabeza esférica** separada del cuerpo por un cuello invisible, de 0.6–0.7 veces el ancho del cuerpo.
- **Extremidades**: tubos negros delgados (un solo trazo), punta redonda, sin manos ni pies; algunos llevan sandalias o zapatos sencillos.
- La **cara es una textura 2D** proyectada sobre la esfera: ojos de punto o círculo con pupila, cejas de trazo y boca de línea. Expresiones intercambiables:
  1. Neutral
  2. Presumido (ceja arriba, media sonrisa)
  3. Feliz ^^
  4. Sonrisa enorme con dientes en rejilla
  5. Terror O_O con rejilla de dientes
  6. Sudor
  7. Ojos entrecerrados
  8. Guiño
  9. Lentes de sol
- **El cambio de expresión es seco** (0 cuadros de interpolación) y coincide con una palabra.
- Pelo como casco 3D con mechón/rulito.

**Elenco observado:**

| Personaje | Diseño |
|---|---|
| Reo protagonista (A) | Uniforme naranja con botones, linterna frontal en cinta blanca, mechón café; luego lentes negros y cadena dorada; al salir, traje café |
| Compañero de celda (A) | Camiseta blanca sobre torso naranja, pelo negro corto, taza de café, mirada de párpado caído |
| Guardias (A) | Gris con cinturón, gorra azul marino con placa dorada, lentes de aviador espejados, bigote; lonchera roja a cuadros |
| Jefe japonés (B) | Traje azul marino, corbata roja, pelo gris peinado, ojos siempre cerrados ^^ con dientes en rejilla (sonrisa amenazante) |
| Empleado (B) | Camisa azul claro, gafete colgante, pelo negro de casco |
| "El tipo de la esquina" (B) | Suéter verde azulado, piel cálida, pies sobre el escritorio |
| Cajero Kyle (C) | Polo rojo, gafete "KYLE" y logo de pez, mechón café |
| Cliente/agente (C) | Overol amarillo, sombrero de pescador con señuelos, bigote; luego traje con placa |
| Empleada de lotería (C) | Pelo rizado, lentes, cadena de lentes dorada, lápiz en la oreja |
| Protagonista (D) | Suéter azul, piel durazno, pelo café de raya al lado |
| Edison (D) | Pelo gris, traje negro y moño, iluminación sepia |

---

## 4. Mundo 3D y estética

- **Sets completos y llenos de props narrativos**, modelados low/mid-poly con bordes biselados y **texturas procedurales** (ladrillo, azulejo, madera, terrazo con motas, asfalto, tierra en capas).
- **Contorno de tinta** en todo (inverted hull o detección de bordes por normales y profundidad).
  - B y C (más "cartoon"): contorno grueso y colores planos con degradado suave.
  - A (más "render"): iluminación más realista con oclusión ambiental y sombras suaves.
- **Iluminación:**
  - Luz principal dura con sombras nítidas (sol por ventanas, bombilla colgante, lámpara de pared).
  - Haces volumétricos visibles.
  - Bloom en fuentes de luz y en el **agujero del túnel, que brilla naranja como lava**.
  - Viñeta y degradado de color por esquina (por ejemplo, rosa arriba y azul abajo).
- **Profundidad de campo** fuerte en primeros planos (C 6–10 s: el cliente nítido, la cabeza del cajero desenfocada en primer plano).
- **Grano y textura de papel** suaves sobre todo el cuadro.
- **Texto diegético** (nunca superpuesto en plano), con la tipografía de cada sitio:
  - A: "CAM 24 · CELL BLOCK C · CELL 24 · 11/19/2026 02:47:14", "LANE 2 STAFF SCREENING", "X-RAY INSPECTION", "CURRENCY 97%", pala "D.O.C. GROUNDS", número de celda "23/24" pintado en el piso.
  - B: botón "FIRE EMPLOYEE", letrero "CAREER DEVELOPMENT ROOM" (pegado con cinta sobre "STORAGE"), bandeja "TO DO" con telaraña, impresora "OUT OF ORDER", app "PAYROLL DEPOSIT +$4,850", calendarios "APR MON 7 / NOV FRI 25 / APR MON 28", alarma "FIRE PULL DOWN" con candado "LABOR LAW", tablero de breakers "HOPE A/C LUNCH WI-FI WORK FRIENDS", cuadro "誠".
  - C: boleto "REEL BIG CASH · WIN UP TO $1,000,000", pantalla "WINNER! $1,000,000", "STATE LOTTERY PRIZE CLAIMS", "PLACE TICKET HERE", "PRIZE CLAIM FORM", "OUR WINNERS", gráfica de corcho "CLERKS vs EVERYONE ELSE", "GONE FISHIN'", "BAIT · GAS · ICE · LOTTO", barco "FINDERS KEEPERS".
  - D: "BRAIN WAVES / AWAKE / LIGHT SLEEP / ??? / DEEP SLEEP", "HYPNAGOGIA", tarjetas de corcho (KEY, BOOT, DUCK, GEAR, TRUCK, MAGNET, UMBRELLA, FISH) unidas con estambre rojo que forman "MAGNET CAR!!", "MENLO PARK LABORATORY", reloj-dial "A–L–D" (Awake/Light/Deep).

---

## 5. Gramática de cámara (frecuencia observada)

| Encuadre | Uso | Ejemplo |
|---|---|---|
| **Plano medio-general a la altura del pecho, gran angular 24–28 mm** | Establecer el set y la acción (≈35 %) | A celda 0 s, B oficina 5 s |
| **Primer plano gigante de cara** (la cabeza llena 50–70 % del cuadro, cámara un poco baja) | Reacción o línea de diálogo (≈20 %) | A compañero 24 s, B jefe 30–32 s, D 19–20 s |
| **Insert macro de prop/pantalla, cenital o 3/4** | Información diegética (≈20 %) | C boleto 1–2 s, B celular 18 s, A CCTV 42 s |
| **Corte transversal / diorama** | Explicar el espacio o el sistema (≈10 %) | A túnel 3, 6, 11, 47 s; B edificio 37–39 s; D capas de sueño 24–26 s |
| **Cenital (top-down)** | Ritmo visual, ver el sistema completo | B dos tumbados 20 s; C corcho y caja de boletos 44–53 s |
| **POV / sobre el hombro** | Meter al espectador | D manos con bolas 11 s; C sobre el hombro del cajero 6–10 s |
| **Iris o fondo abstracto** | Pensamiento o fantasía | C 12–13 s, C barco 17–21 s |

**Movimientos:**
- Dolly-in lento (el más común).
- Paneo horizontal que sigue al personaje.
- Grúa vertical (A 2 s: de la celda baja al hoyo).
- Zoom out para revelar el sistema (A 6 s: vista aérea con el túnel).
- Ligero "camera shake" con anillos de onda en impactos (D 16–17 s, D 34 s: semicírculos blancos que se expanden desde la bola que golpea el plato).

---

## 6. Recursos de animación recurrentes

- **Squash & stretch** al cavar o saltar (A 1.5–2 s: el reo se estira hacia arriba y cae al hoyo).
- **Visión de rayos X / alma azul**: el cuerpo se vuelve azul translúcido, muestra un cerebro rosa con un "interruptor" y una línea de nervio amarilla que se ilumina (D 12–18 s). Sirve para explicar procesos internos.
- **Ondas de sonido** como semicírculos blancos que se expanden (impactos).
- **Partículas**: billetes que vuelan, escombros del hoyo, hojas que caen (A final), confeti y fuegos artificiales (C 21 s), burbujas (D).
- **Elipsis con props**: hoja de calendario arrancada que cae (B 29 s), reloj de pared que avanza (B 9–13 s), el día que pasa de amanecer a noche.
- **Acumulación visual**: torre de loncheras (A 53 s), fotos de ganadores que suben en una gráfica de barras sobre el corcho (C 45–50 s).
- **Gag de apertura literal**: la primera frase se actúa de forma exagerada; por ejemplo, el botón "FIRE" lanza el asiento eyector, pero el empleado vuelve a caer en su silla (B 0–2 s).

---

## 7. Subtítulos (réplica exacta)

- **Sans-serif black/heavy** (Montserrat Black / Inter Black): blanca, contorno negro de ~6 px y sombra paralela suave de 2–3 px.
- Altura de x ≈ 55–60 px a 1080 de ancho.
- **Centrados en x, con la línea base al ~70 % de la altura** (y ≈ 1340 px). Posición fija durante todo el video.
- **1 a 2 palabras por pantalla** (a veces 3: "the next morning,"). Cada grupo dura lo que dura la palabra en el audio (marcas por palabra).
- Se respetan mayúsculas y puntuación del texto ("Congrats.", "the street.", "it,").
- Aparición y desaparición **secas**, sin animación ni resaltado de color.
- Algunos subtítulos quedan semitapados por props del set; no se evita la superposición.

---

## 8. Audio

- **Voz**: un solo narrador masculino americano, tono de anécdota entre amigos, rápido (~3 palabras/s), sin pausas entre frases (huecos de 0.2–0.5 s).
- Para la réplica: TTS natural, normalizado a -14 LUFS.
- **Música y efectos**: no los medí por separado en el análisis. Recomendación: un fondo musical muy bajo (-28 a -32 LUFS) y efectos cartoon en cada impacto visual (pala, *clang* de las bolas, bip del escáner, *whoosh* en las transiciones especiales).

---

## 9. Shotlists completas (segundo a segundo)

### A, *Prisoner Tunnel* (55 s)
| t | Narración | Plano / acción |
|---|---|---|
| 0–2 | He dug a tunnel under his prison cell | Celda blanca y azul, rayo de sol diagonal; reo con linterna frontal y pala, cara de esfuerzo → presumido; hoyo con escombros y cable naranja. Dolly-in, *squash* |
| 2–3 | yet it didn't | La cámara baja dentro del hoyo; disolvencia |
| 3–4 | lead out to freedom | Corte transversal del subsuelo: capas de tierra, grava, tubería de ladrillo; el reo arrastrándose diminuto |
| 4–6 | right inside the vault | Bóveda dorada circular; la tapa redonda del piso se levanta con el reo debajo; cara O_O → sonrisa enorme |
| 6–8 | of the bank across the street. But why? | Vista aérea del pueblo (iglesia, torre de agua) con corte del túnel uniendo prisión y banco |
| 8–10 | Even if he robs it, he's still locked | El reo carga una bolsa de $ junto a un carrito de fajos; plano abierto, reo pequeño ante la puerta |
| 10–13 | with a tunnel that only leads back to his cell | Plano general de la bóveda → aérea otra vez, la línea del túnel regresa |
| 13–15 | He can't spend a dime in prison | Comedor: tres reos juegan cartas con fichas en mesa redonda; el protagonista con lentes y cadena |
| 15–17 | the first time the guards search… every bill | Pasillo de celdas, guardias al fondo; el reo suda con lentes; litera llena de billetes |
| 18–21 | he grabs all the cash… crawls back | Bóveda: llena la bolsa con fajos; se mete al hoyo de cabeza |
| 21–25 | cellmate just stares… "Congrats…" | Celda de noche índigo; el reo sale del hoyo brillante con fajos en la cabeza; primer plano del compañero con taza |
| 26–29 | tucks it under his mattress… next night | Reo sentado en la litera metiendo billetes; sonrisa; de nuevo frente al hoyo brillante |
| 30–31 | Then, one morning | Primer plano del hoyo brillando como lava |
| 31–36 | guards storm the block… bunk by bunk | Puertas dobles se abren (polvo); pasillo de rejas verde menta, celda "23", guardia vieja voltea colchones |
| 36–40 | until they get to his… nothing. "Clean" | El reo sentado en una cubeta, tranquilo; el guardia de lentes espejados con lonchera de cuadros revisa: nada; guiño |
| 41–44 | You see, some prison guards figured out | Sala de CCTV: monitor "CAM 24" con el reo cavando; dos guardias, uno con dona |
| 44–46 | slipped a prisoner a shovel and skipped his bunk | Pala con moño rojo de regalo junto a la cama; guardia con tabla pasa lista de noche y se salta la celda |
| 47–49 | he'd do all the digging for them | Corte transversal: guardias caminando arriba, el reo cava abajo |
| 49–52 | every morning his cash rides out… lunchboxes | Revisión de rayos X "LANE 2": monitor "CURRENCY 97%", guardias pasan las loncheras sin problema |
| 53–55 | half for them, half for him… gets out | Afuera, calle soleada: guardias con torres de loncheras; el reo sale con traje café, brazos arriba, hojas cayendo |

### B, *Japan Job* (60 s)
| t | Narración | Plano / acción |
|---|---|---|
| 0–1 | It's impossible to get fired | Macro del botón rojo "FIRE EMPLOYEE"; un brazo-tubo lo presiona; empleado desenfocado al fondo |
| 1–2 | in Japan | Contrapicado: el asiento eyector sube por el techo y deja hueco; el empleado cae de vuelta a su silla entre humo, sudando |
| 2–4 | but companies found something way worse | El botón otra vez → jefe en su trono con cuadro "誠", sonrisa con dientes, sostiene la llave "STORAGE" |
| 5–7 | your boss walks you… to a tiny room | Oficina blanca con alfombra cobalto: el jefe abraza al empleado y lo lleva a la puerta con letrero "CAREER DEVELOPMENT ROOM" |
| 8–9 | no computer and no work | Escritorio vacío con siluetas de cinta amarilla donde iban las cosas, bandeja "TO DO" con telaraña |
| 9–10 | just a ticking clock | Disolvencia a un reloj de pared grande |
| 10–13 | a guy with his feet up scrolling | El tipo de verde con pies en el escritorio y el celular; rayo de sol amarillo; el empleado entra |
| 14–15 | your new job is nothing | El jefe en la puerta con caja de regalo; la abre: vacía |
| 16–17 | sit here until six | Calendario "APR MON 7"; el jefe se despide; el empleado de espaldas |
| 18–19 | Wait, I'm getting paid for this? | Celular sobre el escritorio "+$4,850"; primer plano del empleado con sonrisa enorme |
| 20–21 | at first it's paradise | Cenital: los dos tumbados con lentes de sol y bebidas |
| 21–24 | coworkers start staring… | Pasillo de cubículos: todos voltean con caras O_O |
| 24–25 | The emails stop | Celular "Inbox (0)", ícono de buzón con telaraña |
| 26–28 | someone else's family photos | Otro empleado ya en su escritorio con marco de fotos familiares |
| 29 | Every Friday | Hoja de calendario "NOV FRI 25" que se arranca y cae |
| 30–32 | boss pops his head… new role | El jefe asoma por la puerta, primerísimo plano con sonrisa ^^ |
| 33–35 | the guy… three years | El tipo de verde feliz, pies arriba; desgaste en el escritorio (dos hoyos de tacón) |
| 36–39 | happier than anyone… | Ventana iluminada → exterior nocturno del edificio-diorama; ventanas apagadas y oficinistas agotados; la única ventana cálida es la suya |
| 40–42 | kick your feet up right next to him | Los dos con pies arriba y bebidas con sombrillita |
| 43–47 | one Monday… he's gone… cleared | Calendario "APR MON 28"; el empleado entra; escritorio vacío con los dos hoyos de tacón; macro de los hoyos |
| 48–49 | nobody will tell you | Mira desde la puerta; puerta cerrada con el letrero |
| 49–51 | Japanese law makes it almost impossible | Cuarto oscuro azul con lámpara de pared; macro de la alarma "FIRE" con candado "LABOR LAW" |
| 52–55 | no law against making them miserable | El jefe junto al tablero de breakers; los va apagando (HOPE, FRIENDS…); gato de la suerte |
| 56–58 | take away your work and friends and wait | El jefe sonríe; de golpe, cara de terror O_O |
| 59–60 | nobody can do nothing forever. | Puerta del cuarto: por la ventanilla se ve al protagonista **solo**, ahora él con los pies arriba y ojos vacíos; fin |

### C, *Lottery Cashier* (58 s)
| t | Narración | Plano / acción |
|---|---|---|
| 0 | He scanned a customer's | Tienda de cebo: pared verde con boletos de colores, lámpara verde colgante; Kyle en la caja con el escáner |
| 1–2 | lottery ticket, had won | Macro cenital del boleto "REEL BIG CASH" bajo el haz del escáner |
| 3 | a million dollars | Pantalla "$1,000,000"; Kyle suda, ojos cerrados |
| 4–5 | sorry man, not a winner | Kyle con boca abierta → cara de póker |
| 6–9 | story of my life, and walks out | Sobre el hombro de Kyle: el cliente de sombrero de pescador, bigote, decepcionado; sale por la puerta |
| 10 | The second the door closes | La puerta de cristal se cierra con el cliente detrás |
| 11 | elbow deep in the trash can | Kyle de cabeza dentro del bote, solo se ven las piernas |
| 12–13 | fishing the ticket back out | Iris circular negro: cara de Kyle con el boleto → sonrisa malévola |
| 14–15 | tucking it into his wallet | Cenital: cartera con licencia "KYLE", mete el boleto |
| 16 | like it's been his all along | Kyle sonríe ^^ |
| 17–21 | by midnight… a boat, a mansion, friends | Fantasía magenta: luna gigante, castillo en un risco, el barco "FINDERS KEEPERS" con luces, amigos y fuegos artificiales |
| 22–23 | at least in his head. So the next morning | Recámara violeta, Kyle dormido sonriendo; despierta con el sol |
| 24–25 | drives two hours to the lottery office | Kyle en un jeep rojo con traje café, campo al amanecer |
| 26–31 | slides the ticket… "Congratulations! Just wait" | Ventanilla turquesa "STATE LOTTERY PRIZE CLAIMS": la señora sonríe, saluda y presiona discretamente el botón "SECURITY" |
| 32–35 | So he waits. Five minutes… ten | Sala de espera amarilla "OUR WINNERS" con pecera; Kyle sentado, cada vez más emocionado, brazos arriba |
| 36–40 | a door opens… the guy from the store… suit | Se abre la puerta del fondo: entra el pescador, ahora de traje y placa |
| 41–43 | followed by two police officers | Entran dos policías; la cara de Kyle pasa a O_O |
| 44 | in real life | Macro: un brazo clava en el corcho la foto "KYLE · LAKE RD" |
| 45–50 | clerks winning more than everyone else… suspicious | Corcho cenital: dos columnas de fotos, "CLERKS" (alta) vs "EVERYONE ELSE" (una sola foto) |
| 51–53 | printing winning tickets as bait | Caja verde "GONE FISHIN'" (caja de pesca) que se abre: llena de boletos "REEL BIG CASH" como señuelos |
| 54 | undercover agents | Sombrero con señuelos |
| 55 | into stores | Exterior nocturno de "BAIT · GAS · ICE · LOTTO", el agente entra con su caja |
| 56–57 | pretending to be regular customers. | Misma tienda del inicio: ahora atiende un cajero "TRAINEE" nuevo, y el agente de espaldas en primer plano (loop) |

### D, *Brain Idea Zone* (39 s)
| t | Narración | Plano / acción |
|---|---|---|
| 0–3 | If you fall asleep holding two steel balls… genius | Cuarto oscuro con bombilla única, alfombra de anillos concéntricos café/crema; el protagonista sentado con dos bolas de acero sobre dos platos; dolly-in a primer plano, sonrisa presumida |
| 4–9 | First, put two metal plates… a steel ball in each hand | Muestra los platos, se sienta, toma las bolas de los taburetes laterales |
| 10 | Then, you just let yourself | Primer plano, ojos entrecerrados |
| 11 | drift off | POV: las manos sosteniendo las bolas sobre la alfombra en espiral (efecto hipnótico) |
| 12 | here's the weird part | Plano medio, cabeza que cae; haz azul horizontal (escaneo) |
| 13–17 | hands go limp, balls smash… noise | **Rayos X**: cuerpo azul translúcido, cerebro rosa con interruptor; la mano suelta la bola → anillos de onda blancos |
| 18 | jolts you awake | La línea del nervio se ilumina en amarillo de la mano al cerebro; el interruptor se prende |
| 19–20 | worst nap ever | Primer plano, cara fastidiada |
| 21–23 | Thomas Edison… on purpose | Laboratorio sepia "MENLO PARK" con fonógrafo; Edison sentado con las bolas, guiño |
| 24–26 | right before deep sleep… halfway state | Gráfica submarina "BRAIN WAVES": el personaje se hunde de AWAKE a LIGHT SLEEP; zona "???" con objetos flotando |
| 27–28 | called hypnagogia | Primer plano con cáusticas de agua en la cara; ojos azules muy abiertos; texto "HYPNAGOGIA" |
| 29–31 | connecting ideas… | Corcho con tarjetas (key, boot, duck, gear, truck, magnet) unidas con estambre rojo → aparece "MAGNET CAR!!" |
| 31–34 | Normally you sink right past it… | Cuarto rojo con un **elevador** y dial "A–L–D": la puerta baja hacia "DEEP SLEEP"; el personaje dormido |
| 34–35 | the crash yanks you out | Anillos de onda; ojos O_O; el elevador se detiene en "HYPNAGOGIA" |
| 36–39 | wake up holding the idea instead of the balls. | De vuelta al cuarto de la bombilla: sonríe y levanta la tarjeta "MAGNET CAR!"; las bolas brillan en los platos; fin |

---

## 10. Prompt listo para pegar (agente de código)

```
OBJETIVO: Short vertical 1080x1920, 30 fps, 40–60 s, 100 % generado por código
(Three.js + render offline cuadro a cuadro → ffmpeg H.264/AAC). Réplica exacta del estilo
"mundo 3D + monitos frijol" descrito en PROMPT_ESTILO_3D.md.

1) GUION sobre [TEMA], 130–180 palabras, presente, frases encadenadas.
   Gancho paradójico (≤4 s) → objeción del espectador → desarrollo con detalles
   absurdos concretos + UNA línea de diálogo deadpan de un secundario → escalada con
   marcadores de tiempo ("Then, one morning…") → giro al 75–80 % que empieza con
   "You see," y revela el sistema oculto real → remate de una línea con cierre circular
   (el protagonista vuelve al inicio o se convierte en "el otro"). Sin outro.

2) VOZ: narrador masculino natural, ~3 palabras/s, -14 LUFS. Marcas de tiempo por palabra
   con Whisper. Esas marcas mandan TODO: cambios de plano, expresiones y subtítulos.

3) SHOTLIST: un plano cada 1.3–2.5 s, alineado al inicio de la palabra acentuada.
   Mezcla: 35 % plano medio gran angular, 20 % primer plano gigante de cara, 20 % insert
   macro de prop con texto diegético, 10 % corte transversal/diorama, más cenitales, POV
   e iris. Cada plano con movimiento lento (dolly-in 3–8 % o paneo 2–5°, ease-in-out).
   Transición estándar: disolvencia cruzada de 4 cuadros. 1–2 transiciones especiales
   (descender por un hoyo, salir por la ventana al exterior, hundirse en agua, iris).

4) PERSONAJES: cuerpo frijol 3D (más ancho abajo), contorno de tinta de 6 px, rim light;
   cabeza esférica con cara 2D en textura (atlas: neutral, presumido, ^^, dientes en
   rejilla, O_O, sudor, guiño, lentes de sol, ojos entrecerrados) con cambio SECO;
   extremidades de tubo negro con punta redonda, sin manos; pelo casco 3D con
   mechón. Ropa = color del torso + accesorios icónicos (gafete, gorra, corbata,
   sombrero). Animación procedural: squash & stretch, caminar con rebote, brazos Bézier.

5) MUNDO: sets 3D completos llenos de props; texturas procedurales; contorno de tinta;
   luz principal dura + haces volumétricos + bloom + viñeta + DOF en primeros planos +
   grano. Paleta por acto (día frío → noche índigo con acentos naranja → revelación
   cálida o fantasía magenta). Todo texto informativo vive dentro del mundo
   (pantallas, calendarios, letreros, apps, corcho con estambre rojo).

6) RECURSOS: rayos X (cuerpo azul translúcido con órganos/cerebro e interruptores),
   anillos de onda en impactos, partículas (billetes, escombros, hojas, confeti),
   elipsis con calendario arrancado o reloj, acumulaciones (torres de objetos, gráficas
   de fotos), gag literal de apertura.

7) SUBTÍTULOS: 1–2 palabras, Montserrat Black blanca, contorno negro de 6 px, sombra de 3 px,
   centrados con la línea base en y=1340, aparición seca, mayúsculas y puntuación
   del texto.

8) SALIDA: guion → shotlist (t, narración, set, encuadre, movimiento, expresión, props,
   SFX) → código por set y personaje → MP4 que corta a negro con la última palabra.
```
