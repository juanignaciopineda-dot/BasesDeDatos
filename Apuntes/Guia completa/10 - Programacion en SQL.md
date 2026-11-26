# Unidad 10 · Programación en SQL: procedimientos, funciones y triggers

> **Clase de la cátedra:** Clase 11 (Algorry): `SELECT`/`CASE`, transacciones, stored procedures, variables, sentencias de control, cursores, triggers y `LAST_INSERT_ID()`.
> **Lecturas:** Silberschatz cap. 5 (funciones, procedimientos y triggers) · Ramakrishnan cap. 6 · Elmasri cap. 9 · **MySQL 8.0 Reference Manual**, secc. 13.6 "Compound Statement Syntax" y cap. 25 "Stored Objects".
> **Práctica:** `Ejercicios SQL/Stored Procedures/`.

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
