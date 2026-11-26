# Unidad 15 · Control de concurrencia

> **Clase de la cátedra:** Clase 10 (Algorry), segunda parte: concurrencia, anomalías, serialización, *locking*, cierre de dos fases y bloqueos (*deadlocks*). "Concurrencia" del complemento 2021 (Páez).
> **Lecturas:** **Ramakrishnan caps. 16 y 17** (la clase sigue su notación) · Silberschatz cap. 15 · Elmasri cap. 18 · Eswaran et al. (1976) · Berenson et al. (1995), "A Critique of ANSI SQL Isolation Levels" · Kleppmann, cap. 7.

**Objetivos de la unidad**

- Entender por qué el entrelazado de transacciones puede producir resultados incorrectos, y reconocer cada anomalía.
- Decidir si una ejecución es **serializable** con el **grafo de precedencia**.
- Dominar los cierres (*locks*) y el **protocolo de dos fases** (2PL).
- Detectar y prevenir *deadlocks*.
- Conocer los niveles de aislamiento de SQL y cómo los implementa InnoDB.

---

## 15.1 ¿Qué es la concurrencia?

> **Concurrencia:** proceso por el que dos o más transacciones ejecutan acciones sobre **algún o algunos ítems en común** de una base de datos. (Cátedra)

Lo que define la concurrencia es acceder simultáneamente **a un mismo dato**, no solo a la base. Dos usuarios que consultan tablas distintas al mismo tiempo no generan ningún problema de concurrencia. Por eso "la concurrencia se produce cada vez que dos usuarios acceden simultáneamente a la base de datos" es **falso**.

### ¿Por qué permitir ejecuciones entrelazadas?

Ejecutar las transacciones **una detrás de otra** (en serie) sería siempre correcto, pero:

- Mientras una transacción espera al disco, la CPU podría atender a otra: **más rendimiento** (*throughput*).
- Una transacción corta no debería esperar a que termine una larga: **mejor tiempo de respuesta**.

El objetivo del control de concurrencia es **permitir el entrelazado sin perder la corrección**.

---

## 15.2 El problema

> El orden en que se entrelazan las acciones de dos o más transacciones que afectan a un mismo ítem **influye en el resultado final** de las ejecuciones. (Cátedra)

**Ejemplo de la cátedra.** Saldos iniciales: A = 500, B = 500, C = 0 (total 1.000).

- **T1:** transferir \$100 de A a B: `SA ← A; A ← SA − 100; SB ← B; B ← SB + 100`.
- **T2:** transferir \$200 de B a C: `SB ← B; B ← SB − 200; SC ← C; C ← SC + 200`.

Los valores entre paréntesis son el resultado de cada paso.

| Ejecución 1 (serial) | Ejecución 2 (entrelazada) | Ejecución 3 (entrelazada) |
|---|---|---|
| T1 SA ← A (500) | T1 SA ← A (500) | T1 SA ← A (500) |
| T1 A ← SA − 100 (A = 400) | T2 SB ← B (500) | T2 SB ← B (500) |
| T1 SB ← B (500) | T1 A ← SA − 100 (A = 400) | T1 A ← SA − 100 (A = 400) |
| T1 B ← SB + 100 (B = 600) | T2 B ← SB − 200 (B = 300) | T1 SB ← B (**500**) |
| T2 SB ← B (600) | T1 SB ← B (**300**) | T2 B ← SB − 200 (B = 300) |
| T2 B ← SB − 200 (B = 400) | T2 SC ← C (0) | T1 B ← SB + 100 (**B = 600**) |
| T2 SC ← C (0) | T1 B ← SB + 100 (B = 400) | T2 SC ← C (0) |
| T2 C ← SC + 200 (C = 200) | T2 C ← SC + 200 (C = 200) | T2 C ← SC + 200 (C = 200) |
| **A=400, B=400, C=200 ✓** | **A=400, B=400, C=200 ✓** | **A=400, B=600, C=200 ✗** (total 1.200) |

- **Ejecución 2:** está entrelazada pero es **correcta**: equivale a la serial.
- **Ejecución 3:** T1 leyó B **antes** de que T2 lo modificara y lo escribió **después**, pisando el cambio de T2. La resta de 200 se perdió y "aparecieron" \$200.

---

## 15.3 Las anomalías

### En la notación de operaciones (cátedra / Ramakrishnan)

Las anomalías surgen de **conflictos** entre operaciones de transacciones distintas sobre el mismo ítem:

**1. Leer datos que no han recibido commit** (lectura sucia, conflicto WR, *dirty read*):

```text
T1: R(A), W(A),                       R(B), W(B), Rollback
T2:             R(A), W(A), Commit
```

T2 leyó y usó un valor de A que T1 después **deshizo**. T2 confirmó sobre datos que "nunca existieron".

**2. Lecturas no repetibles** (conflicto RW, *unrepeatable read*):

```text
T1: R(A),                         R(A), W(A), Commit
T2:       R(A), W(A), Commit
```

T1 lee A dos veces y obtiene **valores distintos** sin haberlo modificado.

**3. Sobrescritura de datos no confirmados** (conflicto WW, actualización perdida, *lost update*):

```text
T1: W(A),                        W(B), Commit
T2:       W(A), W(B), Commit
```

Al final, A tiene el valor de T2 y B el de T1: una mezcla que **ninguna ejecución serial** produce.

### Con números (Páez)

**Problema 1, actualización perdida.** A = 100. T1 resta 10 y T2 suma 50. Ambas leen 100; T1 escribe 90 y T2 escribe 150. **Resultado: 150; el correcto es 140.**

**Problema 2, dependencia no confirmada o lectura sucia** (*read uncommitted*). T1 escribe A = 90 (100 − 10), sin confirmar. T2 lee 90 y escribe 140. T1 hace **rollback**: A vuelve a 100, y la suma de T2 se pierde, o T2 confirmó un valor calculado sobre un dato inexistente. **Correcto: 150.**

**Problema 3, análisis inconsistente o suma incorrecta.** A = 40 y B = 30 (total 70). T1 suma A + B: lee A = 40. Entretanto, T2 transfiere 20 de A a B (A = 20, B = 50) y confirma. T1 lee B = 50. **Suma = 90 en lugar de 70.**

### Fantasmas (*phantoms*)

T1 ejecuta `SELECT COUNT(*) FROM rental WHERE customer_id = 1` y obtiene 32. T2 **inserta** un alquiler nuevo para ese cliente y confirma. T1 repite la consulta y obtiene 33. No cambió ninguna fila que T1 leyó: **apareció** una nueva. Bloquear las filas existentes no alcanza para evitarlo.

---

## 15.4 Corrección: serializabilidad

### Supuestos de correctitud (cátedra)

Una ejecución es correcta cuando:

1. Es de **una sola transacción**, o
2. Es una ejecución **serial** (no entrelazada) de varias transacciones, o
3. Es una ejecución **entrelazada equivalente** (que produce los mismos resultados) a una serial.

El punto 3 es clave: **no se exige ejecutar en serie**. Por eso "el supuesto de correctitud establece que solo se pueden ejecutar las operaciones de modo serial y nunca entrelazadas" es **falso**.

### Definiciones

- **Planificación** (*schedule*, plan, historia): el orden en que se intercalan las operaciones de un conjunto de transacciones, respetando el orden interno de cada una.
- **Planificación serial:** las transacciones se ejecutan completas, una detrás de otra.

> **Serialización:** una ejecución concurrente de un conjunto de transacciones es **serializable** si produce **el mismo resultado (estado y salidas)** que **una** ejecución serial de las mismas transacciones. (Cátedra)

No importa **cuál** orden serial (T1 antes que T2 o al revés): basta con que sea equivalente a **alguno**. Por eso "serializable significa que las transacciones se ejecutan una después de la otra y no de forma entrelazada" es **falso**.

### Conflictos

> Dos operaciones están **en conflicto** si (1) pertenecen a **transacciones distintas**, (2) operan sobre **el mismo ítem** y (3) **al menos una es una escritura**.

| Par | ¿Conflicto? | Por qué |
|---|---|---|
| R(A) – R(A) | **No** | Leer no cambia nada; el orden es indistinto |
| R(A) – W(A) | Sí | El valor leído depende del orden |
| W(A) – R(A) | Sí | |
| W(A) – W(A) | Sí | El valor final depende del orden |
| Operaciones sobre ítems distintos | No | |

Dos operaciones **sin** conflicto se pueden **intercambiar** de lugar sin cambiar el resultado. Una planificación es **serializable por conflictos** si, intercambiando operaciones adyacentes que no están en conflicto, se puede transformar en una serial.

### El test: grafo de precedencia

```text
función es_serializable(planificación S):
    G ← grafo con un nodo por transacción
    para cada par de operaciones (p de Ti, q de Tj) en conflicto, con i ≠ j, y p antes que q en S:
        agregar arco Ti → Tj           -- "Ti debe ir antes que Tj"
    si G no tiene ciclos:
        devolver "serializable; un orden serial equivalente = cualquier orden topológico de G"
    si no:
        devolver "NO serializable por conflictos"
```

**Ejemplo de la cátedra, "ejecución cíclica" (no serializable):**

```text
T1: R(A), W(A),                          R(B), W(B)
T2:              R(A), W(A), R(B), W(B)
```

- Sobre A: W(A) de T1 está antes que R(A) de T2, así que **T1 → T2**.
- Sobre B: W(B) de T2 está antes que R(B) de T1, así que **T2 → T1**.

```mermaid
flowchart LR
    T1(("T1")) -->|"A: W1(A) antes de R2(A)"| T2(("T2"))
    T2 -->|"B: W2(B) antes de R1(B)"| T1
```

Hay un **ciclo**: "la salida de T1 depende de T2 y viceversa". No existe orden serial equivalente. Por eso "toda transacción (ejecución) puede ser serializada" es **falso**.

**Ejecución 3 del ejemplo de las cuentas:** T1 lee B antes de que T2 lo escriba (T1 → T2) y T2 lee B antes de que T1 lo escriba (T2 → T1). Ciclo: no serializable. ✓

### Recuperabilidad (complemento)

Además de serializable, una planificación debería ser:

- **Recuperable:** si T2 leyó algo escrito por T1, T2 no confirma antes que T1. Si no, al abortar T1 habría que deshacer una transacción ya confirmada, lo que es imposible.
- **Sin abortos en cascada** (*cascadeless*): solo se leen datos **confirmados**. Si no, al abortar T1 hay que abortar todas las que leyeron de ella, y todas las que leyeron de esas.
- **Estricta:** no se lee **ni se escribe** un ítem escrito por una transacción no confirmada. Facilita la recuperación con UNDO (unidad 14).

---

## 15.5 Bloqueos (*locking*)

> El **locking** permite que una transacción **cierre** un ítem y no permita que otra transacción acceda a él hasta que la primera lo libere. (Cátedra)

### Tipos de cierre

| Cátedra | Nombre usual | Permite | Se pide para |
|---|---|---|---|
| **RL** (*read lock*) | **S** (compartido, *shared*) | Que otras también lean | Leer |
| **WL** (*write lock*) | **X** (exclusivo) | Que nadie más lea ni escriba | Escribir |

> **Conflicto:** un cierre está en conflicto con otro si **uno de ellos es de escritura**. (Cátedra)

**Matriz de compatibilidad** (¿se puede conceder el cierre pedido si otra transacción ya tiene el cierre existente?):

| Pedido \ Existente | S (lectura) | X (escritura) |
|---|---|---|
| **S** (lectura) | ✓ compatible | ✗ espera |
| **X** (escritura) | ✗ espera | ✗ espera |

### Exclusión mutua (cátedra)

1. Una transacción **no puede leer ni escribir** un ítem hasta no haber obtenido un cierre sobre él.
2. Una transacción que pide un cierre que **está en conflicto** con uno existente **debe esperar** hasta que la primera lo libere.

El **gestor de cierres** (*lock manager*) mantiene una **tabla de cierres**: para cada ítem, qué transacciones tienen cierres de qué tipo, y una **cola** de las que esperan.

### Cerrar no alcanza

Si T1 hace `X(A), W(A), liberar(A)` y después `X(B), W(B), liberar(B)`, en el medio T2 puede hacer `X(A), W(A), X(B), W(B)`... y volvemos a la ejecución cíclica. **Hace falta una regla sobre *cuándo* liberar.**

---

## 15.6 El protocolo de cierre de dos fases (2PL)

> **Cierre de dos fases:** protocolo que **garantiza la serialización** de cualquier ejecución. **Ninguna transacción puede hacer una operación de cierre una vez que ha liberado algún ítem** que había cerrado. (Cátedra)

Así, la vida de cada transacción tiene **dos fases**:

1. **Crecimiento** (adquisición): los cierres van aumentando sin liberarse ninguno.
2. **Reducción** (liberación): los cierres se van liberando sin pedir ninguno nuevo.

```text
cantidad de
cierres
   │            punto de cierre (lock point)
   │              ╭──────╮
   │            ╭─╯      ╰──╮
   │         ╭──╯           ╰──╮
   │      ╭──╯                 ╰──╮
   │   ╭──╯                       ╰──╮
   └───┴─── CRECIMIENTO ──┴── REDUCCIÓN ─┴────► tiempo
```

**¿Por qué garantiza la serializabilidad?** (Idea de la prueba.) Se ordenan las transacciones por su **punto de cierre**, el momento en que tienen todos sus cierres. Si hay un arco Ti → Tj en el grafo de precedencia, Tj tuvo que esperar a que Ti **liberara** un ítem. Como Ti ya estaba liberando, ya había pasado su punto de cierre, así que el punto de Ti es anterior al de Tj. Un ciclo exigiría que el punto de cierre de una transacción fuera anterior a sí mismo: imposible. Por lo tanto **no hay ciclos**.

### Variantes que usan los motores reales

| Variante | Regla adicional | Ventaja |
|---|---|---|
| **2PL básico** | La de arriba | Garantiza la serializabilidad |
| **2PL estricto** | Los cierres **exclusivos (X)** se mantienen **hasta el commit o abort** | Evita lecturas sucias y abortos en cascada (planificaciones estrictas) |
| **2PL riguroso** | **Todos** los cierres se mantienen hasta el commit o abort | Más simple: el orden serial equivalente es el orden de los commits |

InnoDB usa una forma de **2PL estricto**, combinada con MVCC para las lecturas comunes.

> **El 2PL NO evita los deadlocks.** "Resolver la concurrencia por el método de dos fases puede derivar en un deadlock" es **verdadero**: el 2PL hace esperar a las transacciones, y dos que se esperan mutuamente quedan bloqueadas. El preguntero que circula da esta afirmación como falsa: **está mal**. Que el tema siguiente en la clase de la cátedra sea justamente "Bloqueos (*deadlocks*)" lo confirma.

---

## 15.7 Bloqueos mutuos (*deadlocks*)

> Se producen cuando dos o más transacciones **se bloquean mutuamente** para continuar con sus ejecuciones. (Cátedra.) También se les dice abrazo mortal o interbloqueo.

```text
T1: X(A)                X(B)  ← espera a T2
T2:        X(B)   X(A)        ← espera a T1     ⇒ ninguna puede seguir
```

### Técnica 1: detección (grafo de espera)

> Se crea un **grafo de espera** (*wait-for graph*): los **nodos** son transacciones, y hay un **arco de Ti a Tj si Ti espera que Tj libere un cierre**. Periódicamente se controla si hay **ciclos** en el grafo. (Cátedra)

Si hay un ciclo, se elige una **víctima** (por ejemplo, la que hizo menos trabajo), se la aborta y se liberan sus cierres.

**Ejemplo de la cátedra** (en el orden temporal de la diapositiva):

```text
T1: RL(A), R(A),               RL(B)
T2:              WL(B), W(B),               WL(C)
T3:                           RL(C), R(C),         WL(A)
T4:                                                       WL(B)
```

| Pedido | ¿Se concede? | Arco |
|---|---|---|
| T1 RL(A) | Sí | |
| T2 WL(B) | Sí | |
| T1 RL(B) | No: T2 tiene WL(B) | **T1 → T2** |
| T3 RL(C) | Sí | |
| T2 WL(C) | No: T3 tiene RL(C) | **T2 → T3** |
| T3 WL(A) | No: T1 tiene RL(A) | **T3 → T1** |
| T4 WL(B) | No: T2 tiene WL(B) | **T4 → T2** |

```mermaid
flowchart LR
    T1(("T1")) --> T2(("T2"))
    T2 --> T3(("T3"))
    T3 --> T1
    T4(("T4")) --> T2
```

Hay un **ciclo T1 → T2 → T3 → T1: deadlock**. T4 espera, pero no forma parte del ciclo: cuando se aborte una víctima del ciclo, eventualmente avanza.

### Técnica 2: prevención con *timestamps*

> Se asignan **prioridades basadas en timestamps**: más vieja = mayor prioridad. Suponiendo que **Ti quiere un cierre que Tj mantiene**, hay dos políticas. (Cátedra)

| Política (cátedra) | Si Ti tiene **mayor** prioridad (es más vieja) | Si Ti tiene **menor** prioridad (es más nueva) |
|---|---|---|
| **Espera-muere** (*wait-die*) | Ti **espera** | Ti **aborta** ("muere") |
| **Mata-espera** (*wound-wait*) | **Tj aborta** (Ti la "hiere") | Ti **espera** |

- En ambas, las esperas van siempre en **una sola dirección** de prioridad, así que **no pueden formarse ciclos**.
- **Las transacciones que recomienzan mantienen su timestamp** original (cátedra). Con el tiempo se vuelven las más viejas y terminan pasando: se evita la **inanición** (*starvation*).
- Desventaja: abortan transacciones que quizás nunca iban a formar un deadlock.

### Técnica 3: *timeout*

Si una transacción espera más de cierto tiempo, se aborta. Es simple, pero puede abortar sin necesidad o tardar en detectar. InnoDB combina detección (aborta la transacción "más chica" del ciclo, con error 1213) con `innodb_lock_wait_timeout` (50 segundos por defecto, error 1205).

---

## 15.8 Granularidad y fantasmas

- **Granularidad del cierre:** se puede cerrar una fila, una página, una tabla o toda la base. Un cierre más fino da más concurrencia pero más sobrecarga. Los cierres de **intención** (IS, IX) permiten combinar niveles: una transacción que va a cerrar filas marca primero la tabla con IX, y así otra que quiere cerrar la tabla entera se entera sin revisar todas las filas.
- **Fantasmas:** para evitarlos hay que cerrar **condiciones** (cierres de predicado) o **rangos del índice**. InnoDB usa ***gap locks*** y ***next-key locks***: cierra la fila y el "hueco" anterior en el índice, para que nadie inserte en el rango leído.

---

## 15.9 Otros enfoques (mención)

| Enfoque | Idea |
|---|---|
| **Ordenamiento por timestamps** | Cada ítem guarda el timestamp de la última lectura y escritura. Una operación que llegue "tarde" respecto del orden de los timestamps aborta. No hay esperas, así que no hay deadlocks. |
| **Optimista** (validación) | Se ejecuta sin cierres y, al confirmar, se valida que no hubo conflictos. Si los hubo, se aborta. Es bueno cuando los conflictos son raros. |
| **MVCC** (control multiversión) | Cada escritura crea una **versión nueva**. Los lectores leen una **instantánea** consistente (*snapshot*) sin bloquear ni ser bloqueados. Lo usan InnoDB (con los undo logs), PostgreSQL y Oracle. |

---

## 15.10 Niveles de aislamiento en SQL

Garantizar la serializabilidad completa tiene un costo. SQL permite **relajarla** a cambio de rendimiento:

| Nivel | Lectura sucia | Lectura no repetible | Fantasma |
|---|---|---|---|
| `READ UNCOMMITTED` | Posible | Posible | Posible |
| `READ COMMITTED` | **No** | Posible | Posible |
| `REPEATABLE READ` (**default en InnoDB**) | No | **No** | Posible según el estándar; InnoDB la evita en la mayoría de los casos |
| `SERIALIZABLE` | No | No | **No** |

```sql
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;
SELECT @@transaction_isolation;
```

### Cómo lo hace InnoDB

- **Lecturas consistentes** (un `SELECT` común): no toman cierres. Leen una **instantánea** (MVCC). En `REPEATABLE READ` la instantánea se toma en la primera lectura de la transacción, y todas las lecturas siguientes ven lo mismo.
- **Lecturas con cierre:** para leer **y después escribir** según lo leído.

```sql
SELECT ... FOR SHARE;     -- cierre S sobre las filas leídas (antes, LOCK IN SHARE MODE)
SELECT ... FOR UPDATE;    -- cierre X: nadie más puede modificarlas ni cerrarlas
```

- `UPDATE` y `DELETE` toman cierres X sobre las filas (y los huecos) que tocan, y los mantienen **hasta el commit** (2PL estricto).

### Ejemplo: evitar la actualización perdida en MySQL

```sql
-- Sesión 1                                  -- Sesión 2
START TRANSACTION;                           START TRANSACTION;
SELECT saldo FROM cuenta
 WHERE id = 'A' FOR UPDATE;   -- 100, X(A)
                                             SELECT saldo FROM cuenta
                                              WHERE id = 'A' FOR UPDATE;  -- ESPERA
UPDATE cuenta SET saldo = 90
 WHERE id = 'A';
COMMIT;                       -- libera X(A)
                                             -- ahora lee 90
                                             UPDATE cuenta SET saldo = 140 WHERE id = 'A';
                                             COMMIT;   -- resultado: 140 ✓
```

Sin `FOR UPDATE`, ambas leerían 100 (instantánea) y la sesión 2 escribiría 150: actualización perdida. Otra solución es hacer la operación atómica en una sola sentencia: `UPDATE cuenta SET saldo = saldo + 50 WHERE id = 'A'`.

---

## Trampas frecuentes (V/F)

| Afirmación | V/F |
|---|---|
| La concurrencia se produce cada vez que dos usuarios acceden simultáneamente a la base. | **F** (a un mismo dato) |
| Si dos transacciones acceden al mismo ítem al mismo tiempo, son concurrentes. | **V** |
| Serializable significa que las transacciones se ejecutan una tras otra, sin entrelazarse. | **F** |
| Una ejecución concurrente es serializable si produce el mismo resultado (estado) que una serial. | **V** |
| Una ejecución serializada entrelazada da el mismo resultado que si se ejecutaran de manera no entrelazada. | **V** |
| Toda ejecución de transacciones puede ser serializada. | **F** |
| La correctitud exige ejecutar las transacciones siempre en serie. | **F** |
| Hay conflicto si una transacción pide un cierre que otra tiene y uno de los dos es de escritura. | **V** |
| Un conflicto se produce siempre que una transacción quiere un dato que otra tiene cerrado. | **F** (lectura con lectura no es conflicto) |
| No hay conflicto si una quiere escritura y otra tiene un cierre de lectura. | **F** |
| Hay conflicto si una quiere lectura y otra tiene un cierre de escritura. | **V** |
| Los locks se usan para lograr la serialización de transacciones concurrentes. | **V** |
| El cierre de dos fases garantiza la serialización. | **V** |
| El método de dos fases puede producir deadlocks. | **V** |
| El manejo de la concurrencia no debe permitir que una transacción acceda a datos cerrados (en conflicto) por otra hasta que se liberen. | **V** |

---

## Autoevaluación

<details>
<summary>1. ¿Es serializable S = R1(A), R2(A), W1(A), W2(A)? Justificá con el grafo.</summary>

R1(A) antes que W2(A): T1 → T2. R2(A) antes que W1(A): T2 → T1. Hay un ciclo, así que **no** es serializable. Es la actualización perdida.
</details>

<details>
<summary>2. ¿Es serializable S = R1(A), W1(A), R2(A), W2(A), R1(B), W1(B), R2(B), W2(B)?</summary>

Sobre A: T1 → T2. Sobre B: T1 → T2. No hay ciclo: es serializable y equivale a T1 seguida de T2.
</details>

<details>
<summary>3. Con espera-muere, T5 (timestamp 5) pide un cierre que tiene T9 (timestamp 9). ¿Qué pasa? ¿Y con mata-espera?</summary>

Timestamp menor = más vieja = mayor prioridad, así que T5 tiene mayor prioridad. **Espera-muere:** T5 espera. **Mata-espera:** T9 aborta y T5 toma el cierre.
</details>

<details>
<summary>4. ¿Por qué el 2PL estricto evita los abortos en cascada y el básico no?</summary>

En el básico, una transacción puede liberar un cierre X (en su fase de reducción) antes de confirmar. Otra lee ese valor y, si la primera aborta, la segunda leyó un dato sucio y hay que abortarla también. En el estricto, los X se liberan recién al confirmar, así que nadie lee datos no confirmados.
</details>

<details>
<summary>5. Explicá con tus palabras el cierre de dos fases y por qué funciona (pregunta de desarrollo del parcial).</summary>

Cada transacción, antes de leer o escribir un ítem, pide un cierre (de lectura o de escritura). El protocolo impone que una vez que la transacción liberó **algún** cierre, ya no puede pedir **ninguno** nuevo. Así su vida tiene una fase de crecimiento y otra de reducción. Funciona porque, si ordenamos las transacciones según el momento en que tienen todos sus cierres (punto de cierre), cada conflicto respeta ese orden. La ejecución equivale entonces a la serial en ese orden: es serializable. **No** evita los deadlocks, que se resuelven por detección (grafo de espera) o prevención (espera-muere, mata-espera).
</details>
