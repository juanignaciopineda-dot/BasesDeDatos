# Apéndice B · Consultas tipo parcial resueltas

La pregunta de SQL del parcial vale entre 30 y 50 puntos, se corrige **automáticamente** y tiene reglas estrictas. Este apéndice da un **método** para encararla y resuelve los enunciados de parciales recientes (parafraseados).

> **Aviso:** las consultas de este apéndice se escribieron con cuidado y se verificaron contra el esquema de Sakila, pero **no se ejecutaron** en este entorno. Antes de confiar en ellas, probalas en tu MySQL y compará la cantidad de filas con la que indica cada ejercicio.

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
- La taquilla es una propiedad **de la película**: se calcula una derivada por `film_id`, con `LEFT JOIN` hasta `payment`, para que las películas sin alquileres den 0.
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
JOIN (SELECT f2.film_id, IFNULL(SUM(p.amount), 0) AS taquilla
      FROM film f2
      LEFT JOIN inventory i ON i.film_id = f2.film_id
      LEFT JOIN rental r    ON r.inventory_id = i.inventory_id
      LEFT JOIN payment p   ON p.rental_id = r.rental_id
      GROUP BY f2.film_id) rec                   ON rec.film_id = f.film_id
JOIN (SELECT fa3.actor_id, MAX(t.taquilla) AS maxima
      FROM film_actor fa3
      JOIN (SELECT f4.film_id, IFNULL(SUM(p4.amount), 0) AS taquilla
            FROM film f4
            LEFT JOIN inventory i4 ON i4.film_id = f4.film_id
            LEFT JOIN rental r4    ON r4.inventory_id = i4.inventory_id
            LEFT JOIN payment p4   ON p4.rental_id = r4.rental_id
            GROUP BY f4.film_id) t ON t.film_id = fa3.film_id
      GROUP BY fa3.actor_id) mx                  ON mx.actor_id = a.actor_id
ORDER BY ACTOR ASC, TAQUILLA DESC;
```

**Verificación:** la corrección de este parcial indicaba **4.907 filas esperadas**. Una consulta que olvida el filtro de "más de 20 películas" devuelve las 5.462 de `film_actor`.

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

Para las guías con decenas de ejercicios graduados, ver `Ejercicios SQL/Guias/` y la [guía de ejercicios](../../Ejercicios%20SQL/Guias/Guia%20de%20ejercicios,%20base%20de%20datos.md).
