# Unidad 13 · Procesamiento y optimización de consultas

> **Clase de la cátedra:** Clase 8, "Procesamiento y Optimización de consultas" (Algorry).
> **Lecturas:** **Ramakrishnan caps. 12 a 15** · Silberschatz caps. 12 y 13 · Elmasri cap. 15 · Selinger et al. (1979), el optimizador de System R · MySQL 8.0 Reference Manual, cap. 8 "Optimization".
> **Requisitos:** Unidades 6 (álgebra), 11 (almacenamiento) y 12 (índices).

**Objetivos de la unidad**

- Seguir el camino de una consulta SQL desde el texto hasta su ejecución.
- Distinguir predicados **locales** y **de junta**, y aplicar las reglas de reescritura.
- Conocer y comparar los algoritmos de junta y sus costos.
- Entender cómo elige el optimizador el orden de las juntas (programación dinámica de System R).

---

## 13.1 El problema

> **Objetivo de la optimización de consultas:** lograr responder a una consulta de la manera **más eficiente posible**. (Cátedra)

Una misma consulta SQL se puede ejecutar de **muchísimas** maneras: qué tabla leer primero, si usar un índice o recorrer todo, qué algoritmo de junta usar. La diferencia entre el mejor plan y el peor puede ser de **segundos contra días**.

### La perspectiva de la cátedra

¿Qué se necesitaba?

- Modos **declarativos** de especificar consultas: SQL.
- Habilidad para derivar automáticamente un programa eficiente desde una especificación declarativa: **programación automática**.
- Habilidad para generar automáticamente ese programa: **programación generativa**.

¿Qué se hizo?

- Se usó **álgebra relacional** para especificar el diseño de los programas que evalúan las consultas.
- Se usaron **identidades algebraicas** para optimizarlos. Por ejemplo, el orden de las juntas no importa para el resultado: `join(F, G, P) = join(G, F, P)`.
- Se determinaron formas de **evaluar el costo** de las consultas.
- Se **sintetizaron** programas eficientes.

```mermaid
flowchart LR
    SQL["SELECT ... (lenguaje declarativo)"] --> I["Intérprete"]
    I --> E1["Expresión ineficiente del álgebra relacional"]
    E1 --> O["Optimizador (programación automática)"]
    O --> E2["Expresión eficiente del álgebra"]
    E2 --> G["Generador de código (programación generativa)"]
    G --> P["Programa eficiente (plan de ejecución)"]
```

---

## 13.2 Etapas del procesamiento

| Etapa | Qué hace |
|---|---|
| 1. **Análisis sintáctico** (*parsing*) | Verifica la gramática de SQL y arma un árbol sintáctico. |
| 2. **Validación semántica** | Usa el **catálogo**: ¿existen las tablas y columnas? ¿Los tipos son compatibles? ¿Hay permisos? |
| 3. **Traducción al álgebra** | Produce una expresión relacional "canónica" (ineficiente). |
| 4. **Optimización lógica** | Reescribe la expresión con reglas de equivalencia. |
| 5. **Optimización física** | Elige, para cada operador, el **algoritmo** (recorrido, índice, tipo de junta) y el **orden** de las juntas, estimando costos. |
| 6. **Ejecución** | El motor ejecuta el plan. |

> **El intérprete.** Las implementaciones reales de los SGBD no usan los operadores del álgebra relacional tal cual, sino algo **muy parecido**: en lugar de selección, proyección y junta, operadores físicos como `retrieve()` y `join()`. (Cátedra)

---

## 13.3 Predicados locales y predicados de junta

Es el concepto clave de la clase y se toma siempre en el V/F.

- **Predicado local** (de no-junta): una condición que involucra atributos de **una sola tabla**. Permite filtrar las tuplas de **solo una** de las tablas de la consulta. Ejemplos: `A.a = 4`, `C.c > 7`.
- **Predicado de junta:** una condición que **relaciona atributos de dos tablas**. Filtra las tuplas que resultan del **producto cartesiano** de esas dos tablas. Ejemplos: `A.d = B.d`, `B.e > C.f`. **No tiene por qué ser una igualdad.**

### Actividades de interpretación (cátedra)

1. **Distinguir** los predicados de junta de los de no-junta (locales).
2. **Formar operadores de recuperación** sobre cada relación usando los **predicados locales**.
3. **Juntar** las relaciones de a pares, en cualquier orden, usando los **predicados de junta**.

### Salida del intérprete

> Es una expresión relacional que **puede ser optimizada**. (Cátedra)

```sql
SELECT A.a, C.f
FROM A, B, C
WHERE A.a = 4 AND B.b = 6 AND C.c > 7       -- predicados locales
  AND A.d = B.d AND B.e = C.f;              -- predicados de junta
```

El intérprete la traduce, sin pensar en la eficiencia, como un producto cartesiano de todo, seguido de una selección con todas las condiciones y una proyección:

$$
\pi_{A.a,\ C.f}\Big(\sigma_{a=4\ \wedge\ b=6\ \wedge\ c>7\ \wedge\ A.d=B.d\ \wedge\ B.e=C.f}(A \times B \times C)\Big)
$$

Si A, B y C tienen 10.000 filas cada una, el producto cartesiano tiene **un billón** ($10^{12}$) de filas. Hay que optimizar.

---

## 13.4 Optimización basada en reglas (heurísticas)

> Las **reglas** definen operaciones algebraicas equivalentes, llamadas **transformaciones**. El intérprete convierte las sentencias SQL al álgebra relacional usando productos cartesianos, y el optimizador aplica las transformaciones para reescribir la expresión. (Cátedra)

### Reglas generales

1. **Empujar los predicados de selección** dentro de la expresión, tan lejos (tan cerca de las hojas) como sea posible.
2. **Eliminar los atributos innecesarios** tan pronto como sea posible (empujar las proyecciones).
3. **Intercambiar el orden de las juntas** para encontrar el más barato.

**Intuición:** filtrar temprano achica los resultados intermedios, y las juntas, que son lo más caro, operan sobre menos datos. Por eso, en una ejecución optimizada **los predicados locales se ejecutan primero y los de junta después**.

### Reglas de reescritura

| Regla | Equivalencia | Para qué |
|---|---|---|
| Cascada de selecciones | $\sigma_{p_1}(\sigma_{p_2}(E)) = \sigma_{p_1 \wedge p_2}(E)$ | Partir una selección compleja y mover cada parte por separado |
| Cascada de proyecciones | $\pi_{a_1}(\pi_{a_2}(\cdots \pi_{a_n}(E))) = \pi_{a_1}(E)$ | Simplificar |
| Conmutatividad de la junta | $E_1 \bowtie E_2 = E_2 \bowtie E_1$ | Elegir qué tabla va afuera |
| Asociatividad de la junta | $(E_1 \bowtie E_2) \bowtie E_3 = E_1 \bowtie (E_2 \bowtie E_3)$ | Elegir el orden de las juntas |
| **Producto + selección = junta** | $\sigma_{JP_{12}}(E_1 \times E_2) = E_1 \bowtie_{JP_{12}} E_2$ | No calcular nunca el producto cartesiano. $JP_{12}$ es el predicado de junta entre $E_1$ y $E_2$ |
| **Mover selecciones dentro de juntas** | $\sigma_{p_1 \wedge p_2}(E_1 \bowtie E_2) = \sigma_{p_1}(E_1) \bowtie \sigma_{p_2}(E_2)$ | Si $p_1$ solo usa atributos de $E_1$ y $p_2$ solo de $E_2$ |

> **Ojo:** la conmutatividad garantiza el **mismo resultado**, no el mismo **costo**. Los algoritmos de junta **no son simétricos**: $\text{JOIN}(A, B) = \text{JOIN}(B, A)$, pero $\text{costo}(\text{JOIN}(A, B)) \neq \text{costo}(\text{JOIN}(B, A))$. Por eso "costo(A ⋈ B) = costo(B ⋈ A)" es **falso**.

### Ejemplo de la cátedra, paso a paso

```sql
SELECT * FROM A, B, C
WHERE A.a = 5 AND B.b = 6 AND C.c = 7 AND A.e = B.e AND B.f = C.f;
```

**Paso 1, generar la expresión.** El intérprete produce la forma estándar del álgebra:

$$
\sigma_{a=5\ \wedge\ b=6\ \wedge\ c=7\ \wedge\ A.e=B.e\ \wedge\ B.f=C.f}(A \times B \times C)
$$

```mermaid
flowchart TB
    S["σ a=5 ∧ b=6 ∧ c=7 ∧ A.e=B.e ∧ B.f=C.f"] --> X1["×"]
    X1 --> X2["×"]
    X1 --> C[("C")]
    X2 --> A[("A")]
    X2 --> B[("B")]
```

**Paso 2, mapear productos a juntas.** Los predicados de junta convierten los productos en juntas:

$$
\sigma_{a=5\ \wedge\ b=6\ \wedge\ c=7}\big((A \bowtie_{A.e=B.e} B) \bowtie_{B.f=C.f} C\big)
$$

**Paso 3, empujar las selecciones.** Cada predicado local baja a su tabla:

$$
\big(\sigma_{a=5}(A) \bowtie_{A.e=B.e} \sigma_{b=6}(B)\big) \bowtie_{B.f=C.f} \sigma_{c=7}(C)
$$

```mermaid
flowchart TB
    J2["⋈ B.f = C.f"] --> J1["⋈ A.e = B.e"]
    J2 --> SC["σ c=7"]
    J1 --> SA["σ a=5"]
    J1 --> SB["σ b=6"]
    SA --> A[("A")]
    SB --> B[("B")]
    SC --> C[("C")]
```

**Paso 4, determinar el orden de las juntas.** Por asociatividad y conmutatividad se pueden armar $(A \bowtie B) \bowtie C$ o $A \bowtie (B \bowtie C)$, y en cada junta se puede elegir cuál relación va afuera. Se elige según los costos estimados (sección 13.8).

**Paso 5, generar planes y elegir algoritmos.** Cada nodo del árbol se convierte en un operador físico:

```text
retrieve(A, a=5, *)   → use1(a=5)     -- usar el índice sobre A.a
retrieve(B, b=6, *)   → use1(b=6)     -- usar el índice sobre B.b
retrieve(C, c=7, *)   → scan(c=7)     -- recorrer C completa filtrando
join(A.e = B.e)       → mergejoin
join(B.f = C.f)       → hashjoin
```

> Comenzar por las recuperaciones y continuar asignando los algoritmos de menor costo. **Elegir el plan más eficiente.** (Cátedra)

---

## 13.5 Optimización basada en costos

Las reglas dicen "qué conviene en general", pero para elegir entre alternativas concretas hace falta **estimar el costo**.

### Recursos que se cuentan (cátedra)

- **Comunicación**: en bases distribuidas.
- **Acceso a memorias secundarias**: I/O de disco. **Es el que domina** y el que usan los ejemplos.
- **Tiempo de procesamiento** (CPU).

### Estadísticas del catálogo

Notación (Silberschatz y Ramakrishnan):

- $n_R$: cantidad de tuplas de $R$.
- $b_R$: cantidad de bloques (páginas) de $R$.
- $V(A, R)$: cantidad de valores **distintos** del atributo $A$ en $R$.
- Altura de los índices, mínimo y máximo de cada atributo, histogramas.

### Estimación de tamaños (selectividad)

| Operación | Tuplas estimadas en el resultado |
|---|---|
| $\sigma_{A = c}(R)$ | $n_R / V(A, R)$ (suponiendo distribución uniforme) |
| $\sigma_{A > c}(R)$ | $n_R \cdot \frac{\max(A) - c}{\max(A) - \min(A)}$ |
| $\sigma_{p_1 \wedge p_2}(R)$ | $n_R \cdot s_1 \cdot s_2$ (suponiendo independencia), con $s_i$ = selectividad |
| $R \bowtie_{R.A = S.A} S$ | $\frac{n_R \cdot n_S}{\max(V(A,R),\ V(A,S))}$ |
| $R \bowtie S$ donde $A$ es PK de $S$ y FK de $R$ | $n_R$ (cada tupla de $R$ tiene exactamente una pareja) |

Si las estadísticas están desactualizadas, el optimizador elige mal. En MySQL se refrescan con `ANALYZE TABLE tabla;`.

---

## 13.6 Algoritmos de selección

| Método | Costo (I/O) | Cuándo |
|---|---|---|
| **Recorrido completo** (*scan*) | $b_R$ | Siempre se puede; es el mejor si la condición es poco selectiva |
| **Búsqueda binaria** | $\log_2 b_R$ + páginas que cumplen | Archivo ordenado por el atributo |
| **Índice B+ agrupado** | altura + páginas que cumplen | Igualdad o rango |
| **Índice B+ no agrupado** | altura + **una I/O por tupla** que cumple | Condiciones muy selectivas |
| **Índice hash** | ≈ 1–2 | Solo igualdad |

En el ejemplo de la cátedra, `use1(a=5)` significa "usar el índice sobre `a`" y `scan(c=7)` significa "recorrer `C` completa filtrando".

---

## 13.7 Algoritmos de junta

Notación: $A$ es la relación **externa** (la del ciclo de afuera), $B$ la **interna**, $b$ son bloques, $n$ son tuplas y $M$ son las páginas de buffer disponibles.

### 1. Iteración ingenua (*nested loop* por tuplas)

> Consiste en examinar todos los pares posibles de tuplas. (Cátedra)

```text
para cada tupla a en A:                -- lee A una vez: b_A
    para cada tupla b en B:            -- lee B entera POR CADA TUPLA de A: n_A · b_B
        si a y b cumplen el predicado: emitir (a, b)
```

$$
\text{Costo}(A \bowtie B) = b_A + n_A \cdot b_B
$$

### 2. Iteración por bloques (*block nested loop*)

> Consiste en tomar un bloque e iterar en la otra relación buscando las coincidencias. Es mejor si se pueden tener todos los bloques de una relación en memoria principal todo el tiempo. (Cátedra)

```text
para cada bloque BA de A:
    para cada bloque BB de B:
        para cada tupla a en BA, para cada tupla b en BB:
            si cumplen el predicado: emitir (a, b)
```

$$
\text{Costo}(A \bowtie B) = b_A + b_A \cdot b_B
$$

Con $M$ páginas de buffer, se cargan $M - 2$ páginas de $A$ por vez (una para leer $B$ y otra para la salida):

$$
\text{Costo} = b_A + \left\lceil \frac{b_A}{M-2} \right\rceil \cdot b_B
$$

Si $A$ entra entera en memoria, el costo es $b_A + b_B$, que es lo mínimo posible. **Conviene poner como externa a la relación más chica.**

### 3. Junta por índice (*index nested loop*)

> Usa estructuras de ordenación mantenidas por el SGBD que permiten el acceso directo. Es muy útil si solo una fracción de la segunda relación participa de la junta. **Costo: acceso al índice + acceso a la relación.** (Cátedra)

```text
para cada tupla a en A:
    buscar en el índice de B las tuplas con B.x = a.x     -- c ≈ altura + accesos a los datos
    para cada una: emitir (a, b)
```

$$
\text{Costo} = b_A + n_A \cdot c
$$

### 4. *Sort-merge join* (ordenamiento y mezcla)

> Ordenar las relaciones y luego recorrerlas secuencialmente. **Costo:** el de ordenar ($B \log B$), si no están ordenadas, más la suma de los bloques de las relaciones. (Cátedra)

```text
ordenar A por x; ordenar B por x                     -- si no lo estaban
pa ← primera tupla de A; pb ← primera de B
mientras ninguna terminó:
    si pa.x < pb.x: avanzar pa
    si no, si pa.x > pb.x: avanzar pb
    si no:                                            -- son iguales: combinar todo el grupo
        emitir todas las combinaciones de tuplas con ese valor de x
        avanzar ambos más allá del grupo
```

$$
\text{Costo} = \text{ordenar}(A) + \text{ordenar}(B) + b_A + b_B
$$

Es muy bueno si las relaciones **ya están ordenadas** (por ejemplo, por un índice agrupado), y si el resultado se necesita ordenado.

### 5. *Hash join*

> Armar en memoria una tabla hash (que almacena las direcciones) con los valores de los atributos de junta de la relación **más pequeña**. Recorrer la otra relación aplicando la función hash y buscando las tuplas en la tabla hash. **Costo: suma de las páginas de cada relación.** (Cátedra)

```text
-- fase de construcción (build): la relación chica
H ← tabla hash vacía
para cada tupla b en B (la más chica): insertar b en H[h(b.x)]
-- fase de sondeo (probe): la grande
para cada tupla a en A:
    para cada b en H[h(a.x)] con b.x = a.x: emitir (a, b)
```

$$
\text{Costo} = b_A + b_B \quad \text{(si la tabla hash de } B \text{ entra en memoria)}
$$

Si no entra, se particionan antes ambas relaciones en disco con la misma función hash (*GRACE hash join*), y el costo es $\approx 3(b_A + b_B)$. **Solo sirve para equijuntas.**

### Comparación numérica

$A$: 1.000 páginas y 100.000 tuplas; $B$: 500 páginas y 40.000 tuplas; $M = 52$ páginas de buffer.

| Algoritmo | Cálculo | I/O |
|---|---|---|
| Ingenua ($A$ externa) | $1000 + 100.000 \times 500$ | **50.001.000** |
| Por bloques, 1 página ($A$ externa) | $1000 + 1000 \times 500$ | 501.000 |
| Por bloques, $M-2 = 50$ ($A$ externa) | $1000 + \lceil 1000/50 \rceil \times 500$ | 11.000 |
| Por bloques, $M-2 = 50$ (**$B$ externa**) | $500 + \lceil 500/50 \rceil \times 1000$ | **10.500** |
| Índice sobre $B$ ($c \approx 3$) | $1000 + 100.000 \times 3$ | 301.000 |
| Sort-merge (2 pasadas de ordenamiento cada una) | $4 \cdot 1000 + 4 \cdot 500 + 1000 + 500$ | 7.500 |
| Hash GRACE | $3 \times (1000 + 500)$ | **4.500** |

**Lecciones:** el algoritmo puede cambiar el costo en **cuatro órdenes de magnitud**; elegir bien la relación externa importa; y la junta por índice gana solo cuando pocas tuplas de $A$ participan (por ejemplo, si antes se aplicó un predicado local muy selectivo).

### Ordenamiento externo (para el *sort-merge*)

Las relaciones no entran en memoria, así que se ordenan con **merge sort externo**:

1. **Pasada 0:** leer de a $M$ páginas, ordenarlas en memoria y escribirlas como "corridas" ordenadas. Quedan $\lceil b/M \rceil$ corridas.
2. **Pasadas de mezcla:** mezclar de a $M - 1$ corridas por vez, hasta que quede una sola.

$$
\text{Costo} = 2\,b \cdot \Big(1 + \big\lceil \log_{M-1} \lceil b/M \rceil \big\rceil\Big)
$$

Cada pasada lee y escribe todo: $2b$.

---

## 13.8 Orden de las juntas: el algoritmo de System R

Con $n$ relaciones hay muchísimos órdenes posibles (más de $n!$). El optimizador de **System R** (IBM, 1979) los explora con **programación dinámica**:

> System R optimizó solo expresiones de junta-recuperación usando un algoritmo de programación dinámica. **Idea:** encontrar el plan para expresiones de 1 relación, luego de 2 relaciones, ..., hasta $n$ relaciones. Evita optimizar la misma expresión varias veces. (Cátedra)

### El grafo de la consulta

```sql
SELECT * FROM A, B, C, D
WHERE A.a = 4 AND B.b = 3 AND C.c = 3 AND D.d = 5
  AND A.x = B.x AND B.y = C.y AND B.z = D.z;
```

**Nodos** = relaciones; **arcos** = predicados de junta.

```mermaid
flowchart LR
    A(("A")) ---|"A.x = B.x"| B(("B"))
    B ---|"B.y = C.y"| C(("C"))
    B ---|"B.z = D.z"| D(("D"))
```

Solo se consideran combinaciones que forman **subgrafos conexos**: así se evitan los productos cartesianos. A y C no se juntan directamente porque no hay predicado entre ellas.

### Desarrollo del ejemplo (cátedra)

**1 relación:** el mejor método de recuperación para cada una.

| Expresión | Mejor algoritmo |
|---|---|
| `retrieve(A, a=4)` | `use1(a=4)` (índice) |
| `retrieve(B, b=3)` | `use1(b=3)` |
| `retrieve(C, c=3)` | `scan(c=3)` |
| `retrieve(D, d=5)` | `scan(d=5)` |

**2 relaciones:** los pares conectados en el grafo, {AB, BC, BD}. Para cada uno, el mínimo entre `JOIN(X, Y)` y `JOIN(Y, X)`, con todos los algoritmos.

| Par | Opciones | Elegido |
|---|---|---|
| AB | join(A,B) con merge, join(B,A) con hash... | `min` → AB |
| BC | nested loop, hash... | `min` → BC |
| BD | hash, hash... | `min` → BD |

**3 relaciones:** a cada mejor expresión de 2 se le agrega una relación conectada:

- AB-C = min(Join(AB, C), Join(C, AB)); AB-D; BC-A; BC-D; BD-A; BD-C.
- Algunos producen el **mismo resultado**: AB-C y BC-A unen las mismas tres relaciones. Se **limpia** el conjunto quedándose con el mínimo de cada grupo:
  - ABC = min(AB-C, BC-A)
  - ABD = min(AB-D, BD-A)
  - BCD = min(BC-D, BD-C)

**4 relaciones:** ABCD = min(ABC-D, ABD-C, BCD-A). **Es el algoritmo más rápido** para la consulta de 4 relaciones (o $n$), solo para expresiones de recuperaciones y juntas.

### Pseudocódigo

```text
función systemR(relaciones R1..Rn, grafo G):
    para cada Ri:
        mejor[{Ri}] ← plan de recuperación más barato de Ri (scan o índice)
    para k = 2 hasta n:
        para cada conjunto S de k relaciones que forme un subgrafo CONEXO de G:
            mejor[S] ← ∞
            para cada Rj en S tal que S − {Rj} sea conexo y Rj se conecte con él:
                para cada algoritmo de junta alg y cada orden (externa/interna):
                    p ← alg(mejor[S − {Rj}], mejor[{Rj}])
                    si costo(p) < costo(mejor[S]): mejor[S] ← p
    devolver mejor[{R1..Rn}]
```

- **Principio de optimalidad:** el mejor plan para ABC se construye a partir del mejor plan para AB (o BC). No hace falta recalcularlos.
- Se exploran solo árboles **de profundidad izquierda** (*left-deep*: la relación interna de cada junta es una tabla base). Eso permite usar índices en la interna y procesar en *pipeline*.
- Complejidad del orden de $2^n$ en lugar de $n!$. Para muchas tablas (más de 10–15), los optimizadores usan heurísticas o búsqueda aleatoria.

### Conclusiones de la cátedra

Si podemos **enumerar todos los planes**, podremos **evaluar los costos** de todos ellos. Seleccionando el plan más económico, identificamos el programa más eficiente que implementa la consulta. Eso es **programación automática**.

La última diapositiva, *"streams not sets / want more convenient operators"*, apunta a que los motores reales procesan **flujos** de tuplas (iteradores, *pipelining*) en lugar de materializar conjuntos completos, y usan operadores más ricos que los del álgebra.

---

## 13.9 Ejecución: *pipeline* vs. materialización

- **Materialización:** cada operador calcula su resultado completo y lo guarda (en memoria o en disco) para el siguiente. Es simple, pero escribe resultados intermedios.
- ***Pipelining*** (modelo de iteradores o *Volcano*): cada operador ofrece `open()`, `next()` y `close()`. El operador de arriba pide tuplas de a una y no se guarda nada intermedio. Por ejemplo, `σ` sobre `scan` filtra a medida que lee.
- Algunos operadores **bloquean** el pipeline porque necesitan toda la entrada antes de producir la primera salida: el ordenamiento y la construcción de la tabla hash.

---

## 13.10 Lo que hace MySQL

```sql
EXPLAIN SELECT c.last_name, COUNT(*)
FROM customer c JOIN rental r ON r.customer_id = c.customer_id
WHERE c.store_id = 1
GROUP BY c.customer_id;

EXPLAIN FORMAT=TREE  SELECT ...;   -- el plan como árbol de operadores
EXPLAIN ANALYZE      SELECT ...;   -- lo ejecuta y muestra tiempos y filas reales (8.0.18+)
ANALYZE TABLE rental;              -- recalcula las estadísticas
```

- Usa juntas **nested loop**, con índices cuando puede (*index nested loop*). Desde 8.0.18 usa **hash join** para equijuntas sin índice (antes usaba *block nested loop*).
- El optimizador es **basado en costos**, con un modelo configurable (tablas `mysql.server_cost` y `mysql.engine_cost`).
- Se le pueden dar "pistas": `STRAIGHT_JOIN` (respetar el orden escrito), `FORCE INDEX (idx)` y *optimizer hints* `/*+ ... */`.

### Consejos para escribir consultas eficientes

1. Filtrar lo antes posible y con condiciones que puedan usar índices: sin funciones sobre la columna.
2. Traer solo las columnas necesarias: evitar `SELECT *`.
3. Preferir `EXISTS` o joins frente a `IN` con subconsultas enormes (aunque MySQL 8 suele reescribirlas).
4. Pre-agregar en tablas derivadas antes de juntar (también evita el *fan-out*, unidad 8).
5. Mirar el `EXPLAIN`: `type = ALL` sobre una tabla grande es una señal de alerta.

---

## Trampas frecuentes (V/F)

| Afirmación | V/F |
|---|---|
| Un predicado local es una expresión lógica que permite filtrar las tuplas de solo una tabla de las que participan de una consulta. | **V** |
| Un predicado local es una expresión lógica que permite filtrar las tuplas que resultan de un join. | **F** (eso es un predicado de junta) |
| Los predicados de junta son expresiones lógicas que filtran las tuplas del producto cartesiano de dos tablas. | **V** |
| Los predicados de junta solo pueden tener un operador de igualdad. | **F** |
| En una ejecución optimizada los predicados locales se ejecutan primero. | **V** |
| La optimización intenta ejecutar primero los predicados de junta y después los locales. | **F** |
| costo(A ⋈ B) = costo(B ⋈ A). | **F** |
| El optimizador se basa en una estimación de los costos de los planes y usa el de mínimo costo. | **V** |
| La optimización de consultas busca identificar los planes menos costosos. | **V** |

---

## Autoevaluación

<details>
<summary>1. En `WHERE f.length > 120 AND fa.film_id = f.film_id AND a.last_name LIKE 'S%' AND fa.actor_id = a.actor_id`, clasificá cada predicado.</summary>

Locales: `f.length > 120` (film) y `a.last_name LIKE 'S%'` (actor). De junta: `fa.film_id = f.film_id` y `fa.actor_id = a.actor_id`.
</details>

<details>
<summary>2. ¿Por qué conviene que la relación externa de un block nested loop sea la más chica?</summary>

Porque la interna se lee completa una vez por cada "tanda" de la externa. Con $b_A + \lceil b_A/(M-2) \rceil \cdot b_B$, achicar $b_A$ reduce la cantidad de recorridos de la otra relación. Si la externa entra en memoria, cada relación se lee una sola vez.
</details>

<details>
<summary>3. ¿Por qué el hash join no sirve para `A.x < B.y`?</summary>

Porque la función hash solo junta valores **iguales** en la misma posición; no preserva el orden. Para una condición de desigualdad hace falta un nested loop (o un sort-merge adaptado).
</details>

<details>
<summary>4. Dibujá el árbol optimizado de: SELECT a.last_name FROM actor a, film_actor fa, film f WHERE a.actor_id = fa.actor_id AND fa.film_id = f.film_id AND f.rating = 'G'.</summary>

$\pi_{\text{last\_name}}\big(\text{actor} \bowtie_{\text{actor\_id}} (\text{film\_actor} \bowtie_{\text{film\_id}} \sigma_{\text{rating}='G'}(\text{film}))\big)$. La selección baja hasta `film`, se junta primero con `film_actor` (lo que achica más el resultado) y al final con `actor`. Conviene proyectar temprano solo las columnas necesarias.
</details>
