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
