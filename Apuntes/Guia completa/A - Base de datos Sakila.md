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
