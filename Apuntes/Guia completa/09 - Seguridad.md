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
