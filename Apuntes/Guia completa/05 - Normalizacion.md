# Unidad 5 · Diseño relacional y normalización

> **Clase de la cátedra:** Clase 3, "Diseño de Bases de Datos Relacionales" (Algorry).
> **Lecturas:** Silberschatz cap. 8 · Ramakrishnan cap. 19 · Elmasri caps. 10 y 11 (algoritmos) · Date, capítulos de normalización · De Miguel, Piattini y Marcos (dependencias jerárquicas, método de normalización).
> **Requisito:** Unidad 4 (dependencias funcionales, clausura, claves, recubrimiento minimal).

**Objetivos de la unidad**

- Reconocer las anomalías que produce un mal diseño.
- Decidir si una descomposición es **sin pérdida** y si **preserva dependencias**.
- Determinar en qué forma normal está una relación: 1FN, 2FN, 3FN, FNBC, 4FN o 5FN.
- Aplicar los algoritmos de síntesis a 3FN y de descomposición a FNBC.

---

## 5.1 Para qué normalizar

**Normalización:** proceso de lograr que los esquemas de relación cumplan con las formas normales. Objetivos (cátedra):

- Eliminar ciertos tipos de **redundancia**.
- Eliminar ciertas **anomalías de actualización**.
- Producir un "buen" diseño del mundo real.
- Simplificar la imposición de reglas de integridad.

**¿Cómo?** Mediante la **descomposición sin pérdidas**: partir una relación en varias más chicas sin perder información.

La conclusión de la cátedra lo resume: **"Todo campo no clave debe contener información referida a la clave"**. La versión popular: *"la clave, toda la clave y nada más que la clave"*.

---

## 5.2 Las anomalías

Ejemplo de la cátedra: `Personal(EMPID, DEPTO, PORCTRA, NOMBRE, CALLE)`, con clave {EMPID, DEPTO}.

| EMPID | DEPTO | PORCTRA | NOMBRE | CALLE |
|---|---|---|---|---|
| 2801 | Compras | 30 | Suarez | Las Magnolias |
| 2801 | Personal | 70 | Suarez | Las Magnolias |
| 3202 | Logística | 10 | Antonini | Sucre |
| 3202 | Administración | 50 | Antonini | Sucre |
| 3202 | Compras | 40 | Antonini | Sucre |

| Anomalía | Qué pasa |
|---|---|
| **Redundancia** | El nombre y la calle del empleado se repiten en cada departamento donde trabaja. |
| **De modificación** | Si Antonini se muda, hay que actualizar 3 filas. Si se actualiza solo una, el dato queda **inconsistente**. |
| **De inserción** | No se puede registrar un empleado nuevo hasta que tenga departamento, porque DEPTO es parte de la clave y no puede ser `NULL`. |
| **De borrado** | Si el empleado deja de tener departamento asignado, desaparecen también su nombre y su calle. |

**Solución:** descomponer en `Personal(EMPID, NOMBRE, CALLE)` y `AsignadoA(EMPID, DEPTO, PORCTRA)`.

---

## 5.3 Descomposición sin pérdida

Una **descomposición** de $R$ es un conjunto de esquemas $\{R_1, \ldots, R_n\}$ con $R_1 \cup \cdots \cup R_n = R$. Cada $r_i = \pi_{R_i}(r)$.

Es **sin pérdida** (*lossless join*) si, para toda instancia válida $r$:

$$
r = \pi_{R_1}(r) \bowtie \pi_{R_2}(r) \bowtie \cdots \bowtie \pi_{R_n}(r)
$$

La junta siempre recupera **al menos** las tuplas originales. Lo que puede pasar es que aparezcan tuplas **de más**, llamadas **espurias**. Se le dice "con pérdida" porque se pierde la información de cuáles combinaciones eran reales.

### Ejemplo de pérdida

`Inscripto(ALUMNO, MATERIA, PROFESOR)`, descompuesta mal en `A(ALUMNO, MATERIA)` y `B(MATERIA, PROFESOR)`, cuando una materia tiene varios profesores (comisiones):

| ALUMNO | MATERIA | PROFESOR |
|---|---|---|
| Ana | BD | Pérez |
| Juan | BD | Gómez |

Al juntar A y B por MATERIA salen 4 tuplas: Ana-BD-Pérez, **Ana-BD-Gómez**, **Juan-BD-Pérez**, Juan-BD-Gómez. Las dos marcadas son espurias: ya no se sabe quién cursa con quién.

### Test para descomposiciones binarias (teorema de Heath)

La descomposición de $R$ en $R_1$ y $R_2$ es sin pérdida **si y solo si** el atributo común determina a alguna de las dos partes:

$$
(R_1 \cap R_2) \to R_1 \quad \text{o} \quad (R_1 \cap R_2) \to R_2 \quad \text{(en } F^+\text{)}
$$

**Intuición:** el atributo común tiene que ser **clave** de al menos una de las partes, para que cada tupla de un lado se combine con **una sola** del otro.

- `Personal(EMPID, NOMBRE, CALLE)` + `AsignadoA(EMPID, DEPTO, PORCTRA)`: el común es EMPID, y EMPID → NOMBRE, CALLE. **Sin pérdida** ✓.
- `A(ALUMNO, MATERIA)` + `B(MATERIA, PROFESOR)`: el común es MATERIA, que no determina ni a ALUMNO ni a PROFESOR. **Con pérdida** ✗.

### Test general: algoritmo de la tabla (*chase*)

Para descomposiciones en más de dos partes:

```text
función sin_perdida(R = {A1..An}, descomposición {R1..Rk}, F):
    crear matriz M de k filas × n columnas
    para cada fila i, columna j:
        M[i][j] ← "a_j"   si Aj ∈ Ri        -- símbolo distinguido
                  "b_ij"  si no              -- símbolo no distinguido
    repetir
        para cada (X → Y) en F:
            para cada par de filas que coinciden en todas las columnas de X:
                igualar sus valores en las columnas de Y
                (si uno es "a_j", ambos pasan a "a_j"; si no, al de menor índice)
    hasta que no haya cambios
    devolver (existe una fila completamente "a")
```

Si al final alguna fila quedó con todos los símbolos distinguidos `a`, la descomposición es sin pérdida.

---

## 5.4 Preservación de dependencias

Una descomposición **preserva las dependencias** si las DF que valen en cada parte alcanzan para deducir todas las originales:

$$
(F_{R_1} \cup F_{R_2} \cup \cdots \cup F_{R_n})^+ = F^+
$$

**¿Por qué importa?** Si una DF no queda dentro de ninguna tabla, para verificarla en cada `INSERT` hay que hacer un **join**. En la práctica nadie lo hace, y la restricción se termina violando.

**Ejemplo clásico de pérdida de dependencias:** `Dicta(ESTUDIANTE, MATERIA, PROFESOR)` con:

- ESTUDIANTE MATERIA → PROFESOR (en cada materia, un alumno tiene un solo profesor).
- PROFESOR → MATERIA (cada profesor dicta una sola materia).

Si se descompone en `(PROFESOR, MATERIA)` y `(ESTUDIANTE, PROFESOR)`, la descomposición es sin pérdida (PROFESOR → MATERIA), pero **ESTUDIANTE MATERIA → PROFESOR ya no se puede verificar en ninguna de las dos tablas**.

---

## 5.5 Las formas normales

```mermaid
flowchart TB
    subgraph F1["1FN: valores atómicos"]
        subgraph F2["2FN: sin dependencias parciales"]
            subgraph F3["3FN: sin dependencias transitivas"]
                subgraph FB["FNBC: todo determinante es superclave"]
                    subgraph F4["4FN: sin DMV no triviales"]
                        F5["5FN: sin dependencias de junta no implicadas"]
                    end
                end
            end
        end
    end
```

Cada forma normal **incluye** a las siguientes: una relación en 3FN está también en 2FN y en 1FN.

### Primera forma normal (1FN)

> **Definición de Codd:** la relación no debe tener atributos no atómicos. **Otra formulación:** no debe tener **grupos repetitivos**.

Ejemplos de la cátedra que **violan** la 1FN:

| NOMBRE | CIUDAD |
|---|---|
| Pérez | Córdoba |
| Martínez | **Córdoba, La Rioja** |

Hay un valor compuesto en una celda.

| Idcliente | telefono1 | telefono2 | telefono3 |
|---|---|---|---|
| 523 | 4444444 | 4222222 | 68888888 |
| 123 | 4666666 | NULL | NULL |

Este es un **grupo repetitivo**: limita la cantidad de teléfonos, genera nulos y obliga a buscar en tres columnas.

**Solución:** una fila por valor, en una tabla aparte: `A_vivido_en(NOMBRE, CIUDAD)` con PK compuesta, y `Telefono(Idcliente, telefono)`.

> La atomicidad es "a criterio del diseño". Una fecha se puede partir en día, mes y año, pero si siempre se usa entera, es atómica para ese diseño.

### Segunda forma normal (2FN)

> Un esquema está en 2FN si está en 1FN y **ningún atributo no primo depende funcionalmente de solo una parte de una clave candidata**. (Cátedra: "ningún atributo no clave es funcionalmente dependiente de solo una parte de la clave".)

- **Dependencia completa:** $X \to A$ donde ningún subconjunto propio de $X$ determina a $A$.
- **Dependencia parcial:** $X \to A$ con $X$ clave, pero algún $Z \subset X$ ya cumple $Z \to A$.

**Ejemplo:** en `Personal(EMPID, DEPTO, PORCTRA, NOMBRE, CALLE)`, la clave es {EMPID, DEPTO} y EMPID → NOMBRE, CALLE. NOMBRE depende de **parte** de la clave, así que viola la 2FN.

**Solución:** sacar la dependencia parcial a su propia tabla: `Personal(EMPID, NOMBRE, CALLE)` y `AsignadoA(EMPID, DEPTO, PORCTRA)`.

> **Atajo:** si todas las claves candidatas tienen **un solo atributo**, la relación (en 1FN) está automáticamente en 2FN. Las dependencias parciales solo existen con claves compuestas.

### Tercera forma normal (3FN)

> **Cátedra:** está en 3FN si está en 2FN y **ningún atributo no clave depende funcionalmente de otro atributo no clave** (no hay dependencias **transitivas**).

**Definición formal** (más general y la que se usa en los algoritmos): $R$ está en 3FN si para toda DF no trivial $X \to A$ en $F^+$ se cumple **al menos una** de estas condiciones:

1. $X$ es **superclave** de $R$, o
2. $A$ es **primo** (pertenece a alguna clave candidata).

**Ejemplo de la cátedra:** `Personal(EMPID, NOMBRE, CODPOS, CIUDAD)` con EMPID → CODPOS y CODPOS → CIUDAD. CIUDAD depende de la clave **transitivamente** a través de CODPOS, y CODPOS no es clave: viola la 3FN.

- **Anomalía:** si cambia la ciudad de un código postal, hay que actualizar a todos los empleados con ese código.
- **Solución:** `Personal(EMPID, NOMBRE, CODPOS)` y `CodigosPostales(CODPOS, CIUDAD)`.

### Forma normal de Boyce-Codd (FNBC)

> **Cátedra:** un esquema está en FNBC **si y solo si toda dependencia funcional no trivial tiene como lado izquierdo una clave candidata** (formalmente: una **superclave**).

La diferencia con la 3FN es que la FNBC **elimina la excepción** "o $A$ es primo". La FNBC es más estricta.

**Ejemplo de la cátedra:** `Cursado(ESTUDIANTE, MATERIA, PROFESOR)` con:

- PROFESOR → MATERIA (un profesor dicta solo una materia).
- MATERIA → PROFESOR (una materia es dictada por un solo profesor).
- Claves candidatas: {ESTUDIANTE, MATERIA} y {ESTUDIANTE, PROFESOR}.

Está en 3FN: en PROFESOR → MATERIA, MATERIA es primo; en MATERIA → PROFESOR, PROFESOR es primo. **No** está en FNBC: PROFESOR no es superclave ($\{\text{PROFESOR}\}^+ = \{\text{PROFESOR, MATERIA}\}$).

**Solución:** `Cursado(ESTUDIANTE, PROFESOR)` y `Materia(MATERIA, PROFESOR)`. O bien `Cursado(ESTUDIANTE, MATERIA)` y `Materia(MATERIA, PROFESOR)`.

### 3FN vs. FNBC: el compromiso

| Propiedad | Síntesis a 3FN | Descomposición a FNBC |
|---|---|---|
| Sin pérdida | Siempre ✓ | Siempre ✓ |
| Preserva dependencias | Siempre ✓ | **No siempre** ✗ |
| Elimina toda redundancia por DF | Casi (queda la de los atributos primos) | Sí ✓ |

Por eso, en la práctica, el objetivo habitual es **3FN**. Se va a FNBC cuando no se pierden dependencias.

---

## 5.6 Algoritmos de normalización

### Síntesis a 3FN (algoritmo de Bernstein)

```text
función sintesis_3FN(R, F):
    Fm ← recubrimiento_minimal(F)                    -- Unidad 4
    esquemas ← ∅
    agrupar las DF de Fm por lado izquierdo:
        para cada determinante X con X → A1, ..., X → Ak:
            esquemas ← esquemas ∪ { X ∪ {A1..Ak} }
    si ningún esquema contiene una clave candidata de R:
        esquemas ← esquemas ∪ { una clave candidata de R }   -- garantiza sin pérdida
    eliminar los esquemas contenidos en otro esquema
    devolver esquemas
```

El resultado está en 3FN, es sin pérdida y preserva las dependencias.

### Descomposición a FNBC

```text
función descomponer_FNBC(R, F):
    resultado ← { R }
    mientras exista Ri en resultado que no esté en FNBC:
        elegir X → Y no trivial que vale en Ri, con X no superclave de Ri
        Y ← X⁺ ∩ Ri − X                     -- tomar todo lo que X determina dentro de Ri
        reemplazar Ri por:
            R1 = X ∪ Y                       -- X es clave de R1
            R2 = Ri − Y                      -- conserva X para poder juntar
    devolver resultado
```

Cada paso es sin pérdida por el teorema de Heath: el común es $X$, y $X \to R_1$. Puede perder dependencias.

---

## 5.7 Más allá de las DF: dependencias multivaluadas y 4FN

### El problema

Ejemplo de la cátedra: `Profesional(NOMBRE, TITULO, IDIOMA)`. Una persona tiene varios títulos y habla varios idiomas, y **títulos e idiomas son independientes entre sí**.

| NOMBRE | TITULO | IDIOMA |
|---|---|---|
| Pedro | Ingeniero | Inglés |
| Pedro | Agrimensor | Francés |
| Pedro | Ingeniero | Francés |
| Pedro | Agrimensor | Inglés |
| Mario | Abogado | Inglés |
| Mario | Abogado | Portugués |

No hay ninguna DF no trivial: la clave es toda la relación y está en **FNBC**. Sin embargo, hay redundancia: para que no parezca que Pedro "habla francés solo como agrimensor", hay que cargar **todas las combinaciones** (producto cartesiano de títulos por idiomas).

Problemas (cátedra), por los "múltiples criterios de registración":

- Si hay repeticiones, las actualizaciones deben hacerse en múltiples registros y pueden quedar inconsistencias.
- Para insertar una profesión o un idioma nuevo, hay que conocer el criterio adoptado: buscar un lugar en blanco o insertar múltiples registros para aparearlos con los existentes.
- Una eliminación puede involucrar varias búsquedas y varios borrados.

### Dependencia multivaluada (DMV)

> Si $R$ es un esquema y $XY \subseteq R$, la **dependencia multivaluada** $X \twoheadrightarrow Y$ ($X$ multidetermina a $Y$) es una restricción según la cual, para cada valor de $X$, existe un **conjunto bien definido** de valores de $Y$, y ese conjunto es **independiente del resto** de los atributos $R - XY$. (Cátedra)

**Definición formal:** $X \twoheadrightarrow Y$ vale si, para todo par de tuplas $t_1$ y $t_2$ con $t_1[X] = t_2[X]$, existe una tupla $t_3$ con:

$$
t_3[X] = t_1[X], \quad t_3[Y] = t_1[Y], \quad t_3[R - XY] = t_2[R - XY]
$$

Es decir: si están (Pedro, Ingeniero, Inglés) y (Pedro, Agrimensor, Francés), también tiene que estar (Pedro, Ingeniero, Francés).

**Propiedades:**

- **Trivial** si $Y \subseteq X$ o $X \cup Y = R$.
- **Complementación:** si $X \twoheadrightarrow Y$, entonces $X \twoheadrightarrow R - X - Y$.
- **Toda DF es una DMV:** si $X \to Y$, entonces $X \twoheadrightarrow Y$, porque el "conjunto" de valores tiene un solo elemento. Por eso "las DF son un caso especial de las DMV" es verdadero.

### Dependencia jerárquica

Es la terminología de la escuela española que usa la cátedra:

> $X \twoheadrightarrow Y \mid Z$ ($X$ multidetermina **jerárquicamente** a $Y$ y a $Z$) si $X \twoheadrightarrow Y$, $X \twoheadrightarrow Z$, e $Y$ es independiente de $Z$.

Es la forma de escribir juntas las dos DMV complementarias. En el ejemplo: NOMBRE ↠ TITULO | IDIOMA.

### Cuarta forma normal (4FN)

> $R$ está en **4FN** si, para toda DMV no trivial $X \twoheadrightarrow Y$, $X$ es **superclave** de $R$. (Cátedra: "para toda dependencia multivaluada de la DJ no trivial de la forma $X \twoheadrightarrow Y$, $X$ es una clave candidata de $R$".)

**Teorema de Fagin:** $R(X, Y, Z)$ se descompone sin pérdida en $(X, Y)$ y $(X, Z)$ **si y solo si** $X \twoheadrightarrow Y$ (o, lo que es lo mismo, $X \twoheadrightarrow Z$).

**Solución del ejemplo:** `TituloProfesional(NOMBRE, TITULO)` e `Idioma(NOMBRE, IDIOMA)`.

---

## 5.8 Dependencias de junta y 5FN

### Dependencia de junta (DJ)

> $R$ tiene una **dependencia de junta** $\bowtie(R_1, R_2, \ldots, R_n)$ si se puede descomponer **sin pérdida** en esas proyecciones: $r = \pi_{R_1}(r) \bowtie \pi_{R_2}(r) \bowtie \cdots \bowtie \pi_{R_n}(r)$. (Cátedra)

Una DMV es una DJ con dos componentes. Las DJ con **tres o más** componentes capturan restricciones "cíclicas" que ninguna DMV expresa.

### Quinta forma normal (5FN)

> Una tabla está en 5FN si no existe una dependencia de junta en la que los $R_i$ no sean triviales o claves de $R$. Es decir: toda DJ está **implicada por las claves candidatas**. También se la llama forma normal de proyección-junta (FNPJ).

**Ejemplo de la cátedra.** Por la semántica del problema se cumple la **regla cíclica**: si el vendedor V representa a la marca M, la marca M fabrica el tipo de producto T, y el vendedor V vende ese tipo T, **entonces** V vende productos tipo T de la marca M.

`Ventas(VENDEDOR, MARCA, TIPO)`:

| VENDEDOR | MARCA | TIPO |
|---|---|---|
| Juan | Fiat | Camión |
| Juan | Ford | Camión |
| Juan | Chevrolet | Camión |
| Pedro | Chevrolet | Camioneta |

Se descompone en **tres** tablas:

| Repres | | | Vende | | | Fabrica | |
|---|---|---|---|---|---|---|---|
| **VENDEDOR** | **MARCA** | | **VENDEDOR** | **TIPO** | | **MARCA** | **TIPO** |
| Juan | Fiat | | Juan | Camión | | Fiat | Camión |
| Juan | Ford | | Pedro | Camioneta | | Ford | Camión |
| Juan | Chevrolet | | | | | Chevrolet | Camión |
| Pedro | Chevrolet | | | | | Chevrolet | Camioneta |

- Juntando **dos** de ellas aparecen tuplas espurias. Por ejemplo, Repres ⋈ Fabrica da (Juan, Chevrolet, Camioneta), y Juan no vende camionetas.
- Juntando **las tres**, se recupera exactamente la original.

Las DJ son raras en la práctica. Su utilidad es completar la teoría: **la 5FN es la forma normal "final" respecto de proyecciones y juntas**.

---

## 5.9 Método de normalización de la cátedra

1. Determinar las DF, las DMV, las dependencias jerárquicas y las de junta.
2. Calcular el **DEPm** (recubrimiento minimal).
3. Calcular las **claves candidatas**.
4. Determinar la **forma normal** en que está la relación.
5. Agrupar las DF que tienen el mismo implicante (o implicantes equivalentes), obtener proyecciones independientes y descomponer.
6. Tratar las DMV y las dependencias jerárquicas.
7. Tratar las dependencias de junta: descomponer si no están implicadas por la clave.
8. **Repetir** con las relaciones resultantes hasta lograr el nivel de normalización deseado.

### Ejemplo completo resuelto

`Prestamo(nro_socio, nombre_socio, domicilio, cod_libro, titulo, autor, nacionalidad_autor, fecha_retiro, fecha_vence)`

**Supuestos y DF:**

1. nro_socio → nombre_socio, domicilio.
2. cod_libro → titulo, autor (un autor por libro, supuesto simplificador).
3. autor → nacionalidad_autor.
4. nro_socio, cod_libro, fecha_retiro → fecha_vence.

**Paso 2 (DEPm):** se descomponen los lados derechos. No hay atributos extraños: en la DF 4, ningún subconjunto propio de {nro_socio, cod_libro, fecha_retiro} determina fecha_vence. No hay DF redundantes.

**Paso 3 (claves):**

- Clase I: nro_socio, cod_libro, fecha_retiro.
- Clase D: nombre_socio, domicilio, titulo, nacionalidad_autor, fecha_vence.
- Clase A: autor.
- Núcleo = {nro_socio, cod_libro, fecha_retiro}. Su clausura es todo $R$, así que es la **clave única**.

**Paso 4 (forma normal):**

- 1FN: sí (valores atómicos).
- 2FN: **no**. nombre_socio depende solo de nro_socio, que es parte de la clave, y titulo depende solo de cod_libro.

**Paso 5 (descomposición por síntesis):**

| Determinante | Esquema |
|---|---|
| nro_socio | `Socio(nro_socio, nombre_socio, domicilio)` |
| cod_libro | `Libro(cod_libro, titulo, autor)` |
| autor | `Autor(autor, nacionalidad_autor)` |
| nro_socio, cod_libro, fecha_retiro | `Prestamo(nro_socio, cod_libro, fecha_retiro, fecha_vence)` |

`Prestamo` contiene la clave, así que la descomposición es sin pérdida. Cada esquema tiene un único determinante, que es su clave, así que todos están en **FNBC**. No hay DMV, así que también están en 4FN.

**Verificación de la 3FN en `Libro`:** antes de separar `Autor`, `Libro(cod_libro, titulo, autor, nacionalidad_autor)` violaba la 3FN por la transitividad cod_libro → autor → nacionalidad_autor. Por eso aparece la tabla `Autor`.

---

## 5.10 Desnormalización

A veces se **viola a propósito** una forma normal por rendimiento: se guarda el total de una factura (un atributo derivado), o se copia el nombre del cliente en la factura para no hacer joins en los reportes.

- **Ventaja:** menos joins, lecturas más rápidas.
- **Costo:** redundancia que hay que mantener consistente, con triggers o en la aplicación.
- **Regla:** primero normalizar, después desnormalizar **con medición y documentación**. Nunca diseñar desnormalizado por descuido.

Las bases NoSQL (unidad 17) hacen de esta idea su principio de diseño.

---

## Trampas frecuentes

- **"El cumplimiento de una FN por parte de una relación es independiente del cumplimiento o no de las FN por otras relaciones de la misma base"**: **verdadero**. La forma normal es una propiedad de **cada** relación con sus dependencias.
- **"En `empleado(Legajo, Nombre, Apellido, Telefono)`, donde un empleado puede tener más de un teléfono, la clave será Legajo"**: **falso**. Si hay varios teléfonos por empleado, Legajo no identifica la fila: la clave sería {Legajo, Telefono}. Y el diseño correcto separa los teléfonos en otra tabla.
- **"Una relación en FNBC no tiene redundancia"**: falso en general. Puede tener redundancia por DMV, que es lo que ataca la 4FN.
- **"Para pasar a 2FN alcanza con que la clave sea simple"**: con clave simple (y 1FN), **sí** se está en 2FN. Pero eso no dice nada sobre la 3FN.
- **3FN vs. FNBC:** la diferencia está **solo** en las DF cuyo lado derecho es un atributo primo.
- **Normalizar ≠ partir todo:** cada descomposición tiene que ser **sin pérdida**.

---

## Autoevaluación

<details>
<summary>1. R(A, B, C, D) con F = {AB → C, C → D}. ¿En qué forma normal está?</summary>

Clave: {A, B}, porque A y B son de clase I y $AB^+ = ABCD$. No hay dependencias parciales (C y D no dependen ni de A sola ni de B sola), así que está en 2FN. C → D es transitiva: C no es superclave y D no es primo. **Está en 2FN pero no en 3FN.** Se descompone en (A, B, C) y (C, D).
</details>

<details>
<summary>2. R(A, B, C) con F = {AB → C, C → B}. ¿3FN? ¿FNBC?</summary>

Claves: {A, B} y {A, C}. C → B: C no es superclave, pero B es primo, así que está en **3FN**. **No** está en FNBC. Descomponer en (C, B) y (A, C) pierde la dependencia AB → C.
</details>

<details>
<summary>3. ¿La descomposición de R(A, B, C) en (A, B) y (B, C) es sin pérdida si F = {A → B}?</summary>

El común es B. ¿B → AB o B → BC? $B^+ = \{B\}$: **no**. Es **con pérdida**. En cambio (A, B) y (A, C) sí sería sin pérdida, porque A → AB.
</details>

<details>
<summary>4. Un curso tiene varios docentes y varios libros de texto, independientes entre sí. ¿Qué dependencia hay en Curso(curso, docente, libro) y cómo se normaliza?</summary>

curso ↠ docente | libro (una DMV, o dependencia jerárquica). Está en FNBC pero no en 4FN. Se descompone en (curso, docente) y (curso, libro).
</details>
