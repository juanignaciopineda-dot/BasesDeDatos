# Apéndice D · Glosario

Definiciones breves, con el término en inglés y la unidad donde se desarrolla. Sirve para repasar rápido o para entender un término de un libro en inglés.

| Término | Inglés | Definición | U. |
|---|---|---|---|
| ACID | ACID | Atomicidad, consistencia, aislamiento y durabilidad: las garantías de una transacción. | 1, 14 |
| Actualización perdida | Lost update | Una transacción sobrescribe el cambio de otra que no vio. | 15 |
| Agregación (función de) | Aggregate function | `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`: resumen un conjunto de valores. | 8 |
| Álgebra relacional | Relational algebra | Lenguaje procedural de operaciones sobre relaciones: σ, π, ⋈, ∪, −, ×, ÷. | 6 |
| Anomalía de actualización | Update anomaly | Problema de inserción, borrado o modificación causado por redundancia. | 5 |
| Árbol B+ | B+ tree | Índice en árbol balanceado, con los datos en las hojas enlazadas; cada nodo, salvo la raíz, está lleno al menos a la mitad. | 12 |
| Atributo | Attribute | Columna de una relación, con nombre y dominio. | 2 |
| Atributo primo | Prime attribute | El que forma parte de alguna clave candidata. | 2, 5 |
| BASE | BASE | *Basically available, soft state, eventually consistent*: alternativa relajada a ACID. | 17 |
| Bloqueo / cierre | Lock | Marca que una transacción pone sobre un ítem para controlar el acceso concurrente: compartido (S, RL) o exclusivo (X, WL). | 15 |
| Bloqueo de dos fases (2PL) | Two-phase locking | Protocolo: no se pide ningún cierre después de liberar alguno. Garantiza la serializabilidad. | 15 |
| Buffer | Buffer pool | Área de memoria con páginas del disco, administrada por el SGBD. | 11 |
| Cardinalidad (relacional) | Cardinality | Cantidad de tuplas de una relación. | 2 |
| Cardinalidad (DER) | Cardinality ratio / participation | Cantidad mínima y máxima de instancias vinculadas en una interrelación (1:1, 1:N, N:M). | 3 |
| Catálogo / diccionario de datos | Catalog / data dictionary | Metadatos del esquema: tablas, columnas, tipos, restricciones, permisos. | 7, 16 |
| Checkpoint | Checkpoint | Punto en el que se escriben en disco los buffers modificados, para acotar la recuperación. | 14 |
| Clave candidata | Candidate key | Superclave mínima. | 2, 4 |
| Clave foránea (FK) | Foreign key | Atributos cuyos valores deben existir como clave en otra relación. | 2 |
| Clave primaria (PK) | Primary key | Clave candidata elegida como identificador principal. | 2 |
| Clausura de atributos ($X^+$) | Attribute closure | Todo lo que un conjunto de atributos determina. | 4 |
| Colación | Collation | Reglas para comparar y ordenar cadenas (mayúsculas, acentos). | 7 |
| Concurrencia | Concurrency | Dos o más transacciones que acceden a ítems en común al mismo tiempo. | 15 |
| Conflicto | Conflict | Dos operaciones de transacciones distintas sobre el mismo ítem, con al menos una escritura. | 15 |
| Cursor | Cursor | Estructura que recorre fila por fila el resultado de una consulta dentro de un procedimiento. | 10 |
| DCL / DDL / DML / TCL | — | Sublenguajes de SQL: control de acceso, definición, manipulación y control de transacciones. | 1, 7 |
| Deadlock (bloqueo mutuo) | Deadlock | Transacciones que se esperan mutuamente en un ciclo. | 15 |
| Dependencia funcional | Functional dependency | $X \to Y$: si dos tuplas coinciden en $X$, coinciden en $Y$. | 4 |
| Dependencia multivaluada | Multivalued dependency | $X \twoheadrightarrow Y$: a cada $X$ le corresponde un conjunto de $Y$ independiente del resto. | 5 |
| Dependencia de junta | Join dependency | La relación es igual a la junta de ciertas proyecciones suyas. | 5 |
| Descomposición sin pérdida | Lossless-join decomposition | Partición de una relación que se puede reconstruir con juntas sin tuplas espurias. | 5 |
| Desnormalización | Denormalization | Violar a propósito una forma normal por rendimiento. | 5 |
| División (÷) | Division | Operación del álgebra para consultas "para todos". | 6 |
| Dominio | Domain | Conjunto de valores posibles de un atributo. | 2 |
| Embeber / referenciar | Embed / reference | En MongoDB: guardar los datos relacionados dentro del documento, o guardar su `_id`. | 17 |
| Entidad débil | Weak entity | Entidad que depende de otra para existir o para identificarse. | 3 |
| Esquema / instancia | Schema / instance | Estructura de la relación / su contenido en un momento dado. | 2 |
| Forma normal (1FN … 5FN, FNBC) | Normal form (1NF … 5NF, BCNF) | Condiciones que evitan ciertas redundancias y anomalías. | 5 |
| Grado | Degree / arity | Cantidad de atributos de una relación, o de entidades de una interrelación. | 2, 3 |
| Grafo de espera | Wait-for graph | Nodos = transacciones; arco Ti → Tj si Ti espera un cierre de Tj. Un ciclo es un deadlock. | 15 |
| Grafo de precedencia | Precedence graph | Nodos = transacciones; arco Ti → Tj si una operación de Ti está en conflicto con una posterior de Tj. Sin ciclos significa serializable. | 15 |
| Hashing extensible ("hash bitmap") | Extendible hashing | Índice hash con un directorio de $2^d$ entradas que se duplica cuando se llena una página con $d' = d$. | 12 |
| Heap (archivo) | Heap file | Archivo de registros sin orden. | 11 |
| Índice agrupado | Clustered index | El orden físico del archivo coincide con el del índice. | 12 |
| Índice denso / no denso | Dense / sparse index | Una entrada por valor / una entrada por página (requiere el archivo ordenado). | 12 |
| Integridad referencial | Referential integrity | Toda FK no nula apunta a una fila existente. | 2 |
| Junta (join) | Join | Combinación de tuplas de dos relaciones que cumplen una condición. | 6, 8 |
| Junta externa | Outer join | Junta que conserva las tuplas sin pareja, completando con `NULL`. | 6, 8 |
| Lectura no repetible | Unrepeatable read | Leer dos veces un ítem y obtener valores distintos por un cambio de otra transacción. | 15 |
| Lectura sucia | Dirty read | Leer un dato escrito por una transacción no confirmada. | 15 |
| Log | Log / journal | Registro secuencial de las operaciones, con los valores previos y posteriores. | 14 |
| MVCC | Multiversion concurrency control | Los lectores ven una instantánea; los escritores crean versiones nuevas. | 15 |
| Nivel de aislamiento | Isolation level | READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ, SERIALIZABLE. | 15 |
| Normalización | Normalization | Proceso de llevar los esquemas a formas normales mediante descomposiciones sin pérdida. | 5 |
| NULL | NULL | Marcador de ausencia de valor; introduce la lógica de tres valores. | 2, 8 |
| Optimizador | Query optimizer | Componente que elige el plan de ejecución de menor costo estimado. | 13 |
| Página / bloque | Page / block | Unidad de transferencia entre el disco y la memoria. | 11 |
| Plan de ejecución | Execution plan | Árbol de operadores físicos que implementa una consulta. | 13 |
| Planificación | Schedule | Orden intercalado de las operaciones de varias transacciones. | 15 |
| Predicado local | Local (selection) predicate | Condición sobre atributos de una sola tabla. | 13 |
| Predicado de junta | Join predicate | Condición que relaciona atributos de dos tablas. | 13 |
| Procedimiento almacenado | Stored procedure | Programa guardado en el servidor que se invoca con `CALL`. | 10 |
| Proyección (π) | Projection | Selecciona columnas. | 6 |
| Pseudoclave | Pseudokey | En el hashing extensible: la cadena de bits $h(K)$. | 12 |
| Recubrimiento minimal (DEPm) | Minimal (canonical) cover | Conjunto mínimo de DF equivalente al original. | 4 |
| Recovery manager | Recovery manager | Componente que garantiza la atomicidad y la durabilidad con el log. | 14 |
| Relación | Relation | Conjunto de tuplas sobre un esquema; una tabla. | 2 |
| RID | Record id | Dirección de un registro: (página, slot). | 11 |
| Selección (σ) | Selection | Selecciona filas que cumplen una condición. | 6 |
| Serializable | Serializable | Ejecución concurrente equivalente a alguna ejecución serial. | 15 |
| SGBD | DBMS | Sistema de gestión de bases de datos. | 1 |
| SQL injection | SQL injection | Ataque que inserta código SQL en datos concatenados a una consulta. | 9 |
| Subconsulta correlacionada | Correlated subquery | Subconsulta que referencia columnas de la consulta externa. | 8 |
| Superclave | Superkey | Conjunto de atributos que identifica unívocamente a las tuplas. | 2 |
| Transacción | Transaction | Unidad lógica de trabajo: se ejecuta toda o nada. | 1, 14 |
| Trigger (desencadenador) | Trigger | Programa que se ejecuta automáticamente ante INSERT, UPDATE o DELETE. | 10 |
| Tupla | Tuple | Fila de una relación. | 2 |
| Undo / Redo | Undo / Redo | Deshacer con los valores previos / rehacer con los valores posteriores del log. | 14 |
| Vista | View | Consulta guardada que se usa como tabla virtual. | 7, 9 |
| WAL | Write-ahead logging | Regla: el log se escribe en disco antes que la página de datos que describe. | 14 |
