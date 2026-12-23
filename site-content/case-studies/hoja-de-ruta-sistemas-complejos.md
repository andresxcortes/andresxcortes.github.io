---
title: "Aprender sistemas complejos por tu cuenta: una hoja de ruta"
summary: "Por qué estudiar sistemas complejos por cuenta propia y cómo hacerlo: un camino completo, uno corto y recursos en su mayoría gratuitos. No reemplaza un título ni lo que se aprende con docentes y compañeros."
type: "resource"
status: "As of Dec 23, 2026 · in Spanish"
date: 2026-12-23
services: ["Complex systems", "Self-study guide"]
language: "Spanish"
featured: false
draft: false
---

Una epidemia, el tránsito de una ciudad, un mercado o una red eléctrica tienen algo en común: no alcanza con entender cada parte por separado. Lo que importa surge de cómo interactúan. Estudiar esos sistemas pide combinar matemática, programación, ciencias naturales, economía y criterio para decidir.

Esta guía propone cómo aprenderlo a tu ritmo, con recursos en su mayoría gratuitos. Hay dos maneras de recorrerla:

- **[Camino completo](#las-etapas):** nueve etapas, de la nivelación a un proyecto propio. Entre 3.800 y 6.000 horas. Para quien quiere una formación amplia y puede sostenerla durante años.
- **[Camino corto](#el-camino-corto):** la base matemática, el núcleo del tema y un proyecto. Entre 1.500 y 2.300 horas. Para quien quiere entender y construir modelos sin recorrer todas las áreas.

Los dos empiezan igual, así que no hace falta decidir hoy. Podés arrancar por el corto y seguir después.

## Por qué aprenderlo por cuenta propia

**Porque ayuda a mirar mejor.** Muchas discusiones cotidianas tratan de sistemas: por qué se forma un embotellamiento, cómo se propaga un rumor, por qué una medida bien intencionada produce lo contrario. Entender la retroalimentación, las redes y los umbrales no da todas las respuestas, pero mejora las preguntas.

**Porque cruza fronteras.** El tema toma ideas de la matemática, la biología, la computación y la economía. Quien estudia por su cuenta puede entrar por la puerta que más le interese y seguir el hilo hacia las demás.

**Porque se puede practicar en casa.** Con una computadora común y programas gratuitos alcanza para simular una epidemia, una bandada o un mercado, cambiar una regla y ver qué pasa.

**Porque la curiosidad es motivo suficiente.** No todo aprendizaje necesita terminar en un trabajo o un diploma.

### Personas que siguieron su curiosidad

La historia de la ciencia y la tecnología tiene ejemplos de gente que llegó lejos sin una carrera universitaria terminada:

- **Michael Faraday** fue aprendiz de encuadernador y leía los libros que encuadernaba. Tenía poca educación formal, y [descubrió la inducción electromagnética](https://mathshistory.st-andrews.ac.uk/Biographies/Faraday/), base de los generadores eléctricos.
- **Florentino Ameghino** se formó como maestro y estudió por su cuenta los fósiles de la zona de Luján. Llegó a ser [profesor universitario](https://www.encyclopedia.com/science/dictionaries-thesauruses-pictures-and-press-releases/ameghino-florentino) y [director del Museo de Historia Natural](https://www.biografiasyvidas.com/biografia/a/ameghino.htm).
- **Jane Jacobs** tomó cursos universitarios de los temas que le interesaban, [sin buscar un título](https://thecanadianencyclopedia.ca/en/article/jane-isabel-jacobs). En 1961 describió las ciudades como [problemas de complejidad organizada](https://www.resilience.org/stories/2016-05-11/organized-complexity/), y hoy se la lee en cursos de ciencias de la complejidad.
- **Walter Pitts** aprendió lógica y matemática por su cuenta y asistió a clases en Chicago sin estar inscripto. En 1943 publicó con Warren McCulloch el [primer modelo matemático de una red neuronal](https://machinelearning.uchicago.edu/history). Su [único título](https://en.wikipedia.org/wiki/Walter_Pitts), de nivel inicial, llegó como reconocimiento a ese trabajo.
- **Steve Jobs** dejó la universidad a los seis meses y siguió yendo un año y medio a las clases que le interesaban. [Él mismo contó](https://news.stanford.edu/stories/2005/06/youve-got-find-love-jobs-says) que una de ellas, de caligrafía, influyó en la tipografía de la Mac.

Son casos excepcionales, y se los recuerda por eso: no demuestran que una carrera universitaria esté de más. Tampoco llegaron solos. Faraday tuvo a Humphry Davy, Pitts a McCulloch, y casi todos pasaron por aulas, museos o laboratorios. Lo que comparten es más modesto y más imitable: leyeron mucho, practicaron, buscaron con quién conversar y no esperaron permiso para empezar.

## Qué es esta guía y qué no es

Es un orden posible para estudiar, con materiales, proyectos y formas de comprobar el avance. Para elegir los temas tomé como referencia el plan de la [Licenciatura en Sistemas Complejos](https://economicas.uba.ar/alumnos/sistemas-complejos/) de la Universidad de Buenos Aires, que los reúne en un solo programa.

**No reemplaza a una carrera universitaria.** No otorga un título ni habilita a ejercer nada. Tampoco reproduce lo que pasa en un aula: docentes que corrigen un error a tiempo, compañeros que discuten tu idea, trabajo en equipo, años de conversación. Si podés cursar una carrera universitaria, esta guía puede servirte de preparación o de complemento.

Es una iniciativa personal, nacida de la curiosidad, y no representa a la UBA. La selección de recursos y las horas estimadas son mías.

*Aclaración: soy egresado de la Facultad de Ciencias Económicas de la UBA (Licenciatura en Sistemas de Información) y candidato a magíster en Ciberdefensa y Ciberseguridad. También colaboro con [421](https://www.421.news/es/), una revista creada por Juan Ruocco. El director de la carrera es uno de sus dueños.*

## El mapa: ocho habilidades

Tres habilidades son lenguajes para describir, dos sirven para construir modelos y otras dos ponen esos modelos frente al mundo. La octava, el criterio, sostiene a todas. Cada grupo tiene un color, y las cajas de las etapas llevan el del grupo que predomina en ellas.

<picture>
<source media="(max-width: 640px)" srcset="/research/sistemas-complejos/mapa-habilidades-movil.svg" width="360" height="1044" />
<img src="/research/sistemas-complejos/mapa-habilidades.svg" alt="Mapa de las ocho habilidades: los lenguajes (matemática, incertidumbre, código) permiten construir modelos (sistemas, inteligencia artificial), que se contrastan con el mundo (físico y vivo, instituciones). Actuar con criterio sostiene todo." width="760" height="526" />
</picture>

<details class="fold" id="habilidades-en-texto">
<summary><span class="fold-label">Las ocho habilidades</span><h3>Ver la lista en texto</h3></summary>

1. **Modelar con matemática:** álgebra lineal, cálculo, ecuaciones diferenciales, métodos numéricos.
2. **Razonar con incertidumbre:** probabilidad, estadística, pronósticos, decisiones.
3. **Construir con código:** algoritmos, datos, redes, seguridad, verificación.
4. **Entender el mundo físico y vivo:** mecánica, energía, señales, evolución, ecología.
5. **Pensar en sistemas:** redes, emergencia, simulación, control.
6. **Trabajar con inteligencia artificial:** entrenar modelos, evaluarlos y conocer sus límites.
7. **Leer instituciones y economía:** historia, derecho, finanzas, teoría de juegos, geopolítica, negociación.
8. **Actuar con criterio:** argumentación, epistemología, ética, cultura, diseño.

</details>

## Cuánto tiempo lleva

A 15 horas por semana, el camino completo lleva de cinco años y medio a casi nueve; el corto, entre dos y algo más de tres.

El piso de 3.800 horas es una estimación mía y supone base previa y pocos ejercicios. El valor alto, 6.000, sale de la [norma argentina de créditos](https://www.argentina.gob.ar/normativa/nacional/norma-412332/texto), que pide para una carrera de grado al menos 240 créditos de 25 a 30 horas de trabajo cada uno. Las horas de cada etapa muestran ese rango.

**Casi nadie necesita hacer todo.** Después de la etapa 1 programás y manejás cálculo; después de la 3 leés estadística y modelos dinámicos; después de la 4 construís y criticás simulaciones. Cualquiera de esos puntos es un buen final.

Antes de comprometerte, probá seis semanas y medí tus horas reales. En los cursos abiertos de Harvard y el MIT, solo el 3,13 % de los inscriptos obtuvo el certificado en 2017-18 ([Reich y Ruipérez-Valiente, 2019](https://webs.um.es/jruiperez/papers/journals/2019_Science_MOOCPivot_postprint.pdf)).

**Sobre el idioma:** hasta la etapa 4 hay material en español para la mayoría de los temas. Desde la 5 hace falta leer en inglés. Podés medir tu nivel con [EF SET](https://www.efset.org/).

## Por dónde empezar

Probá resolver esto sin ayuda y arrancá en la primera etapa que te cueste:

- **[Etapa 0](#etapa-0):** resolver un sistema de dos ecuaciones y graficar una exponencial.
- **[Etapa 1](#etapa-1):** hallar el máximo de `x²·e^(−x)` para `x` positivo y escribir un programa que lo encuentre.
- **[Etapa 2](#etapa-2):** calcular los autovalores de una matriz de 2×2 y el gradiente de una función de dos variables.
- **[Etapa 3](#etapa-3):** explicar qué es un intervalo de confianza y analizar los equilibrios de `x' = r·x·(1 − x)`.

Si todo te sale, tenés la base matemática para la etapa 4. Pero estas preguntas no miden física, biología, historia ni argumentación: antes de saltear una etapa, comprobá que cumplís lo que pide su "Seguí cuando".

## Las etapas

Elegí **un recurso principal por tema**; el resto es para consultar. Los textos de instituciones y economía pueden ir en paralelo con la matemática, sin esperar a la etapa 6. Abrí cada caja para ver qué se aprende, con qué materiales, el proyecto y cuándo seguir.

<nav class="fold-index" id="indice-etapas" aria-label="Etapas">
<a class="tone-lenguajes" href="#etapa-0" title="Ponerse a punto">Etapa 0</a>
<a class="tone-lenguajes" href="#etapa-1" title="Los lenguajes básicos">Etapa 1</a>
<a class="tone-mundo" href="#etapa-2" title="El mundo físico y vivo">Etapa 2</a>
<a class="tone-lenguajes" href="#etapa-3" title="Incertidumbre y dinámica">Etapa 3</a>
<a class="tone-modelos" href="#etapa-4" title="El corazón del tema">Etapa 4</a>
<a class="tone-modelos" href="#etapa-5" title="Inteligencia artificial y sistemas confiables">Etapa 5</a>
<a class="tone-mundo" href="#etapa-6" title="Economía, instituciones y producto">Etapa 6</a>
<a class="tone-mundo" href="#etapa-7" title="Evidencia y finanzas">Etapa 7</a>
<a class="tone-criterio" href="#etapa-8" title="Un proyecto propio">Etapa 8</a>
</nav>

<details class="fold tone-lenguajes" id="etapa-0">
<summary><span class="fold-label">Etapa 0 · 215 a 340 h</span><h3>Ponerse a punto</h3></summary>

**Qué aprendés:** funciones, gráficos, primeros programas y nociones de economía.

**Con qué:**
- [Precálculo, de OpenStax](https://openstax.org/details/books/prec%C3%A1lculo-2ed) (español)
- [Curso de Python de la UNSAM](https://github.com/python-unsam/Programacion_en_Python_UNSAM) (español), primeras unidades
- [Tutorial oficial de Python](https://docs.python.org/es/3/tutorial/) (español)
- [La Economía, de CORE](https://books.core-econ.org/the-economy-v1/book/es/text/0-3-contents.html) (español), capítulos 1 a 4
- [Calling Bullshit](https://callingbullshit.org/) (inglés), para leer datos con espíritu crítico

**Proyecto:** modelá un problema cotidiano, como la espera del colectivo, y explicá en dos páginas tus supuestos.

**Seguí cuando** otra persona entienda tu informe sin que se lo expliques.

<nav class="fold-nav" aria-label="Navegación de la etapa 0">
<a href="#indice-etapas">↑ Todas las etapas</a>
<a href="#etapa-1">Etapa 1 →</a>
</nav>

</details>

<details class="fold tone-lenguajes" id="etapa-1">
<summary><span class="fold-label">Etapa 1 · 410 a 645 h</span><h3>Los lenguajes básicos</h3></summary>

**Qué aprendés:** cálculo de una variable, álgebra lineal, algoritmos, bases de datos y argumentación.

**Con qué:**
- Cálculo, de OpenStax: [volumen 1](https://openstax.org/details/books/c%C3%A1lculo-volumen-1) y [volumen 2](https://openstax.org/details/books/c%C3%A1lculo-volumen-2) (español)
- [Cálculo y Análisis, de Gabriel Larotonda](https://web.dm.uba.ar/files/publicaciones/Grado/fascgrado3.pdf), y [Álgebra lineal, de Jeronimo, Sabia y Tesauri](http://mate.dm.uba.ar/~jeronimo/algebra_lineal/AlgebraLineal.pdf) (español), de Exactas, UBA: más formales
- [Álgebra lineal, MIT 18.06SC](https://ocw.mit.edu/courses/18-06sc-linear-algebra-fall-2011/) (inglés)
- [Introducción a los algoritmos, MIT 6.006](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/) (inglés)
- [CS50 SQL](https://cs50.harvard.edu/sql/) (inglés) y [Pro Git](https://git-scm.com/book/es/v2) (español)
- [Uso de razón](http://www.usoderazon.com/) (español), sobre argumentos y falacias

**Proyecto:** un programa con base de datos, pruebas automáticas e historial en Git. Sumá un ensayo que defienda una posición y también la mejor versión de la contraria.

**Seguí cuando** apruebes un examen final de cálculo del MIT con tiempo y sin apuntes. Hay exámenes con solución en [18.01SC](https://ocw.mit.edu/courses/18-01sc-single-variable-calculus-fall-2010/). Además, otra persona tiene que poder usar tu programa sin tu ayuda.

<nav class="fold-nav" aria-label="Navegación de la etapa 1">
<a href="#etapa-0">← Etapa 0</a>
<a href="#indice-etapas">↑ Todas las etapas</a>
<a href="#etapa-2">Etapa 2 →</a>
</nav>

</details>

<details class="fold tone-mundo" id="etapa-2">
<summary><span class="fold-label">Etapa 2 · 590 a 925 h</span><h3>El mundo físico y vivo</h3></summary>

**Qué aprendés:** cálculo en varias variables, álgebra aplicada a datos, mecánica, termodinámica, evolución, ecología e historia de la tecnología.

**Con qué:**
- [Cálculo, volumen 3](https://openstax.org/details/books/c%C3%A1lculo-volumen-3) (español)
- [Álgebra lineal y Cálculo en varias variables, de Larotonda](https://web.dm.uba.ar/files/publicaciones/Grado/fascgrado13P.pdf) (español), de Exactas, UBA
- [Métodos matriciales, MIT 18.065](https://ocw.mit.edu/courses/18-065-matrix-methods-in-data-analysis-signal-processing-and-machine-learning-spring-2018/) (inglés)
- [Física universitaria, volumen 1](https://openstax.org/details/books/f%C3%ADsica-universitaria-volumen-1) (español) y las [simulaciones de PhET](https://phet.colorado.edu/es/) (español)
- [Evolución 101, Berkeley](https://evolution.berkeley.edu/evolucion-101/) y [Ecología de poblaciones, UNLP](https://libros.unlp.edu.ar/index.php/unlp/catalog/book/2639) (español)
- [Evolución y ecología, Yale](https://oyc.yale.edu/ecology-and-evolutionary-biology/eeb-122) (inglés)
- [El pensamiento latinoamericano en ciencia, tecnología y desarrollo](https://repositorio.esocite.la/345/), compilado por Jorge Sabato (español)
- [Tecnología en la historia, MIT STS.001](https://ocw.mit.edu/courses/sts-001-technology-in-american-history-spring-2006/) (inglés), centrado en Estados Unidos

**Proyecto:** simulá una epidemia o una población. Pedile a alguien que intente romper tu programa y escribí qué falló y por qué. Sumá un experimento casero, como medir un péndulo, y estimá tu error: las simulaciones no enseñan a medir.

**Seguí cuando** resuelvas un examen de cálculo en varias variables, estimes el orden de magnitud de cinco cantidades físicas antes de buscarlas y puedas explicar por escrito un caso de selección natural.

<nav class="fold-nav" aria-label="Navegación de la etapa 2">
<a href="#etapa-1">← Etapa 1</a>
<a href="#indice-etapas">↑ Todas las etapas</a>
<a href="#etapa-3">Etapa 3 →</a>
</nav>

</details>

<details class="fold tone-lenguajes" id="etapa-3">
<summary><span class="fold-label">Etapa 3 · 515 a 810 h</span><h3>Incertidumbre y dinámica</h3></summary>

**Qué aprendés:** probabilidad, estadística, ecuaciones diferenciales, electricidad, señales y filosofía de la ciencia.

**Con qué:**
- [Stat 110, Harvard](https://www.youtube.com/playlist?list=PL2SOU6wwxB0uwwH80KTQ6ht66KWxbzTIo) (inglés) y [Viendo la teoría](https://seeing-theory.brown.edu/es.html) (español)
- [Probabilidad y estadística elementales, de Ricardo Maronna](https://libros.unlp.edu.ar/index.php/unlp/catalog/book/1467), UNLP, y [Introducción a la ciencia de datos, de Rafael Irizarry](https://rafalab.dfci.harvard.edu/dslibro/) (español)
- [Ecuaciones diferenciales ordinarias, de Stephen Wiggins](https://espanol.libretexts.org/Bookshelves/Matematicas/Ecuaciones_diferenciales/Libro%3A_Ecuaciones_Diferenciales_Ordinarias_(Wiggins)) (español, traducción de LibreTexts)
- [Notes on Diffy Qs](https://www.jirka.org/diffyqs/) y las [clases de Steven Strogatz](https://www.youtube.com/playlist?list=PLbN57C5Zdl6j_qJA-pARJnKsmROzPnO9V) (inglés)
- [Física universitaria, volumen 2](https://openstax.org/details/books/f%C3%ADsica-universitaria-volumen-2) (español), que incluye termodinámica, y [Think DSP](https://greenteapress.com/wp/think-dsp/) (inglés)
- [Señales y Sistemas, Universidad Carlos III](https://ocw.uc3m.es/course/view.php?id=176) (español)
- [Complejidad, Diccionario Interdisciplinar Austral](https://dia.austral.edu.ar/Complejidad) (español)
- [Los modelos en la ciencia, Enciclopedia de Stanford](https://plato.stanford.edu/entries/models-science/) (inglés)

**Proyecto:** hacé 30 pronósticos con probabilidad durante tres meses y medí tu acierto. [Metaculus](https://www.metaculus.com/) es un buen lugar para practicar.

**Seguí cuando** resuelvas un examen de probabilidad y otro de ecuaciones diferenciales, y puedas separar correlación de causalidad en tres noticias reales.

<nav class="fold-nav" aria-label="Navegación de la etapa 3">
<a href="#etapa-2">← Etapa 2</a>
<a href="#indice-etapas">↑ Todas las etapas</a>
<a href="#etapa-4">Etapa 4 →</a>
</nav>

</details>

<details class="fold tone-modelos" id="etapa-4">
<summary><span class="fold-label">Etapa 4 · 475 a 745 h</span><h3>El corazón del tema</h3></summary>

**Qué aprendés:** redes, emergencia, modelos basados en agentes, decisión, optimización y sistemas computacionales.

**Con qué:**
- [Complejidad explicada](https://complexityexplained.github.io/ComplexityExplained%5BSpanish%5D.pdf) (español), un folleto breve para empezar
- [Introducción al modelado y análisis de sistemas complejos, de Hiroki Sayama](https://espanol.libretexts.org/Bookshelves/Matematicas/Computacion_Cientifica_Simulaciones_y_Modelado/Libro%3A_Introducci%C3%B3n_al_Modelado_y_An%C3%A1lisis_de_Sistemas_Complejos_(Sayama)) (español, traducción de LibreTexts)
- [Modelación basada en agentes](https://bookdown.org/jamelende/LibroMobaBookDown/), con NetLogo, y [su comparación con la dinámica de sistemas](https://www.redalyc.org/pdf/2971/297124024004.pdf) (español)
- [Complejidad y sistemas complejos: un acercamiento multidimensional](https://copitarxives.fisica.unam.mx/TS0013ES/TS0013ES.pdf), CopIt-arXives, UNAM (español)
- [¿Catástrofe o nueva sociedad?](https://idrc-crdi.ca/sites/default/files/openebooks/144-2/index.html) (español), el modelo mundial que hizo la Fundación Bariloche en los años setenta
- [Introduction to Complexity, Santa Fe Institute](https://www.complexityexplorer.org/courses/185-introduction-to-complexity) (inglés)
- [Network Science, de Barabási](https://networksciencebook.com/) (inglés)
- [NetLogo](https://www.netlogo.org/) o [Mesa](https://mesa.readthedocs.io/), para simular
- [Algorithms for Decision Making](https://algorithmsbook.com/) (inglés)
- [Elementos de cálculo numérico, de Durán, Lassalle y Rossi](https://www.fiq.unl.edu.ar/depto-mate/pmorin/Calculo-Numerico-I-2008/apunte-calculo-numerico-UBA.pdf) (español)
- [Fundamentos de sistemas operativos, de Gunnar Wolf y otros](https://sistop.org/), UNAM (español)
- [Fundamentals of Numerical Computation](https://fncbook.com/) (inglés)
- [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/) (inglés)

**Proyecto:** un modelo de agentes sobre un problema cercano, como el tránsito o el uso del agua. Probá qué regla mejora el resultado y qué tan sensible es a tus supuestos.

**Seguí cuando** otra persona pueda reproducir tus resultados y vos puedas decir qué no predice el modelo.

<nav class="fold-nav" aria-label="Navegación de la etapa 4">
<a href="#etapa-3">← Etapa 3</a>
<a href="#indice-etapas">↑ Todas las etapas</a>
<a href="#etapa-5">Etapa 5 →</a>
</nav>

</details>

<details class="fold tone-modelos" id="etapa-5">
<summary><span class="fold-label">Etapa 5 · 445 a 695 h</span><h3>Inteligencia artificial y sistemas confiables</h3></summary>

**Qué aprendés:** aprendizaje automático, redes profundas, control, verificación y análisis de riesgos.

**Con qué:**
- [An Introduction to Statistical Learning](https://www.statlearning.com/) (inglés) y el [curso intensivo de Google](https://developers.google.com/machine-learning/crash-course?hl=es) (español)
- [Dive into Deep Learning](https://es.d2l.ai/) y [Aprendizaje automático interpretable, de Christoph Molnar](https://fedefliguer.github.io/AAI/) (español)
- [Zero to Hero, de Andrej Karpathy](https://karpathy.ai/zero-to-hero.html) (inglés)
- [Understanding Deep Learning](https://udlbook.github.io/udlbook/) (inglés)
- [Feedback Systems, de Åström y Murray](https://fbswiki.org/wiki/index.php/FBS) (inglés)
- [Learn TLA+](https://learntla.com/) (inglés)

**Proyecto:** un asistente que responda sobre un conjunto de documentos, con pruebas, monitoreo y un análisis de riesgos.

**Seguí cuando** puedas mostrar con datos en qué casos tu asistente debería callarse o pedir revisión.

<nav class="fold-nav" aria-label="Navegación de la etapa 5">
<a href="#etapa-4">← Etapa 4</a>
<a href="#indice-etapas">↑ Todas las etapas</a>
<a href="#etapa-6">Etapa 6 →</a>
</nav>

</details>

<details class="fold tone-mundo" id="etapa-6">
<summary><span class="fold-label">Etapa 6 · 505 a 790 h</span><h3>Economía, instituciones y producto</h3></summary>

**Qué aprendés:** regulación, derecho público, teoría de juegos, diseño institucional, relaciones internacionales, producto y negociación.

**Con qué:**
- [Economía y políticas públicas, CORE](https://books.core-econ.org/the-economy-v1/book/es/text/22.html) (español)
- [Tratado de derecho administrativo, de Agustín Gordillo](https://www.gordillo.com/tomo1.php) (español)
- [Interacciones sociales, CORE](https://books.core-econ.org/the-economy-v1/book/es/text/04.html) (español), como entrada a la teoría de juegos
- [Teoría de juegos, Yale](https://oyc.yale.edu/economics/econ-159) (inglés)
- [J-PAL](https://www.povertyactionlab.org/es), sobre políticas evaluadas
- [Rupturas y oportunidades, CEPAL](https://repositorio.cepal.org/server/api/core/bitstreams/93ad974b-dbf4-41ee-8026-ecc18557c710/content), y [Las cruzadas tecnológicas en América Latina, de Bernabé Malacalza](https://fundacioncarolina.es/wp-content/uploads/2025/04/AC-3-2025.pdf) (español)
- [Política exterior, MIT 17.40](https://ocw.mit.edu/courses/17-40-american-foreign-policy-past-present-and-future-fall-2017/) (inglés), centrado en Estados Unidos
- [Shape Up](https://basecamp.com/shapeup) y [Power and Negotiation, MIT 15.665](https://ocw.mit.edu/courses/15-665-power-and-negotiation-spring-2014/) (inglés)

**Proyecto:** rediseñá una regla concreta, como la asignación de turnos en un club o una biblioteca. Entrevistá a cinco personas afectadas y proponé una prueba piloto. Antes de cada entrevista explicá para qué es, pedí consentimiento y guardá solo los datos necesarios.

**Seguí cuando** alguien que conozca el tema haya criticado tu propuesta y la hayas mejorado.

<nav class="fold-nav" aria-label="Navegación de la etapa 6">
<a href="#etapa-5">← Etapa 5</a>
<a href="#indice-etapas">↑ Todas las etapas</a>
<a href="#etapa-7">Etapa 7 →</a>
</nav>

</details>

<details class="fold tone-mundo" id="etapa-7">
<summary><span class="fold-label">Etapa 7 · 305 a 480 h</span><h3>Evidencia y finanzas</h3></summary>

**Qué aprendés:** inferencia causal, diseño experimental, valuación, dinero y bancos.

**Con qué:**
- [La evaluación de impacto en la práctica, Banco Mundial](https://openknowledge.worldbank.org/entities/publication/ebbe3565-69ff-5fe2-b65d-11329cf45293) (PDF en español en la ficha)
- [Métodos de evaluación de impacto](https://bookdown.org/victor_morales/ImpactEvaluation/) (español), notas en línea
- [The Effect](https://theeffectbook.net/) (inglés)
- [Teoría de las finanzas, MIT 15.401](https://ocw.mit.edu/courses/15-401-finance-theory-i-fall-2008/) (inglés)
- [Dinero y bancos, CORE](https://books.core-econ.org/the-economy-v1/book/es/text/10.html) (español)

**Proyecto:** replicá un estudio publicado con sus datos y escribí la propuesta de tu proyecto final. Incluí qué resultado te haría abandonarlo.

**Seguí cuando** dos personas ajenas al proyecto hayan revisado la propuesta.

<nav class="fold-nav" aria-label="Navegación de la etapa 7">
<a href="#etapa-6">← Etapa 6</a>
<a href="#indice-etapas">↑ Todas las etapas</a>
<a href="#etapa-8">Etapa 8 →</a>
</nav>

</details>

<details class="fold tone-criterio" id="etapa-8">
<summary><span class="fold-label">Etapa 8 · 365 a 570 h</span><h3>Un proyecto propio</h3></summary>

**Qué aprendés:** a sostener un trabajo largo, evaluar sus consecuencias y defenderlo.

**Con qué:**
- [The Turing Way](https://book.the-turing-way.org/) (inglés), para trabajar de forma reproducible
- [Recomendación de la UNESCO sobre la ética de la IA](https://unesdoc.unesco.org/ark:/48223/pf0000381137_spa) (español)
- [Fundamentos de la teoría social, Yale](https://oyc.yale.edu/sociology/socy-151) (inglés)
- [Filosofía de la tecnología](https://plato.stanford.edu/entries/technology/) y [juicio estético](https://plato.stanford.edu/entries/aesthetic-judgment/), Enciclopedia de Stanford (inglés)

**Proyecto:** una investigación, un sistema o una iniciativa. Presentalo ante tres personas: una técnica, una de ciencias sociales y una afectada por el problema.

**Terminaste cuando** puedas explicar qué funcionó, qué no y cuáles son los límites. Un resultado negativo bien documentado también vale.

<nav class="fold-nav" aria-label="Navegación de la etapa 8">
<a href="#etapa-7">← Etapa 7</a>
<a href="#indice-etapas">↑ Todas las etapas</a>
<a href="#el-camino-corto">El camino corto →</a>
</nav>

</details>

## El camino corto

Estos temas concentran lo central en 1.500 a 2.300 horas. Los materiales están en las etapas de arriba; entre paréntesis va dónde encontrarlos:

1. **Base:** cálculo, álgebra lineal y programación (etapas [1](#etapa-1) y [2](#etapa-2)).
2. **Incertidumbre y dinámica:** probabilidad, ecuaciones diferenciales y filosofía de la ciencia ([etapa 3](#etapa-3)).
3. **Núcleo:** sistemas complejos, decisión, aprendizaje automático y teoría de juegos (etapas [4](#etapa-4), [5](#etapa-5) y [6](#etapa-6)).
4. **Evidencia:** los primeros capítulos de inferencia causal, para comprobar y no solo modelar ([etapa 7](#etapa-7)).
5. **Un proyecto integrador,** como el de la [etapa 4](#etapa-4).

Dejás afuera la física, la biología, el derecho, las finanzas y el control. Siempre podés volver.

## Leé también a los críticos

Este campo tiene discusiones abiertas, y algunos recursos de la guía son parte de ellas:

- **Redes libres de escala.** Son centrales en el libro de Barabási. [Broido y Clauset](https://www.nature.com/articles/s41467-019-08746-5) analizaron casi mil redes y hallaron que, en sentido fuerte, son raras (inglés).
- **La teoría de Rolando García.** Es una referencia latinoamericana sobre sistemas complejos. [Leonardo Rodríguez Zoya](https://www.redalyc.org/journal/598/59856878004/59856878004.pdf) la discute y propone cómo seguir (español).
- **Los modelos mismos.** El de Bariloche respondió a otro modelo mundial, partiendo de supuestos distintos. Compararlos enseña que elegir supuestos también es tomar posición.

En cada caso, preguntate qué evidencia te haría cambiar de opinión.

## Cómo compensar, en parte, la falta de aula

Estudiar solo tiene un riesgo: creer que entendiste. Estas prácticas ayudan:

- **Buscá compañía.** Dos o tres personas con un encuentro semanal cambian mucho la experiencia.
- **Rendí exámenes de verdad,** con tiempo, sin apuntes y con solución para corregir.
- **Pedí críticas** a gente que sepa más que vos y a gente que no sepa nada del tema.
- **Explicá en voz alta.** Si no podés enseñarlo, todavía no está.
- **Repasá.** Reservá una de cada seis semanas para rehacer ejercicios viejos sin mirar.
- **Usá la IA después de intentar.** Primero resolvé solo, después pedile que critique tu respuesta y verificá lo que diga. En un [experimento con estudiantes secundarios](https://chibe.upenn.edu/publications/generative-ai-without-guardrails-can-harm-learning-evidence-from-high-school-mathematics), quienes practicaron con un chat sin restricciones rindieron después un 17 % peor que quienes no lo usaron (inglés).

Nada de esto equivale a tener docentes y compañeros. Acerca un poco.

## Fuentes y alcance

Hago este recorrido por puro interés intelectual, sin pretensión de competir con ninguna persona o institución. Lo comparto por si le sirve a alguien más.

Las áreas de estudio surgen del [plan publicado por la Facultad de Ciencias Económicas de la UBA](https://economicas.uba.ar/alumnos/sistemas-complejos/) y del [documento del plan de estudios difundido por la dirección de la carrera](https://federicocarrone.com/licenciatura-sistemas-complejos/plan.pdf). El orden de las etapas, los recursos, los proyectos y las horas son una propuesta personal.

Cubrir los mismos temas no equivale a alcanzar la misma profundidad, y nadie externo certificó este recorrido.

Los enlaces funcionaban en diciembre de 2026. No recorrí cada curso completo: los elegí por su contenido y por ser accesibles. Para información oficial sobre la carrera, consultá a la Facultad.

Preparé esta guía con ayuda de Claude, el asistente de IA de Anthropic.
