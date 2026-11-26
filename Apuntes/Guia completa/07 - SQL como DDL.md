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
