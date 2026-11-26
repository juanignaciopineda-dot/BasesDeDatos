# Unidad 8 · SQL como DML: consultas y modificación de datos

> **Clase de la cátedra:** Clase 7, consultas SQL (no hay diapositivas en el repo; esta unidad la reconstruye a partir de los ejercicios, las soluciones de la cátedra y los parciales).
> **Lecturas:** Silberschatz caps. 3 y 4 · Ramakrishnan cap. 5 · Elmasri caps. 8 y 9 · **MySQL 8.0 Reference Manual**, secc. 13.2 "Data Manipulation Statements" y cap. 12 "Functions and Operators".
> **Práctica:** `Ejercicios SQL/` (consultas simples, subconsultas, guías Sakila) y el [Apéndice B](B%20-%20Consultas%20tipo%20parcial%20resueltas.md).

Todos los ejemplos usan la base **Sakila**. Su esquema está en el [Apéndice A](A%20-%20Base%20de%20datos%20Sakila.md).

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
