# Unidad 2 · El modelo relacional

> **Clase de la cátedra:** Clase 1 (Algorry) y la parte de claves foráneas de la Clase 2.
> **Lecturas:** Silberschatz cap. 2 · Ramakrishnan cap. 3 · Elmasri cap. 5 · Date, capítulos de relaciones e integridad · Codd (1970).

**Objetivos de la unidad**

- Manejar con precisión el vocabulario formal: dominio, atributo, esquema, tupla, instancia, grado y cardinalidad.
- Entender por qué una relación es un **conjunto** y qué consecuencias tiene.
- Distinguir superclave, clave candidata, clave primaria y clave foránea.
- Conocer las restricciones de integridad y las acciones referenciales.

---

## 2.1 ¿Qué es el modelo relacional?

> "Modelo formal que representa los datos mediante el uso de **tablas** y prescribe una forma de **administrarlos**". (Cátedra)

Lo propuso Edgar F. Codd en 1970, cuando trabajaba en IBM. Que sea **formal** significa que está apoyado en matemática (teoría de conjuntos y lógica de predicados). Eso permite razonar sobre los diseños con definiciones precisas, como las dependencias funcionales y las formas normales, y no solo con intuición.

El modelo tiene **tres aspectos**:

| Aspecto | Qué define | Dónde se estudia |
|---|---|---|
| **Estructura** | Cómo se organizan los datos: relaciones, atributos, dominios, tuplas. | Esta unidad |
| **Integridad** | Qué reglas deben cumplir los datos: claves, claves foráneas, dominios. | Esta unidad y la 7 |
| **Manipulación** | Cómo se consultan y modifican: álgebra relacional, cálculo relacional, SQL. | Unidades 6 y 8 |

---

## 2.2 Elementos de la estructura

Usamos el ejemplo de la cátedra:

**asignado**(PILOTO, VUELO, HORA, FECHA)

| PILOTO | VUELO | HORA | FECHA |
|---|---|---|---|
| Perez | 528 | 1030 | 10-03-2005 |
| Juarez | 349 | 1250 | 10-03-2005 |
| Smith | 342 | 1340 | 10-03-2005 |
| Gasquet | 879 | 0120 | 11-03-2005 |

### Dominio

Un **dominio** $D$ es un conjunto de valores atómicos posibles. Ejemplos: los enteros, las cadenas de hasta 30 caracteres, las fechas válidas, $\{\text{'M'}, \text{'F'}\}$. Un dominio puede ser finito o infinito.

### Atributo

Un **atributo** $A$ es el nombre de un rol que cumple un dominio en una relación. Cada atributo tiene un dominio asociado, $\text{dom}(A)$. Por ejemplo, $\text{dom}(\text{PILOTO}) = \text{string}$ y $\text{dom}(\text{VUELO}) = \text{integer}$.

Dos atributos pueden compartir dominio y significar cosas distintas. `fecha_alquiler` y `fecha_devolucion` comparten el dominio "fechas", pero no son lo mismo.

### Esquema de relación

Un **esquema de relación** $R$ es un nombre más un conjunto de atributos: $R(A_1, A_2, \ldots, A_n)$. Es la **estructura**, la "cabecera" de la tabla, y cambia muy poco en el tiempo.

### Tupla

Una **tupla** $t$ sobre el esquema $R$ es una función que a cada atributo le asigna un valor de su dominio:

$$
t(A) \in \text{dom}(A) \quad \text{para todo } A \in R
$$

En el ejemplo, la primera tupla cumple $t(\text{PILOTO}) = \text{"Perez"}$ y $t(\text{HORA}) = 1030$. Es una **fila** de la tabla.

### Instancia de relación

Una **instancia de relación** $r(R)$ es un **conjunto** de tuplas sobre $R$. Formalmente, es un subconjunto del producto cartesiano de los dominios:

$$
r(R) \subseteq \text{dom}(A_1) \times \text{dom}(A_2) \times \cdots \times \text{dom}(A_n)
$$

Es el **contenido** de la tabla en un momento dado, y cambia con cada `INSERT`, `UPDATE` o `DELETE`.

### Grado y cardinalidad

- **Grado** (o aridad): cantidad de **atributos** del esquema. `asignado` tiene grado 4.
- **Cardinalidad**: cantidad de **tuplas** de la instancia. `asignado` tiene cardinalidad 4 en este momento.

> **Ojo:** "cardinalidad" significa otra cosa en el modelo Entidad-Interrelación (1:1, 1:N, N:M). En el modelo relacional es la cantidad de filas.

### Equivalencia de términos

| Modelo relacional (formal) | Tabla (informal) | Archivos (físico) |
|---|---|---|
| Relación | Tabla | Archivo |
| Tupla | Fila | Registro |
| Atributo | Columna | Campo |
| Dominio | Tipo de dato (con restricciones) | Tipo |
| Grado | Cantidad de columnas | |
| Cardinalidad | Cantidad de filas | |

---

## 2.3 Características de las relaciones

Como una relación es un **conjunto** de tuplas y cada tupla es una función, se deducen seis propiedades (cátedra):

1. **Los valores son atómicos.** Cada celda contiene un único valor indivisible "a criterio del diseño". No se guarda `"Córdoba, La Rioja"` en una celda de ciudad. Esta es la Primera Forma Normal (unidad 5).
2. **Cada tupla es única.** Un conjunto no tiene elementos repetidos. Por eso toda relación tiene al menos una clave: en el peor caso, todos sus atributos juntos.
3. **Los valores de un atributo son todos del mismo dominio.** Un nombre no puede ser un número y una edad no puede ser negativa.
4. **El orden de los atributos no es significativo.** Como una tupla es una función de atributos a valores, `(PILOTO=Perez, VUELO=528)` y `(VUELO=528, PILOTO=Perez)` son la misma tupla.
5. **El orden de las tuplas no es significativo.** Un conjunto no tiene orden. Por eso, en SQL, si no se pone `ORDER BY` no hay ninguna garantía sobre el orden del resultado.
6. **Cada atributo tiene un nombre único** dentro de la relación.

> **Teoría vs. SQL:** las tablas de SQL **no** son exactamente relaciones. SQL trabaja con **multiconjuntos** (*bags*): una tabla sin clave primaria puede tener filas duplicadas, y un `SELECT` devuelve duplicados salvo que se use `DISTINCT`. Esa es la diferencia entre `UNION` (elimina duplicados) y `UNION ALL` (los conserva).

---

## 2.4 Valores nulos

`NULL` es un **marcador** que indica la ausencia de valor. No es un valor del dominio: no es 0, ni cadena vacía, ni falso. Puede significar:

- **Desconocido**: el cliente tiene fecha de nacimiento, pero no la sabemos.
- **No aplicable**: un soltero no tiene "nombre del cónyuge".
- **Todavía no existe**: un alquiler aún no devuelto no tiene `return_date`.

Los nulos complican las consultas porque introducen una lógica de **tres valores** (verdadero, falso, desconocido): `NULL = NULL` no da verdadero, da desconocido. Se profundiza en la unidad 8.

El diseño intenta **minimizar los nulos**. Un atributo que es nulo en la mayoría de las filas suele indicar que debería ir a otra tabla.

---

## 2.5 Claves

### Superclave

Un conjunto de atributos $X \subseteq R$ es **superclave** si no puede haber dos tuplas distintas con los mismos valores en $X$:

$$
t_1[X] = t_2[X] \implies t_1 = t_2
$$

En `asignado`, si un piloto no puede tener dos vuelos a la misma hora del mismo día, entonces {PILOTO, HORA, FECHA} es superclave. También lo son {PILOTO, HORA, FECHA, VUELO} y cualquier otro conjunto que la contenga.

### Clave candidata

Una **clave** (o clave candidata) es una superclave **mínima**: si se le quita cualquier atributo, deja de ser superclave. La definición formal de la cátedra, usando dependencias funcionales (unidad 4):

> Dado un esquema $R$ y un conjunto de dependencias funcionales $F$, $X \subseteq R$ es **clave** de $R$ si:
> 1. $X \to R$ ($X$ determina todos los atributos), y
> 2. no existe ningún $Z \subset X$ tal que $F \models Z \to R$ (**condición de minimalidad**).

**En criollo:** una clave es el conjunto de atributos que identifica a toda la tupla, y además es el **mínimo** conjunto que lo logra.

**Ejemplo** (de tu apunte): `Auto(Patente, NroChasis, NroMotor, NroLote, Marca, Modelo)`.

- {Patente} es clave: identifica al auto y no se puede achicar.
- {NroChasis} también es clave, y {NroMotor} también, si no se cambia el motor.
- {Patente, NroChasis} es superclave pero **no** clave, porque no es mínima.
- {NroLote} no es clave: muchos autos salen del mismo lote.

### Clave primaria, alternativas y atributos primos

- **Claves candidatas:** todas las claves de la relación. En el ejemplo: {Patente}, {NroChasis} y {NroMotor}.
- **Clave primaria (PK):** la candidata elegida por el diseñador como identificador principal. Se subraya. Criterios: que no cambie nunca, que sea corta y que no tenga nulos.
- **Claves alternativas:** las candidatas que no se eligieron. En SQL se declaran con `UNIQUE`.
- **Atributos primos (primarios):** los que forman parte de **alguna** clave candidata. Importa para la 2FN y la 3FN.

### Claves simples, compuestas, naturales y subrogadas

- **Simple:** un solo atributo, como `customer_id`.
- **Compuesta:** varios atributos, como `film_actor(actor_id, film_id)`.
- **Natural:** tiene significado en el mundo real, como el DNI o la patente.
- **Subrogada** (*surrogate*): un identificador artificial sin significado, generalmente `AUTO_INCREMENT`. Sakila usa claves subrogadas en casi todas las tablas.

Las claves subrogadas son estables y cortas, y no dependen de reglas externas (un DNI puede cambiar o repetirse entre países). Como contrapartida, **no impiden duplicados lógicos**: con un `id` autonumérico se puede cargar dos veces el mismo cliente. Por eso conviene declarar también un `UNIQUE` sobre la clave natural cuando exista.

---

## 2.6 Clave foránea

> Cuando un atributo o conjunto de atributos $X$ de una relación $R$ contiene valores de los atributos clave (primaria o candidata) $K$ de una relación $S$, se dice que $X$ en $R$ es **clave foránea** de $S$. Constituye una restricción al dominio de $X$: no puede tomar valores que no existan en alguna tupla de $S$ en $K$. (Cátedra)

```mermaid
erDiagram
    DEPARTAMENTO ||--o{ EMPLEADO : "trabaja en"
    DEPARTAMENTO {
        int depid PK
        string denom
        decimal presup
    }
    EMPLEADO {
        int empid PK
        string nombre
        int depid FK "referencia a DEPARTAMENTO.depid"
    }
```

Reglas importantes:

- La FK apunta a una **clave** (primaria o candidata/`UNIQUE`) de la tabla referenciada, nunca a un atributo cualquiera.
- La FK y la clave referenciada deben tener **el mismo dominio**, aunque el nombre puede ser distinto.
- La FK **puede ser nula**, salvo que se declare `NOT NULL`. Un empleado sin departamento tiene `depid = NULL`, y eso no viola la integridad referencial.
- Una tabla puede referenciarse **a sí misma**. Por ejemplo, `Empleado(legajo, nombre, legajo_jefe)`, donde `legajo_jefe` es FK a `Empleado.legajo`.
- Una tabla puede tener **varias** FK, incluso varias hacia la misma tabla (por ejemplo, `vuelo(origen, destino)`, ambas hacia `aeropuerto`).

---

## 2.7 Restricciones de integridad

Son reglas que **toda instancia válida** debe cumplir. El SGBD rechaza cualquier operación que las viole.

| Restricción | Regla | Cómo se declara en SQL |
|---|---|---|
| **De dominio** | Cada valor pertenece al dominio del atributo. | Tipo de dato, `NOT NULL`, `CHECK`, `ENUM` |
| **De clave** (unicidad) | No hay dos tuplas con el mismo valor de clave. | `PRIMARY KEY`, `UNIQUE` |
| **De entidad** | La clave primaria no puede ser nula, porque si no, no identifica. | `PRIMARY KEY` implica `NOT NULL` |
| **Referencial** | Todo valor no nulo de una FK existe como clave en la tabla referenciada. | `FOREIGN KEY ... REFERENCES` |
| **Semánticas** (reglas de negocio) | Cualquier otra regla del dominio: "el sueldo no supera al del jefe", "máximo 5 libros prestados". | `CHECK`, triggers, procedimientos almacenados |

### Acciones referenciales

¿Qué pasa si se borra o modifica una fila **referenciada** por otras? Por ejemplo, se borra el departamento 2 y hay empleados con `depid = 2`. Se define por FK, por separado para `ON DELETE` y `ON UPDATE`:

| Acción | Efecto al borrar o modificar la fila padre | Cuándo usarla |
|---|---|---|
| `RESTRICT` / `NO ACTION` | Rechaza la operación si hay filas hijas. Es la opción **por defecto**. | Casi siempre: evita borrados accidentales. |
| `CASCADE` | Propaga: borra (o actualiza) también las filas hijas. | Entidades débiles, como las líneas de una factura. |
| `SET NULL` | Pone la FK de las hijas en `NULL`. Requiere que la FK admita nulos. | Relaciones opcionales: el empleado queda "sin departamento". |
| `SET DEFAULT` | Pone el valor por defecto. **InnoDB no lo soporta.** | Raro. |

Ejemplo: `departamento(depid=2)` tiene dos empleados.

```sql
DELETE FROM departamento WHERE depid = 2;
-- RESTRICT  -> ERROR 1451: Cannot delete or update a parent row
-- CASCADE   -> se borran el departamento y sus 2 empleados
-- SET NULL  -> se borra el departamento; los 2 empleados quedan con depid = NULL
```

---

## 2.8 Esquema de base de datos relacional

- **Esquema de base de datos:** el conjunto de esquemas de relación más las restricciones de integridad.
- **Instancia de base de datos** (o estado): el conjunto de instancias de todas sus relaciones en un momento dado.

Se acostumbra dibujar el esquema con las FK como flechas. El esquema completo de Sakila está en el [Apéndice A](A%20-%20Base%20de%20datos%20Sakila.md).

---

## 2.9 Las 12 reglas de Codd (breve)

En 1985 Codd publicó 12 reglas (más la regla 0) para decidir si un SGBD es "verdaderamente relacional". Las más citadas:

| Regla | Idea |
|---|---|
| 1. Información | Todo dato se representa como valores en tablas. |
| 2. Acceso garantizado | Cada valor es accesible por nombre de tabla, valor de clave primaria y nombre de columna. |
| 3. Tratamiento sistemático de nulos | Existe un marcador `NULL` independiente del tipo. |
| 4. Catálogo relacional | Los metadatos se consultan con el mismo lenguaje que los datos. En MySQL, `information_schema`. |
| 5. Sublenguaje completo | Un lenguaje (SQL) para definición, manipulación, integridad, autorización y transacciones. |
| 8 y 9. Independencia física y lógica | Las aplicaciones no cambian si cambia el almacenamiento o (dentro de lo posible) el esquema lógico. |
| 10. Independencia de integridad | Las restricciones se definen en el catálogo, no en los programas. |

---

## Trampas frecuentes

- **Grado ≠ cardinalidad.** Grado son columnas; cardinalidad son filas.
- **"Cada tupla es una instancia de un esquema de relación"**: es una imprecisión. La tupla es un **elemento** de la instancia; la instancia es el conjunto de tuplas.
- **Una FK no tiene por qué apuntar a la PK**: puede apuntar a cualquier clave candidata (`UNIQUE`). Y puede ser nula.
- **"El operador de un JOIN siempre debe vincular tablas por una FK"**: **falso**. Un join puede usar cualquier condición (`ON a.x > b.y`). La FK es solo el caso más común.
- **Superclave ≠ clave.** Toda clave es superclave, pero no al revés: falta la minimalidad.

---

## Autoevaluación

<details>
<summary>1. Una tabla tiene 7 columnas y 1500 filas. ¿Cuál es su grado y cuál su cardinalidad?</summary>

Grado 7, cardinalidad 1500.
</details>

<details>
<summary>2. ¿Por qué toda relación tiene al menos una clave?</summary>

Porque una relación es un conjunto y no tiene tuplas repetidas. Entonces el conjunto de **todos** los atributos es superclave, y achicándolo hasta que sea mínimo se obtiene una clave.
</details>

<details>
<summary>3. En `Inscripcion(legajo, materia, fecha, nota)` un alumno puede rendir la misma materia varias veces en fechas distintas. ¿Cuál es la clave?</summary>

{legajo, materia, fecha}. {legajo, materia} no alcanza, porque se repite en cada intento.
</details>

<details>
<summary>4. Se quiere borrar una factura y que se borren sus renglones. ¿Qué acción referencial va en la FK de `renglon` hacia `factura`?</summary>

`ON DELETE CASCADE`.
</details>

<details>
<summary>5. ¿Puede una FK valer NULL? ¿Viola la integridad referencial?</summary>

Sí puede, salvo que se declare `NOT NULL`. No la viola: la integridad referencial solo exige que los valores **no nulos** existan en la tabla referenciada.
</details>
