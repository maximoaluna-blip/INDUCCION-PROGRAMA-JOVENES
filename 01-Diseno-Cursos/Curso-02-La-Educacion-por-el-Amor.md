# Diseño del Curso 2 — 💗 La Educación por el Amor

> **Quizzes reescritos el 13/12/2026 (ADR-162, regla ciega con Haiku; contentVersion 2026-12-13).** Las preguntas de este diseño pueden no coincidir con las publicadas: **vale el JSON** (`05-Generador-Cursos/borradores/`, ADR-073). Registro: `docs/mediciones/2026-12-13-reescritura-haiku/` en la raíz.

**Línea:** Programa de Jóvenes · **Nivel:** 1 (Fundamentación) · **Posición:** Curso 2 de 7 del Nivel 1.

> Brújula ética del Programa. Antes de aprender el Método (Curso 5) o aterrizarlo a Colombia (Curso 6), el dirigente recibe el "porqué" que Baden-Powell le dio al Movimiento en 1922: educar por el amor, no por el temor. Sin este curso, todo el Método es técnica sin alma.

---

## 1. Ficha del curso

| Campo | Valor |
|---|---|
| `courseId` | `educacion-por-el-amor` |
| Título | La Educación por el Amor |
| Subtítulo | La apuesta de Baden-Powell en Ginebra, 1922 |
| Icono | 💗 |
| Duración | ~33 min |
| Lecciones de contenido | 6 + intro + certificado |
| Audiencia primaria | Todo adulto que cursa el Nivel 1 de la Línea Programa de Jóvenes. |
| Cursos recomendados | Curso 1 — Bienvenida al Programa de Jóvenes (recomendado, no bloqueante). |
| Logro final | "Educador por el Amor" |

---

## 2. Objetivos del curso

Al completar este curso, el adulto:

1. **Sitúa** históricamente el informe de Baden-Powell en Ginebra (1 de agosto de 1922, 3er Congreso Internacional sobre Moral y Educación, Instituto Jean-Jacques Rousseau, antecedente de la Oficina Internacional de Educación de UNESCO).
2. **Distingue** las prácticas educativas "por el temor" de las prácticas "por el amor" tanto en el siglo XX como en su propia experiencia.
3. **Reconoce** los 4 objetivos de la instrucción que B-P propuso (carácter e inteligencia, habilidad manual, hábito de servir al prójimo, salud y vigor físico) como un antecedente que se parece a las 6 áreas de crecimiento de hoy (parecido, no filiación documentada: GLOSARIO §E).
4. **Identifica** las cuatro ideas que sostienen la educación por el amor (autoeducación voluntaria, fraternidad universal, deseo de conocer y servicio al prójimo) y cómo se ven en una reunión de hoy.
5. **Detecta** prácticas escolares o familiares contemporáneas que reproducen "la educación por el temor" sin notarlo.
6. **Formula** un compromiso de práctica pedagógica "por el amor" para su unidad o rol.

---

## 3. Hook pedagógico (la idea poderosa que sostiene el curso)

> **"La educación no consiste en introducir en el cerebro del niño una cierta dosis de conocimiento, sino en despertarle el deseo de conocer e indicarle el modo de estudiar." (B-P, Ginebra 1922)**

Este hook se enuncia en la lección 4 y atraviesa todo el curso. Su función es mostrar que el Movimiento Scout no nació como una propuesta de tiempo libre con uniforme, sino como una **alternativa pedagógica** a la educación militar y al castigo, fundada en una convicción ética: la del amor como motor del aprendizaje.

---

## 4. Estructura de lecciones

### 4.1 Mapa general

| # | Lección | Duración | Idea central | Logro al completar |
|---|---|---|---|---|
| 1 | 👋 Bienvenida | 3 min | Antes de aprender el Método, recibe la brújula que lo guía. | Listo para escuchar a B-P |
| 2 | 🕰️ Ginebra, 1 de agosto de 1922 | 5 min | El día que B-P propuso cambiar el temor por el amor. | Conozco el contexto |
| 3 | 😨 La educación por el temor (lo que B-P combatió) | 5 min | Castigo, recompensa, vanidad, competencia: lo viejo. | Veo el contraste |
| 4 | 💗 La educación por el amor (la apuesta de B-P) | 6 min | Autoeducación voluntaria, fraternidad universal, deseo de conocer y servicio: las cuatro ideas. | Entiendo la apuesta |
| 5 | 🎯 Los 4 objetivos de la instrucción | 5 min | Carácter, habilidad manual, servir al prójimo, salud: un antecedente que recuerda las 6 áreas. | Veo el parecido con las áreas |
| 6 | ✍️ Mi pedagogía: ¿por el temor o por el amor? | 3 min | Auto-revisión + un compromiso de práctica. | Educador por el Amor (final) |

**Total estimado: ~33 min**, dentro del rango óptimo del marco metodológico.

---

### 4.2 Lección 1 — 👋 Bienvenida (3 min, isIntro: true)

**Idea central:** Antes de aprender el Método (Curso 5), recibe la brújula que lo guía.

**Secciones (en orden):**

1. **`info-box`** — Tiempo estimado del curso (~33 min) y promesa concreta: _"Al final vas a saber qué dijo Baden-Powell en 1922 sobre cómo se educa, por qué fundó este Movimiento, y cómo eso se traduce en cómo conversas con un protagonista de programa el próximo sábado."_
2. **`paragraph`** — Saludo cálido. Mensaje: muchos dirigentes aprenden el Método y se vuelven técnicamente impecables pero pedagógicamente fríos. Este curso es la vacuna contra eso. Cierra con el puente al Mito 5 del Curso 1: _"En el Curso 1 desarmaste el mito de que 'esto se hace por amor y no necesita estructura'. Aquí verás que el amor de B-P es exigente: tiene método."_
3. **`heading` (nivel 3)** — _"Lo que vas a vivir en este curso"_
4. **`list`** — Las 5 ideas que verá:
    - El contexto histórico del informe de Ginebra 1922.
    - Qué es la "educación por el temor" que B-P combatió.
    - Qué es la "educación por el amor" que B-P propuso.
    - Los 4 objetivos de la instrucción y cómo se parecen a las 6 áreas de crecimiento de hoy.
    - Tu propia revisión pedagógica + un compromiso.
5. **`mission-box`** — Invitación: _"No te apures. Este curso te va a poner un espejo. Conviene tomarlo con honestidad: ¿cómo educo yo, en mi unidad, en mi familia, en mi trabajo? La respuesta importa."_

**Reflexión:** ninguna.
**Quiz:** ninguno.
**Logro al completar:** "Listo para escuchar a B-P".

---

### 4.3 Lección 2 — 🕰️ Ginebra, 1 de agosto de 1922 (5 min)

**Idea central:** El día que B-P propuso cambiar el temor por el amor.

**Secciones (en orden):**

1. **`info-box`** — Idea central de la lección.
2. **`paragraph`** — Apertura: _"El 1 de agosto de 1922, en Ginebra, Robert Baden-Powell —el militar inglés que 15 años antes había fundado el Movimiento Scout— se subió al estrado del 3er Congreso Internacional sobre Moral y Educación. Habló en el congreso que organizó el Instituto Jean-Jacques Rousseau (de estos congresos nació en 1925 la Oficina Internacional de Educación, hoy parte de la UNESCO). Tenía 65 años, había vivido la Primera Guerra Mundial, y vio cómo Europa estaba a punto de cometer el mismo error otra vez."_
3. **`heading` (nivel 3)** — _"Lo que estaba pasando en el mundo"_
4. **`timeline`** — Hitos del contexto:
    - **1907** — B-P organiza el campamento de la isla de Brownsea: nace el escultismo.
    - **1914–1918** — Primera Guerra Mundial. Millones de muertos. Europa entera de luto.
    - **1919–1922** — Europa sale de la guerra, pero el militarismo y las pedagogías autoritarias siguen muy vivos.
    - **1 de agosto de 1922** — B-P toma la palabra en Ginebra y propone cambiar el motor de la educación: el amor en lugar del temor.
5. **`heading` (nivel 3)** — _"Lo que B-P fue a decir"_
6. **`paragraph`** — _"Su informe se llamó **'La educación por el amor en sustitución de la educación por el temor'**. No fue a hablar de uniformes ni de campamentos —aunque los menciona—: fue a hablar de pedagogía. De cómo se educa a un joven sin convertirlo en un soldado dócil ni en un alumno que solo recibe lo que le dicen. Habló de **autoeducación voluntaria, fraternidad universal, deseo de conocer y servicio al prójimo**. Lo escucharon educadores de todo el mundo. La Organización Mundial del Movimiento Scout (OMMS) lo reeditó en 2007, en el año centenario del Movimiento, para que ningún dirigente lo olvide."_
7. **`policy-quote`** — Cita textual del comienzo del informe:
    - `text`: _"Los fuertes se servirán del miedo como un arma para aterrorizar a los débiles."_
    - `source`: "Baden-Powell, Ginebra 1922 (reedición OMMS 2007, p. 5)."
    - `label`: "📋 Ver las palabras exactas de B-P"
8. **`info-box`** — _"Este curso no es una biografía de B-P. Es una invitación a tomar en serio lo que dijo ese día — porque sigue siendo lo que sostiene al Movimiento."_

**Reflexión:** _"En tu propia formación escolar (primaria, secundaria), ¿qué pesó más: el miedo al castigo o el deseo de aprender? Escribe en 2–3 frases una experiencia concreta que te marcó (positiva o negativa)."_

**Quiz (3 preguntas, sincronizado con el JSON el 22/11/2026; el motor baraja las opciones):**

> **P1.** En una Manada los lobatos llegan puntuales porque el primer juego es su favorito y nadie quiere perdérselo; si alguien llega tarde, no pasa nada más. Un dirigente nuevo dice que eso es educar por el temor, porque «pierden algo si llegan tarde». ¿Qué le respondes?
>
> a) _Que tiene razón: perderse lo que les gusta es un castigo; mejor esperar a que lleguen todos._
> b) _Que no: aquí el motor es el deseo de jugar, no el miedo a una sanción que un adulto les impone._  ✅
> c) _Que no: mientras no haya gritos ni castigo físico, la puntualidad no tiene que ver con el temor._

> **P2.** Una jefa de Tropa presume: «Mi Tropa es la más disciplinada del Grupo: obedecen a la primera y nadie discute una orden». Con lo que la lección dice que B-P fue a decir en Ginebra, ¿qué le señalas?
>
> a) _Que su Tropa va bien: si obedecen sin gritos ni castigos, ya se están educando por el amor._
> b) _Que la meta es otra: B-P quería que el joven creciera por su propio interés, no porque se lo impongan._  ✅
> c) _Que la obediencia es buena si la sostiene con puntos y reconocimientos semanales a la mejor patrulla._

> **P3.** En una reunión de padres, un papá dice que el escultismo es «un club de campamento con disciplina militar, porque lo fundó un general». Con lo que viste del informe de 1922, ¿qué le respondes?
>
> a) _Que B-P llevó a un congreso de educadores una propuesta pedagógica: cambiar el miedo por el deseo de aprender._  ✅
> b) _Que tiene algo de razón: B-P propuso en Ginebra una disciplina militar más suave, adaptada a los niños._
> c) _Que B-P fue a Ginebra a mostrar sus campamentos y uniformes; la parte pedagógica la añadieron otros después._

**Logro:** "Conozco el contexto".

---

### 4.4 Lección 3 — 😨 La educación por el temor (lo que B-P combatió) (5 min)

**Idea central:** Castigo, recompensa, vanidad, competencia: lo viejo que sigue muy vivo.

**Secciones (en orden):**

1. **`info-box`** — Idea central de la lección.
2. **`paragraph`** — Apertura: _"Para entender lo que B-P proponía, hay que ver con claridad lo que combatía. La 'educación por el temor' no es solo dar palmetazos. Es un sistema. Y mucho de él sigue funcionando hoy, sin que nos demos cuenta."_
3. **`heading` (nivel 3)** — _"Los 4 motores de la educación por el temor"_
4. **`method-grid`** — 4 motores con icono y color (rojizo, gris):
    - 😨 **El castigo** — _"Si no cumples, te va mal."_ Físico (palmadas, ejercicios forzados) o simbólico (humillación pública, exclusión).
    - 🏆 **La recompensa** — _"Si cumples, te doy algo."_ Premios externos que sustituyen el sentido interno de hacer las cosas bien.
    - 👁️ **La vanidad** — _"Mira lo bueno que soy."_ Educar para que el otro quede impresionado, no para que el propio joven crezca.
    - ⚔️ **La competencia** — _"Tú contra ellos."_ Comparar permanentemente a un joven con otro, generar ganadores y perdedores donde todos podrían crecer.
5. **`paragraph`** — _"Cuando estos 4 motores manejan una unidad, una familia o un aula, los chicos aprenden a hacer lo correcto **mientras alguien los mira**. Aprenden a sobrevivir, no a crecer."_
5b. **`info-box`** — _"**¿Y las insignias?** Por sí solas no son la recompensa que criticó Baden-Powell. El reconocimiento —insignias incluidas— tiene sentido cuando ilumina avances reales, sin volverse presión ni etiqueta (*Modelo de Aplicación* 2026, p. 14). Se vuelven recompensa cuando el premio reemplaza la razón de hacerlo: «si cumples, te doy algo»."_
6. **`heading` (nivel 3)** — _"Lo que B-P le criticó al método antiguo"_
7. **`policy-quote`** — Cita de B-P:
    - `text`: _"El Método antiguo pecó por la base, porque desarrollaba en el alumno el miedo al castigo, el deseo de recompensa, la vanidad y el espíritu de competencia, en vez de desarrollar las necesidades inherentes al niño, de expansión y manifestación."_
    - `source`: "B-P, resumiendo al educador Edmundo Holmes — Ginebra 1922 (reedición OMMS 2007, p. 12)."
    - `label`: "📋 Ver la crítica de B-P"
8. **`heading` (nivel 3)** — _"Esto pasa todavía"_
9. **`list`** — 5 ejemplos contemporáneos para reconocer el patrón:
    - El dirigente que avergüenza al lobato que no se sabe la promesa frente a toda la Manada.
    - El maestro que cuelga la lista de notas para que cada alumno vea quién perdió.
    - El padre que dice _"si no sacas 5, no hay vacaciones"_.
    - La guía de patrulla que humilla al scout que llegó tarde.
    - El dirigente que solo se reúne con el protagonista para señalar lo que está mal.
10. **`info-box`** — _"Si reconociste alguna escena: bienvenido al club. Reconocerlo no te hace mala persona; no reconocerlo, sí te impide cambiar."_

**Reflexión:** _"¿Cuál de los 4 motores (castigo, recompensa, vanidad, competencia) se te cuela más en tu práctica como dirigente, maestro, padre o jefe? Describe el tipo de momento en que aparece (al corregir, antes de una actividad, en una ceremonia…) y la frase que sueles usar, sin nombres ni datos de nadie. Esta reflexión la puede leer el equipo de formación."_

**Quiz (3 preguntas, sincronizado con el JSON el 22/11/2026; el motor baraja las opciones):**

> **P1.** En la ceremonia de insignias, un jefe de Manada anuncia: «El lobato que más insignias gane este mes será el primero en escoger juego cada sábado». Con lo que dice la lección, ¿qué le propones?
>
> a) _Que quite esa regla y entregue cada insignia contando qué avance concreto reconoce en ese lobato._  ✅
> b) _Que cambie el premio por un aplauso de toda la Manada al que más insignias gane, sin privilegios de juego._
> c) _Que mantenga la regla y premie también al que menos tenga, para que ninguno se sienta por debajo._

> **P2.** Para el día de familias, una jefa de Tropa elige solo a los tres scouts que mejor tocan guitarra y les repite: «Que la Tropa se vea bien, que se note el trabajo de los jefes». ¿Qué motor de la educación por el temor está alimentando?
>
> a) _La recompensa: el aplauso de los papás será el premio externo que los mueve a ensayar._
> b) _La vanidad: les enseña a hacer las cosas para lucirse ante otros, no para crecer ellos._  ✅
> c) _La competencia: los pone a compararse con las otras unidades para quedar como la mejor._

> **P3.** En el campamento, la patrulla Halcones deja su rincón impecable los días que hay revisión con anotación de faltas, y desordenado los días que no la hay. Según la lección, ¿qué está mostrando?
>
> a) _Que a la patrulla le falta un sistema: con un turno fijo de revisión, el rincón quedaría ordenado._
> b) _Que a la patrulla la mueve la competencia: ordena para no quedar por debajo de las demás._
> c) _Que a la patrulla la mueve el miedo al castigo: cumple mientras alguien la mira, pero no está creciendo._  ✅

**Logro:** "Veo el contraste".

---

### 4.5 Lección 4 — 💗 La educación por el amor (la apuesta de B-P) (6 min)

**Idea central:** Autoeducación voluntaria, fraternidad universal, deseo de conocer y servicio: las cuatro ideas que sostienen la apuesta de B-P.

**Secciones (en orden):**

1. **`info-box`** — Idea central de la lección.
2. **`paragraph`** — Apertura: _"Si la educación por el temor se sostiene en el castigo, la recompensa, la vanidad y la competencia, ¿en qué se sostiene la educación por el amor? B-P no hizo una lista con ese nombre, pero su informe vuelve una y otra vez sobre cuatro ideas."_
2b. **`paragraph`** — Ancla concreta: _"Piensa en un lobato que, en una salida de la Manada, se pasa la tarde buscando huellas de animales y comparándolas con un dibujo sin que nadie se lo pida, y el sábado siguiente vuelve a buscarlas. Nadie le prometió un premio ni lo amenazó. Lo que lo mueve es lo que B-P puso en el centro."_
3. **`heading` (nivel 3)** — _"Las 4 ideas que sostienen la educación por el amor"_
4. **`method-grid`** — las 4 ideas con icono y color (cálidos, vivos):
    - 🤝 **Autoeducación voluntaria** — En palabras sencillas: el joven aprende porque quiere, no porque le obligan. La obligación produce obediencia; el deseo produce aprendizaje.
    - 🌍 **Fraternidad universal** — Somos hermanos más allá del país, la clase social o de si eres niño o niña. El Movimiento existe para tender puentes, no para construir muros.
    - 🔍 **Despertar el deseo de conocer** — No meterle ideas en la cabeza al niño, sino despertarle la curiosidad y mostrarle el camino. La pregunta vale más que la respuesta.
    - 🙋 **Servir al prójimo como hábito** — Hacer el bien a otros no como actividad ocasional sino como costumbre: el servicio es la columna vertebral del carácter. Por eso vuelve en la próxima lección como uno de los 4 objetivos de la instrucción. (La frase de Holmes, «aprender haciendo», queda para el cierre de la L6.)
5. **`policy-quote`** — Cita central de B-P:
    - `text`: _"La educación, tal como la entiendo, no consiste en introducir en el cerebro del niño una cierta dosis de conocimiento, sino en despertarle el deseo de conocer e indicarle el modo de estudiar."_
    - `source`: "Baden-Powell, Ginebra 1922 (reedición OMMS 2007, p. 8)."
    - `label`: "📋 Ver la cita central del informe"
5b. **`paragraph`** — El hook, visible fuera del plegable: _"Dicho en una línea, la apuesta entera de B-P cabe aquí: no se trata de llenarles la cabeza, sino de despertarles las ganas de aprender y mostrarles el camino."_
6. **`heading` (nivel 3)** — _"Esto cambia cómo planeas una reunión"_
7. **`paragraph`** — _"Una reunión 'por el temor' se construye con la pregunta '¿qué les voy a hacer hacer hoy?'. Una reunión 'por el amor' empieza con otra: '¿qué quieren ellos descubrir o construir hoy?'. Una se planifica para que los chicos cumplan. La otra, para que aprendan."_
8. **`heading` (nivel 3)** — _"La fraternidad universal, en la frase que dijo pocos días antes en París"_
9. **`policy-quote`** — Cita de B-P:
    - `text`: _"Una hermandad universal de servicio, una asociación de amistad que no se detiene más allá de las fronteras."_
    - `source`: "Baden-Powell, París, julio de 1922 — citado en la introducción de la reedición OMMS 2007, p. 3."
    - `label`: "📋 Ver la frase de París"
10. **`info-box`** — _"Cuando dos jóvenes scouts, uno colombiano y uno ucraniano, se reconocen hermanos sin haberse visto nunca, esto es lo que B-P estaba imaginando en 1922."_

**Reflexión:** _"Piensa en la última reunión que preparaste o viviste. ¿Arrancó con 'qué les voy a hacer hacer' o con 'qué quieren descubrir'? Elige una actividad concreta de esa reunión (sin nombrar a nadie) y escribe cómo la cambiarías con una de las 4 ideas."_

**Quiz (3 preguntas, sincronizado con el JSON el 22/11/2026; el motor baraja las opciones):**

> **P1.** Para planear «por el amor», una jefa de Tropa les pregunta a los scouts qué quieren hacer este mes. Todos piden solo fútbol. ¿Qué hace?
>
> a) _Acepta fútbol todo el mes: si la decisión es de ellos, cambiarla sería volver a imponerles algo._
> b) _Parte del fútbol y les propone retos —organizar un torneo, arbitrar, cuidar la cancha— que ellos ajustan._  ✅
> c) _Les explica que el fútbol no es una actividad scout y les presenta el plan del mes que ya traía armado._

> **P2.** Los scouts de una Tropa cumplen todas las tareas de progresión sin quejarse, y su jefe dice que eso prueba que aprenden. ¿Qué le preguntarías para saberlo?
>
> a) _Si alguno ha avanzado en algo sin que nadie se lo pidiera, o ha propuesto una tarea nueva._  ✅
> b) _Si las tareas están bien graduadas por edad, para que nadie se frustre ni se aburra al cumplirlas._
> c) _Si alguno las cumple sin premios ni castigos de por medio, solo porque él se lo pide con cariño._

> **P3.** En una caminata, un lobato pregunta por qué unas hojas son amarillas y otras verdes. Su dirigente sabe la respuesta. Con la cita central de B-P en esta lección, ¿qué hace?
>
> a) _Le da la respuesta completa con un juego, para que el dato se le quede grabado mejor._
> b) _Le pide que lo averigüe solo en su casa, para no quitarle el gusto de descubrirlo._
> c) _Le devuelve la pregunta y le muestra cómo averiguarlo: mirar, comparar y preguntar._  ✅

**Logro:** "Entiendo la apuesta".

---

### 4.6 Lección 5 — 🎯 Los 4 objetivos de la instrucción (5 min)

**Idea central:** Carácter, habilidad manual, servir al prójimo, salud: un antecedente que recuerda las 6 áreas de crecimiento de hoy.

**Secciones (en orden):**

1. **`info-box`** — Idea central de la lección.
2. **`paragraph`** — Apertura: _"En el mismo informe de 1922, B-P enunció algo que se quedó grabado en el ADN del Movimiento. Dijo que la instrucción scout debía perseguir cuatro objetivos, integrados, no separados."_
3. **`heading` (nivel 3)** — _"Los 4 objetivos según B-P"_
4. **`method-grid`** — Los 4 objetivos con icono y color:
    - 🧠 **Carácter e inteligencia** — formar la persona: voluntad, sentido moral, criterio propio, pensamiento.
    - 🛠️ **Habilidad manual** — saber hacer con las manos: oficios, herramientas, autonomía práctica.
    - 🙋 **Hábito de servir al prójimo** — no servir por obligación o por evento; servir como forma de ser.
    - 💪 **Salud y vigor físico** — cuidar el cuerpo: ejercicio, higiene, sueño, alimentación, naturaleza.
5. **`policy-quote`** — Cita de B-P:
    - `text`: _"En cada una de las sesiones la instrucción es orientada con vista a cuatro objetivos principales […] desarrollar: (1) El carácter y la inteligencia […]. (2) La habilidad manual […]. (3) El hábito de servir al prójimo […]. (4) La salud y el vigor físico […]."_
    - `source`: "Baden-Powell, Ginebra 1922 (reedición OMMS 2007, p. 10). Se omiten las glosas de 1922 que acompañan a cada objetivo."
    - `label`: "📋 Ver los 4 objetivos textuales"
6. **`heading` (nivel 3)** — _"De 4 objetivos (1922) a 6 áreas (hoy)"_
7. **`paragraph`** — _"Esos 4 objetivos se parecen mucho a lo que hoy la ASC llama las **6 áreas de crecimiento**: Corporalidad, Creatividad, Carácter, Afectividad, Sociabilidad y Espiritualidad. Así las nombra el **Modelo de Aplicación 2026**; la PNPJ 2024 ya hablaba de seis, con otros nombres. En la rama Cachorros (Familia) se trabajan como cinco dimensiones, porque Afectividad y Sociabilidad van juntas en una sola. Los nombres cambian; la idea de educar a la persona entera es la misma."_
8. **`heading` (nivel 3)** — _"Lo que esto significa para tu rol"_
9. **`list`** — 4 implicaciones prácticas:
    - Cuando planeas una reunión, **revisa qué objetivos y áreas toca** y que no se quede en uno solo.
    - Cuando observas a un protagonista, **míralo entero**, no solo lo que se ve en formación.
    - Cuando construyes un proyecto, asegúrate de que **invite a hacer, a servir, a cuidarse y a pensar** —no solo una de las cuatro—.
    - Cuando registras la progresión, **anota avances en todas las áreas** (en Familia, en las cinco dimensiones), aunque algunas crezcan más despacio.
10. **`info-box`** — _"En el Curso 6 vas a ver con más detalle cómo el Modelo de Aplicación 2026 organiza las competencias educativas por área y por rama. Hoy solo guarda esta idea: lo que enseñas siempre toca a la persona entera."_

**Reflexión:** _"Toma la última reunión de tu unidad (o una que conozcas) y anota qué área tocó cada actividad. ¿Cuál de las seis (cinco dimensiones en Familia) quedó sin tocar, y qué actividad pequeña la habría incluido?"_

**Quiz (3 preguntas, sincronizado con el JSON el 22/11/2026; el motor baraja las opciones):**

> **P1.** Estás planeando una salida de la Manada y solo incluiste juegos físicos y deporte. Con lo que la lección dice de los 4 objetivos de B-P, ¿qué concluyes?
>
> a) _Que le faltan objetivos: B-P los quería integrados en cada sesión, no repartidos en varias._  ✅
> b) _Que la reparta: salud en esta salida y los otros tres objetivos en las siguientes, uno por salida._
> c) _Que ya cubre dos: el deporte también forma el carácter, y con eso la salida basta._

> **P2.** Al revisar la progresión, un dirigente nota que en su Manada nadie tiene avances anotados en Espiritualidad desde hace meses. ¿Qué es lo más útil que hace?
>
> a) _Planea la próxima reunión para que, además de lo que ya hacen, toque también esa área._  ✅
> b) _Dedica el próximo trimestre solo a Espiritualidad, hasta que todos los lobatos se nivelen._
> c) _Les pide a las familias que trabajen Espiritualidad en casa y él sigue con el plan de siempre._

> **P3.** Una jefa de Tropa organiza una gran jornada de servicio cada diciembre y dice que con eso cubre el objetivo de servir al prójimo. Con lo que B-P pedía, ¿qué le propones?
>
> a) _Que conserve diciembre y sume un servicio chico y fijo: cada patrulla, una tarea para otros cada mes._  ✅
> b) _Que suprima la jornada: un servicio con fecha es un evento, y B-P pedía un hábito, no eventos._
> c) _Que conserve diciembre y le sume otra gran jornada a mitad de año, para que el servicio no quede en una fecha._

**Logro:** "Veo el parecido con las áreas".

---

### 4.7 Lección 6 — ✍️ Mi pedagogía: ¿por el temor o por el amor? (3 min)

**Idea central:** Auto-revisión sincera + un compromiso de práctica.

**Secciones (en orden):**

1. **`info-box`** — Idea central de la lección.
2. **`paragraph`** — Apertura: _"Llegaste al final del curso. No te vamos a preguntar si crees en la educación por el amor —es difícil decir que no—. Te vamos a preguntar otra cosa: **en la práctica, ¿cómo educas tú?**"_
3. **`heading` (nivel 3)** — _"Mi auto-revisión sincera"_
4. **`paragraph`** — Plantilla de 4 preguntas, una por cada motor antiguo:
    - _"¿En qué situación reciente recurrí al **castigo** (físico o simbólico) en vez de a otra estrategia?"_
    - _"¿En qué situación premié resultados externos en vez de cuidar el **deseo** interno de aprender?"_
    - _"¿En qué situación me preocupó más cómo me ven que cómo crece el joven (**vanidad**)?"_
    - _"¿En qué situación generé **competencia** donde podía haber generado colaboración?"_
5. **`mission-box`** — _"Si respondiste honestamente alguna: eso es lo que significa estar formándose. No estás aquí para ser perfecto. Estás aquí para mirar y cambiar."_
6. **`heading` (nivel 3)** — _"Mi compromiso pedagógico de esta semana"_
7. **`paragraph`** — Plantilla: _"Esta semana, en mi unidad/familia/aula, voy a reemplazar la práctica __________ por la práctica __________. La señal de que se cumplió será __________."_
8. **`heading` (nivel 3)** — _"Lo que viene"_
9. **`list`** — Mapa del Curso 3 y siguientes:
    - 🎓 **Curso 3** — Cómo se Educa Hoy: los conceptos clave de la educación.
    - 🌟 **Curso 4** — Características Esenciales del Movimiento Scout: el Propósito, los Principios, los 6 elementos definitorios.
    - 🧭 **Curso 5** — El Método Scout y sus 8 elementos: la herramienta metodológica con la que aterrizas el amor a una reunión concreta.
    - 📜 **Curso 6** — La PNPJ y "El Gran Juego para la Vida": cómo Colombia aterriza todo esto en su Modelo de Aplicación 2026.
    - 🗺️ **Curso 7** — Mi Compromiso con el Programa de Jóvenes: ahí vas a recuperar el compromiso que escribes hoy, así que guárdalo (se queda solo en este navegador).
10. **`info-box`** — Despedida con eco del dolor de apertura: _"Al empezar te dijimos que muchos dirigentes saben armar una reunión pero olvidan por qué la arman. Ya tienes el porqué: educar no es meterle conocimiento a un niño, sino despertarle el deseo de conocer y mostrarle cómo. Y cuando dudes, recuerda la idea que B-P hizo suya en Ginebra, del educador Edmundo Holmes: 'Aprender haciendo y contribuyendo a la formación del propio yo y no recibiendo pasivamente las ideas de otros; ese es el principio.' Buen camino."_

**Reflexión:** _"De los cuatro motores antiguos —castigo, recompensa, vanidad o competencia—, ¿cuál se te coló más en tu auto-revisión, y qué práctica por el amor vas a probar en su lugar? No cuentes la situación ni nombres a nadie: basta con el motor y la práctica. El compromiso completo escríbelo en el recuadro «Compromiso Personal» que aparece junto a tu certificado: ese se queda en tu navegador."_

**Compromiso Personal** (`commitmentBox`, se queda en el navegador; corrección de privacidad del 02-oct-2026, ADR-117): _"Escribe tu compromiso pedagógico de esta semana con la plantilla de la Lección 6: qué práctica vas a reemplazar, por cuál, y cuál será la señal."_ — placeholder _"Esta semana voy a reemplazar la práctica … por la práctica … La señal de que se cumplió será …"_

**Quiz (3 preguntas, sincronizado con el JSON el 22/11/2026; el motor baraja las opciones):**

> **P1.** Una dirigente reconoce en su auto-revisión que suele decirle a su Tropa: «la primera patrulla que arme la fogata gana un dulce». ¿Cuál de estos compromisos completa bien la plantilla de la lección?
>
> a) _Esta semana voy a ser menos competitiva con la Tropa y al final revisaré cómo me fue._
> b) _Voy a reemplazar el dulce por un aplauso a la primera patrulla; señal: se esfuerzan igual._
> c) _Voy a reemplazar la carrera por armarla entre todos; señal: nadie pregunta quién ganó._  ✅

> **P2.** Antes del primer campamento, un subjefe de Tropa quiere darles a los scouts una charla de dos horas sobre cómo armar las carpas, «para que no se equivoquen». Con la frase de Edmundo Holmes que B-P hizo suya y que cierra el curso, ¿qué le propones?
>
> a) _Que la arme él primero frente a ellos, despacio, para que vean cómo queda bien hecha._
> b) _Que la armen ellos por patrullas, con él cerca, en vez de oír la explicación sentados._  ✅
> c) _Que mantenga la charla y al final les haga una prueba, para asegurar que la entendieron._

> **P3.** Un subjefe escribe: «Esta semana voy a reemplazar los gritos por hablar con calma». Le falta la señal. ¿Cuál completa mejor la plantilla?
>
> a) _La señal será que el sábado termino la reunión sin haber alzado la voz ni una vez._  ✅
> b) _La señal será que la Tropa me tenga más cariño y más confianza que antes._
> c) _La señal será que los scouts me obedezcan a la primera, sin tener que repetirles._

**Logro al completar:** "Educador por el Amor" (logro final del curso, `unlockOnModule: -1`).

---

## 5. Logros (achievements)

| ID | Nombre | Emoji | Desbloqueo |
|---|---|---|---|
| `achievement-1` | Listo para escuchar a B-P | 👋 | Al completar Lección 1 |
| `achievement-2` | Conozco el contexto | 🕰️ | Al completar Lección 2 |
| `achievement-3` | Veo el contraste | 😨 | Al completar Lección 3 |
| `achievement-4` | Entiendo la apuesta | 💗 | Al completar Lección 4 |
| `achievement-5` | Veo el parecido con las áreas | 🎯 | Al completar Lección 5 |
| `achievement-final` | Educador por el Amor | 💗✨ | Al completar el curso (`unlockOnModule: -1`) |

---

## 6. Conexiones cross-course

### 6.1 Hacia adelante (dentro del Nivel 1 de PJ)

- **L4 → Curso 4:** las 4 ideas de la educación por el amor anclan los **Principios** del Movimiento (Curso 4): deber con Dios, con los otros y consigo mismo.
- **L4 → Curso 5:** la "autoeducación voluntaria" es la definición misma del Método Scout (Curso 5).
- **L5 → Curso 6:** los 4 objetivos de la instrucción son un antecedente que recuerda las 6 áreas de crecimiento que el Curso 6 va a desarrollar con el Modelo de Aplicación 2026.
- **L6 → Curso 7:** la auto-revisión y el compromiso pedagógico alimentan el Plan Personal del Curso 7.

### 6.2 Hacia atrás (con el Curso 1)

- El **Mito 5 del Curso 1** ("esto se hace por amor, así que no necesita estructura") se completa aquí: claro que se hace por amor; pero el amor que B-P propuso es un amor **con método**, no espontáneo.
- El **hook del Curso 1** ("alianza educativa") se profundiza aquí: la alianza es entre dos sujetos activos, no entre un instructor y un alumno pasivo.

### 6.3 Cross-línea

- **Con Política de Adultos**: la educación por el amor también aplica al cuidado del adulto voluntario. La Política Nacional de Adultos cuida al dirigente del mismo modo que el dirigente cuida al protagonista.
- **Con Desarrollo Institucional**: la fraternidad universal y el servicio al prójimo son insumo del Curso 23 de DI (Código de Honor, Ética y Conflictos de Intereses).

---

## 7. Tipos de sección utilizados

| Tipo | Lecciones donde aparece |
|---|---|
| `info-box` | L1, L2, L3, L4, L5, L6 (todas) |
| `paragraph` | Todas |
| `heading` (nivel 3) | L1, L2, L3, L4, L5, L6 |
| `list` | L1, L3, L5, L6 |
| `method-grid` | L3 (4 motores del temor), L4 (4 ideas del amor), L5 (4 objetivos) |
| `mission-box` | L1, L6 |
| `policy-quote` | L2, L3, L4 (2 citas), L5 |
| `timeline` | L2 |
| `reflection` | L2, L3, L4, L5, L6 |
| `quiz` | L2, L3, L4, L5, L6 |

**No requiere ningún tipo de sección nuevo.** Todo se construye con el motor actual.

---

## 8. Multimedia requerido

| Activo | Tipo | Estado | Observación |
|---|---|---|---|
| Imagen histórica de B-P en 1922 | JPG/PNG (dominio público) | Por curar | Una foto de B-P de la época. El sitio scoutwiki tiene varias en dominio público. |
| Imagen del Instituto Jean-Jacques Rousseau de Ginebra | JPG/PNG | Opcional | Para la timeline de la L2. |
| Imagen de portada del curso | PNG | Por crear | Estilo cálido — color rojo/rosa #E91E63 + tipografía emotiva. |

**Decisión sugerida:** lanzar el Curso 2 sin video, con 2 imágenes históricas en L2 (B-P + Ginebra). Si tras el piloto los adultos piden más narrativa, grabar una pieza de 2 min con la lectura dramatizada del comienzo del informe.

---

## 9. Validación contra el marco metodológico

| Criterio | Cumplimiento |
|---|---|
| Curso entre 20 y 40 min | ✅ ~33 min |
| Lecciones de 3–8 min, óptimo 5–7 | ✅ rango 3–6 min |
| Cada lección termina independiente | ✅ |
| Lenguaje conversacional, tutea | ✅ |
| Citas oficiales plegables (`policy-quote`) | ✅ 5 citas a Baden-Powell |
| Reflexión personal por lección | ✅ excepto intro |
| Mini-quiz 1–3 preguntas, 70 % | ✅ 3 preguntas por lección |
| 4–6 logros + 1 final | ✅ 5 + 1 |
| Lección 1 marcada `isIntro: true` sin quiz | ✅ |
| Conexión cross-course | ✅ con Cursos 1, 4, 5, 6, 7 y cross-línea |
| Cumple las 3 exigencias propias de PJ (DURASLID implícito, educación por el amor — eje, alianza joven-adulto) | ✅ es el curso que las funda |

---

## 10. Próximos pasos

1. **Revisar este diseño** con el dueño del proyecto. Aplicar ajustes de tono y ejemplos.
2. **Curar imágenes históricas** de B-P y el Instituto Jean-Jacques Rousseau (dominio público).
3. **Generar el JSON** del curso siguiendo `course-schema.json`.
4. **Generar HTML** con `node build-course.js educacion-por-el-amor`.
5. **Generar preview PDF** y revisar.
6. **Pilotar** junto al Curso 1, con los mismos 5–10 dirigentes.

---

_Documento de diseño del Curso 2, versión inicial — 28 de mayo de 2026. Fuente angular: "La Educación por el Amor en sustitución de la Educación por el Temor", informe de Baden-Powell, Ginebra, 1 de agosto de 1922 (reedición OMMS 2007). Validado contra el marco metodológico de la plataforma._

_Sincronizado con el JSON (`contentVersion` 2026-11-22) el 22/11/2026 por el decisor: quizzes de 3 preguntas, info-box de insignias en la L3, cuatro ideas en la L4 (tarjeta 4 sin la atribución a Holmes), PNPJ sin la lista de nombres en la L5, logro 5 «Veo el parecido con las áreas», objetivos 3 y 4 ajustados a lo que el curso enseña._

_08/12/2026 (`contentVersion` 2026-12-08): el ancla de la L4 cambia el pedernal por huellas de animales. La Guía de Dirigente de Manada 2026 (§7.2.2) solo contempla «encender una fogata con ayuda»; un lobato con una herramienta de fuego toda la tarde no es un ejemplo que se deba normalizar. Ver `docs/decisiones-2026-11/PJ/relecturas-seguridad-2026-12-08.md`._
