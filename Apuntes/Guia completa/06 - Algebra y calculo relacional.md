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
