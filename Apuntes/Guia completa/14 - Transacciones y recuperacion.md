# Unidad 14 · Transacciones y recuperación

> **Clases de la cátedra:** Clase 10, "Transacciones: control de concurrencia y recuperación" (Algorry), la parte de transacciones de la Clase 11, y "Transacciones" del complemento 2021 (Páez).
> **Lecturas:** Ramakrishnan caps. 16 y 18 · Silberschatz caps. 14 y 16 · Elmasri caps. 17 y 19 · Gray y Reuter, *Transaction Processing* (1993) · Mohan et al. (1992), ARIES.

**Objetivos de la unidad**

- Definir con precisión qué es una transacción y sus estados.
- Entender cómo el SGBD garantiza la **atomicidad** y la **durabilidad** frente a fallas.
- Dominar el **log**, las reglas **WAL** y **FLC**, los **checkpoints** y el **algoritmo undo-redo**.
- Manejar transacciones en MySQL.

La otra mitad del tema, el aislamiento (concurrencia), está en la unidad 15.

---

## 14.1 ¿Qué es una transacción?

Definiciones de la cátedra:

- Es una **ejecución de un programa** que accede a una base de datos.
- Consiste en una **sucesión de acciones** sobre la base de datos.
- Otra definición: la **unidad básica de recuperación**.
- Otra: la **unidad lógica de trabajo**.
- Páez: "una sucesión de operaciones que forman una unidad de trabajo sobre la BD".

Y de la clase 1: un conjunto de operaciones que, para garantizar la consistencia, deben ejecutarse **todas o ninguna**.

### Modelo de operaciones

Para razonar se abstrae cada transacción en operaciones sobre **ítems** de datos (una fila, una página):

- **`R(X)`** (*read*): copia el valor de X de la base (del buffer) a una variable local.
- **`W(X)`** (*write*): copia el valor de una variable local a X en la base (en el buffer, que más tarde va al disco).
- **`Commit`** y **`Abort`** (`Rollback`): terminan la transacción.

Ejemplo de la cátedra, una transferencia de \$100 de la cuenta A a la B:

```text
T1:  SA ← A          -- R(A)
     A  ← SA − 100   -- W(A)
     SB ← B          -- R(B)
     B  ← SB + 100   -- W(B)
     Commit
```

Si el sistema se cae después de `W(A)` y antes de `W(B)`, desaparecieron \$100. La atomicidad exige que, al recuperarse, **se deshaga** `W(A)`.

---

## 14.2 Ciclo de vida

Versión de la cátedra: **BEGIN → EJECUCIÓN → COMMIT**, o, si hay un fallo, **→ ROLLBACK**. En MySQL: `START TRANSACTION` → ejecución → `COMMIT` / `ROLLBACK`.

Versión detallada (Silberschatz):

```mermaid
stateDiagram-v2
    [*] --> Activa : BEGIN / START TRANSACTION
    Activa --> ParcialmenteConfirmada : última operación ejecutada
    Activa --> Fallida : error, deadlock, cancelación
    ParcialmenteConfirmada --> Confirmada : registros del log en disco (COMMIT)
    ParcialmenteConfirmada --> Fallida : falla antes de asegurar el log
    Fallida --> Abortada : ROLLBACK (deshacer sus efectos)
    Confirmada --> [*]
    Abortada --> [*] : reiniciar o descartar
```

- **Parcialmente confirmada:** ejecutó todo, pero sus cambios pueden estar solo en memoria.
- **Confirmada (*committed*):** se aseguró en disco lo necesario para que sus cambios sobrevivan a una caída. A partir de acá **no se puede deshacer**: no existe "rollback de una transacción confirmada". Si se quiere revertir, hay que hacer **otra** transacción que compense.
- **Abortada:** se deshicieron todos sus efectos. La base quedó **como si nunca se hubiera ejecutado**, así que queda **consistente**.

---

## 14.3 ACID: quién garantiza qué

| Propiedad | Definición (cátedra, clase 10) | Mecanismo |
|---|---|---|
| **Atomicidad** | Las transacciones son atómicas: se ejecutan completamente o no se ejecutan. | **Recovery manager**: log + UNDO |
| **Consistencia** | Las transformaciones preservan la consistencia. | Restricciones de integridad (PK, FK, CHECK, triggers) + que la transacción esté bien programada |
| **Aislamiento** (*isolation*) | Un conjunto de transacciones es aislado si su ejecución en paralelo da **exactamente el mismo resultado** que si se ejecutaran **en serie**. | **Control de concurrencia**: cierres (unidad 15) |
| **Durabilidad** | Una vez que se realiza el commit, los datos **persistirán**. | **Recovery manager**: log + REDO |

> El **recovery manager** es el responsable de garantizar la **durabilidad** y la **atomicidad**. (Cátedra)

---

## 14.4 Tipos de fallas

| Falla | Ejemplos (cátedra) | Qué se pierde | Cómo se recupera |
|---|---|---|---|
| **De una transacción** | Datos incorrectos, *deadlock*, sincronización incorrecta, `ROLLBACK` explícito | Nada: el sistema sigue andando | UNDO de esa transacción, usando el log |
| **Del sistema** | Error de direccionamiento, falla del sistema operativo, de la aplicación o de la RAM; **corte de luz** | El contenido de la **memoria** (buffer). El disco queda intacto | Algoritmo **undo-redo** con el log |
| **Del medio** | Rotura del cabezal del disco, disco dañado | El contenido del **disco** | **Backup** + log archivado (redo desde el backup) |

> La diapositiva pone la "caída de electricidad" entre las fallas del medio. En la mayoría de los libros es una **falla del sistema**: se pierde la memoria volátil, no el disco. Si una caída de tensión daña el disco, entonces es una falla del medio.

### Tipos de almacenamiento

- **Volátil:** RAM. Se pierde con una falla del sistema.
- **No volátil:** disco, SSD. Sobrevive a una falla del sistema, pero no a una del medio.
- **Estable:** una abstracción de almacenamiento que **nunca** se pierde. Se aproxima **replicando** (RAID, copias en otro sitio). El log debería estar en almacenamiento estable.

---

## 14.5 El problema de fondo: el buffer y el disco

Las modificaciones se hacen en el **buffer** (RAM) y se escriben en disco **después**. Dos decisiones de diseño del buffer manager determinan qué tiene que hacer la recuperación:

| | **Force** (al hacer commit, se escriben todas las páginas modificadas) | **No-force** (al hacer commit no hace falta escribirlas) |
|---|---|---|
| **No-steal** (no se puede escribir en disco una página modificada por una transacción no confirmada) | No hace falta UNDO ni REDO, pero es **lentísimo** y requiere un buffer enorme | Solo REDO |
| **Steal** (sí se puede, si hace falta el marco) | Solo UNDO | **UNDO y REDO**: es lo que usan los motores reales, **la más eficiente** |

- **Steal** implica que en disco puede haber cambios de transacciones que después abortan → hace falta **UNDO**.
- **No-force** implica que al confirmar los cambios pueden estar solo en memoria → si hay una caída, hace falta **REDO**.

Para poder deshacer y rehacer, hace falta guardar información: el **log**.

---

## 14.6 El log (bitácora o diario de transacciones)

> Son archivos que contienen la **lista secuencial** de todas las operaciones de grabación, actualización y eliminación efectuadas sobre los datos. (Cátedra)

El log es **de solo agregado** (*append-only*): se escribe siempre al final, de forma secuencial, y eso es rápido.

### Datos de un registro del log (cátedra)

| Campo | Para qué |
|---|---|
| **LSN** (*Log Sequence Number*) | Identificador del registro, creciente |
| **LSN anterior** | El LSN del registro previo **de esta misma transacción**, para recorrerla hacia atrás al deshacer |
| *Time stamp* | Momento de la operación |
| **ID de transacción** | A qué transacción pertenece |
| **Acción** | `insert`, `delete`, `update`, `begin`, `commit`, `abort`, `checkpoint` |
| **Ítem alterado** | Qué dato (tabla, página, fila) |
| **Valor previo** (*before image*) | Para **deshacer** (UNDO) |
| **Valor posterior** (*after image*) | Para **rehacer** (REDO) |

Log de la transferencia (A = 500, B = 500):

```text
LSN  prevLSN  Tx   Acción   Ítem  Antes  Después
101  -        T1   begin
102  101      T1   update   A     500    400
103  102      T1   update   B     500    600
104  103      T1   commit
```

### Las dos reglas (cátedra)

**WAL (*Write-Ahead Log*, "escribir el log por adelantado"):**

> Antes de escribir en disco una página de datos modificada, deben estar en disco **los registros del log** que describen esa modificación.

**Por qué:** con *steal*, una página con cambios no confirmados puede llegar al disco. Si después hay una caída, para **deshacer** hace falta el **valor previo**, que está en el log. Si el log no se hubiera escrito antes, el valor viejo se habría perdido para siempre. **WAL garantiza la atomicidad (el UNDO).**

**FLC (*Force Log at Commit*, "forzar el log al confirmar"):**

> Una transacción no se considera confirmada hasta que **todos sus registros del log, incluido el de `commit`**, están en disco.

**Por qué:** con *no-force*, al confirmar los datos pueden estar solo en memoria. Si hay una caída, para **rehacer** hace falta el **valor posterior**, que está en el log. **FLC garantiza la durabilidad (el REDO).**

> Forzar el log es barato (escritura **secuencial**, de pocos bytes). Forzar las páginas de datos sería caro (escrituras **aleatorias**, páginas completas). Por eso el esquema "steal / no-force con WAL + FLC" es el más eficiente.

---

## 14.7 Checkpoints

> Puntos de control en el tiempo en los que la base de datos realiza una **grabación completa de los buffers** a memoria no volátil. (Cátedra)

**Para qué:** sin checkpoints, después de una caída habría que recorrer **todo** el log desde el principio de los tiempos. Con un checkpoint se sabe que todo lo anterior ya está en disco, así que la recuperación arranca desde ahí.

Procedimiento básico:

1. Suspender momentáneamente las transacciones nuevas.
2. Escribir en disco los registros del log que estén en memoria.
3. Escribir en disco **todas** las páginas modificadas del buffer.
4. Escribir en el log un registro `checkpoint` con la **lista de transacciones activas** en ese momento.

Los motores reales usan **checkpoints difusos** (*fuzzy*), que no detienen el sistema. ARIES, por ejemplo, registra qué páginas están sucias en lugar de escribirlas todas.

---

## 14.8 El algoritmo undo-redo

### Descripción (cátedra)

> Ante una falla en el instante $t_f$, con el último checkpoint en $t_c$:
>
> 1. Se crean dos listas de transacciones: la lista **UNDO**, con **todas las transacciones activas en el checkpoint**, y la lista **REDO**, **vacía**.
> 2. Se recorre el log desde el checkpoint hacia adelante:
>    - si se encuentra un `begin transaction`, se agrega la transacción a la lista UNDO;
>    - si se encuentra un `commit` de una transacción, se la **mueve** a la lista REDO.
> 3. Al llegar al final, se recorre el log **en sentido inverso** **deshaciendo** las transacciones de la lista UNDO.
> 4. Se **rehacen** las operaciones de las transacciones de la lista REDO.

### Pseudocódigo

```text
función recuperar(log):
    cp    ← último registro checkpoint del log
    UNDO  ← transacciones activas registradas en cp
    REDO  ← ∅

    -- 1. Análisis: hacia adelante desde el checkpoint
    para cada registro r del log desde cp hasta el final:
        si r.acción = begin:  UNDO ← UNDO ∪ {r.tx}
        si r.acción = commit: UNDO ← UNDO − {r.tx};  REDO ← REDO ∪ {r.tx}

    -- 2. Deshacer: HACIA ATRÁS (las más recientes primero)
    para cada registro r del log, desde el final hacia atrás,
         hasta el begin de la transacción más vieja de UNDO:
        si r.tx ∈ UNDO y r es una actualización:
            escribir r.ítem ← r.valor_previo

    -- 3. Rehacer: HACIA ADELANTE desde el checkpoint
    para cada registro r del log desde cp hasta el final:
        si r.tx ∈ REDO y r es una actualización:
            escribir r.ítem ← r.valor_posterior
```

**¿Por qué deshacer hacia atrás y rehacer hacia adelante?** Si una transacción modificó X dos veces (100 → 200 → 300), al deshacer en orden inverso se aplica primero "volver a 200" y después "volver a 100", y queda bien. Al rehacer en orden se aplica 200 y después 300. Al revés quedaría mal.

> **Idempotencia:** las operaciones de deshacer y rehacer se pueden repetir sin cambiar el resultado (escribir "valor previo" dos veces da lo mismo). Si se cae el sistema **durante** la recuperación, simplemente se vuelve a empezar.

### Ejemplo (cronograma de la cátedra y de Páez)

```text
            t_c (checkpoint)                     t_f (falla)
               │                                    │
T1  ├──────────┼──┤ commit (antes de t_c)           │
T2  ├──────────┼──────────────┤ commit              │
T3  ├──────────┼────────────────────────────────────┼──  (sin commit)
T4             │   ├──────────────┤ commit          │
T5             │                 ├──────────────────┼──  (sin commit)
```

| Paso | UNDO | REDO |
|---|---|---|
| Al leer el checkpoint (activas: T2 y T3) | {T2, T3} | ∅ |
| `begin T4` | {T2, T3, T4} | ∅ |
| `commit T2` | {T3, T4} | {T2} |
| `begin T5` | {T3, T4, T5} | {T2} |
| `commit T4` | {T3, T5} | {T2, T4} |
| **Final** | **{T3, T5}**: se deshacen | **{T2, T4}**: se rehacen |

- **T1:** confirmó antes del checkpoint, así que sus cambios **ya están en disco**. No se hace nada.
- **T2 y T4:** confirmaron, pero sus cambios posteriores al checkpoint podían estar solo en memoria. Se **rehacen** (durabilidad).
- **T3 y T5:** no confirmaron, pero pueden haber escrito páginas en disco (*steal*). Se **deshacen** (atomicidad). Para T3 hay que ir **más atrás** del checkpoint en el log, hasta su `begin`.

**Resultado:** la base queda con los efectos de **todas** las transacciones confirmadas y de **ninguna** de las no confirmadas. **No** vuelve "al estado del último checkpoint".

---

## 14.9 Variantes y ARIES

| Técnica | Idea | Necesita |
|---|---|---|
| **Actualización diferida** (no-steal) | Los cambios se aplican a la base recién después del commit | Solo REDO |
| **Actualización inmediata** (steal) | Los cambios pueden llegar al disco antes del commit | UNDO + REDO (el algoritmo de arriba) |
| **Paginación en la sombra** (*shadow paging*) | Se escribe en páginas nuevas y al confirmar se cambia el puntero | Ni UNDO ni REDO, pero fragmenta el disco |

**ARIES** (IBM, 1992) es el algoritmo que usan los motores modernos. Tiene tres fases:

1. **Análisis:** desde el checkpoint, reconstruye qué transacciones estaban activas y qué páginas estaban sucias.
2. **REDO:** "repite la historia": rehace **todo** (incluso lo de las transacciones que van a abortar) desde la primera página sucia. Compara el LSN de cada página con el del registro para no rehacer de más.
3. **UNDO:** deshace las perdedoras hacia atrás. Escribe registros de compensación (CLR) para que, si hay otra caída durante la recuperación, no se deshaga dos veces.

---

## 14.10 Fallas del medio

Si se rompe el disco, el log de recuperación no alcanza: los datos ya no están. Hace falta:

1. Un **backup** (copia completa) periódico.
2. El **log archivado** desde ese backup. En MySQL, el **binary log**.
3. Restaurar el backup y aplicar (REDO) el log archivado hasta el momento de la falla: **recuperación a un punto en el tiempo** (*point-in-time recovery*).

Por eso los logs y los backups deben estar en **discos distintos** que los datos.

---

## 14.11 Transacciones en MySQL

```sql
SELECT @@autocommit;           -- 1 por defecto: cada sentencia es su propia transacción

START TRANSACTION;             -- o BEGIN
UPDATE account SET saldo = saldo - 100 WHERE id = 'A';
UPDATE account SET saldo = saldo + 100 WHERE id = 'B';
COMMIT;                        -- o ROLLBACK para deshacer ambos

-- Puntos de guardado: deshacer parcialmente
START TRANSACTION;
INSERT INTO rental (...) VALUES (...);
SAVEPOINT despues_alquiler;
INSERT INTO payment (...) VALUES (...);
ROLLBACK TO SAVEPOINT despues_alquiler;   -- deshace solo el pago
COMMIT;                                   -- confirma el alquiler
```

- Con `autocommit = 1`, **toda sentencia es parte de una transacción**: una transacción implícita de una sola operación. Por eso "toda operación sobre la BD es parte de una transacción" y "una transacción puede encapsular una sola operación" son **verdaderas**.
- Las sentencias **DDL** (`CREATE`, `ALTER`, `DROP`, `TRUNCATE`) provocan un **commit implícito**.
- Solo los motores transaccionales (InnoDB) soportan transacciones. En MyISAM, `ROLLBACK` no deshace nada.
- No hay transacciones anidadas: un `START TRANSACTION` dentro de otra **confirma** la anterior.

### Cómo implementa InnoDB todo esto

| Concepto teórico | En InnoDB |
|---|---|
| Log para REDO | ***Redo log*** (`ib_logfile*` / `#innodb_redo`), circular, con LSN |
| Valores previos para UNDO | ***Undo logs*** (en los *undo tablespaces*). También sirven para MVCC (unidad 15) |
| FLC | `innodb_flush_log_at_trx_commit = 1` (por defecto): en cada commit se escribe y se sincroniza el redo log. Con `0` o `2` se gana velocidad a cambio de perder hasta ~1 segundo de transacciones ante una caída |
| Checkpoints | *Fuzzy checkpoints* continuos |
| Escrituras de página seguras | *Doublewrite buffer*: evita páginas escritas a medias |
| Fallas del medio | *Binary log* + backups (`mysqldump`, MySQL Enterprise Backup, Percona XtraBackup) |

---

## Trampas frecuentes (V/F)

| Afirmación | V/F | Por qué |
|---|---|---|
| Las transacciones son lógicamente atómicas. | **V** | |
| Las transacciones solo pueden actuar sobre una tabla. | **F** | Pueden abarcar varias tablas |
| Una transacción es un conjunto de operaciones que obligatoriamente actúan sobre un mismo ítem. | **F** | |
| Una transacción puede encapsular una sola operación. | **V** | Con `autocommit`, cada sentencia lo es |
| Toda operación sobre la BD es parte de una transacción. | **V** | |
| Una transacción puede quedar grabada a medias si se respetan las FK. | **F** | Atomicidad: todo o nada |
| No se puede hacer `ROLLBACK` de una transacción que ya ejecutó el `COMMIT`. | **V** | Lo confirmado es durable |
| El comando `ROLLBACK` se ejecuta para deshacer una transacción que aún no recibió `COMMIT`. | **V** | |
| Si en algún momento ocurre un `ROLLBACK`, la base queda inconsistente. | **F** | Queda como antes de la transacción: consistente |
| El recovery manager asegura que **todas** las transacciones queden grabadas y completamente ejecutadas. | **F** | Solo las confirmadas se rehacen; las otras se deshacen |
| El recovery manager vuelve la base al estado del último checkpoint. | **F** | La lleva al estado con todas las confirmadas hasta la falla |
| La recuperación (de una falla del sistema) necesita solo de los datos del log. | **V** | Con el log y la base en disco reconstruye un estado consistente |

---

## Autoevaluación

<details>
<summary>1. ¿Qué regla se viola si una página modificada por una transacción no confirmada llega al disco antes que el registro del log correspondiente? ¿Qué consecuencia tiene?</summary>

Se viola **WAL**. Si hay una caída, no se puede deshacer esa modificación, porque el valor previo no quedó en ningún lado. Se pierde la atomicidad.
</details>

<details>
<summary>2. Checkpoint con T1 y T2 activas. Después: begin T3, commit T1, begin T4, commit T3. Falla. ¿Qué se deshace y qué se rehace?</summary>

UNDO inicial {T1, T2}. Con begin T3 queda {T1, T2, T3}. Con commit T1: UNDO {T2, T3}, REDO {T1}. Con begin T4: UNDO {T2, T3, T4}. Con commit T3: UNDO {T2, T4}, REDO {T1, T3}.
**Se deshacen T2 y T4; se rehacen T1 y T3.**
</details>

<details>
<summary>3. ¿Por qué las bases usan "steal / no-force" si eso obliga a tener UNDO y REDO?</summary>

Porque es lo más eficiente. *Steal* permite liberar memoria sin esperar a que confirmen las transacciones. *No-force* evita escribir páginas al azar en cada commit; alcanza con forzar el log, que es secuencial y chico.
</details>

<details>
<summary>4. ¿Por qué `innodb_flush_log_at_trx_commit = 2` puede perder transacciones confirmadas?</summary>

Porque en cada commit el log se escribe al caché del sistema operativo, pero se sincroniza con el disco solo una vez por segundo. Si se cae el servidor (el SO), se pierden los commits del último segundo. Es una relajación de FLC.
</details>
