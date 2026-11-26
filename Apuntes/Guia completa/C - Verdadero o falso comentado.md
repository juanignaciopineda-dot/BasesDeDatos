# Apéndice C · Verdadero o falso comentado

Esta es una recopilación de las afirmaciones V/F que aparecen en los parciales y en los pregunteros que circulan (`Cuestionarios/Pregunteros/`), ordenadas por tema y con la justificación.

- **✔ oficial:** la respuesta aparece así en la corrección de un parcial real.
- **⚠ ojo:** hay pregunteros que circulan con otra respuesta, o la afirmación es ambigua. Acá se explica la respuesta correcta según la teoría y las clases.

> En el parcial, los V/F tienen **penalidad del 50 %** si se contestan mal, y no restan si se dejan sin contestar. Ante una duda real, a veces conviene no contestar.

---

## C.1 Modelo relacional, DER y diseño

| Afirmación | | Por qué |
|---|---|---|
| En un DER, una interrelación uno a muchos surge del análisis del dominio del problema. | **V** ✔ oficial | Las cardinalidades se deducen del enunciado y de los supuestos. |
| En un DER, una interrelación 1:1 de tipo "es un" genera un campo en la tabla con **mayor** cantidad de registros, que es FK a la tabla con **menor** cantidad. | **F** ✔ oficial | Es al revés: la tabla con menos registros apunta a la de más. Ver unidad 3, regla 6. |
| Una interrelación muchos a muchos, al transformarse a tablas, genera un tercer esquema con claves foráneas a ambas entidades. | **V** ✔ oficial | |
| Una interrelación N:M indica que PUEDE haber muchos registros de una entidad vinculados con un solo registro de la otra, y viceversa. | **V** ✔ oficial | |
| Si una interrelación 1:N tiene un atributo, ese atributo se genera en la tabla del lado N. | **V** | Se "baja" al lado N junto con la FK. |
| El dominio de un atributo de una relación puede ser un conjunto finito. | **V** | Por ejemplo, `ENUM('M','F')`. |
| Un SGBD debe garantizar la calidad de los datos. | **F** | Garantiza la **integridad** (que se cumplan las restricciones), no que los datos sean ciertos. |
| Las restricciones de FK son parte de la definición de la estructura de la base de datos. | **V** | Se definen en el DDL y viven en el catálogo. |
| El operador de un JOIN siempre debe vincular tablas por una FK. | **F** ✔ oficial | Cualquier condición sirve. |

## C.2 Dependencias funcionales y normalización

| Afirmación | | Por qué |
|---|---|---|
| Una DF trivial es aquella que tiene del lado izquierdo una clave foránea. | **F** ✔ oficial | Trivial: el lado derecho está contenido en el izquierdo ($AB \to A$). |
| El cumplimiento de una FN por una relación es independiente del cumplimiento de las FN por otras relaciones de la misma base. | **V** ✔ oficial | La forma normal es propiedad de cada relación. |
| En `empleado(Legajo, Nombre, Apellido, Telefono)`, con varios teléfonos por empleado, la clave es Legajo. | **F** ✔ oficial | Legajo se repite: la clave sería {Legajo, Telefono}. Y viola el buen diseño (los teléfonos van aparte). |
| Las dependencias funcionales son un caso especial de las multivaluadas. | **V** | Toda DF $X \to Y$ implica $X \twoheadrightarrow Y$. |
| En el análisis de las formas normales, cada relación se analiza de manera independiente. | **V** | |
| Si en una relación hay más de una clave candidata, hay que elegir una como primaria y las otras son alternativas. | **V** | |
| Las claves se deducen a partir de las dependencias funcionales. | **V** | Con la clausura $X^+$ (unidad 4). |
| Para que un esquema esté en 3FN no debe existir una DF no trivial cuyo determinante no sea superclave, salvo que el determinado sea primo. | **V** | Es la definición formal de 3FN. |

## C.3 SQL: DDL y DML

| Afirmación | | Por qué |
|---|---|---|
| Un DDL provee un lenguaje para la formulación de consultas, entre otras cosas. | **F** ✔ oficial | Las consultas son DML. |
| Un DDL provee un lenguaje para crear un nuevo schema, entre otras cosas. | **V** | |
| DML permite formular consultas sobre los datos. | **V** | |
| En MySQL, al definir una tabla se puede elegir entre varias colaciones. | **V** | Por tabla y por columna. |
| Se puede formular una instrucción SELECT que no tenga la cláusula FROM. | **V** ✔ oficial | `SELECT 1 + 1;` |
| Un SELECT no siempre devuelve una tabla: puede devolver un escalar. | **F** | Siempre devuelve una tabla (de 1×1, en ese caso). |
| `SELECT * FROM tabla1, tabla2` genera una tabla con todos los atributos de ambas y las tuplas del producto cartesiano. | **V** ✔ oficial | |
| La cláusula GROUP BY solo se puede aplicar si hay funciones de agregación en el SELECT. | **F** ✔ oficial | |
| GROUP BY es obligatorio en toda consulta que use MAX, MIN, AVG, etc. | **F** ✔ oficial | Sin GROUP BY, toda la tabla es un grupo. |
| En el GROUP BY no se pueden poner llamadas a funciones, solo atributos. | **F** ✔ oficial | `GROUP BY YEAR(fecha)` es válido. |
| En el GROUP BY se pueden poner llamadas a funciones tanto como atributos simples. | **V** ✔ oficial | |
| Con GROUP BY, en el SELECT solo puede haber columnas del agrupamiento, dependientes funcionalmente de ellas o funciones de agregación. | **V** ✔ oficial | Regla `ONLY_FULL_GROUP_BY`. |
| Con GROUP BY puedo usar en el SELECT cualquier atributo, independientemente del agrupamiento. | **F** ✔ oficial | |
| La cláusula HAVING solo se puede aplicar si existe la cláusula GROUP BY. | **F** ✔ oficial | |
| HAVING es un filtro sobre el resultado de FROM, WHERE y GROUP BY. | **V** | |
| Toda condición que funciona en un HAVING funciona también en un WHERE. | **F** | En el WHERE no hay agregaciones. |
| Toda condición que funciona en un WHERE funciona también en un HAVING. | **F** ✔ oficial | En el HAVING, las columnas que no están en el GROUP BY deben ir agregadas. |
| El LEFT JOIN produce siempre filas con campos NULL. | **F** | Solo si hay filas sin pareja. |
| El LEFT JOIN produce siempre la misma cantidad de registros que la tabla izquierda. | **F** ✔ oficial | Puede producir más (varias parejas por fila). |
| El operador de un join puede ser cualquier expresión lógica válida. | **V** | |
| Una subconsulta interna puede hacer referencia a tablas de la consulta externa. | **V** | Subconsulta correlacionada. |
| Solo se pueden usar subconsultas en el WHERE cuando no están afectadas por un join. | **F** | |
| Utilizar LIMIT 1 es una práctica recomendada para optimizar consultas cuando se necesita obtener el mayor. | **V** ✔ oficial | ⚠ Con empates devuelve uno solo. Si el enunciado pide "el o los", hay que comparar contra el MAX. |
| Con LIMIT en una consulta con varios JOIN, el límite se aplica a cada tabla por separado y no al resultado final. | **F** ✔ oficial | Se aplica al resultado final. |
| Con LIMIT en una consulta con varios JOIN, el límite se aplica al conjunto de resultados final (después de cruzar las tablas). | **V** ✔ oficial | |

## C.4 Seguridad y programación

| Afirmación | | Por qué |
|---|---|---|
| A los usuarios se les deben otorgar los mínimos privilegios necesarios para sus tareas. | **V** | Principio de mínimo privilegio. |
| El SQL injection se mitiga usando consultas parametrizadas desde las aplicaciones cliente. | **V** | |
| El SQL injection afecta a las consultas construidas dinámicamente con datos ingresados por el usuario. | **V** | |
| Las reglas de negocio no se pueden modelar con stored procedures. | **F** | |
| Usar stored procedures ayuda a mejorar la seguridad de la base. | **V** | Se otorga `EXECUTE` y no acceso directo a las tablas; evita la concatenación. |
| Al igual que NEW se puede alterar con SET en los triggers BEFORE, OLD permite modificar sus valores en un UPDATE o DELETE. | **F** ✔ oficial | `OLD` es de solo lectura. |
| Los triggers en MySQL pueden ejecutarse manualmente con `CALL nombre_trigger`. | **F** ✔ oficial | Se disparan solos ante INSERT, UPDATE o DELETE. `CALL` es para procedimientos. |

## C.5 Índices

| Afirmación | | Por qué |
|---|---|---|
| Un índice denso exige que los registros de la tabla apuntada estén ordenados. | **F** | Tiene una entrada por valor: no necesita orden. |
| Un índice no denso exige que las claves del archivo destino estén ordenadas. | **V** | |
| Se puede usar un índice no denso que indexe a uno denso que a su vez indexa a un heap. | **V** | El índice denso está ordenado. |
| Un índice árbol B+ siempre está equilibrado. | **V** ✔ oficial | |
| Todas las hojas de un índice árbol B+ tienen la misma profundidad. | **V** ✔ oficial | |
| En un B+, la cantidad de accesos para encontrar una clave es siempre la misma. | **V** | Consecuencia del balanceo. |
| En un árbol B+ no hay nodos no raíz con menos de n/2 entradas. | **V** ✔ oficial | |
| En un índice árbol B+ los nodos pueden tener cualquier cantidad de posiciones ocupadas. | **F** ✔ oficial | Entre $n/2$ y $n$. |
| Un índice tipo árbol B+ utiliza una función hash para almacenar las claves. | **F** ✔ oficial | Eso es un índice hash. |
| Los B-Tree son óptimos en consultas del tipo `WHERE monto > ...`. | **V** ✔ oficial | |
| Un árbol B+ es equilibrado. | **V** ✔ oficial | |
| Los índices HASH son óptimos en consultas del tipo `WHERE atributo = ...`. | **V** ✔ oficial | |
| Los índices HASH son óptimos en consultas del tipo `WHERE atributo > ...`. | **F** ✔ oficial | |
| En un índice hash bitmap la pseudoclave es un número binario. | **V** | |
| En un índice hash bitmap la función hash genera un número binario a partir de la clave. | **V** ✔ oficial | |
| Un índice hash bitmap aumenta la profundidad d del directorio cuando se completa cualquier frame. | **F** ✔ oficial | Solo si el frame tiene $d' = d$. |
| Un índice hash bitmap aumenta la profundidad d del directorio cuando se completa un frame de profundidad d' igual a d. | **V** ✔ oficial | ⚠ Hay un preguntero que la da como falsa: está mal. |
| Un índice hash bitmap utiliza buckets cuando se completa cualquier frame. | **F** | Divide la página; no encadena. |
| Un índice hash bitmap, cuando completa una página, debe usar buckets como listas enlazadas. | **F** | ⚠ Un preguntero dice V. Las listas enlazadas (baldes) son del hashing **estático**; el extensible divide la página. |
| La profundidad de un índice bitmap establece la cantidad máxima de claves que puede tener la tabla sin regenerarse. | **F** | ⚠ Un preguntero dice V. El directorio crece dinámicamente (se duplica): no hay que "regenerar" nada. |
| En un índice HASH se debe garantizar que las claves generadas por la función de hashing no se repitan. | **F** | ⚠ Un preguntero dice V. Las colisiones son inevitables; la estructura las maneja (varias claves por página o balde). Una buena función las **minimiza**. |
| No se puede crear un índice por más de un atributo. | **F** | Índices compuestos. |
| El uso de índices no genera costo adicional: solo mejora el tiempo de respuesta. | **F** | Espacio y escrituras más lentas. |
| El mantenimiento de un índice tiene un costo inicial al ser creado y ninguno en las operaciones sobre la base. | **F** ✔ oficial | Cada INSERT, UPDATE o DELETE también actualiza el índice. |
| Es importante crear la mayor cantidad de índices posible para mejorar el rendimiento, ya que no tienen costo. | **F** ✔ oficial | |
| La elección de usar o no un índice es independiente del estado de los datos. | **F** | Depende de la selectividad y del orden (un índice no denso exige archivo ordenado). |

## C.6 Optimización de consultas

| Afirmación | | Por qué |
|---|---|---|
| Un predicado local es una expresión lógica que filtra las tuplas de solo una tabla de las que participan de la consulta. | **V** | |
| Un predicado local es una expresión lógica que filtra las tuplas que resultan de un join. | **F** | Eso es un predicado de junta. |
| Los predicados de junta filtran las tuplas que resultan del producto cartesiano de dos tablas. | **V** | |
| Los predicados de junta solo pueden tener un operador de igualdad. | **F** | |
| En una ejecución optimizada los predicados locales se ejecutan primero. | **V** | |
| La optimización intenta ejecutar primero los predicados de junta y después los locales. | **F** | Al revés: las juntas son lo más caro, conviene achicar antes. |
| costo(A ⋈ B) = costo(B ⋈ A). | **F** | Los algoritmos no son simétricos. |
| El optimizador estima los costos de los planes y usa el de mínimo costo. | **V** | |

## C.7 Transacciones y recuperación

| Afirmación | | Por qué |
|---|---|---|
| Las transacciones son lógicamente atómicas. | **V** ✔ oficial | |
| Las transacciones solo pueden actuar sobre una tabla. | **F** | |
| En una transacción que ya ejecutó el COMMIT puedo continuar ejecutando comandos. | **F** ✔ oficial | El COMMIT la termina: los comandos siguientes forman otra transacción. |
| Una transacción es un conjunto de operaciones que obligatoriamente actúan sobre un mismo ítem. | **F** | |
| Una transacción puede encapsular una sola operación. | **V** | Con `autocommit`, cada sentencia es una transacción. |
| No puede existir una transacción que encapsule una sola operación. | **F** | ⚠ Un preguntero la da como verdadera, en contradicción con la anterior. |
| Toda operación sobre la BD es parte de una transacción. | **V** | |
| Una transacción puede quedar grabada a medias si se respetan las FK. | **F** | Atomicidad. |
| No se puede hacer un ROLLBACK de una transacción que ya ejecutó el COMMIT. | **V** ✔ oficial | |
| Si en algún momento de la transacción ocurre un ROLLBACK, la base queda inconsistente. | **F** ✔ oficial | Vuelve al estado previo, que es consistente. |
| El recovery manager asegura que todas las transacciones queden grabadas y completamente ejecutadas. | **F** | Solo las confirmadas. |
| El recovery manager vuelve la base al estado del último checkpoint. | **F** | ⚠ Un preguntero dice V. El checkpoint es el **punto de partida** del análisis; el resultado incluye todo lo confirmado hasta la falla. |
| La recuperación necesita solo de los datos del log para reconstruir un estado consistente. | **V** | Ante fallas del sistema (con la base en disco). Ante fallas del medio, además un backup. |
| El comienzo y el fin de una transacción los determina el cliente de la base según el dominio del problema. | **F** según los pregunteros | ⚠ **Discutida.** En la práctica, la aplicación delimita las transacciones con `START TRANSACTION` y `COMMIT` según la lógica del negocio, lo que la haría verdadera. Los pregunteros la marcan F, quizás porque con `autocommit` el motor define una transacción por sentencia. Si aparece, conviene preguntar o no contestar. |

## C.8 Concurrencia

| Afirmación | | Por qué |
|---|---|---|
| La concurrencia se produce cada vez que dos usuarios acceden simultáneamente a la base. | **F** | A un mismo **dato**. |
| Si dos o más transacciones acceden a un mismo ítem simultáneamente, se dice que son concurrentes. | **V** ✔ oficial | |
| Una ejecución es "serializable" si ejecuta las transacciones una después de la otra, no entrelazadas. | **F** | |
| Una ejecución concurrente es serializable si produce el mismo resultado (estado y salidas) que una ejecución serial. | **V** | |
| Una ejecución serializada entrelazada da el mismo resultado que si se ejecutaran de manera no entrelazada. | **V** ✔ oficial | |
| Toda ejecución de transacciones puede ser serializada. | **F** | Hay planificaciones con ciclos en el grafo de precedencia. |
| El supuesto de correctitud exige ejecutar las transacciones solo de modo serial. | **F** | Basta con que sea equivalente a una serial. |
| Hay conflicto cuando una transacción pide un bloqueo que otra tiene y uno de los dos es de escritura. | **V** | |
| Un conflicto se produce siempre que una transacción quiere acceder a un dato que otra tiene bloqueado. | **F** | Lectura con lectura no es conflicto. |
| No hay conflicto cuando una quiere cierre de escritura y otra tiene uno de lectura. | **F** | |
| Hay conflicto cuando una quiere cierre de lectura y otra tiene uno de escritura. | **V** | |
| Los locks se usan para lograr la serialización de transacciones concurrentes. | **V** | |
| El cierre (bloqueo) de dos fases garantiza la serialización. | **V** | |
| Resolver la concurrencia por el método de dos fases puede derivar en un deadlock. | **V** | ⚠ El preguntero "Teórico 2.º parcial" la da como F ("el método de dos fases garantiza que no ocurra deadlock"). **Está mal**: el 2PL hace esperar, y dos transacciones pueden esperarse mutuamente. Por eso la cátedra explica a continuación la detección (grafo de espera) y la prevención (espera-muere, mata-espera). |
| El manejo de la concurrencia no debe permitir que una transacción acceda a datos que necesite hasta que las otras que los usan hayan finalizado. | **V** | Con el matiz: solo si los cierres están **en conflicto**. Dos lecturas pueden convivir. |

## C.9 NoSQL

| Afirmación | | Por qué |
|---|---|---|
| No se pueden usar schemas en MongoDB. | **F** | `$jsonSchema` o validación en la aplicación. |
| MongoDB admite transacciones ACID. | **V** | |
| Con una relación 1:N con N muy grande, conviene modelarla como colección separada. | **V** | Referencia al padre. |
| El diseño NoSQL está orientado al control de la integridad. | **F** | A la aplicación y la performance. |

---

## C.10 Preguntas de desarrollo que se repiten

<details>
<summary>Explique con sus palabras cómo funciona el mecanismo de cierre de dos fases y por qué.</summary>

Cada transacción pide cierres de lectura (compartidos) o de escritura (exclusivos) sobre los ítems antes de usarlos. El protocolo prohíbe pedir un cierre nuevo después de haber liberado alguno, así que hay una fase de **crecimiento** y otra de **reducción**. Garantiza que cualquier ejecución sea **serializable**: equivale a la ejecución serial ordenada por el momento en que cada transacción tiene todos sus cierres. **No** evita los deadlocks. En la práctica se usa la versión **estricta**, que mantiene los cierres exclusivos hasta el commit para evitar lecturas sucias y abortos en cascada.
</details>

<details>
<summary>Explique el algoritmo undo-redo.</summary>

Ante una falla, se toma el último checkpoint. La lista UNDO arranca con las transacciones activas en el checkpoint y la REDO, vacía. Se recorre el log hacia adelante: cada `begin` agrega a UNDO y cada `commit` mueve de UNDO a REDO. Al final, se recorre el log hacia atrás deshaciendo (con los valores previos) las de UNDO, y hacia adelante rehaciendo (con los valores posteriores) las de REDO. Así la base queda con todo lo confirmado (durabilidad) y nada de lo no confirmado (atomicidad). Requiere las reglas WAL y FLC.
</details>

<details>
<summary>¿Qué es un índice hash extensible y cuándo crece su directorio?</summary>

Es un índice hash dinámico con un directorio de $2^d$ entradas, que se direccionan con los primeros $d$ bits de la pseudoclave binaria $h(K)$, y páginas hoja con profundidad local $d' \leq d$. Cuando una página se llena, se divide en dos según un bit más. Si su $d'$ era menor que $d$, solo se redirigen entradas del directorio. Si era **igual** a $d$, primero se **duplica** el directorio ($d + 1$). No usa cadenas de desborde, y una búsqueda cuesta como mucho 2 accesos.
</details>
