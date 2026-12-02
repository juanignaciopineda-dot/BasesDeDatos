
# Introducción
**Sistemas de Gestión de Bases de Datos, FCEFyN (UNC)**

Esta guía desarrolla punto por punto el programa de la materia. Parte de las clases de la cátedra (Ing. Aldo Algorry, Ing. Danilo Páez, Lic. Martín Bustos Menas) y las completa con la bibliografía clásica de bases de datos. No da nada por sabido: cada concepto se define antes de usarlo, cada algoritmo trae pseudocódigo y cada tema cierra con trampas de examen y preguntas de autoevaluación.

> Es un complemento de tu apunte a mano ([BASES DE DATOS.md](BASES%20DE%20DATOS.md)), no un reemplazo. Conviene usar el apunte para repasar rápido y esta guía para entender a fondo.

---

## Cómo está organizada

| Unidad | Tema | Clase de la cátedra | Parcial |
|---|---|---|---|
| 1 | Introducción a las bases de datos | Clase 1 | 1.º |
| 2 | Modelo relacional | Clase 1 | 1.º |
| 3 | Modelo Entidad-Interrelación (DER) | Clase 2 | 1.º |
| 4 | Dependencias funcionales y claves | Clases 1 y 3 | 1.º |
| 5 | Normalización | Clase 3 | 1.º |
| 6 | Álgebra y cálculo relacional | Clase 5 | 1.º |
| 7 | SQL como DDL | Clase 4 | 1.º |
| 8 | SQL como DML (consultas) | Clase 7 | 2.º |
| 9 | Seguridad | Clase 6 | 2.º |
| 10 | Programación en SQL: procedimientos y triggers | Clase 11 | 2.º |
| 11 | Almacenamiento y estructura física | Clase 9 | 2.º |
| 12 | Índices | Clase 9 | 2.º |
| 13 | Procesamiento y optimización de consultas | Clase 8 | 2.º |
| 14 | Transacciones y recuperación | Clase 10 | 2.º |
| 15 | Control de concurrencia | Clase 10 | 2.º |
| 16 | Documentación de bases de datos | Clase de documentación | TP |
| 17 | NoSQL y MongoDB | Clases de MongoDB | 2.º / final |

**Apéndices**

| | Tema | Para qué sirve |
|---|---|---|
| A | La base de datos Sakila | Esquema, claves y trampas de la base sobre la que se toman los parciales |
| B | Consultas tipo parcial resueltas | Método para encarar la consulta del parcial y enunciados reales resueltos |
| C | Verdadero o falso comentado | Las afirmaciones que más se toman, con la respuesta correcta y el porqué |
| D | Glosario | Definiciones cortas, con el término en inglés |

> La numeración de las unidades sigue el orden lógico de los temas, no el de las clases. SQL DML se ve en la clase 7, de la que no hay diapositivas en el repo. La unidad 8 la reconstruye a partir de los ejercicios y parciales.

---

## Convenciones de notación

| Símbolo | Significado |
|---|---|
| $R(A, B, C)$ | Esquema de relación $R$ con atributos $A$, $B$, $C$ |
| $r$, $r(R)$ | Instancia (los datos concretos) de la relación $R$ |
| $t[X]$ | Valores de la tupla $t$ en los atributos del conjunto $X$ |
| $X \to Y$ | $X$ determina funcionalmente a $Y$ |
| $X \twoheadrightarrow Y$ | $X$ multidetermina a $Y$ (dependencia multivaluada) |
| $F^+$, $X^+$ | Clausura de un conjunto de dependencias, clausura de un conjunto de atributos |
| $\pi$, $\sigma$, $\bowtie$, $\times$ | Proyección, selección, junta, producto cartesiano |
| PK, FK | Clave primaria (*primary key*), clave foránea (*foreign key*) |
| $b_R$, $n_R$ | Cantidad de bloques (páginas) y de tuplas de la relación $R$ |
| `R(A)`, `W(A)` | La transacción lee o escribe el ítem A |
| `S(A)`, `X(A)` | Cierre (*lock*) compartido o exclusivo sobre A. La cátedra los llama RL y WL |

Atributos subrayados = clave primaria. En texto plano se marcan con **negrita**: `Empleado(`**`legajo`**`, nombre)`.

Los diagramas están en [Mermaid](https://mermaid.js.org/), que GitHub, Obsidian y VS Code (con extensión) dibujan solos. Las fórmulas están en LaTeX entre `$...$`.

---

## Bibliografía

### Libros base

Los números de capítulo corresponden a la edición indicada; en otras ediciones cambian, pero los títulos se mantienen parecidos.

1. **Ramakrishnan, R. y Gehrke, J.** *Sistemas de gestión de bases de datos*, 3.ª ed. McGraw-Hill, 2007. Original: *Database Management Systems*, 3rd ed., 2003.
   Es el libro que más se parece al enfoque de la cátedra: el nombre de la materia, la arquitectura del buffer, la notación `R(A), W(A)` de las anomalías y el hashing extensible salen de acá.
2. **Silberschatz, A., Korth, H. F. y Sudarshan, S.** *Fundamentos de bases de datos*, 6.ª ed. McGraw-Hill, 2014. Original: *Database System Concepts*, 6th ed., 2010.
   Muy claro para el modelo relacional, SQL, índices, procesamiento de consultas y transacciones.
3. **Elmasri, R. y Navathe, S. B.** *Fundamentos de sistemas de bases de datos*, 5.ª ed. Pearson / Addison-Wesley, 2007. Original: *Fundamentals of Database Systems*.
   El más completo para el modelo ER, el pasaje a tablas y la normalización con algoritmos.
4. **Date, C. J.** *Introducción a los sistemas de bases de datos*, 7.ª ed. Pearson / Prentice Hall, 2001.
   La referencia para la teoría relacional "pura": dominios, integridad, dependencias y formas normales superiores.
5. **De Miguel, A., Piattini, M. y Marcos, E.** *Diseño de bases de datos relacionales*. Ra-Ma, 1999.
   Escuela española de diseño: de acá vienen términos que usa la cátedra, como "interrelación", "dependencia jerárquica" y "recubrimiento minimal".
6. **De Miguel, A., Martínez, P., Castro, E., Cavero, J. M., Cuadra, D., Iglesias, A. y Nieto, C.** *Diseño de bases de datos: problemas resueltos*. Ra-Ma, 2001.
   Más de 50 problemas de modelado E/R y normalización con la solución comentada. Está en `Bibliografia/04 - Libros/` (solo en tu disco).

### Complementarios

7. **Garcia-Molina, H., Ullman, J. D. y Widom, J.** *Database Systems: The Complete Book*, 2nd ed. Pearson, 2008. Muy bueno para implementación: archivos, índices, ejecución de consultas y recuperación.
8. **Sadalage, P. J. y Fowler, M.** *NoSQL Distilled*. Addison-Wesley, 2012. Introducción corta y clara a NoSQL: modelos de agregados, consistencia, CAP.
9. **Bradshaw, S., Brazil, E. y Chodorow, K.** *MongoDB: The Definitive Guide*, 3rd ed. O'Reilly, 2019.
10. **Kleppmann, M.** *Designing Data-Intensive Applications*. O'Reilly, 2017. Capítulos de modelos de datos, almacenamiento, transacciones y niveles de aislamiento.

### Documentación oficial

- **MySQL 8.0 Reference Manual**: <https://dev.mysql.com/doc/refman/8.0/en/>. Es la única referencia permitida durante los parciales, así que conviene saber navegarla.
- **MongoDB Manual**: <https://www.mongodb.com/docs/manual/>.
- **Base de ejemplo Sakila**: <https://dev.mysql.com/doc/sakila/en/>.

### Artículos originales (para quien quiera ir a la fuente)

- Codd, E. F. (1970). "A Relational Model of Data for Large Shared Data Banks". *Communications of the ACM*, 13(6). El nacimiento del modelo relacional.
- Chen, P. P. (1976). "The Entity-Relationship Model: Toward a Unified View of Data". *ACM TODS*, 1(1).
- Bayer, R. y McCreight, E. (1972). "Organization and Maintenance of Large Ordered Indexes". *Acta Informatica*, 1. Árboles B.
- Fagin, R., Nievergelt, J., Pippenger, N. y Strong, H. R. (1979). "Extendible Hashing: A Fast Access Method for Dynamic Files". *ACM TODS*, 4(3).
- Eswaran, K. P., Gray, J. N., Lorie, R. A. y Traiger, I. L. (1976). "The Notions of Consistency and Predicate Locks in a Database System". *Communications of the ACM*, 19(11). Bloqueo en dos fases.
- Selinger, P. G. et al. (1979). "Access Path Selection in a Relational Database Management System". *SIGMOD*. El optimizador de System R.
- Mohan, C. et al. (1992). "ARIES: A Transaction Recovery Method...". *ACM TODS*, 17(1).
- Berenson, H. et al. (1995). "A Critique of ANSI SQL Isolation Levels". *SIGMOD*.

### Qué leer para cada unidad

| Unidad | Ramakrishnan (3.ª) | Silberschatz (6.ª) | Elmasri (5.ª) |
|---|---|---|---|
| 1. Introducción | cap. 1 | cap. 1 | caps. 1 y 2 |
| 2. Modelo relacional | cap. 3 | cap. 2 | cap. 5 |
| 3. Modelo ER | cap. 2 | cap. 7 | caps. 3, 4 y 7 |
| 4–5. Dependencias y normalización | cap. 19 | cap. 8 | caps. 10 y 11 |
| 6. Álgebra y cálculo | cap. 4 | cap. 6 | cap. 6 |
| 7–8. SQL | cap. 5 | caps. 3 y 4 | caps. 8 y 9 |
| 9. Seguridad | cap. 21 | secc. 4.6 y 9.7 | cap. 23 |
| 10. Programación en SQL | cap. 6 | cap. 5 | cap. 9 |
| 11. Almacenamiento | caps. 8 y 9 | cap. 10 | cap. 13 |
| 12. Índices | caps. 10 y 11 | cap. 11 | caps. 13 y 14 |
| 13. Optimización | caps. 12 a 15 | caps. 12 y 13 | cap. 15 |
| 14. Recuperación | caps. 16 y 18 | caps. 14 y 16 | caps. 17 y 19 |
| 15. Concurrencia | caps. 16 y 17 | cap. 15 | cap. 18 |
| 17. NoSQL | — | — | — (ver Sadalage y Fowler, y el manual de MongoDB) |

---

# Unidad 1 · Introducción a las bases de datos

> **Clase de la cátedra:** Clase 1 (Algorry).
> **Lecturas:** Silberschatz cap. 1 · Ramakrishnan cap. 1 · Elmasri caps. 1 y 2.

**Objetivos de la unidad**

- Distinguir dato, información, base de datos y sistema de gestión de bases de datos (SGBD).
- Entender qué problemas resuelve un SGBD frente a guardar datos en archivos sueltos.
- Conocer las funciones, los lenguajes y los usuarios de un SGBD.
- Ubicar la arquitectura en tres niveles y la idea de independencia de datos.
- Comparar los paradigmas de bases de datos: relacional, clave-valor, columnar, documental y de grafos.

---

## 1.1 Definiciones básicas

**Dato.** Según la cátedra, es "cualquier representación atómica (numérica, fecha, texto, etc.) de algo que posea un significado susceptible de ser almacenado y analizado". El número `528` es un dato.

**Información.** Es el dato interpretado en un contexto. "El vuelo 528 sale a las 10:30" es información: el dato `528` adquiere significado porque sabemos que es un número de vuelo.

**Base de datos (BD).** "Conjunto de información organizado de tal manera que facilite su actualización y consulta". Tres rasgos la distinguen de una simple pila de datos:

1. Los datos están **relacionados** entre sí: un alquiler se vincula con un cliente y con una película.
2. Representan una porción del mundo real, llamada **dominio del problema** o *minimundo*.
3. Se construyen con un **propósito**: hay usuarios y aplicaciones que los van a usar.

**Sistema de Gestión de Bases de Datos (SGBD, en inglés DBMS).** "Es el sistema que realiza las tareas de persistencia, consulta y actualización de los datos de una Base de Datos". Es el software (MySQL, PostgreSQL, Oracle, SQL Server, MongoDB) que se interpone entre las aplicaciones y los archivos del disco.

**Sistema de base de datos.** Es el conjunto formado por la base de datos, el SGBD y las aplicaciones que la usan.

```mermaid
flowchart LR
    U1["Usuarios finales"] --> APP["Aplicaciones"]
    U2["Programadores"] --> APP
    APP -->|"consultas SQL"| SGBD["SGBD"]
    DBA["Administrador (DBA)"] -->|"DDL, DCL"| SGBD
    SGBD --> CAT[("Catálogo / diccionario de datos")]
    SGBD --> BD[("Datos almacenados")]
```

---

## 1.2 ¿Por qué no alcanza con archivos?

Antes de los SGBD, cada aplicación guardaba sus datos en sus propios archivos. Imaginemos una facultad donde la oficina de alumnos y la de biblioteca tienen cada una su archivo con los datos de los estudiantes. Aparecen estos problemas (Silberschatz, secc. 1.2):

| Problema | Ejemplo |
|---|---|
| **Redundancia** | El domicilio de cada alumno está copiado en los dos archivos. |
| **Inconsistencia** | El alumno se muda, alumnos actualiza el domicilio y biblioteca no: ahora hay dos verdades. |
| **Dificultad de acceso** | Para listar "alumnos con libros vencidos y más de 3 materias aprobadas" hay que escribir un programa nuevo. |
| **Aislamiento de datos** | Los datos están en formatos distintos y en archivos distintos, difíciles de cruzar. |
| **Integridad** | La regla "un alumno no puede tener más de 5 libros" queda escondida en el código de cada programa. Si un programa la olvida, se viola. |
| **Atomicidad** | Una transferencia descuenta de una cuenta, se corta la luz y nunca acredita en la otra. |
| **Acceso concurrente** | Dos cajeros leen el saldo 100 al mismo tiempo, cada uno descuenta 10 y graban 90: se perdió una operación. |
| **Seguridad** | Es difícil que cada usuario vea solo lo que le corresponde. |

El SGBD resuelve todos estos problemas en un único lugar, y por eso existe.

---

## 1.3 Funciones de un SGBD (relacional)

Es la lista de la cátedra, con lo que significa cada punto y en qué unidad se estudia:

| Función | Qué significa | Unidad |
|---|---|---|
| Permitir la **definición** de los datos (DDL) | Crear tablas, tipos, restricciones e índices. | 7 |
| Permitir la **manipulación** de los datos (DML) | Consultar, insertar, modificar y borrar. | 8 |
| Configurar la **seguridad** y el monitoreo (DCL) | Usuarios, permisos y auditoría. | 9 |
| Asegurar la **integridad** de los datos | Hacer cumplir claves, claves foráneas, dominios y reglas. | 2 y 7 |
| Permitir la **recuperación** y administrar la **concurrencia** | Volver a un estado consistente tras una falla y evitar que las transacciones simultáneas se pisen. | 14 y 15 |
| Proveer un **diccionario de datos** | Guardar los metadatos: qué tablas hay, con qué columnas, tipos y permisos. | 7 y 16 |
| **Eficiencia** | Responder rápido aunque haya millones de filas, con índices y optimizador. | 11 a 13 |
| **Ocultar la implementación física** | El usuario pide "qué" datos quiere, no "cómo" encontrarlos en el disco. | 1.5 |

### Lenguajes del SGBD

SQL agrupa varios sublenguajes:

- **DDL** (*Data Definition Language*): `CREATE`, `ALTER`, `DROP`. Define la estructura.
- **DML** (*Data Manipulation Language*): `SELECT`, `INSERT`, `UPDATE`, `DELETE`. Trabaja sobre los datos.
- **DCL** (*Data Control Language*): `GRANT`, `REVOKE`. Controla los permisos.
- **TCL** (*Transaction Control Language*): `START TRANSACTION`, `COMMIT`, `ROLLBACK`. Controla las transacciones.

> **Trampa de examen:** "Un DDL provee un lenguaje para la formulación de consultas" es **falso**. Las consultas son DML. El DDL define esquemas, tablas, atributos, restricciones, etc.

### Operaciones básicas sobre los datos

Todo lo que se hace con datos cae en cuatro operaciones, conocidas en inglés como **CRUD**:

| Operación | En inglés | SQL | MongoDB |
|---|---|---|---|
| Creación o inserción | Create | `INSERT` | `insertOne` / `insertMany` |
| Recuperación (consulta) | Read | `SELECT` | `find` |
| Actualización | Update | `UPDATE` | `updateOne` / `updateMany` |
| Eliminación | Delete | `DELETE` | `deleteOne` / `deleteMany` |

---

## 1.4 Tipos de usuarios

| Usuario | Qué hace | Cómo accede |
|---|---|---|
| **Usuarios finales** | Usan la base para lograr un objetivo: consultar, obtener un reporte, cargar un pedido. | A través de aplicaciones (formularios, páginas web). |
| **Usuarios sofisticados** (analistas) | Escriben sus propias consultas para obtener información. | SQL directo, herramientas de reportes. |
| **Programadores de aplicaciones** | Escriben los programas que usan los usuarios finales. | SQL embebido en código, procedimientos almacenados. |
| **Diseñadores de la base** | Relevan los requisitos y definen el modelo de datos. | DER, documentos de diseño (unidad 16). |
| **Administrador de la base (DBA)** | Crea esquemas, otorga permisos, hace backups, monitorea el rendimiento y crea índices. | DDL, DCL, herramientas de administración. |

---

## 1.5 Arquitectura en tres niveles (ANSI/SPARC)

Una idea central de las bases de datos es **separar lo que el usuario ve de cómo se guarda**. El estándar ANSI/SPARC (1975) propone tres niveles de esquema:

```mermaid
flowchart TB
    subgraph EXT["Nivel externo (vistas de usuario)"]
        V1["Vista: alumnos"]
        V2["Vista: biblioteca"]
        V3["Vista: tesorería"]
    end
    subgraph CON["Nivel conceptual (lógico)"]
        C["Esquema conceptual: todas las tablas, atributos, relaciones y restricciones"]
    end
    subgraph INT["Nivel interno (físico)"]
        I["Esquema interno: archivos, páginas, índices, orden de los registros"]
    end
    V1 --> C
    V2 --> C
    V3 --> C
    C --> I
    I --> D[("Disco")]
```

- **Nivel externo.** Cada grupo de usuarios ve solo la parte que le interesa. En SQL se implementa con **vistas** (`CREATE VIEW`).
- **Nivel conceptual.** Describe toda la base: entidades, atributos, relaciones y restricciones, sin hablar de cómo se almacena. Es el esquema de tablas.
- **Nivel interno.** Describe el almacenamiento físico: qué archivos hay, cómo se organizan los registros y qué índices existen.

Entre niveles hay **correspondencias** (*mappings*). Gracias a ellas se obtiene la **independencia de datos**:

- **Independencia física:** se puede cambiar el nivel interno (agregar un índice, mover un archivo a otro disco, cambiar el motor de almacenamiento) **sin modificar** el esquema conceptual ni las aplicaciones. Es la razón de la función "ocultar la implementación física".
- **Independencia lógica:** se puede cambiar el esquema conceptual (agregar una columna, partir una tabla en dos) sin modificar las vistas externas ni las aplicaciones que las usan. Es más difícil de lograr que la física.

---

## 1.6 Componentes internos de un SGBD

Este diagrama es el mapa de toda la segunda mitad de la materia: cada caja es una unidad.

```mermaid
flowchart TB
    Q["Consulta SQL"] --> P["Intérprete / parser (U13)"]
    P --> O["Optimizador (U13)"]
    O --> E["Motor de ejecución (U13)"]
    E --> FM["Gestor de archivos y métodos de acceso: heap, índices (U11, U12)"]
    FM --> BM["Gestor de buffer (U11)"]
    BM --> DM["Gestor de disco (U11)"]
    DM --> DISK[("Disco: datos, índices, catálogo")]
    TM["Gestor de transacciones (U14)"] --- E
    CC["Control de concurrencia: cierres (U15)"] --- TM
    RM["Gestor de recuperación: log (U14)"] --- TM
    RM --> LOG[("Log")]
```

---

## 1.7 Modelos de datos y etapas del diseño

Un **modelo de datos** es un conjunto de conceptos para describir la estructura de una base, sus operaciones y sus restricciones. Hay modelos en tres niveles de abstracción, y el diseño de una base los recorre en orden:

```mermaid
flowchart LR
    R["Relevamiento de requisitos (el enunciado)"] --> C["Diseño conceptual: DER (U3)"]
    C --> L["Diseño lógico: tablas normalizadas (U2, U4, U5)"]
    L --> F["Diseño físico: tipos, índices, motor (U7, U12)"]
    F --> I["Implementación: DDL en MySQL (U7)"]
```

| Nivel | Modelo típico | Pregunta que responde |
|---|---|---|
| Conceptual | Entidad-Interrelación (DER) | ¿Qué cosas del mundo real hay que registrar y cómo se vinculan? |
| Lógico | Relacional (tablas), documental (JSON), etc. | ¿Con qué estructura del SGBD se representan? |
| Físico | Archivos, índices, particiones | ¿Cómo se guardan para que sea eficiente? |

La clase de documentación de la cátedra lo resume como **Problema → Modelo lógico → Modelo físico**.

---

## 1.8 Estructuras jerárquicas de información: JSON y XML

No todo dato vive en tablas. JSON y XML representan información **jerárquica**: estructuras anidadas, donde un objeto contiene otros objetos o listas.

**JSON** (*JavaScript Object Notation*):

```json
{
  "firstName": "John",
  "lastName": "Smith",
  "isAlive": true,
  "age": 25,
  "address": {
    "streetAddress": "21 2nd Street",
    "city": "New York",
    "postalCode": "10021-3100"
  },
  "phoneNumbers": [
    { "type": "home",   "number": "212 555-1234" },
    { "type": "office", "number": "646 555-4567" }
  ],
  "children": [],
  "spouse": null
}
```

Tiene solo seis tipos de valor: objeto `{}`, arreglo `[]`, cadena, número, booleano y `null`.

**XML** (*eXtensible Markup Language*), con la misma información:

```xml
<person lang="EN">
  <firstName>John</firstName>
  <lastName>Smith</lastName>
  <isAlive>true</isAlive>
  <age>25</age>
  <address>
    <streetAddress>21 2nd Street</streetAddress>
    <city>New York</city>
    <postalCode>10021-3100</postalCode>
  </address>
  <phoneNumbers>
    <phoneNumber type="home">212 555-1234</phoneNumber>
    <phoneNumber type="office">646 555-4567</phoneNumber>
  </phoneNumbers>
</person>
```

**Usos:** serializar objetos en memoria, transmitir información entre sistemas (APIs), lenguajes de especificación y configuración, y almacenamiento en bases de datos (MongoDB guarda documentos JSON).

**Comparación (según la cátedra):**

| Aspecto | JSON | XML |
|---|---|---|
| Poder expresivo | El mismo | El mismo |
| Longitud | Más corto | Generalmente más largo (etiquetas de apertura y cierre) |
| Data vs. metadata | No las distingue | Sí: los **atributos** (`lang="EN"`) pueden llevar metadata y el contenido lleva data |
| Legibilidad | Compacto | Más legible para un humano, según la cátedra |
| Listas | Sintaxis específica: `[ ... ]` | Se representan repitiendo elementos |
| Validación | JSON Schema (estándar aparte) | Esquemas `.xsd`, que son a su vez XML: un **metalenguaje** para fijar restricciones |

---

## 1.9 Paradigmas de SGBD

| Paradigma | Cómo organiza los datos | Fortalezas | Ejemplos |
|---|---|---|---|
| **Relacional** | Tablas (relaciones) que se vinculan por claves. Estructura fija, prediseñada. | Integridad, ACID, SQL estándar, consultas ad hoc. | MySQL, PostgreSQL, Oracle, SQL Server |
| **Clave-valor** | Un diccionario gigante: a cada clave le corresponde un valor opaco. Sin estructura ni relaciones. Los valores pueden ser cadenas, hashes, listas, conjuntos o bitmaps. | Muy alta performance, simple. Ideal para cachés y sesiones. | Redis, Memcached, DynamoDB |
| **Columnar** (*wide-column*) | Registros con una clave que agrupa pares columna/valor. Cada registro puede tener columnas distintas. | Escala muy bien horizontalmente con grandes volúmenes de escritura. | Cassandra, HBase |
| **Documental** | Documentos (JSON/BSON) identificados por una clave. Pueden ser simples o muy complejos, con documentos anidados. | Esquema flexible y estructuras complejas. Menos performante que clave-valor. | MongoDB, Couchbase |
| **Grafos** | Nodos y arcos (aristas) con propiedades. | Recorrer relaciones: redes sociales, recomendaciones, rutas. | Neo4j, OrientDB |

Las cuatro últimas se agrupan como **NoSQL** y se estudian en la unidad 17. El sitio <https://db-engines.com/en/ranking> publica un ranking mensual de popularidad de los motores.

---

## 1.10 Primer contacto con las transacciones

Hay un concepto que atraviesa toda la materia:

> **Transacción:** conjunto de una o más operaciones sobre los datos almacenados en un SGBD que, para garantizar la consistencia de los datos, deben ejecutarse **todas o ninguna**.

Ejemplo: transferir \$100 de la cuenta A a la B son dos operaciones (restar en A, sumar en B). Si se ejecuta solo una, el dinero desaparece o se duplica.

Los SGBD relacionales garantizan las propiedades **ACID** de las transacciones:

| Propiedad | En una línea | Quién la garantiza en el SGBD |
|---|---|---|
| **A**tomicidad | Todo o nada. | Gestor de recuperación, con el log (U14) |
| **C**onsistencia | Se respetan las reglas definidas en el diseño. | Las restricciones (U7) y el programador |
| a**I**slamiento | Cada transacción se ejecuta como si estuviera sola. | Control de concurrencia (U15) |
| **D**urabilidad | Lo confirmado (*commit*) no se pierde aunque se corte la luz. | Gestor de recuperación: WAL y log (U14) |

---

## Trampas frecuentes

- **"Un SGBD debe garantizar la calidad de los datos"**: el SGBD garantiza **integridad** (que se cumplan las restricciones declaradas), no que los datos sean ciertos. Si alguien carga un domicilio equivocado pero válido, el SGBD no lo puede detectar.
- **"El dominio de un atributo puede ser un conjunto finito"**: **verdadero** (por ejemplo, `ENUM('M','F')`). También puede ser infinito en teoría, como los enteros.
- **DDL vs. DML:** el DDL **no** consulta datos; el DML sí.

---

## Autoevaluación

<details>
<summary>1. ¿Qué diferencia hay entre una base de datos y un SGBD?</summary>

La base de datos es el conjunto de datos organizados. El SGBD es el software que los almacena, los consulta, los actualiza y los protege. MySQL es un SGBD; `sakila` es una base de datos.
</details>

<details>
<summary>2. Si agrego un índice a una tabla y las aplicaciones siguen funcionando sin cambios, ¿qué propiedad se está aprovechando?</summary>

La **independencia física** de los datos: cambió el nivel interno y el conceptual quedó igual.
</details>

<details>
<summary>3. Nombrá tres problemas de los sistemas de archivos que el SGBD resuelve.</summary>

Cualquiera de: redundancia, inconsistencia, dificultad de acceso, aislamiento de datos, integridad, atomicidad, concurrencia y seguridad.
</details>

<details>
<summary>4. ¿Qué paradigma elegirías para una caché de sesiones web? ¿Y para recomendar "amigos de amigos"?</summary>

Clave-valor (por ejemplo, Redis) para la caché. Grafos (por ejemplo, Neo4j) para recorrer relaciones de amistad.
</details>

<details>
<summary>5. ¿Qué ventaja tiene XML sobre JSON según la cátedra?</summary>

Permite diferenciar data de metadata (con los atributos), es más legible y tiene esquemas `.xsd` escritos en el mismo XML para validar la estructura.
</details>

---

# Unidad 2 · El modelo relacional

> **Clase de la cátedra:** Clase 1 (Algorry) y la parte de claves foráneas de la Clase 2.
> **Lecturas:** Silberschatz cap. 2 · Ramakrishnan cap. 3 · Elmasri cap. 5 · Date, capítulos de relaciones e integridad · Codd (1970).

**Objetivos de la unidad**

- Manejar con precisión el vocabulario formal: dominio, atributo, esquema, tupla, instancia, grado y cardinalidad.
- Entender por qué una relación es un **conjunto** y qué consecuencias tiene.
- Distinguir superclave, clave candidata, clave primaria y clave foránea.
- Conocer las restricciones de integridad y las acciones referenciales.

---

## 2.1 ¿Qué es el modelo relacional?

> "Modelo formal que representa los datos mediante el uso de **tablas** y prescribe una forma de **administrarlos**". (Cátedra)

Lo propuso Edgar F. Codd en 1970, cuando trabajaba en IBM. Que sea **formal** significa que está apoyado en matemática (teoría de conjuntos y lógica de predicados). Eso permite razonar sobre los diseños con definiciones precisas, como las dependencias funcionales y las formas normales, y no solo con intuición.

El modelo tiene **tres aspectos**:

| Aspecto | Qué define | Dónde se estudia |
|---|---|---|
| **Estructura** | Cómo se organizan los datos: relaciones, atributos, dominios, tuplas. | Esta unidad |
| **Integridad** | Qué reglas deben cumplir los datos: claves, claves foráneas, dominios. | Esta unidad y la 7 |
| **Manipulación** | Cómo se consultan y modifican: álgebra relacional, cálculo relacional, SQL. | Unidades 6 y 8 |

---

## 2.2 Elementos de la estructura

Usamos el ejemplo de la cátedra:

**asignado**(PILOTO, VUELO, HORA, FECHA)

| PILOTO | VUELO | HORA | FECHA |
|---|---|---|---|
| Perez | 528 | 1030 | 10-03-2005 |
| Juarez | 349 | 1250 | 10-03-2005 |
| Smith | 342 | 1340 | 10-03-2005 |
| Gasquet | 879 | 0120 | 11-03-2005 |

### Dominio

Un **dominio** $D$ es un conjunto de valores atómicos posibles. Ejemplos: los enteros, las cadenas de hasta 30 caracteres, las fechas válidas, $\{\text{'M'}, \text{'F'}\}$. Un dominio puede ser finito o infinito.

### Atributo

Un **atributo** $A$ es el nombre de un rol que cumple un dominio en una relación. Cada atributo tiene un dominio asociado, $\text{dom}(A)$. Por ejemplo, $\text{dom}(\text{PILOTO}) = \text{string}$ y $\text{dom}(\text{VUELO}) = \text{integer}$.

Dos atributos pueden compartir dominio y significar cosas distintas. `fecha_alquiler` y `fecha_devolucion` comparten el dominio "fechas", pero no son lo mismo.

### Esquema de relación

Un **esquema de relación** $R$ es un nombre más un conjunto de atributos: $R(A_1, A_2, \ldots, A_n)$. Es la **estructura**, la "cabecera" de la tabla, y cambia muy poco en el tiempo.

### Tupla

Una **tupla** $t$ sobre el esquema $R$ es una función que a cada atributo le asigna un valor de su dominio:

$$
t(A) \in \text{dom}(A) \quad \text{para todo } A \in R
$$

En el ejemplo, la primera tupla cumple $t(\text{PILOTO}) = \text{"Perez"}$ y $t(\text{HORA}) = 1030$. Es una **fila** de la tabla.

### Instancia de relación

Una **instancia de relación** $r(R)$ es un **conjunto** de tuplas sobre $R$. Formalmente, es un subconjunto del producto cartesiano de los dominios:

$$
r(R) \subseteq \text{dom}(A_1) \times \text{dom}(A_2) \times \cdots \times \text{dom}(A_n)
$$

Es el **contenido** de la tabla en un momento dado, y cambia con cada `INSERT`, `UPDATE` o `DELETE`.

### Grado y cardinalidad

- **Grado** (o aridad): cantidad de **atributos** del esquema. `asignado` tiene grado 4.
- **Cardinalidad**: cantidad de **tuplas** de la instancia. `asignado` tiene cardinalidad 4 en este momento.

> **Ojo:** "cardinalidad" significa otra cosa en el modelo Entidad-Interrelación (1:1, 1:N, N:M). En el modelo relacional es la cantidad de filas.

### Equivalencia de términos

| Modelo relacional (formal) | Tabla (informal) | Archivos (físico) |
|---|---|---|
| Relación | Tabla | Archivo |
| Tupla | Fila | Registro |
| Atributo | Columna | Campo |
| Dominio | Tipo de dato (con restricciones) | Tipo |
| Grado | Cantidad de columnas | |
| Cardinalidad | Cantidad de filas | |

---

## 2.3 Características de las relaciones

Como una relación es un **conjunto** de tuplas y cada tupla es una función, se deducen seis propiedades (cátedra):

1. **Los valores son atómicos.** Cada celda contiene un único valor indivisible "a criterio del diseño". No se guarda `"Córdoba, La Rioja"` en una celda de ciudad. Esta es la Primera Forma Normal (unidad 5).
2. **Cada tupla es única.** Un conjunto no tiene elementos repetidos. Por eso toda relación tiene al menos una clave: en el peor caso, todos sus atributos juntos.
3. **Los valores de un atributo son todos del mismo dominio.** Un nombre no puede ser un número y una edad no puede ser negativa.
4. **El orden de los atributos no es significativo.** Como una tupla es una función de atributos a valores, `(PILOTO=Perez, VUELO=528)` y `(VUELO=528, PILOTO=Perez)` son la misma tupla.
5. **El orden de las tuplas no es significativo.** Un conjunto no tiene orden. Por eso, en SQL, si no se pone `ORDER BY` no hay ninguna garantía sobre el orden del resultado.
6. **Cada atributo tiene un nombre único** dentro de la relación.

> **Teoría vs. SQL:** las tablas de SQL **no** son exactamente relaciones. SQL trabaja con **multiconjuntos** (*bags*): una tabla sin clave primaria puede tener filas duplicadas, y un `SELECT` devuelve duplicados salvo que se use `DISTINCT`. Esa es la diferencia entre `UNION` (elimina duplicados) y `UNION ALL` (los conserva).

---

## 2.4 Valores nulos

`NULL` es un **marcador** que indica la ausencia de valor. No es un valor del dominio: no es 0, ni cadena vacía, ni falso. Puede significar:

- **Desconocido**: el cliente tiene fecha de nacimiento, pero no la sabemos.
- **No aplicable**: un soltero no tiene "nombre del cónyuge".
- **Todavía no existe**: un alquiler aún no devuelto no tiene `return_date`.

Los nulos complican las consultas porque introducen una lógica de **tres valores** (verdadero, falso, desconocido): `NULL = NULL` no da verdadero, da desconocido. Se profundiza en la unidad 8.

El diseño intenta **minimizar los nulos**. Un atributo que es nulo en la mayoría de las filas suele indicar que debería ir a otra tabla.

---

## 2.5 Claves

### Superclave

Un conjunto de atributos $X \subseteq R$ es **superclave** si no puede haber dos tuplas distintas con los mismos valores en $X$:

$$
t_1[X] = t_2[X] \implies t_1 = t_2
$$

En `asignado`, si un piloto no puede tener dos vuelos a la misma hora del mismo día, entonces {PILOTO, HORA, FECHA} es superclave. También lo son {PILOTO, HORA, FECHA, VUELO} y cualquier otro conjunto que la contenga.

### Clave candidata

Una **clave** (o clave candidata) es una superclave **mínima**: si se le quita cualquier atributo, deja de ser superclave. La definición formal de la cátedra, usando dependencias funcionales (unidad 4):

> Dado un esquema $R$ y un conjunto de dependencias funcionales $F$, $X \subseteq R$ es **clave** de $R$ si:
> 1. $X \to R$ ($X$ determina todos los atributos), y
> 2. no existe ningún $Z \subset X$ tal que $F \models Z \to R$ (**condición de minimalidad**).

**En criollo:** una clave es el conjunto de atributos que identifica a toda la tupla, y además es el **mínimo** conjunto que lo logra.

**Ejemplo** (de tu apunte): `Auto(Patente, NroChasis, NroMotor, NroLote, Marca, Modelo)`.

- {Patente} es clave: identifica al auto y no se puede achicar.
- {NroChasis} también es clave, y {NroMotor} también, si no se cambia el motor.
- {Patente, NroChasis} es superclave pero **no** clave, porque no es mínima.
- {NroLote} no es clave: muchos autos salen del mismo lote.

### Clave primaria, alternativas y atributos primos

- **Claves candidatas:** todas las claves de la relación. En el ejemplo: {Patente}, {NroChasis} y {NroMotor}.
- **Clave primaria (PK):** la candidata elegida por el diseñador como identificador principal. Se subraya. Criterios: que no cambie nunca, que sea corta y que no tenga nulos.
- **Claves alternativas:** las candidatas que no se eligieron. En SQL se declaran con `UNIQUE`.
- **Atributos primos (primarios):** los que forman parte de **alguna** clave candidata. Importa para la 2FN y la 3FN.

### Claves simples, compuestas, naturales y subrogadas

- **Simple:** un solo atributo, como `customer_id`.
- **Compuesta:** varios atributos, como `film_actor(actor_id, film_id)`.
- **Natural:** tiene significado en el mundo real, como el DNI o la patente.
- **Subrogada** (*surrogate*): un identificador artificial sin significado, generalmente `AUTO_INCREMENT`. Sakila usa claves subrogadas en casi todas las tablas.

Las claves subrogadas son estables y cortas, y no dependen de reglas externas (un DNI puede cambiar o repetirse entre países). Como contrapartida, **no impiden duplicados lógicos**: con un `id` autonumérico se puede cargar dos veces el mismo cliente. Por eso conviene declarar también un `UNIQUE` sobre la clave natural cuando exista.

---

## 2.6 Clave foránea

> Cuando un atributo o conjunto de atributos $X$ de una relación $R$ contiene valores de los atributos clave (primaria o candidata) $K$ de una relación $S$, se dice que $X$ en $R$ es **clave foránea** de $S$. Constituye una restricción al dominio de $X$: no puede tomar valores que no existan en alguna tupla de $S$ en $K$. (Cátedra)

```mermaid
erDiagram
    DEPARTAMENTO ||--o{ EMPLEADO : "trabaja en"
    DEPARTAMENTO {
        int depid PK
        string denom
        decimal presup
    }
    EMPLEADO {
        int empid PK
        string nombre
        int depid FK "referencia a DEPARTAMENTO.depid"
    }
```

Reglas importantes:

- La FK apunta a una **clave** (primaria o candidata/`UNIQUE`) de la tabla referenciada, nunca a un atributo cualquiera.
- La FK y la clave referenciada deben tener **el mismo dominio**, aunque el nombre puede ser distinto.
- La FK **puede ser nula**, salvo que se declare `NOT NULL`. Un empleado sin departamento tiene `depid = NULL`, y eso no viola la integridad referencial.
- Una tabla puede referenciarse **a sí misma**. Por ejemplo, `Empleado(legajo, nombre, legajo_jefe)`, donde `legajo_jefe` es FK a `Empleado.legajo`.
- Una tabla puede tener **varias** FK, incluso varias hacia la misma tabla (por ejemplo, `vuelo(origen, destino)`, ambas hacia `aeropuerto`).

---

## 2.7 Restricciones de integridad

Son reglas que **toda instancia válida** debe cumplir. El SGBD rechaza cualquier operación que las viole.

| Restricción | Regla | Cómo se declara en SQL |
|---|---|---|
| **De dominio** | Cada valor pertenece al dominio del atributo. | Tipo de dato, `NOT NULL`, `CHECK`, `ENUM` |
| **De clave** (unicidad) | No hay dos tuplas con el mismo valor de clave. | `PRIMARY KEY`, `UNIQUE` |
| **De entidad** | La clave primaria no puede ser nula, porque si no, no identifica. | `PRIMARY KEY` implica `NOT NULL` |
| **Referencial** | Todo valor no nulo de una FK existe como clave en la tabla referenciada. | `FOREIGN KEY ... REFERENCES` |
| **Semánticas** (reglas de negocio) | Cualquier otra regla del dominio: "el sueldo no supera al del jefe", "máximo 5 libros prestados". | `CHECK`, triggers, procedimientos almacenados |

### Acciones referenciales

¿Qué pasa si se borra o modifica una fila **referenciada** por otras? Por ejemplo, se borra el departamento 2 y hay empleados con `depid = 2`. Se define por FK, por separado para `ON DELETE` y `ON UPDATE`:

| Acción | Efecto al borrar o modificar la fila padre | Cuándo usarla |
|---|---|---|
| `RESTRICT` / `NO ACTION` | Rechaza la operación si hay filas hijas. Es la opción **por defecto**. | Casi siempre: evita borrados accidentales. |
| `CASCADE` | Propaga: borra (o actualiza) también las filas hijas. | Entidades débiles, como las líneas de una factura. |
| `SET NULL` | Pone la FK de las hijas en `NULL`. Requiere que la FK admita nulos. | Relaciones opcionales: el empleado queda "sin departamento". |
| `SET DEFAULT` | Pone el valor por defecto. **InnoDB no lo soporta.** | Raro. |

Ejemplo: `departamento(depid=2)` tiene dos empleados.

```sql
DELETE FROM departamento WHERE depid = 2;
-- RESTRICT  -> ERROR 1451: Cannot delete or update a parent row
-- CASCADE   -> se borran el departamento y sus 2 empleados
-- SET NULL  -> se borra el departamento; los 2 empleados quedan con depid = NULL
```

---

## 2.8 Esquema de base de datos relacional

- **Esquema de base de datos:** el conjunto de esquemas de relación más las restricciones de integridad.
- **Instancia de base de datos** (o estado): el conjunto de instancias de todas sus relaciones en un momento dado.

Se acostumbra dibujar el esquema con las FK como flechas. El esquema completo de Sakila está en el Apéndice A.

---

## 2.9 Las 12 reglas de Codd (breve)

En 1985 Codd publicó 12 reglas (más la regla 0) para decidir si un SGBD es "verdaderamente relacional". Las más citadas:

| Regla | Idea |
|---|---|
| 1. Información | Todo dato se representa como valores en tablas. |
| 2. Acceso garantizado | Cada valor es accesible por nombre de tabla, valor de clave primaria y nombre de columna. |
| 3. Tratamiento sistemático de nulos | Existe un marcador `NULL` independiente del tipo. |
| 4. Catálogo relacional | Los metadatos se consultan con el mismo lenguaje que los datos. En MySQL, `information_schema`. |
| 5. Sublenguaje completo | Un lenguaje (SQL) para definición, manipulación, integridad, autorización y transacciones. |
| 8 y 9. Independencia física y lógica | Las aplicaciones no cambian si cambia el almacenamiento o (dentro de lo posible) el esquema lógico. |
| 10. Independencia de integridad | Las restricciones se definen en el catálogo, no en los programas. |

---

## Trampas frecuentes

- **Grado ≠ cardinalidad.** Grado son columnas; cardinalidad son filas.
- **"Cada tupla es una instancia de un esquema de relación"**: es una imprecisión. La tupla es un **elemento** de la instancia; la instancia es el conjunto de tuplas.
- **Una FK no tiene por qué apuntar a la PK**: puede apuntar a cualquier clave candidata (`UNIQUE`). Y puede ser nula.
- **"El operador de un JOIN siempre debe vincular tablas por una FK"**: **falso**. Un join puede usar cualquier condición (`ON a.x > b.y`). La FK es solo el caso más común.
- **Superclave ≠ clave.** Toda clave es superclave, pero no al revés: falta la minimalidad.

---

## Autoevaluación

<details>
<summary>1. Una tabla tiene 7 columnas y 1500 filas. ¿Cuál es su grado y cuál su cardinalidad?</summary>

Grado 7, cardinalidad 1500.
</details>

<details>
<summary>2. ¿Por qué toda relación tiene al menos una clave?</summary>

Porque una relación es un conjunto y no tiene tuplas repetidas. Entonces el conjunto de **todos** los atributos es superclave, y achicándolo hasta que sea mínimo se obtiene una clave.
</details>

<details>
<summary>3. En `Inscripcion(legajo, materia, fecha, nota)` un alumno puede rendir la misma materia varias veces en fechas distintas. ¿Cuál es la clave?</summary>

{legajo, materia, fecha}. {legajo, materia} no alcanza, porque se repite en cada intento.
</details>

<details>
<summary>4. Se quiere borrar una factura y que se borren sus renglones. ¿Qué acción referencial va en la FK de `renglon` hacia `factura`?</summary>

`ON DELETE CASCADE`.
</details>

<details>
<summary>5. ¿Puede una FK valer NULL? ¿Viola la integridad referencial?</summary>

Sí puede, salvo que se declare `NOT NULL`. No la viola: la integridad referencial solo exige que los valores **no nulos** existan en la tabla referenciada.
</details>

---

# Unidad 3 · Modelo Entidad-Interrelación (DER)

> **Clase de la cátedra:** Clase 2 (Algorry).
> **Lecturas:** Elmasri caps. 3, 4 y 7 (el mejor para el pasaje a tablas) · Silberschatz cap. 7 · Ramakrishnan cap. 2 · De Miguel, Piattini y Marcos (notación española) · De Miguel, Martínez y otros, *Problemas resueltos*, cap. 1 · Chen (1976).
> **Práctica:** la guía de aprendizaje de DER (`Ejercicios DER/Guía de aprendizaje DER.html`), que resuelve los enunciados de `Ejercicios DER/Enunciados/`.

**Objetivos de la unidad**

- Leer y dibujar un DER: entidades, atributos, interrelaciones, cardinalidades, entidades débiles y generalizaciones.
- Seguir un método para pasar de un enunciado en lenguaje natural a un DER.
- Transformar cualquier DER en un esquema relacional (tablas con PK y FK).
- Reconocer los errores típicos que se penalizan en el parcial.

---

## 3.1 Para qué sirve

El **modelo Entidad-Interrelación** (Peter Chen, 1976) es, según la cátedra, una "herramienta de alto nivel para el modelado conceptual de los datos. **No formal.** Tiene por objetivo capturar el contenido semántico de un dominio de problema para convertirlo en un diseño relacional".

- **Alto nivel:** habla de cosas del mundo real (clientes, alquileres), no de tablas ni de bytes.
- **No formal:** a diferencia del modelo relacional, no tiene una base matemática estricta. Dos diseñadores pueden hacer DER distintos y ambos correctos, si están bien justificados con **supuestos**.
- **Semántico:** busca capturar el *significado*: qué es cada cosa y cómo se vincula con las demás.

### ¿Por qué no ir directo a las tablas?

Porque diseñar tablas "a ojo" produce **esquemas indeseables**. El ejemplo de la cátedra:

`Univ(ANUMERO, ANOMBRE, APELLIDO, MATERIA, IFECHA, EFECHA, NOTA)`

| Problema | Explicación |
|---|---|
| **Redundancia** | Se unen datos independientes. El nombre del alumno se repite en cada materia, inscripción y examen. |
| **Anomalías de actualización** | Para registrar un examen de Matemática el 15/05/2005 sin alumnos todavía, hay que cargar `NULL` en ANUMERO, que es parte de la clave. **Valor nulo en la clave primaria.** |
| **Descomposición con pérdida** | Si se parte mal, como en `Alumno(ANUMERO, ANOMBRE)`, `Resultado(ANUMERO, MATERIA, NOTA)`, `Examen(MATERIA, EFECHA, NOTA)` e `Inscripcion(ANUMERO, MATERIA, IFECHA)`, al volver a juntar las tablas aparecen combinaciones que no existían: se **perdió** información. |

Modelar primero el DER, y después normalizar (unidad 5), evita estos problemas.

---

## 3.2 Elementos del DER

### Entidad y conjunto de entidades

- **Entidad:** un objeto del mundo real distinguible de los demás: *el* empleado Andrés, *la* película "Academy Dinosaur".
- **Conjunto de entidades (tipo de entidad):** una colección de entidades similares, como EMPLEADOS o PELÍCULAS. Todas tienen el **mismo conjunto de atributos**. En el diagrama se dibuja el conjunto, no cada entidad, y por costumbre se nombra en plural y mayúsculas.

### Atributos

Un **atributo** es una propiedad que describe a la entidad. Cada atributo tiene un **dominio**. Los atributos **no tienen existencia por sí solos**: solo tienen sentido como parte de una entidad o interrelación.

| Tipo de atributo | Descripción | Ejemplo |
|---|---|---|
| **Identificador (clave)** | Identifica unívocamente a cada entidad. | `legajo` |
| **Identificador alternativo** | Otra forma de identificar, no elegida como principal. | `DNI` |
| **Simple** | Indivisible. | `sueldo` |
| **Compuesto** | Formado por otros atributos. | `domicilio = calle + número + ciudad` |
| **Monovaluado** | Un solo valor por entidad. | `fecha_nacimiento` |
| **Multivaluado** | Varios valores por entidad. | `teléfonos` |
| **Opcional** | Puede no tener valor (cardinalidad mínima 0). | `nombre del cónyuge` |
| **Derivado** | Se calcula a partir de otros datos. | `edad` (de la fecha de nacimiento), `cantidad de alquileres` |

### Interrelación y conjunto de interrelaciones

- **Interrelación:** asociación entre dos o más entidades. Por ejemplo, "Andrés **trabaja en** el departamento Ventas".
- **Conjunto de interrelaciones:** colección de interrelaciones similares, como TRABAJAN_EN. Se nombra con un **verbo**.
- Las interrelaciones también pueden tener **atributos propios**: `desde` en "trabaja en desde 2020". Ese atributo no es del empleado ni del departamento, sino del **vínculo** entre ambos.

---

## 3.3 Notación

Hay muchas notaciones. La cátedra usa la de Chen con los agregados de la escuela española (De Miguel):

| Elemento | Notación de Chen | Variante de la cátedra / De Miguel |
|---|---|---|
| Entidad fuerte | Rectángulo | Rectángulo |
| Entidad débil | Rectángulo doble | Rectángulo doble |
| Interrelación | Rombo | Rombo con el verbo |
| Atributo | Óvalo unido a la entidad | Círculo pequeño ("piruleta") unido por una línea |
| Identificador principal | Óvalo con el nombre subrayado | Círculo **relleno** |
| Identificador alternativo | (no tiene) | Círculo **semirrelleno** |
| Atributo opcional | (no tiene) | Línea **punteada** |
| Atributo multivaluado | Óvalo doble | Cardinalidad `(1,n)` junto al atributo |
| Atributo derivado | Óvalo punteado | `(D)` junto al nombre |
| Cardinalidad | `1`, `N`, `M` sobre las líneas | `(mín, máx)` junto a cada entidad, y tipo `1:N` sobre el rombo |
| Dependencia en existencia | | `E` o `Ex` dentro del rombo |
| Dependencia en identificación | Rombo doble | `ID` o `Id` dentro del rombo |

**Convención de esta guía para los diagramas Mermaid**: `[ENTIDAD]` rectángulo, `[[ENTIDAD DÉBIL]]` rectángulo doble, `{verbo}` rombo, `([atributo])` óvalo, `#` delante del nombre = identificador principal, `°` = alternativo, `?` = opcional, `*` = multivaluado.

```mermaid
flowchart LR
    E["EMPLEADOS"]
    a1(["#legajo"]) --- E
    a2(["nombre"]) --- E
    a3(["sueldo"]) --- E
    a4(["°DNI"]) --- E
    a5(["?nombre del cónyuge"]) --- E
    a6(["*teléfonos"]) --- E
```

---

## 3.4 Entidades fuertes y débiles

- **Entidad fuerte (regular):** tiene atributos propios que alcanzan para formar su clave. No depende de ninguna otra entidad.
- **Entidad débil:** **necesita** de una entidad fuerte (llamada *propietaria* o *dueña*), ya sea para **existir** o para **identificarse**.

Hay dos grados de dependencia, y la cátedra los distingue con las marcas `Ex` e `Id`:

| Dependencia | Significado | Ejemplo | Clave de la débil |
|---|---|---|---|
| **En existencia** (`Ex`) | La débil no puede existir sin la fuerte, pero tiene su propio identificador. | EMPRESA → EMPLEADO: si la empresa desaparece, desaparecen sus empleados; pero el empleado tiene CUIL propio. | Su propia clave |
| **En identificación** (`Id`) | La débil, además, no puede identificarse sin la clave de la fuerte. | HOTEL → HABITACIÓN: "habitación 101" no identifica nada; "habitación 101 del Hotel Sheraton", sí. | Clave de la fuerte + **discriminador** (clave parcial) |

Toda dependencia en identificación implica dependencia en existencia, pero no al revés.

```mermaid
flowchart LR
    H["HOTELES"] ---|"(1,1)"| R{"Tienen (Id)"}
    R ---|"(1,n)"| HAB[["HABITACIONES"]]
    h1(["#id_hotel"]) --- H
    h2(["nombre"]) --- H
    x1(["#número (discriminador)"]) --- HAB
    x2(["camas"]) --- HAB
```

Al pasar a tablas: `Habitacion(`**`id_hotel, numero`**`, camas)`, donde `id_hotel` es FK a `Hotel` y la FK suele llevar `ON DELETE CASCADE`.

---

## 3.5 Interrelaciones en detalle

### Grado

Es la cantidad de **conjuntos de entidades** que participan:

- **Binaria** (grado 2): la más común. Ejemplo: EMPLEADOS–TRABAJAN EN–DEPARTAMENTOS.
- **Ternaria** (grado 3) o **n-aria**: VENDEDOR–VENDE–PRODUCTO–CLIENTE.
- **Reflexiva o recursiva** (grado 2, pero la misma entidad dos veces): EMPLEADOS–REPORTA A–EMPLEADOS. Hay que nombrar los **roles**: *Supervisor* y *Subordinado*.

```mermaid
flowchart LR
    E["EMPLEADOS"] ---|"Supervisor (0,1)"| R{"Reporta a"}
    R ---|"Subordinado (0,n)"| E
```

### Tipo de correspondencia (cardinalidad máxima)

| Tipo | Significado | Ejemplo de la cátedra |
|---|---|---|
| **1:1** | Cada A se vincula con a lo sumo un B, y cada B con a lo sumo un A. | Un empleado ocupa una oficina; una oficina es ocupada por un empleado. |
| **1:N** | Cada A con muchos B; cada B con a lo sumo un A. | Un empleado tiene muchos recibos de sueldo; un recibo es de un solo empleado. |
| **N:M** | Cada A con muchos B, y cada B con muchos A. | Un empleado tiene muchas habilidades; una habilidad la poseen muchos empleados. |

### Cardinalidades mínimas y máximas (participación)

Cada entidad lleva un par **(mín, máx)**: cuántas instancias de **esa** entidad pueden vincularse con **una** instancia de la otra.

- **mín = 0:** participación **opcional (parcial)**. Puede haber un departamento sin empleados.
- **mín = 1:** participación **obligatoria (total)**. Todo empleado trabaja en algún departamento.
- **máx = 1** o **máx = n**: si puede vincularse con uno o con muchos.

**Cómo leerlas sin equivocarse:** formular siempre las dos oraciones.

```mermaid
flowchart LR
    D["DEPARTAMENTOS"] ---|"(1,1)"| T{"Trabajan en 1:N"}
    T ---|"(0,n)"| E["EMPLEADOS"]
    t1(["dedicación"]) --- T
```

- "Un **departamento** tiene **(0,n) empleados**": el par `(0,n)` se escribe junto a EMPLEADOS.
- "Un **empleado** trabaja en **(1,1) departamento**": el par `(1,1)` se escribe junto a DEPARTAMENTOS.
- El tipo es **1:N**: se toma el máximo de cada lado.

> **Cuidado:** hay notaciones (Merise y algunas UML) que ponen la cardinalidad del lado opuesto. En el parcial, aclarar siempre la convención o escribir la oración. Lo que se evalúa es que el **significado** sea correcto.

Otro ejemplo de la cátedra, N:M con atributos en la interrelación:

```mermaid
flowchart LR
    S["SOCIOS"] ---|"(0,n)"| R{"Retiran N:M"}
    R ---|"(0,n)"| L["LIBROS"]
    r1(["retiró"]) --- R
    r2(["vence"]) --- R
    r3(["estado"]) --- R
    s1(["#legajo"]) --- S
    s2(["nombre"]) --- S
    l1(["#id"]) --- L
    l2(["nombre"]) --- L
    l3(["autor"]) --- L
```

`retiró` y `vence` son atributos de **cada préstamo**, no del socio ni del libro. Por eso van en la interrelación.

### ¿Dónde va un atributo: en una entidad o en la interrelación?

Se pregunta **de quién depende** el valor:

- Si depende solo del empleado, como el sueldo, es atributo de EMPLEADOS.
- Si depende del par empleado-departamento, como el porcentaje de dedicación cuando un empleado trabaja en varios departamentos, es atributo de la interrelación.
- En una 1:N, un atributo de la interrelación se puede "bajar" a la entidad del lado N sin perder nada. En una N:M, no.

---

## 3.6 Generalización y especialización (jerarquías "es un")

Cuando varias entidades comparten atributos, se agrupan en una **superclase** y las particularidades quedan en las **subclases**:

```mermaid
flowchart TB
    P["PERSONAS"] --- p1(["#dni"])
    P --- p2(["nombre"])
    P --- p3(["apellido"])
    P ---|"es un (total, solapada)"| G{"Tipo"}
    G --- C["CLIENTES"]
    G --- E["EMPLEADOS"]
    C --- c1(["saldo"])
    C --- c2(["habilitado"])
    E --- e1(["ingreso"])
    E --- e2(["cargo"])
```

- **Generalización:** de abajo hacia arriba. Descubro que CLIENTES y EMPLEADOS comparten dni, nombre y apellido, y los generalizo en PERSONAS.
- **Especialización:** de arriba hacia abajo. Las PERSONAS se especializan según su rol.
- Las subclases **heredan** los atributos y las interrelaciones de la superclase.

Dos restricciones caracterizan la jerarquía:

| Restricción | Opciones |
|---|---|
| **Completitud** | **Total:** toda persona es cliente o empleado. **Parcial:** puede haber personas que no son ni lo uno ni lo otro. |
| **Disyunción** | **Disjunta (exclusiva):** se es cliente **o** empleado, nunca ambos. **Solapada (inclusiva):** un empleado puede ser también cliente. |

---

## 3.7 Cuándo algo es entidad y cuándo atributo

Esta es la duda más frecuente al modelar. Reglas prácticas:

| Criterio | Conviene que sea **atributo** | Conviene que sea **entidad** |
|---|---|---|
| Existencia propia | No tiene sentido sin la entidad. | Tiene sentido por sí mismo. |
| Valores posibles | Texto libre, valor único. | Conjunto cerrado o controlado de valores. |
| Reutilización | Solo lo usa esta entidad. | Lo usan varias entidades. |
| Reportes y estadísticas | No se necesitan. | Se necesita filtrar o agrupar por él. |
| Cambios futuros | Rara vez cambia. | Puede crecer o modificarse. |
| Normalización | No genera redundancia. | Evita repetir datos. |
| Datos propios | No tiene. | Tiene sus propios atributos. |
| Ejemplos | Observaciones, fecha de solicitud, nombre | Estado, tipo, categoría, ciudad |

**Regla rápida:**

- Si el dato responde a **"¿qué es?"**, es **entidad**.
- Si el dato responde a **"¿cómo es?"**, es **atributo**.
- Si algo **debe controlarse, reutilizarse o reportarse**, es entidad. Por ejemplo, "estado del pedido" con valores codificados: la cátedra pide que los resultados de una visita "estén codificados para poder generar reportes".

### Historia en el tiempo

> **Regla de oro (de examen):** cuando una interrelación necesita **historia en el tiempo**, se transforma en una **entidad intermedia**. Si la interrelación tiene atributos temporales o descriptivos propios, no va como FK directa: va como entidad intermedia.

Ejemplo: "un vendedor trabaja en una sucursal". Si solo importa la sucursal actual, `Vendedor(legajo, ..., sucursal_id)`. Si hay que saber en qué sucursal estaba en cada momento (para atribuir ventas pasadas), hace falta `SucursalVendedor(legajo, nro_sucursal, fecha_desde, fecha_hasta)`. Es el caso de la pregunta 1 del cuestionario de diseño relacional.

---

## 3.8 Método de modelado (paso a paso)

Es el proceso de la cátedra, desarrollado:

1. **Analizar el enunciado** subrayando los **sustantivos**, que son candidatos a entidades o atributos, y los **verbos**, que son candidatos a interrelaciones.
2. **Formar la matriz de entidades:** una tabla con las entidades candidatas en filas y columnas. En cada celda se marca si existe una interrelación entre ese par y cuál es. Sirve para no olvidar ningún vínculo y para detectar los redundantes.
3. **Construir un primer DER** con entidades, interrelaciones e identificadores.
4. **Analizar las cardinalidades**: (mín, máx) de cada lado, escribiendo las dos oraciones.
5. **Detectar y eliminar redundancias.** Si hay un ciclo de interrelaciones y una se puede deducir de las otras, sobra.
6. **Convertir el DER en relaciones** (tablas), con las reglas de la sección 3.10.
7. **Implementar en el motor usando DDL** (unidad 7).

Durante todo el proceso hay que anotar los **supuestos semánticos**: lo que el enunciado no dice y se decidió asumir. En el parcial se piden explícitamente ("Indicar los supuestos que se asumieron para el diseño") y son lo que justifica las cardinalidades.

---

## 3.9 Ejemplo completo: servicio de taxis (de la cátedra)

> Modelar un servicio de taxis. Se tiene un registro de los taxis, sus choferes, los viajes que realizan, los clientes y el estado de los viajes. De los taxis se registrarán los datos del auto. De los choferes se anotarán sus datos personales y su asignación a los taxis. De los clientes, el teléfono, el domicilio y los viajes que realiza. De los viajes, el origen y el destino, la hora de pedido, la hora de inicio y la hora de fin.

**Paso 1: sustantivos y verbos.** Taxi, chofer, viaje, cliente, estado (sustantivos). Asignación (chofer–taxi), realiza (taxi–viaje y cliente–viaje), tiene estado (viaje–estado).

**Supuestos:**

- S1. Un chofer puede manejar distintos taxis en distintos turnos y un taxi lo manejan varios choferes. Se guarda la **historia** de asignaciones.
- S2. Cada viaje lo pide un único cliente y lo hace un único taxi con un único chofer.
- S3. El estado del viaje es un valor **codificado** (pedido, en curso, finalizado, cancelado), para poder reportar. Por eso es entidad.
- S4. Un cliente se identifica por su teléfono. Se asume una sola dirección habitual.

**Paso 2: matriz de entidades.**

| | TAXI | CHOFER | VIAJE | CLIENTE | ESTADO |
|---|---|---|---|---|---|
| **TAXI** | | asignado (N:M, histórica) | realiza (1:N) | | |
| **CHOFER** | | | conduce (1:N) | | |
| **VIAJE** | | | | pide (N:1) | tiene (N:1) |
| **CLIENTE** | | | | | |
| **ESTADO** | | | | | |

**Paso 3 y 4: DER.**

```mermaid
flowchart LR
    T["TAXIS"] ---|"(0,n)"| AS{"Asignado N:M"}
    AS ---|"(0,n)"| CH["CHOFERES"]
    as1(["#desde"]) --- AS
    as2(["?hasta"]) --- AS
    T ---|"(1,1)"| RE{"Realiza 1:N"}
    RE ---|"(0,n)"| V["VIAJES"]
    CH ---|"(1,1)"| CO{"Conduce 1:N"}
    CO ---|"(0,n)"| V
    CL["CLIENTES"] ---|"(1,1)"| PI{"Pide 1:N"}
    PI ---|"(0,n)"| V
    ES["ESTADOS"] ---|"(1,1)"| TI{"Tiene 1:N"}
    TI ---|"(0,n)"| V
    t1(["#patente"]) --- T
    t2(["marca, modelo, año"]) --- T
    c1(["#dni"]) --- CH
    c2(["nombre, apellido"]) --- CH
    v1(["#id_viaje"]) --- V
    v2(["origen, destino"]) --- V
    v3(["hora pedido, ?inicio, ?fin"]) --- V
    k1(["#teléfono"]) --- CL
    k2(["domicilio"]) --- CL
    e1(["#cod_estado"]) --- ES
    e2(["descripción"]) --- ES
```

**Paso 5: redundancias.** ¿La interrelación TAXI–VIAJE es redundante con CHOFER–VIAJE más la asignación? Podría deducirse el taxi de "qué taxi tenía asignado el chofer a esa hora", pero es frágil (cambios de turno a mitad de viaje). Se decide **mantenerla** y se anota como supuesto.

**Paso 6: esquema relacional.**

```text
Taxi(patente, marca, modelo, anio)
Chofer(dni, nombre, apellido)
Asignacion(patente, dni, desde, hasta)        -- PK (patente, dni, desde); FK patente -> Taxi, FK dni -> Chofer
Cliente(telefono, domicilio)
Estado(cod_estado, descripcion)
Viaje(id_viaje, origen, destino, hora_pedido, hora_inicio, hora_fin,
      patente, dni_chofer, telefono_cliente, cod_estado)
      -- FK patente -> Taxi, dni_chofer -> Chofer, telefono_cliente -> Cliente, cod_estado -> Estado
```

Si además se quisiera la **historia de estados** del viaje (cuándo pasó de "pedido" a "en curso"), `tiene` se convierte en entidad intermedia: `EstadoViaje(id_viaje, cod_estado, fecha_hora)`.

---

## 3.10 Del DER al modelo relacional: reglas de transformación

Es el paso que más se evalúa. Regla general de la cátedra: "Las entidades se convierten en tablas; las 1:N generan FK del lado N; las N:M generan una nueva entidad con FK a ambas; las 1:1 y las *es un* se pueden convertir en una tabla (si no hay muchos nulos) o en dos tablas".

### Regla 1: entidad fuerte → tabla

Cada atributo simple es una columna y el identificador principal es la PK. Los identificadores alternativos llevan `UNIQUE`.

### Regla 2: atributos especiales

| Atributo | Transformación |
|---|---|
| Compuesto | Se **aplana** en sus componentes: `domicilio` pasa a ser `calle`, `numero` y `ciudad`. |
| Multivaluado | **Nueva tabla** con FK a la entidad: `Telefono(dni, telefono)`, con PK compuesta (dni, telefono). **Nunca** `telefono1`, `telefono2`, `telefono3`: viola la 1FN. |
| Derivado | En general **no se guarda** (se calcula con una consulta). Se puede guardar por rendimiento, documentándolo y manteniéndolo con un trigger. |
| Opcional | Columna que admite `NULL`. |

### Regla 3: entidad débil → tabla con la clave de la fuerte

- Dependencia en **identificación**: PK = PK de la fuerte + discriminador. FK a la fuerte, normalmente con `ON DELETE CASCADE`.
- Dependencia en **existencia**: PK propia; FK `NOT NULL` a la fuerte.

### Regla 4: interrelación 1:N → FK en el lado N

```text
Departamento(depid, nombre, presupuesto)
Empleado(legajo, nombre, sueldo, depid, dedicacion)   -- depid FK -> Departamento
```

- Los atributos de la interrelación (`dedicacion`) van a la tabla del lado N.
- Si la participación del lado N es obligatoria (todo empleado tiene departamento), la FK es `NOT NULL`. Si es opcional, admite `NULL`.
- Alternativa, si el lado N tiene participación opcional y muy baja (casi todas serían `NULL`): una tabla intermedia `Trabaja(legajo, depid)` con PK = `legajo`.

### Regla 5: interrelación N:M → nueva tabla

```text
Socio(legajo, nombre)
Libro(id, nombre, autor)
Retira(legajo, id, retiro, vence, estado)
    -- FK legajo -> Socio, FK id -> Libro
    -- PK (legajo, id, retiro): un socio puede retirar el mismo libro varias veces
```

- La PK de la tabla intermedia es, **en principio**, la combinación de las dos FK.
- **Si el mismo par puede repetirse en el tiempo** (préstamos, asignaciones con historia), hay que agregar un atributo temporal a la PK (`retiro`) o usar un identificador propio.
- Pregunta de cuestionario: una N:M, al transformarse, "genera un tercer esquema de relación con claves foráneas apuntando a ambas entidades" (**V**). Y "PUEDE haber muchos registros vinculados de una entidad con un solo registro de la otra, y viceversa" (**V**).

### Regla 6: interrelación 1:1

Tres opciones:

1. **FK en una de las dos tablas**, con `UNIQUE`. Se pone del lado que tiene participación **obligatoria** para evitar nulos: si toda oficina tiene empleado pero no todo empleado tiene oficina, `Oficina(nro, ..., legajo UNIQUE NOT NULL)`.
2. **Fusionar** las dos entidades en una sola tabla, si ambas participaciones son obligatorias y siempre se consultan juntas.
3. **Tabla intermedia**, si ambas participaciones son opcionales y muy esparcidas.

> **Dirección de la FK en una 1:1 o en una "es un" (cátedra):** cuando se usan dos tablas, los registros de la tabla con **menor** cantidad de registros apuntan con una FK a la tabla de **mayor** cantidad. Por ejemplo, `Empleado.dni` apunta a `Persona.dni`, porque hay menos empleados que personas. Por eso es **falso** el V/F del primer parcial que dice "genera un nuevo campo en la tabla que tiene **mayor** cantidad de registros, que es FK a la tabla con **menor** cantidad": está al revés. Además, poner la FK del lado chico evita nulos.

### Regla 7: interrelación recursiva

- **1:N** (jefe-subordinado): FK a la misma tabla. `Empleado(legajo, nombre, legajo_jefe)`, con `legajo_jefe` FK → `Empleado`.
- **N:M** (pieza compuesta por piezas): tabla intermedia con dos FK a la misma tabla. `Composicion(pieza_compuesta, pieza_componente, cantidad, paso)`.

### Regla 8: interrelación ternaria → tabla con las tres FK

`Vende(vendedor, producto, cliente, fecha, cantidad)`. La PK depende de las cardinalidades. Si para un par (vendedor, producto) hay un único cliente, la PK es solo (vendedor, producto).

### Regla 9: generalización

| Estrategia | Tablas | Ventajas | Desventajas |
|---|---|---|---|
| **A. Una tabla por clase** | `Persona(dni, nombre)`, `Cliente(dni, saldo)`, `Empleado(dni, cargo)`, donde `dni` es PK y FK | Sin nulos, sirve para jerarquías solapadas | Joins para leer una persona completa |
| **B. Solo subclases** | `Cliente(dni, nombre, saldo)`, `Empleado(dni, nombre, cargo)` | Sin joins | Solo sirve si la jerarquía es **total** y **disjunta**; si es solapada, duplica datos |
| **C. Una sola tabla** | `Persona(dni, nombre, tipo, saldo, cargo)` | Simple, sin joins | Muchos nulos; las restricciones por tipo requieren `CHECK` |

### Resumen

| Elemento del DER | Resultado |
|---|---|
| Entidad fuerte | Tabla con su PK |
| Entidad débil | Tabla con PK = PK de la fuerte + discriminador |
| Atributo multivaluado | Tabla nueva (FK + valor) |
| 1:N | FK en el lado N |
| N:M | Tabla nueva con FK a ambas |
| 1:1 | FK `UNIQUE` en el lado obligatorio, o fusión |
| Recursiva | FK a la misma tabla, o tabla intermedia |
| Ternaria | Tabla con 3 FK |
| Generalización | 3 estrategias (A, B, C) |

---

## 3.11 Casos de cuestionario resueltos

**Red social: contactos entre usuarios.** Un usuario tiene muchos contactos, y cada contacto es otro usuario. Es una interrelación **recursiva N:M**:

```text
usuario(id, email, nickName, password)
contactos(idContacto1, idContacto2)      -- ambas FK -> usuario.id
```

Las opciones con `idContacto` dentro de `usuario` están mal, porque permiten un solo contacto por usuario (o repiten los datos del usuario).

**Árbol genealógico.** Cada persona tiene padre (y madre). Visto desde el hijo, es una **1:N recursiva**: un padre tiene muchos hijos y cada hijo tiene un padre. La FK va en el lado N, que es el hijo:

```text
personas(DNI, apellido, nombre, fechaNac, DNIPadre)   -- DNIPadre FK -> personas.DNI
```

Una tabla `padreshijos(DNIPadre, DNIHijo)` también funciona, pero es innecesaria para una 1:N y permitiría cargar dos padres. `personas(..., DNIHijo)` está mal, porque un padre con varios hijos no entra.

**Concesionaria: lista de precios por modelo.** Cada modelo pertenece a una marca, y cada lista de precios tiene una fecha de vigencia y un precio para cada modelo:

```text
Modelo(IDModelo, IDMarca, Nombre, Cilindrada, Potencia)   -- IDMarca FK -> Marca
Marca(IDMarca, Nombre)
ListaDePrecio(IDLista, FechaVigencia)
Precios(IDLista, IDModelo, Monto)                          -- PK (IDLista, IDModelo)
```

Poner `IDMarca` en `Precios` es redundante, porque la marca se deduce del modelo. Si `Modelo` no lleva `IDMarca`, se pierde la relación marca-modelo.

---

## 3.12 Errores frecuentes (lo que se penaliza)

1. **Poner FK en el DER.** El DER es **conceptual**: los vínculos se expresan con interrelaciones. Las FK aparecen recién al pasar a tablas.
2. **Modelar el sistema y no el dominio.** "El sistema registra..." no hace que SISTEMA sea una entidad.
3. **Grupos repetitivos:** `telefono1`, `telefono2`, `telefono3`, o `hijo1`, `hijo2`. Van en una tabla aparte.
4. **Perder el histórico** cuando el enunciado lo pide ("se deben guardar las modificaciones históricas", "montos históricos pagados"). Hace falta una entidad intermedia con fechas.
5. **Cardinalidades al revés.** Hay que escribir siempre las dos oraciones.
6. **Interrelaciones redundantes** que forman ciclos y se deducen de otras.
7. **Atributos en el lugar equivocado:** un atributo del vínculo puesto en una de las entidades de una N:M.
8. **Valores codificados como texto libre** cuando el enunciado pide reportar por ellos (estados, tipos, resultados).
9. **No escribir supuestos.** Sin supuestos, una cardinalidad discutible se toma como error.
10. **PK compuesta mal elegida** en tablas intermedias con historia: falta la fecha en la PK.

---

## Autoevaluación

<details>
<summary>1. ¿Cuál es la diferencia entre dependencia en existencia y en identificación? Da un ejemplo de cada una.</summary>

En **existencia**, la entidad débil no puede existir sin la fuerte, pero se identifica sola: un empleado (con CUIL) de una empresa. En **identificación**, además necesita la clave de la fuerte para identificarse: la habitación 101 del hotel X. Su PK es (id_hotel, numero).
</details>

<details>
<summary>2. Un alumno se inscribe en muchas materias y cada materia tiene muchos alumnos. Además se guarda la nota y la fecha de cada intento. ¿Cómo queda la tabla?</summary>

`Inscripcion(legajo, cod_materia, fecha, nota)`, con FK a `Alumno` y a `Materia`, y PK (legajo, cod_materia, fecha). La fecha va en la PK porque un alumno puede rendir la misma materia varias veces.
</details>

<details>
<summary>3. ¿Por qué `telefono1, telefono2, telefono3` es un mal diseño?</summary>

Es un grupo repetitivo, y viola la 1FN. Limita arbitrariamente la cantidad de teléfonos, produce nulos y obliga a buscar en tres columnas. Va en `Telefono(id_cliente, telefono)`.
</details>

<details>
<summary>4. ¿En qué caso una 1:1 conviene fusionarla en una sola tabla?</summary>

Cuando la participación es obligatoria de ambos lados y los datos se usan siempre juntos. Fusionar no genera nulos y ahorra un join.
</details>

<details>
<summary>5. En una jerarquía PERSONAS → CLIENTES / EMPLEADOS solapada, ¿se puede usar la estrategia "solo subclases"?</summary>

No. Si una persona es cliente y empleado a la vez, sus datos comunes quedarían duplicados en dos tablas y podrían volverse inconsistentes. Se usa una tabla por clase, o una sola tabla.
</details>

<details>
<summary>6. "El diario web debe guardar las modificaciones históricas de cada artículo". ¿Qué implica en el modelo?</summary>

Una entidad `VersionArticulo(id_articulo, nro_version, fecha, titulo, bajada, contenido, autor)`, débil por identificación respecto de ARTÍCULO. Sobrescribir los campos de ARTÍCULO pierde la historia.
</details>

---

# Unidad 4 · Dependencias funcionales y claves

> **Clases de la cátedra:** Clase 1 (definición, implicación y axiomas) y Clase 3 (clausura y recubrimiento minimal).
> **Lecturas:** Silberschatz cap. 8 · Ramakrishnan cap. 19 · Elmasri caps. 10 y 11 · Date, capítulo de dependencias funcionales · De Miguel, Piattini y Marcos (recubrimiento minimal).

**Objetivos de la unidad**

- Entender la dependencia funcional como restricción del diseño, no como propiedad de los datos cargados.
- Usar los axiomas de Armstrong para derivar dependencias.
- Calcular la clausura de un conjunto de atributos ($X^+$) y usarla para hallar **todas** las claves candidatas.
- Calcular el recubrimiento minimal (DEPm).

Esta unidad es la base matemática de la normalización (unidad 5). Sin dependencias funcionales no se puede decir si una tabla está en 3FN.

---

## 4.1 Definición

Sea $R$ un esquema de relación, y $X$ e $Y$ dos subconjuntos de atributos de $R$. Se dice que **$X$ determina funcionalmente a $Y$**, y se escribe $X \to Y$, si en **ninguna instancia aceptable** de $R$ pueden existir dos tuplas $t_1$ y $t_2$ tales que:

$$
t_1[X] = t_2[X] \quad \text{y} \quad t_1[Y] \neq t_2[Y]
$$

Dicho de otra forma: **si dos tuplas coinciden en $X$, entonces coinciden en $Y$**. Conociendo el valor de $X$ se conoce el valor de $Y$. Se dice que $X$ es el **determinante** (lado izquierdo, implicante) e $Y$ el **determinado** (lado derecho, implicado).

**Ejemplo** de la cátedra: `asignado(PILOTO, VUELO, HORA, FECHA)`.

| DF | Significado (supuesto semántico) |
|---|---|
| VUELO → HORA | Cada número de vuelo sale siempre a la misma hora. |
| PILOTO HORA FECHA → VUELO | Un piloto, en un día y hora dados, está en un solo vuelo. |
| VUELO FECHA → PILOTO | Cada vuelo, en un día dado, tiene un solo piloto. |

Y del ejemplo de tu apunte, `Auto(Patente, Dueño, Marca, Modelo)`: Patente → Marca, Modelo es razonable. Patente → Dueño solo vale si suponemos que el auto nunca cambia de dueño. **Las DF son decisiones de diseño** basadas en supuestos.

---

## 4.2 Las DF son una especificación, no una observación

> "Usualmente no preguntamos qué DF satisface una instancia de relación, sino que indicamos cuáles esperamos que sean satisfechas como parte del esquema de relación." (Cátedra)

- Una instancia **puede refutar** una DF: si encuentro dos tuplas con el mismo VUELO y distinta HORA, VUELO → HORA es falsa.
- Una instancia **no puede probar** una DF. Que en los datos de hoy ningún piloto repita nombre no significa que NOMBRE → PILOTO_ID valga para siempre.

```mermaid
flowchart LR
    subgraph TODAS["Todas las instancias posibles de R"]
        subgraph OK["Instancias que satisfacen X → Y"]
            i1["instancia válida"]
        end
        i2["instancia inválida: dos tuplas con igual X y distinto Y"]
    end
```

---

## 4.3 Tipos de dependencias

- **Trivial:** $X \to Y$ con $Y \subseteq X$. Siempre se cumple, como $AB \to A$, y no aporta información.
- **No trivial:** $Y \not\subseteq X$. La cátedra la define así: "aquella en la que el lado izquierdo no es un superconjunto del derecho".
- **Completamente no trivial:** $X \cap Y = \emptyset$.
- **Elemental:** no trivial, con un solo atributo a la derecha y sin atributos sobrantes a la izquierda. Es la forma que se usa en el recubrimiento minimal.

---

## 4.4 Implicación de dependencias

Si una relación debe satisfacer un conjunto $F$ de DF, puede que deba satisfacer necesariamente otra DF $X \to Y$ que no está en $F$. Se escribe $F \models X \to Y$ ("$F$ implica $X \to Y$").

**Ejemplo de la cátedra.** Dado VUELO → HORA, probemos que PILOTO VUELO → HORA:

1. Tomemos dos tuplas $t$ y $s$ con $t[\text{PILOTO VUELO}] = s[\text{PILOTO VUELO}]$.
2. En particular $t[\text{VUELO}] = s[\text{VUELO}]$.
3. Por VUELO → HORA, $t[\text{HORA}] = s[\text{HORA}]$.
4. Por lo tanto PILOTO VUELO → HORA.

**Moraleja:** agregar atributos a la izquierda de una DF válida da otra DF válida.

---

## 4.5 Axiomas de Armstrong

Son tres reglas de inferencia que permiten derivar todas las DF implicadas sin razonar con tuplas. Sean $X$, $Y$, $W$ y $Z$ conjuntos de atributos:

| Axioma | Regla |
|---|---|
| **1. Reflexividad** | Si $Y \subseteq X$, entonces $X \to Y$ (genera las triviales). |
| **2. Aumento** | Si $X \to Y$, entonces $XW \to YW$. |
| **3. Transitividad** | Si $X \to Y$ e $Y \to Z$, entonces $X \to Z$. |

Son:

- **Correctos** (*sound*): todo lo que derivan es efectivamente implicado por $F$.
- **Completos** (*complete*): toda DF implicada por $F$ se puede derivar con ellos.

### Reglas adicionales (se deducen de los axiomas)

| Regla | Enunciado |
|---|---|
| **Unión** | Si $X \to Y$ y $X \to Z$, entonces $X \to YZ$. |
| **Descomposición** | Si $X \to YZ$, entonces $X \to Y$ y $X \to Z$. |
| **Pseudotransitividad** | Si $X \to Y$ e $YW \to Z$, entonces $XW \to Z$. |

**Prueba de la unión** (de la cátedra):

1. $X \to Y$ (dada).
2. $X \to Z$ (dada).
3. $X \to XY$ (aumento de 1 con $X$: $XX \to XY$, y $XX = X$).
4. $XY \to ZY$ (aumento de 2 con $Y$).
5. $X \to ZY$ (transitividad de 3 y 4). ∎

**Prueba de la descomposición:**

1. $X \to YZ$ (dada).
2. $YZ \to Y$ (reflexividad, porque $Y \subseteq YZ$).
3. $X \to Y$ (transitividad de 1 y 2). Lo mismo para $Z$. ∎

**Prueba de la pseudotransitividad:**

1. $X \to Y$ (dada).
2. $XW \to YW$ (aumento con $W$).
3. $YW \to Z$ (dada).
4. $XW \to Z$ (transitividad de 2 y 3). ∎

> **Cuidado:** **no** vale descomponer el lado **izquierdo**. De $AB \to C$ **no** se deduce $A \to C$.

---

## 4.6 Clausuras

### Clausura de un conjunto de DF: $F^+$

$F^+$ es $F$ más todas las DF que pueden derivarse de $F$. Si $F \models X \to Y$, entonces $X \to Y \in F^+$.

Calcular $F^+$ completo es impracticable: con $n$ atributos hay del orden de $2^n \times 2^n$ DF posibles. Por eso, en la práctica, se usa la clausura de **atributos**.

### Clausura de un conjunto de atributos: $X^+$

$X^+$ es el **mayor** conjunto $Z$ tal que $X \to Z \in F^+$: **todo lo que $X$ determina**.

**Algoritmo** (lineal en el tamaño de $F$):

```text
función clausura(X, F):
    resultado ← X
    repetir
        cambió ← falso
        para cada DF (W → Z) en F:
            si W ⊆ resultado y Z ⊄ resultado:
                resultado ← resultado ∪ Z
                cambió ← verdadero
    hasta que cambió = falso
    devolver resultado
```

**Ejemplo.** $R(A, B, C, D, E)$ y $F = \{A \to BC,\ CD \to E,\ B \to D,\ E \to A\}$. Calculemos $A^+$:

| Paso | DF aplicada | Resultado |
|---|---|---|
| inicio | | {A} |
| 1 | A → BC | {A, B, C} |
| 2 | B → D | {A, B, C, D} |
| 3 | CD → E | {A, B, C, D, E} |
| 4 | E → A (no agrega nada) | {A, B, C, D, E} |

Como $A^+ = R$, **$A$ es superclave** (y, por ser un solo atributo, es clave).

### Para qué sirve $X^+$

| Pregunta | Cómo se responde |
|---|---|
| ¿Vale $X \to Y$? | Calcular $X^+$ y ver si $Y \subseteq X^+$. |
| ¿$X$ es superclave? | Ver si $X^+ = R$. |
| ¿$X$ es clave? | $X^+ = R$, y para todo atributo $A \in X$, $(X - A)^+ \neq R$. |
| ¿Dos conjuntos de DF son equivalentes? | Cada DF de uno se deduce del otro, y viceversa. |

---

## 4.7 Cálculo de todas las claves candidatas

Recordemos la definición de la cátedra: $X$ es clave de $R$ si (1) $X \to R$ y (2) ningún subconjunto propio $Z \subset X$ cumple $Z \to R$.

### Clasificación de atributos (atajo)

Antes de probar combinaciones, se clasifica cada atributo según dónde aparece en $F$, que debe tener los lados derechos de un solo atributo:

| Clase | Aparece | Consecuencia |
|---|---|---|
| **I** (izquierda) | solo a la izquierda | Está en **todas** las claves, porque nada lo determina. |
| **N** (ninguno) | en ninguna DF | Está en **todas** las claves. |
| **D** (derecha) | solo a la derecha | No está en **ninguna** clave, porque siempre lo determina otro. |
| **A** (ambos) | a izquierda y derecha | Puede o no estar; hay que probar. |

### Algoritmo

```text
función claves(R, F):
    núcleo ← atributos de clase I ∪ clase N
    si clausura(núcleo, F) = R:
        devolver { núcleo }                 -- clave única
    candidatos ← atributos de clase A
    claves ← ∅
    para k = 1 hasta |candidatos|:          -- probar de menor a mayor tamaño
        para cada subconjunto S de candidatos con |S| = k:
            X ← núcleo ∪ S
            si ninguna clave ya encontrada está contenida en X
               y clausura(X, F) = R:
                claves ← claves ∪ { X }
    devolver claves
```

Probar de menor a mayor garantiza la **minimalidad**: si un conjunto contiene una clave ya encontrada, es superclave pero no clave.

**Ejemplo 1 (clave única).** $R(A, B, C, D, E, G)$ con $F = \{A \to B,\ BC \to D,\ D \to E\}$.

- Clase I: A, C. Clase N: G. Clase D: E. Clase A: B, D.
- Núcleo = {A, C, G}. $\{A, C, G\}^+$: A → B da {A,C,G,B}; BC → D da +D; D → E da +E. Resultado: $R$.
- **Única clave: {A, C, G}.**

**Ejemplo 2 (varias claves).** $R(A, B, C, D, E)$ con $F = \{A \to BC,\ CD \to E,\ B \to D,\ E \to A\}$.

- Todos los atributos son de clase A, así que el núcleo es vacío y hay que probar.
- Tamaño 1: $A^+ = R$ ✓, $E^+ = \{E, A, B, C, D\} = R$ ✓, $B^+ = \{B, D\}$ ✗, $C^+ = \{C\}$ ✗, $D^+ = \{D\}$ ✗.
- Tamaño 2, sin contener A ni E: $BC^+ = \{B, C, D, E, A\}$ ✓, $CD^+ = \{C, D, E, A, B\}$ ✓, $BD^+ = \{B, D\}$ ✗.
- Tamaño 3: todo conjunto sin A ni E que contenga BC o CD ya es superclave; {B, C, D} contiene a BC, no es mínimo.
- **Claves candidatas: {A}, {E}, {B, C}, {C, D}.** Atributos primos: todos.

---

## 4.8 Recubrimiento minimal (DEPm)

Definición de la cátedra: "es el conjunto mínimo de dependencias funcionales desde el cual se puede implicar cualquier otra dependencia funcional de la relación". Otros nombres: cubrimiento mínimo, cubrimiento canónico.

Un conjunto $F_m$ es **recubrimiento minimal** de $F$ si es equivalente a $F$ ($F_m^+ = F^+$) y cumple:

1. **Todos los implicados son elementales**: un solo atributo a la derecha.
2. **No hay atributos extraños** a la izquierda. $A$ es extraño en $XA \to Y$ si $X \to Y$ se puede implicar del conjunto.
3. **Ninguna DF es redundante**: ninguna se puede implicar del resto.

### Algoritmo (el orden de los pasos importa)

```text
función recubrimiento_minimal(F):
    -- Paso 1: lados derechos elementales (descomposición)
    G ← ∅
    para cada (X → A1 A2 ... Ak) en F:
        agregar X → A1, X → A2, ..., X → Ak a G

    -- Paso 2: eliminar atributos extraños del lado izquierdo
    para cada (X → A) en G con |X| > 1:
        para cada atributo B en X:
            si A ∈ clausura(X − {B}, G):     -- B no hace falta
                reemplazar (X → A) por ((X − {B}) → A) en G
                X ← X − {B}

    -- Paso 3: eliminar DF redundantes
    para cada (X → A) en G:
        si A ∈ clausura(X, G − {X → A}):     -- se deduce de las demás
            quitar (X → A) de G

    devolver G
```

¿Por qué los extraños antes que las redundantes? Porque al achicar un lado izquierdo, una DF puede volverse redundante (o dejar de serlo). Hacerlo al revés puede dejar un conjunto que no es mínimo.

### Ejemplo resuelto

$F = \{A \to BC,\ B \to C,\ A \to B,\ AB \to C\}$

**Paso 1 (descomponer):** $\{A \to B,\ A \to C,\ B \to C,\ A \to B,\ AB \to C\}$. Sin duplicados: $\{A \to B,\ A \to C,\ B \to C,\ AB \to C\}$.

**Paso 2 (extraños en $AB \to C$):**

- ¿$B$ es extraño? $A^+ = \{A, B, C\}$ contiene a C, así que sí: $AB \to C$ se reduce a $A \to C$, que ya está.
- Queda $\{A \to B,\ A \to C,\ B \to C\}$.

**Paso 3 (redundantes):**

- ¿$A \to B$ es redundante? Sin ella, $A^+ = \{A, C\}$, que no contiene B. No es redundante.
- ¿$A \to C$ es redundante? Sin ella, $A^+ = \{A, B, C\}$ (por A → B y B → C). **Sí, se elimina.**
- ¿$B \to C$ es redundante? Sin ella, $B^+ = \{B\}$. No es redundante.

**Resultado:** $F_m = \{A \to B,\ B \to C\}$.

> El recubrimiento minimal **no es único**: según el orden en que se recorren las DF, se pueden obtener resultados distintos, todos válidos y equivalentes.

---

## 4.9 Proyección de dependencias

Al descomponer $R$ en $R_1$ y $R_2$ (unidad 5) hay que saber qué DF valen en cada parte. La **proyección** de $F$ sobre $R_i$ es:

$$
F_{R_i} = \{\, X \to Y \in F^+ \ :\ X \cup Y \subseteq R_i \,\}
$$

**Cuidado:** no alcanza con mirar las DF de $F$ que "entran" en $R_i$; hay que considerar también las **derivadas**. Método práctico: para cada subconjunto $X \subseteq R_i$, calcular $X^+$ con $F$ y quedarse con $X \to (X^+ \cap R_i)$.

**Ejemplo:** $R(A, B, C)$, $F = \{A \to B,\ B \to C\}$, $R_1(A, C)$. Ninguna DF de $F$ entra en $R_1$, pero $A \to C$ es derivada y **sí** vale en $R_1$.

---

## Trampas frecuentes

- **"Una dependencia funcional trivial es aquella que tiene del lado izquierdo una clave foránea"**: **falso**. Trivial significa que el lado derecho está contenido en el izquierdo.
- **Una instancia no prueba una DF.** Solo puede refutarla.
- **Descomponer la izquierda está prohibido:** $AB \to C$ no implica $A \to C$.
- **Superclave ≠ clave:** hay que verificar la minimalidad quitando de a un atributo.
- **"Las dependencias funcionales son un caso especial de las multivaluadas"**: **verdadero** (unidad 5). Toda DF $X \to Y$ implica la DMV $X \twoheadrightarrow Y$.

---

## Autoevaluación

<details>
<summary>1. Con F = {AB → C, C → D, D → A}, ¿vale B C → A?</summary>

$\{B, C\}^+ = \{B, C, D, A\}$ (C → D y D → A). Contiene A, así que **sí** vale.
</details>

<details>
<summary>2. Hallar todas las claves de R(A, B, C, D) con F = {AB → C, C → D, D → A}.</summary>

Clase I: B. Clase A: A, C, D. B está en toda clave, y $B^+ = \{B\}$, que no alcanza.
Con un atributo más: $AB^+ = \{A, B, C, D\}$ ✓, $BC^+ = \{B, C, D, A\}$ ✓, $BD^+ = \{B, D, A, C\}$ ✓.
**Claves: {A, B}, {B, C}, {B, D}.**
</details>

<details>
<summary>3. Recubrimiento minimal de F = {A → BC, B → A, AB → C, C → A}.</summary>

Paso 1: {A → B, A → C, B → A, AB → C, C → A}.
Paso 2: en AB → C, $A^+ = \{A, B, C\}$ contiene C, así que B es extraño y queda A → C, que ya está.
Paso 3: ¿A → C es redundante? Sin ella, $A^+ = \{A, B\}$. No. ¿A → B? Sin ella, $A^+ = \{A, C\}$. No. B → A y C → A tampoco son redundantes.
**$F_m = \{A \to B,\ A \to C,\ B \to A,\ C \to A\}$.**
</details>

<details>
<summary>4. ¿Por qué los atributos que solo aparecen a la derecha no forman parte de ninguna clave?</summary>

Porque siempre son determinados por otros atributos. Si estuvieran en una clave, se podrían quitar y la clave seguiría determinando todo, lo que contradice la minimalidad.
</details>

---

# Unidad 5 · Diseño relacional y normalización

> **Clase de la cátedra:** Clase 3, "Diseño de Bases de Datos Relacionales" (Algorry).
> **Lecturas:** Silberschatz cap. 8 · Ramakrishnan cap. 19 · Elmasri caps. 10 y 11 (algoritmos) · Date, capítulos de normalización · De Miguel, Piattini y Marcos (dependencias jerárquicas, método de normalización).
> **Requisito:** Unidad 4 (dependencias funcionales, clausura, claves, recubrimiento minimal).

**Objetivos de la unidad**

- Reconocer las anomalías que produce un mal diseño.
- Decidir si una descomposición es **sin pérdida** y si **preserva dependencias**.
- Determinar en qué forma normal está una relación: 1FN, 2FN, 3FN, FNBC, 4FN o 5FN.
- Aplicar los algoritmos de síntesis a 3FN y de descomposición a FNBC.

---

## 5.1 Para qué normalizar

**Normalización:** proceso de lograr que los esquemas de relación cumplan con las formas normales. Objetivos (cátedra):

- Eliminar ciertos tipos de **redundancia**.
- Eliminar ciertas **anomalías de actualización**.
- Producir un "buen" diseño del mundo real.
- Simplificar la imposición de reglas de integridad.

**¿Cómo?** Mediante la **descomposición sin pérdidas**: partir una relación en varias más chicas sin perder información.

La conclusión de la cátedra lo resume: **"Todo campo no clave debe contener información referida a la clave"**. La versión popular: *"la clave, toda la clave y nada más que la clave"*.

---

## 5.2 Las anomalías

Ejemplo de la cátedra: `Personal(EMPID, DEPTO, PORCTRA, NOMBRE, CALLE)`, con clave {EMPID, DEPTO}.

| EMPID | DEPTO | PORCTRA | NOMBRE | CALLE |
|---|---|---|---|---|
| 2801 | Compras | 30 | Suarez | Las Magnolias |
| 2801 | Personal | 70 | Suarez | Las Magnolias |
| 3202 | Logística | 10 | Antonini | Sucre |
| 3202 | Administración | 50 | Antonini | Sucre |
| 3202 | Compras | 40 | Antonini | Sucre |

| Anomalía | Qué pasa |
|---|---|
| **Redundancia** | El nombre y la calle del empleado se repiten en cada departamento donde trabaja. |
| **De modificación** | Si Antonini se muda, hay que actualizar 3 filas. Si se actualiza solo una, el dato queda **inconsistente**. |
| **De inserción** | No se puede registrar un empleado nuevo hasta que tenga departamento, porque DEPTO es parte de la clave y no puede ser `NULL`. |
| **De borrado** | Si el empleado deja de tener departamento asignado, desaparecen también su nombre y su calle. |

**Solución:** descomponer en `Personal(EMPID, NOMBRE, CALLE)` y `AsignadoA(EMPID, DEPTO, PORCTRA)`.

---

## 5.3 Descomposición sin pérdida

Una **descomposición** de $R$ es un conjunto de esquemas $\{R_1, \ldots, R_n\}$ con $R_1 \cup \cdots \cup R_n = R$. Cada $r_i = \pi_{R_i}(r)$.

Es **sin pérdida** (*lossless join*) si, para toda instancia válida $r$:

$$
r = \pi_{R_1}(r) \bowtie \pi_{R_2}(r) \bowtie \cdots \bowtie \pi_{R_n}(r)
$$

La junta siempre recupera **al menos** las tuplas originales. Lo que puede pasar es que aparezcan tuplas **de más**, llamadas **espurias**. Se le dice "con pérdida" porque se pierde la información de cuáles combinaciones eran reales.

### Ejemplo de pérdida

`Inscripto(ALUMNO, MATERIA, PROFESOR)`, descompuesta mal en `A(ALUMNO, MATERIA)` y `B(MATERIA, PROFESOR)`, cuando una materia tiene varios profesores (comisiones):

| ALUMNO | MATERIA | PROFESOR |
|---|---|---|
| Ana | BD | Pérez |
| Juan | BD | Gómez |

Al juntar A y B por MATERIA salen 4 tuplas: Ana-BD-Pérez, **Ana-BD-Gómez**, **Juan-BD-Pérez**, Juan-BD-Gómez. Las dos marcadas son espurias: ya no se sabe quién cursa con quién.

### Test para descomposiciones binarias (teorema de Heath)

La descomposición de $R$ en $R_1$ y $R_2$ es sin pérdida **si y solo si** el atributo común determina a alguna de las dos partes:

$$
(R_1 \cap R_2) \to R_1 \quad \text{o} \quad (R_1 \cap R_2) \to R_2 \quad \text{(en } F^+\text{)}
$$

**Intuición:** el atributo común tiene que ser **clave** de al menos una de las partes, para que cada tupla de un lado se combine con **una sola** del otro.

- `Personal(EMPID, NOMBRE, CALLE)` + `AsignadoA(EMPID, DEPTO, PORCTRA)`: el común es EMPID, y EMPID → NOMBRE, CALLE. **Sin pérdida** ✓.
- `A(ALUMNO, MATERIA)` + `B(MATERIA, PROFESOR)`: el común es MATERIA, que no determina ni a ALUMNO ni a PROFESOR. **Con pérdida** ✗.

### Test general: algoritmo de la tabla (*chase*)

Para descomposiciones en más de dos partes:

```text
función sin_perdida(R = {A1..An}, descomposición {R1..Rk}, F):
    crear matriz M de k filas × n columnas
    para cada fila i, columna j:
        M[i][j] ← "a_j"   si Aj ∈ Ri        -- símbolo distinguido
                  "b_ij"  si no              -- símbolo no distinguido
    repetir
        para cada (X → Y) en F:
            para cada par de filas que coinciden en todas las columnas de X:
                igualar sus valores en las columnas de Y
                (si uno es "a_j", ambos pasan a "a_j"; si no, al de menor índice)
    hasta que no haya cambios
    devolver (existe una fila completamente "a")
```

Si al final alguna fila quedó con todos los símbolos distinguidos `a`, la descomposición es sin pérdida.

---

## 5.4 Preservación de dependencias

Una descomposición **preserva las dependencias** si las DF que valen en cada parte alcanzan para deducir todas las originales:

$$
(F_{R_1} \cup F_{R_2} \cup \cdots \cup F_{R_n})^+ = F^+
$$

**¿Por qué importa?** Si una DF no queda dentro de ninguna tabla, para verificarla en cada `INSERT` hay que hacer un **join**. En la práctica nadie lo hace, y la restricción se termina violando.

**Ejemplo clásico de pérdida de dependencias:** `Dicta(ESTUDIANTE, MATERIA, PROFESOR)` con:

- ESTUDIANTE MATERIA → PROFESOR (en cada materia, un alumno tiene un solo profesor).
- PROFESOR → MATERIA (cada profesor dicta una sola materia).

Si se descompone en `(PROFESOR, MATERIA)` y `(ESTUDIANTE, PROFESOR)`, la descomposición es sin pérdida (PROFESOR → MATERIA), pero **ESTUDIANTE MATERIA → PROFESOR ya no se puede verificar en ninguna de las dos tablas**.

---

## 5.5 Las formas normales

```mermaid
flowchart TB
    subgraph F1["1FN: valores atómicos"]
        subgraph F2["2FN: sin dependencias parciales"]
            subgraph F3["3FN: sin dependencias transitivas"]
                subgraph FB["FNBC: todo determinante es superclave"]
                    subgraph F4["4FN: sin DMV no triviales"]
                        F5["5FN: sin dependencias de junta no implicadas"]
                    end
                end
            end
        end
    end
```

Cada forma normal **incluye** a las siguientes: una relación en 3FN está también en 2FN y en 1FN.

### Primera forma normal (1FN)

> **Definición de Codd:** la relación no debe tener atributos no atómicos. **Otra formulación:** no debe tener **grupos repetitivos**.

Ejemplos de la cátedra que **violan** la 1FN:

| NOMBRE | CIUDAD |
|---|---|
| Pérez | Córdoba |
| Martínez | **Córdoba, La Rioja** |

Hay un valor compuesto en una celda.

| Idcliente | telefono1 | telefono2 | telefono3 |
|---|---|---|---|
| 523 | 4444444 | 4222222 | 68888888 |
| 123 | 4666666 | NULL | NULL |

Este es un **grupo repetitivo**: limita la cantidad de teléfonos, genera nulos y obliga a buscar en tres columnas.

**Solución:** una fila por valor, en una tabla aparte: `A_vivido_en(NOMBRE, CIUDAD)` con PK compuesta, y `Telefono(Idcliente, telefono)`.

> La atomicidad es "a criterio del diseño". Una fecha se puede partir en día, mes y año, pero si siempre se usa entera, es atómica para ese diseño.

### Segunda forma normal (2FN)

> Un esquema está en 2FN si está en 1FN y **ningún atributo no primo depende funcionalmente de solo una parte de una clave candidata**. (Cátedra: "ningún atributo no clave es funcionalmente dependiente de solo una parte de la clave".)

- **Dependencia completa:** $X \to A$ donde ningún subconjunto propio de $X$ determina a $A$.
- **Dependencia parcial:** $X \to A$ con $X$ clave, pero algún $Z \subset X$ ya cumple $Z \to A$.

**Ejemplo:** en `Personal(EMPID, DEPTO, PORCTRA, NOMBRE, CALLE)`, la clave es {EMPID, DEPTO} y EMPID → NOMBRE, CALLE. NOMBRE depende de **parte** de la clave, así que viola la 2FN.

**Solución:** sacar la dependencia parcial a su propia tabla: `Personal(EMPID, NOMBRE, CALLE)` y `AsignadoA(EMPID, DEPTO, PORCTRA)`.

> **Atajo:** si todas las claves candidatas tienen **un solo atributo**, la relación (en 1FN) está automáticamente en 2FN. Las dependencias parciales solo existen con claves compuestas.

### Tercera forma normal (3FN)

> **Cátedra:** está en 3FN si está en 2FN y **ningún atributo no clave depende funcionalmente de otro atributo no clave** (no hay dependencias **transitivas**).

**Definición formal** (más general y la que se usa en los algoritmos): $R$ está en 3FN si para toda DF no trivial $X \to A$ en $F^+$ se cumple **al menos una** de estas condiciones:

1. $X$ es **superclave** de $R$, o
2. $A$ es **primo** (pertenece a alguna clave candidata).

**Ejemplo de la cátedra:** `Personal(EMPID, NOMBRE, CODPOS, CIUDAD)` con EMPID → CODPOS y CODPOS → CIUDAD. CIUDAD depende de la clave **transitivamente** a través de CODPOS, y CODPOS no es clave: viola la 3FN.

- **Anomalía:** si cambia la ciudad de un código postal, hay que actualizar a todos los empleados con ese código.
- **Solución:** `Personal(EMPID, NOMBRE, CODPOS)` y `CodigosPostales(CODPOS, CIUDAD)`.

### Forma normal de Boyce-Codd (FNBC)

> **Cátedra:** un esquema está en FNBC **si y solo si toda dependencia funcional no trivial tiene como lado izquierdo una clave candidata** (formalmente: una **superclave**).

La diferencia con la 3FN es que la FNBC **elimina la excepción** "o $A$ es primo". La FNBC es más estricta.

**Ejemplo de la cátedra:** `Cursado(ESTUDIANTE, MATERIA, PROFESOR)` con:

- PROFESOR → MATERIA (un profesor dicta solo una materia).
- MATERIA → PROFESOR (una materia es dictada por un solo profesor).
- Claves candidatas: {ESTUDIANTE, MATERIA} y {ESTUDIANTE, PROFESOR}.

Está en 3FN: en PROFESOR → MATERIA, MATERIA es primo; en MATERIA → PROFESOR, PROFESOR es primo. **No** está en FNBC: PROFESOR no es superclave ($\{\text{PROFESOR}\}^+ = \{\text{PROFESOR, MATERIA}\}$).

**Solución:** `Cursado(ESTUDIANTE, PROFESOR)` y `Materia(MATERIA, PROFESOR)`. O bien `Cursado(ESTUDIANTE, MATERIA)` y `Materia(MATERIA, PROFESOR)`.

### 3FN vs. FNBC: el compromiso

| Propiedad | Síntesis a 3FN | Descomposición a FNBC |
|---|---|---|
| Sin pérdida | Siempre ✓ | Siempre ✓ |
| Preserva dependencias | Siempre ✓ | **No siempre** ✗ |
| Elimina toda redundancia por DF | Casi (queda la de los atributos primos) | Sí ✓ |

Por eso, en la práctica, el objetivo habitual es **3FN**. Se va a FNBC cuando no se pierden dependencias.

---

## 5.6 Algoritmos de normalización

### Síntesis a 3FN (algoritmo de Bernstein)

```text
función sintesis_3FN(R, F):
    Fm ← recubrimiento_minimal(F)                    -- Unidad 4
    esquemas ← ∅
    agrupar las DF de Fm por lado izquierdo:
        para cada determinante X con X → A1, ..., X → Ak:
            esquemas ← esquemas ∪ { X ∪ {A1..Ak} }
    si ningún esquema contiene una clave candidata de R:
        esquemas ← esquemas ∪ { una clave candidata de R }   -- garantiza sin pérdida
    eliminar los esquemas contenidos en otro esquema
    devolver esquemas
```

El resultado está en 3FN, es sin pérdida y preserva las dependencias.

### Descomposición a FNBC

```text
función descomponer_FNBC(R, F):
    resultado ← { R }
    mientras exista Ri en resultado que no esté en FNBC:
        elegir X → Y no trivial que vale en Ri, con X no superclave de Ri
        Y ← X⁺ ∩ Ri − X                     -- tomar todo lo que X determina dentro de Ri
        reemplazar Ri por:
            R1 = X ∪ Y                       -- X es clave de R1
            R2 = Ri − Y                      -- conserva X para poder juntar
    devolver resultado
```

Cada paso es sin pérdida por el teorema de Heath: el común es $X$, y $X \to R_1$. Puede perder dependencias.

---

## 5.7 Más allá de las DF: dependencias multivaluadas y 4FN

### El problema

Ejemplo de la cátedra: `Profesional(NOMBRE, TITULO, IDIOMA)`. Una persona tiene varios títulos y habla varios idiomas, y **títulos e idiomas son independientes entre sí**.

| NOMBRE | TITULO | IDIOMA |
|---|---|---|
| Pedro | Ingeniero | Inglés |
| Pedro | Agrimensor | Francés |
| Pedro | Ingeniero | Francés |
| Pedro | Agrimensor | Inglés |
| Mario | Abogado | Inglés |
| Mario | Abogado | Portugués |

No hay ninguna DF no trivial: la clave es toda la relación y está en **FNBC**. Sin embargo, hay redundancia: para que no parezca que Pedro "habla francés solo como agrimensor", hay que cargar **todas las combinaciones** (producto cartesiano de títulos por idiomas).

Problemas (cátedra), por los "múltiples criterios de registración":

- Si hay repeticiones, las actualizaciones deben hacerse en múltiples registros y pueden quedar inconsistencias.
- Para insertar una profesión o un idioma nuevo, hay que conocer el criterio adoptado: buscar un lugar en blanco o insertar múltiples registros para aparearlos con los existentes.
- Una eliminación puede involucrar varias búsquedas y varios borrados.

### Dependencia multivaluada (DMV)

> Si $R$ es un esquema y $XY \subseteq R$, la **dependencia multivaluada** $X \twoheadrightarrow Y$ ($X$ multidetermina a $Y$) es una restricción según la cual, para cada valor de $X$, existe un **conjunto bien definido** de valores de $Y$, y ese conjunto es **independiente del resto** de los atributos $R - XY$. (Cátedra)

**Definición formal:** $X \twoheadrightarrow Y$ vale si, para todo par de tuplas $t_1$ y $t_2$ con $t_1[X] = t_2[X]$, existe una tupla $t_3$ con:

$$
t_3[X] = t_1[X], \quad t_3[Y] = t_1[Y], \quad t_3[R - XY] = t_2[R - XY]
$$

Es decir: si están (Pedro, Ingeniero, Inglés) y (Pedro, Agrimensor, Francés), también tiene que estar (Pedro, Ingeniero, Francés).

**Propiedades:**

- **Trivial** si $Y \subseteq X$ o $X \cup Y = R$.
- **Complementación:** si $X \twoheadrightarrow Y$, entonces $X \twoheadrightarrow R - X - Y$.
- **Toda DF es una DMV:** si $X \to Y$, entonces $X \twoheadrightarrow Y$, porque el "conjunto" de valores tiene un solo elemento. Por eso "las DF son un caso especial de las DMV" es verdadero.

### Dependencia jerárquica

Es la terminología de la escuela española que usa la cátedra:

> $X \twoheadrightarrow Y \mid Z$ ($X$ multidetermina **jerárquicamente** a $Y$ y a $Z$) si $X \twoheadrightarrow Y$, $X \twoheadrightarrow Z$, e $Y$ es independiente de $Z$.

Es la forma de escribir juntas las dos DMV complementarias. En el ejemplo: NOMBRE ↠ TITULO | IDIOMA.

### Cuarta forma normal (4FN)

> $R$ está en **4FN** si, para toda DMV no trivial $X \twoheadrightarrow Y$, $X$ es **superclave** de $R$. (Cátedra: "para toda dependencia multivaluada de la DJ no trivial de la forma $X \twoheadrightarrow Y$, $X$ es una clave candidata de $R$".)

**Teorema de Fagin:** $R(X, Y, Z)$ se descompone sin pérdida en $(X, Y)$ y $(X, Z)$ **si y solo si** $X \twoheadrightarrow Y$ (o, lo que es lo mismo, $X \twoheadrightarrow Z$).

**Solución del ejemplo:** `TituloProfesional(NOMBRE, TITULO)` e `Idioma(NOMBRE, IDIOMA)`.

---

## 5.8 Dependencias de junta y 5FN

### Dependencia de junta (DJ)

> $R$ tiene una **dependencia de junta** $\bowtie(R_1, R_2, \ldots, R_n)$ si se puede descomponer **sin pérdida** en esas proyecciones: $r = \pi_{R_1}(r) \bowtie \pi_{R_2}(r) \bowtie \cdots \bowtie \pi_{R_n}(r)$. (Cátedra)

Una DMV es una DJ con dos componentes. Las DJ con **tres o más** componentes capturan restricciones "cíclicas" que ninguna DMV expresa.

### Quinta forma normal (5FN)

> Una tabla está en 5FN si no existe una dependencia de junta en la que los $R_i$ no sean triviales o claves de $R$. Es decir: toda DJ está **implicada por las claves candidatas**. También se la llama forma normal de proyección-junta (FNPJ).

**Ejemplo de la cátedra.** Por la semántica del problema se cumple la **regla cíclica**: si el vendedor V representa a la marca M, la marca M fabrica el tipo de producto T, y el vendedor V vende ese tipo T, **entonces** V vende productos tipo T de la marca M.

`Ventas(VENDEDOR, MARCA, TIPO)`:

| VENDEDOR | MARCA | TIPO |
|---|---|---|
| Juan | Fiat | Camión |
| Juan | Ford | Camión |
| Juan | Chevrolet | Camión |
| Pedro | Chevrolet | Camioneta |

Se descompone en **tres** tablas:

| Repres | | | Vende | | | Fabrica | |
|---|---|---|---|---|---|---|---|
| **VENDEDOR** | **MARCA** | | **VENDEDOR** | **TIPO** | | **MARCA** | **TIPO** |
| Juan | Fiat | | Juan | Camión | | Fiat | Camión |
| Juan | Ford | | Pedro | Camioneta | | Ford | Camión |
| Juan | Chevrolet | | | | | Chevrolet | Camión |
| Pedro | Chevrolet | | | | | Chevrolet | Camioneta |

- Juntando **dos** de ellas aparecen tuplas espurias. Por ejemplo, Repres ⋈ Fabrica da (Juan, Chevrolet, Camioneta), y Juan no vende camionetas.
- Juntando **las tres**, se recupera exactamente la original.

Las DJ son raras en la práctica. Su utilidad es completar la teoría: **la 5FN es la forma normal "final" respecto de proyecciones y juntas**.

---

## 5.9 Método de normalización de la cátedra

1. Determinar las DF, las DMV, las dependencias jerárquicas y las de junta.
2. Calcular el **DEPm** (recubrimiento minimal).
3. Calcular las **claves candidatas**.
4. Determinar la **forma normal** en que está la relación.
5. Agrupar las DF que tienen el mismo implicante (o implicantes equivalentes), obtener proyecciones independientes y descomponer.
6. Tratar las DMV y las dependencias jerárquicas.
7. Tratar las dependencias de junta: descomponer si no están implicadas por la clave.
8. **Repetir** con las relaciones resultantes hasta lograr el nivel de normalización deseado.

### Ejemplo completo resuelto

`Prestamo(nro_socio, nombre_socio, domicilio, cod_libro, titulo, autor, nacionalidad_autor, fecha_retiro, fecha_vence)`

**Supuestos y DF:**

1. nro_socio → nombre_socio, domicilio.
2. cod_libro → titulo, autor (un autor por libro, supuesto simplificador).
3. autor → nacionalidad_autor.
4. nro_socio, cod_libro, fecha_retiro → fecha_vence.

**Paso 2 (DEPm):** se descomponen los lados derechos. No hay atributos extraños: en la DF 4, ningún subconjunto propio de {nro_socio, cod_libro, fecha_retiro} determina fecha_vence. No hay DF redundantes.

**Paso 3 (claves):**

- Clase I: nro_socio, cod_libro, fecha_retiro.
- Clase D: nombre_socio, domicilio, titulo, nacionalidad_autor, fecha_vence.
- Clase A: autor.
- Núcleo = {nro_socio, cod_libro, fecha_retiro}. Su clausura es todo $R$, así que es la **clave única**.

**Paso 4 (forma normal):**

- 1FN: sí (valores atómicos).
- 2FN: **no**. nombre_socio depende solo de nro_socio, que es parte de la clave, y titulo depende solo de cod_libro.

**Paso 5 (descomposición por síntesis):**

| Determinante | Esquema |
|---|---|
| nro_socio | `Socio(nro_socio, nombre_socio, domicilio)` |
| cod_libro | `Libro(cod_libro, titulo, autor)` |
| autor | `Autor(autor, nacionalidad_autor)` |
| nro_socio, cod_libro, fecha_retiro | `Prestamo(nro_socio, cod_libro, fecha_retiro, fecha_vence)` |

`Prestamo` contiene la clave, así que la descomposición es sin pérdida. Cada esquema tiene un único determinante, que es su clave, así que todos están en **FNBC**. No hay DMV, así que también están en 4FN.

**Verificación de la 3FN en `Libro`:** antes de separar `Autor`, `Libro(cod_libro, titulo, autor, nacionalidad_autor)` violaba la 3FN por la transitividad cod_libro → autor → nacionalidad_autor. Por eso aparece la tabla `Autor`.

---

## 5.10 Desnormalización

A veces se **viola a propósito** una forma normal por rendimiento: se guarda el total de una factura (un atributo derivado), o se copia el nombre del cliente en la factura para no hacer joins en los reportes.

- **Ventaja:** menos joins, lecturas más rápidas.
- **Costo:** redundancia que hay que mantener consistente, con triggers o en la aplicación.
- **Regla:** primero normalizar, después desnormalizar **con medición y documentación**. Nunca diseñar desnormalizado por descuido.

Las bases NoSQL (unidad 17) hacen de esta idea su principio de diseño.

---

## Trampas frecuentes

- **"El cumplimiento de una FN por parte de una relación es independiente del cumplimiento o no de las FN por otras relaciones de la misma base"**: **verdadero**. La forma normal es una propiedad de **cada** relación con sus dependencias.
- **"En `empleado(Legajo, Nombre, Apellido, Telefono)`, donde un empleado puede tener más de un teléfono, la clave será Legajo"**: **falso**. Si hay varios teléfonos por empleado, Legajo no identifica la fila: la clave sería {Legajo, Telefono}. Y el diseño correcto separa los teléfonos en otra tabla.
- **"Una relación en FNBC no tiene redundancia"**: falso en general. Puede tener redundancia por DMV, que es lo que ataca la 4FN.
- **"Para pasar a 2FN alcanza con que la clave sea simple"**: con clave simple (y 1FN), **sí** se está en 2FN. Pero eso no dice nada sobre la 3FN.
- **3FN vs. FNBC:** la diferencia está **solo** en las DF cuyo lado derecho es un atributo primo.
- **Normalizar ≠ partir todo:** cada descomposición tiene que ser **sin pérdida**.

---

## Autoevaluación

<details>
<summary>1. R(A, B, C, D) con F = {AB → C, C → D}. ¿En qué forma normal está?</summary>

Clave: {A, B}, porque A y B son de clase I y $AB^+ = ABCD$. No hay dependencias parciales (C y D no dependen ni de A sola ni de B sola), así que está en 2FN. C → D es transitiva: C no es superclave y D no es primo. **Está en 2FN pero no en 3FN.** Se descompone en (A, B, C) y (C, D).
</details>

<details>
<summary>2. R(A, B, C) con F = {AB → C, C → B}. ¿3FN? ¿FNBC?</summary>

Claves: {A, B} y {A, C}. C → B: C no es superclave, pero B es primo, así que está en **3FN**. **No** está en FNBC. Descomponer en (C, B) y (A, C) pierde la dependencia AB → C.
</details>

<details>
<summary>3. ¿La descomposición de R(A, B, C) en (A, B) y (B, C) es sin pérdida si F = {A → B}?</summary>

El común es B. ¿B → AB o B → BC? $B^+ = \{B\}$: **no**. Es **con pérdida**. En cambio (A, B) y (A, C) sí sería sin pérdida, porque A → AB.
</details>

<details>
<summary>4. Un curso tiene varios docentes y varios libros de texto, independientes entre sí. ¿Qué dependencia hay en Curso(curso, docente, libro) y cómo se normaliza?</summary>

curso ↠ docente | libro (una DMV, o dependencia jerárquica). Está en FNBC pero no en 4FN. Se descompone en (curso, docente) y (curso, libro).
</details>

---

# Unidad 6 · Álgebra y cálculo relacional

> **Clase de la cátedra:** Clase 5, "Lenguajes formales de consulta" (Algorry).
> **Lecturas:** Silberschatz cap. 6 · Ramakrishnan cap. 4 · Elmasri cap. 6 · Date, capítulos de álgebra y cálculo.

**Objetivos de la unidad**

- Dominar las operaciones del álgebra relacional y su resultado exacto (esquema y tuplas).
- Escribir consultas como expresiones y como árboles.
- Traducir entre álgebra y SQL en ambas direcciones.
- Entender el cálculo relacional y por qué SQL es "declarativo".

El álgebra es lo que el SGBD usa **por dentro** para ejecutar y optimizar las consultas (unidad 13). Entenderla bien hace mucho más fácil escribir SQL correcto.

---

## 6.1 Dos lenguajes formales

| | Álgebra relacional | Cálculo relacional |
|---|---|---|
| Definición (cátedra) | "Conjunto de operaciones de alto nivel que operan sobre relaciones; indica los **procedimientos** para obtener un conjunto de datos." | "Notación que permite definir de manera **declarativa** un conjunto de datos a ser recuperado." |
| Estilo | **Procedural**: dice *cómo* obtener el resultado, con una secuencia de operaciones. | **Declarativo**: dice *qué* condiciones cumple el resultado. |
| Base matemática | Teoría de conjuntos | Lógica de predicados de primer orden |
| Uso | Representación interna y optimización | Fundamento de SQL |

**Teorema de Codd:** ambos tienen **el mismo poder expresivo** (el cálculo restringido a expresiones seguras). Un lenguaje que puede expresar todo lo del álgebra se llama **relacionalmente completo**. SQL lo es, y además agrega agregación, orden y otras cosas.

### Propiedad de clausura

> Las operaciones del álgebra relacional se aplican sobre relaciones y **dan como resultado una relación**. (Cátedra)

Por eso las operaciones se pueden **componer**: el resultado de una es la entrada de otra, como en $\pi_{\text{CARGO}}(\sigma_{\text{EDAD}>30}(\text{Personal}))$.

---

## 6.2 Relaciones de ejemplo (de la cátedra)

**Personal**

| EMPID | NOMBRE | EDAD | CARGO | DEPID |
|---|---|---|---|---|
| 2801 | Facciuto | 34 | Operario | 2 |
| 2804 | Jimenez | 28 | Ingeniero | 2 |
| 3202 | Caprari | 26 | Vendedor | 1 |
| 2354 | Santin | 45 | Contador | 3 |
| 6578 | Arrieta | 32 | Secretaria | NULL |

**Depto**

| DEPID | DENOM | PRESUP |
|---|---|---|
| 1 | Ventas | 1200000 |
| 2 | Producción | 2300000 |
| 3 | Admin | 700000 |
| 4 | Calidad | 0 |

---

## 6.3 Operaciones unarias

### Selección: $\sigma_{\text{condición}}(R)$

Devuelve un **subconjunto de las tuplas** que cumplen la condición. El esquema no cambia.

$$
\sigma_{\text{EDAD} > 30}(\text{Personal})
$$

| EMPID | NOMBRE | EDAD | CARGO | DEPID |
|---|---|---|---|---|
| 2801 | Facciuto | 34 | Operario | 2 |
| 2354 | Santin | 45 | Contador | 3 |
| 6578 | Arrieta | 32 | Secretaria | NULL |

- La condición puede combinar comparaciones ($=, \neq, <, \leq, >, \geq$) con $\wedge$ (y), $\vee$ (o) y $\neg$ (no): $\sigma_{\text{EDAD}>30 \,\wedge\, \text{CARGO}=\text{'Secretaria'}}(\text{Personal})$.
- Cardinalidad del resultado: $0 \leq |\sigma(R)| \leq |R|$.
- Es **conmutativa** y se puede encadenar: $\sigma_{p_1}(\sigma_{p_2}(R)) = \sigma_{p_2}(\sigma_{p_1}(R)) = \sigma_{p_1 \wedge p_2}(R)$.
- En SQL: la cláusula **`WHERE`**.

### Proyección: $\pi_{\text{atributos}}(R)$

Devuelve un **subconjunto de las columnas**. Como el resultado es un conjunto, **elimina las tuplas duplicadas**.

$$
\pi_{\text{CARGO}}(\text{Personal})
$$

| CARGO |
|---|
| Operario |
| Ingeniero |
| Vendedor |
| Contador |
| Secretaria |

Si hubiera dos "Medico", aparecería una sola vez.

- Cardinalidad: $1 \leq |\pi(R)| \leq |R|$ (si $R$ no es vacía).
- En cascada solo importa la última: $\pi_{a_1}(\pi_{a_2}(\cdots(R))) = \pi_{a_1}(R)$, siempre que $a_1 \subseteq a_2$.
- En SQL: la lista del **`SELECT`**. Pero SQL **no** elimina duplicados salvo con `SELECT DISTINCT`.

### Renombre: $\rho_{S(B_1, \ldots, B_n)}(R)$

Cambia el nombre de la relación o de sus atributos. Hace falta para juntar una tabla **consigo misma**, por ejemplo para hallar empleados con la misma edad: $\rho_{P2}(\text{Personal})$. En SQL son los **alias**: `FROM personal p1, personal p2`.

---

## 6.4 Operaciones de conjuntos

Requieren que las dos relaciones sean **compatibles para la unión**: el mismo grado y los mismos dominios, atributo a atributo.

| Operación | Notación | Resultado | SQL |
|---|---|---|---|
| **Unión** | $r \cup s$ | Tuplas que están en $r$ **o** en $s$, sin duplicados. | `UNION` (y `UNION ALL` con duplicados) |
| **Diferencia** | $r - s$ | Tuplas de $r$ que **no** están en $s$. | `EXCEPT` (MySQL 8.0.31+), o `NOT EXISTS` / `NOT IN` / `LEFT JOIN ... IS NULL` |
| **Intersección** | $r \cap s$ | Tuplas que están en **ambas**. Es derivada: $r \cap s = r - (r - s)$. | `INTERSECT` (8.0.31+), o `EXISTS` / `IN` |

**Ejemplo de la cátedra:** `PersonalA` tiene 5 empleados y `PersonalB` tiene 3, uno de ellos (Arrieta) en común.

- $\text{PersonalA} \cup \text{PersonalB}$: 7 tuplas. Arrieta aparece una sola vez.
- $\text{PersonalA} - \text{PersonalB}$: las 4 tuplas de A que no son Arrieta.
- $\text{PersonalA} \cap \text{PersonalB}$: solo Arrieta.

La unión y la intersección son conmutativas; la diferencia **no**: $r - s \neq s - r$.

---

## 6.5 Producto cartesiano: $r \times s$

> Dadas dos instancias $r$ y $s$ de rangos $a$ y $b$, el producto $r \times s$ es una relación de rango $a + b$ que contiene todas las tuplas que surgen de combinar cada tupla de $r$ con **todas** las tuplas de $s$. (Cátedra)

- Grado: $a + b$. Cardinalidad: $|r| \times |s|$.
- $\text{Personal} \times \text{Depto}$ tiene $5 + 3 = 8$ columnas y $5 \times 4 = 20$ filas. La mayoría no tiene sentido: Facciuto (depto 2) aparece combinado con Ventas (depto 1).
- Solo, casi nunca es lo que se quiere; es la base de la junta. En SQL: `FROM a, b` sin condición, o `CROSS JOIN`.
- **Uso legítimo:** generar **todas las combinaciones**, como cliente × categoría en el recuperatorio del 2.º parcial (Apéndice B).

---

## 6.6 Juntas (*joins*)

### Junta theta: $r \bowtie_{\theta} s$

$$
r \bowtie_{\theta} s = \sigma_{\theta}(r \times s)
$$

Es un producto cartesiano seguido de una selección. La cátedra la escribe con columnas numeradas: $r \bowtie_{i\,\theta\,j} s = \sigma_{i\,\theta\,(b+j)}(r \times s)$, donde $\theta$ es una comparación cualquiera ($=, \neq, <, \leq, >, \geq$).

- **Equijunta:** una junta theta donde $\theta$ es solo igualdad. Es el caso más común (FK = PK).
- La condición **no** tiene por qué ser una igualdad, ni seguir una FK. Por ejemplo, "pares de empleados donde uno es mayor que el otro": $\rho_{P1}(\text{Personal}) \bowtie_{P1.\text{EDAD} > P2.\text{EDAD}} \rho_{P2}(\text{Personal})$.

$$
\text{Personal} \bowtie_{\text{Personal.DEPID} = \text{Depto.DEPID}} \text{Depto}
$$

| EMPID | NOMBRE | EDAD | CARGO | DEPID | DEPID | DENOM | PRESUP |
|---|---|---|---|---|---|---|---|
| 3202 | Caprari | 26 | Vendedor | 1 | 1 | Ventas | 1200000 |
| 2801 | Facciuto | 34 | Operario | 2 | 2 | Producción | 2300000 |
| 2804 | Jimenez | 28 | Ingeniero | 2 | 2 | Producción | 2300000 |
| 2354 | Santin | 45 | Contador | 3 | 3 | Admin | 700000 |

Arrieta (DEPID nulo) y Calidad (sin empleados) **no aparecen**: la junta interna descarta las tuplas sin pareja.

### Junta natural: $r \bowtie s$

Es la equijunta sobre **todos los atributos con el mismo nombre**, que además aparecen **una sola vez** en el resultado:

$$
r \bowtie s = \pi_{W \cup Y \cup Z}\big(\sigma_{r.W = s.W}(r \times s)\big)
$$

con $W = R \cap S$ (atributos comunes), $Y = R - W$ y $Z = S - W$.

- Si no hay atributos comunes ($W = \emptyset$), la junta natural es el **producto cartesiano**.
- **Trampa en Sakila:** casi todas las tablas tienen una columna `last_update`. Un `NATURAL JOIN` entre `customer` y `rental` iguala también `last_update`, ¡y devuelve casi nada! Por eso en SQL conviene escribir siempre `JOIN ... ON` explícito.

### Juntas externas (*outer joins*)

Conservan las tuplas **sin pareja**, completando con `NULL`:

| Junta | Conserva | Ejemplo de la cátedra |
|---|---|---|
| **Left outer join** ⟕ | Todas las de la **izquierda** | Aparece Arrieta con DEPID, DENOM y PRESUP en `NULL`. |
| **Right outer join** ⟖ | Todas las de la **derecha** | Aparece Calidad con los datos del empleado en `NULL`. |
| **Full outer join** ⟗ | Todas las de **ambas** | Aparecen Arrieta **y** Calidad. |

```mermaid
flowchart LR
    subgraph INNER["INNER JOIN"]
        i["solo los pares que coinciden"]
    end
    subgraph LEFT["LEFT JOIN"]
        l["todos los de la izquierda + pareja o NULL"]
    end
    subgraph FULL["FULL OUTER JOIN"]
        f["todos los de ambos lados, con NULL donde no hay pareja"]
    end
```

> **Trampa de parcial:** "El LEFT JOIN siempre produce filas con campos NULL" es **falso**: si todas las filas izquierdas tienen pareja, no aparece ningún NULL. "El LEFT JOIN siempre produce tantas filas como la tabla izquierda" también es **falso**: si una fila izquierda tiene 3 parejas, aparece 3 veces. Lo único garantizado es que el resultado tiene **al menos** tantas filas como la tabla izquierda.

### Semijunta: $r \ltimes s$

Son las tuplas de $r$ que **tienen** pareja en $s$, sin agregar columnas de $s$: $r \ltimes s = \pi_R(r \bowtie s)$. Es lo que hace `WHERE EXISTS (...)` o `WHERE x IN (SELECT ...)`. La **antijunta** (las que **no** tienen pareja) es `NOT EXISTS`.

---

## 6.7 División: $r \div s$

> Dadas $r(A_1..A_n, B_1..B_m)$ y $s(B_1..B_m)$, $r \div s$ es la relación $t(A_1..A_n)$ con el **mayor** conjunto de tuplas tal que $t \times s \subseteq r$: cada tupla de $t$, concatenada con **toda** tupla de $s$, da una tupla de $r$. (Cátedra)

**Es el operador del "para todos".** "Empleados que trabajan en **todos** los departamentos", "actores que actuaron en películas de **todas** las categorías".

**Ejemplo de la cátedra:** `Personal` tiene una tupla por cada empleado y cada departamento donde trabaja. Entonces:

$$
\text{Personal} \div \pi_{\text{DEPID}}(\text{Depto})
$$

da los empleados que aparecen con **los cuatro** departamentos: Facciuto y Santin.

**Expresión con operaciones básicas** (útil para entender cómo se traduce a SQL):

$$
r \div s = \pi_A(r) - \pi_A\big((\pi_A(r) \times s) - r\big)
$$

Paso a paso:

1. $\pi_A(r) \times s$: todas las combinaciones "candidato × requisito".
2. Restarle $r$: las combinaciones que **faltan**.
3. $\pi_A(\ldots)$: los candidatos a los que les falta **algo**.
4. Restar eso del total: los que **no les falta nada**.

En SQL se escribe con **doble `NOT EXISTS`** o **contando** (unidad 8, sección de división).

---

## 6.8 Operaciones extendidas

No forman parte del álgebra "pura", pero se usan para representar SQL:

| Operación | Notación | SQL |
|---|---|---|
| Proyección generalizada | $\pi_{\text{EDAD}+1,\ \text{NOMBRE}}(R)$ | Expresiones en el `SELECT` |
| Agregación y agrupamiento | $_{\text{DEPID}}\gamma_{\text{COUNT}(\text{EMPID}),\ \text{AVG}(\text{EDAD})}(\text{Personal})$ | `GROUP BY` con funciones de agregación |
| Eliminación de duplicados | $\delta(R)$ | `DISTINCT` (en el álgebra de bolsas) |
| Ordenamiento | $\tau_{\text{EDAD}}(R)$ | `ORDER BY` (el resultado deja de ser un conjunto) |

---

## 6.9 Árboles de expresión

Una expresión se puede dibujar como un **árbol**: las hojas son las relaciones y los nodos internos son operaciones. Es la forma en que el optimizador piensa las consultas (unidad 13).

"Nombre de los empleados mayores de 30 que trabajan en un departamento con presupuesto mayor a 1.000.000":

$$
\pi_{\text{NOMBRE}}\Big(\sigma_{\text{EDAD}>30}(\text{Personal}) \bowtie_{\text{DEPID}} \sigma_{\text{PRESUP}>1000000}(\text{Depto})\Big)
$$

```mermaid
flowchart TB
    P["π NOMBRE"] --> J["⋈ Personal.DEPID = Depto.DEPID"]
    J --> S1["σ EDAD > 30"]
    J --> S2["σ PRESUP > 1000000"]
    S1 --> R1[("Personal")]
    S2 --> R2[("Depto")]
```

Resultado: Facciuto (34, Producción con 2.300.000). Santin tiene 45 años, pero Admin tiene 700.000.

---

## 6.10 Traducción SQL ↔ álgebra

La forma básica de SQL corresponde a:

```sql
SELECT A1, A2          -- π
FROM   R1, R2          -- ×
WHERE  condición       -- σ
```

$$
\pi_{A_1, A_2}\big(\sigma_{\text{condición}}(R_1 \times R_2)\big)
$$

Es exactamente lo que hace el **intérprete** de SQL antes de optimizar (unidad 13).

### Consultas sobre Sakila

**1. Títulos de películas de más de 180 minutos:**

$$
\pi_{\text{title}}(\sigma_{\text{length} > 180}(\text{film}))
$$

```sql
SELECT title FROM film WHERE length > 180;
```

**2. Apellidos de actores que actuaron en alguna película de categoría "Horror":**

$$
\pi_{\text{last\_name}}\Big(\text{actor} \bowtie \text{film\_actor} \bowtie \text{film\_category} \bowtie \sigma_{\text{name}=\text{'Horror'}}(\text{category})\Big)
$$

(En Sakila hay que escribir las condiciones de junta explícitamente, por la trampa de `last_update`.)

**3. Clientes que nunca alquilaron (diferencia):**

$$
\pi_{\text{customer\_id}}(\text{customer}) - \pi_{\text{customer\_id}}(\text{rental})
$$

```sql
SELECT customer_id FROM customer
WHERE NOT EXISTS (SELECT 1 FROM rental r WHERE r.customer_id = customer.customer_id);
```

**4. Actores que actuaron en películas de todas las categorías (división):**

$$
\pi_{\text{actor\_id}, \text{category\_id}}(\text{film\_actor} \bowtie \text{film\_category}) \div \pi_{\text{category\_id}}(\text{category})
$$

---

## 6.11 Cálculo relacional

### Cálculo relacional de tuplas (CRT)

Una consulta tiene la forma $\{\, t \mid P(t) \,\}$: "el conjunto de tuplas $t$ que cumplen el predicado $P$". El predicado usa:

- Pertenencia: $t \in R$.
- Comparaciones: $t[A] > 30$.
- Conectivos: $\wedge$, $\vee$, $\neg$, $\Rightarrow$.
- Cuantificadores: $\exists s \in R\ (\ldots)$ ("existe") y $\forall s \in R\ (\ldots)$ ("para todo").

**Ejemplo:** "empleados mayores de 30 que trabajan en Ventas":

$$
\{\, t \mid t \in \text{Personal} \ \wedge\ t[\text{EDAD}] > 30 \ \wedge\ \exists d \in \text{Depto}\ (d[\text{DEPID}] = t[\text{DEPID}] \wedge d[\text{DENOM}] = \text{'Ventas'}) \,\}
$$

**División en cálculo**, mucho más natural que en álgebra: "empleados que trabajan en **todos** los departamentos":

$$
\{\, e \mid \exists p \in \text{Personal}\,(p[\text{EMPID}] = e[\text{EMPID}]) \ \wedge\ \forall d \in \text{Depto}\ \exists p' \in \text{Personal}\ (p'[\text{EMPID}] = e[\text{EMPID}] \wedge p'[\text{DEPID}] = d[\text{DEPID}]) \,\}
$$

Como SQL no tiene $\forall$, se usa la equivalencia $\forall x\, P(x) \equiv \neg \exists x\, \neg P(x)$. De ahí sale el **doble `NOT EXISTS`**: "no existe un departamento para el cual no exista una asignación".

### Cálculo relacional de dominios (CRD)

Las variables recorren **valores** de dominios, no tuplas: $\{\, \langle n \rangle \mid \exists i, e, c, d\ (\langle i, n, e, c, d \rangle \in \text{Personal} \wedge e > 30) \,\}$. Es la base de QBE (*Query By Example*), la interfaz de grilla de Access.

### Expresiones seguras

$\{\, t \mid \neg (t \in \text{Personal}) \,\}$ describe un conjunto **infinito** (todo lo que no es un empleado). Se exige que las expresiones sean **seguras**: que el resultado solo contenga valores que aparecen en la base. Con esa restricción, el cálculo es equivalente al álgebra.

---

## Trampas frecuentes

- **La proyección del álgebra elimina duplicados; el `SELECT` de SQL no.**
- **Unión, diferencia e intersección exigen compatibilidad** (mismo grado y mismos dominios).
- **La junta natural iguala todos los atributos de igual nombre.** En Sakila eso incluye `last_update`.
- **El producto cartesiano tiene cardinalidad $|r| \cdot |s|$**, no $|r| + |s|$. Y grado $a + b$.
- **"El operador de un join puede ser cualquier expresión lógica válida"**: **verdadero**. No tiene por qué ser una igualdad ni seguir una FK.
- **"Los predicados de junta solo pueden tener un operador de igualdad"**: **falso**.
- **La diferencia no es conmutativa.**

---

## Autoevaluación

<details>
<summary>1. ¿Cuántas filas y columnas tiene Personal × Depto? ¿Y Personal ⋈ Depto (junta interna por DEPID)?</summary>

Producto: 20 filas, 8 columnas. Junta: 4 filas (Arrieta no tiene depto, Calidad no tiene empleados), 8 columnas en la equijunta y 7 en la natural, porque DEPID aparece una vez.
</details>

<details>
<summary>2. Escribí en álgebra: "nombres de los departamentos que no tienen empleados".</summary>

$\pi_{\text{DENOM}}\big(\text{Depto} \bowtie (\pi_{\text{DEPID}}(\text{Depto}) - \pi_{\text{DEPID}}(\text{Personal}))\big)$. Resultado: Calidad.
</details>

<details>
<summary>3. ¿Por qué la división se considera "derivada"?</summary>

Porque se puede escribir con operaciones básicas: $r \div s = \pi_A(r) - \pi_A((\pi_A(r) \times s) - r)$.
</details>

<details>
<summary>4. ¿Qué operación del álgebra corresponde a `WHERE EXISTS (subconsulta correlacionada)`?</summary>

La **semijunta**: las tuplas de la tabla externa que tienen al menos una pareja, sin traer columnas de la otra tabla.
</details>

---

# Unidad 7 · SQL como DDL (MySQL)

> **Clase de la cátedra:** Clase 4, "SQL como DDL (MySQL)" (Algorry).
> **Lecturas:** Silberschatz caps. 3 y 4 · Ramakrishnan cap. 5 · Elmasri cap. 8 · **MySQL 8.0 Reference Manual**, cap. 13 "SQL Statements" (`CREATE TABLE`, `ALTER TABLE`) y cap. 11 "Data Types".

**Objetivos de la unidad**

- Crear y modificar bases, tablas, restricciones, índices y vistas en MySQL.
- Elegir el tipo de dato correcto para cada atributo.
- Entender los conjuntos de caracteres y las colaciones, y cómo afectan las comparaciones.
- Implementar en DDL el esquema relacional obtenido del DER.

---

## 7.1 SQL y sus sublenguajes

SQL (*Structured Query Language*) nació en IBM a mediados de los 70 como SEQUEL, para el prototipo System R. Es estándar ANSI/ISO desde 1986, con revisiones en 1992 (SQL-92), 1999 (recursión, triggers), 2003 (funciones de ventana), 2016 (JSON), entre otras. Cada motor implementa el estándar con extensiones propias. Esta guía usa **MySQL 8.0**, el motor de la cátedra.

| Sublenguaje | Sentencias | Unidad |
|---|---|---|
| DDL | `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME` | 7 |
| DML | `SELECT`, `INSERT`, `UPDATE`, `DELETE` | 8 |
| DCL | `GRANT`, `REVOKE` | 9 |
| TCL | `START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT` | 14 |

> En MySQL, toda sentencia DDL hace un **commit implícito**: confirma cualquier transacción abierta y no se puede deshacer con `ROLLBACK`.

---

## 7.2 Bases de datos (esquemas)

En MySQL, **DATABASE y SCHEMA son sinónimos**.

```sql
CREATE {DATABASE | SCHEMA} [IF NOT EXISTS] db_name
    [ [DEFAULT] CHARACTER SET charset_name ]
    [ [DEFAULT] COLLATE collation_name ];

ALTER {DATABASE | SCHEMA} [db_name]
    [DEFAULT] CHARACTER SET charset_name
    [DEFAULT] COLLATE collation_name;

DROP {DATABASE | SCHEMA} [IF EXISTS] db_name;   -- borra la base y TODAS sus tablas

USE db_name;                                    -- base por defecto de la sesión
```

Ejemplo:

```sql
CREATE DATABASE IF NOT EXISTS taxis
    DEFAULT CHARACTER SET utf8mb4
    DEFAULT COLLATE utf8mb4_0900_ai_ci;
```

La notación de la sintaxis: `[ ]` es opcional, `{ a | b }` es elegir una opción y `...` es repetible.

---

## 7.3 Conjuntos de caracteres y colaciones

> Un **conjunto de caracteres** (*character set*) es un conjunto de símbolos y sus codificaciones. Una **colación** (*collation*) es un conjunto de reglas para **comparar** caracteres de un conjunto de caracteres. (Cátedra)

- **Charset:** cómo se guarda cada carácter en bytes. `latin1` usa 1 byte por carácter y solo cubre idiomas de Europa occidental. `utf8mb4` usa de 1 a 4 bytes y cubre todo Unicode, incluidos los emojis.
  - **Usar siempre `utf8mb4`.** El viejo `utf8` de MySQL (alias de `utf8mb3`) usa como máximo 3 bytes, no soporta emojis y está obsoleto.
- **Collation:** decide si `'a' = 'A'`, si `'á' = 'a'` y cómo ordena `ORDER BY`. Se lee por sufijos:

| Sufijo | Significado | Ejemplo |
|---|---|---|
| `_ci` | *Case insensitive*: no distingue mayúsculas | `'Perez' = 'PEREZ'` es verdadero |
| `_cs` | *Case sensitive* | `'Perez' = 'PEREZ'` es falso |
| `_ai` | *Accent insensitive* | `'Córdoba' = 'Cordoba'` es verdadero |
| `_as` | *Accent sensitive* | `'Córdoba' = 'Cordoba'` es falso |
| `_bin` | Compara los bytes | Distingue todo |
| `0900` | Versión del algoritmo Unicode (UCA 9.0.0) | `utf8mb4_0900_ai_ci` es el **default** de MySQL 8 |

> **Cuatro niveles de configuración** (cátedra): servidor, base de datos, tabla y conexión. También se puede fijar por **columna**. Cada nivel hereda el del anterior si no se especifica.

```sql
SHOW CHARACTER SET;
SHOW COLLATION WHERE Charset = 'utf8mb4';
SELECT 'Córdoba' = 'CORDOBA' COLLATE utf8mb4_0900_ai_ci;  -- 1 (verdadero)
SELECT 'Córdoba' = 'CORDOBA' COLLATE utf8mb4_0900_as_cs;  -- 0 (falso)
```

---

## 7.4 Tipos de datos

### Enteros

| Tipo | Bytes | Mínimo (con signo) | Máximo (con signo) | Máximo (sin signo, `UNSIGNED`) |
|---|---|---|---|---|
| `TINYINT` | 1 | -128 | 127 | 255 |
| `SMALLINT` | 2 | -32.768 | 32.767 | 65.535 |
| `MEDIUMINT` | 3 | -8.388.608 | 8.388.607 | 16.777.215 |
| `INT` | 4 | -2.147.483.648 | 2.147.483.647 | 4.294.967.295 |
| `BIGINT` | 8 | $-2^{63}$ | $2^{63}-1$ | $2^{64}-1$ |

- Con $n$ bytes hay $2^{8n}$ valores. Con signo van de $-2^{8n-1}$ a $2^{8n-1}-1$, y sin signo de $0$ a $2^{8n}-1$.
- **Elegir el más chico que alcance**: ahorra disco, memoria del buffer y tamaño de índices. Sakila usa `SMALLINT UNSIGNED` para `film_id` (hasta 65.535 películas) y `TINYINT UNSIGNED` para `category_id`.
- `INT(11)` **no** limita el rango: el número es un "ancho de visualización" obsoleto.
- `BOOLEAN` / `BOOL` es un alias de `TINYINT(1)`: 0 es falso y cualquier otro valor, verdadero.

### Números con decimales

| Tipo | Clase | Uso |
|---|---|---|
| `DECIMAL(p, s)` / `NUMERIC` | **Exacto**: $p$ dígitos en total, $s$ decimales | **Dinero** y cantidades exactas. `DECIMAL(5,2)` llega hasta 999,99. |
| `FLOAT` (4 bytes), `DOUBLE` (8 bytes) | **Aproximado** (punto flotante IEEE 754) | Mediciones científicas |

> Nunca usar `FLOAT` para dinero: `0.1 + 0.2` en punto flotante no da exactamente `0.3`. Sakila guarda `payment.amount` como `DECIMAL(5,2)`.

### Cadenas

| Tipo | Descripción |
|---|---|
| `CHAR(n)` | Longitud **fija** de $n$ caracteres (0–255). Se rellena con espacios. Útil para códigos de largo fijo, como `CHAR(2)` para provincia. |
| `VARCHAR(n)` | Longitud **variable**, hasta $n$ caracteres (máximo 65.535 bytes por fila). Guarda 1 o 2 bytes extra para la longitud. El más usado. |
| `TINYTEXT`, `TEXT`, `MEDIUMTEXT`, `LONGTEXT` | Textos largos: hasta 255 bytes, 64 KB, 16 MB y 4 GB. Se guardan fuera de la fila y tienen limitaciones para índices y `DEFAULT`. |
| `BINARY(n)`, `VARBINARY(n)` | Como `CHAR` y `VARCHAR`, pero de bytes, sin charset. |
| `TINYBLOB` … `LONGBLOB` | Binarios grandes (imágenes, archivos). En general conviene guardar el archivo afuera y en la base solo la ruta. |
| `ENUM('a','b','c')` | **Un** valor de una lista fija. Ejemplo de Sakila: `rating ENUM('G','PG','PG-13','R','NC-17')`. |
| `SET('a','b','c')` | **Cero o más** valores de una lista. Ejemplo de Sakila: `special_features SET('Trailers','Commentaries',...)`. Viola el espíritu de la 1FN: usar con cuidado. |

> `ENUM` es cómodo, pero agregar un valor requiere un `ALTER TABLE`. Si los valores cambian o tienen atributos propios, es mejor una **tabla de referencia** con FK (ver "atributo vs. entidad" en la unidad 3).

### Fecha y hora

| Tipo | Formato | Rango | Notas |
|---|---|---|---|
| `DATE` | `'YYYY-MM-DD'` | 1000-01-01 a 9999-12-31 | Solo fecha |
| `TIME` | `'HH:MM:SS'` | -838:59:59 a 838:59:59 | Hora o duración |
| `DATETIME` | `'YYYY-MM-DD HH:MM:SS'` | 1000 a 9999 | Se guarda "tal cual", sin zona horaria |
| `TIMESTAMP` | `'YYYY-MM-DD HH:MM:SS'` | 1970-01-01 a **2038-01-19** | Se guarda en UTC y se convierte según la zona de la sesión. Admite `DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP`. |
| `YEAR` | `YYYY` | 1901 a 2155 | Año |

Sakila usa `TIMESTAMP ... ON UPDATE CURRENT_TIMESTAMP` en la columna `last_update` de cada tabla, para registrar la última modificación.

### Otros

- `JSON` (5.7+): documentos JSON validados, con funciones como `JSON_EXTRACT` y el operador `->`.
- Espaciales: `GEOMETRY`, `POINT`, `POLYGON`. Sakila los usa en `address.location`.

---

## 7.5 `CREATE TABLE`

Sintaxis (de la cátedra, simplificada):

```sql
CREATE [TEMPORARY] TABLE [IF NOT EXISTS] tbl_name (
    create_definition, ...
) [table_options] [select_statement];

create_definition:
      col_name tipo [NOT NULL | NULL] [DEFAULT valor] [AUTO_INCREMENT]
                    [UNIQUE [KEY]] [PRIMARY KEY] [COMMENT 'texto']
                    [reference_definition]
    | [CONSTRAINT [simbolo]] PRIMARY KEY (col, ...)
    | [CONSTRAINT [simbolo]] UNIQUE [INDEX] [nombre] (col, ...)
    | {INDEX | KEY} [nombre] (col, ...)
    | {FULLTEXT | SPATIAL} [INDEX] [nombre] (col, ...)
    | [CONSTRAINT [simbolo]] FOREIGN KEY (col, ...) reference_definition
    | [CONSTRAINT [simbolo]] CHECK (expresion)

reference_definition:
    REFERENCES tbl_name (col, ...)
        [ON DELETE {RESTRICT | CASCADE | SET NULL | NO ACTION}]
        [ON UPDATE {RESTRICT | CASCADE | SET NULL | NO ACTION}]

table_options:
    ENGINE = InnoDB | AUTO_INCREMENT = n | [DEFAULT] CHARSET = ...
    | COLLATE = ... | COMMENT = '...' | ROW_FORMAT = {DYNAMIC | COMPACT | ...}
```

### Restricciones a nivel columna

| Cláusula | Efecto |
|---|---|
| `NOT NULL` | La columna es obligatoria. |
| `DEFAULT v` | Valor si el `INSERT` no la menciona. |
| `AUTO_INCREMENT` | Genera enteros crecientes. Una por tabla, y debe estar indexada (normalmente es la PK). Después de un `INSERT`, `LAST_INSERT_ID()` devuelve el valor generado. |
| `PRIMARY KEY` | Clave primaria. Implica `NOT NULL` y `UNIQUE`. Una sola por tabla, aunque puede ser compuesta. |
| `UNIQUE` | Clave alternativa: no se repite, aunque admite varios `NULL`. |
| `COMMENT` | Documentación dentro del diccionario de datos (unidad 16). |

### Restricciones a nivel tabla

Hacen falta cuando la restricción abarca **varias columnas** (PK compuesta, FK compuesta) y sirven para **nombrarlas** (`CONSTRAINT nombre`), lo que permite borrarlas después con `ALTER TABLE`.

### `CHECK`

Desde MySQL **8.0.16**, los `CHECK` se **verifican**. Antes se aceptaban pero se ignoraban.

```sql
CONSTRAINT chk_porcentaje CHECK (porc_trabajo BETWEEN 0 AND 100)
```

### Claves foráneas en InnoDB: requisitos

1. Las dos tablas deben ser **InnoDB**.
2. Las columnas deben tener **el mismo tipo**: mismo tamaño y mismo signo. `INT` y `INT UNSIGNED` **no** son compatibles, y es la causa número uno del error 3780 / 1215, "Cannot add foreign key constraint".
3. La columna referenciada debe tener un índice (PK o `UNIQUE`).
4. MySQL crea automáticamente un índice sobre las columnas de la FK si no existe.
5. `SET NULL` requiere que la columna de la FK admita `NULL`.

### Motores de almacenamiento

| | **InnoDB** (default) | MyISAM |
|---|---|---|
| Transacciones (ACID) | ✓ | ✗ |
| Claves foráneas | ✓ | ✗ (se ignoran) |
| Bloqueo | Por **fila** | Por **tabla** |
| Recuperación ante caídas | ✓ (redo log) | Limitada |
| Organización | Tabla **agrupada** por la PK (unidad 12) | Heap + índices separados |

Hay otros motores: `MEMORY`, que guarda la tabla en RAM y admite índices `HASH`, y `CSV`, `ARCHIVE`, etc.

---

## 7.6 Ejemplo completo: del DER a DDL (servicio de taxis, unidad 3)

```sql
CREATE DATABASE IF NOT EXISTS taxis DEFAULT CHARSET utf8mb4;
USE taxis;

CREATE TABLE taxi (
    patente    VARCHAR(10)       NOT NULL,
    marca      VARCHAR(40)       NOT NULL,
    modelo     VARCHAR(40)       NOT NULL,
    anio       YEAR              NOT NULL,
    CONSTRAINT pk_taxi PRIMARY KEY (patente)
) ENGINE = InnoDB COMMENT = 'Vehículos de la flota';

CREATE TABLE chofer (
    dni        INT UNSIGNED      NOT NULL,
    nombre     VARCHAR(45)       NOT NULL,
    apellido   VARCHAR(45)       NOT NULL,
    CONSTRAINT pk_chofer PRIMARY KEY (dni)
) ENGINE = InnoDB;

-- N:M con historia: la fecha forma parte de la PK
CREATE TABLE asignacion (
    patente    VARCHAR(10)       NOT NULL,
    dni        INT UNSIGNED      NOT NULL,
    desde      DATETIME          NOT NULL,
    hasta      DATETIME          NULL,
    CONSTRAINT pk_asignacion PRIMARY KEY (patente, dni, desde),
    CONSTRAINT fk_asig_taxi   FOREIGN KEY (patente) REFERENCES taxi (patente)
        ON UPDATE CASCADE ON DELETE RESTRICT,
    CONSTRAINT fk_asig_chofer FOREIGN KEY (dni) REFERENCES chofer (dni)
        ON UPDATE CASCADE ON DELETE RESTRICT,
    CONSTRAINT chk_asig_fechas CHECK (hasta IS NULL OR hasta > desde)
) ENGINE = InnoDB;

CREATE TABLE cliente (
    telefono   VARCHAR(20)       NOT NULL,
    domicilio  VARCHAR(100)      NOT NULL,
    CONSTRAINT pk_cliente PRIMARY KEY (telefono)
) ENGINE = InnoDB;

-- Tabla de referencia: valores codificados para poder reportar
CREATE TABLE estado (
    cod_estado  TINYINT UNSIGNED NOT NULL,
    descripcion VARCHAR(30)      NOT NULL UNIQUE,
    CONSTRAINT pk_estado PRIMARY KEY (cod_estado)
) ENGINE = InnoDB;

CREATE TABLE viaje (
    id_viaje         INT UNSIGNED     NOT NULL AUTO_INCREMENT,
    origen           VARCHAR(100)     NOT NULL,
    destino          VARCHAR(100)     NOT NULL,
    hora_pedido      DATETIME         NOT NULL DEFAULT CURRENT_TIMESTAMP,
    hora_inicio      DATETIME         NULL,
    hora_fin         DATETIME         NULL,
    patente          VARCHAR(10)      NOT NULL,
    dni_chofer       INT UNSIGNED     NOT NULL,
    telefono_cliente VARCHAR(20)      NOT NULL,
    cod_estado       TINYINT UNSIGNED NOT NULL DEFAULT 1,
    CONSTRAINT pk_viaje PRIMARY KEY (id_viaje),
    CONSTRAINT fk_viaje_taxi    FOREIGN KEY (patente)          REFERENCES taxi (patente),
    CONSTRAINT fk_viaje_chofer  FOREIGN KEY (dni_chofer)       REFERENCES chofer (dni),
    CONSTRAINT fk_viaje_cliente FOREIGN KEY (telefono_cliente) REFERENCES cliente (telefono),
    CONSTRAINT fk_viaje_estado  FOREIGN KEY (cod_estado)       REFERENCES estado (cod_estado),
    CONSTRAINT chk_viaje_horas  CHECK (hora_fin IS NULL OR hora_fin >= hora_inicio)
) ENGINE = InnoDB;
```

**Orden de creación:** primero las tablas **referenciadas** (padres) y después las que tienen FK (hijas). Para borrarlas, el orden inverso.

### Una tabla real de Sakila

```sql
CREATE TABLE film_actor (
  actor_id    SMALLINT UNSIGNED NOT NULL,
  film_id     SMALLINT UNSIGNED NOT NULL,
  last_update TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (actor_id, film_id),
  KEY idx_fk_film_id (film_id),
  CONSTRAINT fk_film_actor_actor FOREIGN KEY (actor_id) REFERENCES actor (actor_id)
      ON DELETE RESTRICT ON UPDATE CASCADE,
  CONSTRAINT fk_film_actor_film  FOREIGN KEY (film_id)  REFERENCES film (film_id)
      ON DELETE RESTRICT ON UPDATE CASCADE
) ENGINE = InnoDB DEFAULT CHARSET = utf8mb4;
```

Es la tabla de una interrelación N:M (actor–película) con PK compuesta. El índice `idx_fk_film_id` acelera buscar los actores de una película. Para buscar las películas de un actor alcanza el índice de la PK, porque empieza por `actor_id` (regla del prefijo, unidad 12).

---

## 7.7 `ALTER TABLE`

Modifica la estructura de una tabla existente:

```sql
-- Columnas
ALTER TABLE chofer ADD COLUMN telefono VARCHAR(20) NULL AFTER apellido;
ALTER TABLE chofer ADD COLUMN legajo INT FIRST;
ALTER TABLE chofer MODIFY COLUMN nombre VARCHAR(60) NOT NULL;          -- cambia el tipo
ALTER TABLE chofer CHANGE COLUMN apellido apellidos VARCHAR(60) NOT NULL; -- renombra y cambia el tipo
ALTER TABLE chofer RENAME COLUMN telefono TO celular;                  -- solo renombra (8.0)
ALTER TABLE chofer DROP COLUMN legajo;

-- Restricciones e índices
ALTER TABLE chofer ADD CONSTRAINT uq_chofer_celular UNIQUE (celular);
ALTER TABLE viaje  ADD INDEX idx_viaje_hora (hora_pedido);
ALTER TABLE viaje  DROP INDEX idx_viaje_hora;
ALTER TABLE viaje  DROP FOREIGN KEY fk_viaje_estado;   -- por el NOMBRE de la constraint
ALTER TABLE viaje  ADD CONSTRAINT fk_viaje_estado
      FOREIGN KEY (cod_estado) REFERENCES estado (cod_estado);
ALTER TABLE viaje  DROP CHECK chk_viaje_horas;
-- Cambiar una PK: DROP PRIMARY KEY, ADD PRIMARY KEY (...).
-- Falla si alguna FK de otra tabla depende de esa PK (en este esquema, la de taxi):
-- primero hay que borrar esas FK y después volver a crearlas.

-- Tabla
ALTER TABLE chofer RENAME TO conductor;
ALTER TABLE conductor ENGINE = InnoDB, COMMENT = 'Choferes habilitados';
```

Por eso conviene **nombrar las restricciones** con `CONSTRAINT`: si no, MySQL inventa un nombre (como `viaje_ibfk_1`) que hay que buscar con `SHOW CREATE TABLE`.

---

## 7.8 Borrar y vaciar

| Sentencia | Qué hace | ¿Se puede deshacer? | `AUTO_INCREMENT` | Triggers |
|---|---|---|---|---|
| `DROP TABLE t` | Borra la tabla: estructura y datos. | No (DDL) | — | — |
| `TRUNCATE TABLE t` | Vacía la tabla. Internamente la recrea, así que es muy rápido. | No (DDL) | Vuelve a 1 | No se disparan |
| `DELETE FROM t` | Borra fila por fila (DML). Admite `WHERE`. | Sí, dentro de una transacción | Se mantiene | Se disparan |

`TRUNCATE` falla si otra tabla tiene una FK que apunta a esta.

---

## 7.9 Vistas

Una **vista** es una consulta guardada con nombre que se usa como una tabla virtual. Implementa el **nivel externo** de la arquitectura ANSI/SPARC (unidad 1) y es una herramienta de **seguridad** (unidad 9).

```sql
CREATE OR REPLACE VIEW v_viajes_finalizados AS
SELECT v.id_viaje, v.origen, v.destino, c.apellido AS chofer
FROM viaje v
JOIN chofer c ON c.dni = v.dni_chofer
WHERE v.cod_estado = 3
WITH CHECK OPTION;      -- impide insertar por la vista filas que no cumplan el WHERE

SELECT * FROM v_viajes_finalizados WHERE origen LIKE 'Centro%';
DROP VIEW v_viajes_finalizados;
```

Una vista es **actualizable** (admite `INSERT`/`UPDATE`/`DELETE`) solo si cada fila de la vista corresponde a una única fila de una tabla base: sin `GROUP BY`, `DISTINCT`, agregaciones ni `UNION`.

---

## 7.10 Consultar el diccionario de datos

```sql
SHOW DATABASES;
SHOW TABLES;
DESCRIBE viaje;                 -- columnas, tipos, nulos, claves
SHOW CREATE TABLE viaje;        -- el DDL completo, con los nombres de las constraints
SHOW INDEX FROM viaje;

-- information_schema: el catálogo, consultable con SQL (regla 4 de Codd)
SELECT table_name, column_name, data_type, is_nullable, column_comment
FROM information_schema.columns
WHERE table_schema = 'taxis'
ORDER BY table_name, ordinal_position;

SELECT constraint_name, table_name, referenced_table_name
FROM information_schema.referential_constraints
WHERE constraint_schema = 'taxis';
```

Estas consultas sirven para **generar el diccionario de datos** del documento de diseño (unidad 16).

---

## Trampas frecuentes

- **"Un DDL provee un lenguaje para la formulación de consultas"**: **falso**. Consultar es DML.
- **"Un DDL provee un lenguaje para crear un nuevo schema, entre otras cosas"**: **verdadero**.
- **"En MySQL, al definir una tabla se puede elegir entre varias colaciones"**: **verdadero** (y también por columna).
- `INT` vs. `INT UNSIGNED` en una FK: no son compatibles.
- `utf8` en MySQL **no** es UTF-8 completo: usar `utf8mb4`.
- `TRUNCATE` no se puede deshacer, reinicia el `AUTO_INCREMENT` y no dispara triggers.
- Los `CHECK` se ignoraban antes de la versión 8.0.16.

---

## Autoevaluación

<details>
<summary>1. ¿Qué tipo usarías para un precio, un DNI, un código de provincia de 1 letra y una fecha de nacimiento?</summary>

`DECIMAL(10,2)`, `INT UNSIGNED` (o `VARCHAR` si puede llevar letras o ceros adelante), `CHAR(1)` y `DATE`.
</details>

<details>
<summary>2. ¿Por qué falla `FOREIGN KEY (cliente_id) REFERENCES cliente(id)` si `cliente_id` es INT e `id` es INT UNSIGNED?</summary>

En InnoDB la FK y la columna referenciada deben tener exactamente el mismo tipo, tamaño y signo.
</details>

<details>
<summary>3. ¿Qué devuelve `SELECT 'Peña' = 'PENA'` con la colación `utf8mb4_0900_ai_ci`?</summary>

1 (verdadero): la colación no distingue acentos ni mayúsculas. En la UCA 9.0 la ñ se considera variante de la n con `_ai`.
</details>

<details>
<summary>4. ¿Qué diferencia hay entre `MODIFY` y `CHANGE` en `ALTER TABLE`?</summary>

`MODIFY` cambia la definición manteniendo el nombre. `CHANGE` permite además renombrar la columna (`CHANGE viejo nuevo tipo`).
</details>

<details>
<summary>5. ¿Por qué no se puede hacer ROLLBACK de un `CREATE TABLE`?</summary>

Porque en MySQL las sentencias DDL hacen un commit implícito: confirman la transacción en curso y no son transaccionales.
</details>

---

# Unidad 8 · SQL como DML: consultas y modificación de datos

> **Clase de la cátedra:** Clase 7, consultas SQL (no hay diapositivas en el repo; esta unidad la reconstruye a partir de los ejercicios, las soluciones de la cátedra y los parciales).
> **Lecturas:** Silberschatz caps. 3 y 4 · Ramakrishnan cap. 5 · Elmasri caps. 8 y 9 · **MySQL 8.0 Reference Manual**, secc. 13.2 "Data Manipulation Statements" y cap. 12 "Functions and Operators".
> **Práctica:** `Ejercicios SQL/` (consultas simples, subconsultas, guías Sakila) y el Apéndice B.

Todos los ejemplos usan la base **Sakila**. Su esquema está en el Apéndice A.

**Objetivos de la unidad**

- Entender el **orden lógico** en que se evalúa un `SELECT` y deducir de ahí qué se puede escribir en cada cláusula.
- Dominar joins, agregación, `GROUP BY`/`HAVING` y subconsultas de todo tipo.
- Manejar correctamente los `NULL` y los ceros.
- Resolver los patrones típicos del parcial: todas las combinaciones, máximo por grupo, división y totales sin duplicar.

---

## 8.1 Declarativo vs. procedural

SQL es **declarativo**: se describe **qué** resultado se quiere, no **cómo** obtenerlo. "Dame los clientes con más de 30 alquileres" no dice si recorrer la tabla, usar un índice o en qué orden juntar. Eso lo decide el **optimizador** (unidad 13). Un lenguaje **procedural** (C, Java, o los procedimientos almacenados de la unidad 10) describe paso a paso el algoritmo.

---

## 8.2 Anatomía del `SELECT` y orden lógico de evaluación

```sql
SELECT   [DISTINCT] expresiones [AS alias]   -- 5. qué columnas
FROM     tablas y joins                       -- 1. de dónde
WHERE    condición sobre filas                -- 2. qué filas
GROUP BY expresiones                          -- 3. cómo agrupar
HAVING   condición sobre grupos               -- 4. qué grupos
ORDER BY expresiones [ASC | DESC]             -- 6. en qué orden
LIMIT    [desplazamiento,] cantidad;          -- 7. cuántas filas
```

El orden en que se **escribe** no es el orden en que se **evalúa**:

```mermaid
flowchart LR
    A["1. FROM + JOIN: arma la tabla de trabajo"] --> B["2. WHERE: filtra filas"]
    B --> C["3. GROUP BY: forma grupos"]
    C --> D["4. HAVING: filtra grupos"]
    D --> E["5. SELECT: calcula columnas"]
    E --> F["6. DISTINCT: elimina duplicados"]
    F --> G["7. ORDER BY: ordena"]
    G --> H["8. LIMIT: recorta"]
```

**Consecuencias prácticas:**

- En el `WHERE` **no** se pueden usar funciones de agregación (`WHERE COUNT(*) > 3` es un error), porque cuando se evalúa el `WHERE` todavía no hay grupos. Eso va en el `HAVING`.
- En el `WHERE` **no** se puede usar un alias del `SELECT`, porque todavía no existe. MySQL sí permite alias en `GROUP BY`, `HAVING` y `ORDER BY`.
- El `ORDER BY` puede usar alias y también columnas que no están en el `SELECT` (si no hay `DISTINCT` ni `GROUP BY` que lo impidan).
- **Un `SELECT` siempre devuelve una tabla**, aunque sea de una fila y una columna. Por eso un `SELECT` se puede usar en el `FROM` de otro.

---

## 8.3 Proyección: la lista del `SELECT`

```sql
SELECT title, length, length / 60 AS horas, rental_rate * 1.21 AS precio_con_iva
FROM film;

SELECT CONCAT(last_name, ', ', first_name) AS cliente FROM customer;   -- "SMITH, MARY"
SELECT CONCAT_WS(' ', first_name, last_name) AS cliente FROM customer; -- "MARY SMITH"

SELECT DISTINCT rating FROM film;         -- sin repetidos
SELECT COUNT(DISTINCT customer_id) FROM rental;

SELECT 1 + 1, NOW(), VERSION();           -- un SELECT sin FROM es válido en MySQL
```

- `*` trae todas las columnas. Conviene evitarlo en consultas finales: es frágil y trae datos de más.
- **`CONCAT` con un `NULL` devuelve `NULL`.** `CONCAT_WS` saltea los nulos.
- Los parciales piden **nombres de columna exactos** ("ACTOR", "CANTPELIS"): siempre poner `AS NOMBRE`.

---

## 8.4 `WHERE`: filtrar filas

| Operador | Ejemplo | Nota |
|---|---|---|
| `=`, `<>` o `!=`, `<`, `<=`, `>`, `>=` | `length > 120` | |
| `AND`, `OR`, `NOT` | `rating = 'PG' AND length < 90` | `AND` tiene **más precedencia** que `OR`: usar paréntesis |
| `BETWEEN a AND b` | `length BETWEEN 60 AND 90` | **Inclusivo** en ambos extremos |
| `IN (lista)` | `rating IN ('G', 'PG')` | Equivale a varios `OR` |
| `LIKE` | `title LIKE 'A%'`, `title LIKE '_A%'` | `%` es cualquier cadena; `_` es un solo carácter |
| `IS NULL`, `IS NOT NULL` | `return_date IS NULL` | **Nunca** `= NULL` |

```sql
-- Alquileres de mayo de 2005 (rango semiabierto: funciona con DATETIME y usa índices)
SELECT * FROM rental
WHERE rental_date >= '2005-05-01' AND rental_date < '2005-06-01';

-- Equivalente, más legible, pero no aprovecha un índice sobre rental_date:
SELECT * FROM rental WHERE YEAR(rental_date) = 2005 AND MONTH(rental_date) = 5;
```

> **Cuidado con `BETWEEN` y fechas:** `rental_date BETWEEN '2005-05-01' AND '2005-05-31'` **excluye** el 31 de mayo después de las 00:00:00, porque `'2005-05-31'` equivale a `'2005-05-31 00:00:00'`.

### `NULL` y la lógica de tres valores

Cualquier comparación con `NULL` da **desconocido** (`UNKNOWN`), no verdadero ni falso. El `WHERE` solo deja pasar las filas donde la condición es **verdadera**.

| `AND` | V | F | ? |
|---|---|---|---|
| **V** | V | F | ? |
| **F** | F | F | F |
| **?** | ? | F | ? |

| `OR` | V | F | ? |
|---|---|---|---|
| **V** | V | V | V |
| **F** | V | F | ? |
| **?** | V | ? | ? |

`NOT ?` sigue siendo `?`.

```sql
SELECT NULL = NULL;          -- NULL (desconocido), no 1
SELECT NULL IS NULL;         -- 1
SELECT 5 NOT IN (1, 2, NULL);-- NULL, así que esa fila NO pasa el WHERE (ver 8.9)
SELECT NULL <=> NULL;        -- 1: el operador "null-safe" de MySQL
```

---

## 8.5 Ordenar y limitar

```sql
SELECT title, length FROM film
ORDER BY length DESC, title ASC      -- primero por duración descendente; los empates, por título
LIMIT 10;                            -- las 10 más largas

SELECT title FROM film ORDER BY title LIMIT 20, 10;   -- salta 20 y trae 10 (paginación)
-- equivalente: LIMIT 10 OFFSET 20
```

- En orden ascendente, MySQL pone los `NULL` **primero**.
- `LIMIT` sin `ORDER BY` devuelve filas "cualesquiera": no hay orden garantizado.
- **Empates:** "los 10 que más gastaron" con `LIMIT 10` corta arbitrariamente si el 10.º y el 11.º empatan. Si el enunciado dice "los 10", es aceptable. Si dice "el o los que más", hace falta comparar contra el máximo (sección 8.12).
- MySQL **no** permite `LIMIT` dentro de una subconsulta usada con `IN`, `ALL`, `ANY` o `SOME`. Sí lo permite en subconsultas escalares y en tablas derivadas.

---

## 8.6 Funciones útiles

| Grupo | Funciones |
|---|---|
| Cadenas | `CONCAT`, `CONCAT_WS`, `UPPER`, `LOWER`, `LENGTH` (bytes), `CHAR_LENGTH` (caracteres), `SUBSTRING(s, desde, largo)`, `LEFT`, `RIGHT`, `TRIM`, `REPLACE`, `LPAD` |
| Números | `ROUND(x, d)`, `TRUNCATE(x, d)`, `FLOOR`, `CEIL`, `ABS`, `MOD` |
| Fechas | `NOW()`, `CURDATE()`, `DATE(dt)`, `YEAR`, `MONTH`, `DAY`, `DAYNAME`, `DATEDIFF(a, b)` (días de a − b), `DATE_ADD(d, INTERVAL n DAY)` = `ADDDATE(d, n)`, `TIMESTAMPDIFF(HOUR, a, b)`, `DATE_FORMAT(d, '%Y-%m')` |
| Control | `IF(cond, a, b)`, `IFNULL(x, valor)`, `COALESCE(x, y, z)` (el primero no nulo), `NULLIF(a, b)`, `CASE` |

```sql
-- Alquileres no devueltos y vencidos (de la solución de la cátedra)
SELECT c.first_name, c.last_name, f.title
FROM rental r
JOIN inventory i ON i.inventory_id = r.inventory_id
JOIN film f      ON f.film_id = i.film_id
JOIN customer c  ON c.customer_id = r.customer_id
WHERE r.return_date IS NULL
  AND ADDDATE(r.rental_date, f.rental_duration) < NOW();

-- Días de demora de los alquileres devueltos fuera de término
SELECT c.first_name, c.last_name, f.title,
       DATEDIFF(r.return_date, r.rental_date) - f.rental_duration AS dias_demora
FROM rental r
JOIN inventory i ON i.inventory_id = r.inventory_id
JOIN film f      ON f.film_id = i.film_id
JOIN customer c  ON c.customer_id = r.customer_id
WHERE DATEDIFF(r.return_date, r.rental_date) > f.rental_duration;
```

### `CASE`

```sql
-- CASE simple: compara una expresión contra valores
SELECT title,
       CASE rating
           WHEN 'G'  THEN 'Apta todo público'
           WHEN 'PG' THEN 'Con guía de los padres'
           ELSE 'Otras'
       END AS clasificacion
FROM film;

-- CASE con condiciones: la primera que se cumple gana
SELECT title,
       CASE
           WHEN length < 60   THEN 'corta'
           WHEN length <= 120 THEN 'media'
           ELSE 'larga'
       END AS duracion
FROM film;
```

Si ninguna rama se cumple y no hay `ELSE`, el resultado es `NULL`.

---

## 8.7 Funciones de agregación

| Función | Devuelve | Con `NULL` |
|---|---|---|
| `COUNT(*)` | Cantidad de **filas** | Cuenta todas las filas, incluso las de puros `NULL` |
| `COUNT(col)` | Cantidad de valores **no nulos** de `col` | Ignora los `NULL` |
| `COUNT(DISTINCT col)` | Cantidad de valores **distintos** no nulos | Ignora los `NULL` |
| `SUM(col)`, `AVG(col)` | Suma, promedio | Ignoran los `NULL`. Sobre **cero filas** devuelven `NULL`, no 0 |
| `MIN(col)`, `MAX(col)` | Mínimo, máximo | Ignoran los `NULL` |

```sql
SELECT COUNT(*) AS alquileres, COUNT(return_date) AS devueltos,
       COUNT(*) - COUNT(return_date) AS no_devueltos
FROM rental;
```

> **"La cláusula GROUP BY es obligatoria para toda consulta que use funciones de agregación"**: **falso**. Sin `GROUP BY`, toda la tabla (después del `WHERE`) es **un solo grupo**: `SELECT AVG(length) FROM film`.

---

## 8.8 `GROUP BY` y `HAVING`

`GROUP BY` parte las filas en **grupos** con el mismo valor de las expresiones de agrupamiento, y produce **una fila por grupo**.

```sql
SELECT rating, COUNT(*) AS cantidad, AVG(length) AS duracion_promedio
FROM film
GROUP BY rating;
```

### La regla del `SELECT` con `GROUP BY` (`ONLY_FULL_GROUP_BY`)

> En un `SELECT` con `GROUP BY`, cada expresión de la lista debe ser: **(a)** parte del agrupamiento, **(b)** funcionalmente dependiente de él, o **(c)** una función de agregación. Es un V/F que siempre se toma, y es **verdadero**.

¿Por qué? Si agrupo por `rating` y pido `title`, cada grupo tiene cientos de títulos: ¿cuál mostrar? La consulta sería ambigua. Con `ONLY_FULL_GROUP_BY` activo (el default de MySQL 8, y **como se corrigen los parciales**), da error:

```sql
SELECT rating, title, COUNT(*) FROM film GROUP BY rating;
-- ERROR 1055: Expression #2 of SELECT list is not in GROUP BY clause
--             and contains nonaggregated column 'sakila.film.title'
```

**Dependencia funcional:** MySQL acepta columnas que dependen funcionalmente del agrupamiento cuando agrupás por la **PK**:

```sql
SELECT c.customer_id, c.first_name, c.last_name, COUNT(*) AS alquileres
FROM customer c JOIN rental r ON r.customer_id = c.customer_id
GROUP BY c.customer_id;   -- válido: first_name y last_name dependen de customer_id
```

Igual conviene listar todas las columnas en el `GROUP BY`: es portable y más claro.

**Otras reglas de `GROUP BY`:**

- Se puede agrupar por **expresiones y funciones**: `GROUP BY YEAR(rental_date), MONTH(rental_date)`. ("En el GROUP BY no se pueden poner llamadas a funciones" es **falso**.)
- Se puede usar `GROUP BY` **sin** funciones de agregación (equivale a `DISTINCT`).

### `HAVING`: filtrar grupos

```sql
-- Clientes con más de 40 alquileres
SELECT customer_id, COUNT(*) AS alquileres
FROM rental
GROUP BY customer_id
HAVING COUNT(*) > 40;
```

| | `WHERE` | `HAVING` |
|---|---|---|
| Se aplica | **Antes** de agrupar, sobre filas | **Después** de agrupar, sobre grupos |
| Puede usar agregaciones | No | Sí |
| Rendimiento | Conviene filtrar acá todo lo posible | Para lo que necesita agregados |

- **`HAVING` sin `GROUP BY` es válido**: todo el resultado es un grupo. `SELECT COUNT(*) FROM film HAVING COUNT(*) > 500`.
- "Cualquier predicado válido en `HAVING` lo es en `WHERE`": **falso** (las agregaciones).
- "Toda condición válida en `WHERE` lo es en `HAVING`": **falso** en general, porque en `HAVING` las columnas que no están en el `GROUP BY` deben ir agregadas.
- "`HAVING` es un filtro sobre el resultado de `FROM`, `WHERE` y `GROUP BY`": **verdadero**.

---

## 8.9 Joins en SQL

```sql
-- INNER JOIN: solo filas con pareja
SELECT f.title, l.name AS idioma
FROM film f
JOIN language l ON l.language_id = f.language_id;

-- LEFT JOIN: todas las de la izquierda
SELECT f.title, COUNT(i.inventory_id) AS copias
FROM film f
LEFT JOIN inventory i ON i.film_id = f.film_id
GROUP BY f.film_id, f.title;               -- las películas sin copias aparecen con 0

-- RIGHT JOIN: todas las de la derecha (equivale a un LEFT con las tablas invertidas)

-- CROSS JOIN: producto cartesiano
SELECT s.store_id, c.category_id FROM store s CROSS JOIN category c;   -- 2 × 16 = 32 filas

-- Self join: actores con el mismo apellido
SELECT a1.first_name, a2.first_name, a1.last_name
FROM actor a1
JOIN actor a2 ON a1.last_name = a2.last_name AND a1.actor_id < a2.actor_id;

-- Non-equi join: películas más largas que "ACADEMY DINOSAUR"
SELECT f.title
FROM film f
JOIN film ref ON ref.title = 'ACADEMY DINOSAUR' AND f.length > ref.length;
```

- **`USING (col)`** es una abreviatura de `ON a.col = b.col` y deja una sola columna `col`. Por ejemplo, `JOIN film_actor USING (film_id)`.
- **`NATURAL JOIN` está prohibido en la práctica con Sakila:** iguala `last_update`.
- **`FULL OUTER JOIN` no existe en MySQL.** Se emula así:

```sql
SELECT ... FROM a LEFT JOIN b ON ...
UNION
SELECT ... FROM a RIGHT JOIN b ON ...;
```

### `ON` vs. `WHERE` en un `LEFT JOIN` (trampa clásica)

"Todos los clientes con la cantidad de alquileres de mayo de 2005, **incluidos los que tienen 0**":

```sql
-- MAL: el WHERE descarta las filas con r.rental_date = NULL; el LEFT se vuelve INNER
SELECT c.customer_id, COUNT(r.rental_id) AS alq_mayo
FROM customer c
LEFT JOIN rental r ON r.customer_id = c.customer_id
WHERE r.rental_date >= '2005-05-01' AND r.rental_date < '2005-06-01'
GROUP BY c.customer_id;

-- BIEN: la condición sobre la tabla "opcional" va en el ON
SELECT c.customer_id, COUNT(r.rental_id) AS alq_mayo
FROM customer c
LEFT JOIN rental r
       ON r.customer_id = c.customer_id
      AND r.rental_date >= '2005-05-01' AND r.rental_date < '2005-06-01'
GROUP BY c.customer_id;
```

**Regla:** en un `LEFT JOIN`, las condiciones sobre la tabla de la **derecha** van en el `ON`; las condiciones sobre la tabla de la **izquierda** van en el `WHERE`.

### `COUNT(*)` vs. `COUNT(col)` después de un `LEFT JOIN`

En el ejemplo anterior, un cliente sin alquileres produce **una** fila con `r.*` en `NULL`. Entonces `COUNT(*)` da **1** (mal) y `COUNT(r.rental_id)` da **0** (bien). Después de un `LEFT JOIN`, **contar siempre una columna de la tabla derecha**, preferentemente su PK.

### Antijunta: "los que no tienen"

```sql
-- Películas que no están en el inventario (tres formas equivalentes)
SELECT f.title FROM film f
LEFT JOIN inventory i ON i.film_id = f.film_id
WHERE i.inventory_id IS NULL;

SELECT title FROM film f
WHERE NOT EXISTS (SELECT 1 FROM inventory i WHERE i.film_id = f.film_id);

SELECT title FROM film
WHERE film_id NOT IN (SELECT film_id FROM inventory);   -- ojo con los NULL (8.10)
```

---

## 8.10 Subconsultas

Una subconsulta es un `SELECT` dentro de otra sentencia. Como **todo `SELECT` devuelve una tabla**, se puede usar en cualquier lugar donde vaya una tabla o un valor.

| Tipo | Devuelve | Dónde se usa |
|---|---|---|
| **Escalar** | 1 fila × 1 columna | En el `SELECT`, en comparaciones del `WHERE`/`HAVING` |
| **De columna** | n filas × 1 columna | Con `IN`, `ANY`, `ALL` |
| **De tabla** (derivada) | n filas × m columnas | En el `FROM` (**con alias obligatorio**), con `EXISTS` |

### Correlacionada vs. no correlacionada

- **No correlacionada:** independiente de la consulta externa. Se puede evaluar una sola vez.
- **Correlacionada:** **referencia columnas de la consulta externa**, y conceptualmente se reevalúa por cada fila externa. "Una subconsulta interna puede hacer referencia a tablas de la consulta externa": **verdadero**.

### Subconsulta escalar (como atributo)

```sql
-- Título y cantidad de veces que fue alquilada (de "ejercicios de subconsultas")
SELECT f.title,
       (SELECT COUNT(*)
        FROM rental r JOIN inventory i ON i.inventory_id = r.inventory_id
        WHERE i.film_id = f.film_id) AS veces_alquilada        -- correlacionada
FROM film f;

-- Clientes cuyo pago promedio supera el promedio general (de la solución de la cátedra)
SELECT c.last_name, c.first_name
FROM customer c
JOIN (SELECT customer_id, AVG(amount) AS prom
      FROM payment GROUP BY customer_id) pc ON pc.customer_id = c.customer_id
WHERE pc.prom > (SELECT AVG(amount) FROM payment);              -- escalar, no correlacionada
```

Si una subconsulta escalar devuelve **más de una fila**, da error ("Subquery returns more than 1 row"). Si devuelve **cero filas**, vale `NULL`.

### Subconsulta en el `FROM` (tabla derivada)

```sql
-- Clientes con más de 30 alquileres, contando antes de filtrar
SELECT customer_id, total
FROM (SELECT customer_id, COUNT(*) AS total
      FROM rental GROUP BY customer_id) AS sub
WHERE total > 30;
```

Es **la** herramienta del parcial: como no se permite `WITH` ni tablas temporales, cada resultado intermedio se arma como tabla derivada y se junta con las demás.

### `IN` y `NOT IN`

```sql
-- Ciudades donde viven clientes cuyo apellido empieza con A
SELECT city FROM city
WHERE city_id IN (SELECT a.city_id FROM address a
                  WHERE a.address_id IN (SELECT address_id FROM customer
                                         WHERE last_name LIKE 'A%'));
```

> **Trampa de `NOT IN` con `NULL`:** si la subconsulta devuelve algún `NULL`, `x NOT IN (...)` nunca es verdadero, y la consulta devuelve **cero filas**. La razón: `x NOT IN (1, NULL)` equivale a `x <> 1 AND x <> NULL`, y lo segundo es desconocido. **`NOT EXISTS` no tiene este problema.** Usar `NOT IN` solo si la columna es `NOT NULL`.

### `EXISTS` y `NOT EXISTS`

`EXISTS (subconsulta)` es verdadero si la subconsulta devuelve **al menos una fila**. No importa qué columnas devuelva, por eso se escribe `SELECT 1`.

```sql
-- Categorías sin ninguna película asociada
SELECT name FROM category c
WHERE NOT EXISTS (SELECT 1 FROM film_category fc WHERE fc.category_id = c.category_id);
```

### `ANY` / `SOME` y `ALL`

| Expresión | Verdadera si... | Con conjunto vacío |
|---|---|---|
| `x > ANY (S)` (`SOME` es sinónimo) | `x` es mayor que **al menos uno** de `S` | Falsa |
| `x > ALL (S)` | `x` es mayor que **todos** los de `S` | **Verdadera** |
| `x = ANY (S)` | Equivale a `x IN (S)` | |
| `x <> ALL (S)` | Equivale a `x NOT IN (S)` | |

```sql
-- Actores que actuaron en al menos una película de menos de 70 minutos (de la cátedra)
SELECT a.first_name, a.last_name
FROM actor a
WHERE 70 > ANY (SELECT f.length
                FROM film f JOIN film_actor fa ON fa.film_id = f.film_id
                WHERE fa.actor_id = a.actor_id);

-- Películas más largas que alguna de las estrenadas en 2006
SELECT title, length FROM film
WHERE length > SOME (SELECT length FROM film WHERE release_year = 2006);
```

---

## 8.11 Operaciones de conjuntos

```sql
SELECT first_name, last_name FROM actor
UNION                          -- sin duplicados (UNION ALL los conserva y es más rápido)
SELECT first_name, last_name FROM customer;

-- MySQL 8.0.31+:
SELECT first_name FROM actor INTERSECT SELECT first_name FROM customer;
SELECT first_name FROM actor EXCEPT    SELECT first_name FROM customer;
```

Las dos consultas deben tener la **misma cantidad de columnas**, con tipos compatibles. Los nombres de las columnas del resultado son los de la primera.

---

## 8.12 Patrones avanzados (los del parcial)

### Patrón 1: división, "para todos"

"Actores que participaron en películas de **todas** las categorías" (de la solución de la cátedra):

```sql
-- Por conteo: si la cantidad de categorías distintas del actor es igual al total
SELECT a.first_name, a.last_name
FROM actor a
JOIN (SELECT fa.actor_id, COUNT(DISTINCT fc.category_id) AS cantcat
      FROM film_actor fa
      JOIN film_category fc ON fc.film_id = fa.film_id
      GROUP BY fa.actor_id
      HAVING cantcat = (SELECT COUNT(*) FROM category)) res
  ON res.actor_id = a.actor_id;

-- Por doble NOT EXISTS: "no existe una categoría en la que no haya actuado"
SELECT a.first_name, a.last_name
FROM actor a
WHERE NOT EXISTS (
    SELECT 1 FROM category c
    WHERE NOT EXISTS (
        SELECT 1
        FROM film_actor fa
        JOIN film_category fc ON fc.film_id = fa.film_id
        WHERE fa.actor_id = a.actor_id
          AND fc.category_id = c.category_id));
```

La cátedra comenta que la versión con `IN` y subconsulta correlacionada es "más ineficiente" que la versión con tabla derivada en el `FROM`, porque la derivada se calcula una sola vez.

### Patrón 2: todas las combinaciones, con 0 en lugar de `NULL`

"Por cada combinación cliente–categoría (**deben estar todas**), cantidad de alquileres; si no hay, poner 0":

```sql
SELECT CONCAT(c.first_name, ' ', c.last_name) AS CLIENTE,
       cat.name                               AS CATEGO,
       COUNT(x.rental_id)                     AS CANTALQ        -- cuenta solo los no nulos
FROM customer c
CROSS JOIN category cat                                          -- 1) todas las combinaciones
LEFT JOIN (SELECT r.rental_id, r.customer_id, fc.category_id     -- 2) los hechos, por separado
           FROM rental r
           JOIN inventory i      ON i.inventory_id = r.inventory_id
           JOIN film_category fc ON fc.film_id = i.film_id) x
       ON x.customer_id = c.customer_id AND x.category_id = cat.category_id
GROUP BY c.customer_id, c.first_name, c.last_name, cat.category_id, cat.name
ORDER BY CLIENTE, CATEGO;
```

Las claves del patrón:

1. **`CROSS JOIN`** de las dimensiones genera el "esqueleto" con todas las combinaciones.
2. Los hechos se juntan con **`LEFT JOIN`**, así las combinaciones sin hechos sobreviven.
3. **`COUNT(columna)`**, no `COUNT(*)`, y **`IFNULL(SUM(...), 0)`** para las sumas.

### Patrón 3: máximo por grupo, "el que más..."

"Para cada categoría, la película más alquilada". Hay tres técnicas sin `WITH`:

```sql
-- (a) Tabla derivada de conteos + tabla derivada de máximos, juntadas.
--     Devuelve TODOS los empatados.
SELECT t.category_id, t.film_id, t.alq
FROM (SELECT fc.category_id, i.film_id, COUNT(*) AS alq
      FROM rental r
      JOIN inventory i      ON i.inventory_id = r.inventory_id
      JOIN film_category fc ON fc.film_id = i.film_id
      GROUP BY fc.category_id, i.film_id) t
JOIN (SELECT category_id, MAX(alq) AS maximo
      FROM (SELECT fc.category_id, i.film_id, COUNT(*) AS alq
            FROM rental r
            JOIN inventory i      ON i.inventory_id = r.inventory_id
            JOIN film_category fc ON fc.film_id = i.film_id
            GROUP BY fc.category_id, i.film_id) t2
      GROUP BY category_id) m
  ON m.category_id = t.category_id AND m.maximo = t.alq;

-- (b) Subconsulta escalar correlacionada con ORDER BY ... LIMIT 1.
--     Devuelve UNO; el desempate es explícito.
SELECT cat.name,
       (SELECT f.title
        FROM film f
        JOIN film_category fc ON fc.film_id = f.film_id
        JOIN inventory i      ON i.film_id = f.film_id
        JOIN rental r         ON r.inventory_id = i.inventory_id
        WHERE fc.category_id = cat.category_id
        GROUP BY f.film_id, f.title
        ORDER BY COUNT(*) DESC, f.film_id
        LIMIT 1) AS MAS_ALQUILADA
FROM category cat;

-- (c) Funciones de ventana (MySQL 8). No usan WITH; verificar que el enunciado no las prohíba.
SELECT category_id, film_id, alq
FROM (SELECT fc.category_id, i.film_id, COUNT(*) AS alq,
             ROW_NUMBER() OVER (PARTITION BY fc.category_id
                                ORDER BY COUNT(*) DESC, i.film_id) AS rn
      FROM rental r
      JOIN inventory i      ON i.inventory_id = r.inventory_id
      JOIN film_category fc ON fc.film_id = i.film_id
      GROUP BY fc.category_id, i.film_id) x
WHERE rn = 1;
```

- Si el enunciado dice **"si hay empatados, poner uno"**: usar (b) o (c), o en (a) agregar un `GROUP BY category_id` con `MIN(film_id)`.
- Si dice **"el o los"**: usar (a), o en (c) cambiar `ROW_NUMBER` por `RANK`.

### Patrón 4: no inflar totales (la trampa del *fan-out*)

Cuando una fila se junta con **dos** tablas hijas independientes, cada fila de una se combina con **cada** fila de la otra, y los totales se multiplican:

```sql
-- MAL: cada alquiler del cliente se combina con cada pago del cliente
SELECT c.customer_id, COUNT(r.rental_id) AS alq, SUM(p.amount) AS pagado
FROM customer c
LEFT JOIN rental  r ON r.customer_id = c.customer_id
LEFT JOIN payment p ON p.customer_id = c.customer_id
GROUP BY c.customer_id;
-- Un cliente con 32 alquileres y 32 pagos da alq = 1024 y pagado ≈ 32 veces lo real.
```

Hay dos soluciones:

```sql
-- (1) Juntar por la clave correcta: el pago corresponde a UN alquiler
SELECT c.customer_id, COUNT(DISTINCT r.rental_id) AS alq, IFNULL(SUM(p.amount), 0) AS pagado
FROM customer c
LEFT JOIN rental  r ON r.customer_id = c.customer_id
LEFT JOIN payment p ON p.rental_id   = r.rental_id
GROUP BY c.customer_id;

-- (2) Pre-agregar cada hijo en su tabla derivada y juntar los resultados (1 fila por cliente)
SELECT c.customer_id,
       IFNULL(ra.alq, 0)    AS alq,
       IFNULL(pa.pagado, 0) AS pagado
FROM customer c
LEFT JOIN (SELECT customer_id, COUNT(*) AS alq
           FROM rental GROUP BY customer_id) ra ON ra.customer_id = c.customer_id
LEFT JOIN (SELECT customer_id, SUM(amount) AS pagado
           FROM payment GROUP BY customer_id) pa ON pa.customer_id = c.customer_id;
```

Por eso el ejercicio 4 de "consultas simples" pide **"no tomar en cuenta el atributo `customer_id` de la tabla `payment`"**: obliga a juntar pago con alquiler (solución 1). La solución 2 es la más robusta en general.

---

## 8.13 Modificar datos: `INSERT`, `UPDATE`, `DELETE`

```sql
-- INSERT de una o varias filas (las columnas omitidas toman su DEFAULT o AUTO_INCREMENT)
INSERT INTO actor (first_name, last_name) VALUES ('JUAN', 'PEREZ');
INSERT INTO actor (first_name, last_name) VALUES ('ANA', 'GOMEZ'), ('LUIS', 'DIAZ');
SELECT LAST_INSERT_ID();        -- el actor_id generado (unidad 10)

-- INSERT ... SELECT
INSERT INTO film_actor (actor_id, film_id)
SELECT LAST_INSERT_ID(), film_id FROM film WHERE title LIKE 'ACADEMY%';

-- Si existe la clave, actualizar
INSERT INTO category (category_id, name) VALUES (1, 'Action')
ON DUPLICATE KEY UPDATE name = VALUES(name);

-- UPDATE (¡siempre con WHERE!)
UPDATE film SET rental_rate = rental_rate * 1.10 WHERE rating = 'PG';

-- UPDATE con JOIN (sintaxis de MySQL)
UPDATE customer c
JOIN address a ON a.address_id = c.address_id
SET c.active = 0
WHERE a.district = 'California';

-- DELETE y DELETE con JOIN
DELETE FROM payment WHERE payment_id = 1;
DELETE p FROM payment p
JOIN rental r ON r.rental_id = p.rental_id
WHERE r.rental_date < '2005-05-25';
```

- **Integridad referencial:** borrar un `film` con alquileres falla por las FK con `RESTRICT`. Hay que borrar primero los hijos (ver la práctica de stored procedures de la unidad 10).
- **Safe update mode** (MySQL Workbench): rechaza `UPDATE` o `DELETE` sin un `WHERE` que use una clave (error 1175). Se desactiva con `SET SQL_SAFE_UPDATES = 0;`.
- Cada sentencia DML es una transacción si `autocommit` está activo (unidad 14).

---

## Trampas frecuentes (V/F del 2.º parcial)

| Afirmación | V/F | Por qué |
|---|---|---|
| Se puede formular una instrucción `SELECT` que no tenga la cláusula `FROM`. | **V** | `SELECT 1 + 1;` |
| Un `SELECT` puede devolver un escalar y no una tabla. | **F** | Siempre es una tabla (de 1×1, en ese caso). |
| `GROUP BY` solo se puede aplicar si hay funciones de agregación. | **F** | `GROUP BY` sin agregación es válido. |
| `GROUP BY` es obligatorio para usar `MAX`, `MIN`, `AVG`. | **F** | Sin `GROUP BY`, toda la tabla es un grupo. |
| En el `GROUP BY` solo se pueden poner atributos, no funciones. | **F** | `GROUP BY YEAR(fecha)` es válido. |
| Con `GROUP BY`, el `SELECT` solo puede tener columnas agrupadas, dependientes de ellas o agregaciones. | **V** | Regla `ONLY_FULL_GROUP_BY`. |
| Para usar `HAVING` se requiere `GROUP BY`. | **F** | `HAVING` sin `GROUP BY` trata todo como un grupo. |
| Todo predicado válido en `HAVING` lo es en `WHERE`. | **F** | En `WHERE` no hay agregaciones. |
| `HAVING` filtra el resultado de `FROM`, `WHERE` y `GROUP BY`. | **V** | Es un post-filtro. |
| El `LEFT JOIN` siempre produce filas con `NULL`. | **F** | Solo si hay filas izquierdas sin pareja. |
| El `LEFT JOIN` produce siempre tantas filas como la tabla izquierda. | **F** | Puede producir más, si hay varias parejas. |
| El operador de un join puede ser cualquier expresión lógica válida. | **V** | |
| El operador de un join siempre debe vincular tablas por una FK. | **F** | |
| Una subconsulta interna puede referenciar tablas de la externa. | **V** | Subconsulta correlacionada. |
| Solo se pueden usar subconsultas en el `WHERE` cuando no están afectadas por un join. | **F** | |
| `SELECT * FROM t1, t2` genera el producto cartesiano. | **V** | |
| Utilizar `LIMIT 1` es una práctica recomendada para optimizar consultas cuando necesitás obtener el mayor. | **V** (respuesta oficial del parcial) | Con `ORDER BY ... DESC LIMIT 1` el motor puede cortar apenas encuentra el primero, sobre todo con un índice. Pero ojo: devuelve **uno solo** aunque haya empates. Si el enunciado pide "el o los", hay que comparar contra `MAX`. |
| Con `LIMIT` en una consulta con joins, el límite se aplica a cada tabla por separado. | **F** | Se aplica al **resultado final**. |
| DML permite formular consultas sobre los datos. | **V** | |

---

## Autoevaluación (con Sakila)

<details>
<summary>1. Cantidad de películas por categoría, ordenadas de mayor a menor, mostrando el nombre de la categoría.</summary>

```sql
SELECT c.name AS categoria, COUNT(fc.film_id) AS peliculas
FROM category c
LEFT JOIN film_category fc ON fc.category_id = c.category_id
GROUP BY c.category_id, c.name
ORDER BY peliculas DESC;
```
</details>

<details>
<summary>2. Clientes que gastaron más de 150 en total, con su total, de mayor a menor.</summary>

```sql
SELECT c.customer_id, c.first_name, c.last_name, SUM(p.amount) AS total
FROM customer c
JOIN payment p ON p.customer_id = c.customer_id
GROUP BY c.customer_id, c.first_name, c.last_name
HAVING SUM(p.amount) > 150
ORDER BY total DESC;
```
</details>

<details>
<summary>3. Películas que nunca fueron alquiladas (incluyendo las que no tienen copias).</summary>

```sql
SELECT f.title
FROM film f
WHERE NOT EXISTS (SELECT 1
                  FROM inventory i
                  JOIN rental r ON r.inventory_id = i.inventory_id
                  WHERE i.film_id = f.film_id);
```
</details>

<details>
<summary>4. ¿Por qué esta consulta devuelve 1 para los actores sin películas? `SELECT a.actor_id, COUNT(*) FROM actor a LEFT JOIN film_actor fa ON fa.actor_id = a.actor_id GROUP BY a.actor_id`</summary>

Porque `COUNT(*)` cuenta la fila completada con `NULL` que genera el `LEFT JOIN`. Hay que usar `COUNT(fa.film_id)`.
</details>

<details>
<summary>5. Los 5 actores con más minutos actuados (suma de la duración de sus películas). (De la cátedra.)</summary>

```sql
SELECT a.first_name, a.last_name, len.duracion_total
FROM actor a
JOIN (SELECT fa.actor_id, SUM(f.length) AS duracion_total
      FROM film f JOIN film_actor fa ON fa.film_id = f.film_id
      GROUP BY fa.actor_id) len ON len.actor_id = a.actor_id
ORDER BY len.duracion_total DESC
LIMIT 5;
```
</details>

<details>
<summary>6. La o las películas con más actores.</summary>

```sql
SELECT f.title, t.cant
FROM film f
JOIN (SELECT film_id, COUNT(*) AS cant FROM film_actor GROUP BY film_id) t
  ON t.film_id = f.film_id
WHERE t.cant = (SELECT MAX(cant)
                FROM (SELECT COUNT(*) AS cant FROM film_actor GROUP BY film_id) x);
```
</details>

---

# Unidad 9 · Seguridad en bases de datos

> **Clase de la cátedra:** Clase 6, "MySQL Access Privilege System" (Algorry), y la sección de seguridad del complemento 2021 (Páez).
> **Lecturas:** Ramakrishnan cap. 21 · Silberschatz secc. 4.6 (autorización) y 9.7 (seguridad de aplicaciones) · Elmasri cap. 23 · **MySQL 8.0 Reference Manual**, cap. 6 "Security" (secc. 6.2 "Access Control and Account Management").

**Objetivos de la unidad**

- Distinguir autenticación, autorización y auditoría.
- Administrar usuarios, privilegios y roles en MySQL con `GRANT` y `REVOKE`.
- Usar vistas y procedimientos almacenados como mecanismos de seguridad.
- Entender el SQL injection y cómo se mitiga.

---

## 9.1 Conceptos

La seguridad de la información busca tres propiedades, la **tríada CID** (en inglés, CIA):

| Propiedad | Significado | Amenaza típica |
|---|---|---|
| **Confidencialidad** | Solo los autorizados acceden a los datos. | Un empleado lee sueldos ajenos; robo de una base de clientes. |
| **Integridad** | Los datos solo los modifican los autorizados, de la forma permitida. | Alguien cambia una nota; SQL injection que borra tablas. |
| **Disponibilidad** | Los autorizados pueden acceder cuando lo necesitan. | Ataque de denegación de servicio; borrado sin backup. |

Tres mecanismos las sostienen:

- **Autenticación:** ¿quién sos? Usuario y contraseña, certificados, etc.
- **Autorización:** ¿qué podés hacer? Privilegios y roles.
- **Auditoría:** ¿qué hiciste? Registro de operaciones.

### Modelos de control de acceso

| Modelo | Idea | En SQL |
|---|---|---|
| **Discrecional** (DAC) | El dueño de un objeto decide a quién darle permisos. | `GRANT` / `REVOKE` |
| **Basado en roles** (RBAC) | Los permisos se dan a **roles** ("ventas", "solo lectura") y los usuarios reciben roles. | `CREATE ROLE` (MySQL 8) |
| **Obligatorio** (MAC) | Niveles de clasificación (secreto, confidencial...) que el sistema impone. | Raro en motores comerciales; sistemas militares |

---

## 9.2 El sistema de privilegios de MySQL

### Cuentas

En MySQL, una cuenta es la combinación **usuario + host** desde donde se conecta: `'ana'@'localhost'` y `'ana'@'%'` son **cuentas distintas**. `%` es un comodín: cualquier host.

```sql
CREATE USER 'ana'@'localhost' IDENTIFIED BY 'Cl4ve-Segura!';
CREATE USER 'app'@'10.0.0.%'  IDENTIFIED BY '...';   -- solo desde esa subred
ALTER USER  'ana'@'localhost' IDENTIFIED BY 'otra-clave';
DROP USER   'ana'@'localhost';
SELECT user, host, plugin FROM mysql.user;           -- las contraseñas se guardan con hash
```

### Las dos etapas del control de acceso

```mermaid
flowchart LR
    C["Cliente se conecta como usuario@host con contraseña"] --> E1{"Etapa 1: verificación de conexión. ¿Existe la cuenta y la contraseña es correcta?"}
    E1 -- no --> R1["Acceso denegado"]
    E1 -- sí --> S["Sesión abierta"]
    S --> Q["Cada sentencia: SELECT, UPDATE, DROP..."]
    Q --> E2{"Etapa 2: verificación de la petición. ¿Tiene el privilegio en algún nivel?"}
    E2 -- no --> R2["ERROR 1142: command denied"]
    E2 -- sí --> OK["Se ejecuta"]
```

### `GRANT` y `REVOKE`

```sql
GRANT tipo_privilegio [(columnas)] [, tipo_privilegio [(columnas)]] ...
    ON {*.* | db.* | db.tabla | PROCEDURE db.proc}
    TO usuario [, usuario] ...
    [WITH GRANT OPTION];

REVOKE tipo_privilegio [(columnas)] [, ...]
    ON {*.* | db.* | db.tabla}
    FROM usuario [, usuario] ...;
```

> La diapositiva de la cátedra muestra la sintaxis vieja, `GRANT ... TO user IDENTIFIED BY 'pass'`. **En MySQL 8 ya no se puede crear usuarios con `GRANT`**: primero `CREATE USER`, después `GRANT`.

### Niveles de privilegio

| Nivel | Sintaxis | Alcance | Se guarda en |
|---|---|---|---|
| **Global** | `ON *.*` | Todas las bases del servidor | `mysql.user` |
| **Base de datos** | `ON sakila.*` | Todos los objetos de esa base | `mysql.db` |
| **Tabla** | `ON sakila.film` | Todas las columnas de la tabla | `mysql.tables_priv` |
| **Columna** | `GRANT SELECT (title, length) ON sakila.film` | Solo esas columnas | `mysql.columns_priv` |
| **Rutina** | `ON PROCEDURE sakila.rentar` | Un procedimiento o función | `mysql.procs_priv` |

Un privilegio otorgado a un nivel **amplio** alcanza a los niveles inferiores: `SELECT ON sakila.*` permite leer todas las tablas de `sakila`.

```sql
GRANT SELECT ON sakila.* TO 'ana'@'localhost';                         -- leer toda la base
GRANT INSERT, UPDATE ON sakila.rental TO 'cajero'@'%';                 -- operar alquileres
GRANT SELECT (customer_id, first_name, last_name)
      ON sakila.customer TO 'marketing'@'%';                           -- sin email ni dirección
GRANT EXECUTE ON PROCEDURE sakila.alta_alquiler TO 'app'@'10.0.0.%';  -- solo ejecutar el SP
REVOKE UPDATE ON sakila.rental FROM 'cajero'@'%';
SHOW GRANTS FOR 'ana'@'localhost';
```

### Tipos de privilegio (cátedra)

| Privilegio | Permite |
|---|---|
| `ALL [PRIVILEGES]` | Todos los privilegios, **excepto** `GRANT OPTION` |
| `USAGE` | **Ningún** privilegio: solo conectarse |
| `SELECT`, `INSERT`, `UPDATE`, `DELETE` | Las operaciones DML correspondientes |
| `CREATE`, `ALTER`, `DROP` | Crear, modificar y borrar tablas o bases |
| `INDEX` | `CREATE INDEX` y `DROP INDEX` |
| `CREATE VIEW`, `SHOW VIEW` | Crear y ver la definición de vistas |
| `CREATE ROUTINE`, `ALTER ROUTINE`, `EXECUTE` | Crear, modificar y ejecutar procedimientos y funciones |
| `TRIGGER` | Crear y borrar triggers |
| `CREATE TEMPORARY TABLES` | `CREATE TEMPORARY TABLE` |
| `LOCK TABLES` | `LOCK TABLES` |
| `FILE` | `SELECT ... INTO OUTFILE` y `LOAD DATA INFILE`: leer y escribir archivos del servidor (**peligroso**) |
| `PROCESS` | `SHOW FULL PROCESSLIST`: ver las consultas de otros |
| `RELOAD` | `FLUSH` |
| `SHUTDOWN` | Apagar el servidor |
| `SUPER` | Comandos de administración (obsoleto en 8.0, reemplazado por privilegios dinámicos) |
| `REPLICATION CLIENT`, `REPLICATION SLAVE` | Consultar el estado de la replicación; leer los binlogs del origen |
| `GRANT OPTION` | Usar `GRANT` y `REVOKE` para dar o quitar a otros los privilegios propios |

### `WITH GRANT OPTION`

Permite a quien recibe un privilegio **otorgarlo a otros**. Hay que usarlo con mucho cuidado: el control se vuelve difícil de rastrear.

```sql
GRANT SELECT ON sakila.* TO 'jefe'@'%' WITH GRANT OPTION;
-- 'jefe' ahora puede hacer: GRANT SELECT ON sakila.* TO 'pasante'@'%';
```

> En el estándar SQL, `REVOKE ... CASCADE` quita también los privilegios que el revocado había otorgado a otros. **MySQL no revoca en cascada**: si se le quita el privilegio a 'jefe', 'pasante' lo conserva.

---

## 9.3 Roles (MySQL 8)

Un **rol** es un conjunto de privilegios con nombre. Se otorgan privilegios al rol y el rol a los usuarios. Cuando cambia una responsabilidad, se modifica el rol y no cada usuario.

```sql
CREATE ROLE 'app_developer', 'app_read', 'app_write';

GRANT ALL ON app_db.* TO 'app_developer';
GRANT SELECT ON app_db.* TO 'app_read';
GRANT INSERT, UPDATE, DELETE ON app_db.* TO 'app_write';

GRANT 'app_developer' TO 'dev1'@'localhost';
GRANT 'app_read' TO 'read_user1'@'localhost', 'read_user2'@'localhost';
GRANT 'app_read', 'app_write' TO 'rw_user1'@'localhost';

-- Los roles otorgados no están activos por defecto: hay que activarlos
SET DEFAULT ROLE ALL TO 'rw_user1'@'localhost';
```

---

## 9.4 Vistas y procedimientos como mecanismos de seguridad

### Vistas: limitar filas y columnas

```sql
-- El personal de una sucursal solo ve a sus clientes y sin el email
CREATE VIEW v_clientes_tienda1 AS
SELECT customer_id, first_name, last_name, active
FROM customer
WHERE store_id = 1;

GRANT SELECT ON sakila.v_clientes_tienda1 TO 'empleado_t1'@'%';
-- Sin privilegios sobre la tabla customer: solo accede a través de la vista
```

### Procedimientos almacenados: limitar operaciones

```sql
CREATE PROCEDURE alta_alquiler(IN p_inv INT, IN p_cli INT, IN p_staff INT)
SQL SECURITY DEFINER     -- se ejecuta con los privilegios de quien lo creó
BEGIN
    -- valida las reglas de negocio e inserta (unidad 10)
END;

GRANT EXECUTE ON PROCEDURE sakila.alta_alquiler TO 'app'@'%';
-- La aplicación no puede hacer un INSERT arbitrario en rental: solo llamar al SP
```

Así se modelan y se **hacen cumplir** reglas de negocio. Por eso "usar stored procedures ayuda a mejorar la seguridad de la base de datos" es **verdadero**, y "las reglas de negocio no se pueden modelar usando stored procedures" es **falso**.

---

## 9.5 Buenas prácticas (tips de la cátedra, explicados)

| Recomendación | Por qué |
|---|---|
| No permitir el acceso de nadie a la tabla `mysql.user`. | Contiene las cuentas y los hashes de contraseña. |
| **No conceder más privilegios que los estrictamente necesarios.** | **Principio de mínimo privilegio.** Si una cuenta se ve comprometida, el daño es limitado. |
| No dejar jamás al usuario `root` sin contraseña. | Es la cuenta con todos los privilegios. |
| Usar `SHOW GRANTS` para verificar los privilegios otorgados. | Auditar periódicamente. |
| No almacenar contraseñas en texto plano: usar **hash**. | Aplica a las contraseñas de **tus usuarios** en tus tablas (por ejemplo, `staff.password` de Sakila guarda un hash SHA-1). Hoy se recomiendan funciones lentas con *salt*, como bcrypt o Argon2. |
| Usar claves seguras. | Largas, sin palabras de diccionario. |
| Usar un firewall; solo dar acceso al puerto 3306 a servidores de confianza. | La base no debe estar expuesta a Internet. |
| Las aplicaciones no deben confiar en ningún texto ingresado por el usuario. | Es la base de la defensa contra el SQL injection. |
| No transmitir datos sin cifrar por Internet. | Usar TLS: `CREATE USER ... REQUIRE SSL`. |

Otras medidas: **backups** probados (disponibilidad), **auditoría** (MySQL Enterprise Audit, triggers de auditoría), **cifrado en reposo** (InnoDB *tablespace encryption*) y separar las cuentas de la aplicación de las de los administradores.

---

## 9.6 SQL injection

> Es una falla de seguridad que afecta a las consultas **construidas dinámicamente** que incluyen datos ingresados por el usuario. Ocurre al **concatenar** datos externos en una consulta. (V/F del parcial: ambas afirmaciones son **verdaderas**.)

### Ejemplo 1 de la cátedra: consultas encadenadas

```text
// Programa cliente
txtUserId = getRequestString("UserId");
txtSQL = "SELECT * FROM Users WHERE UserId = " + txtUserId;
```

Si el usuario ingresa `105; DROP TABLE Suppliers`, la consulta que se ejecuta es:

```sql
SELECT * FROM Users WHERE UserId = 105; DROP TABLE Suppliers
```

El dato se convirtió en **código**.

### Ejemplo 2 de la cátedra: tautología

```text
txtSQL = 'SELECT * FROM Users WHERE Name ="' + uName + '" AND Pass ="' + uPass + '"';
```

Si en ambos campos se ingresa `" or ""="`, la consulta queda:

```sql
SELECT * FROM Users WHERE Name ="" or ""="" AND Pass ="" or ""=""
```

`""=""` siempre es verdadero, así que **devuelve todos los usuarios** y el atacante inicia sesión sin contraseña.

### Variantes

| Tipo | Idea |
|---|---|
| Tautología | `' OR '1'='1` hace verdadera la condición. |
| Comentario | `admin'--` comenta el resto de la consulta, incluida la verificación de la contraseña. |
| Consultas encadenadas | `; DROP TABLE ...` |
| `UNION` | `' UNION SELECT user, password FROM mysql.user --` agrega datos de otra tabla al resultado. |
| Ciega (*blind*) | Infiere datos por el comportamiento: si la página tarda (`SLEEP(5)`) o cambia. |

### Mitigación

**1. Consultas parametrizadas (*prepared statements*): la defensa principal.** La consulta se envía con **marcadores** (`?`) y los datos van **por separado**. El motor nunca interpreta los datos como SQL.

```text
// Pseudocódigo (equivale a PreparedStatement en Java, PDO en PHP, cursor.execute en Python)
sentencia ← conexion.preparar("SELECT * FROM Users WHERE Name = ? AND Pass = ?")
sentencia.asignar(1, uName)        // aunque uName sea  " or ""="  se compara como texto literal
sentencia.asignar(2, hash(uPass))
resultado ← sentencia.ejecutar()
```

En MySQL mismo:

```sql
PREPARE stmt FROM 'SELECT * FROM customer WHERE customer_id = ?';
SET @id = 105;
EXECUTE stmt USING @id;
DEALLOCATE PREPARE stmt;
```

**2. Procedimientos almacenados con parámetros**, "no usar concatenación de cadenas" (cátedra). Ojo: un SP que arma SQL dinámico concatenando parámetros (`CONCAT('SELECT ... ', p_filtro)` + `PREPARE`) es **igual de vulnerable**.

**3. Validar y sanear las entradas.** Si se espera un número, convertirlo (`(int) input`, como en el ejemplo de Páez). Usar listas blancas de valores y escapar caracteres especiales (`mysql_real_escape_string`). Es un complemento, no un reemplazo de los parámetros.

**4. Mínimo privilegio.** La cuenta de la aplicación no debería tener `DROP` ni `FILE`. Aunque haya una inyección, el daño queda limitado.

**5. No mostrar errores SQL al usuario final**, porque revelan la estructura de la base.

---

## Trampas frecuentes

- **`ALL PRIVILEGES` no incluye `GRANT OPTION`.**
- **`USAGE` = ningún privilegio.**
- **`'ana'@'localhost'` y `'ana'@'%'` son cuentas distintas.**
- **Un SP con SQL dinámico concatenado también es vulnerable** al SQL injection.
- **"El SQL injection se mitiga usando consultas parametrizadas desde las aplicaciones cliente"**: **verdadero**.
- **"A los usuarios se les deben otorgar los mínimos privilegios necesarios"**: **verdadero**.

---

## Autoevaluación

<details>
<summary>1. Escribí las sentencias para que 'reportes'@'%' pueda leer todas las tablas de sakila excepto ver los emails de los clientes.</summary>

```sql
CREATE USER 'reportes'@'%' IDENTIFIED BY '...';
-- Se otorga tabla por tabla (no sakila.*) y en customer, solo algunas columnas:
GRANT SELECT ON sakila.film TO 'reportes'@'%';
GRANT SELECT ON sakila.rental TO 'reportes'@'%';
-- ... resto de las tablas ...
GRANT SELECT (customer_id, store_id, first_name, last_name, address_id, active, create_date)
      ON sakila.customer TO 'reportes'@'%';
```

Otra opción: una vista sin la columna email y `GRANT SELECT` sobre la vista.
</details>

<details>
<summary>2. ¿Por qué un prepared statement evita el SQL injection y escapar comillas a mano no siempre?</summary>

Porque en el prepared statement la estructura de la consulta se compila antes de recibir los datos, y estos se tratan siempre como valores, nunca como código. Escapar a mano depende de no olvidarse ningún caso: charsets, números sin comillas, etc.
</details>

<details>
<summary>3. ¿Qué hace `WITH GRANT OPTION` y qué riesgo tiene?</summary>

Permite que el receptor otorgue a otros los privilegios recibidos. El riesgo es la pérdida de control sobre quién tiene acceso, sobre todo porque MySQL no revoca en cascada.
</details>

---

# Unidad 10 · Programación en SQL: procedimientos, funciones y triggers

> **Clase de la cátedra:** Clase 11 (Algorry): `SELECT`/`CASE`, transacciones, stored procedures, variables, sentencias de control, cursores, triggers y `LAST_INSERT_ID()`.
> **Lecturas:** Silberschatz cap. 5 (funciones, procedimientos y triggers) · Ramakrishnan cap. 6 · Elmasri cap. 9 · **MySQL 8.0 Reference Manual**, secc. 13.6 "Compound Statement Syntax" y cap. 25 "Stored Objects".
> **Práctica:** unidades 11 (stored procedures) y 12 (triggers) de la guía de aprendizaje de SQL (`Ejercicios SQL/`).

**Objetivos de la unidad**

- Escribir procedimientos almacenados con parámetros, variables y control de flujo.
- Recorrer resultados con cursores y manejar errores con *handlers*.
- Escribir funciones de usuario y triggers, y saber usar `NEW` y `OLD`.
- Implementar reglas de negocio de forma segura, dentro de transacciones.

---

## 10.1 ¿Por qué programar dentro de la base?

SQL es declarativo, pero muchas tareas necesitan lógica **procedural**: validar, decidir, repetir. Se puede hacer en la aplicación o en el servidor de base de datos.

| Ventajas de programar en el servidor | Desventajas |
|---|---|
| Las **reglas de negocio** quedan centralizadas: todas las aplicaciones las respetan. | Poca **portabilidad**: la sintaxis cambia entre motores (MySQL, PL/SQL de Oracle, T-SQL de SQL Server). |
| **Seguridad:** se otorga `EXECUTE` sobre el procedimiento y no acceso directo a las tablas (unidad 9). | Es más difícil de depurar, testear y versionar. |
| **Rendimiento:** menos viajes de red; el procesamiento ocurre junto a los datos. | Sobrecarga del servidor de base de datos. |
| Reutilización. | La lógica queda repartida entre la aplicación y la base. |

### Tipos de programas (cátedra)

| Tipo | Se ejecuta... | Devuelve |
|---|---|---|
| **Procedimiento almacenado** (*stored procedure*, SP) | Explícitamente, con `CALL` | Conjuntos de resultados y parámetros `OUT` |
| **Función de usuario** | Dentro de una expresión: `SELECT fn(x)` | Un **valor** escalar |
| **Desencadenador** (*trigger*) | **Automáticamente** ante un `INSERT`, `UPDATE` o `DELETE` sobre una tabla | Nada |
| Evento (extra) | Automáticamente, según un horario | Nada |

---

## 10.2 El delimitador

El cliente `mysql` (y Workbench) separa las sentencias por `;`. Un procedimiento tiene muchos `;` adentro, así que se cambia temporalmente el delimitador para que el cuerpo se envíe completo:

```sql
DELIMITER //
CREATE PROCEDURE hola()
BEGIN
    SELECT 'hola';
    SELECT 'mundo';
END //
DELIMITER ;
```

`DELIMITER` no es SQL: es una instrucción **del cliente**. phpMyAdmin tiene un campo aparte para el delimitador.

---

## 10.3 Procedimientos almacenados

```sql
DELIMITER //
CREATE PROCEDURE nombre ([IN | OUT | INOUT] param tipo, ...)
    [SQL SECURITY {DEFINER | INVOKER}]
    [COMMENT 'texto']
BEGIN
    -- declaraciones (en este orden): variables, condiciones, cursores, handlers
    -- sentencias
END //
DELIMITER ;

CALL nombre(argumentos);
DROP PROCEDURE IF EXISTS nombre;
SHOW CREATE PROCEDURE nombre;
```

| Modo | El llamador → el SP | El SP → el llamador |
|---|---|---|
| `IN` (por defecto) | Pasa un valor | — |
| `OUT` | — | Devuelve un valor |
| `INOUT` | Pasa un valor | Devuelve el valor modificado |

```sql
DELIMITER //
CREATE PROCEDURE cantidad_alquileres(IN p_cliente SMALLINT, OUT p_cant INT)
BEGIN
    SELECT COUNT(*) INTO p_cant
    FROM rental
    WHERE customer_id = p_cliente;
END //
DELIMITER ;

CALL cantidad_alquileres(1, @c);
SELECT @c;      -- 32
```

---

## 10.4 Variables

| Clase | Sintaxis | Alcance |
|---|---|---|
| **Local** | `DECLARE v INT DEFAULT 0;` | El bloque `BEGIN ... END` donde se declaró |
| **De usuario** (de sesión) | `@v`, sin declaración | Toda la sesión (conexión) |
| **De sistema** | `@@autocommit`, `@@sql_mode` | Global o de sesión |

```sql
DECLARE var_name [, ...] tipo [DEFAULT valor];

SET var_name = expr [, var_name = expr] ...;
SELECT col1, col2 INTO var1, var2 FROM ... ;            -- la consulta debe devolver UNA fila
SET var_name = (SELECT col FROM ... LIMIT 1);           -- ¡paréntesis obligatorios!
```

Ejemplos de la cátedra:

```sql
DECLARE miVar INT;
SET miVar = 10;
SELECT data INTO miVar FROM test.t1 LIMIT 1;
SET miVar = (SELECT data FROM test.t1 LIMIT 1);   -- en la diapositiva figura sin paréntesis: así da error
```

- `DECLARE` solo puede ir **al principio** de un bloque `BEGIN ... END`.
- Si `SELECT ... INTO` no encuentra filas, la variable **no cambia** y se genera la condición `NOT FOUND`. Si encuentra más de una fila, da error.

---

## 10.5 Sentencias de control de flujo

### `IF`

```sql
IF condicion THEN sentencias
[ELSEIF condicion THEN sentencias] ...
[ELSE sentencias]
END IF;

IF n > m THEN SET s = '>';
ELSEIF n = m THEN SET s = '=';
ELSE SET s = '<';
END IF;
```

### `CASE` (sentencia)

```sql
CASE v
    WHEN 2 THEN SELECT v;
    WHEN 3 THEN SELECT 0;
    ELSE SELECT 1;
END CASE;
```

> La **sentencia** `CASE` sin `ELSE`, si ninguna rama coincide, **da error** ("Case not found for CASE statement"). La **expresión** `CASE` de un `SELECT` devuelve `NULL`. No hay que confundirlas.

### Bucles

```sql
-- LOOP: infinito hasta un LEAVE. ITERATE salta a la próxima vuelta.
etiqueta1: LOOP
    SET p1 = p1 + 1;
    IF p1 < 10 THEN ITERATE etiqueta1; END IF;
    LEAVE etiqueta1;
END LOOP etiqueta1;

-- WHILE: evalúa ANTES (puede no ejecutarse nunca)
WHILE v1 > 0 DO
    SET v1 = v1 - 1;
END WHILE;

-- REPEAT: evalúa DESPUÉS (se ejecuta al menos una vez)
SET x = 0;
REPEAT
    SET x = x + 1;
UNTIL x > p1
END REPEAT;
```

| Bucle | Evalúa la condición | Mínimo de vueltas | Salida |
|---|---|---|---|
| `LOOP` | No tiene condición | 1 | `LEAVE etiqueta` |
| `WHILE` | Al principio | 0 | Cuando la condición es falsa |
| `REPEAT` | Al final | 1 | Cuando la condición es **verdadera** |

`LEAVE` también sirve para salir de un bloque `BEGIN ... END` con etiqueta: es la forma de hacer un "return" anticipado en un procedimiento.

---

## 10.6 Cursores

Un **cursor** permite recorrer **fila por fila** el resultado de una consulta. En MySQL son de solo lectura, solo avanzan hacia adelante y no se pueden reposicionar.

```text
DECLARE nombre CURSOR FOR consulta     -- 1. declarar (después de las variables)
DECLARE CONTINUE HANDLER FOR NOT FOUND SET fin = 1   -- 2. qué hacer al terminar
OPEN nombre                            -- 3. ejecutar la consulta
FETCH nombre INTO var1, var2           -- 4. traer la fila siguiente (repetir)
CLOSE nombre                           -- 5. liberar
```

Patrón completo y correcto:

```sql
DELIMITER //
CREATE PROCEDURE marcar_clientes_morosos()
BEGIN
    DECLARE fin INT DEFAULT 0;
    DECLARE v_cliente SMALLINT;
    DECLARE cur CURSOR FOR
        SELECT DISTINCT customer_id FROM rental WHERE return_date IS NULL;
    DECLARE CONTINUE HANDLER FOR NOT FOUND SET fin = 1;   -- sin esto, el bucle nunca termina

    OPEN cur;
    leer: LOOP
        FETCH cur INTO v_cliente;
        IF fin = 1 THEN
            LEAVE leer;
        END IF;
        UPDATE customer SET active = 0 WHERE customer_id = v_cliente;
    END LOOP leer;
    CLOSE cur;
END //
DELIMITER ;
```

> El ejemplo `curdemo` de la diapositiva usa la variable `done` pero **omite** la línea `DECLARE CONTINUE HANDLER FOR NOT FOUND SET done = 1;`. Sin ella, cuando se acaban las filas el `FETCH` termina el procedimiento con un error.

**¿Cursor o SQL de conjuntos?** El ejemplo anterior se resuelve con una sola sentencia:

```sql
UPDATE customer SET active = 0
WHERE customer_id IN (SELECT customer_id FROM rental WHERE return_date IS NULL);
```

Casi siempre es más rápido. Los cursores se justifican cuando cada fila requiere una lógica compleja que no se puede expresar en SQL.

---

## 10.7 Manejo de errores

```sql
DECLARE {CONTINUE | EXIT} HANDLER FOR condicion [, condicion] ... sentencia;
-- condicion: SQLEXCEPTION | SQLWARNING | NOT FOUND | código_mysql | SQLSTATE 'xxxxx'
```

- `CONTINUE`: ejecuta la sentencia del handler y **sigue** después de la sentencia que falló.
- `EXIT`: ejecuta la sentencia del handler y **sale** del bloque `BEGIN ... END`.

**Lanzar un error propio** (por ejemplo, para que un trigger rechace una operación):

```sql
SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'El cliente está inactivo';
```

`45000` es el SQLSTATE genérico de "excepción definida por el usuario". `RESIGNAL` vuelve a lanzar el error capturado, y `GET DIAGNOSTICS` lee sus detalles.

---

## 10.8 Transacciones dentro de un procedimiento

Un procedimiento que hace varias modificaciones debe ser **atómico** (unidad 14): o se hacen todas, o ninguna.

```sql
DELIMITER //
CREATE PROCEDURE transferir_inventario(IN p_inv MEDIUMINT, IN p_tienda_destino TINYINT)
BEGIN
    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        ROLLBACK;     -- deshace todo lo hecho
        RESIGNAL;     -- informa el error al llamador
    END;

    START TRANSACTION;
        UPDATE inventory SET store_id = p_tienda_destino WHERE inventory_id = p_inv;
        INSERT INTO movimiento_inventario (inventory_id, store_id, fecha)  -- tabla de ejemplo
        VALUES (p_inv, p_tienda_destino, NOW());
    COMMIT;
END //
DELIMITER ;
```

Ciclo de vida (cátedra): `START TRANSACTION` → ejecución → `COMMIT` si todo salió bien, o `ROLLBACK` si hubo una falla.

> **No se puede hacer `COMMIT` ni `ROLLBACK` dentro de un trigger**: el trigger forma parte de la transacción de la sentencia que lo disparó.

---

## 10.9 Funciones de usuario

```sql
DELIMITER //
CREATE FUNCTION recaudacion_film(p_film SMALLINT)
RETURNS DECIMAL(10,2)
READS SQL DATA                 -- declara que lee datos pero no los modifica
BEGIN
    DECLARE v_total DECIMAL(10,2);
    SELECT IFNULL(SUM(p.amount), 0) INTO v_total
    FROM inventory i
    JOIN rental r  ON r.inventory_id = i.inventory_id
    JOIN payment p ON p.rental_id = r.rental_id
    WHERE i.film_id = p_film;
    RETURN v_total;
END //
DELIMITER ;

SELECT title, recaudacion_film(film_id) AS recaudado FROM film ORDER BY recaudado DESC LIMIT 5;
```

- Devuelven **un** valor con `RETURN`; solo tienen parámetros de entrada.
- Hay que declarar si son `DETERMINISTIC` (misma entrada, mismo resultado), `NO SQL`, `READS SQL DATA` o `MODIFIES SQL DATA`. Con el binlog activo, MySQL exige alguna de esas declaraciones (o `log_bin_trust_function_creators = 1`).
- Usar una función en el `SELECT` la ejecuta **una vez por fila**. Sobre tablas grandes, un join con agregación suele ser mucho más rápido.

---

## 10.10 Triggers (desencadenadores)

```sql
CREATE TRIGGER nombre
    {BEFORE | AFTER} {INSERT | UPDATE | DELETE}
    ON tabla
    FOR EACH ROW
    [{FOLLOWS | PRECEDES} otro_trigger]
    cuerpo;
```

- **Momento:** `BEFORE` (antes de modificar la fila: permite validar o cambiar los valores) o `AFTER` (después: para auditar o propagar).
- **Evento:** `INSERT` (también por `LOAD DATA` y `REPLACE`), `UPDATE` o `DELETE` (no lo disparan `TRUNCATE` ni `DROP`).
- **`FOR EACH ROW`:** MySQL solo tiene triggers **por fila**: se ejecutan una vez por cada fila afectada.

### `NEW` y `OLD`

> `OLD` es un alias de la fila con los valores **antes** de ser modificada o eliminada. `NEW` es un alias de la fila con los valores **después** de ser modificada o insertada. (Cátedra)

| Evento | `OLD` | `NEW` |
|---|---|---|
| `INSERT` | No existe | La fila nueva |
| `UPDATE` | La fila antes del cambio | La fila después del cambio |
| `DELETE` | La fila borrada | No existe |

- `OLD` es **de solo lectura**.
- En un trigger `BEFORE` se puede **modificar** `NEW`: `SET NEW.col = valor` (requiere el privilegio `UPDATE`). En un `AFTER` ya no, porque la fila ya se escribió.

### Ejemplo de la cátedra: acumular

```sql
CREATE TABLE account (acct_num INT, amount DECIMAL(10,2));

CREATE TRIGGER ins_sum BEFORE INSERT ON account
FOR EACH ROW SET @sum = @sum + NEW.amount;

SET @sum = 0;
INSERT INTO account VALUES (137, 14.98), (141, 1937.50), (97, -100.00);
SELECT @sum AS 'Total amount inserted';      -- 1852.48
```

### Usos típicos

**1. Auditoría (historial de cambios):**

```sql
CREATE TABLE film_precio_hist (
    film_id SMALLINT UNSIGNED, precio_anterior DECIMAL(4,2), precio_nuevo DECIMAL(4,2),
    usuario VARCHAR(100), fecha DATETIME
);

DELIMITER //
CREATE TRIGGER trg_film_precio AFTER UPDATE ON film
FOR EACH ROW
BEGIN
    IF NEW.rental_rate <> OLD.rental_rate THEN
        INSERT INTO film_precio_hist
        VALUES (OLD.film_id, OLD.rental_rate, NEW.rental_rate, CURRENT_USER(), NOW());
    END IF;
END //
DELIMITER ;
```

**2. Validación de reglas de negocio:**

```sql
DELIMITER //
CREATE TRIGGER trg_rental_cliente_activo BEFORE INSERT ON rental
FOR EACH ROW
BEGIN
    IF (SELECT active FROM customer WHERE customer_id = NEW.customer_id) = 0 THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'No se puede alquilar a un cliente inactivo';
    END IF;
END //
DELIMITER ;
```

**3. Completar o normalizar datos:**

```sql
CREATE TRIGGER trg_actor_mayus BEFORE INSERT ON actor
FOR EACH ROW SET NEW.first_name = UPPER(NEW.first_name), NEW.last_name = UPPER(NEW.last_name);
```

**4. Mantener datos derivados o redundantes** (desnormalización controlada, unidad 5). Por ejemplo, actualizar un contador de alquileres por película.

### Limitaciones en MySQL

- Un trigger **no puede modificar la tabla que lo disparó** con `INSERT`, `UPDATE` o `DELETE` (error 1442). Para cambiar la fila en curso: `BEFORE` + `SET NEW.col`.
- No puede usar `COMMIT`, `ROLLBACK` ni `START TRANSACTION`.
- Las acciones en cascada de las claves foráneas (`ON DELETE CASCADE`) **no disparan** triggers en las tablas hijas.
- Puede haber varios triggers con el mismo momento y evento; se ordenan con `FOLLOWS` y `PRECEDES`.
- `SHOW TRIGGERS;` y `DROP TRIGGER [IF EXISTS] nombre;`.

---

## 10.11 `LAST_INSERT_ID()`

> Devuelve el valor del último identificador autonumérico (`AUTO_INCREMENT`) creado **por esta conexión**. (Cátedra)

- Es **por conexión**: si otro usuario inserta al mismo tiempo, no interfiere. Por eso es seguro en entornos concurrentes, a diferencia de `SELECT MAX(id)`.
- En un `INSERT` de varias filas, devuelve el ID de la **primera** fila insertada.
- No cambia si el `INSERT` falla.

---

## 10.12 Ejercicios de la cátedra resueltos (sobre Sakila)

### Ejemplo simple: `AltaInventory`

```sql
DELIMITER //
CREATE PROCEDURE AltaInventory(IN vfilm_id INT, IN vstore_id INT)
BEGIN
    DECLARE cant INT;
    SELECT COUNT(*) INTO cant FROM film WHERE film_id = vfilm_id;
    IF cant = 0 THEN
        SELECT 'ERROR';
    ELSE
        INSERT INTO inventory (film_id, store_id) VALUES (vfilm_id, vstore_id);
        SELECT 'ok';
    END IF;
END //
DELIMITER ;
```

### Práctica 1: dar de baja el pago de un alquiler

> Reciba como parámetro el número de id del alquiler cuyo pago se debe dar de baja. Verifique que el alquiler existe; si no, emita una tabla con un solo registro y un campo ERR con valor -1, y termine. Verifique que el alquiler esté pago; si no, emita ERR = -2 y termine. Elimine el pago de la tabla `payment`.

```sql
DELIMITER //
CREATE PROCEDURE baja_pago(IN p_rental INT)
proc: BEGIN
    IF NOT EXISTS (SELECT 1 FROM rental WHERE rental_id = p_rental) THEN
        SELECT -1 AS ERR;
        LEAVE proc;                         -- "termine"
    END IF;

    IF NOT EXISTS (SELECT 1 FROM payment WHERE rental_id = p_rental) THEN
        SELECT -2 AS ERR;
        LEAVE proc;
    END IF;

    DELETE FROM payment WHERE rental_id = p_rental;
    SELECT 0 AS ERR;                        -- éxito (opcional)
END //
DELIMITER ;
```

### Práctica 2: dar de baja una película (`chaufilm`)

> Reciba el idFilm a eliminar. Controle que exista (si no, "FILM INEXISTENTE"). Controle que no haya ningún alquiler de copias de ese film (si no, "FILM CON ALQUILERES"). Realice las eliminaciones necesarias para no dejar inconsistencias y remueva el film sin producir error de consistencia.

```sql
DELIMITER //
CREATE PROCEDURE chaufilm(IN idfilm INT)
proc: BEGIN
    DECLARE cant INT;
    DECLARE EXIT HANDLER FOR SQLEXCEPTION BEGIN ROLLBACK; RESIGNAL; END;

    SELECT COUNT(*) INTO cant FROM film WHERE film_id = idfilm;
    IF cant = 0 THEN
        SELECT 'FILM INEXISTENTE' AS resultado;
        LEAVE proc;
    END IF;

    SELECT COUNT(*) INTO cant
    FROM rental JOIN inventory ON rental.inventory_id = inventory.inventory_id
    WHERE inventory.film_id = idfilm;
    IF cant > 0 THEN
        SELECT 'FILM CON ALQUILERES' AS resultado;
        LEAVE proc;
    END IF;

    START TRANSACTION;                       -- todas las bajas o ninguna
        DELETE FROM film_actor    WHERE film_id = idfilm;   -- primero los hijos (FK)
        DELETE FROM film_category WHERE film_id = idfilm;
        DELETE FROM inventory     WHERE film_id = idfilm;
        DELETE FROM film_text     WHERE film_id = idfilm;
        DELETE FROM film          WHERE film_id = idfilm;   -- al final, el padre
    COMMIT;
    SELECT 'OK' AS resultado;
END //
DELIMITER ;
```

Observaciones sobre la solución publicada en el aula:

- Tiene un error de tipeo: `delete from film_text where film_id = id_film;` usa `id_film` en lugar de `idfilm`.
- No usa transacción. Si falla a mitad, quedan borrados parciales. Con `START TRANSACTION` + handler, la baja es atómica.
- El **orden** importa: se borran primero las filas que referencian a `film` (por las FK con `RESTRICT`) y al final la película.

### Práctica 3: alta de un alquiler (`altarenta`)

```sql
DELIMITER //
CREATE PROCEDURE altarenta(IN invid INT, IN cliid INT, IN staffid INT)
pro: BEGIN
    DECLARE cant INT;
    -- ¿La copia está alquilada (sin devolver)?
    SELECT COUNT(*) INTO cant FROM rental
    WHERE inventory_id = invid AND return_date IS NULL;
    IF cant > 0 THEN
        SELECT 'ERROR, figura alquilada' AS resultado;
        LEAVE pro;
    END IF;

    INSERT INTO rental (rental_date, inventory_id, customer_id, staff_id)
    VALUES (NOW(), invid, cliid, staffid);
    SELECT LAST_INSERT_ID() AS rental_id;    -- el id del alquiler creado
END //
DELIMITER ;
```

**Problema de concurrencia** (unidad 15): entre el `SELECT COUNT(*)` y el `INSERT`, otra sesión podría alquilar la misma copia. Para evitarlo, se toma un cierre al leer, dentro de una transacción:

```sql
START TRANSACTION;
SELECT COUNT(*) INTO cant FROM rental
WHERE inventory_id = invid AND return_date IS NULL
FOR UPDATE;          -- cierre exclusivo sobre las filas leídas (y el hueco del índice)
-- ... IF ... INSERT ...
COMMIT;
```

---

## Trampas frecuentes

- **`SET v = SELECT ...` sin paréntesis es un error de sintaxis.**
- **`DECLARE` fuera del principio del bloque** es un error. El orden es: variables, condiciones, cursores, handlers.
- **Cursor sin handler `NOT FOUND`:** el `FETCH` del final falla.
- **Sentencia `CASE` sin `ELSE`** da error si nada coincide.
- **Trigger que modifica su propia tabla:** error 1442. Hay que usar `BEFORE` + `SET NEW`.
- **"Las reglas de negocio no se pueden modelar con stored procedures"**: **falso**.
- **"Al igual que la pseudo-fila NEW puede ser alterada con SET en los triggers BEFORE, la pseudo-fila OLD permite modificar sus valores durante un UPDATE o DELETE"**: **falso**. `OLD` es de solo lectura.

---

## Autoevaluación

<details>
<summary>1. ¿Qué diferencia hay entre un procedimiento y una función?</summary>

El procedimiento se invoca con `CALL`, puede devolver varios resultados y parámetros `OUT`, y puede modificar datos y manejar transacciones. La función devuelve un único valor con `RETURN` y se usa dentro de expresiones (`SELECT fn(x)`).
</details>

<details>
<summary>2. Escribí un trigger que impida registrar un pago con monto negativo.</summary>

```sql
DELIMITER //
CREATE TRIGGER trg_payment_monto BEFORE INSERT ON payment
FOR EACH ROW
BEGIN
    IF NEW.amount < 0 THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'El monto no puede ser negativo';
    END IF;
END //
DELIMITER ;
```

Desde MySQL 8.0.16 también alcanza con `CHECK (amount >= 0)`.
</details>

<details>
<summary>3. En un trigger AFTER UPDATE, ¿se puede hacer SET NEW.precio = 10?</summary>

No. Solo en triggers `BEFORE` se puede modificar `NEW`, porque en `AFTER` la fila ya fue escrita.
</details>

<details>
<summary>4. ¿Por qué `LAST_INSERT_ID()` es más seguro que `SELECT MAX(rental_id) FROM rental`?</summary>

Porque es por conexión: devuelve el ID que generó **esta** sesión, aunque otras inserten al mismo tiempo. `MAX` puede devolver el ID insertado por otro usuario.
</details>

---

# Unidad 11 · Almacenamiento y estructura física

> **Clase de la cátedra:** Clase 9, "Estructura Física de las Bases de Datos" (Algorry), primera parte, y "Estructura física" del complemento 2021 (Páez).
> **Lecturas:** **Ramakrishnan caps. 8 y 9** (la clase sigue este libro) · Silberschatz cap. 10 · Elmasri cap. 13 · Garcia-Molina, Ullman y Widom, capítulos de almacenamiento.

**Objetivos de la unidad**

- Entender por qué el acceso a disco domina el costo de cualquier operación de base de datos.
- Conocer cómo el SGBD gestiona la memoria con el **buffer** y sus políticas de reemplazo.
- Saber cómo se representan los registros en páginas y las páginas en archivos.
- Comparar archivos heap, ordenados y hash según el costo de cada operación.

---

## 11.1 ¿Por qué importa dónde están los datos?

### Jerarquía de memoria

| Nivel | Tiempo de acceso aproximado | Capacidad típica | ¿Volátil? |
|---|---|---|---|
| Registros y caché de CPU | 1–10 ns | KB–MB | Sí |
| Memoria principal (RAM) | ~100 ns | GB | **Sí** |
| SSD (disco de estado sólido) | ~0,1 ms (100.000 ns) | TB | No |
| HDD (disco magnético) | ~5–10 ms (10.000.000 ns) | TB | No |
| Cinta / almacenamiento en frío | segundos o minutos | PB | No |

**Conclusiones:**

1. Los datos **viven en el disco** (persistente, grande y barato), pero **solo se pueden procesar en RAM**.
2. Leer del disco es entre **mil y cien mil veces más lento** que leer de RAM.
3. Por eso, el **costo de una operación de base de datos se mide en cantidad de accesos a disco (I/O)**, y el resto se desprecia. La cátedra lo marca en su esquema: "Lee el disco: **MUY COSTOSO**".

### Anatomía de un disco magnético

- **Platos** que giran (5.400–15.000 RPM), divididos en **pistas** concéntricas, y cada pista en **sectores** (512 B o 4 KB).
- Un **cabezal** por superficie, montado en un brazo. El conjunto de pistas alineadas verticalmente es un **cilindro**.
- **Tiempo de acceso = tiempo de búsqueda + latencia rotacional + tiempo de transferencia**:
  - **Búsqueda** (*seek*): mover el brazo a la pista. Unos 4–10 ms.
  - **Latencia rotacional:** esperar que el sector pase bajo el cabezal. En promedio, media vuelta: a 7.200 RPM, $\frac{60}{7200} \cdot \frac{1}{2} \approx 4{,}2$ ms.
  - **Transferencia:** leer los bytes. Es lo más rápido.

**Consecuencia:** leer **bloques consecutivos** (acceso secuencial) es muchísimo más barato que leer bloques **dispersos** (acceso aleatorio), porque se paga la búsqueda y la latencia una sola vez. Los SSD no tienen partes móviles, pero también leen y escriben por **páginas**, y el acceso secuencial sigue siendo más eficiente.

### Bloques o páginas

> Los SGBD almacenan sus datos en archivos que se encuentran en discos. Las tablas pueden almacenarse en múltiples archivos. Los **bloques** o **páginas** (unidades de I/O del disco) son múltiplos de la capacidad de los sectores físicos del disco. (Cátedra)

- La **página** es la unidad de transferencia entre el disco y la memoria: nunca se lee "un registro", se lee la página que lo contiene.
- Tamaños típicos: 4 KB, 8 KB (PostgreSQL), **16 KB (InnoDB)**.

---

## 11.2 Arquitectura de acceso a los datos

Esquema de recuperación de la cátedra:

```mermaid
sequenceDiagram
    participant Q as SGBD (ejecutor de consultas)
    participant F as File manager
    participant B as Buffer manager
    participant D as Disk manager
    participant DK as Disco
    Q->>F: requiere un registro (RID)
    F->>B: requiere la página que lo contiene
    alt la página ya está en el buffer
        B-->>F: retorna la página (sin I/O)
    else no está
        B->>D: pide leer la página
        D->>DK: I/O sobre disco (MUY COSTOSO)
        DK-->>D: bytes de la página
        D-->>B: página
        B-->>F: retorna la página
    end
    F-->>Q: retorna el registro
```

| Componente | Responsabilidad |
|---|---|
| **Disk manager** (gestor de espacio en disco) | Reservar y liberar páginas en el disco, y leerlas y escribirlas. Oculta los detalles del hardware. |
| **Buffer manager** (gestor del buffer) | Mantener en RAM un conjunto de páginas y decidir cuáles se quedan y cuáles se reemplazan. |
| **File manager** (archivos y métodos de acceso) | Organizar los registros dentro de las páginas y las páginas dentro de los archivos (heap, índices). Ofrece operaciones sobre **registros**. |

---

## 11.3 El buffer (caché de páginas)

> **Buffer** o **caché:** almacenamiento temporal de datos en memoria principal (volátil). (Cátedra)

El buffer (en InnoDB, el *buffer pool*) es un arreglo de **marcos** (*frames*), cada uno del tamaño de una página. Para cada marco, el buffer manager mantiene:

- **`page_id`:** qué página del disco contiene.
- **`pin_count`:** cuántos usuarios (operaciones) la están usando **ahora**. Se usa un contador porque la misma página puede ser requerida varias veces a la vez.
- **`dirty`:** si fue **modificada** desde que se leyó. Si es así, antes de reemplazarla hay que escribirla en el disco.

Además hay una **tabla de páginas**, `page_id → frame`, para saber rápidamente si una página está en memoria.

### Pedir una página (*pin*)

```text
función pin(page_id):
    si page_id está en la tabla de páginas:             -- acierto (hit)
        f ← marco de page_id
    si no:                                              -- fallo (miss)
        f ← elegir_víctima()                            -- un marco con pin_count = 0, según la política
        si no hay ninguno: esperar o abortar             -- todo el buffer está en uso
        si f.dirty:
            escribir f en el disco                       -- (respetando WAL, unidad 14)
        quitar f.page_id de la tabla de páginas
        leer page_id del disco en f
        f.page_id ← page_id;  f.dirty ← falso
        agregar page_id → f a la tabla de páginas
    f.pin_count ← f.pin_count + 1                       -- "pinear" la página
    devolver dirección de f
```

### Liberar una página (*unpin*)

```text
función unpin(page_id, fue_modificada):
    f ← marco de page_id
    si fue_modificada: f.dirty ← verdadero               -- marcarla como modificada
    f.pin_count ← f.pin_count − 1                        -- decrementar el contador de pines
    -- si pin_count llega a 0, la página es CANDIDATA a reemplazo (no se escribe todavía)
```

> **Una página es candidata a reemplazo si su contador de pines está en cero.** (Cátedra.) Mientras alguien la usa, no se puede desalojar.

### Aspectos a considerar (cátedra)

- **Qué quiero hacer:** el patrón de acceso de la consulta (recorrido secuencial, búsqueda puntual, junta).
- **Multiusuario:** muchas transacciones compiten por los mismos marcos.
- **Registros modificados:** las páginas sucias deben escribirse antes de ser reemplazadas.
- **Transacciones:** la recuperación impone reglas sobre **cuándo** se puede escribir una página modificada (WAL, unidad 14).

---

## 11.4 Políticas de reemplazo

¿Qué página desalojar cuando hay que traer una nueva y el buffer está lleno?

| Política | Desaloja | Comentario |
|---|---|---|
| **LRU** (*least recently used*) | La que lleva **más tiempo sin uso** | Buena en general. **No es apropiada para accesos secuenciales** repetidos. |
| **MRU** (*most recently used*) | La **más recientemente** usada | Parece absurda, pero es óptima para recorridos secuenciales repetidos. |
| **FIFO** (*first in, first out*) | La que **entró primero** | Simple, pero ignora el uso. |
| **Clock** (reloj) | La primera con bit de referencia en 0, recorriendo en círculo | **Aproximación eficiente a LRU.** |
| Aleatoria | Cualquiera | Simple. |

### Clock (reloj), con pseudocódigo

> Se piensa a los marcos como organizados en un **círculo**, cada uno asociado con una **bandera** (bit de referencia). Los bloques con bandera 0 pueden ser reemplazados, y los que tienen 1, no. Cuando un bloque es accedido, se marca con 1. (Cátedra)

```text
-- cada marco tiene: ref (bit de referencia), pin_count
-- 'actual' es la "aguja" del reloj
función elegir_víctima_clock():
    repetir (como máximo 2 vueltas completas):
        f ← marcos[actual]
        si f.pin_count = 0:
            si f.ref = 1:
                f.ref ← 0              -- segunda oportunidad: se salva esta vez
            si no:
                devolver f             -- ref = 0 y nadie la usa: es la víctima
        actual ← (actual + 1) mod N    -- avanzar la aguja
    devolver "no hay marcos libres"

-- al usar una página (en pin): f.ref ← 1
```

Una página usada recientemente tiene `ref = 1` y sobrevive a una pasada de la aguja. Si no se vuelve a usar antes de que la aguja dé la vuelta, cae. No hace falta mantener una lista ordenada por tiempo, como en LRU: solo un bit por marco.

### El problema del *sequential flooding*

Supongamos un buffer de **10 marcos** y una consulta que recorre **11 páginas** (P1..P11) **varias veces**, como el ciclo interno de un *nested loop join*:

- **Con LRU:** al leer P11 se desaloja P1 (la menos reciente). En la segunda vuelta se pide P1, que ya no está, y se desaloja P2. Después se pide P2... **Cada pedido es un fallo**: 0 % de aciertos.
- **Con MRU:** al leer P11 se desaloja P10 (la más reciente). En la segunda vuelta P1..P9 **están** en memoria. Casi todo son aciertos.

> ¿Cuál seleccionar? Depende de los patrones de acceso, de la concurrencia, de las transacciones y del plan de trabajo. (Cátedra.) A diferencia del sistema operativo, el SGBD **conoce el plan de la consulta**, así que puede elegir la política adecuada.

InnoDB usa un **LRU modificado** con "inserción en el punto medio": las páginas nuevas entran a la mitad de la lista y solo suben a la zona "joven" si se vuelven a usar. Así un recorrido completo de una tabla grande no expulsa del buffer las páginas que se usan siempre.

---

## 11.5 ¿Por qué el SGBD no usa el caché del sistema operativo?

Razones de la cátedra, explicadas:

| Razón | Explicación |
|---|---|
| El SO no utiliza estrategias de buffer correctas para una BD | El SO no conoce el plan de la consulta. El SGBD puede hacer **pre-fetching** (leer por adelantado las páginas que sabe que va a necesitar) y elegir MRU para un recorrido. |
| El SO no mantiene información sobre pines ni permite **forzar** escrituras | La recuperación (unidad 14) necesita garantizar **cuándo** se escribe cada página: el log antes que los datos (WAL) y el log al confirmar (FLC). El SO escribe cuando quiere. |
| El SO no permite dividir archivos en múltiples discos | El SGBD puede repartir una tabla, sus índices y el log en discos distintos. |
| Independencia del SO | Gestionar el propio buffer hace al SGBD **portable**. |

Por eso InnoDB abre los archivos con `O_DIRECT`: evita el doble caché.

---

## 11.6 Representación de registros

Un **registro** es la representación física de una **tupla**.

### Registros de longitud fija

Todos los campos tienen tamaño fijo, así que la posición de cada campo se **calcula**:

```text
| F1 (L1 bytes) | F2 (L2 bytes) | F3 (L3 bytes) | F4 | F5 |
^
DR (dirección del registro)

Dirección del campo Fi = DR + L1 + L2 + ... + L(i−1)
```

Es rápido y simple, pero desperdicia espacio si los datos son variables (un `CHAR(100)` con un nombre de 5 letras).

### Registros de longitud variable

Hay dos formas:

**a) Con delimitadores** (cátedra): `CF | F1 $ F2 $ F3 $ F4 $`. Se guarda la cantidad de campos (CF) y se separa cada campo con un carácter especial. Para llegar al campo 4 hay que recorrer los anteriores.

**b) Con arreglo de desplazamientos** (*offsets*, lo que usan los motores reales): un encabezado con la posición donde empieza cada campo. Permite acceso directo a cualquier campo y representar `NULL` sin ocupar espacio. Se suma un **bitmap de nulos**.

```text
| off1 | off2 | off3 | off4 | fin | F1 | F2 | F3 | F4 |
```

---

## 11.7 Organización de registros en páginas

Cada registro se identifica por su **RID** (*record id*) = **(id de página, número de slot)**. Es la "dirección" que guardan los índices.

### Páginas con registros de longitud fija

- **Empaquetada:** los registros ocupan los primeros N slots. Al borrar se mueve el último al hueco, pero eso **cambia el RID** del registro movido y rompe los índices que lo apuntaban.
- **Desempaquetada, con bitmap** (cátedra): un **bitmap** indica qué slots están ocupados, más la cantidad de slots. Por ejemplo, `1 0 1 0 1 1 1 0 | 8`: 8 slots, ocupados el 1, 3, 5, 6 y 7. Los RID no cambian al borrar.

### Páginas con registros de longitud variable: página con slots (*slotted page*)

```text
+--------------------------------------------------------------+
| Registro 1 | Registro 3 |       ESPACIO LIBRE      ...         |
|          ... | Registro 2 |                                    |
+--------------------------------------------------------------+
| ... | [slot 3: off, len] [slot 2: off, len] [slot 1: off, len] |
|                         N.º de slots | puntero a espacio libre |
+--------------------------------------------------------------+
```

- Al final de la página hay un **directorio de slots**: para cada uno, el desplazamiento y la longitud de su registro.
- Los registros crecen desde el principio y el directorio crece desde el final. El espacio libre queda en el medio.
- Los registros se pueden **mover dentro de la página** (para compactar) **sin cambiar su RID**: solo se actualiza el desplazamiento en el slot.

---

## 11.8 Archivos de registros

> **Abstracción lógica** donde un archivo de registros es una secuencia de registros (registro equivale a tupla). Debe soportar la **inserción**, **modificación** y **borrado** de un registro, el **acceso** a un registro y el **recorrido** de los registros, con o sin condición. (Cátedra)

### Archivos heap (amontonados)

> Estructura simple de registros almacenados **sin orden específico**. A medida que el archivo crece o decrece, las páginas del disco son reservadas y liberadas. Para soportar las operaciones debe mantener registro de las páginas del archivo, de los espacios libres en las páginas y de los registros de cada página. (Cátedra)

Hay dos implementaciones:

**a) Listas enlazadas:** una página cabecera apunta a dos listas, la de páginas **llenas** y la de páginas **con espacio libre**. Para insertar, se toma una página de la segunda lista.

**b) Directorio de páginas** (el esquema de la cátedra): una página inicial con un **directorio**, que tiene una entrada por página de datos y cuánto espacio libre tiene. Para insertar, se busca en el directorio (que es chico) en lugar de recorrer las páginas.

```mermaid
flowchart LR
    H["Página inicial (cabecera)"] --> DIR["DIRECTORIO: P1 libre=0, P2 libre=300 B, P3 libre=1200 B, ..."]
    DIR --> P1["Página de registros 1"]
    DIR --> P2["Página de registros 2"]
    DIR --> P3["Página de registros 3"]
    DIR --> DIR2["Siguiente página de directorio"]
```

### Otros tipos de archivo

- **Ordenado (secuencial):** los registros están ordenados por un campo (clave de búsqueda). Permite búsqueda binaria y recorridos por rango, pero insertar es caro (hay que mantener el orden).
- **Hash:** la página se calcula con una función de la clave (unidad 12).
- **Agrupado** (*clustered*): el archivo está organizado según un índice, de modo que los registros con claves cercanas están físicamente cerca. Es lo que hace InnoDB con la PK (unidad 12).

---

## 11.9 Comparación de costos

Modelo simplificado de Ramakrishnan: $B$ = cantidad de páginas de datos, y el costo se cuenta en **I/O de páginas**. "Búsqueda" significa encontrar el registro afectado.

| Operación | Heap | Ordenado | Hash (estático, ideal) |
|---|---|---|---|
| Recorrer todo | $B$ | $B$ | $\approx 1{,}25\,B$ (páginas a medio llenar) |
| Igualdad (`WHERE id = 5`, clave única) | $0{,}5\,B$ en promedio | $\log_2 B$ (búsqueda binaria) | **1** |
| Rango (`WHERE id BETWEEN 5 AND 50`) | $B$ (hay que mirar todo) | $\log_2 B$ + páginas del rango | $\approx 1{,}25\,B$ (el hash no sirve para rangos) |
| Insertar | **2** (leer y escribir la última página) | Búsqueda + $B$ (desplazar la mitad del archivo, leer y escribir) | 2 |
| Borrar | Búsqueda + 1 | Búsqueda + $B$ | Búsqueda + 1 |

**Lectura de la tabla:**

- **Heap:** inserción barata, pero toda búsqueda es lineal.
- **Ordenado:** búsquedas y rangos buenos, pero las modificaciones son caras.
- **Hash:** igualdad imbatible, pero inútil para rangos y para ordenar.
- **Ninguna organización es buena para todo.** Por eso existen los **índices** (unidad 12): estructuras adicionales que dan búsquedas rápidas sobre un archivo heap o agrupado.

---

## 11.10 Cómo lo hace InnoDB (MySQL)

- Cada tabla vive en un *tablespace*, normalmente un archivo `.ibd` por tabla.
- Las páginas son de **16 KB** y se agrupan en *extents* de 1 MB (64 páginas).
- **La tabla es un índice:** InnoDB guarda los registros en las hojas del árbol B+ de la **PK** (índice agrupado). No hay heap separado.
- El *buffer pool* (`innodb_buffer_pool_size`) es el parámetro de rendimiento más importante: idealmente debe contener todo el conjunto de datos "caliente".
- La durabilidad se logra con el *redo log* y el *doublewrite buffer* (unidad 14).

---

## Trampas frecuentes

- **El costo se mide en I/O de páginas**, no en comparaciones de CPU.
- **"Una página es candidata a reemplazo cuando está modificada"**: falso. Es candidata cuando su `pin_count` es 0. Si está modificada, además hay que escribirla antes de desalojarla.
- **LRU no es siempre la mejor política:** falla con recorridos secuenciales repetidos (*sequential flooding*).
- **El SGBD no confía en el caché del SO**, porque necesita controlar cuándo se escribe cada página (WAL).

---

## Autoevaluación

<details>
<summary>1. Un archivo heap tiene 10.000 páginas. ¿Cuántas I/O cuesta, en promedio, encontrar un registro por una clave única? ¿Y si el archivo estuviera ordenado por esa clave?</summary>

Heap: en promedio la mitad, 5.000 I/O. Ordenado: búsqueda binaria, $\log_2 10.000 \approx 14$ I/O.
</details>

<details>
<summary>2. ¿Para qué sirve el contador de pines? ¿Y el bit "dirty"?</summary>

El contador de pines indica cuántas operaciones están usando la página: si es mayor que 0, no se puede reemplazar. El bit *dirty* indica que la página fue modificada, así que antes de reemplazarla hay que escribirla en el disco.
</details>

<details>
<summary>3. Con un buffer de 3 marcos, política Clock, y la secuencia de pedidos A, B, C, A, D: ¿qué página se desaloja para traer D?</summary>

Después de A, B y C, los tres marcos tienen `ref = 1` y la aguja está en el marco de A. El pedido de A es un acierto, pero su bit ya estaba en 1, así que no cambia nada. Para traer D, la aguja recorre A, B y C bajando sus bits a 0, vuelve a A (ahora con `ref = 0`) y **desaloja A**.

LRU, en cambio, desalojaría **B**, la menos recientemente usada. La diferencia muestra que Clock es solo una **aproximación** de LRU.
</details>

<details>
<summary>4. ¿Por qué una página con slots permite compactar sin romper los índices?</summary>

Porque los índices guardan el RID (página, slot), y el slot contiene el desplazamiento del registro. Al mover el registro dentro de la página se actualiza el desplazamiento del slot, pero el RID no cambia.
</details>

---

# Unidad 12 · Índices

> **Clase de la cátedra:** Clase 9 (Algorry), segunda parte: índices densos y no densos, árboles B y B+, hashing y hashing extensible ("bitmap"), índices agrupados. "Índices" del complemento 2021 (Páez).
> **Lecturas:** **Ramakrishnan caps. 10 y 11** · Silberschatz cap. 11 · Elmasri cap. 14 · Bayer y McCreight (1972) · Fagin et al. (1979) · MySQL 8.0 Reference Manual, secc. 8.3 "Optimization and Indexes".

**Objetivos de la unidad**

- Clasificar índices: densos y no densos, agrupados y no agrupados, simples y compuestos.
- Entender y simular un **árbol B+**: búsqueda, inserción con división y borrado.
- Entender y simular el **hashing extensible** (el "hash bitmap" de la cátedra): pseudoclave, profundidad global y local, duplicación del directorio.
- Saber cuándo conviene cada tipo de índice y cómo los usa MySQL.

---

## 12.1 Qué es un índice

> Estructura de datos que cumple la función de **acelerar las operaciones de consulta y/o actualización**, implementada generalmente a través de un **archivo adicional**. (Cátedra)
>
> Son estructuras de datos para acelerar las consultas y/o actualizaciones **a costa de una pequeña sobrecarga**. (Páez)

La analogía es el índice de un libro: en vez de leer las 500 páginas para encontrar "árbol B+", se busca en el índice (ordenado y chico) y se va directo a la página.

- **Clave de búsqueda** (*search key*): el o los atributos por los que se indexa. **No** tiene que ser la clave primaria ni ser única.
- **Entrada de índice:** un par (valor de la clave, puntero). El puntero puede ser a la **página** (como en la definición de la cátedra) o al **registro** (RID).

Definición de la cátedra para un índice sobre un archivo ordenado:

> Secuencia de pares $(K_i, b_i)$ donde $K_i$ es un valor de la clave del archivo a indexar y $b_i$ es la dirección de la página donde se encuentra $K_i$, con la propiedad de que, para toda clave $K$ con $K_i \leq K < K_{i+1}$, si el registro con clave $K$ está en el archivo, debe estar en la página $b_i$.

### El costo de un índice

Un índice **no es gratis** ("el uso de índices no genera ningún costo adicional" es **falso**):

- **Espacio** en disco y en el buffer.
- **Escrituras más lentas:** cada `INSERT`, cada `DELETE` y cada `UPDATE` de la columna indexada también modifica el índice.
- Costo de una consulta que lo usa = **acceso al índice + acceso a la relación**.

---

## 12.2 Clasificaciones

### Denso y no denso

| | **Índice denso** | **Índice no denso** (disperso, *sparse*) |
|---|---|---|
| Entradas | **Una por cada valor de clave** del archivo | **Una por página** (normalmente, la primera clave de cada página) |
| ¿Exige el archivo ordenado? | **No** | **Sí**: la propiedad $K_i \leq K < K_{i+1}$ solo funciona si el archivo está ordenado por esa clave |
| Tamaño | Grande | Chico |
| Puede decir "no existe" sin ir al archivo | Sí | No: hay que leer la página |

```mermaid
flowchart LR
    subgraph ND["Índice NO denso (una entrada por página)"]
        n1["10"] --> pA
        n2["40"] --> pB
        n3["70"] --> pC
    end
    subgraph ARCH["Archivo ORDENADO"]
        pA["Página A: 10, 20, 30"]
        pB["Página B: 40, 50, 60"]
        pC["Página C: 70, 80, 90"]
    end
```

```mermaid
flowchart LR
    subgraph D["Índice DENSO (una entrada por valor)"]
        d1["10"]
        d2["20"]
        d3["30"]
        d4["40"]
        d5["50"]
    end
    subgraph H["Archivo heap (SIN orden)"]
        h1["Página 1: 40, 10"]
        h2["Página 2: 50"]
        h3["Página 3: 30, 20"]
    end
    d1 --> h1
    d2 --> h3
    d3 --> h3
    d4 --> h1
    d5 --> h2
```

**Configuración multinivel** (V/F de la cátedra, **verdadero**): un índice **no denso** puede indexar a un índice **denso**, que a su vez indexa a un archivo **heap** (montículo). El índice denso está ordenado por definición (es una secuencia ordenada de claves), así que se le puede poner encima un índice no denso. Esa es la idea de los índices de varios niveles, que lleva a los árboles.

### Agrupado y no agrupado

| | **Agrupado** (*clustered*, primario) | **No agrupado** (*unclustered*, secundario) |
|---|---|---|
| Definición | El **orden físico** del archivo coincide con el orden del índice | El archivo está en otro orden (o en ninguno) |
| Cantidad por tabla | **A lo sumo uno** (el archivo solo puede estar ordenado de una manera) | Muchos |
| Búsqueda por rango que devuelve $k$ registros | ≈ Páginas que ocupan esos $k$ registros (están juntos) | Hasta **$k$ I/O**, una por registro, porque cada uno puede estar en otra página |

> Si una consulta por rango va a traer una fracción grande de la tabla, un índice **no agrupado** puede ser **peor** que recorrer toda la tabla. Por eso el optimizador a veces lo ignora.

### Otras distinciones

- **Simple o compuesto:** un índice puede abarcar **varios atributos**, como `(last_name, first_name)`. "No se puede crear un índice por más de un atributo" es **falso**.
- **Único o no único:** si admite valores de clave repetidos. Un índice `UNIQUE` además funciona como restricción.
- **Primario (sobre la PK) o secundario.** Ojo: algunos libros usan "primario" como sinónimo de "agrupado".

---

## 12.3 De índices multinivel a árboles

Si el índice es muy grande, buscar en él también cuesta. Se le pone un índice **encima** (no denso, porque el índice está ordenado), y encima otro, hasta que el nivel superior entra en una página. El resultado es un **árbol**.

- **ISAM** (*Indexed Sequential Access Method*): un árbol de índices **estático**. Las inserciones que no entran van a **páginas de desborde** encadenadas, y con el tiempo el rendimiento se degrada.
- **Árbol B / B+:** un árbol **dinámico** que se reorganiza solo en cada inserción y borrado, y siempre se mantiene **balanceado**.

---

## 12.4 Árbol B

Estructura de un nodo (cátedra):

```text
| P0 | K1 | P1 | K2 | P2 | K3 | P3 | K4 | P4 |
```

- Las claves $K_1 < K_2 < \ldots$ están ordenadas.
- $P_0$ apunta al subárbol con claves $< K_1$, $P_1$ al de claves entre $K_1$ y $K_2$, y así sucesivamente.
- En el **árbol B**, cada clave aparece **una sola vez** en todo el árbol, y su puntero al dato puede estar en un nodo **interno**.

---

## 12.5 Árbol B+

Es la estructura de índice **más usada** en los SGBD relacionales (InnoDB, PostgreSQL, Oracle, SQL Server).

### Propiedades (cátedra)

- Toda entrada (nodo), **excepto la raíz**, de un árbol de orden $n$ tiene **no menos de $\lceil n/2 \rceil$ y no más de $n$ hijos**. Cada nodo está lleno **al menos a la mitad**.
- El árbol es **balanceado**: todo camino desde la raíz a un nodo terminal (hoja) tiene **la misma longitud**.
- **Costo de acceso:** $1 + \log_{n/2}(cr)$, donde $n$ es el orden del árbol y $cr$ la cantidad de registros.

Además (lo que lo distingue del árbol B):

- **Los datos (o los RID) están solo en las hojas.** Los nodos internos son solo una "guía" con claves de separación, que pueden repetirse en las hojas.
- **Las hojas están enlazadas** en una lista ordenada. Un recorrido por rango (`BETWEEN 20 AND 40`) baja una sola vez hasta la primera hoja y después avanza por la lista.

```mermaid
flowchart TB
    R["Raíz: 13 | 17 | 24 | 30"]
    R --> L1["2* 3* 5* 7*"]
    R --> L2["14* 16*"]
    R --> L3["19* 20* 22*"]
    R --> L4["24* 27* 29*"]
    R --> L5["33* 34* 38* 39*"]
    L1 -.-> L2 -.-> L3 -.-> L4 -.-> L5
```

`k*` es la entrada de datos de la clave `k` (el registro o su RID). Las flechas punteadas son el enlace entre hojas.

### ¿Por qué es tan bajo?

Cada nodo ocupa una página, así que tiene cientos de hijos (*fan-out*). Con fan-out 100:

| Altura | Entradas indexables |
|---|---|
| 1 | 100 |
| 2 | 10.000 |
| 3 | 1.000.000 |
| 4 | 100.000.000 |

**Con 3 o 4 accesos a disco se encuentra cualquier registro entre cien millones.** Además, los niveles superiores suelen estar siempre en el buffer.

### Búsqueda

```text
función buscar(nodo, K):
    si nodo es hoja:
        devolver la entrada con clave K en nodo (o "no existe")
    i ← primera posición tal que K < nodo.clave[i]   (si no hay, la última)
    devolver buscar(nodo.hijo[i], K)                 -- un acceso a disco por nivel
```

Como el árbol está balanceado, **toda búsqueda recorre la misma cantidad de niveles**. Por eso "la cantidad de accesos para encontrar una clave es siempre la misma" es **verdadero**.

### Inserción

```text
función insertar(K, entrada):
    hoja ← buscar la hoja donde debería ir K
    si hoja tiene lugar:
        insertar la entrada ordenada; terminar
    si no:                                          -- la hoja se desborda: DIVIDIR
        repartir las entradas en hoja y nueva_hoja (mitad y mitad)
        enlazar nueva_hoja en la lista de hojas
        insertar_en_padre(hoja, primera clave de nueva_hoja, nueva_hoja)   -- se COPIA hacia arriba

función insertar_en_padre(izq, clave, der):
    si izq era la raíz:
        crear nueva raíz con [izq, clave, der]      -- ÚNICA forma de que el árbol crezca en altura
        terminar
    padre ← padre de izq
    si padre tiene lugar: insertar (clave, der) en padre; terminar
    si no:                                          -- el nodo interno se desborda
        dividir padre; la clave del medio SUBE (se mueve, no se copia)
        insertar_en_padre(padre, clave_del_medio, nuevo_nodo)
```

> El árbol crece **por arriba** (dividiendo la raíz), nunca por abajo. Por eso todas las hojas siguen a la misma profundidad.

**Ejemplo** (Ramakrishnan; cada nodo admite entre 2 y 4 claves): insertar **8** en el árbol de arriba.

1. 8 va a la primera hoja, `2 3 5 7`, que está llena. Se divide en `2 3` y `5 7 8`, y se **copia** el 5 hacia arriba.
2. La raíz pasaría a tener `5 13 17 24 30`: cinco claves, se desborda. Se divide en `5 13` y `24 30`, y el 17 **sube** a una raíz nueva.
3. El árbol creció un nivel.

```mermaid
flowchart TB
    R["Raíz: 17"]
    R --> I1["5 | 13"]
    R --> I2["24 | 30"]
    I1 --> A["2* 3*"]
    I1 --> B["5* 7* 8*"]
    I1 --> C["14* 16*"]
    I2 --> D["19* 20* 22*"]
    I2 --> E["24* 27* 29*"]
    I2 --> F["33* 34* 38* 39*"]
```

### Borrado (en resumen)

```text
función borrar(K):
    hoja ← buscar la hoja de K; quitar la entrada
    si hoja quedó con menos del mínimo (underflow):
        si un hermano tiene entradas de sobra:
            REDISTRIBUIR: pasar entradas del hermano y actualizar la clave separadora en el padre
        si no:
            FUSIONAR la hoja con el hermano y quitar la clave separadora del padre
            (el padre puede quedar en underflow: repetir hacia arriba)
    si la raíz quedó sin claves: su único hijo pasa a ser la raíz   -- el árbol baja un nivel
```

### Árbol B vs. árbol B+

| | Árbol B | Árbol B+ |
|---|---|---|
| Datos en | Cualquier nodo | **Solo en las hojas** |
| Claves repetidas en el árbol | No | Sí (las separadoras de los nodos internos) |
| Recorrido por rango | Hay que recorrer el árbol en orden | **Lista enlazada de hojas** |
| Fan-out de los nodos internos | Menor (también guardan punteros a datos) | **Mayor** (solo claves y punteros) → árbol más bajo |
| Balanceado | Sí | Sí |

### Para qué sirve (Páez)

Los índices B+ se usan en `=`, `>`, `>=`, `<`, `<=`, `BETWEEN` y `LIKE 'abc%'` (con el comodín **al final**). También en `ORDER BY` y `GROUP BY` sobre la clave, y en `MIN`/`MAX` (están en los extremos). Por eso "los B-Tree son óptimos en consultas del tipo `WHERE monto > ...`" es **verdadero**.

---

## 12.6 Hashing estático

> Utilizar una **función de hash** $f$ de modo que $f(K)$ sea igual a la **dirección de la página**. Se busca una función de distribución continua para la clave, de modo de distribuir uniformemente los datos entre las páginas. Cuando una página se llena, se crea un **balde** (*bucket*): una lista enlazada que contiene todas las páginas con los registros cuyas claves generan la misma página. Se ajusta definiendo el tamaño y la cantidad de páginas. (Cátedra)

```text
dirección(K) = h(K) mod N          -- N páginas "primarias", fijas

buscar(K):   p ← dirección(K); recorrer p y sus páginas de desborde
insertar(K): p ← dirección(K); si p está llena, agregar en (o crear) la página de desborde encadenada
```

```mermaid
flowchart LR
    K["clave K"] --> HF["h(K) mod 4"]
    HF --> B0["Página 0"]
    HF --> B1["Página 1"]
    HF --> B2["Página 2"]
    HF --> B3["Página 3"]
    B2 --> O1["desborde 2a"] --> O2["desborde 2b"]
```

- **Igualdad:** idealmente **1 I/O**.
- **Problema:** $N$ es fijo. Si el archivo crece, las cadenas de desborde se alargan y la búsqueda se degrada. Si se achica, se desperdicia espacio. Agrandar $N$ obliga a **rehashear** todo el archivo.
- **Colisión:** dos claves distintas con el mismo $h(K)$. No se pueden evitar del todo; la función debe minimizarlas. Una buena función distribuye las claves de manera uniforme.

---

## 12.7 Hashing extensible (el "hash bitmap" de la cátedra)

Resuelve el problema del hashing estático: el archivo **crece de a una página**, sin cadenas de desborde y sin rehashear todo.

### Definiciones (cátedra)

- Hay **dos estructuras separadas**: una **tabla hash (el directorio)** y un conjunto de **páginas hoja**, que almacenan las claves junto con un puntero al registro.
- **Pseudoclave:** $K' = h(K)$, un **mapa de bits de longitud fija $M$**. La función hash genera un **número binario** a partir de la clave.
- **Profundidad del directorio $d$** (profundidad global): el directorio tiene **$2^d$ entradas**, con $1 \leq d \leq M$.
- **Entradas del directorio:** contienen un puntero a las páginas hoja. Sus **direcciones** son cadenas de $d$ bits: 000, 001, 010, etc.
- **Profundidad de las páginas hoja $d'$** (profundidad local), con $d' \leq d$: cuántos bits de la pseudoclave **comparten todos** los registros de esa página.

**Una página con $d' < d$ es apuntada por $2^{d - d'}$ entradas del directorio.**

Figura de la cátedra ($d = 3$, la página se elige por los **primeros** $d$ bits de la pseudoclave):

```mermaid
flowchart LR
    subgraph DIR["Directorio (d = 3)"]
        e000["000"]
        e001["001"]
        e010["010"]
        e011["011"]
        e100["100"]
        e101["101"]
        e110["110"]
        e111["111"]
    end
    P0["Página d' = 1: pseudoclave comienza con 0"]
    P100["Página d' = 3: comienza con 100"]
    P101["Página d' = 3: comienza con 101"]
    P11["Página d' = 2: comienza con 11"]
    e000 --> P0
    e001 --> P0
    e010 --> P0
    e011 --> P0
    e100 --> P100
    e101 --> P101
    e110 --> P11
    e111 --> P11
```

### Algoritmos

```text
buscar(K):
    K' ← h(K)                                   -- M bits
    entrada ← primeros d bits de K'
    p ← directorio[entrada]                     -- 1 acceso (el directorio suele estar en memoria)
    buscar K en p                               -- 1 acceso a disco

insertar(K):
    p ← página de K (como en buscar)
    si p tiene lugar: insertar y terminar
    -- p está llena: hay que DIVIDIRLA
    si d'(p) = d:                               -- CASO 2: la página usa tantos bits como el directorio
        duplicar el directorio: d ← d + 1        -- cada entrada vieja se copia en dos nuevas
    -- CASO 1 (o después de duplicar): d'(p) < d
    crear página q
    d'(p) ← d'(p) + 1;  d'(q) ← d'(p)
    repartir los registros de p (y K) entre p y q según el bit número d'(p) de la pseudoclave
    redirigir a q la mitad de las entradas del directorio que apuntaban a p
    reintentar la inserción (en raros casos, puede volver a dividir)
```

**Las dos reglas que se toman en el V/F:**

- El directorio **solo se duplica** (aumenta $d$) cuando se llena una página cuya profundidad local es **igual** a la global: $d' = d$. Respuesta oficial del parcial: **verdadero**.
- Si se llena una página con $d' < d$, se divide la página **sin tocar el tamaño del directorio**. Por eso "aumenta la profundidad del directorio cuando se completa **cualquier** frame" es **falso**.
- **No usa cadenas de desborde** cuando se llena una página: la divide. Por eso "utiliza buckets cuando se completa cualquier frame" es **falso**. El desborde solo sería inevitable si hubiera más registros con **la misma pseudoclave completa** de los que entran en una página ($d = M$).

### Ejemplo paso a paso

Pseudoclaves de $M = 4$ bits, páginas de **2** registros, y empezamos con $d = 1$:

| Paso | Inserción | Qué pasa | Estado |
|---|---|---|---|
| 0 | — | Inicio | Dir. ($d=1$): `0→P0`, `1→P1`. P0 ($d'=1$) vacía; P1 ($d'=1$) vacía |
| 1 | `0010` | Primer bit 0, va a P0 | P0 = [0010] |
| 2 | `1001` | Va a P1 | P1 = [1001] |
| 3 | `1100` | Va a P1 | P1 = [1001, 1100] (llena) |
| 4 | `0111` | Va a P0 | P0 = [0010, 0111] (llena) |
| 5 | `1010` | Va a P1, que está llena. $d'(P1) = 1 = d$: **se duplica el directorio** ($d = 2$) y se divide P1 por el 2.º bit | Dir.: `00→P0`, `01→P0`, `10→P10`, `11→P11`. P10 ($d'=2$) = [1001, 1010]; P11 ($d'=2$) = [1100] |
| 6 | `0001` | Los primeros 2 bits son `00`: va a P0, que está llena. $d'(P0) = 1 < d = 2$: **se divide P0 sin duplicar** | Dir.: `00→P00`, `01→P01`, `10→P10`, `11→P11`. P00 ($d'=2$) = [0010, 0001]; P01 ($d'=2$) = [0111] |

En el paso 5 creció el directorio; en el paso 6, no. Eso es exactamente lo que preguntan los V/F.

### Hashing lineal (mención)

Otra variante dinámica, **sin directorio**: las páginas se dividen en orden **round-robin**, usando cadenas de desborde temporales. Ramakrishnan, cap. 11.

### Hash vs. B+

| Consulta | Hash | B+ |
|---|---|---|
| `WHERE x = 5` | **Óptimo** (~1–2 I/O) | Muy bueno (altura del árbol) |
| `WHERE x <> 5` | Páez lo menciona como uso posible | |
| `WHERE x > 5`, `BETWEEN`, `ORDER BY` | **Inútil**: el hash destruye el orden | **Óptimo** |
| `LIKE 'abc%'` | No sirve | Sirve |

- "Los índices tipo HASH son óptimos en consultas del tipo `WHERE atributo = ...`": **verdadero**.
- "Los índices tipo HASH son óptimos en consultas del tipo `WHERE atributo > ...`": **falso** (respuesta oficial).

---

## 12.8 No confundir: índices *bitmap*

Fuera de la terminología de la cátedra, en Oracle y otros motores se llama **índice bitmap** a otra cosa: para cada **valor** de un atributo de **baja cardinalidad** (sexo, estado, provincia), un **vector de bits** con un bit por fila (1 si la fila tiene ese valor). Las consultas `WHERE sexo = 'F' AND provincia = 'CBA'` se resuelven con un AND bit a bit. Son ideales para data warehouses de solo lectura y malos para tablas con muchas actualizaciones. MySQL **no** los tiene.

---

## 12.9 Índices en MySQL

```sql
CREATE [UNIQUE | FULLTEXT | SPATIAL] INDEX nombre
    ON tabla (col1 [(largo)] [ASC | DESC], col2, ...)
    [USING {BTREE | HASH}];

CREATE INDEX idx_rental_fecha ON rental (rental_date);
CREATE INDEX idx_cust_nombre ON customer (last_name, first_name);   -- compuesto
CREATE UNIQUE INDEX uq_staff_user ON staff (username);
CREATE FULLTEXT INDEX ft_film ON film_text (title, description);    -- búsqueda de texto: MATCH ... AGAINST
DROP INDEX idx_rental_fecha ON rental;
SHOW INDEX FROM rental;
```

### Particularidades de InnoDB

- **La PK es el índice agrupado:** la tabla **es** un árbol B+ ordenado por la PK, y las hojas contienen la fila completa. Si no hay PK, InnoDB usa el primer `UNIQUE NOT NULL` o crea una clave oculta.
- **Los índices secundarios guardan la PK** en sus hojas, no el RID. Una búsqueda por índice secundario recorre dos árboles: el secundario, para obtener la PK, y después el agrupado. Por eso conviene una **PK corta** (un entero `AUTO_INCREMENT`).
- Índices `HASH` explícitos: **solo** en tablas `MEMORY`. InnoDB ignora `USING HASH` y crea un B+. Internamente tiene un *adaptive hash index* automático.
- Las claves foráneas crean un índice automáticamente.

### Índices compuestos: la regla del prefijo izquierdo

Un índice sobre `(last_name, first_name)` ordena por apellido y, para cada apellido, por nombre. Sirve para:

| Consulta | ¿Usa el índice? |
|---|---|
| `WHERE last_name = 'SMITH'` | ✓ (prefijo) |
| `WHERE last_name = 'SMITH' AND first_name = 'MARY'` | ✓ (completo) |
| `WHERE last_name LIKE 'SM%'` | ✓ (rango sobre el prefijo) |
| `WHERE first_name = 'MARY'` | ✗ (no es prefijo: sería como buscar en una guía telefónica por nombre de pila) |
| `ORDER BY last_name, first_name` | ✓ (evita ordenar) |

### Índice de cobertura (*covering index*)

Si el índice contiene **todas** las columnas que pide la consulta, el motor no accede a la tabla. En `EXPLAIN` aparece "Using index".

```sql
SELECT last_name, first_name FROM customer WHERE last_name LIKE 'S%';
-- con el índice (last_name, first_name): se resuelve solo con el índice
```

### Cuándo un índice NO se usa

| Situación | Ejemplo | Alternativa |
|---|---|---|
| Función sobre la columna | `WHERE YEAR(rental_date) = 2005` | `WHERE rental_date >= '2005-01-01' AND rental_date < '2006-01-01'` |
| Comodín al principio | `WHERE title LIKE '%DINOSAUR'` | Índice `FULLTEXT` |
| Conversión de tipos | `WHERE telefono = 12345` (columna `VARCHAR`) | Comparar con `'12345'` |
| Baja selectividad | `WHERE active = 1` (casi todas las filas) | El recorrido completo es más barato |
| Columna que no es prefijo del índice compuesto | Ver la tabla anterior | Otro índice |

### Ver qué hace el optimizador: `EXPLAIN`

```sql
EXPLAIN SELECT * FROM rental WHERE customer_id = 1;
```

| Columna | Qué mirar |
|---|---|
| `type` | `const` o `eq_ref` (excelente) > `ref` > `range` > `index` > **`ALL`** (recorrido completo, el peor) |
| `possible_keys` / `key` | Índices candidatos y el elegido |
| `rows` | Filas estimadas a examinar |
| `Extra` | "Using index" (cobertura), "Using filesort" (ordena aparte), "Using temporary" |

### ¿Qué columnas indexar?

- Las PK y las FK: las primeras automáticamente; las FK también las crea InnoDB.
- Las columnas muy usadas en `WHERE`, `JOIN`, `ORDER BY` y `GROUP BY`, con **alta selectividad**.
- **No** indexar todo: cada índice encarece las escrituras.

### Ejemplos de SGBD (cátedra)

| SGBD | Índices |
|---|---|
| SQL Server | B+; los índices agrupados son **no densos** |
| DB2 | B+ y R-tree (espacial); los agrupados son **densos**; comando explícito para reorganizar |
| Oracle | B+, hash, **bitmap**, R-tree; *index organized tables* (como InnoDB) y *clusters* |
| MySQL InnoDB | B+ (agrupado por la PK), FULLTEXT, R-tree (SPATIAL), hash solo en `MEMORY` |

---

## Trampas frecuentes (V/F)

| Afirmación | V/F |
|---|---|
| Un índice denso exige que los registros de la tabla apuntada estén ordenados. | **F** |
| Un índice no denso exige que las claves del archivo destino estén ordenadas. | **V** |
| Es posible que un índice no denso indexe a uno denso que indexa a un heap. | **V** |
| Un índice B+ siempre está equilibrado (balanceado). | **V** |
| Todas las hojas de un índice B+ tienen la misma profundidad. | **V** |
| En un índice B+ la cantidad de accesos para encontrar una clave es siempre la misma. | **V** |
| En un B+ los nodos pueden tener cualquier cantidad de posiciones ocupadas. | **F** (entre $n/2$ y $n$, salvo la raíz) |
| En un árbol B+ no hay nodos no raíz con menos de $n/2$ entradas. | **V** |
| Los B-Tree son óptimos en consultas `WHERE monto > ...`. | **V** |
| Los HASH son óptimos en `WHERE atributo = ...`. | **V** |
| Los HASH son óptimos en `WHERE atributo > ...`. | **F** |
| En un hash bitmap la pseudoclave es un número binario / la función hash genera un número binario a partir de la clave. | **V** |
| El hash bitmap aumenta la profundidad $d$ del directorio cuando se completa **cualquier** frame. | **F** |
| El hash bitmap aumenta $d$ cuando se completa un frame con $d' = d$. | **V** |
| El hash bitmap usa buckets (desborde) cuando se completa cualquier frame. | **F** |
| No se puede crear un índice por más de un atributo. | **F** |
| El uso de índices no genera ningún costo adicional. | **F** |

---

## Autoevaluación

<details>
<summary>1. Un archivo tiene 1.000.000 de registros y un índice B+ de orden 100. Con la fórmula de la cátedra, ¿cuántos accesos cuesta buscar una clave?</summary>

$1 + \log_{50}(1.000.000) \approx 1 + 3{,}53 \approx 4{,}5$, o sea 4 o 5 accesos. Con nodos más llenos (fan-out ≈ 100), $\log_{100}(10^6) = 3$ niveles.
</details>

<details>
<summary>2. Insertá la pseudoclave 1011 en el estado final del ejemplo de hashing extensible.</summary>

Los primeros 2 bits son `10`, así que va a P10 = [1001, 1010], que está llena. $d'(P10) = 2 = d$: se **duplica** el directorio ($d = 3$), que pasa a tener 8 entradas, y se divide P10 por el 3.er bit. P100 ($d'=3$) = [1001] y P101 ($d'=3$) = [1010, 1011]. Las demás páginas quedan con $d' = 2$, apuntadas por 2 entradas cada una.
</details>

<details>
<summary>3. ¿Por qué un índice no agrupado puede ser peor que recorrer toda la tabla?</summary>

Porque en una consulta que devuelve muchos registros, cada uno puede estar en una página distinta: hasta una I/O por registro. Si la consulta devuelve, por ejemplo, el 30 % de una tabla de 10.000 páginas con 100 registros por página, son unas 300.000 I/O contra 10.000 del recorrido completo.
</details>

<details>
<summary>4. Con un índice en (store_id, last_name), ¿cuáles de estas consultas pueden usarlo? a) WHERE store_id = 1; b) WHERE last_name = 'SMITH'; c) WHERE store_id = 1 AND last_name LIKE 'S%'.</summary>

a) Sí (prefijo). b) No (no es prefijo). c) Sí (igualdad sobre la primera columna y rango sobre la segunda).
</details>

---

# Unidad 13 · Procesamiento y optimización de consultas

> **Clase de la cátedra:** Clase 8, "Procesamiento y Optimización de consultas" (Algorry).
> **Lecturas:** **Ramakrishnan caps. 12 a 15** · Silberschatz caps. 12 y 13 · Elmasri cap. 15 · Selinger et al. (1979), el optimizador de System R · MySQL 8.0 Reference Manual, cap. 8 "Optimization".
> **Requisitos:** Unidades 6 (álgebra), 11 (almacenamiento) y 12 (índices).

**Objetivos de la unidad**

- Seguir el camino de una consulta SQL desde el texto hasta su ejecución.
- Distinguir predicados **locales** y **de junta**, y aplicar las reglas de reescritura.
- Conocer y comparar los algoritmos de junta y sus costos.
- Entender cómo elige el optimizador el orden de las juntas (programación dinámica de System R).

---

## 13.1 El problema

> **Objetivo de la optimización de consultas:** lograr responder a una consulta de la manera **más eficiente posible**. (Cátedra)

Una misma consulta SQL se puede ejecutar de **muchísimas** maneras: qué tabla leer primero, si usar un índice o recorrer todo, qué algoritmo de junta usar. La diferencia entre el mejor plan y el peor puede ser de **segundos contra días**.

### La perspectiva de la cátedra

¿Qué se necesitaba?

- Modos **declarativos** de especificar consultas: SQL.
- Habilidad para derivar automáticamente un programa eficiente desde una especificación declarativa: **programación automática**.
- Habilidad para generar automáticamente ese programa: **programación generativa**.

¿Qué se hizo?

- Se usó **álgebra relacional** para especificar el diseño de los programas que evalúan las consultas.
- Se usaron **identidades algebraicas** para optimizarlos. Por ejemplo, el orden de las juntas no importa para el resultado: `join(F, G, P) = join(G, F, P)`.
- Se determinaron formas de **evaluar el costo** de las consultas.
- Se **sintetizaron** programas eficientes.

```mermaid
flowchart LR
    SQL["SELECT ... (lenguaje declarativo)"] --> I["Intérprete"]
    I --> E1["Expresión ineficiente del álgebra relacional"]
    E1 --> O["Optimizador (programación automática)"]
    O --> E2["Expresión eficiente del álgebra"]
    E2 --> G["Generador de código (programación generativa)"]
    G --> P["Programa eficiente (plan de ejecución)"]
```

---

## 13.2 Etapas del procesamiento

| Etapa | Qué hace |
|---|---|
| 1. **Análisis sintáctico** (*parsing*) | Verifica la gramática de SQL y arma un árbol sintáctico. |
| 2. **Validación semántica** | Usa el **catálogo**: ¿existen las tablas y columnas? ¿Los tipos son compatibles? ¿Hay permisos? |
| 3. **Traducción al álgebra** | Produce una expresión relacional "canónica" (ineficiente). |
| 4. **Optimización lógica** | Reescribe la expresión con reglas de equivalencia. |
| 5. **Optimización física** | Elige, para cada operador, el **algoritmo** (recorrido, índice, tipo de junta) y el **orden** de las juntas, estimando costos. |
| 6. **Ejecución** | El motor ejecuta el plan. |

> **El intérprete.** Las implementaciones reales de los SGBD no usan los operadores del álgebra relacional tal cual, sino algo **muy parecido**: en lugar de selección, proyección y junta, operadores físicos como `retrieve()` y `join()`. (Cátedra)

---

## 13.3 Predicados locales y predicados de junta

Es el concepto clave de la clase y se toma siempre en el V/F.

- **Predicado local** (de no-junta): una condición que involucra atributos de **una sola tabla**. Permite filtrar las tuplas de **solo una** de las tablas de la consulta. Ejemplos: `A.a = 4`, `C.c > 7`.
- **Predicado de junta:** una condición que **relaciona atributos de dos tablas**. Filtra las tuplas que resultan del **producto cartesiano** de esas dos tablas. Ejemplos: `A.d = B.d`, `B.e > C.f`. **No tiene por qué ser una igualdad.**

### Actividades de interpretación (cátedra)

1. **Distinguir** los predicados de junta de los de no-junta (locales).
2. **Formar operadores de recuperación** sobre cada relación usando los **predicados locales**.
3. **Juntar** las relaciones de a pares, en cualquier orden, usando los **predicados de junta**.

### Salida del intérprete

> Es una expresión relacional que **puede ser optimizada**. (Cátedra)

```sql
SELECT A.a, C.f
FROM A, B, C
WHERE A.a = 4 AND B.b = 6 AND C.c > 7       -- predicados locales
  AND A.d = B.d AND B.e = C.f;              -- predicados de junta
```

El intérprete la traduce, sin pensar en la eficiencia, como un producto cartesiano de todo, seguido de una selección con todas las condiciones y una proyección:

$$
\pi_{A.a,\ C.f}\Big(\sigma_{a=4\ \wedge\ b=6\ \wedge\ c>7\ \wedge\ A.d=B.d\ \wedge\ B.e=C.f}(A \times B \times C)\Big)
$$

Si A, B y C tienen 10.000 filas cada una, el producto cartesiano tiene **un billón** ($10^{12}$) de filas. Hay que optimizar.

---

## 13.4 Optimización basada en reglas (heurísticas)

> Las **reglas** definen operaciones algebraicas equivalentes, llamadas **transformaciones**. El intérprete convierte las sentencias SQL al álgebra relacional usando productos cartesianos, y el optimizador aplica las transformaciones para reescribir la expresión. (Cátedra)

### Reglas generales

1. **Empujar los predicados de selección** dentro de la expresión, tan lejos (tan cerca de las hojas) como sea posible.
2. **Eliminar los atributos innecesarios** tan pronto como sea posible (empujar las proyecciones).
3. **Intercambiar el orden de las juntas** para encontrar el más barato.

**Intuición:** filtrar temprano achica los resultados intermedios, y las juntas, que son lo más caro, operan sobre menos datos. Por eso, en una ejecución optimizada **los predicados locales se ejecutan primero y los de junta después**.

### Reglas de reescritura

| Regla | Equivalencia | Para qué |
|---|---|---|
| Cascada de selecciones | $\sigma_{p_1}(\sigma_{p_2}(E)) = \sigma_{p_1 \wedge p_2}(E)$ | Partir una selección compleja y mover cada parte por separado |
| Cascada de proyecciones | $\pi_{a_1}(\pi_{a_2}(\cdots \pi_{a_n}(E))) = \pi_{a_1}(E)$ | Simplificar |
| Conmutatividad de la junta | $E_1 \bowtie E_2 = E_2 \bowtie E_1$ | Elegir qué tabla va afuera |
| Asociatividad de la junta | $(E_1 \bowtie E_2) \bowtie E_3 = E_1 \bowtie (E_2 \bowtie E_3)$ | Elegir el orden de las juntas |
| **Producto + selección = junta** | $\sigma_{JP_{12}}(E_1 \times E_2) = E_1 \bowtie_{JP_{12}} E_2$ | No calcular nunca el producto cartesiano. $JP_{12}$ es el predicado de junta entre $E_1$ y $E_2$ |
| **Mover selecciones dentro de juntas** | $\sigma_{p_1 \wedge p_2}(E_1 \bowtie E_2) = \sigma_{p_1}(E_1) \bowtie \sigma_{p_2}(E_2)$ | Si $p_1$ solo usa atributos de $E_1$ y $p_2$ solo de $E_2$ |

> **Ojo:** la conmutatividad garantiza el **mismo resultado**, no el mismo **costo**. Los algoritmos de junta **no son simétricos**: $\text{JOIN}(A, B) = \text{JOIN}(B, A)$, pero $\text{costo}(\text{JOIN}(A, B)) \neq \text{costo}(\text{JOIN}(B, A))$. Por eso "costo(A ⋈ B) = costo(B ⋈ A)" es **falso**.

### Ejemplo de la cátedra, paso a paso

```sql
SELECT * FROM A, B, C
WHERE A.a = 5 AND B.b = 6 AND C.c = 7 AND A.e = B.e AND B.f = C.f;
```

**Paso 1, generar la expresión.** El intérprete produce la forma estándar del álgebra:

$$
\sigma_{a=5\ \wedge\ b=6\ \wedge\ c=7\ \wedge\ A.e=B.e\ \wedge\ B.f=C.f}(A \times B \times C)
$$

```mermaid
flowchart TB
    S["σ a=5 ∧ b=6 ∧ c=7 ∧ A.e=B.e ∧ B.f=C.f"] --> X1["×"]
    X1 --> X2["×"]
    X1 --> C[("C")]
    X2 --> A[("A")]
    X2 --> B[("B")]
```

**Paso 2, mapear productos a juntas.** Los predicados de junta convierten los productos en juntas:

$$
\sigma_{a=5\ \wedge\ b=6\ \wedge\ c=7}\big((A \bowtie_{A.e=B.e} B) \bowtie_{B.f=C.f} C\big)
$$

**Paso 3, empujar las selecciones.** Cada predicado local baja a su tabla:

$$
\big(\sigma_{a=5}(A) \bowtie_{A.e=B.e} \sigma_{b=6}(B)\big) \bowtie_{B.f=C.f} \sigma_{c=7}(C)
$$

```mermaid
flowchart TB
    J2["⋈ B.f = C.f"] --> J1["⋈ A.e = B.e"]
    J2 --> SC["σ c=7"]
    J1 --> SA["σ a=5"]
    J1 --> SB["σ b=6"]
    SA --> A[("A")]
    SB --> B[("B")]
    SC --> C[("C")]
```

**Paso 4, determinar el orden de las juntas.** Por asociatividad y conmutatividad se pueden armar $(A \bowtie B) \bowtie C$ o $A \bowtie (B \bowtie C)$, y en cada junta se puede elegir cuál relación va afuera. Se elige según los costos estimados (sección 13.8).

**Paso 5, generar planes y elegir algoritmos.** Cada nodo del árbol se convierte en un operador físico:

```text
retrieve(A, a=5, *)   → use1(a=5)     -- usar el índice sobre A.a
retrieve(B, b=6, *)   → use1(b=6)     -- usar el índice sobre B.b
retrieve(C, c=7, *)   → scan(c=7)     -- recorrer C completa filtrando
join(A.e = B.e)       → mergejoin
join(B.f = C.f)       → hashjoin
```

> Comenzar por las recuperaciones y continuar asignando los algoritmos de menor costo. **Elegir el plan más eficiente.** (Cátedra)

---

## 13.5 Optimización basada en costos

Las reglas dicen "qué conviene en general", pero para elegir entre alternativas concretas hace falta **estimar el costo**.

### Recursos que se cuentan (cátedra)

- **Comunicación**: en bases distribuidas.
- **Acceso a memorias secundarias**: I/O de disco. **Es el que domina** y el que usan los ejemplos.
- **Tiempo de procesamiento** (CPU).

### Estadísticas del catálogo

Notación (Silberschatz y Ramakrishnan):

- $n_R$: cantidad de tuplas de $R$.
- $b_R$: cantidad de bloques (páginas) de $R$.
- $V(A, R)$: cantidad de valores **distintos** del atributo $A$ en $R$.
- Altura de los índices, mínimo y máximo de cada atributo, histogramas.

### Estimación de tamaños (selectividad)

| Operación | Tuplas estimadas en el resultado |
|---|---|
| $\sigma_{A = c}(R)$ | $n_R / V(A, R)$ (suponiendo distribución uniforme) |
| $\sigma_{A > c}(R)$ | $n_R \cdot \frac{\max(A) - c}{\max(A) - \min(A)}$ |
| $\sigma_{p_1 \wedge p_2}(R)$ | $n_R \cdot s_1 \cdot s_2$ (suponiendo independencia), con $s_i$ = selectividad |
| $R \bowtie_{R.A = S.A} S$ | $\frac{n_R \cdot n_S}{\max(V(A,R),\ V(A,S))}$ |
| $R \bowtie S$ donde $A$ es PK de $S$ y FK de $R$ | $n_R$ (cada tupla de $R$ tiene exactamente una pareja) |

Si las estadísticas están desactualizadas, el optimizador elige mal. En MySQL se refrescan con `ANALYZE TABLE tabla;`.

---

## 13.6 Algoritmos de selección

| Método | Costo (I/O) | Cuándo |
|---|---|---|
| **Recorrido completo** (*scan*) | $b_R$ | Siempre se puede; es el mejor si la condición es poco selectiva |
| **Búsqueda binaria** | $\log_2 b_R$ + páginas que cumplen | Archivo ordenado por el atributo |
| **Índice B+ agrupado** | altura + páginas que cumplen | Igualdad o rango |
| **Índice B+ no agrupado** | altura + **una I/O por tupla** que cumple | Condiciones muy selectivas |
| **Índice hash** | ≈ 1–2 | Solo igualdad |

En el ejemplo de la cátedra, `use1(a=5)` significa "usar el índice sobre `a`" y `scan(c=7)` significa "recorrer `C` completa filtrando".

---

## 13.7 Algoritmos de junta

Notación: $A$ es la relación **externa** (la del ciclo de afuera), $B$ la **interna**, $b$ son bloques, $n$ son tuplas y $M$ son las páginas de buffer disponibles.

### 1. Iteración ingenua (*nested loop* por tuplas)

> Consiste en examinar todos los pares posibles de tuplas. (Cátedra)

```text
para cada tupla a en A:                -- lee A una vez: b_A
    para cada tupla b en B:            -- lee B entera POR CADA TUPLA de A: n_A · b_B
        si a y b cumplen el predicado: emitir (a, b)
```

$$
\text{Costo}(A \bowtie B) = b_A + n_A \cdot b_B
$$

### 2. Iteración por bloques (*block nested loop*)

> Consiste en tomar un bloque e iterar en la otra relación buscando las coincidencias. Es mejor si se pueden tener todos los bloques de una relación en memoria principal todo el tiempo. (Cátedra)

```text
para cada bloque BA de A:
    para cada bloque BB de B:
        para cada tupla a en BA, para cada tupla b en BB:
            si cumplen el predicado: emitir (a, b)
```

$$
\text{Costo}(A \bowtie B) = b_A + b_A \cdot b_B
$$

Con $M$ páginas de buffer, se cargan $M - 2$ páginas de $A$ por vez (una para leer $B$ y otra para la salida):

$$
\text{Costo} = b_A + \left\lceil \frac{b_A}{M-2} \right\rceil \cdot b_B
$$

Si $A$ entra entera en memoria, el costo es $b_A + b_B$, que es lo mínimo posible. **Conviene poner como externa a la relación más chica.**

### 3. Junta por índice (*index nested loop*)

> Usa estructuras de ordenación mantenidas por el SGBD que permiten el acceso directo. Es muy útil si solo una fracción de la segunda relación participa de la junta. **Costo: acceso al índice + acceso a la relación.** (Cátedra)

```text
para cada tupla a en A:
    buscar en el índice de B las tuplas con B.x = a.x     -- c ≈ altura + accesos a los datos
    para cada una: emitir (a, b)
```

$$
\text{Costo} = b_A + n_A \cdot c
$$

### 4. *Sort-merge join* (ordenamiento y mezcla)

> Ordenar las relaciones y luego recorrerlas secuencialmente. **Costo:** el de ordenar ($B \log B$), si no están ordenadas, más la suma de los bloques de las relaciones. (Cátedra)

```text
ordenar A por x; ordenar B por x                     -- si no lo estaban
pa ← primera tupla de A; pb ← primera de B
mientras ninguna terminó:
    si pa.x < pb.x: avanzar pa
    si no, si pa.x > pb.x: avanzar pb
    si no:                                            -- son iguales: combinar todo el grupo
        emitir todas las combinaciones de tuplas con ese valor de x
        avanzar ambos más allá del grupo
```

$$
\text{Costo} = \text{ordenar}(A) + \text{ordenar}(B) + b_A + b_B
$$

Es muy bueno si las relaciones **ya están ordenadas** (por ejemplo, por un índice agrupado), y si el resultado se necesita ordenado.

### 5. *Hash join*

> Armar en memoria una tabla hash (que almacena las direcciones) con los valores de los atributos de junta de la relación **más pequeña**. Recorrer la otra relación aplicando la función hash y buscando las tuplas en la tabla hash. **Costo: suma de las páginas de cada relación.** (Cátedra)

```text
-- fase de construcción (build): la relación chica
H ← tabla hash vacía
para cada tupla b en B (la más chica): insertar b en H[h(b.x)]
-- fase de sondeo (probe): la grande
para cada tupla a en A:
    para cada b en H[h(a.x)] con b.x = a.x: emitir (a, b)
```

$$
\text{Costo} = b_A + b_B \quad \text{(si la tabla hash de } B \text{ entra en memoria)}
$$

Si no entra, se particionan antes ambas relaciones en disco con la misma función hash (*GRACE hash join*), y el costo es $\approx 3(b_A + b_B)$. **Solo sirve para equijuntas.**

### Comparación numérica

$A$: 1.000 páginas y 100.000 tuplas; $B$: 500 páginas y 40.000 tuplas; $M = 52$ páginas de buffer.

| Algoritmo | Cálculo | I/O |
|---|---|---|
| Ingenua ($A$ externa) | $1000 + 100.000 \times 500$ | **50.001.000** |
| Por bloques, 1 página ($A$ externa) | $1000 + 1000 \times 500$ | 501.000 |
| Por bloques, $M-2 = 50$ ($A$ externa) | $1000 + \lceil 1000/50 \rceil \times 500$ | 11.000 |
| Por bloques, $M-2 = 50$ (**$B$ externa**) | $500 + \lceil 500/50 \rceil \times 1000$ | **10.500** |
| Índice sobre $B$ ($c \approx 3$) | $1000 + 100.000 \times 3$ | 301.000 |
| Sort-merge (2 pasadas de ordenamiento cada una) | $4 \cdot 1000 + 4 \cdot 500 + 1000 + 500$ | 7.500 |
| Hash GRACE | $3 \times (1000 + 500)$ | **4.500** |

**Lecciones:** el algoritmo puede cambiar el costo en **cuatro órdenes de magnitud**; elegir bien la relación externa importa; y la junta por índice gana solo cuando pocas tuplas de $A$ participan (por ejemplo, si antes se aplicó un predicado local muy selectivo).

### Ordenamiento externo (para el *sort-merge*)

Las relaciones no entran en memoria, así que se ordenan con **merge sort externo**:

1. **Pasada 0:** leer de a $M$ páginas, ordenarlas en memoria y escribirlas como "corridas" ordenadas. Quedan $\lceil b/M \rceil$ corridas.
2. **Pasadas de mezcla:** mezclar de a $M - 1$ corridas por vez, hasta que quede una sola.

$$
\text{Costo} = 2\,b \cdot \Big(1 + \big\lceil \log_{M-1} \lceil b/M \rceil \big\rceil\Big)
$$

Cada pasada lee y escribe todo: $2b$.

---

## 13.8 Orden de las juntas: el algoritmo de System R

Con $n$ relaciones hay muchísimos órdenes posibles (más de $n!$). El optimizador de **System R** (IBM, 1979) los explora con **programación dinámica**:

> System R optimizó solo expresiones de junta-recuperación usando un algoritmo de programación dinámica. **Idea:** encontrar el plan para expresiones de 1 relación, luego de 2 relaciones, ..., hasta $n$ relaciones. Evita optimizar la misma expresión varias veces. (Cátedra)

### El grafo de la consulta

```sql
SELECT * FROM A, B, C, D
WHERE A.a = 4 AND B.b = 3 AND C.c = 3 AND D.d = 5
  AND A.x = B.x AND B.y = C.y AND B.z = D.z;
```

**Nodos** = relaciones; **arcos** = predicados de junta.

```mermaid
flowchart LR
    A(("A")) ---|"A.x = B.x"| B(("B"))
    B ---|"B.y = C.y"| C(("C"))
    B ---|"B.z = D.z"| D(("D"))
```

Solo se consideran combinaciones que forman **subgrafos conexos**: así se evitan los productos cartesianos. A y C no se juntan directamente porque no hay predicado entre ellas.

### Desarrollo del ejemplo (cátedra)

**1 relación:** el mejor método de recuperación para cada una.

| Expresión | Mejor algoritmo |
|---|---|
| `retrieve(A, a=4)` | `use1(a=4)` (índice) |
| `retrieve(B, b=3)` | `use1(b=3)` |
| `retrieve(C, c=3)` | `scan(c=3)` |
| `retrieve(D, d=5)` | `scan(d=5)` |

**2 relaciones:** los pares conectados en el grafo, {AB, BC, BD}. Para cada uno, el mínimo entre `JOIN(X, Y)` y `JOIN(Y, X)`, con todos los algoritmos.

| Par | Opciones | Elegido |
|---|---|---|
| AB | join(A,B) con merge, join(B,A) con hash... | `min` → AB |
| BC | nested loop, hash... | `min` → BC |
| BD | hash, hash... | `min` → BD |

**3 relaciones:** a cada mejor expresión de 2 se le agrega una relación conectada:

- AB-C = min(Join(AB, C), Join(C, AB)); AB-D; BC-A; BC-D; BD-A; BD-C.
- Algunos producen el **mismo resultado**: AB-C y BC-A unen las mismas tres relaciones. Se **limpia** el conjunto quedándose con el mínimo de cada grupo:
  - ABC = min(AB-C, BC-A)
  - ABD = min(AB-D, BD-A)
  - BCD = min(BC-D, BD-C)

**4 relaciones:** ABCD = min(ABC-D, ABD-C, BCD-A). **Es el algoritmo más rápido** para la consulta de 4 relaciones (o $n$), solo para expresiones de recuperaciones y juntas.

### Pseudocódigo

```text
función systemR(relaciones R1..Rn, grafo G):
    para cada Ri:
        mejor[{Ri}] ← plan de recuperación más barato de Ri (scan o índice)
    para k = 2 hasta n:
        para cada conjunto S de k relaciones que forme un subgrafo CONEXO de G:
            mejor[S] ← ∞
            para cada Rj en S tal que S − {Rj} sea conexo y Rj se conecte con él:
                para cada algoritmo de junta alg y cada orden (externa/interna):
                    p ← alg(mejor[S − {Rj}], mejor[{Rj}])
                    si costo(p) < costo(mejor[S]): mejor[S] ← p
    devolver mejor[{R1..Rn}]
```

- **Principio de optimalidad:** el mejor plan para ABC se construye a partir del mejor plan para AB (o BC). No hace falta recalcularlos.
- Se exploran solo árboles **de profundidad izquierda** (*left-deep*: la relación interna de cada junta es una tabla base). Eso permite usar índices en la interna y procesar en *pipeline*.
- Complejidad del orden de $2^n$ en lugar de $n!$. Para muchas tablas (más de 10–15), los optimizadores usan heurísticas o búsqueda aleatoria.

### Conclusiones de la cátedra

Si podemos **enumerar todos los planes**, podremos **evaluar los costos** de todos ellos. Seleccionando el plan más económico, identificamos el programa más eficiente que implementa la consulta. Eso es **programación automática**.

La última diapositiva, *"streams not sets / want more convenient operators"*, apunta a que los motores reales procesan **flujos** de tuplas (iteradores, *pipelining*) en lugar de materializar conjuntos completos, y usan operadores más ricos que los del álgebra.

---

## 13.9 Ejecución: *pipeline* vs. materialización

- **Materialización:** cada operador calcula su resultado completo y lo guarda (en memoria o en disco) para el siguiente. Es simple, pero escribe resultados intermedios.
- ***Pipelining*** (modelo de iteradores o *Volcano*): cada operador ofrece `open()`, `next()` y `close()`. El operador de arriba pide tuplas de a una y no se guarda nada intermedio. Por ejemplo, `σ` sobre `scan` filtra a medida que lee.
- Algunos operadores **bloquean** el pipeline porque necesitan toda la entrada antes de producir la primera salida: el ordenamiento y la construcción de la tabla hash.

---

## 13.10 Lo que hace MySQL

```sql
EXPLAIN SELECT c.last_name, COUNT(*)
FROM customer c JOIN rental r ON r.customer_id = c.customer_id
WHERE c.store_id = 1
GROUP BY c.customer_id;

EXPLAIN FORMAT=TREE  SELECT ...;   -- el plan como árbol de operadores
EXPLAIN ANALYZE      SELECT ...;   -- lo ejecuta y muestra tiempos y filas reales (8.0.18+)
ANALYZE TABLE rental;              -- recalcula las estadísticas
```

- Usa juntas **nested loop**, con índices cuando puede (*index nested loop*). Desde 8.0.18 usa **hash join** para equijuntas sin índice (antes usaba *block nested loop*).
- El optimizador es **basado en costos**, con un modelo configurable (tablas `mysql.server_cost` y `mysql.engine_cost`).
- Se le pueden dar "pistas": `STRAIGHT_JOIN` (respetar el orden escrito), `FORCE INDEX (idx)` y *optimizer hints* `/*+ ... */`.

### Consejos para escribir consultas eficientes

1. Filtrar lo antes posible y con condiciones que puedan usar índices: sin funciones sobre la columna.
2. Traer solo las columnas necesarias: evitar `SELECT *`.
3. Preferir `EXISTS` o joins frente a `IN` con subconsultas enormes (aunque MySQL 8 suele reescribirlas).
4. Pre-agregar en tablas derivadas antes de juntar (también evita el *fan-out*, unidad 8).
5. Mirar el `EXPLAIN`: `type = ALL` sobre una tabla grande es una señal de alerta.

---

## Trampas frecuentes (V/F)

| Afirmación | V/F |
|---|---|
| Un predicado local es una expresión lógica que permite filtrar las tuplas de solo una tabla de las que participan de una consulta. | **V** |
| Un predicado local es una expresión lógica que permite filtrar las tuplas que resultan de un join. | **F** (eso es un predicado de junta) |
| Los predicados de junta son expresiones lógicas que filtran las tuplas del producto cartesiano de dos tablas. | **V** |
| Los predicados de junta solo pueden tener un operador de igualdad. | **F** |
| En una ejecución optimizada los predicados locales se ejecutan primero. | **V** |
| La optimización intenta ejecutar primero los predicados de junta y después los locales. | **F** |
| costo(A ⋈ B) = costo(B ⋈ A). | **F** |
| El optimizador se basa en una estimación de los costos de los planes y usa el de mínimo costo. | **V** |
| La optimización de consultas busca identificar los planes menos costosos. | **V** |

---

## Autoevaluación

<details>
<summary>1. En `WHERE f.length > 120 AND fa.film_id = f.film_id AND a.last_name LIKE 'S%' AND fa.actor_id = a.actor_id`, clasificá cada predicado.</summary>

Locales: `f.length > 120` (film) y `a.last_name LIKE 'S%'` (actor). De junta: `fa.film_id = f.film_id` y `fa.actor_id = a.actor_id`.
</details>

<details>
<summary>2. ¿Por qué conviene que la relación externa de un block nested loop sea la más chica?</summary>

Porque la interna se lee completa una vez por cada "tanda" de la externa. Con $b_A + \lceil b_A/(M-2) \rceil \cdot b_B$, achicar $b_A$ reduce la cantidad de recorridos de la otra relación. Si la externa entra en memoria, cada relación se lee una sola vez.
</details>

<details>
<summary>3. ¿Por qué el hash join no sirve para `A.x < B.y`?</summary>

Porque la función hash solo junta valores **iguales** en la misma posición; no preserva el orden. Para una condición de desigualdad hace falta un nested loop (o un sort-merge adaptado).
</details>

<details>
<summary>4. Dibujá el árbol optimizado de: SELECT a.last_name FROM actor a, film_actor fa, film f WHERE a.actor_id = fa.actor_id AND fa.film_id = f.film_id AND f.rating = 'G'.</summary>

$\pi_{\text{last\_name}}\big(\text{actor} \bowtie_{\text{actor\_id}} (\text{film\_actor} \bowtie_{\text{film\_id}} \sigma_{\text{rating}='G'}(\text{film}))\big)$. La selección baja hasta `film`, se junta primero con `film_actor` (lo que achica más el resultado) y al final con `actor`. Conviene proyectar temprano solo las columnas necesarias.
</details>

---

# Unidad 14 · Transacciones y recuperación

> **Clases de la cátedra:** Clase 10, "Transacciones: control de concurrencia y recuperación" (Algorry), la parte de transacciones de la Clase 11, y "Transacciones" del complemento 2021 (Páez).
> **Lecturas:** Ramakrishnan caps. 16 y 18 · Silberschatz caps. 14 y 16 · Elmasri caps. 17 y 19 · Gray y Reuter, *Transaction Processing* (1993) · Mohan et al. (1992), ARIES.

**Objetivos de la unidad**

- Definir con precisión qué es una transacción y sus estados.
- Entender cómo el SGBD garantiza la **atomicidad** y la **durabilidad** frente a fallas.
- Dominar el **log**, las reglas **WAL** y **FLC**, los **checkpoints** y el **algoritmo undo-redo**.
- Manejar transacciones en MySQL.

La otra mitad del tema, el aislamiento (concurrencia), está en la unidad 15.

---

## 14.1 ¿Qué es una transacción?

Definiciones de la cátedra:

- Es una **ejecución de un programa** que accede a una base de datos.
- Consiste en una **sucesión de acciones** sobre la base de datos.
- Otra definición: la **unidad básica de recuperación**.
- Otra: la **unidad lógica de trabajo**.
- Páez: "una sucesión de operaciones que forman una unidad de trabajo sobre la BD".

Y de la clase 1: un conjunto de operaciones que, para garantizar la consistencia, deben ejecutarse **todas o ninguna**.

### Modelo de operaciones

Para razonar se abstrae cada transacción en operaciones sobre **ítems** de datos (una fila, una página):

- **`R(X)`** (*read*): copia el valor de X de la base (del buffer) a una variable local.
- **`W(X)`** (*write*): copia el valor de una variable local a X en la base (en el buffer, que más tarde va al disco).
- **`Commit`** y **`Abort`** (`Rollback`): terminan la transacción.

Ejemplo de la cátedra, una transferencia de \$100 de la cuenta A a la B:

```text
T1:  SA ← A          -- R(A)
     A  ← SA − 100   -- W(A)
     SB ← B          -- R(B)
     B  ← SB + 100   -- W(B)
     Commit
```

Si el sistema se cae después de `W(A)` y antes de `W(B)`, desaparecieron \$100. La atomicidad exige que, al recuperarse, **se deshaga** `W(A)`.

---

## 14.2 Ciclo de vida

Versión de la cátedra: **BEGIN → EJECUCIÓN → COMMIT**, o, si hay un fallo, **→ ROLLBACK**. En MySQL: `START TRANSACTION` → ejecución → `COMMIT` / `ROLLBACK`.

Versión detallada (Silberschatz):

```mermaid
stateDiagram-v2
    [*] --> Activa : BEGIN / START TRANSACTION
    Activa --> ParcialmenteConfirmada : última operación ejecutada
    Activa --> Fallida : error, deadlock, cancelación
    ParcialmenteConfirmada --> Confirmada : registros del log en disco (COMMIT)
    ParcialmenteConfirmada --> Fallida : falla antes de asegurar el log
    Fallida --> Abortada : ROLLBACK (deshacer sus efectos)
    Confirmada --> [*]
    Abortada --> [*] : reiniciar o descartar
```

- **Parcialmente confirmada:** ejecutó todo, pero sus cambios pueden estar solo en memoria.
- **Confirmada (*committed*):** se aseguró en disco lo necesario para que sus cambios sobrevivan a una caída. A partir de acá **no se puede deshacer**: no existe "rollback de una transacción confirmada". Si se quiere revertir, hay que hacer **otra** transacción que compense.
- **Abortada:** se deshicieron todos sus efectos. La base quedó **como si nunca se hubiera ejecutado**, así que queda **consistente**.

---

## 14.3 ACID: quién garantiza qué

| Propiedad | Definición (cátedra, clase 10) | Mecanismo |
|---|---|---|
| **Atomicidad** | Las transacciones son atómicas: se ejecutan completamente o no se ejecutan. | **Recovery manager**: log + UNDO |
| **Consistencia** | Las transformaciones preservan la consistencia. | Restricciones de integridad (PK, FK, CHECK, triggers) + que la transacción esté bien programada |
| **Aislamiento** (*isolation*) | Un conjunto de transacciones es aislado si su ejecución en paralelo da **exactamente el mismo resultado** que si se ejecutaran **en serie**. | **Control de concurrencia**: cierres (unidad 15) |
| **Durabilidad** | Una vez que se realiza el commit, los datos **persistirán**. | **Recovery manager**: log + REDO |

> El **recovery manager** es el responsable de garantizar la **durabilidad** y la **atomicidad**. (Cátedra)

---

## 14.4 Tipos de fallas

| Falla | Ejemplos (cátedra) | Qué se pierde | Cómo se recupera |
|---|---|---|---|
| **De una transacción** | Datos incorrectos, *deadlock*, sincronización incorrecta, `ROLLBACK` explícito | Nada: el sistema sigue andando | UNDO de esa transacción, usando el log |
| **Del sistema** | Error de direccionamiento, falla del sistema operativo, de la aplicación o de la RAM; **corte de luz** | El contenido de la **memoria** (buffer). El disco queda intacto | Algoritmo **undo-redo** con el log |
| **Del medio** | Rotura del cabezal del disco, disco dañado | El contenido del **disco** | **Backup** + log archivado (redo desde el backup) |

> La diapositiva pone la "caída de electricidad" entre las fallas del medio. En la mayoría de los libros es una **falla del sistema**: se pierde la memoria volátil, no el disco. Si una caída de tensión daña el disco, entonces es una falla del medio.

### Tipos de almacenamiento

- **Volátil:** RAM. Se pierde con una falla del sistema.
- **No volátil:** disco, SSD. Sobrevive a una falla del sistema, pero no a una del medio.
- **Estable:** una abstracción de almacenamiento que **nunca** se pierde. Se aproxima **replicando** (RAID, copias en otro sitio). El log debería estar en almacenamiento estable.

---

## 14.5 El problema de fondo: el buffer y el disco

Las modificaciones se hacen en el **buffer** (RAM) y se escriben en disco **después**. Dos decisiones de diseño del buffer manager determinan qué tiene que hacer la recuperación:

| | **Force** (al hacer commit, se escriben todas las páginas modificadas) | **No-force** (al hacer commit no hace falta escribirlas) |
|---|---|---|
| **No-steal** (no se puede escribir en disco una página modificada por una transacción no confirmada) | No hace falta UNDO ni REDO, pero es **lentísimo** y requiere un buffer enorme | Solo REDO |
| **Steal** (sí se puede, si hace falta el marco) | Solo UNDO | **UNDO y REDO**: es lo que usan los motores reales, **la más eficiente** |

- **Steal** implica que en disco puede haber cambios de transacciones que después abortan → hace falta **UNDO**.
- **No-force** implica que al confirmar los cambios pueden estar solo en memoria → si hay una caída, hace falta **REDO**.

Para poder deshacer y rehacer, hace falta guardar información: el **log**.

---

## 14.6 El log (bitácora o diario de transacciones)

> Son archivos que contienen la **lista secuencial** de todas las operaciones de grabación, actualización y eliminación efectuadas sobre los datos. (Cátedra)

El log es **de solo agregado** (*append-only*): se escribe siempre al final, de forma secuencial, y eso es rápido.

### Datos de un registro del log (cátedra)

| Campo | Para qué |
|---|---|
| **LSN** (*Log Sequence Number*) | Identificador del registro, creciente |
| **LSN anterior** | El LSN del registro previo **de esta misma transacción**, para recorrerla hacia atrás al deshacer |
| *Time stamp* | Momento de la operación |
| **ID de transacción** | A qué transacción pertenece |
| **Acción** | `insert`, `delete`, `update`, `begin`, `commit`, `abort`, `checkpoint` |
| **Ítem alterado** | Qué dato (tabla, página, fila) |
| **Valor previo** (*before image*) | Para **deshacer** (UNDO) |
| **Valor posterior** (*after image*) | Para **rehacer** (REDO) |

Log de la transferencia (A = 500, B = 500):

```text
LSN  prevLSN  Tx   Acción   Ítem  Antes  Después
101  -        T1   begin
102  101      T1   update   A     500    400
103  102      T1   update   B     500    600
104  103      T1   commit
```

### Las dos reglas (cátedra)

**WAL (*Write-Ahead Log*, "escribir el log por adelantado"):**

> Antes de escribir en disco una página de datos modificada, deben estar en disco **los registros del log** que describen esa modificación.

**Por qué:** con *steal*, una página con cambios no confirmados puede llegar al disco. Si después hay una caída, para **deshacer** hace falta el **valor previo**, que está en el log. Si el log no se hubiera escrito antes, el valor viejo se habría perdido para siempre. **WAL garantiza la atomicidad (el UNDO).**

**FLC (*Force Log at Commit*, "forzar el log al confirmar"):**

> Una transacción no se considera confirmada hasta que **todos sus registros del log, incluido el de `commit`**, están en disco.

**Por qué:** con *no-force*, al confirmar los datos pueden estar solo en memoria. Si hay una caída, para **rehacer** hace falta el **valor posterior**, que está en el log. **FLC garantiza la durabilidad (el REDO).**

> Forzar el log es barato (escritura **secuencial**, de pocos bytes). Forzar las páginas de datos sería caro (escrituras **aleatorias**, páginas completas). Por eso el esquema "steal / no-force con WAL + FLC" es el más eficiente.

---

## 14.7 Checkpoints

> Puntos de control en el tiempo en los que la base de datos realiza una **grabación completa de los buffers** a memoria no volátil. (Cátedra)

**Para qué:** sin checkpoints, después de una caída habría que recorrer **todo** el log desde el principio de los tiempos. Con un checkpoint se sabe que todo lo anterior ya está en disco, así que la recuperación arranca desde ahí.

Procedimiento básico:

1. Suspender momentáneamente las transacciones nuevas.
2. Escribir en disco los registros del log que estén en memoria.
3. Escribir en disco **todas** las páginas modificadas del buffer.
4. Escribir en el log un registro `checkpoint` con la **lista de transacciones activas** en ese momento.

Los motores reales usan **checkpoints difusos** (*fuzzy*), que no detienen el sistema. ARIES, por ejemplo, registra qué páginas están sucias en lugar de escribirlas todas.

---

## 14.8 El algoritmo undo-redo

### Descripción (cátedra)

> Ante una falla en el instante $t_f$, con el último checkpoint en $t_c$:
>
> 1. Se crean dos listas de transacciones: la lista **UNDO**, con **todas las transacciones activas en el checkpoint**, y la lista **REDO**, **vacía**.
> 2. Se recorre el log desde el checkpoint hacia adelante:
>    - si se encuentra un `begin transaction`, se agrega la transacción a la lista UNDO;
>    - si se encuentra un `commit` de una transacción, se la **mueve** a la lista REDO.
> 3. Al llegar al final, se recorre el log **en sentido inverso** **deshaciendo** las transacciones de la lista UNDO.
> 4. Se **rehacen** las operaciones de las transacciones de la lista REDO.

### Pseudocódigo

```text
función recuperar(log):
    cp    ← último registro checkpoint del log
    UNDO  ← transacciones activas registradas en cp
    REDO  ← ∅

    -- 1. Análisis: hacia adelante desde el checkpoint
    para cada registro r del log desde cp hasta el final:
        si r.acción = begin:  UNDO ← UNDO ∪ {r.tx}
        si r.acción = commit: UNDO ← UNDO − {r.tx};  REDO ← REDO ∪ {r.tx}

    -- 2. Deshacer: HACIA ATRÁS (las más recientes primero)
    para cada registro r del log, desde el final hacia atrás,
         hasta el begin de la transacción más vieja de UNDO:
        si r.tx ∈ UNDO y r es una actualización:
            escribir r.ítem ← r.valor_previo

    -- 3. Rehacer: HACIA ADELANTE desde el checkpoint
    para cada registro r del log desde cp hasta el final:
        si r.tx ∈ REDO y r es una actualización:
            escribir r.ítem ← r.valor_posterior
```

**¿Por qué deshacer hacia atrás y rehacer hacia adelante?** Si una transacción modificó X dos veces (100 → 200 → 300), al deshacer en orden inverso se aplica primero "volver a 200" y después "volver a 100", y queda bien. Al rehacer en orden se aplica 200 y después 300. Al revés quedaría mal.

> **Idempotencia:** las operaciones de deshacer y rehacer se pueden repetir sin cambiar el resultado (escribir "valor previo" dos veces da lo mismo). Si se cae el sistema **durante** la recuperación, simplemente se vuelve a empezar.

### Ejemplo (cronograma de la cátedra y de Páez)

```text
            t_c (checkpoint)                     t_f (falla)
               │                                    │
T1  ├──────────┼──┤ commit (antes de t_c)           │
T2  ├──────────┼──────────────┤ commit              │
T3  ├──────────┼────────────────────────────────────┼──  (sin commit)
T4             │   ├──────────────┤ commit          │
T5             │                 ├──────────────────┼──  (sin commit)
```

| Paso | UNDO | REDO |
|---|---|---|
| Al leer el checkpoint (activas: T2 y T3) | {T2, T3} | ∅ |
| `begin T4` | {T2, T3, T4} | ∅ |
| `commit T2` | {T3, T4} | {T2} |
| `begin T5` | {T3, T4, T5} | {T2} |
| `commit T4` | {T3, T5} | {T2, T4} |
| **Final** | **{T3, T5}**: se deshacen | **{T2, T4}**: se rehacen |

- **T1:** confirmó antes del checkpoint, así que sus cambios **ya están en disco**. No se hace nada.
- **T2 y T4:** confirmaron, pero sus cambios posteriores al checkpoint podían estar solo en memoria. Se **rehacen** (durabilidad).
- **T3 y T5:** no confirmaron, pero pueden haber escrito páginas en disco (*steal*). Se **deshacen** (atomicidad). Para T3 hay que ir **más atrás** del checkpoint en el log, hasta su `begin`.

**Resultado:** la base queda con los efectos de **todas** las transacciones confirmadas y de **ninguna** de las no confirmadas. **No** vuelve "al estado del último checkpoint".

---

## 14.9 Variantes y ARIES

| Técnica | Idea | Necesita |
|---|---|---|
| **Actualización diferida** (no-steal) | Los cambios se aplican a la base recién después del commit | Solo REDO |
| **Actualización inmediata** (steal) | Los cambios pueden llegar al disco antes del commit | UNDO + REDO (el algoritmo de arriba) |
| **Paginación en la sombra** (*shadow paging*) | Se escribe en páginas nuevas y al confirmar se cambia el puntero | Ni UNDO ni REDO, pero fragmenta el disco |

**ARIES** (IBM, 1992) es el algoritmo que usan los motores modernos. Tiene tres fases:

1. **Análisis:** desde el checkpoint, reconstruye qué transacciones estaban activas y qué páginas estaban sucias.
2. **REDO:** "repite la historia": rehace **todo** (incluso lo de las transacciones que van a abortar) desde la primera página sucia. Compara el LSN de cada página con el del registro para no rehacer de más.
3. **UNDO:** deshace las perdedoras hacia atrás. Escribe registros de compensación (CLR) para que, si hay otra caída durante la recuperación, no se deshaga dos veces.

---

## 14.10 Fallas del medio

Si se rompe el disco, el log de recuperación no alcanza: los datos ya no están. Hace falta:

1. Un **backup** (copia completa) periódico.
2. El **log archivado** desde ese backup. En MySQL, el **binary log**.
3. Restaurar el backup y aplicar (REDO) el log archivado hasta el momento de la falla: **recuperación a un punto en el tiempo** (*point-in-time recovery*).

Por eso los logs y los backups deben estar en **discos distintos** que los datos.

---

## 14.11 Transacciones en MySQL

```sql
SELECT @@autocommit;           -- 1 por defecto: cada sentencia es su propia transacción

START TRANSACTION;             -- o BEGIN
UPDATE account SET saldo = saldo - 100 WHERE id = 'A';
UPDATE account SET saldo = saldo + 100 WHERE id = 'B';
COMMIT;                        -- o ROLLBACK para deshacer ambos

-- Puntos de guardado: deshacer parcialmente
START TRANSACTION;
INSERT INTO rental (...) VALUES (...);
SAVEPOINT despues_alquiler;
INSERT INTO payment (...) VALUES (...);
ROLLBACK TO SAVEPOINT despues_alquiler;   -- deshace solo el pago
COMMIT;                                   -- confirma el alquiler
```

- Con `autocommit = 1`, **toda sentencia es parte de una transacción**: una transacción implícita de una sola operación. Por eso "toda operación sobre la BD es parte de una transacción" y "una transacción puede encapsular una sola operación" son **verdaderas**.
- Las sentencias **DDL** (`CREATE`, `ALTER`, `DROP`, `TRUNCATE`) provocan un **commit implícito**.
- Solo los motores transaccionales (InnoDB) soportan transacciones. En MyISAM, `ROLLBACK` no deshace nada.
- No hay transacciones anidadas: un `START TRANSACTION` dentro de otra **confirma** la anterior.

### Cómo implementa InnoDB todo esto

| Concepto teórico | En InnoDB |
|---|---|
| Log para REDO | ***Redo log*** (`ib_logfile*` / `#innodb_redo`), circular, con LSN |
| Valores previos para UNDO | ***Undo logs*** (en los *undo tablespaces*). También sirven para MVCC (unidad 15) |
| FLC | `innodb_flush_log_at_trx_commit = 1` (por defecto): en cada commit se escribe y se sincroniza el redo log. Con `0` o `2` se gana velocidad a cambio de perder hasta ~1 segundo de transacciones ante una caída |
| Checkpoints | *Fuzzy checkpoints* continuos |
| Escrituras de página seguras | *Doublewrite buffer*: evita páginas escritas a medias |
| Fallas del medio | *Binary log* + backups (`mysqldump`, MySQL Enterprise Backup, Percona XtraBackup) |

---

## Trampas frecuentes (V/F)

| Afirmación | V/F | Por qué |
|---|---|---|
| Las transacciones son lógicamente atómicas. | **V** | |
| Las transacciones solo pueden actuar sobre una tabla. | **F** | Pueden abarcar varias tablas |
| Una transacción es un conjunto de operaciones que obligatoriamente actúan sobre un mismo ítem. | **F** | |
| Una transacción puede encapsular una sola operación. | **V** | Con `autocommit`, cada sentencia lo es |
| Toda operación sobre la BD es parte de una transacción. | **V** | |
| Una transacción puede quedar grabada a medias si se respetan las FK. | **F** | Atomicidad: todo o nada |
| No se puede hacer `ROLLBACK` de una transacción que ya ejecutó el `COMMIT`. | **V** | Lo confirmado es durable |
| El comando `ROLLBACK` se ejecuta para deshacer una transacción que aún no recibió `COMMIT`. | **V** | |
| Si en algún momento ocurre un `ROLLBACK`, la base queda inconsistente. | **F** | Queda como antes de la transacción: consistente |
| El recovery manager asegura que **todas** las transacciones queden grabadas y completamente ejecutadas. | **F** | Solo las confirmadas se rehacen; las otras se deshacen |
| El recovery manager vuelve la base al estado del último checkpoint. | **F** | La lleva al estado con todas las confirmadas hasta la falla |
| La recuperación (de una falla del sistema) necesita solo de los datos del log. | **V** | Con el log y la base en disco reconstruye un estado consistente |

---

## Autoevaluación

<details>
<summary>1. ¿Qué regla se viola si una página modificada por una transacción no confirmada llega al disco antes que el registro del log correspondiente? ¿Qué consecuencia tiene?</summary>

Se viola **WAL**. Si hay una caída, no se puede deshacer esa modificación, porque el valor previo no quedó en ningún lado. Se pierde la atomicidad.
</details>

<details>
<summary>2. Checkpoint con T1 y T2 activas. Después: begin T3, commit T1, begin T4, commit T3. Falla. ¿Qué se deshace y qué se rehace?</summary>

UNDO inicial {T1, T2}. Con begin T3 queda {T1, T2, T3}. Con commit T1: UNDO {T2, T3}, REDO {T1}. Con begin T4: UNDO {T2, T3, T4}. Con commit T3: UNDO {T2, T4}, REDO {T1, T3}.
**Se deshacen T2 y T4; se rehacen T1 y T3.**
</details>

<details>
<summary>3. ¿Por qué las bases usan "steal / no-force" si eso obliga a tener UNDO y REDO?</summary>

Porque es lo más eficiente. *Steal* permite liberar memoria sin esperar a que confirmen las transacciones. *No-force* evita escribir páginas al azar en cada commit; alcanza con forzar el log, que es secuencial y chico.
</details>

<details>
<summary>4. ¿Por qué `innodb_flush_log_at_trx_commit = 2` puede perder transacciones confirmadas?</summary>

Porque en cada commit el log se escribe al caché del sistema operativo, pero se sincroniza con el disco solo una vez por segundo. Si se cae el servidor (el SO), se pierden los commits del último segundo. Es una relajación de FLC.
</details>

---

# Unidad 15 · Control de concurrencia

> **Clase de la cátedra:** Clase 10 (Algorry), segunda parte: concurrencia, anomalías, serialización, *locking*, cierre de dos fases y bloqueos (*deadlocks*). "Concurrencia" del complemento 2021 (Páez).
> **Lecturas:** **Ramakrishnan caps. 16 y 17** (la clase sigue su notación) · Silberschatz cap. 15 · Elmasri cap. 18 · Eswaran et al. (1976) · Berenson et al. (1995), "A Critique of ANSI SQL Isolation Levels" · Kleppmann, cap. 7.

**Objetivos de la unidad**

- Entender por qué el entrelazado de transacciones puede producir resultados incorrectos, y reconocer cada anomalía.
- Decidir si una ejecución es **serializable** con el **grafo de precedencia**.
- Dominar los cierres (*locks*) y el **protocolo de dos fases** (2PL).
- Detectar y prevenir *deadlocks*.
- Conocer los niveles de aislamiento de SQL y cómo los implementa InnoDB.

---

## 15.1 ¿Qué es la concurrencia?

> **Concurrencia:** proceso por el que dos o más transacciones ejecutan acciones sobre **algún o algunos ítems en común** de una base de datos. (Cátedra)

Lo que define la concurrencia es acceder simultáneamente **a un mismo dato**, no solo a la base. Dos usuarios que consultan tablas distintas al mismo tiempo no generan ningún problema de concurrencia. Por eso "la concurrencia se produce cada vez que dos usuarios acceden simultáneamente a la base de datos" es **falso**.

### ¿Por qué permitir ejecuciones entrelazadas?

Ejecutar las transacciones **una detrás de otra** (en serie) sería siempre correcto, pero:

- Mientras una transacción espera al disco, la CPU podría atender a otra: **más rendimiento** (*throughput*).
- Una transacción corta no debería esperar a que termine una larga: **mejor tiempo de respuesta**.

El objetivo del control de concurrencia es **permitir el entrelazado sin perder la corrección**.

---

## 15.2 El problema

> El orden en que se entrelazan las acciones de dos o más transacciones que afectan a un mismo ítem **influye en el resultado final** de las ejecuciones. (Cátedra)

**Ejemplo de la cátedra.** Saldos iniciales: A = 500, B = 500, C = 0 (total 1.000).

- **T1:** transferir \$100 de A a B: `SA ← A; A ← SA − 100; SB ← B; B ← SB + 100`.
- **T2:** transferir \$200 de B a C: `SB ← B; B ← SB − 200; SC ← C; C ← SC + 200`.

Los valores entre paréntesis son el resultado de cada paso.

| Ejecución 1 (serial) | Ejecución 2 (entrelazada) | Ejecución 3 (entrelazada) |
|---|---|---|
| T1 SA ← A (500) | T1 SA ← A (500) | T1 SA ← A (500) |
| T1 A ← SA − 100 (A = 400) | T2 SB ← B (500) | T2 SB ← B (500) |
| T1 SB ← B (500) | T1 A ← SA − 100 (A = 400) | T1 A ← SA − 100 (A = 400) |
| T1 B ← SB + 100 (B = 600) | T2 B ← SB − 200 (B = 300) | T1 SB ← B (**500**) |
| T2 SB ← B (600) | T1 SB ← B (**300**) | T2 B ← SB − 200 (B = 300) |
| T2 B ← SB − 200 (B = 400) | T2 SC ← C (0) | T1 B ← SB + 100 (**B = 600**) |
| T2 SC ← C (0) | T1 B ← SB + 100 (B = 400) | T2 SC ← C (0) |
| T2 C ← SC + 200 (C = 200) | T2 C ← SC + 200 (C = 200) | T2 C ← SC + 200 (C = 200) |
| **A=400, B=400, C=200 ✓** | **A=400, B=400, C=200 ✓** | **A=400, B=600, C=200 ✗** (total 1.200) |

- **Ejecución 2:** está entrelazada pero es **correcta**: equivale a la serial.
- **Ejecución 3:** T1 leyó B **antes** de que T2 lo modificara y lo escribió **después**, pisando el cambio de T2. La resta de 200 se perdió y "aparecieron" \$200.

---

## 15.3 Las anomalías

### En la notación de operaciones (cátedra / Ramakrishnan)

Las anomalías surgen de **conflictos** entre operaciones de transacciones distintas sobre el mismo ítem:

**1. Leer datos que no han recibido commit** (lectura sucia, conflicto WR, *dirty read*):

```text
T1: R(A), W(A),                       R(B), W(B), Rollback
T2:             R(A), W(A), Commit
```

T2 leyó y usó un valor de A que T1 después **deshizo**. T2 confirmó sobre datos que "nunca existieron".

**2. Lecturas no repetibles** (conflicto RW, *unrepeatable read*):

```text
T1: R(A),                         R(A), W(A), Commit
T2:       R(A), W(A), Commit
```

T1 lee A dos veces y obtiene **valores distintos** sin haberlo modificado.

**3. Sobrescritura de datos no confirmados** (conflicto WW, actualización perdida, *lost update*):

```text
T1: W(A),                        W(B), Commit
T2:       W(A), W(B), Commit
```

Al final, A tiene el valor de T2 y B el de T1: una mezcla que **ninguna ejecución serial** produce.

### Con números (Páez)

**Problema 1, actualización perdida.** A = 100. T1 resta 10 y T2 suma 50. Ambas leen 100; T1 escribe 90 y T2 escribe 150. **Resultado: 150; el correcto es 140.**

**Problema 2, dependencia no confirmada o lectura sucia** (*read uncommitted*). T1 escribe A = 90 (100 − 10), sin confirmar. T2 lee 90 y escribe 140. T1 hace **rollback**: A vuelve a 100, y la suma de T2 se pierde, o T2 confirmó un valor calculado sobre un dato inexistente. **Correcto: 150.**

**Problema 3, análisis inconsistente o suma incorrecta.** A = 40 y B = 30 (total 70). T1 suma A + B: lee A = 40. Entretanto, T2 transfiere 20 de A a B (A = 20, B = 50) y confirma. T1 lee B = 50. **Suma = 90 en lugar de 70.**

### Fantasmas (*phantoms*)

T1 ejecuta `SELECT COUNT(*) FROM rental WHERE customer_id = 1` y obtiene 32. T2 **inserta** un alquiler nuevo para ese cliente y confirma. T1 repite la consulta y obtiene 33. No cambió ninguna fila que T1 leyó: **apareció** una nueva. Bloquear las filas existentes no alcanza para evitarlo.

---

## 15.4 Corrección: serializabilidad

### Supuestos de correctitud (cátedra)

Una ejecución es correcta cuando:

1. Es de **una sola transacción**, o
2. Es una ejecución **serial** (no entrelazada) de varias transacciones, o
3. Es una ejecución **entrelazada equivalente** (que produce los mismos resultados) a una serial.

El punto 3 es clave: **no se exige ejecutar en serie**. Por eso "el supuesto de correctitud establece que solo se pueden ejecutar las operaciones de modo serial y nunca entrelazadas" es **falso**.

### Definiciones

- **Planificación** (*schedule*, plan, historia): el orden en que se intercalan las operaciones de un conjunto de transacciones, respetando el orden interno de cada una.
- **Planificación serial:** las transacciones se ejecutan completas, una detrás de otra.

> **Serialización:** una ejecución concurrente de un conjunto de transacciones es **serializable** si produce **el mismo resultado (estado y salidas)** que **una** ejecución serial de las mismas transacciones. (Cátedra)

No importa **cuál** orden serial (T1 antes que T2 o al revés): basta con que sea equivalente a **alguno**. Por eso "serializable significa que las transacciones se ejecutan una después de la otra y no de forma entrelazada" es **falso**.

### Conflictos

> Dos operaciones están **en conflicto** si (1) pertenecen a **transacciones distintas**, (2) operan sobre **el mismo ítem** y (3) **al menos una es una escritura**.

| Par | ¿Conflicto? | Por qué |
|---|---|---|
| R(A) – R(A) | **No** | Leer no cambia nada; el orden es indistinto |
| R(A) – W(A) | Sí | El valor leído depende del orden |
| W(A) – R(A) | Sí | |
| W(A) – W(A) | Sí | El valor final depende del orden |
| Operaciones sobre ítems distintos | No | |

Dos operaciones **sin** conflicto se pueden **intercambiar** de lugar sin cambiar el resultado. Una planificación es **serializable por conflictos** si, intercambiando operaciones adyacentes que no están en conflicto, se puede transformar en una serial.

### El test: grafo de precedencia

```text
función es_serializable(planificación S):
    G ← grafo con un nodo por transacción
    para cada par de operaciones (p de Ti, q de Tj) en conflicto, con i ≠ j, y p antes que q en S:
        agregar arco Ti → Tj           -- "Ti debe ir antes que Tj"
    si G no tiene ciclos:
        devolver "serializable; un orden serial equivalente = cualquier orden topológico de G"
    si no:
        devolver "NO serializable por conflictos"
```

**Ejemplo de la cátedra, "ejecución cíclica" (no serializable):**

```text
T1: R(A), W(A),                          R(B), W(B)
T2:              R(A), W(A), R(B), W(B)
```

- Sobre A: W(A) de T1 está antes que R(A) de T2, así que **T1 → T2**.
- Sobre B: W(B) de T2 está antes que R(B) de T1, así que **T2 → T1**.

```mermaid
flowchart LR
    T1(("T1")) -->|"A: W1(A) antes de R2(A)"| T2(("T2"))
    T2 -->|"B: W2(B) antes de R1(B)"| T1
```

Hay un **ciclo**: "la salida de T1 depende de T2 y viceversa". No existe orden serial equivalente. Por eso "toda transacción (ejecución) puede ser serializada" es **falso**.

**Ejecución 3 del ejemplo de las cuentas:** T1 lee B antes de que T2 lo escriba (T1 → T2) y T2 lee B antes de que T1 lo escriba (T2 → T1). Ciclo: no serializable. ✓

### Recuperabilidad (complemento)

Además de serializable, una planificación debería ser:

- **Recuperable:** si T2 leyó algo escrito por T1, T2 no confirma antes que T1. Si no, al abortar T1 habría que deshacer una transacción ya confirmada, lo que es imposible.
- **Sin abortos en cascada** (*cascadeless*): solo se leen datos **confirmados**. Si no, al abortar T1 hay que abortar todas las que leyeron de ella, y todas las que leyeron de esas.
- **Estricta:** no se lee **ni se escribe** un ítem escrito por una transacción no confirmada. Facilita la recuperación con UNDO (unidad 14).

---

## 15.5 Bloqueos (*locking*)

> El **locking** permite que una transacción **cierre** un ítem y no permita que otra transacción acceda a él hasta que la primera lo libere. (Cátedra)

### Tipos de cierre

| Cátedra | Nombre usual | Permite | Se pide para |
|---|---|---|---|
| **RL** (*read lock*) | **S** (compartido, *shared*) | Que otras también lean | Leer |
| **WL** (*write lock*) | **X** (exclusivo) | Que nadie más lea ni escriba | Escribir |

> **Conflicto:** un cierre está en conflicto con otro si **uno de ellos es de escritura**. (Cátedra)

**Matriz de compatibilidad** (¿se puede conceder el cierre pedido si otra transacción ya tiene el cierre existente?):

| Pedido \ Existente | S (lectura) | X (escritura) |
|---|---|---|
| **S** (lectura) | ✓ compatible | ✗ espera |
| **X** (escritura) | ✗ espera | ✗ espera |

### Exclusión mutua (cátedra)

1. Una transacción **no puede leer ni escribir** un ítem hasta no haber obtenido un cierre sobre él.
2. Una transacción que pide un cierre que **está en conflicto** con uno existente **debe esperar** hasta que la primera lo libere.

El **gestor de cierres** (*lock manager*) mantiene una **tabla de cierres**: para cada ítem, qué transacciones tienen cierres de qué tipo, y una **cola** de las que esperan.

### Cerrar no alcanza

Si T1 hace `X(A), W(A), liberar(A)` y después `X(B), W(B), liberar(B)`, en el medio T2 puede hacer `X(A), W(A), X(B), W(B)`... y volvemos a la ejecución cíclica. **Hace falta una regla sobre *cuándo* liberar.**

---

## 15.6 El protocolo de cierre de dos fases (2PL)

> **Cierre de dos fases:** protocolo que **garantiza la serialización** de cualquier ejecución. **Ninguna transacción puede hacer una operación de cierre una vez que ha liberado algún ítem** que había cerrado. (Cátedra)

Así, la vida de cada transacción tiene **dos fases**:

1. **Crecimiento** (adquisición): los cierres van aumentando sin liberarse ninguno.
2. **Reducción** (liberación): los cierres se van liberando sin pedir ninguno nuevo.

```text
cantidad de
cierres
   │            punto de cierre (lock point)
   │              ╭──────╮
   │            ╭─╯      ╰──╮
   │         ╭──╯           ╰──╮
   │      ╭──╯                 ╰──╮
   │   ╭──╯                       ╰──╮
   └───┴─── CRECIMIENTO ──┴── REDUCCIÓN ─┴────► tiempo
```

**¿Por qué garantiza la serializabilidad?** (Idea de la prueba.) Se ordenan las transacciones por su **punto de cierre**, el momento en que tienen todos sus cierres. Si hay un arco Ti → Tj en el grafo de precedencia, Tj tuvo que esperar a que Ti **liberara** un ítem. Como Ti ya estaba liberando, ya había pasado su punto de cierre, así que el punto de Ti es anterior al de Tj. Un ciclo exigiría que el punto de cierre de una transacción fuera anterior a sí mismo: imposible. Por lo tanto **no hay ciclos**.

### Variantes que usan los motores reales

| Variante | Regla adicional | Ventaja |
|---|---|---|
| **2PL básico** | La de arriba | Garantiza la serializabilidad |
| **2PL estricto** | Los cierres **exclusivos (X)** se mantienen **hasta el commit o abort** | Evita lecturas sucias y abortos en cascada (planificaciones estrictas) |
| **2PL riguroso** | **Todos** los cierres se mantienen hasta el commit o abort | Más simple: el orden serial equivalente es el orden de los commits |

InnoDB usa una forma de **2PL estricto**, combinada con MVCC para las lecturas comunes.

> **El 2PL NO evita los deadlocks.** "Resolver la concurrencia por el método de dos fases puede derivar en un deadlock" es **verdadero**: el 2PL hace esperar a las transacciones, y dos que se esperan mutuamente quedan bloqueadas. El preguntero que circula da esta afirmación como falsa: **está mal**. Que el tema siguiente en la clase de la cátedra sea justamente "Bloqueos (*deadlocks*)" lo confirma.

---

## 15.7 Bloqueos mutuos (*deadlocks*)

> Se producen cuando dos o más transacciones **se bloquean mutuamente** para continuar con sus ejecuciones. (Cátedra.) También se les dice abrazo mortal o interbloqueo.

```text
T1: X(A)                X(B)  ← espera a T2
T2:        X(B)   X(A)        ← espera a T1     ⇒ ninguna puede seguir
```

### Técnica 1: detección (grafo de espera)

> Se crea un **grafo de espera** (*wait-for graph*): los **nodos** son transacciones, y hay un **arco de Ti a Tj si Ti espera que Tj libere un cierre**. Periódicamente se controla si hay **ciclos** en el grafo. (Cátedra)

Si hay un ciclo, se elige una **víctima** (por ejemplo, la que hizo menos trabajo), se la aborta y se liberan sus cierres.

**Ejemplo de la cátedra** (en el orden temporal de la diapositiva):

```text
T1: RL(A), R(A),               RL(B)
T2:              WL(B), W(B),               WL(C)
T3:                           RL(C), R(C),         WL(A)
T4:                                                       WL(B)
```

| Pedido | ¿Se concede? | Arco |
|---|---|---|
| T1 RL(A) | Sí | |
| T2 WL(B) | Sí | |
| T1 RL(B) | No: T2 tiene WL(B) | **T1 → T2** |
| T3 RL(C) | Sí | |
| T2 WL(C) | No: T3 tiene RL(C) | **T2 → T3** |
| T3 WL(A) | No: T1 tiene RL(A) | **T3 → T1** |
| T4 WL(B) | No: T2 tiene WL(B) | **T4 → T2** |

```mermaid
flowchart LR
    T1(("T1")) --> T2(("T2"))
    T2 --> T3(("T3"))
    T3 --> T1
    T4(("T4")) --> T2
```

Hay un **ciclo T1 → T2 → T3 → T1: deadlock**. T4 espera, pero no forma parte del ciclo: cuando se aborte una víctima del ciclo, eventualmente avanza.

### Técnica 2: prevención con *timestamps*

> Se asignan **prioridades basadas en timestamps**: más vieja = mayor prioridad. Suponiendo que **Ti quiere un cierre que Tj mantiene**, hay dos políticas. (Cátedra)

| Política (cátedra) | Si Ti tiene **mayor** prioridad (es más vieja) | Si Ti tiene **menor** prioridad (es más nueva) |
|---|---|---|
| **Espera-muere** (*wait-die*) | Ti **espera** | Ti **aborta** ("muere") |
| **Mata-espera** (*wound-wait*) | **Tj aborta** (Ti la "hiere") | Ti **espera** |

- En ambas, las esperas van siempre en **una sola dirección** de prioridad, así que **no pueden formarse ciclos**.
- **Las transacciones que recomienzan mantienen su timestamp** original (cátedra). Con el tiempo se vuelven las más viejas y terminan pasando: se evita la **inanición** (*starvation*).
- Desventaja: abortan transacciones que quizás nunca iban a formar un deadlock.

### Técnica 3: *timeout*

Si una transacción espera más de cierto tiempo, se aborta. Es simple, pero puede abortar sin necesidad o tardar en detectar. InnoDB combina detección (aborta la transacción "más chica" del ciclo, con error 1213) con `innodb_lock_wait_timeout` (50 segundos por defecto, error 1205).

---

## 15.8 Granularidad y fantasmas

- **Granularidad del cierre:** se puede cerrar una fila, una página, una tabla o toda la base. Un cierre más fino da más concurrencia pero más sobrecarga. Los cierres de **intención** (IS, IX) permiten combinar niveles: una transacción que va a cerrar filas marca primero la tabla con IX, y así otra que quiere cerrar la tabla entera se entera sin revisar todas las filas.
- **Fantasmas:** para evitarlos hay que cerrar **condiciones** (cierres de predicado) o **rangos del índice**. InnoDB usa ***gap locks*** y ***next-key locks***: cierra la fila y el "hueco" anterior en el índice, para que nadie inserte en el rango leído.

---

## 15.9 Otros enfoques (mención)

| Enfoque | Idea |
|---|---|
| **Ordenamiento por timestamps** | Cada ítem guarda el timestamp de la última lectura y escritura. Una operación que llegue "tarde" respecto del orden de los timestamps aborta. No hay esperas, así que no hay deadlocks. |
| **Optimista** (validación) | Se ejecuta sin cierres y, al confirmar, se valida que no hubo conflictos. Si los hubo, se aborta. Es bueno cuando los conflictos son raros. |
| **MVCC** (control multiversión) | Cada escritura crea una **versión nueva**. Los lectores leen una **instantánea** consistente (*snapshot*) sin bloquear ni ser bloqueados. Lo usan InnoDB (con los undo logs), PostgreSQL y Oracle. |

---

## 15.10 Niveles de aislamiento en SQL

Garantizar la serializabilidad completa tiene un costo. SQL permite **relajarla** a cambio de rendimiento:

| Nivel | Lectura sucia | Lectura no repetible | Fantasma |
|---|---|---|---|
| `READ UNCOMMITTED` | Posible | Posible | Posible |
| `READ COMMITTED` | **No** | Posible | Posible |
| `REPEATABLE READ` (**default en InnoDB**) | No | **No** | Posible según el estándar; InnoDB la evita en la mayoría de los casos |
| `SERIALIZABLE` | No | No | **No** |

```sql
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;
SELECT @@transaction_isolation;
```

### Cómo lo hace InnoDB

- **Lecturas consistentes** (un `SELECT` común): no toman cierres. Leen una **instantánea** (MVCC). En `REPEATABLE READ` la instantánea se toma en la primera lectura de la transacción, y todas las lecturas siguientes ven lo mismo.
- **Lecturas con cierre:** para leer **y después escribir** según lo leído.

```sql
SELECT ... FOR SHARE;     -- cierre S sobre las filas leídas (antes, LOCK IN SHARE MODE)
SELECT ... FOR UPDATE;    -- cierre X: nadie más puede modificarlas ni cerrarlas
```

- `UPDATE` y `DELETE` toman cierres X sobre las filas (y los huecos) que tocan, y los mantienen **hasta el commit** (2PL estricto).

### Ejemplo: evitar la actualización perdida en MySQL

```sql
-- Sesión 1                                  -- Sesión 2
START TRANSACTION;                           START TRANSACTION;
SELECT saldo FROM cuenta
 WHERE id = 'A' FOR UPDATE;   -- 100, X(A)
                                             SELECT saldo FROM cuenta
                                              WHERE id = 'A' FOR UPDATE;  -- ESPERA
UPDATE cuenta SET saldo = 90
 WHERE id = 'A';
COMMIT;                       -- libera X(A)
                                             -- ahora lee 90
                                             UPDATE cuenta SET saldo = 140 WHERE id = 'A';
                                             COMMIT;   -- resultado: 140 ✓
```

Sin `FOR UPDATE`, ambas leerían 100 (instantánea) y la sesión 2 escribiría 150: actualización perdida. Otra solución es hacer la operación atómica en una sola sentencia: `UPDATE cuenta SET saldo = saldo + 50 WHERE id = 'A'`.

---

## Trampas frecuentes (V/F)

| Afirmación | V/F |
|---|---|
| La concurrencia se produce cada vez que dos usuarios acceden simultáneamente a la base. | **F** (a un mismo dato) |
| Si dos transacciones acceden al mismo ítem al mismo tiempo, son concurrentes. | **V** |
| Serializable significa que las transacciones se ejecutan una tras otra, sin entrelazarse. | **F** |
| Una ejecución concurrente es serializable si produce el mismo resultado (estado) que una serial. | **V** |
| Una ejecución serializada entrelazada da el mismo resultado que si se ejecutaran de manera no entrelazada. | **V** |
| Toda ejecución de transacciones puede ser serializada. | **F** |
| La correctitud exige ejecutar las transacciones siempre en serie. | **F** |
| Hay conflicto si una transacción pide un cierre que otra tiene y uno de los dos es de escritura. | **V** |
| Un conflicto se produce siempre que una transacción quiere un dato que otra tiene cerrado. | **F** (lectura con lectura no es conflicto) |
| No hay conflicto si una quiere escritura y otra tiene un cierre de lectura. | **F** |
| Hay conflicto si una quiere lectura y otra tiene un cierre de escritura. | **V** |
| Los locks se usan para lograr la serialización de transacciones concurrentes. | **V** |
| El cierre de dos fases garantiza la serialización. | **V** |
| El método de dos fases puede producir deadlocks. | **V** |
| El manejo de la concurrencia no debe permitir que una transacción acceda a datos cerrados (en conflicto) por otra hasta que se liberen. | **V** |

---

## Autoevaluación

<details>
<summary>1. ¿Es serializable S = R1(A), R2(A), W1(A), W2(A)? Justificá con el grafo.</summary>

R1(A) antes que W2(A): T1 → T2. R2(A) antes que W1(A): T2 → T1. Hay un ciclo, así que **no** es serializable. Es la actualización perdida.
</details>

<details>
<summary>2. ¿Es serializable S = R1(A), W1(A), R2(A), W2(A), R1(B), W1(B), R2(B), W2(B)?</summary>

Sobre A: T1 → T2. Sobre B: T1 → T2. No hay ciclo: es serializable y equivale a T1 seguida de T2.
</details>

<details>
<summary>3. Con espera-muere, T5 (timestamp 5) pide un cierre que tiene T9 (timestamp 9). ¿Qué pasa? ¿Y con mata-espera?</summary>

Timestamp menor = más vieja = mayor prioridad, así que T5 tiene mayor prioridad. **Espera-muere:** T5 espera. **Mata-espera:** T9 aborta y T5 toma el cierre.
</details>

<details>
<summary>4. ¿Por qué el 2PL estricto evita los abortos en cascada y el básico no?</summary>

En el básico, una transacción puede liberar un cierre X (en su fase de reducción) antes de confirmar. Otra lee ese valor y, si la primera aborta, la segunda leyó un dato sucio y hay que abortarla también. En el estricto, los X se liberan recién al confirmar, así que nadie lee datos no confirmados.
</details>

<details>
<summary>5. Explicá con tus palabras el cierre de dos fases y por qué funciona (pregunta de desarrollo del parcial).</summary>

Cada transacción, antes de leer o escribir un ítem, pide un cierre (de lectura o de escritura). El protocolo impone que una vez que la transacción liberó **algún** cierre, ya no puede pedir **ninguno** nuevo. Así su vida tiene una fase de crecimiento y otra de reducción. Funciona porque, si ordenamos las transacciones según el momento en que tienen todos sus cierres (punto de cierre), cada conflicto respeta ese orden. La ejecución equivale entonces a la serial en ese orden: es serializable. **No** evita los deadlocks, que se resuelven por detección (grafo de espera) o prevención (espera-muere, mata-espera).
</details>

---

# Unidad 16 · Documentación de bases de datos

> **Clases de la cátedra:** "Documentación" (Lic. Martín Bustos Menas) y "Documentación" de Sistemas de Gestión de Bases de Datos No Relacionales (Ing. Danilo Páez).
> **Material:** `Bibliografia/02 - Documentacion/`, con las plantillas del documento de diseño (completa y para el ejercicio).

**Objetivos de la unidad**

- Entender por qué una base de datos debe documentarse y para quién.
- Saber qué incluir: supuestos de diseño, DER y diccionario de datos.
- Producir un diccionario de datos con el formato de la cátedra, incluso generándolo desde el propio motor.
- Conocer la estructura de la plantilla del documento de diseño.

---

## 16.1 Dónde estamos

Hasta ahora el recorrido fue: **Problema** (el enunciado) → **Modelo lógico** (DER y tablas normalizadas) → **Modelo físico** (DDL en MySQL). La documentación es lo que permite que **otra persona** entienda ese recorrido sin haber estado presente.

---

## 16.2 ¿Por qué documentar?

**¿Para quién?** Para todos los que trabajan con la base: **DBA**, **desarrolladores**, **ingenieros**, **QA** (testers) y **terceros** (otros equipos, auditores, proveedores, el que hereda el sistema).

**Porque los nombres no se explican solos.** Ejemplos reales de la cátedra:

| Nombre del campo | ¿Qué es? |
|---|---|
| `ICR_COMPOSICION_TR` | Datos de la composición de la tierra rural de la parcela |
| `CPB_SP_CUB` | Superficie cubierta propia del bloque constructivo (en m²) |

Sin documentación, nadie adivinaría el significado ni la unidad de medida.

**Porque las bases crecen:** puede haber tablas con una gran cantidad de campos, bases con una gran cantidad de tablas, y bases muy complejas (cientos de FK, procedimientos y triggers).

---

## 16.3 ¿Qué documentar?

- **Supuestos de diseño:** las decisiones semánticas que no surgen del enunciado (unidad 3).
- **Tablas, relaciones, atributos y dominios.**
- **Diagrama entidad-relación.**
- Además: **índices**, **procedimientos** (y funciones y triggers), **restricciones** (*constraints*).

> Los metadatos asociados a todos estos elementos se describen en un **diccionario de datos**. (Cátedra)

---

## 16.4 ¿Cómo documentar? El documento de diseño

Lo mínimo que pide la cátedra:

```text
1 - Modelo de datos
    1.1 - Supuestos de diseño
    1.2 - Diagrama entidad-relación
    1.3 - Diccionario de datos
```

### 1.1 Supuestos de diseño

Una lista numerada de afirmaciones que justifican el modelo. Por ejemplo, para el centro de investigación del primer parcial:

- S1. Un investigador junior siempre tiene asignado un único investigador senior como mentor.
- S2. No se almacenan datos históricos del cargo (junior o senior) de cada investigador.
- S3. Cada escritorio se asigna a un único investigador a la vez (1:1).
- S4. Un investigador puede participar en varios proyectos a lo largo del tiempo; se guarda la fecha de unión y de desvinculación.

Los supuestos son lo que la corrección mira para decidir si una cardinalidad "discutible" está bien o mal. **Un supuesto que contradice el enunciado está mal; uno que lo completa está bien.**

### 1.2 Diagrama entidad-relación

Con la notación de la unidad 3. Herramientas sugeridas: draw.io (diagrams.net), Lucidchart, SmartDraw, dibujos de Google, LibreOffice Draw, MS Visio. Para diagramas físicos (tablas con PK y FK): MySQL Workbench (*Reverse Engineer*), dbdiagram.io, SqlDBM, QuickDBD.

### 1.3 Diccionario de datos

Formato de la cátedra, en tres niveles:

**a) Resumen de la base**

Base de datos: EMPLEADOS

| Tabla | Columnas | Índices | Claves foráneas | Descripción |
|---|---|---|---|---|
| EMPLEADO | 6 | 1 | 0 | Contiene los datos de los empleados que trabajan en la organización. |
| DEPARTAMENTO | 2 | 2 | 0 | Contiene los departamentos de la organización. |
| DEPT_EMPL | 4 | 3 | 2 | Registra, para cada empleado, el o los departamentos en que trabajó, con la fecha de inicio y de fin. |

**b) Detalle de cada tabla**

Tabla: **EMPLEADO**. Clave primaria: EMP_NO.

| Atributo | Tipo de datos | Permite NULL | Valores posibles | Descripción |
|---|---|---|---|---|
| EMP_NO | INT(11) | NO | — | Clave secuencial y creciente que identifica al empleado. |
| FECHA_NAC | DATE | NO | — | Fecha de nacimiento del empleado. |
| NOMBRE | VARCHAR(14) | NO | — | Nombre del empleado. |
| APELLIDO | VARCHAR(16) | NO | — | Apellido del empleado. |
| SEXO | ENUM('M','F') | NO | 'M', 'F' | Sexo del empleado. M = Masculino, F = Femenino. |
| FECHA_ALTA | DATE | NO | — | Fecha de alta del empleado en la organización. |

Tabla: **DEPT_EMPL**

| Atributo | Tipo de datos | Permite NULL | Valores posibles | Descripción |
|---|---|---|---|---|
| EMP_NO | INT(11) | NO | — | Identificador del empleado. |
| DEPT_NO | CHAR(4) | NO | — | Identificador del departamento. |
| FECHA_DESDE | DATE | NO | — | Fecha de inicio en el departamento. |
| FECHA_HASTA | DATE | SÍ | — | Fecha de fin en el departamento. NULL para el departamento actual. |

**c) Relaciones (claves foráneas)**

Tabla: **DEPT_EMPL**

| Nombre FK | Campo foráneo | Campo primario | Cardinalidad | Descripción |
|---|---|---|---|---|
| EMP_NO_FK_1 | DEPT_EMPL.EMP_NO | EMPLEADO.EMP_NO | 1 a 1 o más | Un empleado puede haber trabajado en uno o más departamentos. |
| DEPT_NO_FK_2 | DEPT_EMPL.DEPT_NO | DEPARTAMENTO.DEPT_NO | 1 a 0 o más | En un departamento pueden haber trabajado cero o más empleados. |

Se completa con los **índices** (nombre, columnas, único o no, tipo), los **procedimientos y triggers** (nombre, parámetros, qué hacen, qué tablas tocan) y las **restricciones** (CHECK, reglas de negocio).

---

## 16.5 Generar el diccionario desde el motor

Si el DDL usa `COMMENT` en tablas y columnas (unidad 7), el diccionario se puede **generar** desde `information_schema`, en lugar de escribirlo a mano. Además, así queda **siempre actualizado**.

```sql
-- a) Resumen de la base
SELECT t.table_name                                   AS Tabla,
       (SELECT COUNT(*) FROM information_schema.columns c
         WHERE c.table_schema = t.table_schema AND c.table_name = t.table_name)    AS Columnas,
       (SELECT COUNT(DISTINCT s.index_name) FROM information_schema.statistics s
         WHERE s.table_schema = t.table_schema AND s.table_name = t.table_name)    AS Indices,
       (SELECT COUNT(*) FROM information_schema.referential_constraints r
         WHERE r.constraint_schema = t.table_schema AND r.table_name = t.table_name) AS ClavesForaneas,
       t.table_comment                                AS Descripcion
FROM information_schema.tables t
WHERE t.table_schema = 'sakila' AND t.table_type = 'BASE TABLE'
ORDER BY t.table_name;

-- b) Detalle de una tabla
SELECT column_name                          AS Atributo,
       column_type                          AS TipoDeDatos,
       IF(is_nullable = 'YES', 'SÍ', 'NO')  AS PermiteNULL,
       IF(data_type IN ('enum', 'set'),
          SUBSTRING(column_type, LOCATE('(', column_type)), '-') AS ValoresPosibles,
       column_comment                       AS Descripcion
FROM information_schema.columns
WHERE table_schema = 'sakila' AND table_name = 'film'
ORDER BY ordinal_position;

-- c) Claves foráneas
SELECT k.constraint_name                                        AS NombreFK,
       CONCAT(k.table_name, '.', k.column_name)                 AS CampoForaneo,
       CONCAT(k.referenced_table_name, '.', k.referenced_column_name) AS CampoPrimario,
       r.update_rule, r.delete_rule
FROM information_schema.key_column_usage k
JOIN information_schema.referential_constraints r
  ON r.constraint_schema = k.constraint_schema AND r.constraint_name = k.constraint_name
WHERE k.table_schema = 'sakila' AND k.referenced_table_name IS NOT NULL
ORDER BY k.table_name;
```

Herramientas que generan documentación automáticamente: **SchemaSpy** (código abierto, genera HTML con diagramas), **dbForge Documenter**, y el *Model Report* de MySQL Workbench.

---

## 16.6 La plantilla completa del documento de diseño

`Plantilla documento de diseno - Completo.docx` (basada en una plantilla del gobierno de EE. UU., traducida) tiene esta estructura:

| Sección | Qué va |
|---|---|
| 1. Introducción | Identificación del sistema: nombre, siglas, propósito del documento. |
| 2. Visión de conjunto | Contexto del sistema, organización del diseño, dependencias con otros sistemas; si reemplaza a una base existente. |
| 3. Suposiciones / Restricciones / Riesgos | 3.1 Supuestos (software, hardware, datos). 3.2 Restricciones que impactan en el diseño. 3.3 Riesgos y cómo mitigarlos. |
| 4. Decisiones de diseño | 4.1 Factores clave (requisitos funcionales y no funcionales). 4.2 Diseño funcional: cómo se comporta la base desde el punto de vista del usuario. 4.3 **Elección del SGBD** (nombre, versión, por qué). 4.4 Seguridad y privacidad (clasificación de los datos, permisos). 4.5 Rendimiento y mantenimiento (distribución, concurrencia, niveles de servicio, backup y restauración, reorganización, purga y archivo). |
| 5. Diseño detallado | 5.1 Objetos de datos y estructuras resultantes: **acá van el DER y el diccionario de datos**. 5.2 Archivos del sistema de gestión. |
| 6. Administración y monitoreo | Roles y responsabilidades, configuración, software de soporte, seguridad, monitoreo del rendimiento, transferencia y formatos de datos, **copias de seguridad y recuperación**. |
| Apéndices | Registro de cambios, acrónimos, glosario, documentos referenciados, aprobaciones. |

La versión **"Ejercicio"** es una forma reducida para el práctico. Lo central siempre es: supuestos, DER y diccionario.

---

## 16.7 Documentar bases NoSQL (Páez)

En una base documental no hay un esquema fijo en el motor, así que **la documentación es todavía más importante**: es el único lugar donde está escrito qué forma tienen los documentos. Hay que documentar:

- Cada **colección**: qué representa y los campos de sus documentos, con tipos, obligatoriedad y ejemplos.
- **Qué se embebe y qué se referencia**, y por qué (unidad 17): los **patrones de acceso** de la aplicación que justifican el diseño.
- Los índices de cada colección.

Además, se puede **imponer un esquema** desde la aplicación o desde el motor. El "bonus track" de Páez usa la biblioteca `simpl-schema` de JavaScript:

```javascript
import SimpleSchema from "simpl-schema";

const schema = new SimpleSchema({
  name:       { type: String, max: 40 },
  age:        { type: SimpleSchema.Integer, optional: true },
  registered: { type: Boolean, defaultValue: false },
});

User.attachSchema(schema);   // valida cada documento antes de guardarlo
```

Desde el motor, MongoDB permite **validación con JSON Schema** (`$jsonSchema`, unidad 17). Por eso "no se pueden usar schemas en MongoDB" es **falso**.

---

## 16.8 Buenas prácticas

- **Convención de nombres** consistente: singular o plural (pero siempre igual), `snake_case`, prefijos para las restricciones (`pk_`, `fk_tabla_ref`, `uq_`, `chk_`, `idx_`). Nombres que se expliquen solos (`fecha_alta`, no `fa`).
- **Comentarios en el DDL** (`COMMENT`), para que la documentación viva junto al esquema.
- **Versionar el esquema:** guardar los scripts DDL en un repositorio (como este) y aplicar los cambios con **migraciones** numeradas (`V001__crear_tablas.sql`, `V002__agregar_indice.sql`), con herramientas como Flyway o Liquibase.
- **Registro de cambios:** qué cambió, cuándo, quién y por qué (el apéndice B de la plantilla).
- Mantener la documentación **actualizada**: la documentación desactualizada es peor que ninguna, porque engaña.

---

## Autoevaluación

<details>
<summary>1. ¿Qué tres elementos componen como mínimo el modelo de datos documentado?</summary>

Supuestos de diseño, diagrama entidad-relación y diccionario de datos.
</details>

<details>
<summary>2. ¿Qué columnas tiene el detalle de una tabla en el diccionario de la cátedra?</summary>

Atributo, tipo de datos, permite NULL, valores posibles y descripción. Además se indica la clave primaria y, aparte, las relaciones (FK) con su cardinalidad.
</details>

<details>
<summary>3. ¿Por qué conviene generar el diccionario desde `information_schema`?</summary>

Porque así refleja exactamente el esquema real: no se desactualiza ni tiene errores de transcripción. Para que las descripciones salgan completas, hay que cargar `COMMENT` en las tablas y columnas.
</details>

---

# Unidad 17 · Bases de datos NoSQL y MongoDB

> **Clases de la cátedra:** "Diseño no relacional orientado a documentos" y "Consultas MongoDB" (Algorry); "MongoDB" (CRUD) y "Prácticos en MongoDB" (Páez).
> **Lecturas:** Sadalage y Fowler, *NoSQL Distilled* · Bradshaw, Brazil y Chodorow, *MongoDB: The Definitive Guide* · Kleppmann, caps. 2, 5 y 6 · **MongoDB Manual** (<https://www.mongodb.com/docs/manual/>), en especial "Data Modeling" y "Aggregation Pipeline".

**Objetivos de la unidad**

- Entender por qué surgió NoSQL y qué compromisos implica (CAP, BASE).
- Diseñar colecciones de documentos decidiendo qué **embeber** y qué **referenciar**.
- Escribir consultas CRUD y *pipelines* de agregación en MongoDB.
- Comparar el enfoque documental con el relacional.

---

## 17.1 ¿Por qué NoSQL?

A partir de los 2000, las aplicaciones web (Google, Amazon, Facebook) chocaron con límites del modelo relacional clásico:

- **Escala:** millones de usuarios y terabytes de datos. Un servidor más grande (**escalado vertical**) tiene un techo y es caro. Hace falta repartir los datos en **muchos servidores baratos** (**escalado horizontal**), y los joins y las transacciones entre servidores son difíciles.
- **Esquemas cambiantes:** las aplicaciones evolucionan rápido. Un `ALTER TABLE` sobre una tabla gigante es costoso.
- **Desajuste de impedancia:** los objetos de la aplicación (un pedido con sus renglones) se "desarman" en varias tablas y se vuelven a armar con joins.

"NoSQL" (*not only SQL*) agrupa motores que **resignan algo** (joins, esquema fijo, consistencia fuerte inmediata) a cambio de **escalabilidad, flexibilidad y rendimiento**.

### Dos técnicas para distribuir datos

- **Replicación:** copias de los mismos datos en varios nodos. Mejora la disponibilidad y la capacidad de lectura.
- **Particionamiento** (*sharding*): cada nodo guarda **una parte** de los datos, según una clave de partición. Mejora la capacidad de escritura y el volumen.

### El teorema CAP

En un sistema distribuido, ante una **partición de red** (dos grupos de nodos que no se pueden comunicar), hay que elegir entre:

- **C**onsistencia: todos ven el mismo dato, el más reciente.
- **A**vailability (disponibilidad): todos los pedidos reciben respuesta.

No se pueden tener las dos mientras dure la partición (la **P**). Los sistemas CP prefieren rechazar operaciones (por ejemplo, MongoDB con escrituras en el primario); los AP prefieren responder con datos quizás viejos (Cassandra, DynamoDB).

### ACID vs. BASE

| ACID (relacional) | BASE (muchos NoSQL) |
|---|---|
| Atomicidad, consistencia, aislamiento, durabilidad | ***Basically Available***: siempre responde |
| Consistencia **fuerte** e inmediata | ***Soft state***: el estado puede cambiar sin entradas nuevas, mientras se propaga |
| | ***Eventually consistent***: si no hay escrituras nuevas, **eventualmente** todas las réplicas coinciden |

> No es blanco o negro: **MongoDB admite transacciones ACID** (multi-documento desde la versión 4.0), y muchos relacionales se distribuyen.

### Los cuatro tipos (unidad 1)

| Tipo | Unidad de datos | Ejemplos | Ideal para |
|---|---|---|---|
| Clave-valor | Par clave → valor opaco | Redis, DynamoDB | Caché, sesiones, contadores |
| Columnar (*wide-column*) | Fila con familias de columnas variables | Cassandra, HBase | Escrituras masivas, series de tiempo |
| **Documental** | Documento JSON/BSON | **MongoDB**, Couchbase | Objetos de aplicación, catálogos, contenido |
| Grafos | Nodos y aristas | Neo4j | Relaciones complejas, recomendaciones |

Los tres primeros son **orientados a agregados** (Sadalage y Fowler): guardan juntos los datos que se usan juntos (el pedido con sus renglones), en una unidad que se lee y se escribe de una vez y que se puede distribuir entera a un nodo.

---

## 17.2 El modelo de MongoDB

> **BD orientada a documentos:** los datos se almacenan en **colecciones de documentos** que guardan información sobre objetos de una misma entidad o clase. Los documentos se graban en JSON (internamente en **BSON**, JSON binario). Los documentos se pueden **embeber** unos dentro de otros, formando una estructura de tipo **jerárquico**. (Cátedra)

```json
{
  "_id": 123456789,
  "title": "MongoDB: The Definitive Guide",
  "author": ["Kristina Chodorow", "Mike Dirolf"],
  "published_date": ISODate("2010-09-24"),
  "pages": 216,
  "language": "English"
}
```

| Relacional | MongoDB |
|---|---|
| Base de datos | Base de datos |
| Tabla | **Colección** |
| Fila | **Documento** |
| Columna | **Campo** |
| PK | Campo **`_id`** (obligatorio y único; si no se da, se genera un `ObjectId`) |
| Join | **Embeber**, o `$lookup` |
| FK | Referencia manual (guardar el `_id` de otro documento). **Sin integridad referencial** |
| Esquema fijo (DDL) | Esquema **flexible**: cada documento puede tener campos distintos (opcionalmente validado) |

- **BSON** agrega tipos que JSON no tiene: `ObjectId` (12 bytes: timestamp + aleatorio + contador), `ISODate`, `NumberDecimal`, `NumberLong`, binarios.
- Un documento puede pesar como máximo **16 MB**.
- Los campos pueden ser **arreglos** y **subdocumentos**, anidados a cualquier profundidad.

---

## 17.3 Diseño de esquemas documentales

### Objetivos de diseño (cátedra)

- Almacenar los datos.
- Proveer la **mejor performance**.
- Requerir un monto razonable de hardware.
- **No se incluye** controlar la integridad referencial de los datos.

### Diseño relacional vs. NoSQL (cátedra)

| Relacional | NoSQL |
|---|---|
| Diseño orientado a modelar el **dominio del problema** | Diseño orientado a la **aplicación** |
| Foco en el **control de la integridad** | Foco en la **performance** |
| Primero el modelo, después las consultas | **Primero las consultas** (patrones de acceso), después el modelo |
| Normalizado | Desnormalizado a propósito |

### Embeber vs. referenciar

**Embeber:** los datos relacionados van **dentro** del documento.

```json
{
  "first_name": "Paul", "surname": "Miller", "city": "London",
  "rentedBooks": [
    { "title": "The Gap", "year": 2020,
      "rentalDate": ISODate("2023-03-24"), "returnDate": ISODate("2023-03-30"), "rentalCost": 35 }
  ]
}
```

| Ventajas de embeber | Desventajas |
|---|---|
| Se recupera toda la información relevante **en una sola operación** | **Repetición** de datos: el título del libro se copia en cada socio que lo alquiló |
| **Evita los joins** y los accesos múltiples a la base | Documentos **grandes** (límite de 16 MB) |
| Se inserta información nueva en una sola operación, **evitando transacciones** (la escritura de un documento es atómica) | Actualizar un dato repetido obliga a tocar muchos documentos |

**Referenciar:** se guarda el `_id` del otro documento.

```json
// colección books
{ "_id": 123456789, "title": "The Gap", "year": 2020 }
{ "_id": 342454500, "title": "The Black Rose", "year": 2019 }

// colección people
{ "first_name": "Paul", "surname": "Miller", "rentedBooks": [123456789, 342454500] }
```

| Ventajas de referenciar | Desventajas |
|---|---|
| Documentos más pequeños | Se necesita **más de una consulta** para recuperar los datos, o usar `$lookup`, con impacto en la performance |
| Menor duplicación de datos | |

### ¿Qué embeber en qué?

Depende de **cómo se usa**. ¿Los alquileres se embeben en el libro (lista de socios que lo alquilaron) o en el socio (lista de libros que alquiló)? Si la pantalla principal es "mi perfil con mis alquileres", conviene embeberlos en el socio. Si es "ficha del libro con su historial", en el libro.

### Patrones según la cardinalidad

```mermaid
flowchart TB
    Q{"¿Cuántos hijos por padre?"} -->|"pocos (decenas)"| E["Uno a pocos: EMBEBER los hijos en el padre"]
    Q -->|"muchos (cientos o miles)"| R1{"¿Los hijos se acceden por separado?"}
    R1 -->|"sí"| A["Uno a muchos: ARREGLO de referencias en el padre"]
    R1 -->|"no"| E2["Considerar embeber (cuidando el tamaño)"]
    Q -->|"muchísimos (sin límite)"| P["Uno a muchísimos: REFERENCIA AL PADRE en cada hijo"]
    Q -->|"N:M"| M["Arreglos de referencias en uno o ambos lados"]
```

**Uno a pocos: embeber.** Las direcciones de una persona:

```json
{ "_id": ObjectId("AAA"), "name": "Joe Karlsson",
  "addresses": [
    { "street": "123 Sesame St", "city": "Anytown", "cc": "USA" },
    { "street": "123 Avenue Q",  "city": "New York", "cc": "USA" }
  ] }
```

**Uno a muchos: arreglo de referencias en el padre.** Un producto con sus partes, cuando las partes se consultan por separado:

```json
// products
{ "name": "bycicle two wheels", "manufacturer": "Acme Corp", "catalog_number": "1234",
  "parts": [ObjectId("AAAA"), ObjectId("BBBB"), ObjectId("CCCC")] }
// parts
{ "_id": ObjectId("AAAA"), "partno": "123-aff-456", "name": "#4 grommet", "qty": 94, "cost": 0.94 }
```

**Uno a muchísimos: referencia al padre en cada hijo.** Los logs de un host (pueden ser millones):

```json
// hosts
{ "_id": ObjectId("AAAB"), "name": "goofy.example.com", "ipaddr": "127.66.66.66" }
// logs
{ "time": ISODate("2014-03-28T09:42:41.382Z"), "message": "cpu is on fire!", "host": ObjectId("AAAB") }
```

Se "invierte la referencia al estilo relacional, del hijo al padre" (cátedra): es exactamente una FK.

**Muchos a muchos: referencias cruzadas** (o de un solo lado, según la aplicación):

```json
// users
{ "_id": ObjectId("AAF1"), "name": "Kate Monster", "tasks": [ObjectId("ADF9"), ObjectId("AE02")] }
// tasks
{ "_id": ObjectId("ADF9"), "description": "Write blog post", "due_date": ISODate("2014-04-01"),
  "owners": [ObjectId("AAF1"), ObjectId("BB3G")] }
```

### Las cinco reglas de la cátedra

1. **Embeber es la mejor opción** siempre que no haya razones ineludibles para no embeber.
2. **Tener que acceder a los objetos de forma independiente** es una razón ineludible para no embeber.
3. **Evitar joins/lookups si se puede**, pero no temerles si mejoran el diseño.
4. **Los arreglos enormes no son bien manejados:** pueden provocar el desborde de los documentos (16 MB).
5. **El diseño de los esquemas estará supeditado al uso que se prevé por parte de la aplicación**, para hacerla más performante.

---

## 17.4 Instalación y herramientas (cátedra)

- **MongoDB Community Server**: en la clase, sobre Ubuntu 20.04. La consola es `mongosh`.
- **MongoDB Compass**: interfaz gráfica para explorar colecciones, ejecutar consultas y armar *pipelines*.
- **Importar un dump:** `mongorestore --db nombre carpeta_dump/`, o `mongoimport` para JSON y CSV.
- **MongoDB Atlas:** la nube de MongoDB. Los prácticos de Páez usan su base de ejemplo **`sample_mflix`** (películas, comentarios, usuarios, cines).

---

## 17.5 CRUD

### Crear

```javascript
db.Profes.insertOne({ nombre: "Juan Perez", profesion: ["ingeniero", "medico"] });

var profe1 = { nombre: "Aldo Algorry", edad: 40 };
var profe2 = { nombre: "Danilo Paez",  edad: 30 };
db.Profes.insertMany([profe1, profe2]);
```

Las diapositivas usan `db.Profes.insert(...)`, que es la forma vieja: está **obsoleta** y en `mongosh` se reemplaza por `insertOne` / `insertMany`. La colección se crea sola con el primer insert.

### Leer: `find(filtro, proyección)`

```javascript
db.Profes.findOne();                                 // el primero que encuentra
db.Profes.find({ edad: { $gt: 35 } });               // todos los que cumplen el filtro
db.Profes.find({ edad: { $gt: 35 } }, { nombre: 1, _id: 0 });   // solo el nombre
db.Profes.find().sort({ edad: -1 }).skip(10).limit(5);         // ordenar, saltear, limitar
db.Profes.countDocuments({ edad: { $gt: 35 } });     // contar (count() está obsoleto)
```

**Operadores de consulta**

| Clase | Operadores | Ejemplo |
|---|---|---|
| Comparación | `$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte`, `$in`, `$nin` | `{ year: { $gte: 2000 } }` |
| Lógicos | `$and`, `$or`, `$not`, `$nor` | `{ $or: [ { runtime: { $lt: 10 } }, { countries: "USA" } ] }` |
| Elemento | `$exists`, `$type` | `{ awards: { $exists: true } }` |
| Evaluación | `$regex` (o `/patrón/`), `$expr` | `{ title: /^The/ }` |
| Arreglos | `$all`, `$elemMatch`, `$size` | `{ genres: { $all: ["Drama", "Comedy"] } }` |

- **Varias condiciones en el mismo objeto = AND implícito:** `{ year: 2000, countries: "USA" }`.
- **Igualdad sobre un arreglo:** `{ countries: "USA" }` encuentra los documentos cuyo arreglo `countries` **contiene** "USA".
- **Campos anidados:** se usa notación de punto entre comillas, `{ "imdb.rating": { $gt: 8 } }`.

### Prácticos de Páez sobre `sample_mflix`

Las cantidades son las de la versión del dataset de la clase; pueden variar.

```javascript
db.movies.countDocuments({})                                   // 23530 películas y series
db.movies.countDocuments({ year: 2000 })                       // 618
db.movies.countDocuments({ year: 2000, countries: "USA" })     // 347
db.movies.find({ year: { $gte: 2000 } }, { title: 1 })         // 13719 (solo el título)

// Películas de 2 horas o menos producidas en USA o Canadá: 10643
db.movies.find({ runtime: { $lte: 120 }, type: "movie", countries: { $in: ["USA", "Canada"] } })

// Rated R, de EE. UU., posteriores a 2000 (no incluido), de 100 minutos o más: 974
db.movies.find({ countries: "USA", rated: "R", year: { $gt: 2000 }, runtime: { $gte: 100 } })

// Películas francesas de drama o comedia, de 2 horas o menos, rated PG: 98
db.movies.find({ runtime: { $lte: 120 }, type: "movie", rated: "PG",
                 countries: "France", genres: { $in: ["Drama", "Comedy"] } })

db.movies.countDocuments({ countries: { $ne: "USA" } })                  // 23530 − 11846 = 11684
db.movies.countDocuments({ countries: { $nin: ["USA", "France"] } })     // 9044
db.movies.countDocuments({ $or: [ { runtime: { $lt: 10 } }, { countries: "USA" } ] })  // 11920 = 11846 + 74
db.movies.countDocuments({ $and: [ { runtime: { $lt: 10 } }, { countries: "USA" } ] }) // 77
db.movies.countDocuments({ title: /^The/ })                    // 4474 (títulos que empiezan con "The")
db.movies.countDocuments({ fullplot: /romantic?/ })            // 313 (romantic, romantically, romanti...)
```

> Observá la aritmética del `$or`: 11.846 con USA + 74 de menos de 10 minutos **que no son de USA** = 11.920. Es la unión de conjuntos sin contar dos veces la intersección (77).

### Actualizar

```javascript
// ¡Cuidado! En la API vieja, update sin operadores REEMPLAZA el documento completo.
db.Profes.update({ nombre: "Danilo Paez" }, { edad: 38 });
// "¿Qué pasó?" (Páez): el documento quedó como { _id: ..., edad: 38 }. ¡Se perdió el nombre!

// Correcto: modificar solo un campo con $set
db.Profes.updateOne({ nombre: "Julian Perez" }, { $set: { edad: 38 } });
db.Profes.updateMany({ edad: { $lt: 30 } }, { $set: { junior: true } });

// Reemplazo explícito (la API moderna lo separa)
db.Profes.replaceOne({ nombre: "Juan Perez" }, { nombre: "Juan Perez", edad: 50 });

// Upsert: actualiza si existe; si no, inserta
db.Profes.updateOne({ nombre: "Julian Perez" }, { $inc: { edad: 1 } }, { upsert: true });
```

| Modificador | Efecto |
|---|---|
| `$set` / `$unset` | Asigna un campo / lo elimina |
| `$inc` | Suma (o resta) un número |
| `$push` / `$pull` | Agrega / quita un elemento de un arreglo |
| `$addToSet` | Agrega a un arreglo si no está |
| `$rename` | Renombra un campo |

### Borrar

```javascript
db.Profes.deleteMany({ edad: 30 });   // los de 30 (antes: remove)
db.Profes.deleteOne({ nombre: "Juan Perez" });
db.Profes.deleteMany({});             // todos los documentos (la colección sigue existiendo)
db.Profes.drop();                     // elimina toda la colección
```

---

## 17.6 Equivalencias SQL ↔ MongoDB

| SQL | MongoDB |
|---|---|
| `SELECT * FROM movies WHERE year = 2000` | `db.movies.find({ year: 2000 })` |
| `SELECT title FROM movies WHERE year >= 2000` | `db.movies.find({ year: { $gte: 2000 } }, { title: 1, _id: 0 })` |
| `... WHERE a = 1 AND b > 2` | `{ a: 1, b: { $gt: 2 } }` |
| `... WHERE a = 1 OR b > 2` | `{ $or: [ { a: 1 }, { b: { $gt: 2 } } ] }` |
| `... WHERE c IN ('x', 'y')` | `{ c: { $in: ["x", "y"] } }` |
| `... WHERE title LIKE 'The%'` | `{ title: /^The/ }` |
| `ORDER BY year DESC LIMIT 10` | `.sort({ year: -1 }).limit(10)` |
| `SELECT COUNT(*) ...` | `countDocuments({...})` |
| `INSERT` | `insertOne` / `insertMany` |
| `UPDATE ... SET a = 1 WHERE ...` | `updateMany({...}, { $set: { a: 1 } })` |
| `DELETE FROM ... WHERE ...` | `deleteMany({...})` |
| `GROUP BY` + agregaciones | `aggregate([ { $group: ... } ])` |
| `JOIN` | `aggregate([ { $lookup: ... } ])` |

---

## 17.7 *Aggregation pipeline*

Una **agregación** es una secuencia de **etapas** (*stages*): los documentos entran a la primera, cada etapa los transforma, y lo que sale de una entra a la siguiente.

| Etapa | Hace | En SQL |
|---|---|---|
| `$match` | Filtra documentos | `WHERE` (o `HAVING`, si va después de `$group`) |
| `$project` / `$addFields` | Elige, renombra o calcula campos | Lista del `SELECT` |
| `$group` | Agrupa por `_id` y aplica acumuladores: `$sum`, `$avg`, `$min`, `$max`, `$push`, `$first` | `GROUP BY` |
| `$sort` | Ordena | `ORDER BY` |
| `$limit` / `$skip` | Recorta | `LIMIT` / `OFFSET` |
| `$unwind` | "Desarma" un arreglo: un documento por elemento | Similar a juntar con una tabla hija |
| `$lookup` | Trae documentos de otra colección | `LEFT OUTER JOIN` |
| `$count` | Cuenta | `COUNT(*)` |

### Ejemplo de Páez: pedidos de pizza

```javascript
db.orders.aggregate([
  // Etapa 1: filtrar los pedidos por rango de fechas
  { $match: { date: { $gte: new ISODate("2020-01-30"), $lt: new ISODate("2022-01-30") } } },
  // Etapa 2: agrupar por día y calcular
  { $group: {
      _id: { $dateToString: { format: "%Y-%m-%d", date: "$date" } },
      totalOrderValue:      { $sum: { $multiply: ["$price", "$quantity"] } },
      averageOrderQuantity: { $avg: "$quantity" }
  } },
  // Etapa 3: ordenar por valor total descendente
  { $sort: { totalOrderValue: -1 } }
]);
```

`"$campo"` (con `$`) significa "el valor del campo" dentro de una expresión.

Equivalente SQL:

```sql
SELECT DATE(date) AS dia, SUM(price * quantity) AS totalOrderValue, AVG(quantity) AS averageOrderQuantity
FROM orders
WHERE date >= '2020-01-30' AND date < '2022-01-30'
GROUP BY DATE(date)
ORDER BY totalOrderValue DESC;
```

### `$lookup` (el "join") de Páez

```javascript
// Cada película con sus comentarios (de la colección comments)
db.movies.aggregate([
  { $match: { num_mflix_comments: { $ne: 0 } } },        // filtrar ANTES: mucho más eficiente
  { $lookup: {
      from: "comments",           // colección a juntar
      localField: "_id",          // campo de movies
      foreignField: "movie_id",   // campo de comments
      as: "Comentarios"           // arreglo resultante
  } }
]);
```

Es un `LEFT OUTER JOIN`: las películas sin comentarios aparecen con `Comentarios: []`.

### Más ejemplos sobre `sample_mflix`

```javascript
// Cantidad de películas por género, top 5 (genres es un arreglo: hay que hacer $unwind)
db.movies.aggregate([
  { $unwind: "$genres" },
  { $group: { _id: "$genres", cantidad: { $sum: 1 } } },
  { $sort: { cantidad: -1 } },
  { $limit: 5 }
]);

// Rating IMDb promedio por década, solo películas con rating
db.movies.aggregate([
  { $match: { "imdb.rating": { $type: "number" } } },
  { $group: {
      _id: { $multiply: [ { $floor: { $divide: ["$year", 10] } }, 10 ] },
      promedio: { $avg: "$imdb.rating" },
      peliculas: { $sum: 1 }
  } },
  { $sort: { _id: 1 } }
]);
```

---

## 17.8 Índices en MongoDB

Son árboles B, como en los relacionales (unidad 12). Toda colección tiene un índice único sobre `_id`.

```javascript
db.movies.createIndex({ year: 1 });                         // simple, ascendente
db.movies.createIndex({ countries: 1, year: -1 });          // compuesto (regla del prefijo)
db.movies.createIndex({ genres: 1 });                       // multikey: indexa cada elemento del arreglo
db.movies.createIndex({ title: "text", plot: "text" });     // búsqueda de texto: { $text: { $search: "..." } }
db.users.createIndex({ email: 1 }, { unique: true });       // único
db.sessions.createIndex({ creado: 1 }, { expireAfterSeconds: 3600 });  // TTL: borra documentos viejos
db.movies.getIndexes();
db.movies.find({ year: 2000 }).explain("executionStats");   // COLLSCAN (mal) vs IXSCAN (usa el índice)
```

---

## 17.9 Esquemas, transacciones y distribución

### Validación de esquema

MongoDB **permite** imponer un esquema con JSON Schema:

```javascript
db.createCollection("profes", {
  validator: { $jsonSchema: {
      bsonType: "object",
      required: ["nombre", "edad"],
      properties: {
        nombre: { bsonType: "string", maxLength: 40 },
        edad:   { bsonType: "int", minimum: 18 }
      }
  } }
});
```

### Transacciones

- **Una escritura sobre un documento siempre es atómica**, incluidos sus subdocumentos. Por eso embeber "evita transacciones".
- **Transacciones multi-documento ACID:** desde la 4.0 en *replica sets* y desde la 4.2 en clústeres particionados.

```javascript
const s = db.getMongo().startSession();
s.startTransaction();
s.getDatabase("banco").cuentas.updateOne({ _id: "A" }, { $inc: { saldo: -100 } });
s.getDatabase("banco").cuentas.updateOne({ _id: "B" }, { $inc: { saldo:  100 } });
s.commitTransaction();     // o s.abortTransaction()
```

### Replicación y particionamiento

- **Replica set:** un nodo **primario** (recibe las escrituras) y varios **secundarios** que copian su log de operaciones (*oplog*). Si el primario cae, los demás **eligen** uno nuevo. Los parámetros *write concern* y *read concern* regulan cuántas réplicas deben confirmar una escritura y qué datos se pueden leer.
- **Sharding:** la colección se reparte entre varios *shards* según una **clave de partición** (*shard key*). La elección de la clave es crítica: debe distribuir bien la carga y coincidir con las consultas frecuentes.

---

## 17.10 ¿Relacional o documental?

| Conviene relacional | Conviene documental |
|---|---|
| Datos muy relacionados, con muchas consultas ad hoc y joins | Datos con forma de "agregado" (un objeto con sus partes) que se leen y escriben juntos |
| Integridad referencial y transacciones complejas críticas (bancos, stock) | Esquema cambiante o heterogéneo (catálogos con atributos distintos por producto) |
| Reportes y agregaciones flexibles | Gran escala horizontal, alto volumen de escrituras |
| El modelo del dominio es estable | Los patrones de acceso son conocidos y estables |

Muchos sistemas usan **ambos** (persistencia políglota): MySQL para pedidos y pagos, Redis para la caché, MongoDB para el catálogo.

---

## Trampas frecuentes (V/F)

| Afirmación | V/F |
|---|---|
| No se pueden usar schemas en MongoDB. | **F** (`$jsonSchema`, o validación desde la aplicación) |
| MongoDB admite transacciones ACID. | **V** (multi-documento desde la 4.0; un documento, siempre) |
| En MongoDB, con una relación 1:N con N muy grande, conviene modelarla como una colección separada. | **V** (uno a muchísimos: referencia al padre) |
| El diseño NoSQL se orienta a la integridad de los datos. | **F** (a la aplicación y la performance) |
| Embeber evita joins y permite insertar todo en una sola operación atómica. | **V** |
| `update(filtro, { campo: valor })` (sin `$set`, API vieja) modifica solo ese campo. | **F** (reemplaza el documento completo) |

---

## Autoevaluación

<details>
<summary>1. Diseñá en MongoDB un blog: entradas con muchos comentarios (cientos) y etiquetas (pocas). Los comentarios solo se muestran dentro de la entrada.</summary>

Etiquetas: embebidas como arreglo de strings (uno a pocos). Comentarios: si son cientos y solo se ven con la entrada, se pueden embeber, cuidando el límite de 16 MB. Si pueden crecer sin límite, o se paginan, conviene una colección `comments` con `post_id` (referencia al padre).
</details>

<details>
<summary>2. Escribí: películas de 2010 en adelante con rating IMDb mayor a 8, mostrando solo título y año, ordenadas por rating descendente.</summary>

```javascript
db.movies.find(
  { year: { $gte: 2010 }, "imdb.rating": { $gt: 8 } },
  { title: 1, year: 1, _id: 0 }
).sort({ "imdb.rating": -1 });
```
</details>

<details>
<summary>3. Pasá a pipeline: "cantidad de películas por país, solo países con más de 1000, de mayor a menor".</summary>

```javascript
db.movies.aggregate([
  { $unwind: "$countries" },
  { $group: { _id: "$countries", cantidad: { $sum: 1 } } },
  { $match: { cantidad: { $gt: 1000 } } },     // actúa como HAVING
  { $sort: { cantidad: -1 } }
]);
```
</details>

<details>
<summary>4. ¿Por qué en un diseño documental no se puede confiar en la integridad referencial?</summary>

Porque MongoDB no tiene claves foráneas: guardar un `_id` de otra colección es solo un valor. Si se borra el documento referenciado, la referencia queda "colgada". La integridad queda a cargo de la aplicación, lo que es coherente con el objetivo de diseño "no se incluye controlar la integridad referencial".
</details>

---

# Apéndice A · La base de datos Sakila

Sakila es la base de ejemplo oficial de MySQL (<https://dev.mysql.com/doc/sakila/en/>): un videoclub con películas, copias, alquileres, pagos, clientes y sucursales. **Todos los parciales de SQL se toman sobre ella.** Conocer bien su esquema y sus trampas ahorra mucho tiempo en el examen.

---

## A.1 Diagrama

```mermaid
erDiagram
    ACTOR ||--o{ FILM_ACTOR : "actúa en"
    FILM ||--o{ FILM_ACTOR : "tiene"
    FILM ||--o{ FILM_CATEGORY : "pertenece"
    CATEGORY ||--o{ FILM_CATEGORY : "agrupa"
    LANGUAGE ||--o{ FILM : "idioma"
    FILM ||--o{ INVENTORY : "copias"
    STORE ||--o{ INVENTORY : "stock"
    INVENTORY ||--o{ RENTAL : "se alquila"
    CUSTOMER ||--o{ RENTAL : "alquila"
    STAFF ||--o{ RENTAL : "atiende"
    RENTAL ||--o{ PAYMENT : "se paga"
    CUSTOMER ||--o{ PAYMENT : "paga"
    STAFF ||--o{ PAYMENT : "cobra"
    STORE ||--o{ CUSTOMER : "registra"
    STORE ||--o{ STAFF : "emplea"
    ADDRESS ||--o{ CUSTOMER : "vive en"
    ADDRESS ||--o{ STAFF : "vive en"
    ADDRESS ||--o{ STORE : "ubicada en"
    CITY ||--o{ ADDRESS : "contiene"
    COUNTRY ||--o{ CITY : "contiene"

    ACTOR {
        smallint actor_id PK
        varchar first_name
        varchar last_name
    }
    FILM {
        smallint film_id PK
        varchar title
        year release_year
        tinyint language_id FK
        tinyint rental_duration "días"
        decimal rental_rate
        smallint length "minutos"
        decimal replacement_cost
        enum rating
        set special_features
    }
    FILM_ACTOR {
        smallint actor_id PK, FK
        smallint film_id PK, FK
    }
    FILM_CATEGORY {
        smallint film_id PK, FK
        tinyint category_id PK, FK
    }
    CATEGORY {
        tinyint category_id PK
        varchar name
    }
    INVENTORY {
        mediumint inventory_id PK
        smallint film_id FK
        tinyint store_id FK
    }
    RENTAL {
        int rental_id PK
        datetime rental_date
        mediumint inventory_id FK
        smallint customer_id FK
        datetime return_date "NULL si no se devolvió"
        tinyint staff_id FK
    }
    PAYMENT {
        smallint payment_id PK
        smallint customer_id FK
        tinyint staff_id FK
        int rental_id FK "puede ser NULL"
        decimal amount
        datetime payment_date
    }
    CUSTOMER {
        smallint customer_id PK
        tinyint store_id FK
        varchar first_name
        varchar last_name
        varchar email
        smallint address_id FK
        tinyint active
    }
```

---

## A.2 Tablas

Cantidades de filas aproximadas de la versión estándar.

| Tabla | Filas | Qué es | Claves |
|---|---|---|---|
| `actor` | 200 | Actores | PK `actor_id` |
| `film` | 1.000 | Películas (el **título**, no la copia física) | PK `film_id`; FK `language_id` |
| `film_actor` | 5.462 | N:M actor–película | PK (`actor_id`, `film_id`) |
| `category` | 16 | Géneros | PK `category_id` |
| `film_category` | 1.000 | N:M película–categoría (en los datos, **una** categoría por película) | PK (`film_id`, `category_id`) |
| `language` | 6 | Idiomas | PK `language_id` |
| `film_text` | 1.000 | Copia de título y descripción para búsqueda FULLTEXT | PK `film_id` (sin FK declarada) |
| `inventory` | 4.581 | **Copias físicas** de cada película en cada sucursal | PK `inventory_id`; FK `film_id`, `store_id` |
| `rental` | 16.044 | Alquileres | PK `rental_id`; FK `inventory_id`, `customer_id`, `staff_id` |
| `payment` | 16.049 | Pagos | PK `payment_id`; FK `customer_id`, `staff_id`, `rental_id` |
| `customer` | 599 | Clientes | PK `customer_id`; FK `store_id`, `address_id` |
| `staff` | 2 | Empleados | PK `staff_id`; FK `store_id`, `address_id` |
| `store` | 2 | Sucursales | PK `store_id`; FK `manager_staff_id`, `address_id` |
| `address` | 603 | Direcciones | PK `address_id`; FK `city_id` |
| `city` | 600 | Ciudades | PK `city_id`; FK `country_id` |
| `country` | 109 | Países | PK `country_id` |

---

## A.3 Caminos de junta más usados

| Quiero relacionar... | Camino |
|---|---|
| Actor con película | `actor` → `film_actor` → `film` |
| Película con categoría | `film` → `film_category` → `category` |
| Alquiler con película | `rental` → `inventory` → `film` (**no** hay `film_id` en `rental`) |
| Alquiler con actor | `rental` → `inventory` → `film_actor` → `actor` |
| Alquiler con categoría | `rental` → `inventory` → `film_category` → `category` |
| Pago con película | `payment` → `rental` → `inventory` → `film` |
| Cliente con país | `customer` → `address` → `city` → `country` |
| Sucursal de una copia | `inventory.store_id` |

---

## A.4 Trampas de Sakila

1. **`last_update` está en casi todas las tablas.** Por eso `NATURAL JOIN` y `JOIN ... USING (last_update)` no sirven: iguala columnas que no tienen nada que ver. Hay que usar siempre `JOIN ... ON` explícito.
2. **El alquiler no apunta a la película, apunta a la copia** (`inventory_id`). Siempre hay que pasar por `inventory`.
3. **`payment` tiene dos caminos hacia el cliente:** `payment.customer_id` directo y `payment.rental_id → rental.customer_id`. Algunos ejercicios prohíben usar el primero. Juntar `payment` por `customer_id` **y** `rental` por `customer_id` a la vez provoca el *fan-out* (unidad 8, patrón 4).
4. **`payment.rental_id` puede ser `NULL`:** hay unos pocos pagos sin alquiler. Sumar por `customer_id` y sumar a través de `rental` puede dar totales levemente distintos.
5. **`rental.return_date IS NULL`** = no devuelto (unos 183 alquileres, todos de 2006).
6. **Vencimiento de un alquiler** = `rental_date + film.rental_duration` días. Vencido y no devuelto: `return_date IS NULL AND DATE_ADD(rental_date, INTERVAL rental_duration DAY) < NOW()`.
7. **Hay películas sin copias** (unas 42 no están en `inventory`) y **películas sin actores** (3). Contar con `JOIN` en lugar de `LEFT JOIN` las hace desaparecer.
8. **Las fechas de los alquileres** van de mayo de 2005 a febrero de 2006. Un filtro "del mes de mayo" es `MONTH(rental_date) = 5`, o, mejor, un rango de fechas.
9. **`film.length`** está en minutos; **`rental_duration`** en días; **`rental_rate`** es el precio por alquiler; **`replacement_cost`** es lo que cuesta reponer la copia.
10. **"Recaudación de una película"** = suma de `payment.amount` de los alquileres de sus copias. Las películas sin alquileres recaudan 0, no `NULL` (`LEFT JOIN` + `IFNULL`).
11. **`ONLY_FULL_GROUP_BY` está activo** en la corrección: hay que agrupar por todo lo que no esté agregado.
12. **Los nombres están en MAYÚSCULAS** (`MARY SMITH`). Las comparaciones de texto no distinguen mayúsculas por la colación `_ci`.

---

## A.5 Cantidades útiles para verificar resultados

| Si la consulta pide... | Filas esperadas |
|---|---|
| Una fila por cliente | 599 |
| Una fila por actor | 200 |
| Una fila por película | 1.000 |
| Una fila por categoría | 16 |
| Todas las combinaciones cliente × categoría | 599 × 16 = **9.584** |
| Todas las combinaciones actor × categoría | 200 × 16 = **3.200** |
| Una fila por par actor–película (todos) | 5.462 |

Si la cantidad no coincide, casi siempre falta un `LEFT JOIN` (salen de menos) o hay un *fan-out* (salen de más).

---

# Apéndice B · Consultas tipo parcial resueltas

La pregunta de SQL del parcial vale entre 30 y 50 puntos, se corrige **automáticamente** y tiene reglas estrictas. Este apéndice da un **método** para encararla y resuelve los enunciados de parciales recientes (parafraseados).

> **Cómo se probaron:** las consultas de este apéndice se ejecutaron en MySQL 8.0.46, con la versión oficial de Sakila y `ONLY_FULL_GROUP_BY` activo, y devuelven la cantidad de filas que indica cada ejercicio. La unidad 8 de la guía de aprendizaje de SQL (`Ejercicios SQL/`) las resuelve con más detalle.

---

## B.1 Las reglas del juego

Lo que repiten todos los enunciados:

- **Una sola consulta.** No se permiten variables, `WITH` ni tablas temporales. No es un script.
- **Respetar los nombres de las columnas** (en mayúsculas) para la corrección automática.
- **Si la consulta da error de ejecución, vale 0.**
- **El estado de los datos es uno de los posibles:** la consulta debe funcionar con cualquier estado. No sirve poner IDs, fechas o cantidades "a mano" que solo valen para los datos actuales.
- **Se prueba con `ONLY_FULL_GROUP_BY` activo.**
- **Se evalúa cada columna, la cantidad de registros y el orden.**

---

## B.2 Método en 7 pasos

1. **Listar las columnas de salida** con sus nombres exactos y qué significa cada una.
2. **Definir el grano**, una fila por... cliente, actor-película, cliente-categoría. Es la decisión más importante, porque fija la cantidad de filas.
3. **Definir el universo:**
   - "Todos los X" significa partir de la tabla X (con `LEFT JOIN` hacia lo demás).
   - "Deben estar todas las combinaciones" significa `CROSS JOIN` de las dimensiones.
   - "Los que no registren... no deben salir" significa `JOIN` (interno), o filtrar.
4. **Calcular cada columna numérica en su propia tabla derivada, al grano correcto,** y juntarla al esqueleto por su clave. Es la forma más segura de **no inflar** los totales (*fan-out*).
5. **Ceros, no `NULL`:** `COUNT(columna)`, `IFNULL(SUM(...), 0)`, `IFNULL(derivada.col, 0)`.
6. **"El que más..."** (máximo por grupo): subconsulta escalar con `ORDER BY ... DESC LIMIT 1`, o comparar contra el `MAX` de una derivada (unidad 8, patrón 3). Leer qué pide el enunciado ante empates.
7. **Ordenar** exactamente como pide el enunciado y **verificar la cantidad de filas** (Apéndice A, sección A.5).

```mermaid
flowchart TB
    A["Esqueleto: tabla(s) que definen el grano y el universo"] --> J["LEFT JOIN derivada 1 (métrica 1, agrupada por la clave del grano)"]
    J --> K["LEFT JOIN derivada 2 (métrica 2)"]
    K --> L["... una derivada por métrica"]
    L --> S["SELECT: nombres exactos, IFNULL(..., 0), CASE"]
    S --> O["ORDER BY según el enunciado"]
```

---

## B.3 Segundo parcial 2026: cliente, actor preferido y cumplimiento

**Enunciado (parafraseado).** Para cada cliente que haya alquilado alguna vez:

- `CLIENTE`: apellido y nombre en un solo atributo.
- `ACTORPREFERIDO`: el apellido del actor que más vio, según las películas que alquiló. Si hay empate, poner uno.
- `CUMPLIMIENTO`: "cumplidores" si no tiene ninguna devolución vencida a la fecha; "bajo incumplimiento" si debe uno o dos; "alto incumplimiento" si debe más.
- `TOTALPAGOS`: monto total de pagos realizados por el cliente.
- Los clientes sin alquileres **no** salen. Ordenar por cantidad de alquileres, de mayor a menor.

**Análisis.**

- Grano: un cliente. Universo: los clientes con alquileres (`JOIN` con la derivada de alquileres).
- `ACTORPREFERIDO` es un "el que más" con empate permitido: subconsulta escalar correlacionada con `LIMIT 1`.
- "Devolución vencida a la fecha": `return_date IS NULL` y la fecha de vencimiento (`rental_date + rental_duration`) ya pasó.
- El orden es por una métrica que no se muestra (la cantidad de alquileres): se puede ordenar por una columna de una derivada aunque no esté en el `SELECT`.

```sql
SELECT CONCAT(cu.last_name, ' ', cu.first_name) AS CLIENTE,
       (SELECT a.last_name
        FROM rental r2
        JOIN inventory i2   ON i2.inventory_id = r2.inventory_id
        JOIN film_actor fa2 ON fa2.film_id = i2.film_id
        JOIN actor a        ON a.actor_id = fa2.actor_id
        WHERE r2.customer_id = cu.customer_id
        GROUP BY a.actor_id, a.last_name
        ORDER BY COUNT(*) DESC, a.actor_id
        LIMIT 1)                                AS ACTORPREFERIDO,
       CASE
           WHEN ven.vencidos = 0  THEN 'cumplidores'
           WHEN ven.vencidos <= 2 THEN 'bajo incumplimiento'
           ELSE 'alto incumplimiento'
       END                                      AS CUMPLIMIENTO,
       IFNULL(pag.total, 0)                     AS TOTALPAGOS
FROM customer cu
JOIN (SELECT customer_id, COUNT(*) AS alquileres
      FROM rental
      GROUP BY customer_id) alq                 ON alq.customer_id = cu.customer_id
JOIN (SELECT r.customer_id,
             SUM(CASE WHEN r.return_date IS NULL
                       AND DATE_ADD(r.rental_date, INTERVAL f.rental_duration DAY) < NOW()
                      THEN 1 ELSE 0 END) AS vencidos
      FROM rental r
      JOIN inventory i ON i.inventory_id = r.inventory_id
      JOIN film f      ON f.film_id = i.film_id
      GROUP BY r.customer_id) ven               ON ven.customer_id = cu.customer_id
LEFT JOIN (SELECT customer_id, SUM(amount) AS total
           FROM payment
           GROUP BY customer_id) pag            ON pag.customer_id = cu.customer_id
ORDER BY alq.alquileres DESC;
```

**Verificación:** todos los clientes de Sakila alquilaron, así que salen **599 filas**.

**Errores que se ven en las entregas:** calcular el actor más visto, los vencidos y los pagos en **un solo** `GROUP BY` con todos los joins juntos. Los alquileres se multiplican por los actores de cada película, y los pagos se inflan.

---

## B.4 Recuperatorio del segundo parcial 2026: cliente × categoría

**Enunciado (parafraseado).** Por **cada combinación cliente–categoría de film** (deben estar **todas**):

- `CLIENTE`: nombre y apellido separados por un espacio (por ejemplo, `MARY SMITH`).
- `CATEGO`: nombre de la categoría.
- `CANTALQ`: cantidad de alquileres del cliente de films de esa categoría.
- `PAGADO`: monto total pagado por el cliente en alquileres de films de esa categoría.
- `NODEV`: cantidad de alquileres no devueltos por el cliente en esa categoría.
- Si la combinación no registra alquileres, mostrar **0** (no se aceptan `NULL`). Ordenar por `CLIENTE` y `CATEGO`.

**Análisis.** Grano: cliente × categoría, con todas las combinaciones, así que el esqueleto es `customer CROSS JOIN category`. Los hechos (alquileres con su categoría, su pago y si están devueltos) se arman en una derivada **a nivel alquiler**. Los pagos se pre-agregan por `rental_id`, para no multiplicar si un alquiler tuviera más de un pago.

```sql
SELECT CONCAT(c.first_name, ' ', c.last_name) AS CLIENTE,
       cat.name                               AS CATEGO,
       COUNT(x.rental_id)                     AS CANTALQ,
       IFNULL(SUM(x.pagado), 0)               AS PAGADO,
       IFNULL(SUM(x.no_devuelto), 0)          AS NODEV
FROM customer c
CROSS JOIN category cat
LEFT JOIN (SELECT r.rental_id,
                  r.customer_id,
                  fc.category_id,
                  IFNULL(p.pagado, 0)                            AS pagado,
                  CASE WHEN r.return_date IS NULL THEN 1 ELSE 0 END AS no_devuelto
           FROM rental r
           JOIN inventory i      ON i.inventory_id = r.inventory_id
           JOIN film_category fc ON fc.film_id = i.film_id
           LEFT JOIN (SELECT rental_id, SUM(amount) AS pagado
                      FROM payment
                      GROUP BY rental_id) p ON p.rental_id = r.rental_id) x
       ON x.customer_id = c.customer_id
      AND x.category_id = cat.category_id
GROUP BY c.customer_id, c.first_name, c.last_name, cat.category_id, cat.name
ORDER BY CLIENTE, CATEGO;
```

**Verificación:** 599 × 16 = **9.584 filas**.

**Claves:** el `CROSS JOIN` garantiza las combinaciones; la condición de la categoría va en el **`ON`** del `LEFT JOIN`, no en el `WHERE`; y se usa `COUNT(x.rental_id)`, no `COUNT(*)`, que daría 1 en las combinaciones vacías.

---

## B.5 Segundo parcial 4.2 (2026): actor, película y "más taquillero"

**Enunciado (parafraseado).** Por cada combinación actor/película:

- `ACTOR`: apellido y nombre separados por coma y espacio.
- `PELICULA`: título.
- `MASTAQUILLERO`: 'SI' si la película es la, o una de las, más taquilleras de ese actor (según la suma de `payment.amount`); si no, 'NO'.
- `TAQUILLA`: monto recaudado por la película.
- `CANTPELIS`: cantidad total de películas en que actuó ese actor.
- Solo actores con **más de 20 películas**. Ordenar por `ACTOR` (asc) y, dentro de cada actor, por `TAQUILLA` (desc).

**Análisis.**

- Grano: actor–película (`film_actor`).
- La taquilla es una propiedad **de la película**: se calcula una derivada por `film_id`, con `JOIN` hasta `payment`. Así quedan afuera las películas que nunca recaudaron, que es lo que esperaba la corrección (ver la verificación).
- "La o una de las más taquilleras" admite **empates**: se compara contra el **máximo** por actor y no se usa `LIMIT`.
- La derivada de taquilla se repite dentro de la de máximos porque no se permite `WITH`.

```sql
SELECT CONCAT(a.last_name, ', ', a.first_name)                   AS ACTOR,
       f.title                                                   AS PELICULA,
       CASE WHEN rec.taquilla = mx.maxima THEN 'SI' ELSE 'NO' END AS MASTAQUILLERO,
       rec.taquilla                                              AS TAQUILLA,
       cp.cantpelis                                              AS CANTPELIS
FROM actor a
JOIN film_actor fa ON fa.actor_id = a.actor_id
JOIN film f        ON f.film_id = fa.film_id
JOIN (SELECT actor_id, COUNT(*) AS cantpelis
      FROM film_actor
      GROUP BY actor_id
      HAVING COUNT(*) > 20) cp                   ON cp.actor_id = a.actor_id
JOIN (SELECT i.film_id, SUM(p.amount) AS taquilla
      FROM inventory i
      JOIN rental r  ON r.inventory_id = i.inventory_id
      JOIN payment p ON p.rental_id = r.rental_id
      GROUP BY i.film_id) rec                    ON rec.film_id = f.film_id
JOIN (SELECT fa2.actor_id, MAX(t.taquilla) AS maxima
      FROM film_actor fa2
      JOIN (SELECT i2.film_id, SUM(p2.amount) AS taquilla
            FROM inventory i2
            JOIN rental r2  ON r2.inventory_id = i2.inventory_id
            JOIN payment p2 ON p2.rental_id = r2.rental_id
            GROUP BY i2.film_id) t ON t.film_id = fa2.film_id
      GROUP BY fa2.actor_id) mx                  ON mx.actor_id = a.actor_id
ORDER BY ACTOR ASC, TAQUILLA DESC;
```

**Verificación:** la corrección de este parcial indicaba **4.907 filas esperadas**, y es lo que devuelve esta consulta. Si la taquilla se calcula con `LEFT JOIN` e `IFNULL(..., 0)`, entran también las películas que nunca recaudaron y salen 5.110 filas: el enunciado ("por cada combinación") admite las dos lecturas, y en el examen conviene preguntar. Una consulta que olvida el filtro de "más de 20 películas" devuelve las 5.462 de `film_actor`.

---

## B.6 Examen final (julio 2025): actores y categorías

**Enunciado (parafraseado).** Un listado de **todos** los actores con:

- `APELLIDOACTOR` y `NOMBREACTOR`.
- `CANTIDADDECATS`: cantidad de categorías **diferentes** de las películas en que actuó.
- `CATMAYOR`: la categoría en la que más se alquilaron películas de ese actor.
- `CANTIDADALQ`: la cantidad de alquileres de películas del actor en esa categoría.
- Ordenar por `CANTIDADALQ` ascendente.

(El enunciado original llama a la última columna `CANTIDAD` en un lugar y `CANTIDADALQ` en otro; ante una inconsistencia así, conviene preguntar en el examen.)

```sql
SELECT a.last_name                                AS APELLIDOACTOR,
       a.first_name                               AS NOMBREACTOR,
       IFNULL(cats.cantcats, 0)                   AS CANTIDADDECATS,
       (SELECT c.name
        FROM film_actor fa2
        JOIN film_category fc2 ON fc2.film_id = fa2.film_id
        JOIN category c        ON c.category_id = fc2.category_id
        JOIN inventory i2      ON i2.film_id = fa2.film_id
        JOIN rental r2         ON r2.inventory_id = i2.inventory_id
        WHERE fa2.actor_id = a.actor_id
        GROUP BY c.category_id, c.name
        ORDER BY COUNT(*) DESC, c.category_id
        LIMIT 1)                                  AS CATMAYOR,
       IFNULL((SELECT COUNT(*)
               FROM film_actor fa3
               JOIN film_category fc3 ON fc3.film_id = fa3.film_id
               JOIN inventory i3      ON i3.film_id = fa3.film_id
               JOIN rental r3         ON r3.inventory_id = i3.inventory_id
               WHERE fa3.actor_id = a.actor_id
               GROUP BY fc3.category_id
               ORDER BY COUNT(*) DESC
               LIMIT 1), 0)                       AS CANTIDADALQ
FROM actor a
LEFT JOIN (SELECT fa.actor_id, COUNT(DISTINCT fc.category_id) AS cantcats
           FROM film_actor fa
           JOIN film_category fc ON fc.film_id = fa.film_id
           GROUP BY fa.actor_id) cats ON cats.actor_id = a.actor_id
ORDER BY CANTIDADALQ ASC;
```

**Verificación: 200 filas**, una por actor.

**Por qué funciona sin tablas temporales:** las dos subconsultas escalares son **correlacionadas** (usan `a.actor_id`) y devuelven una sola fila gracias al `LIMIT 1`. La segunda devuelve el conteo máximo, que coincide con la categoría elegida en la primera, porque ambas ordenan por `COUNT(*) DESC`.

**Alternativa sin subconsultas correlacionadas:** derivada `(actor, categoría, alquileres)`, derivada con el `MAX` por actor, y juntar ambas (unidad 8, patrón 3a). Si hay empate, queda más de una fila por actor; se resuelve agrupando con `MIN(category_id)`.

---

## B.7 Ejercicios de práctica (sin solución)

Sobre Sakila, con las mismas reglas:

1. Por cada sucursal (`store`) y cada categoría (todas las combinaciones): `SUCURSAL`, `CATEGO`, `COPIAS` (cantidad de copias en inventario) y `RECAUDA` (monto recaudado). Ceros en lugar de `NULL`.
2. Por cada actor: `ACTOR`, `PELIMASLARGA` (título de su película más larga; si hay empate, una), `PROMDURACION` (duración promedio de sus películas) y `CLIENTES` (cantidad de clientes **distintos** que alquilaron alguna de sus películas).
3. Por cada cliente: `CLIENTE`, `PAIS`, `MESMAYOR` (el mes, formato `YYYY-MM`, en que más alquiló) y `GASTOMESMAYOR` (lo que pagó en ese mes). Ordenar por `PAIS` y `CLIENTE`.
4. Las películas que fueron alquiladas por clientes de **todos** los países donde hay clientes (división).

Para practicar con ejercicios graduados, ver la guía de aprendizaje de SQL (`Ejercicios SQL/Guía de aprendizaje SQL.html`), que también tiene tres parciales modelo, y la guía de aprendizaje de DER (`Ejercicios DER/Guía de aprendizaje DER.html`), con otros tres.

---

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

---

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
