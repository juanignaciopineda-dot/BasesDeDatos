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
