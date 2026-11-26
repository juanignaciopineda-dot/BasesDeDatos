# Guía de ejercicios — Bases de Datos

Compilación de ejercicios de **diseño conceptual (modelo E/R)** y de **consultas SQL sobre la base de datos Sakila**, con sus soluciones.

**Fuentes:**

- *Diseño de Bases de Datos: Problemas Resueltos* — De Miguel, Martínez, Castro, Cavero, Cuadra, Iglesias y Nieto (Ed. Ra-Ma, 2001). Capítulo 1: "Diseño Conceptual: Modelo E/R".
- `Ejercicios_Sakila.html` — 70 ejercicios extraídos de bibliografía clásica de Bases de Datos.
- `Ejercicios_Consolidados_Sakila.html` — 25 ejercicios provenientes de parciales de la cátedra.

---

## Índice

- [Parte I — Diseño conceptual: Modelo E/R](#parte-i--diseño-conceptual-modelo-er)
  - [Problema 1: Habitantes y municipios](#problema-1-habitantes-y-municipios)
  - [Problema 2: Cursos de formación](#problema-2-cursos-de-formación)
  - [Problema 3: Campeonato de ajedrez](#problema-3-campeonato-de-ajedrez)
  - [Problema 4: Energía eléctrica](#problema-4-energía-eléctrica)
  - [Problema 5: Conflictos bélicos](#problema-5-conflictos-bélicos)
  - [Problema 6: Gestión de nóminas](#problema-6-gestión-de-nóminas)
  - [Problema 7: Entorno de ejecución](#problema-7-entorno-de-ejecución)
  - [Problema 8: Organizaciones No Gubernamentales](#problema-8-organizaciones-no-gubernamentales)
  - [Problema 9: Administración de fincas](#problema-9-administración-de-fincas)
  - [Problema 10: Venta de cocinas](#problema-10-venta-de-cocinas)
  - [Problema 11: Alquiler de vehículos](#problema-11-alquiler-de-vehículos)
  - [Problema 12: Empresa numismática](#problema-12-empresa-numismática)
  - [Problema 13: Parques naturales](#problema-13-parques-naturales)
  - [Problema 14: Gestión de hospitales](#problema-14-gestión-de-hospitales)
  - [Problema 15: Olimpiadas de invierno](#problema-15-olimpiadas-de-invierno)
- [Parte II — Consultas SQL sobre Sakila](#parte-ii--consultas-sql-sobre-sakila)
  - [Sección A — Ejercicios bibliográficos](#sección-a--ejercicios-bibliográficos)
    - [Nivel 1: Básico (A1–A30)](#nivel-1-básico-a1a30)
    - [Nivel 2: Intermedio (A31–A50)](#nivel-2-intermedio-a31a50)
    - [Nivel 3: Avanzado (A51–A70)](#nivel-3-avanzado-a51a70)
  - [Sección B — Ejercicios de parciales](#sección-b--ejercicios-de-parciales)
    - [Nivel 1: Básico (B1–B6)](#nivel-1-básico-b1b6)
    - [Nivel 2: Intermedio (B7–B15)](#nivel-2-intermedio-b7b15)
    - [Nivel 3: Avanzado (B16–B24)](#nivel-3-avanzado-b16b24)

---

# Parte I — Diseño conceptual: Modelo E/R

Problemas del Capítulo 1 de *Diseño de Bases de Datos: Problemas Resueltos* (De Miguel, Martínez y otros — Ed. Ra-Ma). Se usa el **modelo E/R extendido**: cardinalidades mínimas y máximas, entidades débiles (dependencia en existencia y en identificación), generalizaciones/jerarquías, atributos multivaluados, compuestos, opcionales y derivados.

> **Nota sobre la notación de cardinalidades.** Acá las cardinalidades se escriben **junto a la entidad a la que describen**: `PERSONA (1,1)` en la interrelación *Habita* significa "una persona habita como mínimo en una vivienda y como máximo en una". En las figuras del libro esa misma etiqueta aparece dibujada **del lado opuesto** del rombo (convención "mirar a través"), así que si comparás con el PDF vas a ver los pares cruzados. La prosa del libro usa siempre el sentido que se usa acá.
>
> **Nota sobre los diagramas.** Los esquemas E/R del libro son figuras escaneadas y no se pueden reproducir en Markdown. Cada solución se transcribe como especificación textual (entidades, atributos, identificadores, interrelaciones y cardinalidades) y se indica el número de figura para consultarla en el PDF.

---

## Problema 1: Habitantes y municipios

### Enunciado

Supongamos el siguiente universo del discurso sobre municipios, viviendas y personas. Cada persona sólo puede habitar en una vivienda y estar empadronada en un municipio, pero puede ser propietaria de varias viviendas. Nos interesa también conocer las personas que dependen del Cabeza de Familia (C.F.). Se indicarán los supuestos semánticos que se consideren oportunos para justificar todas las decisiones de diseño.

### Discusión del enunciado

Se sigue la guía metodológica para diseñadores inexpertos expuesta en la introducción del capítulo.

**1.er paso — Listas de conceptos candidatos.** Elaborar las listas de conceptos candidatos a ser entidades e interrelaciones, indicando también los conceptos que no se sabe cómo catalogar.

| Entidades | Interrelaciones |
|---|---|
| MUNICIPIO | **Habita** entre *PERSONA* y *VIVIENDA* |
| VIVIENDA | **Empadronada** entre *PERSONA* y *MUNICIPIO* |
| PERSONA | **Propiedad** entre *PERSONA* y *VIVIENDA* |

Concepto sin catalogar: **¿CABEZA DE FAMILIA?** No se sabe aún cómo representarlo (en realidad es también una Persona); la clasificación se deja para el paso siguiente.

**2.º paso — Matriz Entidades/Entidades** (figura 1.4), analizando los supuestos explícitos del enunciado y los implícitos o de sentido común.

*A) Supuestos dados en el enunciado:*

- Cada PERSONA sólo puede HABITAR en una VIVIENDA → interrelación **Habita** (1:?) entre *PERSONA* y *VIVIENDA*.
- Cada PERSONA puede ser PROPIETARIA de más de una VIVIENDA → interrelación **Propiedad** (?:N) entre *PERSONA* y *VIVIENDA*.
- Las PERSONAS dependen del cabeza de familia → interrelación **C.F.** (?:?) entre *PERSONA* y *PERSONA*.
- Una PERSONA está empadronada en un único MUNICIPIO → interrelación **Empadronada** (1:N) entre *PERSONA* y *MUNICIPIO*.

*B) Supuestos no dados en el enunciado:*

- En una VIVIENDA pueden HABITAR muchas PERSONAS (supuesto lógico del mundo real) → **Habita** (1:N).
- Una VIVIENDA puede ser PROPIEDAD de muchas PERSONAS (supuesto legal) → **Propiedad** (M:N).
- Una PERSONA sólo puede tener un cabeza de familia y un cabeza de familia puede serlo de varias PERSONAS → **C.F.** (1:N) entre *PERSONA* y *PERSONA*.
- Un MUNICIPIO puede tener muchas VIVIENDAS y una VIVIENDA pertenece a un solo MUNICIPIO → **Está_En** (N:1) entre *MUNICIPIO* y *VIVIENDA*.

**3.er paso — Versión preliminar del esquema E/R** (figura 1.5), con las cardinalidades máximas.

**4.º paso — Análisis de las cardinalidades mínimas** (figura 1.6):

- **C.F.**: una PERSONA tiene obligatoriamente como mínimo una PERSONA que es Cabeza de Familia, y una PERSONA que es Cabeza de Familia puede que no tenga ninguna persona a su cargo.
- **Habita**: una PERSONA habita como mínimo en una VIVIENDA, y en una VIVIENDA puede que no habite ninguna PERSONA.
- **Propiedad**: una PERSONA puede que no sea propietaria de ninguna VIVIENDA, y una VIVIENDA puede que no sea propiedad de ninguna PERSONA (una vivienda podría ser propiedad de una empresa, por ejemplo).
- **Empadronada**: una PERSONA está empadronada como mínimo en un MUNICIPIO (y como máximo también), y en un MUNICIPIO como mínimo está empadronada una PERSONA.
- **Está_En**: una VIVIENDA está en un único MUNICIPIO, y en un MUNICIPIO hay como mínimo una VIVIENDA.

**5.º paso — Análisis de redundancias.** Existen dos ciclos en el esquema:

- *Ciclo 1:* **Propiedad**, **Está_En** y **Empadronada**. No hay redundancia: **Propiedad** no es semánticamente equivalente a la composición de **Está_En** y **Empadronada**, puesto que poseer o no una vivienda no influye en si la persona reside en el municipio en el que se encuentra la vivienda.
- *Ciclo 2:* **Habita**, **Está_En** y **Empadronada**. Las tres sí están semánticamente relacionadas (suponiendo que las personas habitan en los municipios en los que están empadronadas), así que hay que analizarlas una por una:
  - **Habita** *no se puede eliminar*: a partir de **Está_En** se obtiene el municipio de la vivienda y con **Empadronada** las personas empadronadas en ese municipio, pero no se sabría qué personas habitan en *esa* vivienda, sino en todas las viviendas del municipio.
  - **Está_En** *no se puede eliminar*: para conocer en qué municipio está una vivienda, a partir de **Habita** se obtienen las personas que habitan en ella; sin embargo, en una vivienda puede no habitar nadie (cardinalidad mínima 0), con lo que no se alcanza **Empadronada**.
  - **Empadronada** *sí es redundante y se elimina*: el municipio en que está empadronada una persona se obtiene mediante **Habita** (vivienda en que habita) y **Está_En** (municipio de esa vivienda); y en sentido inverso, las personas empadronadas en un municipio se obtienen con **Está_En** (viviendas del municipio) y **Habita** (personas que viven en ellas).

### Propuesta de solución

Esquema E/R definitivo — **figura 1.7** (sin redundancias):

**Entidades**

- **PERSONA**
- **VIVIENDA**
- **MUNICIPIO**

**Interrelaciones**

| Interrelación | Entre | Cardinalidades | Semántica |
|---|---|---|---|
| **C.F.** (reflexiva) | PERSONA – PERSONA | persona a cargo (1,1) / cabeza de familia (0,n) | Toda persona tiene un cabeza de familia; un cabeza de familia puede no tener personas a cargo |
| **Habita** | PERSONA – VIVIENDA | PERSONA (1,1) / VIVIENDA (0,n) | Cada persona habita en una única vivienda; en una vivienda puede no habitar nadie |
| **Propiedad** | PERSONA – VIVIENDA | PERSONA (0,n) / VIVIENDA (0,n) | N:M; una persona puede no ser propietaria de ninguna vivienda y viceversa |
| **Está_En** | VIVIENDA – MUNICIPIO | VIVIENDA (1,1) / MUNICIPIO (1,n) | Una vivienda está en un único municipio; un municipio tiene al menos una vivienda |

La interrelación **Empadronada** se elimina por redundante (paso 5).

### Supuestos semánticos complementarios y semántica no reflejada

Toda la semántica del problema ha sido reflejada, y no ha sido necesario realizar supuestos adicionales.

---

## Problema 2: Cursos de formación

### Enunciado

El departamento de formación de una empresa desea construir una base de datos para planificar y gestionar la formación de sus empleados.

La empresa organiza cursos internos de formación de los que se desea conocer el código de curso, el nombre, una descripción, el número de horas de duración y el coste del curso.

Un curso puede tener como prerrequisito haber realizado otro(s) previamente, y, a su vez, la realización de un curso puede ser prerrequisito de otros. Un curso que es un prerrequisito de otro puede serlo de forma obligatoria o sólo recomendable.

Un mismo curso tiene diferentes ediciones, es decir, se imparte en diferentes lugares, fechas y con diferentes horarios (intensivo, de mañana o de tarde). En una misma fecha de inicio sólo puede impartirse una edición de un curso.

Los cursos se imparten por personal de la propia empresa.

De los empleados se desea almacenar su código de empleado, nombre y apellidos, dirección, teléfono, NIF (Número de Identificación Fiscal), fecha de nacimiento, nacionalidad, sexo, firma y salario, así como si está o no capacitado para impartir cursos.

Un mismo empleado puede ser docente en una edición de un curso y alumno en otra edición, pero nunca puede ser ambas cosas a la vez (en una misma edición de curso o lo imparte o lo recibe).

### Discusión del enunciado

**PARTE 1** — *"La empresa organiza cursos internos de formación de los que se desea conocer el código de curso, el nombre, una descripción, el número de horas de duración y el coste del curso."*
*"Un curso puede tener como prerrequisito haber realizado otro(s) previamente, y, a su vez, la realización de un curso puede ser prerrequisito de otros. Un curso que es un prerrequisito de otro puede serlo de forma obligatoria o sólo recomendable."*

Cada curso de formación será una entidad: *CURSO* tiene un "Código" que lo identifica, y como atributos el "Nombre" (que además se considera único, es decir, es un **identificador alternativo**), una "Descripción", el número de horas de "Duración" y su "Coste".

Para modelar que un curso puede ser prerrequisito de otros **no se puede usar un atributo**, ya que un curso puede ser prerrequisito de varios. Se representa mediante una **interrelación reflexiva** en la entidad *CURSO*, con cardinalidades mínimas y máximas (0,n) en ambos sentidos:

- Un curso puede ser prerrequisito de ninguno o de varios otros cursos.
- Un curso puede tener como prerrequisito haber cursado previamente ninguno o varios cursos.

El atributo que indica la obligatoriedad ha de figurar **en la interrelación**, y no en la entidad, ya que no es propio del curso el ser obligatorio o recomendable, sino de un curso con respecto a otro del que es prerrequisito (figura 1.8).

**PARTE 2** — *"Un mismo curso tiene diferentes ediciones, es decir, se imparte en diferentes lugares, fechas y con diferentes horarios (intensivo, de mañana o de tarde). En una misma fecha de inicio sólo puede impartirse una edición de un curso."*

Puesto que en una misma fecha sólo puede comenzar una única edición del mismo curso, basta con la fecha (junto con el código del curso) para identificarla. Por lo tanto, una *EDICIÓN* será una **entidad débil** con **dependencia en identificación** respecto de *CURSO* (interrelación **Impartido**). Las cardinalidades con respecto a *CURSO* serán (1,1), ya que toda edición lo es de uno y sólo un curso (además, toda dependencia en identificación ha de tener cardinalidades (1,1) con respecto a la entidad regular).

La cardinalidad máxima de una edición con respecto a un curso será *n* (puede haber distintas ediciones de un mismo curso). En cuanto a la mínima, sería 0 si pueden existir cursos de los que no se haya impartido ninguna edición, y 1 si todo curso ha de tener al menos una edición. **Se elige la cardinalidad menos restrictiva, 0**, para permitir que la empresa tenga planificados cursos de los que todavía no se haya celebrado ninguna edición (figura 1.9).

**PARTE 3** — *"Los cursos se imparten por personal de la propia empresa."*
*"De los empleados se desea almacenar su código de empleado, nombre y apellidos, dirección, teléfono, NIF (Número de Identificación Fiscal), fecha de nacimiento, nacionalidad, sexo, firma y salario, así como si está o no capacitado para impartir cursos."*
*"Un mismo empleado puede ser docente en una edición de un curso y alumno en otra edición, pero nunca puede ser ambas cosas a la vez (en una misma edición de curso o lo imparte o lo recibe)."*

Se tendrá una entidad *EMPLEADO*, con "Código de Empleado" como identificador principal y "NIF" como **identificador alternativo**, además de "Teléfono", "Fecha de Nacimiento", "Nacionalidad", etc., y un atributo que especifica si un empleado está o no "Capacitado" para impartir cursos.[^cap]

[^cap]: La capacitación depende únicamente del empleado. Podría plantearse una ampliación del problema en la que la capacitación dependiera no sólo del empleado sino también de cada curso.

El libro discute cuatro alternativas para modelar la participación de los empleados en las ediciones:

1. **Figura 1.10 — una única interrelación Participa** entre *EMPLEADO* y *EDICIÓN*, N:M, con un atributo "Participación" de valores "Docente"/"Alumno". Recoge que en un curso un empleado sólo participa como docente o como alumno, pero **no** recoge: (a) que un empleado no capacitado no pueda participar como docente; (b) que en una edición deba haber al menos un alumno y un docente (sólo exige que haya un participante).
2. **Figura 1.11 — dos interrelaciones, Imparte y Recibe.** Así se resuelve que en una edición deba haber un docente y al menos un alumno. Pero sigue sin impedirse que empleados no capacitados impartan cursos y, además, se introduce un problema nuevo que la figura 1.10 sí resolvía: que en una misma edición un mismo empleado participe como docente y como alumno. Esto **no** se resolvería con una restricción de exclusividad sobre *EMPLEADO*, porque eso significaría que un empleado o siempre es alumno o siempre es profesor.
3. **Figura 1.12 — jerarquía de empleados + dos interrelaciones.** Se añade una jerarquía (*CAPACITADO* y *NO_CAPACITADO*) con atributo discriminante "Capacitado", y las interrelaciones **Imparte** (desde *CAPACITADO*) y **Recibe** (desde *EMPLEADO*). Resuelve los dos aspectos que no recogía la figura 1.10, pero sigue sin impedir que un mismo empleado participe en la misma edición como alumno y como docente. Para resolverlo se exige que una ocurrencia de **Recibe** no aparezca en **Imparte** y viceversa: una **restricción de exclusión** (notación procedente de los modelos de objetos).

### Propuesta de solución

Se elige la opción de la **figura 1.12**, por ser la que más semántica recoge. El esquema definitivo es la **figura 1.13**.

**Entidades**

| Entidad | Atributos |
|---|---|
| **CURSO** | `Código_curso` (identificador principal), `Nombre` (identificador alternativo), `Descripción`, `Duración`, `Coste` |
| **EDICIÓN** (débil, dependencia en identificación de CURSO) | `Fecha` de inicio + código de curso como identificación; `Id_Edición`, `Lugar`, `Horario` |
| **EMPLEADO** | `Código_empleado` (identificador principal), `NIF` (identificador alternativo), `Nombre`, `Apellidos`, `Dirección`, `Teléfono`, `Fecha_nac`, `Nacionalidad`, `Sexo`, `Firma`, `Salario`, `Capacitado` (discriminante) |
| **CAPACITADO** / **NO_CAPACITADO** | Subtipos de EMPLEADO; jerarquía con atributo discriminante "Capacitado", **exclusiva** y con cardinalidades (0,1) en cada subtipo |

**Interrelaciones**

| Interrelación | Entre | Cardinalidades | Semántica |
|---|---|---|---|
| **Prerrequisito** (reflexiva, N:M) | CURSO – CURSO | (0,n) / (0,n) | Con atributo `Obligatorio` (obligatorio o sólo recomendable) |
| **Impartido** (dependencia en identificación) | CURSO – EDICIÓN | EDICIÓN (1,1) / CURSO (0,n) | Toda edición lo es de un único curso; un curso puede no tener aún ninguna edición |
| **Imparte** (N:1) | EDICIÓN – CAPACITADO | EDICIÓN (1,1) / CAPACITADO (0,n) | Cada edición la imparte un único empleado capacitado |
| **Recibe** (N:M) | EDICIÓN – EMPLEADO | EDICIÓN (1,n) / EMPLEADO (0,n) | Una edición la reciben uno o varios alumnos |

Entre **Imparte** y **Recibe** existe una **restricción de exclusión**: un empleado no puede impartir y recibir la misma edición.

### Supuestos semánticos complementarios y semántica no reflejada

- Se ha considerado el nombre del curso como un identificador alternativo.

---

## Problema 3: Campeonato de ajedrez

### Enunciado

El club de Ajedrez de Villatortas de Arriba ha sido encargado por la Federación Internacional de Ajedrez de la organización de los próximos campeonatos mundiales que se celebrarán en la mencionada localidad. Por este motivo, desea llevar a una base de datos toda la gestión relativa a participantes, alojamientos y partidas. Teniendo en cuenta que:

En el campeonato participan jugadores y árbitros; de ambos se requiere conocer el número de asociado, nombre, dirección, teléfono de contacto y campeonatos en los que han participado (como jugador o como árbitro). De los jugadores se precisa además el nivel de juego en una escala de 1 a 10.

Ningún árbitro puede participar como jugador.

Los países envían al campeonato un conjunto de jugadores y árbitros, aunque no todos los países envían participantes. Todo jugador y árbitro es enviado por un único país. Un país puede ser representado por otro país.

Cada país se identifica por un número correlativo según su orden alfabético e interesa conocer además de su nombre, el número de clubes de ajedrez existentes en el mismo.

Cada partida se identifica por un número correlativo (Cód_P), la juegan dos jugadores y la arbitra un árbitro. Interesa registrar las partidas que juega cada jugador y el color (blancas o negras) con el que juega. Ha de tenerse en cuenta que un árbitro no puede arbitrar a jugadores enviados por el mismo país que le ha enviado a él.

Todo participante participa en al menos una partida.

Tanto jugadores como árbitros se alojan en uno de los hoteles en los que se desarrollan las partidas, se desea conocer en qué hotel y en qué fechas se ha alojado cada uno de los participantes. Los participantes pueden no permanecer en Villatortas durante todo el campeonato, sino acudir cuando tienen que jugar alguna partida alojándose en el mismo o distinto hotel. De cada hotel, se desea conocer el nombre, la dirección y el número de teléfono.

El campeonato se desarrolla a lo largo de una serie de jornadas (año, mes, día) y cada partida tiene lugar en una de las jornadas aunque no tengan lugar partidas todas las jornadas.

Cada partida se celebra en una de las salas de las que pueden disponer los hoteles, se desea conocer el número de entradas vendidas en la sala para cada partida. De cada sala, se desea conocer la capacidad y medios de que dispone (radio, televisión, vídeo...) para facilitar la retransmisión de los encuentros. Una sala puede disponer de varios medios distintos.

De cada partida se pretende registrar todos los movimientos que la componen, la identificación de movimiento se establece en base a un número de orden dentro de cada partida: para cada movimiento se guardan la jugada (5 posiciones) y un breve comentario realizado por un experto.

### Discusión del enunciado

**PARTE 1** — *"En el campeonato participan jugadores y árbitros; de ambos se requiere conocer el número de asociado, nombre, dirección, teléfono de contacto y campeonatos en los que han participado (como jugador o como árbitro). De los jugadores se precisa además el nivel de juego en una escala de 1 a 10."*

Aparecen dos entidades, *ÁRBITRO* y *JUGADOR*, que comparten muchos atributos, por lo que se abstraen ambas en un **supertipo** *PARTICIPANTE* del cual serían subtipos. Los atributos comunes son: número de asociado ("N_Socio", identificador principal), "Nombre", "Dirección" y "Teléfono" (obligatorios) y, para recoger los campeonatos en los que han participado, un atributo "Campeonato" **multivaluado, opcional y compuesto** por "Nombre" del campeonato y "Tipo" (árbitro o jugador). Podría haberse considerado "Campeonato" como un tipo de entidad —guardando así más información— pero del enunciado se desprende que no se precisa mayor detalle. El subtipo *JUGADOR* tendrá un atributo propio "Nivel" de juego.

*"Ningún árbitro puede participar como jugador."*

Al haber reflejado el supuesto anterior como una **generalización**, esta especificación aclara las propiedades de la jerarquía: las personas que participan dentro del mismo campeonato son o jugadores o árbitros y sólo pueden actuar como tal, por lo que la generalización es **exclusiva**; puede suponerse además que es **total** por conocimiento del universo del discurso.

*"Los países envían al campeonato un conjunto de jugadores y árbitros, aunque no todos los países envían participantes. Todo jugador y árbitro es enviado por un único país. Un país puede ser representado por otro país."*
*"Cada país se identifica por un número correlativo según su orden alfabético e interesa conocer además de su nombre, el número de clubes de ajedrez existentes en el mismo."*

Se crea la entidad *PAÍS*, cuyo identificador principal es un número correlativo según orden alfabético —propiedad que **no se puede representar en el esquema** pero que hay que tener en cuenta en la implementación—. *PAÍS* tiene otros dos atributos: "Nombre" (obligatorio y considerado identificador alternativo) y "N_Club".

*PAÍS* se relaciona con *PARTICIPANTE* mediante la interrelación **Envía**: cardinalidades (0,n) para *PAÍS* (puede haber países que no envíen participantes) y (1,1) para *PARTICIPANTE* (todos los participantes son enviados por un único país). Habría sido más complejo representarla si no se hubiera introducido la jerarquía, pues habría que establecerla al nivel de los subtipos, duplicándose la interrelación.

Como un país puede ser representado por otro, se crea la **interrelación reflexiva Representa**, con cardinalidades (0,1) —un país puede o no ser representado por otro— y (0,n) —un país podría representar a varios países— (figura 1.14).

**PARTE 2** — *"Cada partida se identifica por un número correlativo (Cód_P), la juegan dos jugadores y la arbitra un árbitro. Interesa registrar las partidas que juega cada jugador y el color (blancas o negras) con el que juega. Ha de tenerse en cuenta que un árbitro no puede arbitrar a jugadores enviados por el mismo país que le ha enviado a él."*
*"Todo participante participa en al menos una partida."*

Se añade la entidad *PARTIDA* con identificador principal "Cód_P", número correlativo —propiedad no reflejable en el esquema E/R pero a tener en cuenta al implementar la BD—.

Una partida la juegan dos jugadores y la arbitra un árbitro: se representa mediante **dos interrelaciones binarias**, ya que existen dos asociaciones distintas, **Juega** y **Arbitra**. **Juega** tendrá cardinalidades (2,2) asociadas a *PARTIDA* y (1,n) asociadas a *JUGADOR*; además, para saber con qué color ha participado cada jugador se añade un atributo obligatorio "Color" **en la interrelación**, cuyo dominio se compone de dos valores, blanco y negro. **Arbitra** tendrá (1,1) para *PARTIDA* y (1,n) para *ÁRBITRO*.

El modelo E/R **no controla** la restricción de que un árbitro no puede arbitrar a jugadores de su mismo país, ni que los valores del atributo "Color" sean distintos para los jugadores de una misma partida; no se ignora este hecho, sino que se guarda para contemplarlo en la implementación.

Una posibilidad alternativa habría sido una **interrelación ternaria**, pero la semántica —en especial la referente a cardinalidades— se refleja con mayor precisión mediante interrelaciones binarias.

*"Tanto jugadores como árbitros se alojan en uno de los hoteles en los que se desarrollan las partidas, se desea conocer en qué hotel y en qué fechas se ha alojado cada uno de los participantes. Los participantes pueden no permanecer en Villatortas durante todo el campeonato, sino acudir cuando tienen que jugar alguna partida alojándose en el mismo o distinto hotel. De cada hotel, se desea conocer el nombre, la dirección y el número de teléfono."*

Se crea la entidad *HOTEL*, con identificador principal "Nombre" y atributos alternativos "Dirección" y "Teléfono". Se relaciona con *PARTICIPANTE* mediante la interrelación **Aloja**, con cardinalidades (0,n) y (1,n) respectivamente: la cardinalidad mínima 0 para *HOTEL* contempla que en un momento dado puede no haber participantes alojados en él.

Como las estancias de un participante pueden ser **intermitentes**, la interrelación posee dos **atributos multivaluados**, "F_Entrada" y "F_Salida". Para reflejar las estancias actuales —en las que evidentemente no habrá fecha de salida— el atributo "F_Salida" será **opcional**.

Como restricción adicional deducida del universo del discurso, debería asegurarse que la fecha de salida sea mayor que la de entrada y que los periodos de tiempo no se solapen entre sí (figura 1.15).

**PARTE 3** — *"El campeonato se desarrolla a lo largo de una serie de jornadas (año, mes, día) y cada partida tiene lugar en una de las jornadas aunque no tengan lugar partidas todas las jornadas."*

Según la información que se quiera recoger, caben dos opciones: un nuevo tipo de entidad *JORNADAS* que refleje los acontecimientos del campeonato haya o no partidas, o un nuevo **atributo compuesto** "Jornada" en *PARTIDA*, formado por "Año", "Mes" y "Día", que recoge sólo información de los días en que se han celebrado partidas. **Se toma esta última opción**, ya que en el enunciado no se hace referencia a las jornadas sin partidas.

*"Cada partida se celebra en una de las salas de las que pueden disponer los hoteles, se desea conocer el número de entradas vendidas en la sala para cada partida. De cada sala, se desea conocer la capacidad y medios de que dispone (radio, televisión, vídeo...) para facilitar la retransmisión de los encuentros. Una sala puede disponer de varios medios distintos."*

Aparece la entidad *SALA*, cuya existencia depende del hotel al que pertenezca: será una **entidad débil** relacionada con *HOTEL* mediante una **interrelación en existencia** (**Dispone**). Como en las especificaciones no aparece ninguna característica de la sala que pueda hacer de identificador principal, se añade a sus atributos —"Capacidad" y "Medios"— un "Cód_Sala". El atributo "Medios" es **multivaluado y opcional**, ya que en una sala pueden existir, o no, distintos medios audiovisuales.

**Dispone** tendrá cardinalidades (0,n) para *HOTEL* y (1,1) para *SALA*: con la cardinalidad mínima 0 se recoge que puede haber hoteles que no dispongan de sala y sólo tengan la función de alojar participantes.

La otra interrelación, **Celebra**, asocia *SALA* con *PARTIDA* y posee un atributo "Entradas" con el número de entradas vendidas para una determinada partida. Una restricción a tener en cuenta en la implementación es que el valor de este atributo **no puede exceder el aforo o capacidad de la sala**. Las cardinalidades son (1,1) para *PARTIDA* y (1,n) para *SALA*; esta última cardinalidad mínima obliga a que sólo se tenga información de aquellas salas que se utilizan en el campeonato, aunque el hotel pudiera tener más.

*"De cada partida se pretende registrar todos los movimientos que la componen, la identificación de movimiento se establece en base a un número de orden dentro de cada partida: para cada movimiento se guardan la jugada (5 posiciones) y un breve comentario realizado por un experto."*

Se representa la entidad *MOVIMIENTO*, dependiente de cada *PARTIDA*. Como la identificación de cada movimiento necesita el identificador principal de *PARTIDA*, se tiene una **interrelación en identificación** denominada **Consta** (figura 1.16).

### Propuesta de solución

Se agrupan las distintas soluciones parciales en la **figura 1.17**. En la solución obtenida hay ciclos, pero no son semánticamente equivalentes.

**Entidades**

| Entidad | Atributos |
|---|---|
| **PARTICIPANTE** (supertipo) | `N_Socio` (identificador principal), `Nombre`, `Dirección`, `Teléfono` (obligatorios), `Campeonato` (multivaluado, opcional, compuesto por `Nombre` y `Tipo`) |
| **JUGADOR** / **ÁRBITRO** | Subtipos de PARTICIPANTE (jerarquía **total y exclusiva**); JUGADOR añade `Nivel` |
| **PAÍS** | Número correlativo alfabético (identificador principal, no representable en el esquema), `Nombre` (obligatorio, identificador alternativo), `N_Clubes` |
| **PARTIDA** | `Cód_P` (identificador principal, correlativo), `Jornada` (compuesto: `Año`, `Mes`, `Día`) |
| **HOTEL** | `Nombre` (identificador principal), `Dirección`, `Teléfono` (identificadores alternativos) |
| **SALA** (débil, dependencia en existencia de HOTEL) | `Cód_S`, `Capacidad`, `Medios` (multivaluado y opcional) |
| **MOVIMIENTO** (débil, dependencia en identificación de PARTIDA) | `Id_Mov` (número de orden dentro de la partida), `Jugada` (5 posiciones), `Comentario` |

**Interrelaciones**

| Interrelación | Entre | Cardinalidades | Atributos / notas |
|---|---|---|---|
| **Envía** | PAÍS – PARTICIPANTE | PAÍS (0,n) / PARTICIPANTE (1,1) | No todos los países envían participantes |
| **Representa** (reflexiva) | PAÍS – PAÍS | representado (0,1) / representante (0,n) | Un país puede ser representado por otro |
| **Juega** | PARTIDA – JUGADOR | PARTIDA (2,2) / JUGADOR (1,n) | Atributo obligatorio `Color` ∈ {blancas, negras} |
| **Arbitra** | PARTIDA – ÁRBITRO | PARTIDA (1,1) / ÁRBITRO (1,n) | |
| **Aloja** | HOTEL – PARTICIPANTE | HOTEL (0,n) / PARTICIPANTE (1,n) | Atributos multivaluados `F_Entrada` y `F_Salida` (esta última opcional) |
| **Dispone** (dependencia en existencia) | HOTEL – SALA | HOTEL (0,n) / SALA (1,1) | Puede haber hoteles sin salas |
| **Celebra** | SALA – PARTIDA | SALA (1,n) / PARTIDA (1,1) | Atributo `Entradas` (≤ capacidad de la sala) |
| **Consta** (dependencia en identificación) | PARTIDA – MOVIMIENTO | PARTIDA (1,n) / MOVIMIENTO (1,1) | |

### Supuestos semánticos complementarios y semántica no reflejada

- Se ha supuesto que no hay más participantes que árbitros y jugadores.

No se ha podido reflejar:

- Un árbitro no puede arbitrar partidas en las que participen jugadores de su mismo país.
- En cada partida uno de los jugadores juega con blancas y el otro con negras.
- Secuencialidad del código de país.
- Secuencialidad del código de partida.
- Secuencialidad del número de movimiento dentro de cada partida.

---

## Problema 4: Energía eléctrica

### Enunciado

Se pretende llevar a cabo un control sobre la energía eléctrica que se produce y consume en un determinado país. Se parte de las siguientes hipótesis.

Existen productores básicos de electricidad que se identifican por un nombre, de los cuales interesa su producción media, producción máxima y fecha de entrada en funcionamiento. Estos productores básicos lo son de una de las siguientes categorías: Hidroeléctrica, Solar, Nuclear o Térmica. De una central hidroeléctrica o presa nos interesa saber su ocupación, capacidad máxima y número de turbinas. De una central solar nos interesa saber la superficie total de paneles solares, la media anual de horas de sol y tipo (fotovoltaica o termodinámica). De una central nuclear, nos interesa saber el número de reactores que posee, el volumen de plutonio consumido y el de residuos nucleares que produce. De una central térmica, nos interesa saber el número de hornos que posee, el volumen de carbón consumido y el volumen de su emisión de gases.

Por motivos de seguridad nacional interesa controlar el plutonio de que se provee una central nuclear, este control se refiere a la cantidad de plutonio que compra a cada uno de sus posibles suministradores (nombre y país), y que porta un determinado transportista (nombre y matrícula), ha de tenerse en cuenta que el mismo suministrador puede vender plutonio a distintas centrales nucleares y que cada porte (un único porte por compra), puede realizarlo un transportista diferente.

Cada día, los productores entregan la energía producida a una o varias estaciones primarias, las cuales pueden recibir diariamente una cantidad distinta de energía de cada uno de estos productores. Los productores entregan siempre el total de su producción. Las estaciones primarias se identifican por su nombre y tienen un número de transformadores de baja a alta tensión y son cabecera de una o varias redes de distribución.

Una red de distribución se identifica por un número de red y sólo puede tener una estación primaria como cabecera. La propiedad de una red puede ser compartida por varias compañías eléctricas, a cada compañía eléctrica se le identifica por su nombre.

La energía sobrante en una de las redes puede enviarse a otra red. Se registra el volumen total de energía intercambiada entre dos redes.

Una red está compuesta por una serie de líneas, cada línea se identifica por un número secuencial dentro del número de red y tiene una determinada longitud. La menor de las líneas posibles abastecerá al menos a dos subestaciones.

Una subestación es abastecida sólo por una línea y distribuye a una o varias zonas de servicio, a tales efectos, las provincias (código y nombre), se encuentran divididas en tales zonas de servicio, aunque no puede haber zonas de servicio que pertenezcan a más de una provincia. Cada zona de servicio puede ser atendida por más de una subestación.

En cada zona de servicio se desea registrar el consumo medio y el número de consumidores finales de cada una de las siguientes categorías: particulares, empresas e instituciones.

### Discusión del enunciado

**PARTE 1** — *"Existen productores básicos de electricidad que se identifican por un nombre, de los cuales interesa su producción media, producción máxima y fecha de entrada en funcionamiento. Estos productores básicos lo son de una de las siguientes categorías: Hidroeléctrica, Solar, Nuclear o Térmica. […]"*

Se identifica el tipo de entidad *PRODUCTOR*, cuyos atributos son "Nombre", "Producción Media", "Producción Máxima" y "Fecha Inicio". "Nombre" identifica a cada productor según el enunciado, por lo que se considera **identificador principal**. Los productores pueden ser de distintas categorías: se introduce una **jerarquía** con supertipo *PRODUCTOR* y subtipos *PRESA*, *SOLAR*, *NUCLEAR* y *TÉRMICA*.

De los atributos de los subtipos, es de interés mencionar el atributo "Tipo" del subtipo *SOLAR*: está definido sobre un dominio compuesto por los valores `<fotovoltaica, termodinámica>`, de manera que no podrá tomar ningún otro valor, **pero no tiene la suficiente entidad para considerarlo atributo discriminante de una jerarquía**.

*"Por motivos de seguridad nacional interesa controlar el plutonio de que se provee una central nuclear […]"*

Este párrafo obliga a introducir dos entidades nuevas, *SUMINISTRADOR* y *TRANSPORTISTA*. De los atributos de cualquiera de las dos se puede considerar el "Nombre" como identificador principal, pues como no se dice nada en contra podemos suponer que éste es único.

Las centrales nucleares compran plutonio a suministradores, el cual es transportado por distintos transportistas: se introduce una **interrelación ternaria Compra** entre *NUCLEAR*, *SUMINISTRADOR* y *TRANSPORTISTA*. Análisis de cardinalidades:

- El plutonio que una central nuclear compra a un suministrador puede ser transportado como mínimo por un transportista y como máximo por *n*.
- Un suministrador y un mismo transportista pueden suministrar plutonio a varias centrales nucleares (máxima *n*) y como mínimo a una, pues si no suministraran a ninguna esa ocurrencia no intervendría en la interrelación.
- Una central nuclear que recibe el plutonio transportado por un transportista puede habérselo comprado (en la misma o en diferentes ocasiones) a uno o a varios suministradores → 1 y *n*.

Como hay que controlar la cantidad de plutonio comprada, ésta debe ser **atributo propio de la interrelación ternaria** ("Cantidad"). Además, cada central nuclear puede comprar cantidades distintas o iguales en distintas fechas, luego se introduce un atributo **multivaluado** "Fecha" en la misma interrelación.

Como siempre que se está ante interrelaciones ternarias, se analiza si puede descomponerse en binarias (figura 1.18), pero es evidente que **no se recoge la misma semántica** (no podría determinarse, por ejemplo, qué transportista ha realizado el porte de una determinada compra). Las cardinalidades máximas de los tipos de entidad involucrados, así como los atributos presentes en la interrelación, indican que no puede descomponerse. Resultado: **figura 1.19**.

**PARTE 2** — *"Cada día, los productores entregan la energía producida a una o varias estaciones primarias […]"*

Se introduce *ESTACIÓN PRIMARIA*, relacionada con *PRODUCTOR* mediante la interrelación **Entrega**, que debe tener dos atributos, "Cantidad" y "Fecha", este último **multivaluado**, pues cada productor puede entregar cantidades distintas o iguales a una misma estación primaria en distintas fechas.

Cardinalidades: un productor entrega a **1..n** estaciones primarias (el enunciado lo dice explícitamente). Cada estación puede recibir energía de varios productores (máxima *n*); en cuanto a la mínima, sería 1 si toda estación debe recibir la producción de al menos un productor, y 0 si puede darse el caso de que en una fecha determinada no reciba de ninguno: **se opta por 0**, intentando reflejar el caso más general.

Atributos de *ESTACIÓN PRIMARIA*: "Nombre" (identificador principal, pues se supone único) y "Transformadores" (número de transformadores en el rango de baja a alta tensión).

*"Una red de distribución se identifica por un número de red y sólo puede tener una estación primaria como cabecera. La propiedad de una red puede ser compartida por varias compañías eléctricas, a cada compañía eléctrica, se le identifica por su nombre."*

Se introduce *RED*, relacionada con *ESTACIÓN PRIMARIA* mediante **Cabecera**: cada estación primaria es cabecera de **1..n** redes; cada red sólo puede tener una estación primaria como cabecera, por lo que la correspondencia es **1:N**. Si se supusiera que una red puede no tener cabecera la mínima sería 0; **se opta por 1** (toda red debe tener como cabecera al menos una estación primaria).

Se introduce *COMPAÑÍA ELÉCTRICA* y la interrelación **Pertenece**, de correspondencia **N:M**, pues una compañía eléctrica puede compartir la propiedad de varias redes. Además se supone que cualquier compañía es propietaria de al menos una red.

*"La energía sobrante en una de las redes puede enviarse a otra red. Se registra el volumen total de energía intercambiada entre dos redes."*

Se introduce la **interrelación reflexiva Envía** en *RED*: si una red dispone de excedente puede enviarlo a otra u otras redes (cardinalidad mínima 0, máxima *n*); en el sentido contrario también (0,n), ya que una red puede no recibir energía o recibirla de cualquier número de redes. Se añade un atributo "Volumen".

A diferencia de **Entrega** —donde era preciso el atributo multivaluado "Fecha" para diferenciar entregas—, aquí "Volumen" tiene **carácter acumulativo**, por lo que no es preciso diferenciar los distintos envíos. Resultado: **figura 1.20**.

**PARTE 3** — *"Una red está compuesta por una serie de líneas, cada línea se identifica por un número secuencial dentro del número de red y tiene una determinada longitud. La menor de las líneas posibles abastecerá al menos a dos subestaciones."*
*"Una subestación es abastecida sólo por una línea y distribuye a una o varias zonas de servicio […]"*
*"En cada zona de servicio se desea registrar el consumo medio y el número de consumidores finales de cada una de las siguientes categorías: particulares, empresas e instituciones."*

Se distinguen cuatro tipos de entidad más: *LÍNEA*, *SUBESTACIÓN*, *ZONA* y *PROVINCIA*.

- *LÍNEA* es una **entidad débil** con respecto a *RED*, pues una línea existe en función de que exista la red que la incluye. La interrelación **Compone** es de **dependencia en identificación**: el identificador principal de *LÍNEA* está constituido por un número más el número de red. Correspondencia 1:N: una red se compone de **1..n** líneas.
- **Abastece** entre *LÍNEA* y *SUBESTACIÓN*: cada línea abastece al menos a dos subestaciones (si no, carecerían de sentido líneas que no tuvieran al menos principio y fin), luego **2..n**. Cada subestación es abastecida por una única línea, por lo que la correspondencia es **1:N**.[^abastece]
- *SUBESTACIÓN*: aunque no se dice nada al respecto, se supone un atributo "Número de Subestación" como identificador principal.
- **Distribuye** entre *SUBESTACIÓN* y *ZONA*, de correspondencia **N:M** (cada zona de servicio puede ser atendida por más de una subestación); cardinalidades mínima y máxima **1 y n** en ambos sentidos.
- *ZONA*: el número de consumidores finales tomará siempre tres valores (particulares, empresas e instituciones), por lo que en lugar de multivaluado se modela como **atributo compuesto**. Se añade "Cód_Zona" como identificador principal y "Consumo Medio".
- **Se Divide** entre *ZONA* y *PROVINCIA*: cada zona de servicio corresponde a una única provincia, pero cada provincia se divide en varias zonas → correspondencia **1:N**.

Resultado: **figura 1.21**.

[^abastece]: El texto dice que las cardinalidades en el sentido contrario "son siempre 1"; la figura 1.21 rotula ese extremo como (0,1).

### Propuesta de solución

La **figura 1.22** agrupa las soluciones parciales anteriores.

**Entidades**

| Entidad | Atributos |
|---|---|
| **PRODUCTOR** (supertipo) | `Nombre` (identificador principal), `Prod. Media`, `Prod. Máxima`, `F. Inicio` |
| **PRESA** | `Cap. Máx`, `Ocupación`, `Turbinas` |
| **SOLAR** | `Superficie`, `Horas_Sol`, `Tipo` ∈ {fotovoltaica, termodinámica} |
| **NUCLEAR** | `Reactores`, `Residuos`, `Plutonio` |
| **TÉRMICA** | `Hornos`, `Carbón`, `Gases` |
| **SUMINISTRADOR** | `Nombre` (identificador principal), `País` |
| **TRANSPORTISTA** | `Nombre` (identificador principal), `Dirección` |
| **ESTACIÓN PRIMARIA** | `Nombre` (identificador principal), `Transformadores` |
| **RED** | `Red` (número de red, identificador principal) |
| **COMPAÑÍA** | `Nombre` (identificador principal) |
| **LÍNEA** (débil, dependencia en identificación de RED) | `N. Línea` / `Id_Línea` + número de red, `Longitud` |
| **SUBESTACIÓN** | `N. Subest` (identificador principal) |
| **ZONA** | `Código` (identificador principal), `Consumo Medio`, `Consumidores` (compuesto: `Particulares`, `Empresas`, `Instituciones`) |
| **PROVINCIA** | `Código` (identificador principal), `Nombre` |

**Interrelaciones**

| Interrelación | Entre | Cardinalidades | Atributos / notas |
|---|---|---|---|
| **Compra** (ternaria, N:M:P) | NUCLEAR – SUMINISTRADOR – TRANSPORTISTA | (1,n) en los tres extremos | `Cantidad`, `Fecha` (multivaluado). No descomponible en binarias |
| **Entrega** (N:M) | PRODUCTOR – ESTACIÓN PRIMARIA | PRODUCTOR (1,n) / EST. PRIMARIA (0,n) | `Cantidad`, `Fecha` (multivaluado) |
| **Cabecera** (1:N) | ESTACIÓN PRIMARIA – RED | EST. PRIMARIA (1,n) / RED (1,1) | Toda red tiene una única cabecera |
| **Pertenece** (N:M) | RED – COMPAÑÍA | RED (1,n) / COMPAÑÍA (1,n) | Toda compañía posee al menos una red |
| **Envía** (reflexiva, N:M) | RED – RED | (0,n) / (0,n) | `Volumen` (acumulativo) |
| **Compone** (dependencia en identificación, 1:N) | RED – LÍNEA | RED (1,n) / LÍNEA (1,1) | |
| **Abastece** (1:N) | LÍNEA – SUBESTACIÓN | LÍNEA (2,n) / SUBESTACIÓN (1,1) | Toda línea abastece al menos a dos subestaciones |
| **Distribuye** (N:M) | SUBESTACIÓN – ZONA | (1,n) / (1,n) | |
| **Se Divide** (1:N) | PROVINCIA – ZONA | PROVINCIA (1,n) / ZONA (1,1) | Ninguna zona pertenece a más de una provincia |

### Supuestos semánticos complementarios y semántica no reflejada

- Se ha supuesto que una estación primaria puede no recibir energía de ningún productor.
- Se ha supuesto que el atributo "Transformadores" del tipo de entidad *ESTACIÓN PRIMARIA* es un atributo multivaluado que recoge todos los posibles tipos de transformadores de cada estación.
- Se ha supuesto que toda red debe tener como cabecera al menos a una estación primaria.
- Se ha supuesto que toda compañía eléctrica debe ser propietaria de al menos una red.
- Se ha supuesto que cada red debe estar compuesta de al menos una línea.

No se puede recoger el siguiente supuesto semántico:

- Que la energía sobrante de una red no se envíe a sí misma.

---

## Problema 5: Conflictos bélicos

### Enunciado

Una organización internacional pretende realizar un seguimiento de los conflictos bélicos que se producen en todo el mundo. Para ello creará una BD que responderá al siguiente análisis:

Se entiende por conflicto cualquier lucha armada que afecte a uno o varios países y en el cual se produzcan muertos y/o heridos. Todo conflicto se identificará por un nombre que habitualmente hará referencia a la zona o causa que provoca el conflicto, aunque dado que este nombre puede cambiar con el paso del tiempo, dentro de la BD cada conflicto se identificará mediante un código numérico sin significado alguno. Para cada conflicto se desea recoger los países a que afecta, así como el número de muertos y heridos contabilizados hasta el momento.

Los conflictos pueden ser de distintos tipos según la causa que lo ha originado, clasificándose, a lo sumo, en cuatro grupos: territoriales, religiosos, económicos o raciales, en cada uno de estos grupos se recogerán diversos datos. En los conflictos territoriales se recogerán las regiones afectadas, en los religiosos las religiones afectadas, en los económicos las materias primas disputadas y en los raciales las etnias enfrentadas.

En los conflictos intervienen diversos grupos armados (al menos dos) y diversas organizaciones mediadoras (podría no haber ninguna). Los mismos grupos armados y organizaciones mediadoras pueden intervenir en diferentes conflictos. Tanto los grupos armados como las organizaciones mediadoras podrán entrar y salir del conflicto, en ambos casos se recogerá tanto la fecha de incorporación como la fecha de salida. Temporalmente, tanto un grupo armado como una organización mediadora podrían no intervenir en conflicto alguno.

De cada grupo armado se recoge el código que se le asigna y un nombre. Cada grupo armado dispone de al menos una división y es liderado por al menos un líder político. Las divisiones de que dispone un grupo armado se numeran consecutivamente y se registra el número de barcos, tanques, aviones y hombres de que dispone, asimismo se recoge el número de bajas que ha tenido. Para los grupos armados se recoge el número de bajas como suma de las bajas producidas en todas sus divisiones.

Los traficantes de armas suministran diferentes tipos de arma a los grupos armados. De cada tipo de armas se recoge un nombre y un indicador de su capacidad destructiva. De cada traficante se recoge un nombre, los diferentes tipos de arma que puede suministrar y cantidad de armas de cada uno de los tipos de arma que podría suministrar. Se mantiene el número total de armas de cada uno de los diferentes tipos de armas suministrado por cada traficante a cada grupo armado.

Los líderes políticos se identifican por su nombre y por el código de grupo armado que lideran. Además se recoge una descripción textual de los apoyos que éste posee.

Cada división la pueden dirigir conjuntamente un máximo de tres jefes militares, aunque cada jefe militar no dirige más de una división. A cada jefe militar se le identifica por un código, además se recoge el rango que éste posee, y dado que un jefe militar no actúa por iniciativa propia sino que siempre obedece las órdenes de un único líder político de entre aquellos que lideran al grupo armado al que el jefe pertenece, se registrará el líder político al que obedece.

De las organizaciones mediadoras se recogerá su código, su nombre, su tipo (gubernamental, no gubernamental o internacional), la organización de que depende (una como máximo), el número de personas que mantiene desplegadas en cada conflicto y el tipo de ayuda que presta en cada conflicto que será de uno y sólo uno de los tres tipos siguientes, médica, diplomática o presencial.

Con diversos fines, los líderes políticos dialogan con las organizaciones; se desea recoger explícitamente esta información. Así para cada líder se recogerán aquellas organizaciones con que dialoga y viceversa.

### Discusión del enunciado

**PARTE 1** — *"Se entiende por conflicto cualquier lucha armada que afecte a uno o varios países […]"*

*CONFLICTO* es una entidad que se identifica por un código numérico ("Código"); en principio podría pensarse en el atributo "Nombre" como identificador principal, pero el enunciado aclara que se prefiere un código numérico ya que así se asegura su invariabilidad, por lo que "Nombre" será **identificador alternativo**.

Como un conflicto puede afectar a varios países, hay dos posibilidades de modelado: (a) *PAÍS* como tipo de entidad relacionado con *CONFLICTO* mediante una interrelación **Afectar**, o (b) representar "País" como **atributo multivaluado**. Siguiendo las especificaciones se observa que no se vuelve a mencionar ninguna característica de país, por lo que **se elige la segunda opción**. "Muertos" y "Heridos" serán atributos obligatorios de *CONFLICTO*, con valor por defecto cero.

*"Los conflictos pueden ser de distintos tipos según la causa que lo ha originado […]"*

Esta clasificación se considera una **jerarquía total y exclusiva**. El supertipo es *CONFLICTO* y los subtipos *TERRITORIAL*, *RELIGIOSO*, *ECONÓMICO* y *RACIAL*, con los atributos **multivaluados** "Región", "Religión", "M.Prima" y "Etnia" respectivamente. El atributo discriminante es "Causa" (figura 1.23).

**PARTE 2** — *"En los conflictos intervienen diversos grupos armados (al menos dos) y diversas organizaciones mediadoras (podría no haber ninguna) […]"*

Los grupos armados y las organizaciones mediadoras se consideran tipos de entidad que se interrelacionan con *CONFLICTO* (**Interviene** y **Media**). Cada una de las interrelaciones poseerá dos **atributos multivaluados** —"F.I.Cont"/"F.F.Cont" y "F.I.Media"/"F.F.Media"— con las fechas de entrada y salida. Las fechas de fin son **opcionales**, ya que puede darse el caso de no haber acabado la intervención.

Para contemplar que tanto un *GRUPO ARMADO* como una *ORGANIZACIÓN* pueden no participar temporalmente en un conflicto, la cardinalidad mínima de ambas es **0** y la máxima *n*. En un conflicto participan al menos dos grupos armados, con lo que la cardinalidad de *CONFLICTO* en **Interviene** es **(2,n)**. Las cardinalidades de *CONFLICTO* en **Media** son **(0,n)**, ya que puede haber conflictos en los que no participe ninguna organización y no existe limitación en el número de organizaciones.

*"De cada grupo armado se recoge el código que se le asigna y un nombre. Cada grupo armado dispone de al menos una división y es liderado por al menos un líder político […]"*

*GRUPO ARMADO* se identificará por un "Código"; el "Nombre", suponiendo que es único, será atributo alternativo. Los líderes políticos podrían considerarse un atributo multivaluado, pero al leer el problema hasta el final se comprueba que se necesita como **tipo de entidad**, ya que se relaciona con más entidades. La cardinalidad mínima de *GRUPO ARMADO* en esta interrelación es 1 (tiene al menos un líder político) y la máxima *n*.

Se detecta la **entidad débil** *DIVISIÓN*, con **dependencia en identificación** de *GRUPO ARMADO*: cada ejemplar se identifica por el código del grupo armado al que pertenece y un número correlativo (que en el esquema E/R no se puede representar, ni siquiera con un dominio, pero que debe especificarse a efectos de una posterior implementación). Todos los atributos de *DIVISIÓN* son obligatorios.

Aunque aparezca el número de bajas por cada división, también se desea conocer el número de bajas total de cada grupo armado: se considera un **atributo derivado** (indicado con D1 en la figura 1.24) en la entidad *GRUPO ARMADO*.

**PARTE 3** — *"Los traficantes de armas suministran diferentes tipos de arma a los grupos armados […]"*

Se presenta una relación entre tres tipos de entidad, *TRAFICANTE*, *TIPO ARMA* y *GRUPO ARMADO*: una posible **interrelación ternaria**. Para hallar las cardinalidades se fijan dos entidades y se ve con cuántos ejemplares de la otra está relacionada: fijando *GRUPO ARMADO* y *TIPO DE ARMA*, para un determinado grupo armado que posee un tipo de arma se lo han podido suministrar 1 ó *n* traficantes. El resto se halla de forma análoga y también son **(1,n)**.

Podría haber dudas con una cardinalidad: un traficante que tiene un tipo de arma puede suministrárselo a varios grupos armados (cardinalidad (0,n) que reflejaría las *posibilidades* de suministro); sin embargo, esa semántica se recoge con una interrelación binaria explícita, **Puede Suministrar**. La semántica de **Suministra** considera únicamente los **suministros efectivos**, por lo que su cardinalidad es (1,n).

La interrelación ternaria tendrá un atributo "Nº Armas" con la cantidad de armas suministradas de cada tipo por un suministrador a los distintos grupos armados. Este atributo da una pista sobre la no utilización de interrelaciones binarias en lugar de la ternaria, ya que no serían semánticamente equivalentes.

Como identificadores principales de *TRAFICANTE* y *TIPO ARMA* se tendrán los nombres, suponiendo que son únicos. *TIPO ARMA* tiene además "Indicador" (capacidad destructiva), valor obligatorio.

Para reflejar el tipo de armas que posee cada traficante y qué cantidad (**su stock**) se crea la interrelación binaria **Puede Suministrar** con el atributo "Ex. Arma" (figura 1.25).

**PARTE 4** — *"Los líderes políticos se identifican por su nombre y por el código de grupo armado que lideran. Además se recoge una descripción textual de los apoyos que éste posee."*

Este párrafo confirma la existencia de *LÍDER POLÍTICO* y añade que es **débil respecto de *GRUPO ARMADO***, por lo que la interrelación **Lidera** es **en identificación**.

*"Cada división la pueden dirigir conjuntamente un máximo de tres jefes militares, aunque cada jefe militar no dirige más de una división. […]"*

Aparece *JEFE MILITAR* y dos nuevas interrelaciones: una con *DIVISIÓN* (**Dirige**) y otra con *LÍDER POLÍTICO* (**Obedece**). *JEFE MILITAR* tiene como identificador principal un "Código" y un atributo obligatorio "Rango".

Cardinalidades de **Dirige**: **(0,1)** para *JEFE MILITAR* y **(1,3)** en el sentido contrario, ya que una división la pueden dirigir como máximo tres jefes militares.

Cardinalidades de **Obedece**: **(1,1)** para *JEFE MILITAR* (siempre obedece órdenes de un líder político) y **(0,n)** para *LÍDER POLÍTICO*, porque no todos los líderes políticos tienen el poder necesario para dar órdenes (figura 1.26).

**PARTE 5** — *"De las organizaciones mediadoras se recogerá su código, su nombre, su tipo […]"*

Atributos de *ORGANIZACIÓN*: "Código" (identificador principal), "Nombre" (alternativo) y "Tipo" (gubernamental, no gubernamental o internacional). Este último podría haberse pensado como una **clasificación** (jerarquía), pero **se puede prescindir de ella**, ya que los subtipos ni tienen atributos propios ni se relacionan con otras entidades: se recoge la misma semántica definiendo un dominio para el atributo.

Como una organización puede depender de otra, se tendrá una **interrelación reflexiva Depende**, con cardinalidades **(0,1)** —para representar que depende de una como máximo— y **(0,n)** —una organización puede representar a cero o varias organizaciones—.

Las unidades que despliega en cada conflicto se representan como **atributo de la interrelación Media**, al igual que el tipo de ayuda, definido sobre un dominio con los tipos expuestos. Que dentro de un conflicto una organización sólo pueda prestar un tipo de ayuda simplifica la solución; una hipótesis más general supondría un atributo multivaluado o una nueva entidad, promocionando **Media** a un grado superior a dos.

*"Con diversos fines, los líderes políticos dialogan con las organizaciones […]"*

Se crea la interrelación **Dialoga** entre *LÍDER POLÍTICO* y *ORGANIZACIÓN*, N:M, con cardinalidades (0,n) en ambos sentidos (figura 1.27).

### Propuesta de solución

Se agrupan las soluciones parciales en la **figura 1.28**. No es difícil determinar que los ciclos producidos no son semánticamente equivalentes, por lo que no se tiene redundancia.

**Entidades**

| Entidad | Atributos |
|---|---|
| **CONFLICTO** (supertipo) | `Código` (identificador principal), `Nombre` (alternativo), `País` (multivaluado), `Muertos`, `Heridos` (obligatorios, por defecto 0) |
| **TERRITORIAL / RELIGIOSO / ECONÓMICO / RACIAL** | Subtipos (jerarquía **total y exclusiva**, discriminante `Causa`); atributos multivaluados `Región`, `Religión`, `M.Prima`, `Etnia` |
| **GRUPO ARMADO** | `Código` (identificador principal), `Nombre` (alternativo), `Bajas` (**derivado**: suma de las bajas de sus divisiones) |
| **DIVISIÓN** (débil, dependencia en identificación de GRUPO ARMADO) | `Id_División` (número correlativo) + código de grupo, `Barcos`, `Aviones`, `Tanques`, `Hombres`, `Bajas` (todos obligatorios) |
| **LÍDER POLÍTICO** (débil, dependencia en identificación de GRUPO ARMADO) | `Nombre` + código de grupo armado, `D.Apoyos` |
| **JEFE MILITAR** | `Código` (identificador principal), `Rango` (obligatorio) |
| **ORGANIZACIÓN** | `Código` (identificador principal), `Nombre` (alternativo), `Tipo` ∈ {gubernamental, no gubernamental, internacional} |
| **TRAFICANTE** | `Nombre` (identificador principal) |
| **TIPO ARMA** | `Nombre` (identificador principal), `Indicador` (capacidad destructiva, obligatorio) |

**Interrelaciones**

| Interrelación | Entre | Cardinalidades | Atributos / notas |
|---|---|---|---|
| **Interviene** (N:M) | CONFLICTO – GRUPO ARMADO | CONFLICTO (2,n) / GRUPO ARMADO (0,n) | `F.I.Cont` y `F.F.Cont` (multivaluados; la de fin, opcional) |
| **Media** (N:M) | CONFLICTO – ORGANIZACIÓN | CONFLICTO (0,n) / ORGANIZACIÓN (0,n) | `F.I.Media`, `F.F.Media` (multivaluados), unidades desplegadas y tipo de ayuda ∈ {médica, diplomática, presencial} |
| **Lidera** (dependencia en identificación, 1:N) | GRUPO ARMADO – LÍDER POLÍTICO | GRUPO ARMADO (1,n) / LÍDER POLÍTICO (1,1) | Todo grupo tiene al menos un líder |
| **Dispone** (dependencia en identificación, 1:N) | GRUPO ARMADO – DIVISIÓN | GRUPO ARMADO (1,n) / DIVISIÓN (1,1) | |
| **Dirige** (1:N) | JEFE MILITAR – DIVISIÓN | JEFE MILITAR (0,1) / DIVISIÓN (1,3) | Máximo tres jefes por división |
| **Obedece** (1:N) | JEFE MILITAR – LÍDER POLÍTICO | JEFE MILITAR (1,1) / LÍDER POLÍTICO (0,n) | |
| **Depende** (reflexiva, 1:N) | ORGANIZACIÓN – ORGANIZACIÓN | dependiente (0,1) / superior (0,n) | |
| **Dialoga** (N:M) | LÍDER POLÍTICO – ORGANIZACIÓN | (0,n) / (0,n) | |
| **Suministra** (ternaria, N:M:P) | TRAFICANTE – TIPO ARMA – GRUPO ARMADO | (1,n) en los tres extremos | `Nº Armas`. Sólo suministros **efectivos** |
| **Puede Suministrar** (N:M) | TRAFICANTE – TIPO ARMA | (0,n) / (0,n) | `Ex. Arma` (stock del traficante) |

### Supuestos semánticos complementarios y semántica no reflejada

- Secuencialidad del número de división de un grupo armado.

---

## Problema 6: Gestión de nóminas

### Enunciado

Una empresa decide informatizar su nómina. Del resultado del análisis realizado, se obtienen las siguientes informaciones:

A cada empleado se le entregan múltiples justificantes de nómina a lo largo de su vida laboral en la empresa y al menos uno mensualmente.

A cada empleado se le asigna un número de matrícula en el momento de su incorporación a la empresa, y éste es el número usado a efectos internos de identificación. Además, se registran el NIF del empleado, nombre, número de hijos, porcentaje de retención para Hacienda, datos de cuenta corriente en la que se le ingresa el dinero (banco, sucursal y número de cuenta) y departamentos en los que trabaja. Un empleado puede trabajar en varios departamentos y en cada uno de ellos trabajará con una función distinta.

De un departamento se mantiene el nombre y cada una de sus posibles sedes.

Son datos propios de un justificante de nómina el ingreso total percibido por el empleado y el descuento total aplicado. La distinción entre dos justificantes de nómina se hará, además de mediante el número de matrícula del empleado, mediante el ejercicio fiscal y número de mes al que pertenece y con un número de orden en el caso de varios justificantes de nómina recibidos el mismo mes.

Cada justificante de nómina consta de varias líneas (al menos una de ingresos) y cada línea se identifica por un número de línea del correspondiente justificante. Una línea puede corresponder a un ingreso o a un descuento. En ambos casos, se recoge la cantidad que corresponde a la línea (en positivo si se trata de un ingreso o en negativo si se trata de un descuento); en el caso de los descuentos, se recoge la base sobre la cual se aplica y el porcentaje que se aplica para el cálculo de éstos.

Toda línea de ingreso de un justificante de nómina responde a un único concepto retributivo. En un mismo justificante, puede haber varias líneas que respondan al mismo concepto retributivo. De los conceptos retributivos se mantiene un código y una descripción.

De cara a la contabilidad de la empresa, cada línea de un justificante de nómina se imputa al menos a un elemento de coste. Al mismo elemento de coste pueden imputársele varias líneas. Para cada elemento de coste, se recoge un código, una descripción y un saldo.

Entre los elementos de coste se establece una jerarquía, en el sentido de que un elemento de coste puede contener a otros elementos de coste, pero un elemento de coste sólo puede estar contenido en, a lo sumo, otro elemento de coste.

En determinadas fechas, que se deben recoger, cada elemento de coste se liquida con cargo a varios apuntes contables (código y cantidad) y a una o varias transferencias bancarias, de las que se recogen los datos de cuenta corriente (banco, sucursal y número de cuenta) y la cantidad. Por cada apunte contable y transferencia bancaria se pueden liquidar varios elementos de coste.

### Discusión del enunciado

**PARTE 1** — *"A cada empleado se le entregan múltiples justificantes de nómina a lo largo de su vida laboral en la empresa y al menos uno mensualmente."*

Entidades candidatas: *EMPLEADO*, *JUSTIFICANTE DE NÓMINA*, *VIDA LABORAL*, *EMPRESA* y *MES*. Varias no llegan a ser entidades reales:

- ***EMPRESA*** se descarta: al Sistema de Información no le interesa recoger empresas en general, sino los datos referentes a una y sólo una empresa (la propia). Una entidad *EMPRESA* contendría un solo ejemplar, lo cual carece de interés y complicaría el esquema. La empresa en que se desarrolla el Sistema de Información **es parte del contexto** del mismo.
- ***VIDA LABORAL*** no es realmente una entidad: el concepto no está claramente definido y admite diversas interpretaciones; puede interpretarse como información de contexto que simplemente delimita el marco temporal en que un empleado puede recibir justificantes de nómina. (Fijar ese marco induciría restricciones: ¿qué sucede cuando un empleado se jubila? ¿Qué contendrá *EMPLEADO*, empleados en general o sólo perceptores de nóminas? Para simplificar, **se considera que *EMPLEADO* contiene sólo empleados perceptores de nómina**; el inconveniente es que se perdería la información de los empleados que ya no están en activo. Alternativas: un atributo de estado (activo o no), una jerarquía de empleados, o una entidad paralela con los dados de baja.)
- ***MES*** se dedujo de la periodicidad de recepción de los justificantes. Incluir una entidad para los meses es una solución compleja que debería evitarse salvo que fuera estrictamente necesario; aparentemente no aporta nada, y el mes es una de las propiedades de los *JUSTIFICANTES DE NÓMINA*, por lo que se trata tan sólo de un atributo de esta entidad.

Se reconocen como entidades firmes sólo *EMPLEADO* y *JUSTIFICANTE DE NÓMINA*, con la interrelación **Recibe** entre ambas. Que a un empleado se le entregue al menos un justificante podría inducir a una cardinalidad mínima 1; sin embargo, **un empleado recién contratado no recibirá ningún justificante hasta finales de su primer mes**, por lo que la cardinalidad mínima es **0** y la máxima *n*. En el otro extremo, **(1,1)**: no parece lógico que varios empleados reciban el mismo justificante, ni que haya justificantes que no reciba ningún empleado.

*"A cada empleado se le asigna un número de matrícula […]"*

Nuevas entidades candidatas: *DEPARTAMENTO*, *DATOS DE CUENTA CORRIENTE* y *FUNCIÓN*.

- **"Datos de Cuenta Corriente"** no es una entidad: aunque posee varios atributos (banco, sucursal y número de cuenta), todos juntos compondrían su único identificador principal. Se trata por tanto de un **atributo compuesto**.
- **"Departamento"** no puede ser un atributo multivaluado, dado que mantendría una relación N:M con *EMPLEADO*, y los atributos multivaluados mantienen una relación 1:N con la entidad a la que pertenecen. Además el enunciado le da propiedades adicionales, así que es una **entidad** con información propia.
- ***FUNCIÓN*** no es entidad propia sino un **atributo de la interrelación** N:M **Trabaja**, pues no posee más propiedades que el propio identificador. Si el mismo empleado pudiera trabajar con distintas funciones en el mismo departamento habría que emplear un atributo multivaluado, lo que tendría implicaciones en la transformación al relacional (el atributo "Función" debería pasar a formar parte de la clave primaria).

Para las cardinalidades de **Trabaja** se precisa un supuesto semántico complementario: **puede haber departamentos sin empleados** (por ejemplo, uno recién creado al que aún no se le haya asignado personal), aunque **no puede haber empleados sin departamento**.

Atributos de *EMPLEADO*: "Nº de Matrícula" (identificador principal), "Nombre", "NIF" (**identificador alternativo**, no principal), "Nº de Hijos", "Datos de Cuenta Corriente" y "Porcentaje de Retención". De *DEPARTAMENTO*: "Nombre" y "Sede" (**multivaluado**, pues admite varios valores y del enunciado no se desprende que tenga atributos propios).

*"Son datos propios de un justificante de nómina el ingreso total percibido […]"*

Se introducen "Ingreso Total", "Descuento Total", "Mes" y "Número de Orden" en *JUSTIFICANTE DE NÓMINA*. Dado que la identificación de un justificante se realiza a partir del número de matrícula del empleado que lo recibe, **la interrelación Recibe es en identificación** y por tanto *JUSTIFICANTE DE NÓMINA* es una **entidad débil**: su identificador principal engloba "Ejercicio", "Mes" y "Número de Orden" junto con el "Número de Matrícula" del empleado.

El atributo "Ejercicio" permite distinguir el mes a lo largo de diversos años; si el enunciado no lo introdujera habría que establecer otra manera de diferenciarlos (por ejemplo, enumerar los meses consecutivamente a partir de un año determinado, como 1900). Resultado: **figura 1.29**.

**PARTE 2** — *"Cada justificante de nómina consta de varias líneas (al menos una de ingresos) […]"*

Se distingue *LÍNEA DE NÓMINA*, con atributos "Nº de Línea" y "Cantidad". Las líneas serán de dos clases, ingresos y descuentos; podría pensarse en diferenciarlas con un atributo, pero dado que los descuentos tienen las propiedades "Base" y "Porcentaje", **es preferible introducir una jerarquía** y considerar esas clases como subtipos de *LÍNEA DE NÓMINA*.

La interrelación **Consta** entre *JUSTIFICANTE DE NÓMINA* y *LÍNEA DE NÓMINA* es similar a la que se da entre una factura y sus líneas de factura: se trata de una **agregación todo-parte** con **dependencia en identificación**, por lo que *LÍNEA DE NÓMINA* es débil y su identificador principal se compone del identificador principal del justificante junto al "Número de Línea" (numeración consecutiva dentro del mismo justificante).

La jerarquía de *LÍNEA DE NÓMINA* es **total** (toda línea es o de ingreso o de descuento) y **exclusiva** (sólo puede ser de uno de los dos tipos). Los atributos "Ingreso Total" y "Descuento Total" del justificante son **derivados**, pues se calculan a partir de la cantidad que figura en las líneas que lo componen. Resultado: **figura 1.30**.

**PARTE 3** — *"Toda línea de ingreso de un justificante de nómina responde a un único concepto retributivo […]"*

Se distingue *CONCEPTO RETRIBUTIVO*, con atributos "Código" (identificador principal) y "Descripción"; podría haberse considerado atributo multivaluado si no dispusiera de atributos propios.

El subtipo *LÍNEAS DE INGRESO* tiene una interrelación 1:N (**Responde**) con *CONCEPTO RETRIBUTIVO* **que no tiene el subtipo *LÍNEAS DE DESCUENTO***, lo que apoya la decisión de reflejar la jerarquía de líneas de manera explícita.

*"De cara a la contabilidad de la empresa, cada línea de un justificante de nómina se imputa al menos a un elemento de coste […]"*

Surge *ELEMENTO DE COSTE* con "Código" (identificador principal), "Descripción" y "Saldo". La interrelación **Imputa** entre *ELEMENTO DE COSTE* y *LÍNEA* afecta a ambos subtipos, por lo que **se establece sobre el supertipo**. Es N:M y se fuerza una cardinalidad mínima 1 en el extremo del elemento de coste: toda línea se imputa al menos a un elemento de coste.

*"Entre los elementos de coste se establece una jerarquía […]"*

Esa "jerarquía" es en realidad una **interrelación reflexiva** en la entidad: el típico caso de estructura arborescente propia de las jerarquías **implosión-explosión**. Es 1:N con cardinalidades (0,1) y (0,n): un hijo sólo puede tener un padre, mientras que un padre puede tener varios hijos. Se supone que un elemento de coste **no puede contener a ningún antecesor suyo**, pues en otro caso no se tendría un árbol sino un grafo. Resultado: **figura 1.31**.

**PARTE 4** — *"En determinadas fechas, que se deben recoger, cada elemento de coste se liquida con cargo a varios apuntes contables […]"*

Se obtiene *TRANSFERENCIA*, con atributos "Código" (necesario para diferenciar las transferencias entre sí, por lo que se considera identificador principal), "Cantidad" y "Datos de Cuenta Corriente" (atributo compuesto de "Banco", "Sucursal" y "Número de Cuenta"). Además existe *APUNTE CONTABLE* con "Código" (identificador principal) y "Cantidad".

La relación entre *TRANSFERENCIA*, *APUNTE CONTABLE* y *ELEMENTO DE COSTE* se modela con una **interrelación ternaria Liquida**, que posee además un atributo propio "Fecha", **multivaluado**, que permite distinguir las liquidaciones que afecten al mismo elemento de coste, transferencia y apunte contable. A partir del conocimiento del dominio de discurso se deduce que la **cardinalidad máxima en apunte contable es uno**: cada elemento de coste y transferencia que se liquidan se hace con cargo a un único apunte contable.

**No sería posible modelar esta interrelación ternaria como relaciones binarias**, dada la existencia del atributo "Fecha", que afecta por igual a los ejemplares que se combinan de las distintas entidades. Resultado: **figura 1.32**.

### Propuesta de solución

Se agrupan las soluciones parciales y se obtiene el esquema E/R de la **figura 1.33**. En la solución obtenida **no es preciso realizar análisis de redundancias**, pues no se han producido ciclos.

**Entidades**

| Entidad | Atributos |
|---|---|
| **EMPLEADO** | `N. Matríc.` (identificador principal), `Nombre`, `NIF` (identificador alternativo), `N. Hijos`, `% Retención`, `Cuenta` (compuesto: `Banco`, `Sucursal`, `N. Cuenta`) |
| **DEPARTAMENTO** | `Nombre` (identificador principal), `Sede` (multivaluado) |
| **JUSTIFICANTE DE NÓMINA** (débil, dependencia en identificación de EMPLEADO) | `Ejercicio` + `Mes` + `N. Orden` + nº de matrícula; `Ingreso` (derivado D1), `Descuento` (derivado D2) |
| **LÍNEA DE NÓMINA** (débil, dependencia en identificación de JUSTIFICANTE) | `N. Línea` + identificador del justificante; `Cantidad` (positiva en ingresos, negativa en descuentos) |
| **INGRESO / DESCUENTO** | Subtipos de LÍNEA (jerarquía **total y exclusiva**); DESCUENTO añade `Base` y `Porcentaje` |
| **CONCEPTO RETRIBUTIVO** | `Código` (identificador principal), `Descripción` |
| **ELEMENTO DE COSTE** | `Código` (identificador principal), `Descripción`, `Saldo` |
| **TRANSFERENCIA** | `Código` (identificador principal), `Cantidad`, `Cuenta` (compuesto: `Banco`, `Sucursal`, `N. Cuenta`) |
| **APUNTE CONTABLE** | `Código` (identificador principal), `Cantidad` |

**Interrelaciones**

| Interrelación | Entre | Cardinalidades | Atributos / notas |
|---|---|---|---|
| **Trabaja** (N:M) | EMPLEADO – DEPARTAMENTO | EMPLEADO (1,n) / DEPARTAMENTO (0,n) | `Función`. Puede haber departamentos sin empleados, no empleados sin departamento |
| **Recibe** (dependencia en identificación, 1:N) | EMPLEADO – JUSTIFICANTE DE NÓMINA | EMPLEADO (0,n) / JUSTIFICANTE (1,1) | Mínima 0: un recién contratado aún no ha recibido ninguno |
| **Consta** (dependencia en identificación, 1:N) | JUSTIFICANTE – LÍNEA | JUSTIFICANTE (1,n) / LÍNEA (1,1) | Agregación todo-parte |
| **Responde** (1:N) | CONCEPTO RETRIBUTIVO – INGRESO | CONCEPTO (0,n) / INGRESO (1,1) | Sólo afecta al subtipo INGRESO |
| **Imputa** (N:M) | ELEMENTO DE COSTE – LÍNEA | ELEMENTO (0,n) / LÍNEA (1,n) | Se establece sobre el supertipo LÍNEA |
| **Contiene** (reflexiva, 1:N) | ELEMENTO DE COSTE – ELEMENTO DE COSTE | contenido (0,1) / contenedor (0,n) | Jerarquía implosión-explosión (árbol, no grafo) |
| **Liquida** (ternaria, 1:N:M) | TRANSFERENCIA – APUNTE CONTABLE – ELEMENTO DE COSTE | APUNTE (1,1) / TRANSFERENCIA (1,n) / ELEMENTO (1,n) | `Fecha` (multivaluado). No descomponible en binarias |

### Supuestos semánticos complementarios y semántica no reflejada

- Se ha supuesto que puede haber departamentos sin empleados, por ejemplo, un departamento recién creado al cual aún no se le haya asignado personal.
- Se ha supuesto que un elemento de coste no puede contener ningún antecesor suyo.

No se pueden recoger en el esquema E/R los siguientes supuestos semánticos:

- Un empleado no puede recibir nóminas tras la extinción de su vida laboral.
- El que cada empleado reciba al menos un justificante de nómina cada mes.
- El que haya al menos una línea de ingresos en cada justificante.
- Secuencialidad del número de orden del justificante.
- Secuencialidad del número de línea del justificante.
- La cantidad en las líneas de ingreso se expresa como un número positivo y en las líneas de descuento como un número negativo.

---

## Problema 7: Entorno de ejecución

### Enunciado

Una empresa decide crear un único entorno de ejecución que controle la seguridad de acceso para todas sus aplicaciones informáticas. Para ello considera conveniente dividir sus aplicaciones en subsistemas funcionales especializados y establecer el control de acceso al nivel de estos subsistemas. Se desarrollará un motor de ejecución que, tomando como parámetros los contenidos de la BD, controlará la ejecución de los subsistemas y el acceso a los mismos. Este motor se hará cargo también de la navegación dentro de los subsistemas. Profundizando en este enfoque, se establecen los siguientes requisitos:

La unidad básica de acceso a los subsistemas es el denominado perfil de acceso. Un usuario tendrá acceso a todos los subsistemas a los que permiten acceder los distintos perfiles de que disfruta (al menos uno). Un perfil permite el acceso de al menos un subsistema y para cualquier subsistema habrá siempre un perfil que permita acceder al mismo.

De cada usuario se mantiene el DNI, nombre, teléfono y terminales en que trabaja.

De los perfiles de acceso, lo mismo que de los subsistemas, se mantiene un código y una descripción. De los subsistemas, se mantiene, además, la ventana en la que arranca.

Las ventanas están compuestas por controles; toda ventana tendrá un control que permita cerrarla. Todo control ha de emplearse en alguna ventana y el mismo control puede ser empleado en distintas ventanas. De las ventanas y controles se mantiene también un código y una descripción.

Los controles pueden ser de dos tipos: botones o ítems de menú. Para soportar la estructura jerárquica de menús, de un ítem de menú pueden depender otros ítems, pero no puede darse la situación de que el mismo ítem dependa de varios ítems. En los ítems de menú se ha de mantener forzosamente el texto que se visualizará en pantalla. De los controles de tipo botón se mantiene el nombre del icono que opcionalmente se visualizará.

La activación de un control tiene como consecuencia la ejecución de una única acción (todo control ejecutará una acción al menos). Una acción requiere siempre un control que pueda ejecutarla. De las acciones se mantiene el código y la descripción.

Las acciones pueden ser de dos tipos, de función y de llamada. Las acciones de función ejecutan una función interna del propio entorno (de la que se ha de guardar el nombre). Las acciones de llamada invocan una única ventana.

### Discusión del enunciado

**PARTE 1** — *"La unidad básica de acceso a los subsistemas es el denominado perfil de acceso. […]"*

Se detectan las entidades candidatas *SUBSISTEMA*, *PERFIL* y *USUARIO*. Al mismo tiempo se introduce la interrelación **Accede** entre *PERFIL* y *SUBSISTEMA*, de la cual se proporcionan las cardinalidades **mínimas** pero no las máximas (por lo que se supone el caso más general). Además se tiene **Disfruta** entre *USUARIO* y *PERFIL*, de la cual se dan las cardinalidades del usuario respecto de los perfiles; en el sentido contrario hay que suponer —por generalidad y conocimiento del universo del discurso— que varios usuarios pueden compartir perfiles y que puede haber perfiles que no tengan usuarios. Por tanto, las tres entidades candidatas son **entidades reales**.

En una lectura alternativa de este primer párrafo podría haberse pensado que aparecían las tres entidades y entre éstas **una sola interrelación ternaria Accede**. Esta alternativa se desecha, ya que la relación entre *USUARIO* y *SUBSISTEMA* **no es directa**, sino que tiene a *PERFIL* como elemento intermedio: el usuario accede a aquellos subsistemas cuando se lo permiten los perfiles de que disfruta.

*"De cada usuario se mantiene el DNI, nombre, teléfono y terminales en que trabaja."*

Se decide emplear el "DNI" como identificador principal de *USUARIO*, mientras que "Teléfono" puede considerarse **identificador alternativo**. "Terminales" se considera **atributo multivaluado**.

*"De los perfiles de acceso, lo mismo que de los subsistemas, se mantiene un código y una descripción. […]"*

*PERFIL* y *SUBSISTEMA* tienen "Código" (identificador principal) y "Descripción". *SUBSISTEMA* tendría además "Ventana de Arranque" (figura 1.34).

**PARTE 2** — *"Las ventanas están compuestas por controles; toda ventana tendrá un control que permita cerrarla. […]"*

Se distinguen *VENTANA* y *CONTROL*, ambas con "Código" (identificador principal) y "Descripción", y la interrelación **Compuesta** entre ellas. El hecho de que toda ventana tenga un control que permita cerrarla indica que **cualquier ventana tiene como mínimo un botón**, precisamente el que permite cerrarla. En este caso el sentido de la frase **no pretende que haya diferentes tipos de controles**: los controles se distinguirán entre sí por la acción que realizan (entre otras cosas, cerrar la ventana), pero no procede introducir un tipo especial de control para cualquier acción que éstos puedan realizar. Si se hubiese introducido el subtipo de los controles que cierran una ventana, debería eliminarse.

Al aparecer *VENTANA* como entidad, hay que **replantear el atributo "Ventana de Arranque"** de *SUBSISTEMA* y preguntarse si no se trata realmente de una interrelación: efectivamente, todo subsistema debería arrancar en una ventana y la misma ventana podría emplearse como punto de arranque de diversos subsistemas (no se afirma nada en contra). Por ello se introduce la interrelación **Arranca**.

*"Los controles pueden ser de dos tipos: botones o ítems de menú. […]"*

Se introducen dos clases de controles: *BOTÓN* e *ÍTEM*. Los ítems tienen "Texto" como atributo específico; los botones tienen "Icono" con el nombre del fichero de imagen que opcionalmente se visualizará — este atributo **admite nulos**, pues los botones que no requieran icono no tendrán valor. Estas entidades se relacionan con *CONTROL* mediante una interrelación **Es-Un**: una jerarquía **total** (no hay otros tipos de controles) y **exclusiva** (un ítem de menú no es un botón ni viceversa).

Aparece nuevamente una **estructura jerárquica arborescente** en el caso de ítems de menú: se emplea la interrelación reflexiva **Depende**, 1:N, con cardinalidades (0,1) y (0,n) —un hijo sólo puede tener un padre, un padre puede tener varios hijos—. Para evitar ciclos, es preciso exigir que **un ítem de menú no pueda depender de sí mismo ni de ningún antecesor suyo** (figura 1.35).

**PARTE 3** — *"La activación de un control tiene como consecuencia la ejecución de una única acción (todo control ejecutará una acción al menos). […]"*

Se tiene la entidad *ACCIÓN* con "Código" (identificador principal) y "Descripción", y una interrelación 1:N **Ejecuta** que relaciona las acciones con los controles que las ejecutan, con **cardinalidad mínima 1 en ambos extremos**.

*"Las acciones pueden ser de dos tipos, de función y de llamada. […]"*

Se introduce una jerarquía **total y exclusiva** con los subtipos *LLAMADA* y *FUNCIÓN* del supertipo *ACCIÓN*. Las funciones tendrán un atributo "Nombre", que puede considerarse **identificador alternativo** de *FUNCIÓN*. Las llamadas no tienen atributos propios, pero sí una interrelación 1:N **Invoca** con *VENTANA*, que permite reflejar en cada acción de llamada la ventana que ésta invoca (figura 1.36).

### Propuesta de solución

Agrupando las soluciones parciales se obtiene el esquema E/R de la **figura 1.37**. Aunque existe un ciclo entre **Invoca**, **Compuesta** y **Ejecuta**, estas interrelaciones **no son semánticamente equivalentes**, lo que significa que no existe redundancia: la semántica de **Invoca** es diferente de la de **Compuesta** y **Ejecuta**, la de **Compuesta** diferente de la de **Invoca** y **Ejecuta**, y la de **Ejecuta** diferente de la de **Invoca** y **Compuesta**.

**Entidades**

| Entidad | Atributos |
|---|---|
| **USUARIO** | `DNI` (identificador principal), `Nombre`, `Tfno.` (identificador alternativo), `Terminales` (multivaluado) |
| **PERFIL** | `Código` (identificador principal), `Descripción` |
| **SUBSISTEMA** | `Código` (identificador principal), `Descripción` |
| **VENTANA** | `Código` (identificador principal), `Descripción` |
| **CONTROL** (supertipo) | `Código` (identificador principal), `Descripción` |
| **ÍTEM / BOTÓN** | Subtipos de CONTROL (jerarquía **total y exclusiva**); ÍTEM añade `Texto` (obligatorio), BOTÓN añade `Icono` (opcional, admite nulos) |
| **ACCIÓN** (supertipo) | `Código` (identificador principal), `Descripción` |
| **FUNCIÓN / LLAMADA** | Subtipos de ACCIÓN (jerarquía **total y exclusiva**); FUNCIÓN añade `Nombre` (identificador alternativo); LLAMADA no tiene atributos propios |

**Interrelaciones**

| Interrelación | Entre | Cardinalidades | Semántica |
|---|---|---|---|
| **Disfruta** (N:M) | USUARIO – PERFIL | USUARIO (1,n) / PERFIL (0,n) | Todo usuario disfruta al menos un perfil; puede haber perfiles sin usuarios |
| **Accede** (N:M) | PERFIL – SUBSISTEMA | PERFIL (1,n) / SUBSISTEMA (1,n) | Todo perfil permite acceder al menos a un subsistema y todo subsistema tiene al menos un perfil |
| **Arranca** (1:N) | SUBSISTEMA – VENTANA | SUBSISTEMA (1,1) / VENTANA (0,n) | Todo subsistema arranca en una ventana; una ventana puede ser arranque de varios |
| **Compuesta** (N:M) | VENTANA – CONTROL | VENTANA (1,n) / CONTROL (1,n) | Toda ventana tiene al menos un control; todo control se emplea en alguna ventana |
| **Depende** (reflexiva, 1:N) | ÍTEM – ÍTEM | hijo (0,1) / padre (0,n) | Estructura arborescente de menús |
| **Ejecuta** (1:N) | ACCIÓN – CONTROL | ACCIÓN (1,n) / CONTROL (1,1) | Todo control ejecuta una única acción; toda acción requiere al menos un control |
| **Invoca** (1:N) | LLAMADA – VENTANA | LLAMADA (1,1) / VENTANA (0,n) | Cada acción de llamada invoca una única ventana |

### Supuestos semánticos complementarios y semántica no reflejada

- Se supone que un ítem de menú no puede depender de él mismo ni de ningún antecesor suyo.
- Se ha supuesto que un perfil permita el acceso a varios subsistemas y que a un subsistema puedan acceder varios perfiles.
- Se ha supuesto que varios usuarios puedan tener el mismo perfil de acceso.
- Se ha supuesto que varios subsistemas puedan arrancar en la misma ventana.
- Se ha supuesto que la misma ventana pueda ser invocada por varias acciones de llamada.

No se ha podido recoger en el esquema E/R el siguiente supuesto semántico:

- Cualquier ventana tiene entre sus controles uno cuya acción asociada es la correspondiente acción de cerrarla.

---

## Problema 8: Organizaciones No Gubernamentales

### Enunciado

La coordinadora nacional de Organizaciones No Gubernamentales (ONG's) desea mantener una base de datos de las asociaciones de este tipo que existen en nuestro país. Para ello necesita almacenar información sobre cada asociación, los socios que las componen, los proyectos que realizan y los trabajadores de las mismas.

De las asociaciones se desea almacenar su CIF, denominación, dirección y provincia, su tipo (ecologista, integración, desarrollo...), así como si está declarada de utilidad pública por el Ministerio del Interior.

Cada asociación está formada por socios de los que se precisa conocer su DNI, nombre, dirección, provincia, fecha de alta en la asociación, la cuota mensual con que colaboran y la aportación anual que realizan (que se obtendrá multiplicando la cuota mensual por los meses del año).

Los trabajadores de estas organizaciones pueden ser de dos tipos: asalariados y voluntarios.

Los asalariados son trabajadores que cobran un sueldo y ocupan cierto cargo en la asociación. Se desea almacenar la cantidad que éstos pagan a la seguridad social y el tanto por ciento de IRPF que se les descuenta.

Los voluntarios trabajan en la organización desinteresadamente, siendo preciso conocer su edad, profesión y las horas que dedican a la asociación a efectos de cálculo de estadísticas.

Cada trabajador se identifica por su DNI, tiene un nombre y una fecha de ingreso.

Un socio no puede ser trabajador de la asociación.

Las asociaciones llevan a cabo proyectos a los que están asignados sus trabajadores. Un trabajador puede trabajar en diferentes proyectos de un mismo país. De cada proyecto se desea almacenar su número de identificación dentro de la asociación, en qué país se lleva a cabo y en qué zona de éste, así como el objetivo que persigue y el número de beneficiarios a los que afecta. Un proyecto se compone a su vez de subproyectos (que tienen entidad de proyectos).

### Discusión del enunciado

**PARTE 1** — *"De las asociaciones se desea almacenar su CIF, denominación, dirección y provincia […]"*
*"Cada asociación está formada por socios de los que se precisa conocer su DNI, nombre, dirección, provincia, fecha de alta en la asociación, la cuota mensual con que colaboran y la aportación anual que realizan […]"*

Se distinguen las entidades *ASOCIACIÓN* y *SOCIO*. De la primera se toma el "CIF" como identificador principal (se supone único para cada asociación); además se puede suponer que no existen dos asociaciones con la misma denominación, por lo que "Denominación" puede ser **identificador alternativo**. De *SOCIO*, el "DNI" se considera identificador principal.

Entre ambas existe la interrelación **Está_Formada**: un socio debe pertenecer por lo menos a una asociación (cardinalidad mínima 1) y, como en principio el enunciado no dice nada en contra de que una persona pueda ser socio de varias asociaciones, la máxima es *n*. Una asociación puede estar formada por uno o varios socios, por lo que **Está_Formada** es **N:M**.

Esta interrelación tiene un atributo propio "F_Alta" con la fecha en la que un socio es dado de alta en una asociación determinada. **Se supone por simplicidad que sólo interesan los datos de los socios actuales**, por tanto un socio sólo tendrá una única fecha de alta, aunque se hubiera dado de baja y vuelto a apuntar en diferentes ocasiones.

"Cuota Mensual" y "Aportación Anual" se consideran **atributos de la interrelación** *Está_Formada*: si se consideraran propios de *SOCIO* no se recogerían las cuotas y aportaciones realizadas a las distintas asociaciones de las que se puede ser socio. Además, "Aportación Anual" se considera **atributo derivado**, pues se calcula mediante una función de la cuota mensual.

*"Los trabajadores de estas organizaciones pueden ser de dos tipos: asalariados y voluntarios. […]"*
*"Cada trabajador se identifica por su DNI, tiene un nombre y una fecha de ingreso."*
*"Un socio no puede ser trabajador de la asociación."*

La clasificación de trabajadores obliga a introducir una jerarquía **total y sin solapamiento** con supertipo *TRABAJADOR* y subtipos *ASALARIADO* y *VOLUNTARIO*. El DNI, el nombre y la fecha de ingreso son comunes, por lo que son atributos propios del supertipo, siendo "DNI" el identificador principal.

Mención especial merece el atributo "Edad" de *VOLUNTARIO*: **en cualquier tipo de entidad en el que se incluya, este atributo debe ser siempre derivado de la fecha de nacimiento** (pues se puede calcular en función de ésta), lo que llevaría, en caso de considerarlo, a introducir la fecha de nacimiento como atributo.

Que un socio no pueda ser trabajador obliga a introducir una nueva jerarquía *PARTICIPANTE*, donde esta entidad actúa como supertipo y *TRABAJADOR* y *SOCIO* como subtipos. Esta jerarquía será **total** (no existen más tipos de participantes) y **sin solapamiento** (para exigir la exclusividad); al establecerla, "DNI" y "Nombre" pasan a ser atributos del supertipo.

Se define además la interrelación **Trabaja** entre *ASOCIACIÓN* y *TRABAJADOR*, **1:N**, suponiendo que ningún trabajador, aunque sea voluntario, puede trabajar en más de una asociación (figura 1.38).

Para modelar que un trabajador no puede ser socio se podría haber pensado en **no** construir la jerarquía *PARTICIPANTE*, sino en una **interrelación exclusiva** (figura 1.39); pero entonces no habría forma de reflejar que un socio no puede trabajar en la asociación, pues lo que se representaría es que **por cada asociación o bien trabajan trabajadores o bien está formada por socios, pero no ambos a la vez**.

Por último, en la solución de la figura 1.38 un trabajador no puede ser socio de ninguna asociación. Si se quisiera permitir, la jerarquía de *PARTICIPANTE* no debería ser exclusiva y además las interrelaciones **Trabaja** y **Está_Formada** deberían ser exclusivas, para impedir que en una misma asociación una persona trabaje y sea socio.

**PARTE 2** — *"Las asociaciones llevan a cabo proyectos a los que están asignados sus trabajadores. […]"*

Se incluye *PROYECTO*. Como de cada proyecto se desea almacenar el número de identificación **dentro de la asociación** que lo lleva a cabo, *PROYECTO* es una **entidad débil** respecto de *ASOCIACIÓN*, relacionada con ella a través de la **dependencia en identificación** 1:N **Lleva**. Si se supone que toda asociación debe llevar a cabo al menos un proyecto, la cardinalidad mínima será 1; en otro caso será 0 — **se opta por la primera suposición**. Por otro lado parece lógico que cada proyecto sea asignado a una única asociación.

Un proyecto se puede componer de subproyectos que tienen entidad de proyectos, es decir, todo subproyecto es un proyecto: se establece la **interrelación reflexiva Compuesto**, 1:N, puesto que cada subproyecto (en caso de que lo sea) debe serlo de un único proyecto (figura 1.40).

Se descartan dos interrelaciones ternarias:

- *ASOCIACIÓN – TRABAJADOR – PROYECTO*: al ser cada trabajador y cada proyecto de una única asociación **no es necesaria**; y teniendo en cuenta la dependencia en identificación de *PROYECTO* con respecto a *ASOCIACIÓN*, esta solución **carece por completo de sentido**.
- *TRABAJADOR – PAÍS – PROYECTO*: podría pensarse que refleja que un trabajador sólo trabaja en proyectos de un determinado país, pero **las cardinalidades admitidas no lo permiten** (lo que reflejaría esa interrelación es que un proyecto asignado a un trabajador se lleva a cabo en un país, y no que todos los proyectos asignados a un mismo trabajador se lleven a cabo en un mismo país).

> **Observación.** Como consecuencia de descartar ambas ternarias, el esquema definitivo (figura 1.41) **no incluye ninguna interrelación entre *TRABAJADOR* y *PROYECTO***: la asignación de trabajadores a proyectos no queda recogida. El propio libro lo señala indirectamente en el último supuesto no reflejado.

### Propuesta de solución

La **figura 1.41** muestra la solución definitiva.

**Entidades**

| Entidad | Atributos |
|---|---|
| **PARTICIPANTE** (supertipo) | `DNI` (identificador principal), `Nombre` |
| **TRABAJADOR** (subtipo de PARTICIPANTE, a su vez supertipo) | `F_Ing` (fecha de ingreso) |
| **ASALARIADO / VOLUNTARIO** | Subtipos de TRABAJADOR (jerarquía **total y sin solapamiento**, discriminante `Tipo`); ASALARIADO: `SS`, `IRPF`; VOLUNTARIO: `Edad` (**derivado** de la fecha de nacimiento), `Profesión`, `Horas` |
| **SOCIO** (subtipo de PARTICIPANTE) | `Provincia`, `Dirección` |
| **ASOCIACIÓN** | `CIF` (identificador principal), `Denominación` (identificador alternativo), `Provincia`, `Tipo`, `Entidad Pública` |
| **PROYECTO** (débil, dependencia en identificación de ASOCIACIÓN) | `Id_Proyecto` / `N. Id` + CIF de la asociación; `País`, `Zona`, `Objetivo`, `Beneficiarios` |

Las jerarquías *PARTICIPANTE* y *TRABAJADOR* llevan cardinalidad (1,1) en el supertipo y (0,1) en cada subtipo.

**Interrelaciones**

| Interrelación | Entre | Cardinalidades | Atributos / notas |
|---|---|---|---|
| **Está_Formada** (N:M) | ASOCIACIÓN – SOCIO | ASOCIACIÓN (1,n) / SOCIO (1,n) | `F_Alta`, `Cuota` (mensual), `Aportación` (anual, **derivada** de la cuota) |
| **Trabaja** (1:N) | ASOCIACIÓN – TRABAJADOR | ASOCIACIÓN (1,n) / TRABAJADOR (1,1) | Ningún trabajador trabaja en más de una asociación |
| **Lleva** (dependencia en identificación, 1:N) | ASOCIACIÓN – PROYECTO | ASOCIACIÓN (1,n) / PROYECTO (1,1) | Toda asociación lleva al menos un proyecto |
| **Compuesto** (reflexiva, 1:N) | PROYECTO – PROYECTO | subproyecto (0,1) / proyecto (0,n) | Todo subproyecto es un proyecto |

### Supuestos semánticos complementarios y semántica no reflejada

- El atributo "Tipo" se puede describir como un dominio que agrupa a todos los tipos de ONG's (ecologista, integración...). De igual forma se puede considerar la "Entidad Pública" como un dominio que permite los valores SÍ o NO.
- Se ha supuesto que un trabajador asalariado en ningún caso puede ser voluntario y viceversa.
- Habría que comprobar que los subproyectos de un mismo proyecto se realizan en el mismo país en el que se realiza el proyecto.
- Tampoco se puede reflejar el hecho de que todos los proyectos asignados a un trabajador sean del mismo país.
- Con este diseño no se puede obligar a que un socio de una asociación no pueda trabajar en otra.

---

## Problema 9: Administración de fincas

### Enunciado

Una firma de abogados dedicada a la administración de fincas desea tener una base de datos para facilitar la gestión de la información de sus clientes, es decir, de las distintas comunidades de vecinos que administra. La información que debe contener la BD concierne a los aspectos que se describen a continuación.

La firma tiene varios abogados y cada uno de ellos ejerce de administrador de una o más comunidades de vecinos, por lo que cobra a cada una de ellas unos honorarios anuales. Una comunidad de vecinos es gestionada por un único administrador (Nombre, DNI y Nº de Colegiado). Las funciones de un administrador, sobre las que en este caso interesa guardar información, consisten en llevar la contabilidad de la comunidad, gestionando los recibos que pagan los vecinos mensualmente, así como los pagos a las distintas compañías que proporcionan algún servicio a la comunidad (limpieza, ascensores, seguridad, luz, etc.).

De las empresas que tienen contratadas las distintas comunidades de vecinos (por ejemplo, Iberdrola, Unión Fenosa, OTIS, etc.) se guarda su nombre, CIF, dirección, teléfono y una persona de contacto. Además, interesa tener estas compañías agrupadas en distintos sectores (luz, seguridad, ascensores, etc.).

De cada comunidad de vecinos gestionada por la firma de abogados interesa almacenar un código identificador, su nombre, calle, código postal y población. Cada comunidad consta de una serie de propiedades que pueden ser de tres tipos (vivienda particular, local comercial y oficina). Cada propiedad se caracteriza por un número de portal, planta y letra, un nombre y apellidos del propietario con su dirección completa (que puede ser ésta u otra) y un teléfono de contacto, un porcentaje de participación en los gastos de la comunidad así como los datos de la cuenta bancaria en la que el propietario desea se le domicilie el pago de los recibos.

Si el propietario no habita en su propiedad entonces se necesitan sus datos (nombre, apellidos, dirección y teléfono de contacto) así como los del inquilino que la habita (nombre, apellidos y teléfono de contacto), en caso de que esté habitada la propiedad. Si el propietario habita en la propiedad sólo son necesarios sus datos (nombre, apellidos, teléfono de contacto).

Si la vivienda es particular se guardará el número de habitaciones de que dispone; si es un local comercial se almacenará el tipo de comercio que se desarrolla en él y el horario (en caso de que esté en uso); si es una oficina se guardará la actividad a la que se destina.

Cada comunidad de vecinos tiene además un presidente y varios vocales (nombre, apellidos y propiedad de la que son dueños) elegidos entre todos los propietarios, que se encargan de tratar directamente con el administrador los distintos problemas que pudieran surgir.

En cuanto a la contabilidad, cada comunidad de vecinos tiene una cuenta en un banco. De los distintos bancos se almacena el código de banco, el nombre y una persona de contacto, mientras que para una cuenta bancaria se guarda un código de cuenta (que consta de un código de sucursal, dos dígitos de control y un número de cuenta) y un saldo. Para identificar una cuenta es necesario añadir al código de cuenta el código del banco en el que se encuentra.

Es necesario almacenar dos tipos de apuntes (ingresos y gastos) para la contabilidad de cada comunidad de vecinos:

- Por un lado, aunque es el banco el que emite los recibos de las cuotas de comunidad a los distintos propietarios, el administrador guarda información sobre dichos recibos que se ingresan en las cuentas bancarias de las comunidades, es decir, el número de recibo, fecha, importe y si se ha podido cobrar o no. Esta última información es importante para realizar a final de cada trimestre una relación de impagados.
- En cuanto a los apuntes relativos a los gastos se tienen los importes que cobran las empresas contratadas por cada comunidad de vecinos. Las compañías cobran sus recibos (Número de recibo, fecha e importe) cargándolos en la cuenta de cada comunidad.

### Discusión del enunciado

**PARTE 1** — *"La firma tiene varios abogados y cada uno de ellos ejerce de administrador de una o más comunidades de vecinos […]"*

Se detectan como posibles entidades *ADMINISTRADOR* y *COMUNIDAD DE VECINOS*. **No es necesaria una entidad *FIRMA***, puesto que se trata de gestionar sólo la firma en cuestión dedicada a la administración de fincas: sólo habría una ocurrencia de esta entidad.

Para reflejar que un abogado ejerce de administrador de una o varias comunidades se requiere la interrelación 1:N binaria **Gestiona**, cuyas cardinalidades indican que una comunidad de vecinos es gestionada por un único administrador y un administrador puede gestionar o bien ninguna o bien varias comunidades. Se distingue además un atributo en la interrelación: los "Honorarios" que cobra cada administrador a cada comunidad que gestiona.

El identificador principal de *ADMINISTRADOR* es "Núm_Colegiado"; el resto de atributos son el "DNI" (**identificador alternativo**) y el "Nombre".[^admin]

[^admin]: El texto del libro dice literalmente "el identificador principal de la entidad *COMUNIDAD DE VECINOS* puede ser el Núm_Colegiado"; por el contexto y por la figura 1.42 se trata claramente de *ADMINISTRADOR*.

*"De las empresas que tienen contratadas las distintas comunidades de vecinos […]"*

Se distingue la entidad *COMPAÑÍA*, con "CIF" como identificador principal, "Nombre", "Dirección", "Persona de Contacto", "Teléfono" y "Sector". **"Sector" es un atributo univaluado**, puesto que se supone que una compañía pertenece a un único sector.

Aparece también la interrelación **Contrata** entre *COMUNIDAD DE VECINOS* y *COMPAÑÍA*, de tal manera que una comunidad puede tener contratadas varias compañías (puede que no tenga ninguna al principio) y una compañía puede ser contratada por una o varias comunidades (figura 1.42).

Los recibos de la comunidad y los pagos a las compañías se detallarán con supuestos adicionales en la Parte 3.

**PARTE 2** — *"De cada comunidad de vecinos gestionada por la firma de abogados interesa almacenar un código identificador, su nombre, calle, código postal y población."*

Atributos de *COMUNIDAD DE VECINOS*: "Código de Comunidad" (identificador principal), "Nombre", "Calle", "Código Postal" y "Población".

*"Cada comunidad consta de una serie de propiedades que pueden ser de tres tipos […]"*

Existe la entidad *PROPIEDAD*, que engloba las viviendas particulares, los locales comerciales y las oficinas de cada comunidad, y la interrelación **Consta** entre *COMUNIDAD DE VECINOS* y *PROPIEDAD*, de tal forma que una propiedad pertenece a una única comunidad y una comunidad consta de una propiedad como mínimo.

Los atributos de *PROPIEDAD* son "Portal", "Planta", "Letra", "Porcentaje" (participación en los gastos de la comunidad, que no es igual para todas las propiedades pues depende de su tamaño) y "Nº Cuenta". *PROPIEDAD* es una **entidad débil**, pues cada propiedad requiere para su identificación el "Código de Comunidad" a la que pertenece: el portal, planta y letra de una determinada propiedad pueden repetirse en distintas comunidades.

*"Si el propietario no habita en su propiedad entonces se necesitan sus datos […]"*

Los datos de propietario e inquilino se modelan como **atributos compuestos**:

- Como una propiedad siempre tiene un propietario, se necesita un atributo **obligatorio** "Nombre Propietario" (nombre y apellidos), "Teléfono de Contacto" y "Dirección". El atributo "Dirección" es a su vez **opcional**: no tendrá valor si el propietario habita en su propiedad; tendrá valor si habita en otra vivienda.
- Para el inquilino se utiliza un atributo compuesto **opcional** (puede que la propiedad no tenga inquilino) formado por "Nombre Inquilino" y "Teléfono de Contacto".

*"Si la vivienda es particular se guardará el número de habitaciones […]"*

Se distinguen tres tipos de propiedades, cada una con atributos específicos, por lo que se requieren tres tipos de entidades que formarán una **jerarquía** con el supertipo *PROPIEDAD*: *VIVIENDA PARTICULAR* ("Número de Habitaciones"), *OFICINA* ("Actividad") y *LOCAL COMERCIAL* ("Tipo Comercio" y "Horario", ambos opcionales).

*"Cada comunidad de vecinos tiene además un presidente y varios vocales […]"*

Los presidentes y vocales se modelan **como interrelaciones**:

- **Presidente** entre *COMUNIDAD DE VECINOS* y *PROPIEDAD*: una comunidad tiene una única propiedad cuyo propietario es presidente y, para una determinada propiedad, puede que su propietario sea o no presidente de una comunidad.
- **Vocal**: una comunidad de vecinos tiene varios vocales (como mínimo uno) y una determinada propiedad puede que sea o no vocal.

Además, **Presidente** y **Vocal** son **exclusivas**: si una propiedad figura como presidente no puede figurar como vocal y viceversa (figura 1.43).

**PARTE 3** — *"En cuanto a la contabilidad, cada comunidad de vecinos tiene una cuenta en un banco. […]"*

Se necesitan las entidades *BANCO* y *CUENTA*. *BANCO* tiene "Código Banco", "Nombre" y "Persona de Contacto". *CUENTA* es una **entidad débil**, pues necesita el código de banco para su identificación: su identificador principal es la concatenación de "Sucursal", "DC" (dígito de control), "Número" y "Código Banco". Además contiene el atributo "Saldo".

Para conocer qué cuenta tiene cada comunidad se necesita la interrelación **Controlada** entre *COMUNIDAD DE VECINOS* y *CUENTA*, cuyas cardinalidades denotan que una comunidad tiene una única cuenta asociada y que una determinada cuenta corresponde a una única comunidad.

*"Es necesario almacenar dos tipos de apuntes (ingresos y gastos) […] el número de recibo, fecha, importe y si se ha podido cobrar o no. […]"*

Se distingue la entidad *RECIBO CUOTA COMUNIDAD*, correspondiente a las cuantías que pagan los propietarios; tiene los atributos "Número Recibo" (identificador principal), "Fecha", "Importe" y "Estado" (para saber si se ha cobrado o no). Para saber a qué propiedad pertenece cada recibo se necesita la interrelación **Corresponde** entre *PROPIEDAD* y *RECIBO CUOTA COMUNIDAD*: un recibo corresponde a una única propiedad y a una propiedad le corresponden varios recibos.

**Podría pensarse que es necesaria una interrelación Se Ingresa** entre *CUENTA* y *RECIBO CUOTA COMUNIDAD*, **pero esta interrelación es redundante**, puesto que esa información puede obtenerse a través de las interrelaciones **Corresponde** y **Controlada**.

*"En cuanto a los apuntes relativos a los gastos se tienen los importes que cobran las empresas contratadas […]"*

Se necesita la entidad *RECIBO COMPAÑÍA*, con "Número Recibo" (identificador principal), "Fecha" e "Importe". Para saber a qué compañía pertenece cada recibo se requiere la interrelación **Emite** entre *COMPAÑÍA* y *RECIBO COMPAÑÍA*, de tal manera que un recibo corresponde a una única compañía y una compañía puede emitir varios recibos. Por último, la interrelación **Se Carga** entre *RECIBO COMPAÑÍA* y *CUENTA* denota en qué cuentas se cargan los distintos recibos que emiten las empresas (un recibo se carga en una única cuenta y en una cuenta se pueden cargar varios recibos) (figura 1.44).

### Propuesta de solución

El esquema E/R final se muestra en la **figura 1.45**.

**Entidades**

| Entidad | Atributos |
|---|---|
| **ADMINISTRADOR** | `Núm_Colegiado` (identificador principal), `DNI` (identificador alternativo), `Nombre` |
| **COMUNIDAD DE VECINOS** | `Cód_Comunidad` (identificador principal), `Nombre`, `Calle`, `Cód_Postal`, `Población` |
| **COMPAÑÍA** | `CIF` (identificador principal), `Nombre`, `Dirección`, `Persona Contacto`, `Teléfono`, `Sector` (univaluado) |
| **PROPIEDAD** (débil, dependencia en identificación de COMUNIDAD) | `Portal`, `Planta`, `Letra` + código de comunidad; `Porcentaje`, `Nº Cuenta`; `Nombre Prop.` + `Tfn. Contacto` + `Dirección Prop.` (compuesto; la dirección, opcional); `Nombre Inquilino` + `Tfn. Contacto` (compuesto **opcional**) |
| **VIVIENDA PARTICULAR / OFICINA / LOCAL COMERCIAL** | Subtipos de PROPIEDAD; `Núm. Habitaciones` / `Actividad` / `Tipo Comercio` y `Horario` (opcionales) |
| **BANCO** | `Cód_Banco` (identificador principal), `Nombre`, `Persona Contacto` |
| **CUENTA** (débil, dependencia en identificación de BANCO) | `Sucursal` + `DC` + `Número` + código de banco; `Saldo` |
| **RECIBO CUOTA COMUNIDAD** | `Núm. Recibo` (identificador principal), `Fecha`, `Importe`, `Estado` |
| **RECIBO COMPAÑÍA** | `Núm. Recibo` (identificador principal), `Fecha`, `Importe` |

**Interrelaciones**

| Interrelación | Entre | Cardinalidades | Atributos / notas |
|---|---|---|---|
| **Gestiona** (1:N) | ADMINISTRADOR – COMUNIDAD DE VECINOS | ADMINISTRADOR (0,n) / COMUNIDAD (1,1) | `Honorarios` (anuales) |
| **Contrata** (N:M) | COMUNIDAD DE VECINOS – COMPAÑÍA | COMUNIDAD (0,n) / COMPAÑÍA (1,n) | Una comunidad puede no tener ninguna compañía contratada al principio |
| **Consta** (dependencia en identificación, 1:N) | COMUNIDAD DE VECINOS – PROPIEDAD | COMUNIDAD (1,n) / PROPIEDAD (1,1) | Una comunidad consta de una propiedad como mínimo |
| **Presidente** (1:1) | COMUNIDAD DE VECINOS – PROPIEDAD | COMUNIDAD (1,1) / PROPIEDAD (0,1) | **Exclusiva** con Vocal |
| **Vocal** (1:N) | COMUNIDAD DE VECINOS – PROPIEDAD | COMUNIDAD (1,n) / PROPIEDAD (0,1) | Como mínimo un vocal. **Exclusiva** con Presidente |
| **Tiene** (dependencia en identificación, 1:N) | BANCO – CUENTA | BANCO (1,n) / CUENTA (1,1) | |
| **Controlada** (1:1) | COMUNIDAD DE VECINOS – CUENTA | COMUNIDAD (1,1) / CUENTA (1,1) | |
| **Corresponde** (1:N) | PROPIEDAD – RECIBO CUOTA COMUNIDAD | PROPIEDAD (1,n) / RECIBO CUOTA (1,1) | |
| **Emite** (1:N) | COMPAÑÍA – RECIBO COMPAÑÍA | COMPAÑÍA (1,n) / RECIBO COMPAÑÍA (1,1) | |
| **Se Carga** (1:N) | CUENTA – RECIBO COMPAÑÍA | CUENTA (1,n) / RECIBO COMPAÑÍA (1,1) | |

La interrelación **Se Ingresa** entre *CUENTA* y *RECIBO CUOTA COMUNIDAD* se **descarta por redundante**.

**Alternativas de modelado planteadas por el libro**

- **Figura 1.46 — jerarquía de recibos.** *RECIBO COMPAÑÍA* y *RECIBO CUOTA COMUNIDAD* tienen tres atributos comunes ("Número Recibo", "Fecha" e "Importe"), lo que permitiría definir una jerarquía **total y exclusiva** con supertipo *RECIBO*. El subtipo *RECIBO COMPAÑÍA* no tendría atributos propios y *RECIBO CUOTA COMUNIDAD* contendría el atributo "Estado". Los subtipos mantendrían las mismas interrelaciones.
- **Figura 1.47 — jerarquía de cuentas.** Mantener también una jerarquía entre las cuentas bancarias de las comunidades y las de los propietarios: el supertipo sería *CUENTA* con "Cód_Cuenta" como identificador principal (formado por "Código Banco", "Sucursal", "DC" y "Número"), y los subtipos *CUENTA COMUNIDAD* (con el atributo "Saldo") y *CUENTA PROPIETARIO* (sin atributos propios). En este caso se eliminaría el atributo "Nº Cuenta" de *PROPIEDAD* y se definiría una nueva interrelación **Es De** entre *PROPIEDAD* y *CUENTA PROPIETARIO*, de tal forma que una cuenta de propietario pertenece a una única propiedad y una propiedad tiene una única cuenta de propietario.

### Supuestos semánticos complementarios y semántica no reflejada

No ha sido necesario realizar supuestos adicionales.

---

## Problema 10: Venta de cocinas

### Enunciado

Una empresa dedicada a comercializar cocinas desea aumentar su control sobre aquellos elementos que le afectan. Del resultado del análisis que realiza obtiene las siguientes informaciones:

Hay una serie de fabricantes de muebles de cocina. De cada fabricante se dispone de un nombre, una dirección y una relación de números de teléfono. Cada uno de ellos fabrica varios muebles de cocina. Un mueble de cocina tiene una determinada línea, un determinado color, unas dimensiones dadas (ancho * alto * largo), y puede tener una de las siguientes categorías excluyentes: mueble alto, mueble bajo, panel y encimera. De los muebles bajos interesa saber la altura sobre el suelo y de las encimeras interesa saber su tipo (mármol o aglomerado).

Cada fabricante puede trabajar con varios distribuidores y cada distribuidor trabaja al menos con un fabricante. De un distribuidor se dispone del nombre, dirección y una relación de números de teléfono.

Una cocina la componen una serie de muebles de cocina de distinto tipo, cada mueble de cocina sólo podrá formar parte de una única cocina. De una cocina nos interesa saber el número de muebles que la componen, así como cuántos de ellos hay de cada tipo.

Cada cocina la puede vender un único distribuidor en una determinada fecha de venta, aunque cada distribuidor puede vender varias cocinas. Un distribuidor puede ceder una cocina a otro, para que éste pueda venderla.

Cada cocina la debe montar al menos un montador, y el mismo montador puede montar varias cocinas. De un montador nos interesa su NIF, nombre, dirección, único número de teléfono y el número de cocinas que ha montado.

Cada cocina pueden comprarla uno o varios clientes, y el mismo cliente puede comprar varias cocinas. De un cliente nos interesa su NIF, su nombre, dirección y único número de teléfono.

### Discusión del enunciado

**PARTE 1** — *"Hay una serie de fabricantes de muebles de cocina. […] Un mueble de cocina tiene una determinada línea, un determinado color, unas dimensiones dadas (ancho * alto * largo), y puede tener una de las siguientes categorías excluyentes […]"*

Se reconocen inicialmente las entidades *FABRICANTE* y *MUEBLE*. Los fabricantes tienen "Nombre", "Dirección" y "Teléfono", este último **multivaluado** (un fabricante puede tener varios números). Es de suponer que dos fabricantes no pueden tener el mismo nombre, por lo que "Nombre" será el **identificador principal**; además puede suponerse que no comparten dirección, por lo que "Dirección" puede verse como **identificador alternativo**.

Se tiene una interrelación 1:N **Fabrica** entre ambas entidades. Si se supone que todo fabricante de muebles de cocina lo es porque fabrica muebles de cocina, se pone cardinalidad mínima 1; ahora bien, si se supone que puede haber fabricantes registrados que no fabriquen muebles (podría suceder si se registraran los fabricantes antes de que éstos empezaran a producir), se podría suponer cardinalidad mínima 0. **Se opta por la primera opción.** Por contra, todo mueble lo debe fabricar un determinado fabricante y no se concibe que haya muebles no fabricados por nadie, por lo que la cardinalidad mínima será 1.

La distinción en varios tipos de *MUEBLE* da lugar a una jerarquía **total y exclusiva**: el supertipo es *MUEBLE* y los subtipos *ENCIMERA*, *MUEBLE ALTO*, *MUEBLE BAJO* y *PANEL*. Los atributos comunes son "Línea", "Color", "Ancho", "Alto" y "Largo"; dado que se requiere un identificador y **ninguno de los atributos, ni ninguna combinación de éstos, identifica unívocamente** a los ejemplares de *MUEBLE*, se introduce un atributo "Código" como identificador principal. *ENCIMERA* tiene un atributo "Tipo" cuyo dominio contendrá tan sólo dos valores, y *MUEBLE BAJO* tiene "Altura".

*"Cada fabricante puede trabajar con varios distribuidores y cada distribuidor trabaja al menos con un fabricante. […]"*

Se tiene *DISTRIBUIDOR*, con "Nombre", "Dirección" y "Teléfono" con las mismas características que en *FABRICANTE*.

Podría pensarse, dado que *FABRICANTE* y *DISTRIBUIDOR* comparten los mismos atributos con las mismas características, que existe una **generalización** de ambas y que no son sino subtipos de otra entidad que podría llamarse *EMPRESA*. **Esta generalización se rechaza**: esa entidad no sería más que un concepto artificialmente establecido que carecería de una de las propiedades esenciales de las entidades, la de **tratarse de objetos de interés para los propósitos del sistema**. No interesan las empresas en sí mismas, sino tan sólo aquellas que puedan ser fabricantes o distribuidoras.

Entre fabricantes y distribuidores existe la interrelación **Trabaja**, de tipo N:M; como todo distribuidor debe trabajar al menos con un fabricante, se tiene cardinalidad mínima 1 (figura 1.48).

**PARTE 2** — *"Una cocina la componen una serie de muebles de cocina de distinto tipo […]"*

Se introduce *COCINA*, que mantiene una interrelación 1:N **Compone** con *MUEBLE*: no todo mueble formará parte de una cocina (cardinalidad mínima 0), pero sí toda cocina la compondrá al menos un mueble (cardinalidad mínima 1). Para disponer de identificador principal se introduce "Código"; además la entidad tiene los atributos "N_Muebles", "N_Altos", "N_Bajos", "N_Encimeras" y "N_Paneles", todos ellos **calculables a partir de los muebles que componen cada cocina**, por lo que se tratan como **atributos derivados**.

*"Cada cocina la puede vender un único distribuidor en una determinada fecha de venta […] Un distribuidor puede ceder una cocina a otro, para que éste pueda venderla."*

Se tiene una interrelación 1:N **Vende** entre *COCINA* y *DISTRIBUIDOR*, con un atributo propio: la "Fecha de Venta". Se tiene además una **interrelación reflexiva N:M Cede** en la entidad *DISTRIBUIDOR*; aunque no se dice en el enunciado, puede suponerse que un distribuidor puede hacer cesiones a varios distribuidores y que el mismo distribuidor puede recibir cesiones de varios (figura 1.49).

Con esta interrelación **Cede** se registrarían tan sólo las cesiones entre distribuidores, **sin tener en cuenta qué cocina ha sido cedida** en cada cesión; dado que el enunciado no dice nada al respecto, se ha optado por esta solución a fin de simplificar. Si se quisiera captar mayor semántica y reflejar en cada cesión la cocina cedida, habría que establecer la **interrelación ternaria** de la figura 1.50, cuya lectura es: por cada distribuidor que cede y cada distribuidor que recibe se cede una cocina como mínimo, pero pueden ceder varias; además, cada distribuidor que cede y cada cocina cedida sólo puede cederse exactamente a otro distribuidor (uno y sólo uno); por último, por cada cocina y cada distribuidor que la recibe sólo se la puede haber cedido exactamente otro distribuidor.

Esa interrelación ternaria **puede simplificarse en dos interrelaciones binarias** (figura 1.51), **Cede** y **Recibe**; el hecho de que la misma entidad *DISTRIBUIDOR* aparezca dos veces en la ternaria no influye en el proceso de simplificación. Debería asegurarse además, mediante una restricción que **no se puede reflejar en el esquema E/R**, que siempre que haya ejemplares en la interrelación **Cede** debería haber ejemplares en la interrelación **Recibe**, dado que en otro caso podría haber cocinas cedidas por un distribuidor pero no recibidas por ningún otro.

**PARTE 3** — *"Cada cocina la debe montar al menos un montador […]"*

Surge *MONTADOR* con una interrelación N:M **Monta** con *COCINA*, con **cardinalidad mínima 1 en ambos extremos**. Son atributos del montador el "Nombre", el "NIF", la "Dirección", el "Teléfono" y el "Número de Cocinas", **este último derivado**, pues el dato está implícitamente presente en la interrelación **Monta**. Se considera "NIF" como identificador principal y "Dirección" y "Teléfono" como identificadores alternativos. En este caso **"Teléfono" no es multivaluado**, pues por cada montador sólo se tiene un único número.

*"Cada cocina puede ser comprada por uno o varios clientes […]"*

Aparece *CLIENTE*, con atributos similares a *MONTADOR*; puede pensarse nuevamente en una generalización similar a la planteada con *FABRICANTE* y *DISTRIBUIDOR*, **pero se rechaza por motivos similares**. Se tiene una interrelación N:M **Compra** con *COCINA*, con cardinalidad mínima 1 en ambos extremos (figura 1.52).

Puede observarse, sin embargo, que **Compra** entre *COCINA* y *CLIENTE* es **semánticamente complementaria** de **Vende** entre *COCINA* y *DISTRIBUIDOR*, y que aunque por el enunciado no sería estrictamente preciso, podría recogerse mayor semántica fundiendo estas dos interrelaciones en una única **interrelación ternaria** (figura 1.53). Se registraría así para cada venta —o compra— el distribuidor, la cocina y los clientes que intervienen como participantes; además, dado que las fechas de venta y de compra coincidirían, se tendría para las compras este dato como información adicional. **Sin embargo**, en esa solución no se recogería, al menos explícitamente, el hecho de que un cliente puede comprar varias cocinas (al mismo o a diferentes distribuidores), que sí se refleja en el enunciado. **Por este motivo se opta por la primera solución** y no fundir esas interrelaciones.

### Propuesta de solución

Se agrupan las soluciones parciales en la **figura 1.54**. En la solución aparece un ciclo, por lo que se realiza un análisis de redundancia: **no hay ninguna interrelación redundante**, pues la semántica recogida en cada una es diferente de la obtenida a lo largo del ciclo. El único caso dudoso es **Trabaja**, de la cual podría pensarse que es redundante; sin embargo no lo es, ya que **el distribuidor que vende una cocina puede no trabajar con el fabricante** (porque le haya sido cedida por otro que sí trabaja con él).

**Entidades**

| Entidad | Atributos |
|---|---|
| **FABRICANTE** | `Nombre` (identificador principal), `Dirección` (identificador alternativo), `Teléfono` (multivaluado) |
| **DISTRIBUIDOR** | `Nombre` (identificador principal), `Dirección` (identificador alternativo), `Teléfono` (multivaluado) |
| **MUEBLE** (supertipo) | `Código` (identificador principal), `Línea`, `Color`, `Ancho`, `Alto`, `Largo` |
| **ENCIMERA / ALTO / BAJO / PANEL** | Subtipos de MUEBLE (jerarquía **total y exclusiva**); ENCIMERA: `Tipo` ∈ {mármol, aglomerado}; BAJO: `Altura` |
| **COCINA** | `Código` (identificador principal), `N_Muebles`, `N_Altos`, `N_Bajos`, `N_Encimeras`, `N_Paneles` (**todos derivados**) |
| **MONTADOR** | `NIF` (identificador principal), `Dirección` y `Teléfono` (identificadores alternativos, teléfono **univaluado**), `Nombre`, `N_Cocinas` (**derivado**) |
| **CLIENTE** | `NIF` (identificador principal), `Dirección` y `Teléfono` (identificadores alternativos), `Nombre` |

**Interrelaciones**

| Interrelación | Entre | Cardinalidades | Atributos / notas |
|---|---|---|---|
| **Fabrica** (1:N) | FABRICANTE – MUEBLE | FABRICANTE (1,n) / MUEBLE (1,1) | Todo fabricante fabrica al menos un mueble |
| **Trabaja** (N:M) | FABRICANTE – DISTRIBUIDOR | FABRICANTE (0,n) / DISTRIBUIDOR (1,n) | Todo distribuidor trabaja al menos con un fabricante |
| **Compone** (1:N) | COCINA – MUEBLE | COCINA (1,n) / MUEBLE (0,1) | No todo mueble forma parte de una cocina |
| **Vende** (1:N) | DISTRIBUIDOR – COCINA | DISTRIBUIDOR (0,n) / COCINA (0,1) | `F_venta` |
| **Cede** (reflexiva, N:M) | DISTRIBUIDOR – DISTRIBUIDOR | (0,n) / (0,n) | No registra qué cocina se cede (simplificación) |
| **Monta** (N:M) | MONTADOR – COCINA | MONTADOR (1,n) / COCINA (1,n) | |
| **Compra** (N:M) | CLIENTE – COCINA | CLIENTE (1,n) / COCINA (1,n) | |

### Supuestos semánticos complementarios y semántica no reflejada

- Se ha supuesto que todo fabricante produce al menos un mueble.
- Se ha supuesto que no hay muebles cuyo fabricante se desconozca.
- Se ha supuesto que en las cesiones entre distribuidores no interesa recoger la cocina cedida.
- Se ha supuesto que todo montador ha montado al menos una cocina.
- Se ha supuesto que todo cliente ha comprado al menos una cocina.

Por último, no figuran supuestos semánticos en el enunciado que no se hayan podido recoger.

---

## Problema 11: Alquiler de vehículos

### Enunciado

Se desea diseñar una base de datos sobre la información de las reservas de una empresa dedicada al alquiler de automóviles teniendo en cuenta que:

Un determinado cliente puede tener en un momento dado hechas varias reservas. De cada cliente se desea almacenar su DNI, nombre, dirección y teléfono. Además dos clientes se diferencian por un código único.

Cada cliente puede ser avalado por otro cliente de la empresa.

Una reserva la realiza un único cliente pero puede involucrar a varios coches.

Es importante registrar la fecha de inicio y final de la reserva, el precio del alquiler de cada uno de los coches, los litros de gasolina en el depósito en el momento de realizar la reserva, el precio total de la reserva y un indicador de si el coche o los coches han sido entregados.

No se mantienen los datos de reservas anteriores.

Todo coche tiene siempre asignado un determinado garaje que no puede cambiar. De cada coche se requiere la matrícula, el modelo, el color y la marca.

Cada reserva se realiza en una determinada agencia.

### Discusión del enunciado

**PARTE 1** — *"Un determinado cliente puede tener en un momento dado hechas varias reservas. […]"*
*"Cada cliente puede ser avalado por otro cliente de la empresa."*

Se distinguen dos tipos de entidad, *CLIENTE* y *RESERVA*. De *CLIENTE* se toma el código ("Cód_Cli") como identificador principal y el "DNI" como **identificador alternativo**.

Entre ambas existe la interrelación **Realiza**. Como los clientes pueden realizar varias reservas, y no se dice nada en contra de que puedan no realizar ninguna, las cardinalidades mínima y máxima en el extremo de la entidad reserva serán 0 y *n*. En cuanto a las cardinalidades de la entidad cliente —y por tanto del tipo de correspondencia de la interrelación— **todavía no hay suficiente información para dilucidarlas**.

Como cada cliente puede ser avalado por otro cliente, se está ante una **interrelación reflexiva Avala**, cuyas cardinalidades mínima y máxima serán 0 y 1 en ese sentido. Es más, un cliente puede avalar como mínimo a 0 clientes y como máximo a *n*, pues el enunciado no impone ninguna restricción. Por todo ello el tipo de correspondencia será 1:N (figura 1.55).

**PARTE 2** — *"Una reserva la realiza un único cliente pero puede involucrar a varios coches."*
*"Es importante registrar la fecha de inicio y final de la reserva, el precio del alquiler de cada uno de los coches […]"*
*"No se mantienen los datos de reservas anteriores."*

Una reserva es realizada por un único cliente: las cardinalidades mínima y máxima de **Realiza** en el extremo de *CLIENTE* (que antes no se conocían) son **1 y 1**, y por lo tanto el tipo de correspondencia de **Realiza** es **1:N**.

Como una reserva puede involucrar a varios coches, se tiene *COCHE*, relacionada con *RESERVA* mediante **Involucra**, con cardinalidad máxima *n*. Parece lógico que cada reserva involucre como mínimo a un coche (mínima 1). Por otro lado, **un coche está involucrado en una única reserva** —recuérdese que no se almacena la historia de reservas—, con lo que las cardinalidades mínima y máxima de *RESERVA* con respecto a *COCHE* son 1 y 1. Por todo ello, **Involucra** es **1:N**.

> En el caso en que se precisara almacenar la historia de las reservas, esta interrelación sería **N:M** e incluiría los atributos "F_I" y "F_F" como **multivaluados** (el primero sería obligatorio).

En cuanto a los atributos de *RESERVA*, como el enunciado no dice nada acerca de cómo se identifican las distintas reservas, se considera un código de reserva "Cód_R" como identificador principal. El precio de alquiler de cada coche, "P_Alquiler", **debe ser un atributo propio de la interrelación Involucra**. Por último, el precio total de la reserva, "Precio_T", será un **atributo derivado**, calculable a partir del precio de alquiler de cada uno de los coches involucrados (figura 1.56).

**PARTE 3** — *"Todo coche tiene siempre asignado un determinado garaje que no puede cambiar. […]"*
*"Cada reserva se realiza en una determinada agencia."*

Se deduce la existencia de *GARAJE* y *AGENCIA*. Como no se dice nada al respecto, se supone un código como identificador principal, "Cód_G" y "Cód_A" respectivamente. Para *COCHE* se supone "Matrícula" como identificador principal.

Entre *COCHE* y *GARAJE* existe la interrelación **Asigna**: un coche siempre está asignado a un único garaje, lo que significa que las cardinalidades mínima y máxima de la entidad *GARAJE* serán 1. Sin embargo, un garaje puede albergar como mínimo a un coche y como máximo a *n*, por lo tanto el tipo de correspondencia para **Asigna** será **1:N**.

Como cada reserva se realiza en una agencia, entre *RESERVA* y *AGENCIA* se crea una interrelación **Realiza**,[^realiza] cuyo tipo de correspondencia es **1:N**, pues cada reserva se realiza en una única agencia (cardinalidades 1 y 1 para *RESERVA*), pero en una misma agencia se pueden realizar varias reservas y, en particular, ninguna (cardinalidades 0 y *n* para *AGENCIA*) (figura 1.57).

[^realiza]: El libro utiliza el mismo nombre, **Realiza**, para dos interrelaciones distintas: la que une *CLIENTE* con *RESERVA* y la que une *AGENCIA* con *RESERVA*.

### Propuesta de solución

La **figura 1.58** muestra el esquema definitivo.

**Entidades**

| Entidad | Atributos |
|---|---|
| **CLIENTE** | `Cód_Cli` (identificador principal), `DNI` (identificador alternativo), `Dirección`, `Tf.` |
| **RESERVA** | `Cód_R` (identificador principal), `F_I`, `F_F`, `Litros`, `Indicador` (de entrega), `Precio_T` (**derivado**) |
| **COCHE** | `Matrícula` (identificador principal), `Marca`, `Modelo`, `Color` |
| **GARAJE** | `Cód_G` (identificador principal) |
| **AGENCIA** | `Cód_A` (identificador principal) |

**Interrelaciones**

| Interrelación | Entre | Cardinalidades | Atributos / notas |
|---|---|---|---|
| **Realiza** (1:N) | CLIENTE – RESERVA | CLIENTE (0,n) / RESERVA (1,1) | Una reserva la realiza un único cliente |
| **Avala** (reflexiva, 1:N) | CLIENTE – CLIENTE | avalado (0,1) / avalista (0,n) | |
| **Involucra** (1:N) | RESERVA – COCHE | RESERVA (1,n) / COCHE (1,1) | `P_Alquiler`. Sería N:M si se guardara la historia de reservas |
| **Asigna** (1:N) | GARAJE – COCHE | GARAJE (1,n) / COCHE (1,1) | El garaje asignado no puede cambiar |
| **Realiza** (1:N) | AGENCIA – RESERVA | AGENCIA (0,n) / RESERVA (1,1) | Una agencia puede no tener ninguna reserva |

### Supuestos semánticos complementarios y semántica no reflejada

Toda la semántica del problema ha sido reflejada, y no ha sido necesario realizar supuestos adicionales.

---

## Problema 12: Empresa numismática

### Enunciado

DURHOS, S. A., empresa dedicada a la compra-venta de material filatélico y numismático, ha decidido desarrollar una base de datos para llevar un mejor control de su negocio. En una primera fase se contemplarán únicamente las monedas españolas, dejando para más adelante la parte filatélica y la ampliación a material de otros países. Tras una conversación con el dueño de la empresa y la lectura de diversos libros y publicaciones especializados, hemos obtenido la siguiente información:

Existen modelos de monedas, identificados por un código, y caracterizados por una serie de propiedades, que harán que un modelo sea identificable externamente por los ciudadanos[^p12a], tales como el valor facial, la unidad monetaria (pesetas, euros, etc.), diámetro, peso en gramos y una descripción. Habrá de especificarse, además, el metal o metales que se emplearán para cada modelo, así como la proporción de éstos y, en su caso, la ley del mismo (por ejemplo, plata de 925).

Ajustándose a los anteriores modelos, se realizarán moldes o troqueles que servirán para la acuñación de las monedas[^p12b]. Un molde estará identificado por un código, vendrá caracterizado por un año de acuñación, y estamos interesados en almacenar determinadas características que pueden aparecer (o no) grabadas en el mismo:

- El año, grabado en caracteres visibles, y que no tiene por qué coincidir con el de acuñación[^p12c].
- Determinadas monedas (o, mejor dicho, los troqueles con que se acuñan) tienen, normalmente a ambos lados de la fecha anterior, un par de estrellas en cuyo interior se graba en diminutos caracteres la fecha (habitualmente, la de acuñación). No estamos tan interesados en conocer el número de estrellas que contiene como la cifra que aparece grabada en ellas[^p12d] (caso de existir).
- Una descripción, que podremos utilizar para especificar los distintos motivos o leyendas que aparecerán en la moneda.

Una moneda se acuñará de acuerdo a un único molde o troquel. Sin embargo, para un mismo molde podrían obtenerse distintos tipos de monedas. Esto ocurrirá en el caso de que por causa de roturas en el troquel, defectos de acuñación, o cualquier otra circunstancia, un conjunto de monedas presenten algún tipo de variante respecto al troquel original. Solamente estamos interesados en aquellas variantes que aparecen recogidas en los catálogos utilizados por los coleccionistas. Toda moneda (incluidas las variantes catalogadas) se identificará por un código único, y tendrá como características propias si es o no variante y, en caso de serlo, una descripción del error que presenta la moneda[^p12e].

Las monedas, en función de su estado de conservación, tendrán un precio aproximado. Un estado de conservación se identifica por sus iniciales (BC, MBC, EBC, SC, etc.)[^p12f], y tiene un nombre y una descripción. Interesa almacenar el precio estimado de una moneda según su estado de conservación.

La empresa tendrá ejemplares concretos de monedas, que se identificarán por el código de la moneda más un número correlativo. Los ejemplares podrán haber sido adquiridos a proveedores o conseguidas por cualquier otro medio (adquiridas en mercadillos, regaladas, llegadas a nuestro poder por el uso cotidiano, etc.). Aunque estamos interesados en almacenar (siempre que lo conozcamos) el precio y la fecha de adquisición del ejemplar, sólo estamos interesados en la procedencia de aquellos que fueron adquiridos a proveedores, de los que nos interesa conocer su nombre, dirección y teléfono de contacto.

Asimismo, los ejemplares podrán ser vendidos a clientes. Cada ejemplar podrá ser vendido como máximo a un cliente, y no se admiten devoluciones. Interesa conocer la fecha y el precio de venta, y del cliente estamos interesados en su nombre, dirección, teléfono y el número de compras que nos ha realizado.

Todo ejemplar se encontrará en un estado de conservación determinado. Éste, sin embargo, no tiene por qué coincidir exactamente con los especificados anteriormente, sino que puede necesitar un pequeño ajuste (indicado por los signos '+' y '-') y un comentario (por ejemplo, BC --, "Pequeño golpe en el borde").

[^p12a]: Por ejemplo, un modelo sería el correspondiente a las pequeñas monedas de 5 pesetas que comenzaron a acuñarse a partir de 1989. Aunque pueden tener distintos motivos grabados en su interior, son claramente identificables del resto de modelos, y a su vez distintas de las correspondientes al anterior modelo de monedas del mismo valor de níquel que se acuñaron hasta ese mismo año.
[^p12b]: Aunque el caso más habitual es que cada año se realice un molde nuevo para un modelo dado (hasta que éste deje de utilizarse), puede ocurrir que en un mismo año se realice más de un molde, o que no se realice ninguno. Por ejemplo, en el año 1991 no se realizó ningún molde del modelo correspondiente a la moneda de 50 pts., mientras que al año siguiente se acuñó con dos moldes distintos.
[^p12c]: De hecho, suele coincidir con el de promulgación de la ley que obliga a la acuñación de la moneda con determinadas características.
[^p12d]: Esta cifra no tiene por qué ser un año completo, sino que puede ser la última o últimas cifras del mismo.
[^p12e]: Debido a que las variantes pueden deberse a causas difícilmente clasificables, únicamente almacenaremos una descripción de la misma, incluso aunque este error se deba a una grabación incorrecta de la fecha, que es uno de los errores más comunes.
[^p12f]: Buena Conservación, Muy Buena Conservación, Extraordinariamente Buena Conservación, Sin Circular.

### Discusión del enunciado

**PARTE 1** — *"Existen modelos de monedas, identificados por un código […] Habrá de especificarse, además, el metal o metales que se emplearán para cada modelo, así como la proporción de éstos y, en su caso, la ley del mismo (por ejemplo, plata de 925)."*

Se detecta claramente la entidad *MODELO* de moneda, con "Código" como identificador principal y como atributos "Valor Facial", "Unidad Monetaria", "Diámetro", "Peso" y "Descripción".

Para almacenar el metal o metales con que se fabricarán las monedas de ese modelo se podría pensar en un **atributo multivaluado** o bien en crear una nueva entidad *METAL* relacionada con *MODELO*. **Se opta por esta segunda opción**, porque se supone que en un futuro se añadirán nuevos atributos a la entidad *METAL*. Tanto la "Proporción" como la "Ley" de un metal en un molde se modelan como **atributos de la interrelación** entre ambas entidades.

Las cardinalidades máximas son bastante evidentes. En cuanto a las mínimas, parece claro que **un modelo necesita al menos un metal** (mínima 1), mientras que se considera que **pueden tenerse almacenados metales que no formen parte de ningún modelo** (mínima 0) (figura 1.59).

**PARTE 2** — *"Ajustándose a los anteriores modelos, se realizarán moldes o troqueles […]"*
*"Una moneda se acuñará de acuerdo a un único molde o troquel. […]"*
*"Las monedas, en función de su estado de conservación, tendrán un precio aproximado. […]"*
*"La empresa tendrá ejemplares concretos de monedas, que se identificarán por el código de la moneda más un número correlativo. […]"*
*"Todo ejemplar se encontrará en un estado de conservación determinado. […]"*

Toda moneda se acuña utilizando un determinado molde o troquel, el cual se basa a su vez en un modelo: se tiene por tanto una interrelación **Sigue** entre *MOLDE* y *MODELO*, y una interrelación **Acuña** entre *MONEDA* y *MOLDE*.

De cada moneda catalogada (que puede o no ser variante del molde original) se tienen distintos ejemplares concretos, los cuales necesitan para su identificación el código de la moneda: esto especifica claramente una **interrelación con dependencia en identificación** entre *MONEDA* y *EJEMPLAR*.

Con respecto al *ESTADO* en el que se pueden encontrar las monedas, **se decide modelarlo como una entidad por dos motivos**:

1. Una moneda catalogada en determinado estado tiene un precio aproximado, con lo que dicho precio sería un atributo que depende **no sólo de una moneda, sino de una moneda en un estado determinado**.
2. Los propios ejemplares concretos (las monedas "reales" que se compran y venden) se encuentran en un estado determinado, el cual quizá necesite ser ajustado hacia arriba o hacia abajo.

Es decir, *ESTADO* participa en **dos interrelaciones**: una con los ejemplares concretos (*EJEMPLAR*) y otra con las monedas catalogadas (*MONEDA*). Además, como la entidad *ESTADO* contendrá ocurrencias para los estados **habituales o catalogados**, se necesita almacenar el "Ajuste" que modificará el estado de un ejemplar. Tanto este atributo como el que contiene una descripción aclaratoria del estado de la moneda ("Comentario") deben ser **atributos de la interrelación Está En**, que relaciona *EJEMPLAR* con *ESTADO*.

En cuanto a las cardinalidades: las **mínimas** de las interrelaciones que enlazan *ESTADO* con *EJEMPLAR* y *MONEDA* son **0**, porque no hay por qué tener almacenada información acerca del valor de determinadas monedas (ni de ejemplares) en algunos estados —de hecho, es habitual que para monedas de reciente acuñación sólo se especifiquen precios aproximados para monedas en estado SC—. Con respecto a las cardinalidades de un *EJEMPLAR* con respecto a *ESTADO*, es evidente que un ejemplar se encontrará en un único estado; se considera además que **se conoce el estado de todos los ejemplares** (mínima 1), aunque también sería perfectamente admisible haberlo modelado con mínima 0 —en ese caso sería más apropiado que el "Comentario" fuera propiedad del ejemplar y no de la interrelación— (figura 1.60).

**PARTE 3** — *"Los ejemplares podrán haber sido adquiridos a proveedores o conseguidas por cualquier otro medio […]"*
*"Asimismo, los ejemplares podrán ser vendidos a clientes. […]"*

Falta representar las ventas y compras de ejemplares de monedas por parte de los proveedores y clientes. En principio podría representarse como se muestra en la **figura 1.61**, limitándose literalmente a las especificaciones del enunciado.

Sin embargo, podría pensarse en **agrupar a las entidades *PROVEEDOR* y *CLIENTE* mediante una generalización**: en el enunciado puede verse que ambos comparten los mismos atributos, excepto el "Número de Compras", que es propio de los clientes.

### Propuesta de solución

El esquema definitivo queda como se muestra en la **figura 1.62**. En el caso de los clientes y proveedores se ha añadido un "Código" como identificador principal. El atributo de *CLIENTE* "Núm_Compras" es un **atributo derivado**.

**Entidades**

| Entidad | Atributos |
|---|---|
| **MODELO** | `Código` (identificador principal), `Valor` facial, `Unidad` monetaria, `Diámetro`, `Peso`, `Descripción` |
| **METAL** | `Nombre` (identificador principal) |
| **MOLDE** | `Código` (identificador principal), `Año_Acuñación`, `Año_Grabado`, `Fecha_Estrellas`, `Descripción` |
| **MONEDA** | `Código` (identificador principal), `Es_Variante`, `Descripción_Error` (opcional) |
| **EJEMPLAR** (débil, dependencia en identificación de MONEDA) | `Id_Ejemplar` + código de moneda (`Cod_Ejemplar`) |
| **ESTADO** | `Iniciales` (identificador principal), `Nombre`, `Descripción` |
| **PERSONA** (supertipo) | `Código` (identificador principal), `Nombre`, `Dirección`, `Teléfono` |
| **PROVEEDOR / CLIENTE** | Subtipos de PERSONA; CLIENTE añade `Núm_Compras` (**derivado**) |

**Interrelaciones**

| Interrelación | Entre | Cardinalidades | Atributos / notas |
|---|---|---|---|
| **Compone** (N:M) | MODELO – METAL | MODELO (1,n) / METAL (0,n) | `Proporción`, `Ley`. Un modelo necesita al menos un metal |
| **Sigue** (N:1) | MOLDE – MODELO | MOLDE (1,1) / MODELO (1,n) | Un molde se ajusta a un único modelo |
| **Acuña** (N:1) | MONEDA – MOLDE | MONEDA (1,1) / MOLDE (1,n) | Toda moneda se acuña con un único molde |
| **Tiene** (dependencia en identificación, N:1) | EJEMPLAR – MONEDA | EJEMPLAR (1,1) / MONEDA (0,n) | |
| **Catalogada** (N:M) | MONEDA – ESTADO | MONEDA (0,n) / ESTADO (0,n) | `Precio_Aprox` |
| **Está En** (N:1) | EJEMPLAR – ESTADO | EJEMPLAR (1,1) / ESTADO (0,n) | `Ajuste` ('+' / '-'), `Comentario` |
| **Vende** (1:N) | PROVEEDOR – EJEMPLAR | PROVEEDOR (0,n) / EJEMPLAR (0,1) | `Precio`, `Fecha` de adquisición |
| **Compra** (1:N) | CLIENTE – EJEMPLAR | CLIENTE (0,n) / EJEMPLAR (0,1) | `Precio`, `Fecha` de venta. Cada ejemplar se vende como máximo a un cliente |

### Supuestos semánticos complementarios y semántica no reflejada

- En el esquema no podemos representar que un ejemplar adquirido por un cliente no puede ser devuelto.
- Se supone que todo molde acuña al menos un tipo de moneda.
- *[Línea ilegible en el escaneo, sólo se lee "… de clientes y proveedores". Por el texto de la p. 101, se refiere al "Código" añadido como identificador principal de clientes y proveedores.]*
- Deberíamos exigir que el atributo opcional que recoge la "Descripción del Error" sea obligatorio en el caso de que la moneda sea variante.

---

## Problema 13: Parques naturales

> ⚠️ **Laguna en la fuente.** El PDF escaneado **no contiene el pliego con las páginas 104-105** (verificado recorriendo toda la secuencia de imágenes del archivo). Se pierden el final del enunciado tal como lo imprime el libro y la discusión de la PARTE 1 y el comienzo de la PARTE 2. El enunciado se reconstruye aquí a partir de la página 103 más los fragmentos que el propio libro vuelve a citar en las PARTES 3, 4 y 5; la discusión se retoma donde el escaneo la recupera (p. 106).

### Enunciado

La ministra de Medio Ambiente ha decidido crear un sistema de información sobre los parques naturales gestionados por cada comunidad autónoma. Después de realizar un detallado análisis, se ha llegado a las siguientes conclusiones:

Una comunidad autónoma (CA) puede tener varios parques naturales. En toda comunidad autónoma existe uno y sólo un organismo responsable de los parques. Un parque puede estar compartido por más de una comunidad.

Un parque natural se identifica por un nombre, fue declarado en una fecha, se compone de varias áreas identificadas por un nombre y caracterizadas por una determinada extensión. Por motivos de eficiencia se desea favorecer las consultas referentes al número de parques existentes en cada comunidad y la superficie total declarada parque natural en cada CA.

En cada área forzosamente residen especies que pueden ser de tres tipos: vegetales, animales y minerales. Cada especie tiene una denominación científica, una denominación vulgar y un número inventariado de individuos por área. De las especies vegetales se desea saber si tienen floración y en qué periodo se produce ésta; de las animales se desea saber su tipo de alimentación (herbívora, carnívora u omnívora) y sus periodos de celo; de las minerales se desea saber si se trata de cristales o rocas. Además, interesa registrar qué especies sirven de alimento a otras especies, teniendo en cuenta que ninguna especie mineral se considera alimento de cualquier otra especie y que una especie vegetal no se alimenta de ninguna otra especie.

Del personal del parque se guarda el DNI, número de seguridad social, nombre, dirección, teléfonos (domicilio, móvil) y sueldo. Se distinguen los siguientes tipos de personal:

- **Personal de gestión**: registra los datos de los visitantes del parque y están destinados en una entrada del parque (las entradas se identifican por un número).
- **Personal de vigilancia**: vigila un área determinada del parque que recorre en un vehículo (tipo y matrícula).
- **Personal de conservación**: mantiene y conserva un área determinada del parque. Cada uno lo realiza en una especialidad determinada (limpieza, caminos...).
- **Personal investigador**: tiene una titulación que ha de recogerse y pueden realizar (incluso conjuntamente) proyectos de investigación sobre una determinada especie.

Un proyecto de investigación tiene un presupuesto y un periodo de realización.

Un visitante (DNI, nombre, domicilio y profesión) debe alojarse dentro de los alojamientos de que dispone el parque; éstos tienen una capacidad limitada y tienen una determinada categoría.

Los alojamientos organizan excursiones al parque, en un vehículo o a pie, en determinados días de la semana y a una hora determinada. A estas excursiones puede acudir cualquier visitante del parque.

### Discusión del enunciado

> *[PARTE 1 y comienzo de la PARTE 2: páginas 104-105, ausentes del escaneo. Cubrían el modelado de **CA**, **PARQUE NATURAL** y **ÁREA**, y el comienzo del de **ESPECIE**.]*

**PARTE 2 (continuación)** — La interrelación **Reside**, entre *ÁREA* y *ESPECIE*, contiene el atributo "Individuos", que representa el número inventariado de cada especie en cada área del parque natural.

Las especies se clasifican en vegetales, animales y minerales; así, se tienen las entidades *ANIMAL*, *VEGETAL* y *MINERAL*, que son **subtipos exclusivos** de la entidad *ESPECIE*:

- *ANIMAL* posee como atributos propios "Alimentación" (tipo de alimentación de la especie), "Fecha Inicio" y "Fecha Fin" (comienzo y final del periodo de celo).
- *VEGETAL* se caracteriza por "Floración" (indica si la especie vegetal tiene floración o no) y "Fecha Inicio" y "Fecha Fin" (**atributos opcionales** que representan el periodo de floración en caso de que lo haya).
- *MINERAL* contiene el atributo "Tipo", que puede tomar los valores cristal o roca.

Para reflejar qué especies sirven de alimento a otras se requieren **dos interrelaciones**:

- La **interrelación reflexiva N:M Come** relaciona *ANIMAL* consigo misma: una determinada especie animal puede servir de alimento a varias y una especie animal puede alimentarse, a su vez, de varias especies animales.
- La interrelación **Se Alimenta** representa la relación de alimento entre las especies animales y vegetales: una especie animal puede alimentarse de varias especies vegetales y una especie vegetal puede servir de alimento a varias especies animales (figura 1.64).

**PARTE 3** — *"Del personal del parque se guarda el DNI, número de seguridad social, nombre, dirección, teléfonos (domicilio, móvil) y sueldo. Se distinguen los siguientes tipos de personal: […]"*

Se necesita la entidad *PERSONAL*, caracterizada por "DNI" (identificador principal), "NSS" (número de la seguridad social, que por ser único para cada empleado se considera **identificador alternativo**), "Nombre", "Dirección", "Sueldo" y el atributo **multivaluado y opcional** "Teléfonos" (un empleado puede tener más de un teléfono).

Existe además una **generalización total y exclusiva** entre los empleados: *CONSERVACIÓN*, *VIGILANCIA*, *INVESTIGADOR* y *GESTIÓN*. El subtipo *CONSERVACIÓN* se caracteriza por "Especialidad"; *VIGILANCIA* posee "Tipo" y "Matrícula" (datos del vehículo que conduce); *INVESTIGADOR* posee "Titulación"; y *GESTIÓN* **no posee atributos propios**, pues la entrada del parque a la que están asignados será una nueva entidad.

En cuanto a las interrelaciones:

- Entre *PERSONAL* y *PARQUE NATURAL* existe la interrelación **Trabaja**,[^trabaja] cuyas cardinalidades indican que un determinado empleado trabaja en un único parque natural y que en un parque natural trabajan varios empleados (como mínimo uno).
- La interrelación 1:N **Conserva** entre *ÁREA* y *CONSERVACIÓN* refleja que un empleado de conservación está asignado a un único área y que un área está conservada por uno o varios empleados de conservación.
- La interrelación 1:N **Vigila** entre *ÁREA* y *VIGILANCIA* denota que un empleado de vigilancia controla una única área y que un área es controlada por uno o varios empleados de vigilancia.

[^trabaja]: El libro la rotula como **N:M** en el texto y en la figura 1.65, pero la describe con la semántica de una 1:N ("un empleado trabaja en un único parque natural").

Aunque *PROYECTO* se define después, se estudia ya la **interrelación ternaria Realiza** entre *ESPECIE*, *PROYECTO* e *INVESTIGADOR*, que refleja la participación de los empleados de investigación en diversos proyectos estudiando distintas especies. Las cardinalidades indican que un determinado investigador en un proyecto puede estudiar varias especies, una determinada especie en un proyecto puede ser estudiada por varios investigadores y, por último, una especie puede ser estudiada por un investigador en diversos proyectos.

Por último, se necesita la entidad *ENTRADA* para recoger las entradas que posee un determinado parque natural, así como las que tienen asignadas los empleados de gestión. *ENTRADA* tiene como único atributo "Número Entrada" (identificador principal) y está relacionada con *PARQUE NATURAL* mediante la interrelación 1:N **Hay** (una entrada pertenece a un único parque y un parque tiene varias entradas). Además existe la interrelación **1:1 Controla** entre *ENTRADA* y *GESTIÓN*, para reflejar que un empleado de gestión controla una única entrada del parque y que una determinada entrada tiene asignado un único empleado de gestión (se supone que hay un único empleado de gestión en cada entrada) (figura 1.65).

**PARTE 4** — *"Un proyecto de investigación tiene un presupuesto y un periodo de realización."*

Atributos de *PROYECTO*: "Nombre" como identificador principal, y como descriptivos "Presupuesto", "Fecha Inicio" y "Fecha Fin".

*"Un visitante (DNI, nombre, domicilio y profesión) debe alojarse dentro de los alojamientos de que dispone el parque; éstos tienen una capacidad limitada y tienen una determinada categoría."*

Se necesitan *VISITANTE* —"DNI" (identificador principal), "Nombre", "Dirección" y "Profesión"— y *ALOJAMIENTO* —"Nombre" (identificador principal), "Capacidad" y "Categoría"—. La interrelación 1:N **Dispone** entre *PARQUE NATURAL* y *ALOJAMIENTO* recoge los alojamientos de los que consta un parque natural; además, **es una dependencia en existencia**.

Aunque descrita de forma implícita en el enunciado, se requiere la interrelación **N:M Visita** entre *VISITANTE* y *PARQUE NATURAL* para recoger las visitas al parque. Puesto que un visitante puede visitar varias veces el mismo parque natural, se ha añadido en la interrelación el **atributo multivaluado** "Fecha Visita" para poder distinguir las ocurrencias.

Se tiene también la interrelación **N:M Aloja** entre *VISITANTE* y *ALOJAMIENTO* para almacenar las estancias. Al igual que en **Visita**, se requieren los atributos multivaluados "Fecha Llegada", "Fecha Salida" y "Habitación" (un visitante puede alojarse en el mismo alojamiento en distintas fechas y en varias habitaciones).

También se almacenan los registros de los visitantes en las entradas de los parques: la interrelación **N:M Registra** entre *ENTRADA* y *VISITANTE* recoge esta información, con el atributo multivaluado "Fecha Registro" (un mismo visitante puede registrarse en la misma entrada en distintas ocasiones).

*"Los alojamientos organizan excursiones al parque, en un vehículo o a pie, en determinados días de la semana y a una hora determinada. A estas excursiones puede acudir cualquier visitante del parque."*

Se crea la entidad *EXCURSIÓN* con los atributos "Código Excursión", "Vehículo" (para indicar si es a pie o en vehículo), "Día" y "Hora". La interrelación **Organiza** entre *ALOJAMIENTO* y *EXCURSIÓN* recoge que un alojamiento puede organizar o no excursiones y que una excursión puede ser organizada por varios alojamientos. Por último, la interrelación **Disfruta** refleja las excursiones que realizan los visitantes de los parques: un determinado visitante puede que no realice ninguna excursión y una excursión puede ser realizada por varios visitantes (figura 1.66).

**Análisis de redundancias.** Observando la figura 1.66 existen **tres ciclos**:

- En el ciclo compuesto por **Disfruta**, **Aloja** y **Organiza** no existen redundancias, pues las interrelaciones no están semánticamente relacionadas (que un visitante se aloje en el parque no implica que vaya a realizar excursiones y viceversa).
- En **Dispone**, **Aloja** y **Visita** ocurre algo similar (que un visitante acuda a un parque no implica que vaya a alojarse en algún establecimiento).
- En el ciclo entre **Visita**, **Hay** y **Registra** **sí existe redundancia**, pues la semántica recogida en **Visita** puede obtenerse a través de **Hay** y **Registra**. *(El libro deja la comprobación como ejercicio para el lector.)*

### Propuesta de solución

La **figura 1.67** muestra el esquema E/R completo.

**Entidades**

| Entidad | Atributos |
|---|---|
| **CA** (comunidad autónoma) | `Nombre_CA` (identificador principal), `Organismo` (uno y sólo uno por comunidad) |
| **PARQUE NATURAL** | `Nombre` (identificador principal), `Fecha Declaración` |
| **ÁREA** (débil respecto de PARQUE NATURAL) | `Nombre` + nombre del parque, `Extensión` |
| **ESPECIE** (supertipo) | `Nombre científico` (identificador principal), `Nombre vulgar` |
| **ANIMAL / VEGETAL / MINERAL** | Subtipos **exclusivos** de ESPECIE. ANIMAL: `Alimentación`, `F. Inicio`, `F. Fin` (celo); VEGETAL: `Floración`, `F. Inicio`, `F. Fin` (opcionales); MINERAL: `Tipo` ∈ {cristal, roca} |
| **PERSONAL** (supertipo) | `DNI` (identificador principal), `NSS` (identificador alternativo), `Nombre`, `Dirección`, `Sueldo`, `Teléfonos` (multivaluado y opcional) |
| **CONSERVACIÓN / VIGILANCIA / INVESTIGADOR / GESTIÓN** | Subtipos de PERSONAL (**total y exclusiva**). CONSERVACIÓN: `Especialidad`; VIGILANCIA: `Tipo`, `Matrícula`; INVESTIGADOR: `Titulación`; GESTIÓN: sin atributos propios |
| **PROYECTO** | `Nombre` (identificador principal), `Presupuesto`, `F. Inicio`, `F. Fin` |
| **ENTRADA** | `Número Entrada` (identificador principal) |
| **VISITANTE** | `DNI` (identificador principal), `Nombre`, `Dirección`, `Profesión` |
| **ALOJAMIENTO** (dependencia en existencia de PARQUE NATURAL) | `Nombre` (identificador principal), `Capacidad`, `Categoría` |
| **EXCURSIÓN** | `Cód. Excursión` (identificador principal), `Vehículo`, `Día`, `Hora` |

**Interrelaciones**

| Interrelación | Entre | Atributos / notas |
|---|---|---|
| **Reside** (N:M) | ÁREA – ESPECIE | `Individuos` (número inventariado por área) |
| **Come** (reflexiva, N:M) | ANIMAL – ANIMAL | |
| **Se Alimenta** (N:M) | ANIMAL – VEGETAL | Ninguna especie mineral es alimento; los vegetales no se alimentan de otras especies |
| **Trabaja** | PERSONAL – PARQUE NATURAL | Un empleado trabaja en un único parque; un parque tiene al menos un empleado |
| **Conserva** (1:N) | ÁREA – CONSERVACIÓN | Cada empleado de conservación, en un único área |
| **Vigila** (1:N) | ÁREA – VIGILANCIA | Cada empleado de vigilancia, un único área |
| **Realiza** (ternaria) | ESPECIE – PROYECTO – INVESTIGADOR | Participación de investigadores en proyectos sobre especies |
| **Hay** (1:N) | PARQUE NATURAL – ENTRADA | |
| **Controla** (1:1) | ENTRADA – GESTIÓN | Un empleado de gestión por entrada |
| **Dispone** (dependencia en existencia, 1:N) | PARQUE NATURAL – ALOJAMIENTO | |
| **Visita** (N:M) | VISITANTE – PARQUE NATURAL | `Fecha Visita` (multivaluado). **Redundante** con Hay + Registra |
| **Aloja** (N:M) | VISITANTE – ALOJAMIENTO | `Fecha Llegada`, `Fecha Salida`, `Habitación` (multivaluados) |
| **Registra** (N:M) | ENTRADA – VISITANTE | `Fecha Registro` (multivaluado) |
| **Organiza** | ALOJAMIENTO – EXCURSIÓN | Un alojamiento puede no organizar excursiones |
| **Disfruta** | EXCURSIÓN – VISITANTE | Un visitante puede no realizar ninguna excursión |

### Supuestos semánticos complementarios y semántica no reflejada

No han sido necesarios supuestos adicionales.

---

## Problema 14: Gestión de hospitales

### Enunciado

Una compañía aseguradora de tipo sanitario desea diseñar una BD para informatizar parte de su gestión hospitalaria. En una primera fase sólo quiere contemplar los siguientes supuestos semánticos:

Los hospitales de su red pueden ser propios o concertados; además de unos datos comunes a todos ellos como son el código de hospital (Cod_H), su nombre (N_H), número de camas (Num_C), etc., cuando el hospital es propio se tienen otros específicos como el presupuesto (P), tipo de servicio (TS), etc.

Una póliza, que se identifica por un número de póliza (Cod_P), tiene varios atributos que, en principio, no interesa especificar y que se agrupan bajo el nombre de datos de póliza (Datos_P). Una póliza cubre a varios asegurados, los cuales se identifican por un número correlativo (Num), añadido al código de la póliza, y tienen un nombre (NA), fecha de nacimiento (FN), etc.

Los asegurados cubiertos por una misma póliza pueden ser de distintas categorías. Mientras los asegurados de primera categoría (A1C) pueden ser hospitalizados en cualquier hospital, los de segunda categoría (A2C) sólo pueden ser hospitalizados en hospitales propios. Aunque las otras categorías no tienen derecho a hospitalización, en la BD se guardan todos los asegurados sea cual sea su categoría.

Interesa saber en qué hospitales han estado (o están) hospitalizados los asegurados, el médico que prescribió la hospitalización, así como las fechas de inicio (FI) y de fin (FF) de la misma.

Existen áreas, identificadas por un código (Cod_A) y con datos sobre su superficie (S), número de habitantes (NUM_H), etc. Los hospitales concertados tienen que estar asignados a una única área, que no puede cambiar, mientras que los propios no están asignados a áreas.

Los médicos, que se identifican por un código (Cod_M), tienen un nombre (N_M), teléfonos de contacto, etc. Interesa conocer las áreas a las que está adscrito un médico. Existe una dependencia jerárquica entre médicos de forma que un médico tiene un único jefe.

### Discusión del enunciado

**PARTE 1** — *"Los hospitales de su red pueden ser propios o concertados […]"*

Los hospitales pueden ser de dos tipos, y existen algunos atributos comunes a todos y otros propios de determinado tipo: **el típico ejemplo que se modela mediante una jerarquía**. Parece deducirse del enunciado —y así se supondrá— que un hospital propio no puede ser concertado y viceversa, es decir, que ambos tipos son **exclusivos**, y que además no hay ningún otro tipo de hospital que interese almacenar: se modela por tanto como una jerarquía **exclusiva y total**. Se ha añadido el atributo "Tipo de Hospital" ("Tipo_H"), **que no aparece en el enunciado**, y que permitirá identificar el tipo de hospital de que se trate (figura 1.68).

**PARTE 2** — *"Una póliza, que se identifica por un número de póliza (Cod_P) […]"*

*PÓLIZA* se modela mediante una entidad. Puesto que cada asegurado que cubre una póliza se identifica por un **número correlativo incorporado al número de póliza**, se tiene un claro ejemplo de **dependencia en identificación** entre *PÓLIZA* y *ASEGURADO*. Por ser una dependencia en identificación, las cardinalidades de la interrelación entre *ASEGURADO* y *PÓLIZA* serán **(1,1)**.

Esto implica que cada asegurado sólo puede estar en una póliza o, para ser más exactos, significa que **cada ocurrencia de *ASEGURADO* está relacionada con una ocurrencia de *PÓLIZA***. Puesto que cada asegurado se identifica con un número correlativo añadido al de la póliza, podría ocurrir que **una misma persona apareciera varias veces en distintas pólizas**, aunque como ocurrencias de *ASEGURADO* distintas. Para poder recoger adecuadamente esta circunstancia habría que añadir supuestos nuevos o modificar los existentes: por ejemplo, se podría plantear a la compañía de seguros que identificara a cada asegurado por su DNI, con lo cual desaparecería la dependencia anterior y no se duplicaría la información de un asegurado cubierto por varias pólizas.

**PARTE 3** — *"Los asegurados cubiertos por una misma póliza pueden ser de distintas categorías. […]"*

Dejando de lado por el momento las hospitalizaciones, los asegurados pueden ser de distintas categorías, hecho que se modela mediante **otra jerarquía**. Parece deducirse de los requisitos, al igual que en el caso de los hospitales, que un asegurado no puede pertenecer a más de una categoría (**no existe solapamiento**). Sin embargo, el enunciado también indica explícitamente que existen otras categorías, **por lo tanto la jerarquía no será total** (figura 1.69).

**PARTE 4** — *"Interesa saber en qué hospitales han estado (o están) hospitalizados los asegurados, el médico que prescribió la hospitalización, así como las fechas de inicio (FI) y de fin (FF) de la misma."*

Los ingresos de los asegurados en los hospitales son prescritos por médicos: esto se modela mediante una **interrelación ternaria**. En realidad son **dos interrelaciones ternarias**: en una participan los hospitales propios y los asegurados de segunda categoría, y en la otra todos los hospitales y los asegurados de primera categoría (el razonamiento es equivalente en ambos casos).

**Cada interrelación ternaria no puede sustituirse por tres binarias**, ya que no se recogería la semántica completa: por ejemplo, podríamos saber en qué hospitales ha estado ingresado cada asegurado y qué médicos le han prescrito ingresos (cada uno de estos datos con una de las interrelaciones binarias), **pero no podríamos saber qué médico le prescribió cada ingreso en cada hospital**. Las cardinalidades en todos los casos serán **(1,n)**, ya que no existe en el enunciado ninguna restricción que imponga participaciones máximas de ninguna de las entidades: por ejemplo, dado un asegurado ingresado por prescripción de un médico, puede haberlo sido en varios hospitales.

Además, como interesa conocer los hospitales en que han estado ingresados los asegurados —es decir, se quiere almacenar un **histórico**—, será imprescindible que las fechas de ingreso y de alta, modeladas como atributos de la interrelación, sean **atributos multivaluados**, ya que un asegurado puede ingresar en un mismo hospital prescrito por el mismo médico en distintas fechas. Se supondrá, sin embargo, que este caso no puede darse en un mismo día. Además, **la fecha de alta será un atributo opcional**, ya que no tomará ningún valor hasta que el asegurado no sea dado de alta. Sería necesario controlar que la fecha de alta sea posterior a la de ingreso, pero **esto no puede reflejarse en el esquema E/R**.

**PARTE 5** — *"Existen áreas, identificadas por un código (Cod_A) […]"*
*"Los médicos, que se identifican por un código (Cod_M) […]"*

*ÁREA* se modela como una entidad relacionada con los **hospitales concertados**. Se supone que puede haber áreas sin hospitales (cardinalidad mínima 0), pero todo hospital concertado ha de estar asignado a una única área. **En el esquema conceptual no se puede recoger que esta asignación no pueda cambiar**, ya que para ello *CONCERTADO* debería ser una entidad débil, cosa que no tiene demasiado sentido.

*MÉDICO* tendrá una **interrelación reflexiva Jefe** que permite recoger que un médico tenga un único jefe (cardinalidades (0,1)) y que un médico pueda ser jefe de varios o de ninguno (cardinalidades (0,n)). La entidad *MÉDICO* tiene un atributo **multivaluado** "Teléfono", que podría haberse modelado de otra manera, por ejemplo mediante una entidad relacionada con *MÉDICO* con tipo de correspondencia N:M (lo cual significaría que un mismo teléfono podrían compartirlo varios médicos).

La adscripción de los médicos a las áreas se recoge mediante la interrelación **Adscrito**. Las cardinalidades elegidas obligan a que **todo médico esté adscrito al menos a un área y que toda área esté adscrita al menos a un médico**; de igual forma podría haberse decidido que no fuera obligatorio, y entonces las cardinalidades mínimas serían 0.

### Propuesta de solución

La **figura 1.70** muestra la solución completa del ejercicio.

**Entidades**

| Entidad | Atributos |
|---|---|
| **HOSPITAL** (supertipo) | `Cod_H` (identificador principal), `N_H`, `Num_C`, `Tipo_H` (discriminante, **añadido por los autores**) |
| **PROPIO / CONCERTADO** | Subtipos de HOSPITAL (jerarquía **total y exclusiva**); PROPIO: `P` (presupuesto), `TS` (tipo de servicio) |
| **PÓLIZA** | `Cód_P` (identificador principal), `Datos_P` |
| **ASEGURADO** (débil, dependencia en identificación de PÓLIZA) | `Núm` (correlativo) + código de póliza (`Id_Aseg.`), `Na` (nombre), `Fn` (fecha de nacimiento) |
| **A1C / A2C** | Subtipos de ASEGURADO (jerarquía **exclusiva pero NO total**: existen otras categorías) |
| **ÁREA** | `Cod_A` (identificador principal), `S` (superficie), `Núm_H` (habitantes) |
| **MÉDICO** | `Cód_M` (identificador principal), `N_M`, `Teléfonos` (multivaluado) |

**Interrelaciones**

| Interrelación | Entre | Cardinalidades | Atributos / notas |
|---|---|---|---|
| **Asegura** (dependencia en identificación, N:1) | ASEGURADO – PÓLIZA | ASEGURADO (1,1) / PÓLIZA (1,n) | |
| **Hosp_A** (ternaria, N:M:P) | HOSPITAL – A1C – MÉDICO | (1,n) en los tres extremos | `Fi` y `Ff` multivaluados; `Ff` opcional |
| **Hosp_B** (ternaria, N:M:P) | PROPIO – A2C – MÉDICO | (1,n) en los tres extremos | Ídem. Los A2C sólo ingresan en hospitales propios |
| **Asignado** (1:N) | ÁREA – CONCERTADO | ÁREA (0,n) / CONCERTADO (1,1) | Puede haber áreas sin hospitales |
| **Adscrito** (N:M) | MÉDICO – ÁREA | MÉDICO (1,n) / ÁREA (1,n) | Todo médico en al menos un área y viceversa |
| **Jefe** (reflexiva, 1:N) | MÉDICO – MÉDICO | subordinado (0,1) / jefe (0,n) | |

### Supuestos semánticos complementarios y semántica no reflejada

- No se puede recoger que un hospital concertado no puede cambiar el área a la que está asignado.
- No se puede recoger que la fecha de alta de un asegurado sea posterior a la de ingreso.
- Tampoco se puede recoger que el atributo "Núm" de la entidad *ASEGURADO* sea un número correlativo.

---

## Problema 15: Olimpiadas de invierno

### Enunciado

Como parte de la organización de las próximas olimpiadas de invierno, se decide la creación de un sistema de información para realizar la gestión de las pruebas de esquí. Del análisis realizado se obtiene la siguiente información:

Los juegos se componen de una serie de pruebas, en cada una de las cuales intervienen una serie de participantes. Cada participante en una prueba puede intervenir a título individual (esquiador individual) o bien formando parte de un equipo, en cuyo caso el participante será el equipo (no el esquiador). De cada esquiador (individual o de equipo) se desea tener el DNI, el nombre y la edad. A cada participante en una prueba (esquiador individual o equipo participante) se le asigna un código de participación dentro de la prueba (nombre de la prueba y un número secuencial). De cada equipo se mantiene un nombre, un entrenador, los esquiadores que lo componen y el número de éstos. El que un equipo participe en una prueba no significa que todos los esquiadores que lo componen intervengan en la misma. Un esquiador que forma parte de un equipo no podrá cambiarse a otro ni actuar a título individual mientras duran los Juegos. Tampoco un esquiador individual podrá pasar a formar parte de un equipo.

Existen una serie de federaciones de esquí, cada una de las cuales tiene un nombre y un número de federados (en las federaciones se federan los esquiadores a título individual). Por un acuerdo existente entre las distintas federaciones, no se permite que ningún esquiador se federe en dos federaciones distintas. Tampoco se admite que participen esquiadores (ni a título individual ni formando parte de un equipo) que no estén federados.

Cada federación puede administrar una serie de estaciones de esquí, y toda estación se administrará al menos por una federación, aun cuando puede haber estaciones de esquí administradas conjuntamente por varias federaciones. Una estación de esquí se identifica por un código, tiene un nombre, unas personas de contacto, una dirección, un teléfono y un número total de kilómetros esquiables, así como las pistas de las que dispone.

Dentro del sistema, cada pista se identifica a partir del código de la estación de esquí y un número secuencial. Se consideran también como pistas (para la realización de pruebas de largo recorrido) a varias de estas pistas (siempre de la misma estación) que por sus características físicas pudieran enlazarse. Así, por ejemplo, la pista diez estaría compuesta por las pistas dos y cuatro. Se requiere, para poder planificar las pruebas, mantener esta utilización combinada de las pistas. Para cada pista se mantiene también su longitud en kilómetros y su grado de dificultad (en la escala azul, verde, roja y negra).

La realización de cada prueba se desarrollará a lo largo de varias jornadas en una serie de pistas de una única estación. Los equipos o esquiadores individuales podrán competir en diferentes pruebas y en distintas pistas. Para cada participante en una prueba (equipo o esquiador individual) se registrará la fecha o fechas en que participa, el tiempo empleado y la posición obtenida; en el caso de equipos, estos datos se obtienen de los correspondientes a cada uno de los esquiadores del equipo que han intervenido en la prueba.

Cada prueba se identifica por un nombre, será de un tipo (fondo, slalom, salto...), tendrá unas fechas previstas de realización y se registrará el participante vencedor y el tiempo empleado por éste.

### Discusión del enunciado

**PARTE 1** — *"Los juegos se componen de una serie de pruebas […] Un esquiador que forma parte de un equipo, no podrá cambiarse a otro ni actuar a título individual mientras duran los Juegos. Tampoco un esquiador individual podrá pasar a formar parte de un equipo."*

Se detectan **dos conceptos distintos pero muy relacionados**: por una parte los **esquiadores** y, por otra, los **participantes** en las pruebas. Los esquiadores serán deportistas que toman parte en los juegos, bien individualmente o bien formando equipo con otros. Los participantes serán equipos o esquiadores individuales que participan en cada una de las pruebas. Es necesario distinguirlos, ya que, por ejemplo, un esquiador puede actuar como participante en varias pruebas; de igual forma, habrá equipos que podrán actuar como participantes en distintas pruebas y **cuya composición será diferente en cada una de ellas**.

Habría distintas posibilidades de recoger esta semántica, pero una forma elegante y sencilla sería representarlos por separado, **construyendo dos jerarquías**:

- Una recogería los **participantes**, divididos entre los que son participantes individuales (*P_INDIVIDUAL*) y los que son equipos participantes (*P_EQUIPO*).
- La otra recogería a los **esquiadores**, divididos entre los que únicamente pueden participar como individuos (*E_INDIVIDUAL*) y los que sólo pueden actuar en equipo (*E_EQUIPO*).

También se tendrá una entidad *EQUIPO*, que almacena los equipos, identificados por un "Nombre". Entre las entidades se establecen distintas interrelaciones:

- **Tiene**, con una **dependencia en existencia** entre los equipos y los equipos participantes.
- **Es**, entre los esquiadores individuales y aquellos que son participantes.
- Interrelaciones entre los esquiadores que forman parte de equipos y éstos (tanto con los equipos en sí como con los que son participantes): **Compuesto** recoge los esquiadores que componen los equipos, y **Forma_Parte** recoge **la alineación del equipo en cada prueba**, es decir, los esquiadores que efectivamente toman parte en esa prueba.

Podría plantearse que la interrelación entre los equipos y los esquiadores de equipo también presentara una dependencia en existencia (figura 1.71).

**PARTE 2** — *"Existen una serie de federaciones de esquí […] no se permite que ningún esquiador se federe en dos federaciones distintas. Tampoco se admite que participen esquiadores […] que no estén federados."*

Este párrafo únicamente denota la existencia de una interrelación **Federa** 1:N entre los esquiadores y las federaciones a las que pertenecen. Mediante las cardinalidades **(1,1)** se recoge que todo esquiador está federado en una única federación y mediante las cardinalidades **(0,n)** se permite tener almacenadas federaciones de las que no participa ningún esquiador en las olimpiadas (figura 1.72).

**PARTE 3** — *"Cada federación puede administrar una serie de estaciones de esquí […]"*
*"Dentro del sistema, cada pista se identifica a partir del código de la estación de esquí y un número secuencial. […]"*

Entre las federaciones y las estaciones habrá una interrelación **N:M Admin**, que recoge qué federación o federaciones administran cada estación. Entre la estación y las pistas que tiene existe una **dependencia en identificación**, ya que para identificar una pista se necesita el código de la estación.

El atributo que recoge los kilómetros esquiables de una estación **será calculado** a partir de las longitudes de las pistas que la componen, y el atributo que almacena las personas de contacto será **multivaluado**, para permitir que pueda existir más de una persona de contacto en cada estación.

Mediante la **interrelación reflexiva Contiene** se recoge que una pista puede estar compuesta por otras. Sin embargo, **no es posible recoger en el esquema que todas ellas pertenezcan a la misma estación**. El atributo que almacena si una pista es o no compuesta será **derivado**, ya que es calculable. En cuanto al atributo "Longitud", también será calculado, **aunque sólo en el caso de las pistas compuestas de otras, lo cual tampoco se puede recoger en el esquema**. El dominio del atributo "Grado_Dif" estará formado sólo por los cuatro valores permitidos (verde, azul, rojo y negro) (figura 1.73).

**PARTE 4** — *"La realización de cada prueba se desarrollará a lo largo de varias jornadas en una serie de pistas de una única estación. […]"*
*"Cada prueba se identifica por un nombre, será de un tipo (fondo, slalom, salto...), tendrá unas fechas previstas de realización y se registrará el participante vencedor y el tiempo empleado por éste."*

Aparte de algunos atributos nuevos, se añade únicamente la interrelación **Tiene_Lugar**, que contendrá las pistas en las que se celebran las pruebas. **No se puede recoger la restricción exigida en el enunciado de que una prueba se celebre en pistas de la misma estación.** Podría pensarse en una interrelación ternaria entre *ESTACIÓN*, *PISTA* y *PRUEBA*; sin embargo, puede verse fácilmente que **con la semántica vista para las interrelaciones ternarias esto no es posible**.

Aparecen algunos atributos nuevos: la fecha o fechas en las que participa un participante en una prueba, el tiempo empleado y la posición obtenida. En principio se ponen en la entidad *PARTICIPANTE* (que engloba tanto a participantes individuales como a equipos). Sin embargo, de esta manera **no se recogen estos datos para los esquiadores componentes de un equipo** (en el enunciado se dice que para el caso de los equipos los datos se calculan a partir de los de los esquiadores que lo forman). Una posible solución, la de la figura 1.74, es **incorporar estos atributos también en la interrelación Forma_Parte**: de esta manera, los atributos de **Forma_Parte** contendrán los valores para los esquiadores que forman parte de un equipo participante, y los atributos de *PRUEBA* los valores para el caso de los participantes individuales o de equipo. En el caso de estos últimos serán **calculados** a partir de los de **Forma_Parte**. Sin embargo, al igual que ocurriría en el caso de la longitud de una pista, **no podemos representar en el esquema que un atributo sea derivado sólo en determinados casos**.

Por otra parte, se añaden cuatro atributos nuevos a la entidad prueba: "Tipo de Prueba" (fondo, slalom, salto, etc.), "Fechas Previstas de Realización" (que será **multivaluado**), "Participante Vencedor" y "Tiempo Empleado" por éste. Estos dos últimos serán **derivados**, y podrán tomar valor nulo, ya que antes de celebrarse la prueba no tendrán ningún valor.

### Propuesta de solución

La **figura 1.75** muestra el esquema definitivo.

**Entidades**

| Entidad | Atributos |
|---|---|
| **PRUEBA** | `N_Prueba` (nombre, identificador principal), `Tipo de Prueba`, `Fechas Previstas` (multivaluado), `Participante Vencedor` y `Tiempo Empleado` (**derivados**, admiten nulos) |
| **PARTICIPANTE** (supertipo) | `Id_Part` / `N. Parte` (código de participación: nombre de la prueba + número secuencial) |
| **P_INDIVIDUAL / P_EQUIPO** | Subtipos de PARTICIPANTE |
| **ESQUIADOR** (supertipo) | `DNI` (identificador principal), `Nombre`, `Edad` |
| **E_INDIVIDUAL / E_EQUIPO** | Subtipos de ESQUIADOR |
| **EQUIPO** | `Nombre` (identificador principal), `Entrenador`, `N_Esq` (**derivado**) |
| **FEDERACIÓN** | `Nombre` (identificador principal), `Número` de federados |
| **ESTACIÓN** | `Código` (identificador principal), `Nombre`, `Contacto` (multivaluado), `Dirección`, `Teléfono`, `Kms` (**derivado** de las pistas) |
| **PISTA** (débil, dependencia en identificación de ESTACIÓN) | `Id_Pista` + código de estación (`Cod_Pista`), `Longitud` (derivada sólo en pistas compuestas), `Grado_Dif` ∈ {verde, azul, rojo, negro}, `Pista_Compuesta` (**derivado**) |

**Interrelaciones**

| Interrelación | Entre | Notas |
|---|---|---|
| **Participa** (dependencia en identificación, 1:N) | PRUEBA – PARTICIPANTE | El código de participación incluye el nombre de la prueba |
| **Tiene** (dependencia en existencia) | EQUIPO – P_EQUIPO | |
| **Es** | E_INDIVIDUAL – P_INDIVIDUAL | |
| **Compuesto** | EQUIPO – E_EQUIPO | Esquiadores que componen cada equipo |
| **Forma_Parte** (N:M) | E_EQUIPO – P_EQUIPO | **Alineación** del equipo en cada prueba; lleva fecha(s), tiempo empleado y posición |
| **Federa** (1:N) | FEDERACIÓN – ESQUIADOR | ESQUIADOR (1,1) / FEDERACIÓN (0,n) |
| **Admin** (N:M) | FEDERACIÓN – ESTACIÓN | Toda estación, administrada al menos por una federación |
| **Hay** (dependencia en identificación, 1:N) | ESTACIÓN – PISTA | |
| **Contiene** (reflexiva, N:M) | PISTA – PISTA | Pistas compuestas por enlace de otras |
| **Tiene_Lugar** | PRUEBA – PISTA | No se puede exigir que las pistas sean de la misma estación |

### Supuestos semánticos complementarios y semántica no reflejada

- Aunque el esquema recoge que en un momento dado un esquiador únicamente es individual o de equipo, no recoge que no pueda cambiar de equipo, o que pase de esquiador de equipo a esquiador individual o al revés.
- Tampoco se recoge que una pista compuesta esté formada por pistas de la misma estación, ni que una prueba se celebre en pistas de la misma estación.
- El esquema no recoge la secuencialidad del "Número de Participante".
- Como ya se ha dicho, en el esquema no se puede recoger que un atributo pueda ser derivado sólo en determinadas ocasiones.

---

# Parte II — Consultas SQL sobre Sakila

Todas las consultas están escritas en el dialecto de **MySQL/MariaDB** sobre el esquema de ejemplo **Sakila** (videoclub: películas, actores, inventario, alquileres, pagos, clientes, empleados y tiendas).

---

## Sección A — Ejercicios bibliográficos

### Nivel 1: Básico (A1–A30)

**A1. Proyección de atributos**
Lista el nombre y apellido de todos los actores ordenados alfabéticamente.
*Fuente: Database System Concepts (Silberschatz)*

```sql
SELECT first_name, last_name FROM actor ORDER BY last_name, first_name;
```

**A2. Eliminación de duplicados**
Muestra los diferentes ratings (clasificaciones) que existen en la tabla de películas.
*Fuente: A First Course in Database Systems (Ullman) — también propuesto en los parciales de la cátedra.*

```sql
SELECT DISTINCT rating FROM film;
```

**A3. Selección con predicado numérico**
Obtén los títulos de películas cuya duración es mayor a 120 minutos.
*Fuente: Fundamentals of Database Systems (Elmasri)*

```sql
SELECT title FROM film WHERE length > 120;
```

**A4. Atributos específicos**
Muestra el correo electrónico de todos los clientes.
*Fuente: Learning SQL (Beaulieu)*

```sql
SELECT email FROM customer;
```

**A5. Ordenamiento multicriterio**
Lista las películas ordenadas por costo de reemplazo (descendente) y título (ascendente).
*Fuente: Database Systems (Garcia-Molina)*

```sql
SELECT title, replacement_cost FROM film ORDER BY replacement_cost DESC, title ASC;
```

**A6. Operador LIKE básico**
Busca todos los actores cuyo nombre comienza con la letra 'A'.
*Fuente: SQL Cookbook (Molinaro)*

```sql
SELECT first_name, last_name FROM actor WHERE first_name LIKE 'A%';
```

**A7. Uso de IS NULL**
Encuentra los alquileres que aún no han sido devueltos (`return_date` nulo).
*Fuente: Learning SQL (Beaulieu)*

```sql
SELECT * FROM rental WHERE return_date IS NULL;
```

**A8. Cálculos aritméticos**
Muestra el título de la película y el costo de alquiler por cada hora de duración.
*Fuente: SQL Queries for Mere Mortals (Viescas)*

```sql
SELECT title, (rental_rate / (length / 60.0)) AS cost_per_hour
FROM film
WHERE length > 0;
```

**A9. Concatenación de cadenas**
Muestra el nombre completo de los clientes en una sola columna llamada 'Cliente'.
*Fuente: Database System Concepts (Silberschatz)*

```sql
SELECT CONCAT(first_name, ' ', last_name) AS Cliente FROM customer;
```

**A10. Predicado NOT IN**
Lista películas que NO tengan rating 'G', 'PG' ni 'R'.
*Fuente: A First Course in Database Systems (Ullman)*

```sql
SELECT title, rating FROM film WHERE rating NOT IN ('G', 'PG', 'R');
```

**A11. Función MAX**
Encuentra el costo de reemplazo más alto registrado en el catálogo.
*Fuente: Database Systems (Ramakrishnan)*

```sql
SELECT MAX(replacement_cost) FROM film;
```

**A12. Conteo de valores únicos**
Cuenta cuántos distritos diferentes hay registrados en la tabla de direcciones.
*Fuente: Learning SQL (Beaulieu)*

```sql
SELECT COUNT(DISTINCT district) FROM address;
```

**A13. Predicado BETWEEN**
Lista películas cuya duración está entre 90 y 120 minutos.
*Fuente: Fundamentals of Database Systems (Elmasri)*

```sql
SELECT title, length FROM film WHERE length BETWEEN 90 AND 120;
```

**A14. Selección por identificador**
Obtén los datos del actor con ID igual a 50.
*Fuente: Database System Concepts (Silberschatz)*

```sql
SELECT * FROM actor WHERE actor_id = 50;
```

**A15. Filtro de pagos**
Lista todos los pagos cuyo monto sea mayor a 10 dólares.
*Fuente: Learning SQL (Beaulieu)*

```sql
SELECT * FROM payment WHERE amount > 10.00;
```

**A16. Años de estreno**
Muestra los diferentes años de estreno que existen en la tabla `film`.
*Fuente: A First Course in Database Systems (Ullman)*

```sql
SELECT DISTINCT release_year FROM film;
```

**A17. Búsqueda de patrones**
Busca direcciones que contengan la palabra 'Way' en su nombre.
*Fuente: SQL Cookbook (Molinaro)*

```sql
SELECT address FROM address WHERE address LIKE '%Way%';
```

**A18. Estado de clientes**
Muestra nombre y estado activo (0/1) de todos los clientes.
*Fuente: Database Systems (Garcia-Molina)*

```sql
SELECT first_name, last_name, active FROM customer;
```

**A19. Datos de empleados**
Lista el nombre, apellido y nombre de usuario de todos los empleados.
*Fuente: Database System Concepts (Silberschatz)*

```sql
SELECT first_name, last_name, username FROM staff;
```

**A20. Filtro de texto específico**
Busca la película titulada 'ACADEMY DINOSAUR'.
*Fuente: Learning SQL (Beaulieu)*

```sql
SELECT * FROM film WHERE title = 'ACADEMY DINOSAUR';
```

**A21. Cálculo de duración**
Muestra cuántos días se puede alquilar cada película (`rental_duration`).
*Fuente: SQL Queries for Mere Mortals (Viescas)*

```sql
SELECT title, rental_duration FROM film;
```

**A22. Lista de países**
Muestra el nombre de todos los países registrados.
*Fuente: Database System Concepts (Silberschatz)*

```sql
SELECT country FROM country;
```

**A23. Conteo de ciudades**
Cuenta el número total de ciudades registradas.
*Fuente: Learning SQL (Beaulieu)*

```sql
SELECT COUNT(*) FROM city;
```

**A24. Valor mínimo**
Encuentra el ID de película más pequeño de la tabla `film`.
*Fuente: Database Systems (Ramakrishnan)*

```sql
SELECT MIN(film_id) FROM film;
```

**A25. Idiomas disponibles**
Muestra el nombre de todos los idiomas registrados.
*Fuente: A First Course in Database Systems (Ullman)*

```sql
SELECT name FROM language;
```

> Variante propuesta en los parciales de la cátedra: mostrar **todos los datos** de los lenguajes registrados → `SELECT * FROM language;`

**A26. Categorías de películas**
Lista todos los nombres de las categorías existentes.
*Fuente: Database System Concepts (Silberschatz)*

```sql
SELECT name FROM category;
```

**A27. Filtro de tienda**
Lista el inventario que pertenece a la tienda con ID 1.
*Fuente: Database Systems (Garcia-Molina)*

```sql
SELECT * FROM inventory WHERE store_id = 1;
```

**A28. Extracción de año**
Muestra la fecha de pago y el año extraído de dicha fecha.
*Fuente: SQL Cookbook (Molinaro)*

```sql
SELECT payment_date, YEAR(payment_date) FROM payment;
```

**A29. Lógica disyuntiva (OR)**
Busca películas cuyo rating sea 'G' o 'PG'.
*Fuente: Fundamentals of Database Systems (Elmasri)*

```sql
SELECT title, rating FROM film WHERE rating = 'G' OR rating = 'PG';
```

**A30. Limitación de filas**
Obtén los primeros 5 registros de la tabla `actor`.
*Fuente: Learning SQL (Beaulieu)*

```sql
SELECT * FROM actor LIMIT 5;
```

---

### Nivel 2: Intermedio (A31–A50)

**A31. Equi-join simple**
Lista los títulos de películas y el nombre de su idioma correspondiente.
*Fuente: Database System Concepts (Silberschatz)*

```sql
SELECT f.title, l.name
FROM film f
JOIN language l ON f.language_id = l.language_id;
```

**A32. Join con varias tablas**
Muestra el nombre de los clientes y la ciudad donde residen.
*Fuente: Learning SQL (Beaulieu)*

```sql
SELECT c.first_name, c.last_name, ci.city
FROM customer c
JOIN address a ON c.address_id = a.address_id
JOIN city ci ON a.city_id = ci.city_id;
```

**A33. Join de tienda y dirección**
Lista el ID de la tienda y su dirección física completa.
*Fuente: Fundamentals of Database Systems (Elmasri)*

```sql
SELECT s.store_id, a.address
FROM store s
JOIN address a ON s.address_id = a.address_id;
```

**A34. Agregación por grupo**
Cuenta cuántos actores participan en cada película.
*Fuente: A First Course in Database Systems (Ullman)*

```sql
SELECT film_id, COUNT(actor_id) FROM film_actor GROUP BY film_id;
```

**A35. Filtro HAVING**
Lista las categorías que tienen más de 60 películas.
*Fuente: Learning SQL (Beaulieu)*

```sql
SELECT category_id, COUNT(film_id)
FROM film_category
GROUP BY category_id
HAVING COUNT(film_id) > 60;
```

**A36. Media por clasificación**
Calcula la duración promedio de las películas por cada rating.
*Fuente: Database System Concepts (Silberschatz)*

```sql
SELECT rating, AVG(length) FROM film GROUP BY rating;
```

**A37. Join de pagos y empleados**
Muestra el nombre del empleado y el monto total que ha recaudado en pagos.
*Fuente: Database Systems (Garcia-Molina)*

```sql
SELECT s.first_name, SUM(p.amount)
FROM staff s
JOIN payment p ON s.staff_id = p.staff_id
GROUP BY s.staff_id;
```

**A38. Left outer join**
Lista todas las películas y, si la tienen, sus entradas en el inventario (incluye las que no están en inventario).
*Fuente: A First Course in Database Systems (Ullman)*

```sql
SELECT f.title, i.inventory_id
FROM film f
LEFT JOIN inventory i ON f.film_id = i.film_id;
```

**A39. Subconsulta con IN**
Lista los nombres de clientes que han realizado al menos un pago mayor a 11 dólares.
*Fuente: Database Systems (Ramakrishnan)*

```sql
SELECT first_name, last_name
FROM customer
WHERE customer_id IN (SELECT customer_id FROM payment WHERE amount > 11.00);
```

**A40. Clasificación CASE**
Crea una columna que diga 'Caro' si `rental_rate` > 3 y 'Barato' si es menor.
*Fuente: SQL Queries for Mere Mortals (Viescas)*

```sql
SELECT title,
       CASE WHEN rental_rate > 3 THEN 'Caro' ELSE 'Barato' END AS categoria_precio
FROM film;
```

**A41. Ingresos por película**
Muestra los títulos de las películas y el total de ingresos generados por sus alquileres.
*Fuente: Learning SQL (Beaulieu)*

```sql
SELECT f.title, SUM(p.amount)
FROM film f
JOIN inventory i ON f.film_id = i.film_id
JOIN rental r ON i.inventory_id = r.inventory_id
JOIN payment p ON r.rental_id = p.rental_id
GROUP BY f.film_id;
```

**A42. Clientes internacionales**
Encuentra los nombres de clientes que viven en un país específico (ej.: 'Spain').
*Fuente: Database System Concepts (Silberschatz)*

```sql
SELECT c.first_name, c.last_name
FROM customer c
JOIN address a ON c.address_id = a.address_id
JOIN city ci ON a.city_id = ci.city_id
JOIN country co ON ci.country_id = co.country_id
WHERE co.country = 'Spain';
```

**A43. Análisis mensual**
Muestra cuántos alquileres se realizaron por cada mes del año 2005.
*Fuente: SQL Cookbook (Molinaro)*

```sql
SELECT MONTH(rental_date), COUNT(*)
FROM rental
WHERE YEAR(rental_date) = 2005
GROUP BY MONTH(rental_date);
```

**A44. Autounión de actores**
Encuentra pares de actores que tienen el mismo apellido.
*Fuente: SQL for Smarties (Celko)*

```sql
SELECT a1.first_name, a2.first_name, a1.last_name
FROM actor a1
JOIN actor a2 ON a1.last_name = a2.last_name AND a1.actor_id < a2.actor_id;
```

**A45. Filtro de varias categorías**
Lista los títulos de películas que pertenecen a la categoría 'Action' o 'Comedy'.
*Fuente: Learning SQL (Beaulieu)*

```sql
SELECT f.title
FROM film f
JOIN film_category fc ON f.film_id = fc.film_id
JOIN category c ON fc.category_id = c.category_id
WHERE c.name IN ('Action', 'Comedy');
```

**A46. HAVING con múltiples filtros**
Lista clientes que han gastado más de 100 dólares en total, ordenados de forma descendente.
*Fuente: Database Systems (Ramakrishnan)*

```sql
SELECT customer_id, SUM(amount)
FROM payment
GROUP BY customer_id
HAVING SUM(amount) > 100
ORDER BY SUM(amount) DESC;
```

**A47. Join de geografía completa**
Muestra ciudad, país y distrito de todas las direcciones registradas.
*Fuente: Database System Concepts (Silberschatz)*

```sql
SELECT ci.city, co.country, a.district
FROM address a
JOIN city ci ON a.city_id = ci.city_id
JOIN country co ON ci.country_id = co.country_id;
```

**A48. Diferencia de fechas**
Muestra el ID de alquiler y cuántos días pasaron hasta que se devolvió la película.
*Fuente: SQL Cookbook (Molinaro)*

```sql
SELECT rental_id, DATEDIFF(return_date, rental_date) AS dias_alquiler
FROM rental
WHERE return_date IS NOT NULL;
```

**A49. Categorías alquiladas por cliente**
Muestra las categorías únicas de películas que ha alquilado un cliente específico (ej.: ID 1).
*Fuente: Learning SQL (Beaulieu)*

```sql
SELECT DISTINCT c.name
FROM category c
JOIN film_category fc ON c.category_id = fc.category_id
JOIN inventory i ON fc.film_id = i.film_id
JOIN rental r ON i.inventory_id = r.inventory_id
WHERE r.customer_id = 1;
```

**A50. Agrupamiento por gerente**
Lista el ID de la tienda y el nombre de su gerente (manager).
*Fuente: Fundamentals of Database Systems (Elmasri)*

```sql
SELECT s.store_id, st.first_name, st.last_name
FROM store s
JOIN staff st ON s.manager_staff_id = st.staff_id;
```

---

### Nivel 3: Avanzado (A51–A70)

**A51. Subconsulta correlacionada**
Encuentra clientes que han realizado un pago mayor al promedio de todos los pagos.
*Fuente: Fundamentals of Database Systems (Elmasri)*

```sql
SELECT DISTINCT c.first_name, c.last_name
FROM customer c
JOIN payment p ON c.customer_id = p.customer_id
WHERE p.amount > (SELECT AVG(amount) FROM payment);
```

**A52. División relacional**
Encuentra los actores que han actuado en todas las categorías de películas existentes.
*Fuente: Database Systems (Garcia-Molina)*

```sql
SELECT a.first_name, a.last_name
FROM actor a
WHERE NOT EXISTS (
    SELECT c.category_id
    FROM category c
    WHERE NOT EXISTS (
        SELECT fc.film_id
        FROM film_category fc
        JOIN film_actor fa ON fc.film_id = fa.film_id
        WHERE fc.category_id = c.category_id AND fa.actor_id = a.actor_id
    )
);
```

**A53. Diferencia de conjuntos**
Encuentra clientes que alquilaron en la Tienda 1 pero nunca en la Tienda 2.
*Fuente: Database System Concepts (Silberschatz)*

```sql
SELECT first_name, last_name
FROM customer
WHERE customer_id IN (
        SELECT r.customer_id FROM rental r
        JOIN inventory i ON r.inventory_id = i.inventory_id
        WHERE i.store_id = 1)
  AND customer_id NOT IN (
        SELECT r.customer_id FROM rental r
        JOIN inventory i ON r.inventory_id = i.inventory_id
        WHERE i.store_id = 2);
```

**A54. Máximo de un agregado**
Muestra el nombre de la ciudad que ha generado el mayor número de alquileres.
*Fuente: SQL Cookbook (Molinaro)*

```sql
SELECT ci.city, COUNT(r.rental_id)
FROM city ci
JOIN address a ON ci.city_id = a.city_id
JOIN customer c ON a.address_id = c.address_id
JOIN rental r ON c.customer_id = r.customer_id
GROUP BY ci.city_id
ORDER BY COUNT(r.rental_id) DESC
LIMIT 1;
```

**A55. Análisis de gaps temporales**
Encuentra el "hueco" máximo en días entre dos alquileres de un mismo cliente.
*Fuente: SQL for Smarties (Celko)*

```sql
SELECT c.first_name, c.last_name,
       MAX(DATEDIFF(r2.rental_date, r1.rental_date)) AS gap
FROM rental r1
JOIN rental r2 ON r1.customer_id = r2.customer_id AND r2.rental_date > r1.rental_date
JOIN customer c ON r1.customer_id = c.customer_id
GROUP BY c.customer_id;
```

**A56. Porcentajes de ingresos**
Muestra qué porcentaje de los ingresos totales representa cada categoría de película.
*Fuente: Database Systems (Ramakrishnan)*

```sql
SELECT c.name,
       (SUM(p.amount) / (SELECT SUM(amount) FROM payment) * 100) AS pct
FROM category c
JOIN film_category fc ON c.category_id = fc.category_id
JOIN inventory i ON fc.film_id = i.film_id
JOIN rental r ON i.inventory_id = r.inventory_id
JOIN payment p ON r.rental_id = p.rental_id
GROUP BY c.name;
```

**A57. Existencia en misma ciudad**
Encuentra empleados que viven en la misma ciudad que al menos uno de sus clientes.
*Fuente: Learning SQL (Beaulieu)*

```sql
SELECT s.first_name, s.last_name
FROM staff s
JOIN address as1 ON s.address_id = as1.address_id
WHERE EXISTS (
    SELECT * FROM customer cu
    JOIN address ac ON cu.address_id = ac.address_id
    WHERE ac.city_id = as1.city_id
);
```

**A58. Filtrado de inventario vacío**
Lista títulos de películas que tienen todas sus copias actualmente alquiladas (sin stock en este momento).
*Fuente: A First Course in Database Systems (Ullman)*

```sql
SELECT title
FROM film f
WHERE NOT EXISTS (
    SELECT * FROM inventory i
    WHERE i.film_id = f.film_id
      AND i.inventory_id NOT IN (SELECT inventory_id FROM rental WHERE return_date IS NULL)
);
```

**A59. Actores en top categorías**
Lista los actores que han actuado en películas de las 5 categorías más populares (por número de películas).
*Fuente: SQL Queries for Mere Mortals (Viescas)*

```sql
SELECT DISTINCT a.first_name, a.last_name
FROM actor a
JOIN film_actor fa ON a.actor_id = fa.actor_id
JOIN film_category fc ON fa.film_id = fc.film_id
WHERE fc.category_id IN (
    SELECT category_id FROM (
        SELECT category_id, COUNT(*) AS cnt
        FROM film_category
        GROUP BY category_id
        ORDER BY cnt DESC
        LIMIT 5
    ) sub
);
```

**A60. Retención de clientes**
Identifica a los clientes que alquilaron películas en cada uno de los meses desde mayo hasta agosto de 2005.
*Fuente: Database System Concepts (Silberschatz)*

```sql
SELECT c.first_name, c.last_name
FROM customer c
WHERE (SELECT COUNT(DISTINCT MONTH(rental_date))
       FROM rental r
       WHERE r.customer_id = c.customer_id
         AND YEAR(rental_date) = 2005
         AND MONTH(rental_date) BETWEEN 5 AND 8) = 4;
```

**A61. Subconsulta en FROM**
Calcula el promedio de la suma total pagada por todos los clientes usando una subconsulta en el FROM.
*Fuente: Database Systems (Garcia-Molina)*

```sql
SELECT AVG(total_pago)
FROM (SELECT SUM(amount) AS total_pago FROM payment GROUP BY customer_id) AS sub;
```

**A62. Último alquiler por cliente**
Muestra el nombre del cliente y la fecha de su último alquiler realizado (usando subconsulta escalar).
*Fuente: Learning SQL (Beaulieu)*

```sql
SELECT c.first_name, c.last_name,
       (SELECT MAX(rental_date) FROM rental r WHERE r.customer_id = c.customer_id) AS ultimo_alquiler
FROM customer c;
```

**A63. Operaciones de conjuntos**
Lista los apellidos que aparecen en la tabla de actores Y TAMBIÉN en la tabla de clientes.
*Fuente: Database System Concepts (Silberschatz)*

```sql
SELECT last_name FROM actor
INTERSECT
SELECT last_name FROM customer;
```

> Nota: `INTERSECT` no está disponible en MySQL 5.x/MariaDB antiguas. Equivalente portable:
> `SELECT DISTINCT a.last_name FROM actor a JOIN customer c ON a.last_name = c.last_name;`

**A64. Búsqueda de texto avanzada**
Encuentra películas que contengan 'Documentary' en su descripción pero NO pertenezcan a la categoría 'Documentary'.
*Fuente: SQL Cookbook (Molinaro)*

```sql
SELECT f.title
FROM film f
JOIN film_category fc ON f.film_id = fc.film_id
JOIN category c ON fc.category_id = c.category_id
WHERE f.description LIKE '%Documentary%' AND c.name <> 'Documentary';
```

**A65. Identificación de outliers**
Encuentra alquileres cuya duración superó en 5 días la duración máxima permitida (`rental_duration`) de la película.
*Fuente: SQL for Smarties (Celko)*

```sql
SELECT r.rental_id
FROM rental r
JOIN inventory i ON r.inventory_id = i.inventory_id
JOIN film f ON i.film_id = f.film_id
WHERE DATEDIFF(r.return_date, r.rental_date) > (f.rental_duration + 5);
```

**A66. Reporte financiero complejo**
Muestra el ingreso total por tienda desglosado por mes y año.
*Fuente: Learning SQL (Beaulieu) — también propuesto en los parciales de la cátedra.*

```sql
-- Vía inventario: atribuye el pago a la tienda dueña de la copia alquilada.
SELECT i.store_id, YEAR(p.payment_date), MONTH(p.payment_date), SUM(p.amount)
FROM payment p
JOIN rental r ON p.rental_id = r.rental_id
JOIN inventory i ON r.inventory_id = i.inventory_id
GROUP BY i.store_id, YEAR(p.payment_date), MONTH(p.payment_date);
```

```sql
-- Vía empleado (variante de la cátedra): atribuye el pago a la tienda del empleado que lo cobró.
SELECT st.store_id, YEAR(p.payment_date), MONTH(p.payment_date), SUM(p.amount)
FROM store st
JOIN staff sa ON sa.store_id = st.store_id
JOIN payment p ON p.staff_id = sa.staff_id
GROUP BY st.store_id, YEAR(p.payment_date), MONTH(p.payment_date);
```

**A67. Afinidad de categorías**
Encuentra clientes que han alquilado al menos una película de 'Drama' y también al menos una de 'Thriller'.
*Fuente: A First Course in Database Systems (Ullman)*

```sql
SELECT first_name, last_name
FROM customer
WHERE customer_id IN (
        SELECT r.customer_id FROM rental r
        JOIN inventory i ON r.inventory_id = i.inventory_id
        JOIN film_category fc ON i.film_id = fc.film_id
        JOIN category c ON fc.category_id = c.category_id
        WHERE c.name = 'Drama')
  AND customer_id IN (
        SELECT r.customer_id FROM rental r
        JOIN inventory i ON r.inventory_id = i.inventory_id
        JOIN film_category fc ON i.film_id = fc.film_id
        JOIN category c ON fc.category_id = c.category_id
        WHERE c.name = 'Thriller');
```

**A68. Subconsulta con ALL**
Muestra las películas cuya duración es mayor que la duración de todas las películas de categoría 'Action'.
*Fuente: Database Systems (Ramakrishnan)*

```sql
SELECT title
FROM film
WHERE length > ALL (
    SELECT f2.length
    FROM film f2
    JOIN film_category fc ON f2.film_id = fc.film_id
    JOIN category c ON fc.category_id = c.category_id
    WHERE c.name = 'Action'
);
```

**A69. Conteo correlacionado**
Para cada categoría, muestra su nombre y cuántas películas tiene con una duración superior al promedio global.
*Fuente: SQL Queries for Mere Mortals (Viescas)*

```sql
SELECT c.name, COUNT(fc.film_id)
FROM category c
JOIN film_category fc ON c.category_id = fc.category_id
JOIN film f ON fc.film_id = f.film_id
WHERE f.length > (SELECT AVG(length) FROM film)
GROUP BY c.category_id;
```

**A70. Ranking de ingresos mensuales**
Encuentra el mes que generó los mayores ingresos en toda la historia registrada.
*Fuente: Database System Concepts (Silberschatz)*

```sql
SELECT YEAR(payment_date), MONTH(payment_date), SUM(amount) AS total
FROM payment
GROUP BY YEAR(payment_date), MONTH(payment_date)
ORDER BY total DESC
LIMIT 1;
```

---

## Sección B — Ejercicios de parciales

Ejercicios provenientes de parciales de la cátedra (`07-ejercicios-parcial.sql`, `ejercicios parcial bd.sql`).

> Se omiten aquí dos ejercicios ya cubiertos en la Sección A: "ratings distintos" (→ [A2](#nivel-1-básico-a1a30)) y "recaudación por tienda por año y mes" (→ [A66](#nivel-3-avanzado-a51a70)).

### Nivel 1: Básico (B1–B6)

**B1. Listar clientes**
Mostrar el apellido y nombre de todos los clientes.

```sql
SELECT first_name, last_name FROM customer;
```

**B2. Clientes activos**
Mostrar el apellido y nombre de los clientes activos.

```sql
SELECT first_name, last_name FROM customer WHERE active = 1;
```

**B3. Contar activos**
Mostrar la cantidad de clientes activos.

```sql
SELECT COUNT(*) FROM customer WHERE active = 1;
```

**B4. Orden alfabético**
Mostrar la lista de clientes ordenada alfabéticamente.

```sql
SELECT first_name, last_name FROM customer ORDER BY first_name, last_name DESC;
```

**B5. Lenguajes**
Mostrar todos los lenguajes registrados.

```sql
SELECT * FROM language;
```

**B6. Último alquiler**
¿Cuál es la fecha del último alquiler registrado en la base de datos?

```sql
SELECT MAX(rental_date) FROM rental;
```

---

### Nivel 2: Intermedio (B7–B15)

**B7. Datos completos del cliente**
Mostrar los datos de los clientes incluyendo dirección, ciudad y país.

```sql
SELECT c.first_name, c.last_name, ad.address, ci.city, co.country
FROM customer c
LEFT JOIN address ad ON ad.address_id = c.address_id
LEFT JOIN city ci ON ad.city_id = ci.city_id
LEFT JOIN country co ON ci.country_id = co.country_id;
```

**B8. Filmes por actor**
Mostrar los filmes en los que participó un determinado `actor_id`.

```sql
SELECT f.title
FROM film_actor fi
JOIN film f ON f.film_id = fi.film_id
WHERE fi.actor_id = 2;
```

**B9. Rentas por cliente**
Mostrar la cantidad de alquileres que realizó cada cliente (`customer_id`).

```sql
SELECT customer_id, COUNT(rental_id) FROM rental GROUP BY customer_id;
```

**B10. Rentas entre fechas**
Mostrar todos los alquileres realizados entre dos fechas determinadas.

```sql
SELECT * FROM rental WHERE rental_date BETWEEN '2005-05-24' AND '2005-05-30';
```

**B11. Películas y cantidad de rentas**
Mostrar el nombre de la película y la cantidad de veces que fue alquilada.

```sql
SELECT f.title, COUNT(r.rental_id)
FROM rental r
JOIN inventory i ON i.inventory_id = r.inventory_id
JOIN film f ON f.film_id = i.film_id
GROUP BY f.film_id;
```

**B12. Ranking de alquileres**
Establecer un ranking de alquileres que muestre las películas más alquiladas.

```sql
SELECT f.title, COUNT(r.rental_id) AS cant
FROM rental r
JOIN inventory i ON i.inventory_id = r.inventory_id
JOIN film f ON f.film_id = i.film_id
GROUP BY f.film_id
ORDER BY cant DESC;
```

**B13. Copias por película**
¿Cuántos ejemplares hay de cada película?

```sql
SELECT f.title, COUNT(i.inventory_id)
FROM inventory i
JOIN film f ON i.film_id = f.film_id
GROUP BY f.film_id;
```

**B14. Personal con dirección**
Listá todos los empleados (`staff`) con su nombre, apellido, dirección completa y tienda.

```sql
SELECT st.first_name, st.last_name, ad.address, ci.city, co.country
FROM staff st
JOIN address ad ON st.address_id = ad.address_id
JOIN city ci ON ci.city_id = ad.city_id
JOIN country co ON co.country_id = ci.country_id;
```

**B15. Recaudación por tienda**
Para cada tienda, calculá el total recaudado por año y mes. → Ver [A66](#nivel-3-avanzado-a51a70), donde se comparan las dos formas de atribuir el pago a una tienda.

---

### Nivel 3: Avanzado (B16–B24)

**B16. Películas nunca alquiladas**
Listá todas las películas que nunca fueron alquiladas (no tienen registros en `inventory` o `rental`).

```sql
SELECT f.title
FROM film f
LEFT JOIN inventory i ON f.film_id = i.film_id
LEFT JOIN rental r ON r.inventory_id = i.inventory_id
WHERE r.rental_id IS NULL;
```

**B17. Comparación con 'Family'**
¿Cuáles son las categorías que se alquilaron más que la categoría 'Family'?

```sql
SELECT ca.name, COUNT(r.rental_id)
FROM rental r
JOIN inventory i ON i.inventory_id = r.inventory_id
JOIN film_category fc ON fc.film_id = i.film_id
JOIN category ca ON ca.category_id = fc.category_id
GROUP BY ca.name
HAVING COUNT(r.rental_id) > (
    SELECT COUNT(r2.rental_id)
    FROM rental r2
    JOIN inventory i2 ON i2.inventory_id = r2.inventory_id
    JOIN film_category fc2 ON fc2.film_id = i2.film_id
    JOIN category ca2 ON ca2.category_id = fc2.category_id
    WHERE ca2.name = 'Family'
);
```

**B18. Todas las categorías**
Mostrar el nombre de los clientes que realizaron alquileres de películas en TODAS las categorías.

```sql
SELECT c.first_name, c.last_name
FROM customer c
JOIN rental r ON r.customer_id = c.customer_id
JOIN inventory i ON i.inventory_id = r.inventory_id
JOIN film_category fc ON fc.film_id = i.film_id
GROUP BY c.customer_id
HAVING COUNT(DISTINCT fc.category_id) = (SELECT COUNT(*) FROM category);
```

**B19. Performance de actor**
Para cada actor, mostrá: apellido, cantidad de films que superaron la recaudación promedio, cantidad de categorías en las que trabajó y cantidad total de alquileres.

```sql
SELECT a.last_name,
  (SELECT COUNT(*) FROM (
      SELECT i2.film_id, SUM(p2.amount) AS tot
      FROM payment p2
      JOIN rental r2 ON p2.rental_id = r2.rental_id
      JOIN inventory i2 ON i2.inventory_id = r2.inventory_id
      JOIN film_actor fa2 ON fa2.film_id = i2.film_id
      WHERE fa2.actor_id = a.actor_id
      GROUP BY i2.film_id) res
   WHERE tot > (SELECT AVG(t) FROM (
      SELECT SUM(amount) AS t
      FROM payment p1
      JOIN rental r1 ON r1.rental_id = p1.rental_id
      JOIN inventory i1 ON r1.inventory_id = i1.inventory_id
      GROUP BY i1.film_id) tab)) AS superProm,
  (SELECT COUNT(DISTINCT category_id)
   FROM film_actor fa3
   JOIN film_category fc3 ON fa3.film_id = fc3.film_id
   WHERE fa3.actor_id = a.actor_id) AS cats,
  (SELECT COUNT(*)
   FROM rental r4
   JOIN inventory i4 ON r4.inventory_id = i4.inventory_id
   JOIN film_actor fa4 ON fa4.film_id = i4.film_id
   WHERE fa4.actor_id = a.actor_id) AS rents
FROM actor a;
```

**B20. Pagos pendientes**
Listá los clientes con alquileres sin `return_date` cuya fecha esperada de devolución ya pasó. Mostrar los días de atraso.

```sql
SELECT c.first_name, c.last_name, f.title,
       DATEDIFF(NOW(), r.rental_date) AS atraso
FROM rental r
JOIN inventory i ON i.inventory_id = r.inventory_id
JOIN film f ON f.film_id = i.film_id
JOIN customer c ON c.customer_id = r.customer_id
WHERE return_date IS NULL
  AND DATEDIFF(NOW(), r.rental_date) > f.rental_duration;
```

**B21. Máxima recaudación por categoría**
Seleccioná el film cuya recaudación es la máxima dentro de su categoría.

```sql
SELECT f.title, c.name, SUM(p.amount)
FROM film f
JOIN film_category fc ON fc.film_id = f.film_id
JOIN category c ON c.category_id = fc.category_id
JOIN inventory i ON i.film_id = f.film_id
JOIN rental r ON r.inventory_id = i.inventory_id
JOIN payment p ON p.rental_id = r.rental_id
GROUP BY c.name, f.film_id
HAVING SUM(p.amount) >= ALL (
    SELECT SUM(p1.amount)
    FROM category c1
    JOIN film_category fc1 ON fc1.category_id = c1.category_id
    JOIN inventory i1 ON i1.film_id = fc1.film_id
    JOIN rental r1 ON r1.inventory_id = i1.inventory_id
    JOIN payment p1 ON p1.rental_id = r1.rental_id
    WHERE c1.name = c.name
    GROUP BY fc1.film_id
);
```

**B22. Mes de mayor gasto**
Listado de clientes con su país, el mes en que más gastó, el monto de ese mes y la cantidad de meses con pagos.
*Fuente: `ejercicios parcial bd.sql`*

```sql
SELECT cu.last_name, cu.first_name,
  (SELECT cou.country
   FROM address ad
   JOIN city ci ON ci.city_id = ad.city_id
   JOIN country cou ON cou.country_id = ci.country_id
   WHERE cu.address_id = ad.address_id) AS pais,
  (SELECT MONTHNAME(p.payment_date)
   FROM payment p
   WHERE p.customer_id = cu.customer_id
   GROUP BY MONTHNAME(p.payment_date)
   ORDER BY SUM(p.amount) DESC LIMIT 1) AS mesMax,
  (SELECT SUM(p.amount)
   FROM payment p
   WHERE p.customer_id = cu.customer_id
   GROUP BY MONTHNAME(p.payment_date)
   ORDER BY SUM(p.amount) DESC LIMIT 1) AS montoMax,
  (SELECT COUNT(DISTINCT MONTH(payment_date))
   FROM payment
   WHERE customer_id = cu.customer_id) AS meses
FROM customer cu;
```

**B23. Actor y película taquillera**
Listar actores, monto total cobrado por sus films y el nombre de su película más taquillera.

```sql
SELECT a.first_name, a.last_name, SUM(p.amount) AS total,
  (SELECT f2.title
   FROM film f2
   JOIN inventory i2 ON f2.film_id = i2.film_id
   JOIN rental r2 ON i2.inventory_id = r2.inventory_id
   JOIN payment p2 ON r2.rental_id = p2.rental_id
   JOIN film_actor fa2 ON fa2.film_id = f2.film_id
   WHERE fa2.actor_id = a.actor_id
   GROUP BY f2.film_id
   ORDER BY SUM(p2.amount) DESC LIMIT 1) AS topFilm
FROM actor a
JOIN film_actor fa ON a.actor_id = fa.actor_id
JOIN inventory i ON fa.film_id = i.film_id
JOIN rental r ON i.inventory_id = r.inventory_id
JOIN payment p ON r.rental_id = p.rental_id
GROUP BY a.actor_id
ORDER BY total DESC;
```

**B24. Film y país**
Obtener un registro por cada film y país con la cantidad de alquileres, los no devueltos y las copias totales.

```sql
SELECT f.title, co.country, COUNT(r.rental_id) AS alq,
  (SELECT COUNT(*)
   FROM rental r1
   JOIN inventory i1 ON r1.inventory_id = i1.inventory_id
   JOIN customer c1 ON r1.customer_id = c1.customer_id
   JOIN address ad1 ON c1.address_id = ad1.address_id
   JOIN city ci1 ON ad1.city_id = ci1.city_id
   WHERE i1.film_id = f.film_id
     AND ci1.country_id = co.country_id
     AND r1.return_date IS NULL) AS noDev,
  (SELECT COUNT(*) FROM inventory WHERE film_id = f.film_id) AS copias
FROM film f
CROSS JOIN country co
JOIN inventory i ON i.film_id = f.film_id
JOIN rental r ON r.inventory_id = i.inventory_id
JOIN customer c ON r.customer_id = c.customer_id
JOIN address ad ON c.address_id = ad.address_id
JOIN city ci ON ad.city_id = ci.city_id
WHERE ci.country_id = co.country_id
GROUP BY f.film_id, co.country_id
HAVING (SELECT COUNT(*)
        FROM rental r2
        JOIN inventory i2 ON i2.inventory_id = r2.inventory_id
        WHERE i2.film_id = f.film_id) > 20
ORDER BY alq DESC;
```
