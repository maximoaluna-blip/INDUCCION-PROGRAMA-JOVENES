# Diseño del Curso 4 — 🌟 Características Esenciales del Movimiento Scout

> **Quizzes reescritos el 13/12/2026 (ADR-162, regla ciega con Haiku; contentVersion 2026-12-13).** Las preguntas de este diseño pueden no coincidir con las publicadas: **vale el JSON** (`05-Generador-Cursos/borradores/`, ADR-073). Registro: `docs/mediciones/2026-12-13-reescritura-haiku/` en la raíz.

**Línea:** Programa de Jóvenes · **Nivel:** 1 (Fundamentación) · **Posición:** Curso 4 de 7 del Nivel 1.

> Identidad doctrinal del Movimiento. Tras el "porqué" (Curso 2 — B-P 1922) y antes del "cómo" (Curso 5 — Método Scout), este curso entrega el "qué": qué es exactamente el Movimiento Scout, cuál es su Propósito, cuáles sus Principios y qué seis rasgos lo distinguen de cualquier otra propuesta educativa.

---

## 1. Ficha del curso

| Campo | Valor |
|---|---|
| `courseId` | `caracteristicas-esenciales-movimiento-scout` |
| Título | Características Esenciales del Movimiento Scout |
| Subtítulo | El "qué" del Movimiento según la OMMS (Kuala Lumpur, 2019) |
| Icono | 🌟 |
| Duración | ~33 min |
| Lecciones de contenido | 5 + intro + certificado |
| Audiencia primaria | Todo adulto que cursa el Nivel 1 de la Línea Programa de Jóvenes. |
| Recomendado antes | Curso 2 — La Educación por el Amor (recomendado). |
| Logro final | "Conozco mi Movimiento" |

---

## 2. Objetivos del curso

Al completar este curso, el adulto será capaz de:

1. **Enunciar con sus palabras** el Propósito del Movimiento Scout según las Características Esenciales OMMS 2019.
2. **Distinguir** los 3 Principios (Deber con Dios, Deber con los otros, Deber con uno mismo) y traducirlos a su contexto personal y de unidad.
3. **Identificar** los 6 elementos que definen al Movimiento (movimiento, para jóvenes, voluntario, abierto a todos, no político, independiente) y reconocer cuándo cada uno se transgrede en la práctica.
4. **Relacionar** los 5 ámbitos de desarrollo (físico, intelectual, emocional, social, espiritual) que el Propósito enuncia con las 6 áreas de crecimiento de la PNPJ 2024.
5. **Evaluar** una decisión propia o de su unidad con la frase eje "de jóvenes y para los jóvenes, apoyado por adultos".
6. **Aplicar** el principio de voluntariedad y el principio de no-adoctrinamiento como límites éticos del trabajo del dirigente.

---

## 3. Hook pedagógico (la idea poderosa que sostiene el curso)

> **"Es un Movimiento de jóvenes y para los jóvenes, apoyado por adultos; no es un movimiento juvenil, gestionado en nombre de los jóvenes por adultos." (Características Esenciales, OMMS 2019, p. 28)**

Este hook se enuncia en la lección 5 y atraviesa todo el curso. Su función es marcar la diferencia entre el escultismo y otras propuestas para jóvenes que se les parecen pero invierten esta relación.

---

## 4. Estructura de lecciones

### 4.1 Mapa general

| # | Lección | Duración | Idea central | Logro al completar |
|---|---|---|---|---|
| 1 | 👋 Bienvenida | 3 min | Saber qué es el Movimiento te permite saber qué no es. | Empecé el camino |
| 2 | 🎯 El Propósito | 5 min | Contribuir al desarrollo de los jóvenes en 5 ámbitos integrados. | Tengo el Propósito |
| 3 | 🧭 Los 3 Principios | 5 min | Deber con Dios, con los otros y consigo mismo. | Conozco los Principios |
| 4 | 🌟 Los 6 elementos que definen al Movimiento | 6 min | Movimiento, para jóvenes, voluntario, abierto, no político, independiente. | Sé qué es y qué no es |
| 5 | 👥 La alianza joven-adulto | 5 min | El joven es sujeto activo; el adulto apoya, no dirige. | Sé cuál es mi rol |
| 6 | ✍️ Mi Movimiento, en mis palabras | 3 min | Lo que aprendiste, en una sola frase tuya + un test de pertenencia. | Conozco mi Movimiento (final) |

**Total estimado: ~33 min**, dentro del rango óptimo del marco metodológico.

---

### 4.2 Lección 1 — 👋 Bienvenida (3 min, isIntro: true)

**Idea central:** Saber qué es el Movimiento te permite saber qué no es.

**Secciones (en orden):**

1. **`info-box`** — Tiempo (~33 min) y promesa: _"Al final vas a poder explicarle a alguien externo qué es el Movimiento Scout en menos de un minuto, sin recurrir a uniformes ni a campamentos."_
2. **`paragraph`** — Saludo con escena de apertura: _"Te damos la bienvenida. Imagina la reunión de padres: una mamá te pregunta «¿y esto en qué se diferencia de un club deportivo o de una academia?». Muchos dirigentes con años en el Movimiento responden «acampamos y usamos pañoleta». No es falta de compromiso: muchos no han leído el documento que define al Movimiento. Este curso es esa lectura básica, traducida."_
3. **`heading` (nivel 3)** — _"Lo que vas a vivir en este curso"_
4. **`list`** — Las 5 ideas:
    - El Propósito: qué busca el Movimiento.
    - Los 3 Principios que sostienen la conducta scout.
    - Los 6 elementos que distinguen al Movimiento de cualquier otra cosa.
    - La alianza joven-adulto que define tu rol.
    - Tu propia formulación de qué es el Movimiento en una sola frase.
5. **`mission-box`** — _"Toma estas lecciones como alguien que va a tener que explicarlas: no se trata de memorizar la definición, sino de entenderla tan bien que la puedas decir con tus palabras cuando alguien te pregunte 'qué es eso de los scouts'."_

**Reflexión:** ninguna.
**Quiz:** ninguno.
**Logro al completar:** "Empecé el camino".

---

### 4.3 Lección 2 — 🎯 El Propósito (5 min)

**Idea central:** Contribuir al desarrollo de los jóvenes en 5 ámbitos integrados.

**Secciones (en orden):**

1. **`info-box`** — Idea central de la lección.
2. **`paragraph`** — Apertura: _"Antes de hablar de cómo se hace algo, conviene saber **para qué se hace**. El Movimiento Scout tiene un solo Propósito, y viene de la Constitución de la OMMS. El texto que vas a leer es ese Propósito, tal como lo recoge el documento de la OMMS de 2019 que estamos usando."_
3. **`policy-quote`** — Cita textual del Propósito:
    - `text`: _"El Movimiento Scout tiene como objetivo contribuir al desarrollo de los jóvenes ayudándoles a realizar plenamente sus posibilidades **físicas, intelectuales, emocionales, sociales y espirituales**, como **individuos**, como **ciudadanos responsables** y como miembros de **comunidades locales, nacionales e internacionales**."_
    - `source`: "Características Esenciales del Movimiento Scout, OMMS 2019, p. 8. (Constitución de la OMMS, recogida en Características Esenciales…, p. 8)"
    - `label`: "📋 Ver el Propósito textual"
4. **`heading` (nivel 3)** — _"Lo que dice esto, en partes"_
5. **`method-grid`** — Los componentes del Propósito desglosados:
    - 🎯 **Contribuir al desarrollo** — no formar, no instruir, no entrenar: **contribuir**. El Movimiento es uno más en la vida del joven (familia, escuela, comunidad, fe). Aporta lo que le corresponde, no reemplaza nada. Es lo que viste en el Curso 3: el Movimiento es educación no formal, y convive con la escuela y la familia; no las reemplaza.
    - 🌱 **De los jóvenes** — el Movimiento existe para ellos. No para los adultos que lo gestionan ni para los logos institucionales.
    - 🌐 **5 ámbitos integrados** — Físico (cuerpo), Intelectual (pensar), Emocional (sentir), Social (convivir), Espiritual (sentido). Ningún ámbito por separado: la persona entera.
    - 👤 **Como individuos** — que cada uno descubra quién es y qué puede.
    - 🤝 **Como ciudadanos responsables** — que aporten al bien común.
    - 🌍 **Comunidad local, nacional e internacional** — que sirvan en su barrio **y** se reconozcan parte de una hermandad mundial.
6. **`heading` (nivel 3)** — _"De los 5 ámbitos OMMS a las 6 áreas de Colombia"_
7. **`paragraph`** — _"En el Curso 1 viste que Colombia trabaja con **6 áreas de crecimiento**. No contradicen los 5 ámbitos de la OMMS: cinco se corresponden una a una y la sexta la suma la PNPJ."_
7-bis. **`list`** — La correspondencia:
    - Físico → Corporalidad
    - Intelectual → Creatividad
    - Emocional → Afectividad
    - Social → Sociabilidad
    - Espiritual → Espiritualidad
    - **Carácter** → el Propósito no la nombra; la PNPJ la cuenta entre las áreas de crecimiento del Movimiento (la voluntad, las decisiones éticas: «qué clase de persona decido ser»)
8. **`info-box`** — _"Cuando alguien te pregunte 'para qué sirven los scouts', responde con esto: contribuyen al desarrollo integral del joven —cuerpo, mente, emociones, vínculos y sentido— para que sea persona, ciudadano y miembro del mundo. Punto."_

**Reflexión:** _"Piensa en la última actividad de tu unidad (o en una que hayas visto, si aún no tienes unidad). Descríbela en dos líneas: ¿qué ámbitos del Propósito trabajó de verdad y cuál quedó por fuera? ¿Qué le agregarías para tocar el que faltó?"_

**Quiz (3 preguntas; sincronizado con el JSON el 22/11/2026, ADR-073):**

> **P1.** Una mamá le dice al dirigente: «Como mi hijo pasa los sábados con ustedes, prefiero que el grupo se encargue de formarlo; en la casa no nos alcanza el tiempo». Según el Propósito, ¿qué le responde?
>
> a) _Que la formación quede a cargo del grupo los sábados, y la casa se ocupe de lo que alcance entre semana._
> b) _Que no puede: el grupo contribuye al desarrollo de su hijo, pero no reemplaza a la familia ni a la escuela._  ✅
> c) _Que el grupo carga con una parte mayor mientras la familia tiene poco tiempo, y después se la devuelve._

> **P2.** Un dirigente revisa su plan del trimestre con los 5 ámbitos del Propósito y le salen todos cubiertos. Su par le dice: «Con las áreas de crecimiento de Colombia todavía te falta una». ¿Cuál es y por qué no aparecía?
>
> a) _Carácter, porque la suma la PNPJ: la voluntad y las decisiones éticas no están en el Propósito._  ✅
> b) _Espiritualidad: el Propósito la deja por fuera para no imponerle al joven ninguna religión._
> c) _Creatividad: el Propósito habla de lo intelectual, que es pensar, y crear es otra cosa distinta._

> **P3.** Un dirigente armaba solo torneos deportivos y excursiones. Al revisarlo, propone repartir el año: un trimestre para lo físico, otro para lo intelectual, otro para lo emocional, y así. Según el Propósito, ¿qué le dirías?
>
> a) _Que así sigue separando los ámbitos: el Propósito los busca integrados en la persona, no por turnos._  ✅
> b) _Que el plan queda bien, porque repartir los 5 ámbitos en el año asegura que ninguno se quede sin tiempo._
> c) _Que no cambie nada: un buen torneo, si es seguro y divertido, trabaja por sí solo a la persona entera._

**Logro:** "Tengo el Propósito".

---

### 4.4 Lección 3 — 🧭 Los 3 Principios (5 min)

**Idea central:** Deber con Dios, con los otros y consigo mismo.

**Secciones (en orden):**

1. **`info-box`** — Idea central de la lección.
2. **`paragraph`** — Apertura: _"Si el Propósito dice **para qué existe** el Movimiento, los Principios dicen **sobre qué se sostiene**. Si tomaste el Curso 2, ya conoces lo que B-P propuso en 1922: educar por el amor y no por el temor. Los Principios no reemplazan esa idea: son otra pieza del mismo Movimiento. Son tres relaciones que el escultismo cuida en todo joven y todo adulto que entra: con la vida espiritual, con los demás y con uno mismo."_
3. **`heading` (nivel 3)** — _"Los 3 Principios según OMMS 2019"_
4. **`method-grid`** — Los 3 Principios:
    - 🙏 **Deber con Dios** — Adhesión a principios espirituales, fidelidad a la religión que los expresa y aceptación de los deberes que de ella derivan (*The Scout Method*, OMMS 2019, p. 10). **El Movimiento no impone una religión específica**; reconoce que la dimensión espiritual es parte del desarrollo integral, y respeta la fe (o búsqueda) de cada quien. En Colombia, la PNPJ lo dice así: reconocer que la espiritualidad y la fe importan en la vida del joven, y respetar las creencias de cada quien (PNPJ 2024, §4.3).
    - 🤝 **Deber con los otros** — Responsabilidad hacia su comunidad y su país, hacia la paz y la cooperación entre los pueblos, y hacia la naturaleza. El servicio no es ocasional: es ética.
    - 👤 **Deber con uno mismo** — Responsabilidad por el propio desarrollo. El joven (y el adulto) son protagonistas activos de su crecimiento — no objetos pasivos de la formación de otros.
5. **`policy-quote`** — Cita textual:
    - `text`: _"Los principios son las creencias fundamentales que representan un ideal, una visión de la sociedad y un código de conducta para todos sus miembros."_
    - `source`: "Características Esenciales del Movimiento Scout, OMMS 2019, p. 22."
    - `label`: "📋 Ver la definición de Principio"
6. **`heading` (nivel 3)** — _"Cómo se aterrizan en la práctica"_
7. **`list`** — Una práctica concreta por Principio:
    - **Deber con Dios** — en la unidad, abrir y cerrar espacios de reflexión, respetar las creencias del protagonista y de la familia, ofrecer momentos de silencio en campamento.
    - **Deber con los otros** — proyectos de servicio comunitario, mediación de conflictos en la patrulla, gestos de hermandad con otros grupos del país y del mundo.
    - **Deber con uno mismo** — conversaciones personales periódicas con su dirigente, autoevaluación de la progresión, decidir él mismo qué quiere fortalecer en su progresión.
8. **`info-box`** — _"Cuando dudes si una práctica es scout o no, hazte 3 preguntas: ¿cuida el deber con Dios (el sentido), con los otros (la fraternidad), con uno mismo (el crecimiento)? Si alguna sale en no, ahí hay algo que revisar."_

**Reflexión:** _"Elige una actividad reciente de tu unidad. ¿Cuál de los 3 Principios no apareció en ella? Escribe una cosa pequeña que agregarías la próxima vez para que aparezca."_

**Quiz (3 preguntas; sincronizado con el JSON el 22/11/2026, ADR-073):**

> **P1.** En un campamento hay jóvenes de varias creencias y uno que dice no tener ninguna. Los dirigentes discuten qué hacer con el momento espiritual de la noche. Según el Deber con Dios, tal como lo presenta la lección, ¿qué conviene?
>
> a) _Suprimirlo en este campamento, porque con tantas creencias distintas la fe es asunto de cada familia._
> b) _Hacerlo aparte, solo con los que tienen religión, mientras el resto prepara el fogón de la noche._
> c) _Mantenerlo para todos como silencio o reflexión, que cada uno vive desde su fe o desde su búsqueda._  ✅

> **P2.** La patrulla propone limpiar la quebrada del barrio como proyecto del ciclo. Según cómo la OMMS 2019 define los 3 Principios, ¿cuál trabaja principalmente ese proyecto?
>
> a) _El deber con uno mismo, que abarca el propio crecimiento y el cuidado del entorno donde se vive._
> b) _El deber con los otros, que abarca la comunidad, el país, la paz entre los pueblos y la naturaleza._  ✅
> c) _El deber con Dios, que abarca el cuidado de la creación y el sentido que el joven le da a su servicio._

> **P3.** En la reunión de padres, una mamá comenta: «Lo de los Principios suena bonito, pero es para los chicos; a los dirigentes no les aplica». ¿Qué le respondes?
>
> a) _Que en parte tiene razón: los Principios orientan el programa de los jóvenes, y el adulto los enseña._
> b) _Que son un código de conducta para todos los miembros, así que el adulto también responde por ellos._  ✅
> c) _Que a los adultos les aplican mientras estén en actividades con jóvenes, como parte de su cargo._

**Logro:** "Conozco los Principios".

---

### 4.5 Lección 4 — 🌟 Los 6 elementos que definen al Movimiento (6 min)

**Idea central:** Movimiento, para jóvenes, voluntario, abierto a todos, no político, independiente.

**Secciones (en orden):**

1. **`info-box`** — Idea central de la lección.
2. **`paragraph`** — Apertura: _"Si quieres saber qué hace al Movimiento **distinto** de cualquier otra propuesta para jóvenes, mira estos 6 elementos. Cada uno marca un límite. Cuando uno se rompe, lo que queda ya no es escultismo, aunque lleve uniforme."_
3. **`heading` (nivel 3)** — _"Los 6 elementos definitorios"_
4. **`method-grid`** — Los 6 elementos con icono:
    - 🚶 **Un Movimiento** — Un movimiento es un conjunto de personas con una misma causa y método, no una empresa ni una agencia. Crece por contagio, no por mercadeo. Tiene normas, pero su fuerza es la convicción compartida.
    - 🌱 **Para jóvenes** — El Movimiento existe para sus protagonistas. No para los adultos que lo gestionan, no para los logos, no para los recuerdos. Cuando una decisión beneficia al adulto pero perjudica al joven, no es scout.
    - 🆓 **Voluntario** — Nadie está obligado a entrar ni a quedarse. El adulto que castiga, presiona o chantajea para mantener a un joven en la unidad rompe este elemento.
    - 🌍 **Abierto a todos** — Sin distinción de origen, raza, credo, género, condición social, capacidad o cualquier otra característica. En la ASC, coeducación y no-discriminación son innegociables. Entrar o no lo decide el joven que llega: nadie más decide si es «adecuado» para el Movimiento.
    - 🏛️ **No político** — El Movimiento no toma partido por candidatos ni partidos. Educa para la ciudadanía responsable, pero no instrumentaliza al joven para un proyecto partidista.
    - 🕊️ **Independiente** — De gobiernos, de iglesias, de empresas. Puede dialogar con todos, recibir apoyo de todos, pero ninguno lo dirige.
5. **`policy-quote`** — Cita de la voluntariedad:
    - `text`: _"No hay obligación de unirse o seguir siendo miembro del Movimiento Scout, ya que los jóvenes eligen cuándo unirse y cuándo partir."_
    - `source`: "Características Esenciales del Movimiento Scout, OMMS 2019, p. 30."
    - `label`: "📋 Ver la cita de voluntariedad"
6. **`heading` (nivel 3)** — _"Lo que NO es escultismo, aunque se le parezca"_
7. **`list`** — 5 ejemplos:
    - Un campamento militar con uniformes y disciplina no es scout (rompe **para jóvenes**: el Movimiento es de jóvenes, apoyado por adultos, y ahí se obedece, no se decide).
    - Una academia deportiva donde los logros de los chicos sirven sobre todo para lucir al club no es scout (rompe **para jóvenes**).
    - Un grupo parroquial donde solo entran miembros de la fe local, o uno que excluye a niñas o a menores con discapacidad, no es escultismo, aunque se le parezca (rompe **abierto a todos**).
    - Una actividad a la que el colegio obliga a ir no es escultismo (rompe **voluntario**).
    - Una organización dependiente de un partido político no es escultismo, aunque se llame "scouts" (rompe **independiente** y **no político**).
8. **`info-box`** — _"En Colombia, la ASC es Movimiento, para jóvenes, voluntaria, abierta a todos, no política y independiente. Cuando una de las 6 se afloja en una región o un grupo, hay que volver a apretarla — sin acusar, sin avergonzar, simplemente recordándola."_

**Reflexión:** _"Piensa en una decisión concreta que se tomó en tu unidad o grupo en los últimos meses (un horario, una cuota, un cupo, una salida). Cuéntala por cargos, sin nombres: ¿cuál de los 6 elementos estaba en juego? ¿Se cuidó o se aflojó?"_

**Quiz (3 preguntas; sincronizado con el JSON el 22/11/2026, ADR-073):**

> **P1.** La empresa que donó las carpas pide, como agradecimiento, que la tropa desfile con camisetas de su marca y reparta volantes de su producto. Los jóvenes están felices con las carpas. Según el elemento «independiente», ¿qué hace el dirigente?
>
> a) _Acepta el desfile por esta vez: negarse después de recibir las carpas sería una falta de gratitud._
> b) _Negocia con la empresa: la tropa desfila con las camisetas, pero no reparte los volantes del producto._
> c) _Agradece la donación y dice que no al desfile ni a los volantes: el apoyo no compra el programa._  ✅

> **P2.** Una joven de la tropa lleva tres sábados sin venir y sin avisar. El dirigente duda si buscarla. Según el elemento «voluntario», ¿qué le corresponde?
>
> a) _Esperar a que ella vuelva o avise por su cuenta: buscarla sería presionar a quien ya eligió no venir._
> b) _Contactarla a través de su familia: preguntar cómo está no la obliga a nada; insistirle para que vuelva, sí._  ✅
> c) _Pedirle a su patrulla que le escriba y le insista hasta que vuelva: así la presión no viene del adulto._

> **P3.** La patrulla vota no recibir a un chico nuevo que usa silla de ruedas, porque «los atrasaría en las caminatas». Según los 6 elementos, ¿qué hace el dirigente?
>
> a) _Acepta lo que decidió la patrulla y habla aparte con el chico para buscarle cupo en otra patrulla._
> b) _Interviene: entrar lo decide el joven que llega, y ni un voto de la patrulla le cierra la puerta._  ✅
> c) _Le recomienda a la familia otro grupo con más experiencia en discapacidad, para no forzar a la patrulla._

**Logro:** "Sé qué es y qué no es".

---

### 4.6 Lección 5 — 👥 La alianza joven-adulto (5 min)

**Idea central:** El joven es sujeto activo; el adulto apoya, no dirige.

**Secciones (en orden):**

1. **`info-box`** — Idea central de la lección.
2. **`paragraph`** — Apertura: _"Hasta ahora vimos qué es el Movimiento. Ahora vamos al corazón de tu rol. Las Características Esenciales OMMS 2019 son enfáticas en algo que conviene grabar. En el Curso 1 viste cómo lo dice la PNPJ: “por” y “con” los jóvenes, no simplemente “para” ellos. La OMMS lo dice con otras palabras, y la idea es la misma: el Movimiento es de los jóvenes, y el adulto lo apoya; no lo gestiona en su nombre. Estas son sus palabras:"_
3. **`policy-quote`** — La cita del hook:
    - `text`: _"Es un Movimiento de jóvenes y para los jóvenes, apoyado por adultos; no es un movimiento juvenil, gestionado en nombre de los jóvenes por adultos."_
    - `source`: "Características Esenciales del Movimiento Scout, OMMS 2019, p. 28."
    - `label`: "📋 La frase eje del Movimiento"
4. **`heading` (nivel 3)** — _"Lo que esto significa para tu rol"_
5. **`paragraph`** — _"El adulto no es el jefe del joven. Es su aliado. Puede que tu nombramiento diga «Jefe de Tropa» o «Jefe de Rama» — son los nombres reales de los cargos en la ASC, y están bien. Lo que cambia es qué haces con el cargo. La OMMS lo dice así: el adulto está ahí para **apoyar, guiar, orientar y facilitar** (p. 19). Fíjate en el verbo que no aparece: **mandar**. Guías el camino, no ordenas el paso. Estás cuando hace falta y no estorbas cuando no."_
6. **`heading` (nivel 3)** — _"Los 4 tipos de apoyo del adulto, en un mismo caso"_
7. **`method-grid`** — 4 tipos según OMMS 2019, p. 19, aterrizados en un solo caso (el proyecto de servicio de la patrulla; decisión del 22/11/2026, M3):
    - 📚 **Apoyo educativo** — Facilitar oportunidades de aprendizaje y sugerir desafíos. En el proyecto de servicio de la patrulla: les propones averiguar qué necesita de verdad el barrio.
    - 💗 **Apoyo emocional** — Acompañar con empatía y confianza en la duda, la frustración o la alegría. En el proyecto: estás ahí si los vecinos no responden como esperaban.
    - ℹ️ **Apoyo informativo** — Dar la información que el joven necesita para decidir, sin decidir por él. En el proyecto: les cuentas qué materiales y permisos hacen falta; el proyecto lo eligen ellos.
    - ✅ **Apoyo evaluativo (la PNPJ lo llama valorativo: es lo mismo)** — Ayudar al joven a mirar su propio proceso y a celebrarlo o ajustarlo. Al terminar el proyecto: les ayudas a ver qué salió bien y qué harían distinto.
8. **`heading` (nivel 3)** — _"Primum non nocere"_
9. **`paragraph`** — _"Es una frase latina que significa **'lo primero, no hacer daño'**. La OMMS la usa en la p. 33 para decir algo incómodo y necesario: antes de poner a un adulto frente a jóvenes hay que mirar que tenga la madurez y el equilibrio para estar ahí, que se forme, que su nombramiento tenga fecha de vencimiento y que alguien lo acompañe y lo evalúe mientras sirve. La protección del joven es lo primero. Por eso hay algo que no conviene dejar para después: **los módulos oficiales de A Salvo del Peligro**, que son los que la Asociación exige y que ningún curso de esta plataforma reemplaza. Aquí ningún curso te bloquea el acceso a otro — pero esos, hazlos ya: en el [Curso 7](mi-compromiso-programa-jovenes.html), Lección 5, te decimos dónde están los cuatro módulos."_
10. **`info-box`** — _"Esta lección es probablemente la más importante del Nivel 1. Si te quedas con una sola idea de los 7 cursos, que sea esta: tu trabajo no es dirigir al joven. Es apoyarlo para que él se desarrolle. La diferencia parece pequeña; en la práctica, lo cambia todo."_

**Reflexión:** _"Recuerda una situación reciente donde tomaste una decisión (o viste a otro adulto tomarla) 'en nombre' de un joven o de un grupo de jóvenes (no por una emergencia, simplemente porque te parecía más rápido). Escribe brevemente: ¿qué pasó? ¿Qué hubiera pasado si lo hubieran decidido ellos?"_

**Quiz (3 preguntas; sincronizado con el JSON el 22/11/2026, ADR-073):**

> **P1.** Una tropa elige para su campamento un lugar sin riesgos para su seguridad, pero a seis horas de viaje: de los dos días, casi todo se iría en carretera. El dirigente lo nota; los jóvenes, no. Según la lección, ¿qué le toca hacer?
>
> a) _Cambiar él el lugar, porque la logística del campamento es tarea del adulto responsable._
> b) _Conseguir él un lugar más cercano y presentárselo a la tropa como la mejor opción para este campamento._
> c) _Contarles lo que ve y dejar que la tropa resuelva: el Movimiento es de los jóvenes._  ✅

> **P2.** En la reunión de tropa los jóvenes votan que un papá que llegó hace dos semanas, y con quien nadie del grupo ha hablado todavía, los acompañe solo en la caminata del domingo. Según Primum non nocere, ¿qué hace el dirigente?
>
> a) _Aceptar lo que decidió la tropa: elegir quién los acompaña en una salida también les toca a ellos._
> b) _Decirles que esta vez no: antes de dejar a un adulto con jóvenes hay que conocerlo, formarlo y acompañarlo._  ✅
> c) _Dejarlo ir si la familia del papá responde por él: ellos lo conocen mejor que cualquier dirigente del grupo._

> **P3.** Para agilizar, los dirigentes de la unidad proponen armar ellos el programa del próximo ciclo y presentárselo a las patrullas ya listo. Un dirigente nuevo pregunta qué diría la frase eje de la OMMS. ¿Qué le respondes?
>
> a) _Que está bien si después las patrullas lo aprueban en el consejo de unidad: al aprobarlo, la decisión es de ellas._
> b) _Que así lo gestionan los adultos en nombre de los jóvenes: que las patrullas propongan y decidan, con su apoyo._  ✅
> c) _Que lo acepte solo por este ciclo, para no perder tiempo, y que en el siguiente las patrullas vuelvan a proponer._

**Logro:** "Sé cuál es mi rol".

---

### 4.7 Lección 6 — ✍️ Mi Movimiento, en mis palabras (3 min)

**Idea central:** Lo que aprendiste, en una sola frase tuya + un test de pertenencia.

**Secciones (en orden):**

1. **`info-box`** — Idea central de la lección.
2. **`paragraph`** — Apertura: _"Si alguien te pregunta hoy en la calle '¿qué es eso de los scouts?', ¿qué le respondes? Vamos a construir esa frase juntos."_
3. **`heading` (nivel 3)** — _"Mi definición de una frase"_
4. **`paragraph`** — Plantilla: _"El Movimiento Scout es __________ (qué tipo de cosa: un movimiento educativo, una propuesta, una hermandad…), que existe para __________ (Propósito en tus palabras), basado en __________ (los Principios), y se distingue porque es __________ (los elementos definitorios que más resuenan contigo)."_
5. **`mission-box`** — _"Escribe tu frase. No es un examen: es tu definición. Te servirá cada vez que alguien externo te pregunte qué haces. Y será el filtro para reconocer cuándo algo que se llama 'scout' no lo es."_
6. **`heading` (nivel 3)** — _"Test de pertenencia: ¿esto que estoy haciendo es scout?"_
7. **`list`** — Las 4 preguntas del test (formato breve):
    - **¿Aporta al desarrollo integral del joven** en los 5 ámbitos (físico, intelectual, emocional, social, espiritual)?
    - **¿Cuida los 3 Principios** (deber con Dios, con los otros, con uno mismo)?
    - **¿Respeta los 6 elementos que definen** al Movimiento (movimiento, para jóvenes, voluntario, abierto, no político, independiente)? Ojo: no son los 8 del Método, que ves en el Curso 5.
    - **¿Coloca al joven como sujeto activo** y al adulto como apoyo, no como jefe?
8. **`info-box`** — _"Si respondes 'sí' a las 4, vas por buen camino: tu actividad tiene el qué y el para qué del Movimiento. El cómo lo pone el Método Scout, que ves en el Curso 5. Si respondes 'no' a alguna, no necesariamente está mal, pero no es escultismo. Eso no la descalifica como actividad: solo significa que para esa actividad necesitas otro marco, no este."_
9. **`heading` (nivel 3)** — _"Lo que viene"_
10. **`list`** — Mapa de los siguientes cursos:
    - 🧭 **Curso 5** — El Método Scout y sus 8 elementos: la herramienta práctica con la que aterrizas el Propósito y los Principios a una reunión real.
    - 📜 **Curso 6** — La PNPJ y "El Gran Juego para la Vida": cómo Colombia aterriza todo esto en su Modelo de Aplicación 2026.
    - 🗺️ **Curso 7** — Mi Compromiso con el Programa de Jóvenes.
11. **`info-box`** — Despedida: _"¿Te acuerdas de la mamá de la reunión de padres? Ya tienes qué responderle: tu frase, y una idea que lo resume todo: un Movimiento de jóvenes, apoyado por adultos. Bienvenido al equipo de los que pueden explicar lo que hacen."_

**Reflexión:** _"Escribe tu frase de una línea (paso 4). Si quieres tenerla a mano, cópiala también en el recuadro «Compromiso Personal» que aparece junto a tu certificado: ese se queda en tu navegador."_

**Compromiso Personal** (`commitmentBox`, se queda en el navegador; corrección de privacidad del 02-oct-2026, ADR-117): _"Copia aquí tu definición de una frase, para tenerla a mano cuando alguien te pregunte qué es el Movimiento Scout:"_ — placeholder _"El Movimiento Scout es …, que existe para …, basado en … y se distingue porque es …"_

**Quiz (3 preguntas; sincronizado con el JSON el 22/11/2026, ADR-073):**

> **P1.** Un grupo colabora con el colegio en una jornada de salud: los jóvenes reparten volantes que diseñaron y decidieron los adultos. Al pasarla por el test de pertenencia, falla en «joven sujeto activo». Según la lección, ¿qué le aconsejas al grupo?
>
> a) _Que la haga igual, pero sin contarla como actividad scout: para esa jornada usa otro marco._  ✅
> b) _Que la ajuste: si los jóvenes entregan los volantes y hablan con la gente, eso los hace sujeto activo._
> c) _Que la cuente como scout: 3 de 4 criterios bastan, y el servicio también es un Principio._

> **P2.** Un dirigente aplica el test de pertenencia y, en la pregunta de los elementos, revisa si la actividad tuvo vida en la naturaleza, marco simbólico y trabajo en equipos. ¿Qué le dirías?
>
> a) _Que le faltan elementos: esa pregunta del test pide revisar los 8 del Método, no solo tres._
> b) _Que va bien: esos tres son los elementos que más pesan para decidir si algo es scout._
> c) _Que está mirando el Método, porque esa pregunta pide los 6 elementos que definen al Movimiento._  ✅

> **P3.** Un dirigente escribe: «El Movimiento Scout es una hermandad que existe para que los jóvenes crezcan, basado en los deberes con Dios, con los otros y consigo mismo, y se distingue porque trabaja en patrullas y vive al aire libre». Al revisarla con él, ¿qué ajuste le sugieres?
>
> a) _Que en «se distingue» ponga los 6 elementos del Movimiento: patrullas y aire libre son del Método._  ✅
> b) _Que en «existe para» ponga los 8 elementos del Método: el Propósito se cumple al aplicarlos._
> c) _Que está completa: es su definición, y en «se distingue» cabe lo que a él más le resuene._

**Logro al completar:** "Conozco mi Movimiento" (logro final del curso, `unlockOnModule: -1`).

---

## 5. Logros (achievements)

| ID | Nombre | Emoji | Desbloqueo |
|---|---|---|---|
| `achievement-1` | Empecé el camino | 👋 | Al completar Lección 1 |
| `achievement-2` | Tengo el Propósito | 🎯 | Al completar Lección 2 |
| `achievement-3` | Conozco los Principios | 🧭 | Al completar Lección 3 |
| `achievement-4` | Sé qué es y qué no es | 🌟 | Al completar Lección 4 |
| `achievement-5` | Sé cuál es mi rol | 👥 | Al completar Lección 5 |
| `achievement-final` | Conozco mi Movimiento | 🌟✨ | Al completar el curso (`unlockOnModule: -1`) |

---

## 6. Conexiones cross-course

### 6.1 Hacia adelante (dentro del Nivel 1 de PJ)

- **L2 (Propósito) → Curso 6:** los 5 ámbitos OMMS son la base de las 6 áreas PNPJ que el Curso 6 desarrolla con sus competencias terminales e intermedias.
- **L3 (Principios) → Curso 5:** los 3 Principios se aterrizan en el primer elemento del Método (Promesa y Ley) que el Curso 5 desarrolla.
- **L5 (alianza joven-adulto) → Curso 5:** la alianza se concreta en el elemento **Apoyo del Adulto** del Método.
- **L5 (Primum non nocere) → módulos oficiales de A Salvo del Peligro (vía Curso 7, L5):** pide hacerlos ya; ningún curso de la plataforma los reemplaza — no habilitante (ADR-019).

### 6.2 Hacia atrás

- El **Curso 2 (Educación por el Amor)** preparó los Principios: los 3 Principios son la versión doctrinal de lo que B-P enunció éticamente en 1922.
- El **Curso 1 (Bienvenida)** preparó la idea de Movimiento como alianza; aquí se formaliza con la frase de la OMMS.

### 6.3 Cross-línea

- **Con Política de Adultos**: la alianza joven-adulto define recíprocamente el ciclo del adulto (captación voluntaria, desempeño con apoyo, evaluación honesta).
- **Con Desarrollo Institucional**: el elemento "independiente" + "no político" son insumo del Curso 23 de DI (Código de Honor, Ética y Conflictos de Intereses).

---

## 7. Tipos de sección utilizados

| Tipo | Lecciones |
|---|---|
| `info-box` | L1, L2, L3, L4, L5, L6 |
| `paragraph` | Todas |
| `heading` (nivel 3) | L1, L2, L3, L4, L5, L6 |
| `list` | L1, L3, L4, L6 |
| `method-grid` | L2 (5 ámbitos), L3 (3 Principios), L4 (6 elementos), L5 (4 tipos de apoyo) |
| `mission-box` | L1, L6 |
| `policy-quote` | L2 (Propósito), L3 (Principios), L4 (voluntariedad), L5 (frase eje) |
| `reflection` | L2, L3, L4, L5, L6 |
| `quiz` | L2, L3, L4, L5, L6 |

**No requiere ningún tipo de sección nuevo.**

---

## 8. Multimedia requerido

| Activo | Tipo | Estado | Observación |
|---|---|---|---|
| Imagen de portada | PNG | Por crear | Estilo institucional — color azul OMMS #6122BD + iconografía de las características. |
| Diagrama "5 ámbitos OMMS → 6 áreas PNPJ" | SVG | Por crear | Útil en L2. Visualiza la correspondencia. |

**Decisión sugerida:** lanzar el Curso 4 sin video. Si tras piloto los adultos piden ejemplos en imágenes, agregar fotos de actividades reales que ilustren los 6 elementos.

---

## 9. Validación contra el marco metodológico

| Criterio | Cumplimiento |
|---|---|
| Curso entre 20 y 40 min | ✅ ~33 min |
| Lecciones de 3–8 min | ✅ rango 3–6 min |
| Lenguaje conversacional, tutea | ✅ |
| Citas oficiales plegables | ✅ 4 citas OMMS 2019 |
| Patrón 6.2 — Anti-definición + reformulación accesible | ✅ **variante narrativa**. Cada lección doctrinal abre con una pregunta o contexto que prepara al lector antes de la cita (ej. L2: _"Antes de hablar de cómo se hace algo, conviene saber para qué se hace"_) y cierra con un `info-box` que aterriza la idea a la práctica (ej. L4: _"Cuando dudes si una práctica es scout o no, hazte 3 preguntas..."_). La fórmula literal "Si abres…" se reserva para cursos con citas más densas (ver Curso 05 L2). |
| Reflexión personal por lección | ✅ excepto intro |
| Mini-quiz por lección | ✅ 3 por lección |
| 4–6 logros + 1 final | ✅ 5 + 1 |
| L1 `isIntro: true` sin quiz | ✅ |
| Conexión cross-course | ✅ con Cursos 1, 2, 5, 6, 25 y cross-línea |
| 3 exigencias propias de PJ | ✅ educación por el amor (L3), alianza joven-adulto eje del curso (L5), DURASLID implícito |

---

## 10. Próximos pasos

1. **Revisar este diseño** con el dueño del proyecto.
2. **Diseñar el diagrama "5 ámbitos → 6 áreas"** para L2.
3. **Generar el JSON** del curso siguiendo `course-schema.json`.
4. **Generar HTML** con `node build-course.js caracteristicas-esenciales-movimiento-scout`.
5. **Generar preview PDF** y revisar.
6. **Pilotar** con el mismo grupo de los Cursos 1 y 2.

---

_Documento de diseño del Curso 4, versión inicial — 28 de mayo de 2026; quizzes, L5 y objetivos sincronizados con el JSON el 22/11/2026 (contentVersion 2026-11-22). Nota: el archivo se llama Curso-03 por razones históricas, pero es el Curso 4 (orden 4); renombrarlo queda para el orquestador. Fuente angular: "Características Esenciales del Movimiento Scout", Organización Mundial del Movimiento Scout, Oficina Scout Mundial, Kuala Lumpur, noviembre 2019. Validado contra el marco metodológico de la plataforma._
