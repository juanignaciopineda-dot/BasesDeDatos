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
