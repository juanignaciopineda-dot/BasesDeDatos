# Unidad 11 · Almacenamiento y estructura física

> **Clase de la cátedra:** Clase 9, "Estructura Física de las Bases de Datos" (Algorry), primera parte, y "Estructura física" del complemento 2021 (Páez).
> **Lecturas:** **Ramakrishnan caps. 8 y 9** (la clase sigue este libro) · Silberschatz cap. 10 · Elmasri cap. 13 · Garcia-Molina, Ullman y Widom, capítulos de almacenamiento.

**Objetivos de la unidad**

- Entender por qué el acceso a disco domina el costo de cualquier operación de base de datos.
- Conocer cómo el SGBD gestiona la memoria con el **buffer** y sus políticas de reemplazo.
- Saber cómo se representan los registros en páginas y las páginas en archivos.
- Comparar archivos heap, ordenados y hash según el costo de cada operación.

---

## 11.1 ¿Por qué importa dónde están los datos?

### Jerarquía de memoria

| Nivel | Tiempo de acceso aproximado | Capacidad típica | ¿Volátil? |
|---|---|---|---|
| Registros y caché de CPU | 1–10 ns | KB–MB | Sí |
| Memoria principal (RAM) | ~100 ns | GB | **Sí** |
| SSD (disco de estado sólido) | ~0,1 ms (100.000 ns) | TB | No |
| HDD (disco magnético) | ~5–10 ms (10.000.000 ns) | TB | No |
| Cinta / almacenamiento en frío | segundos o minutos | PB | No |

**Conclusiones:**

1. Los datos **viven en el disco** (persistente, grande y barato), pero **solo se pueden procesar en RAM**.
2. Leer del disco es entre **mil y cien mil veces más lento** que leer de RAM.
3. Por eso, el **costo de una operación de base de datos se mide en cantidad de accesos a disco (I/O)**, y el resto se desprecia. La cátedra lo marca en su esquema: "Lee el disco: **MUY COSTOSO**".

### Anatomía de un disco magnético

- **Platos** que giran (5.400–15.000 RPM), divididos en **pistas** concéntricas, y cada pista en **sectores** (512 B o 4 KB).
- Un **cabezal** por superficie, montado en un brazo. El conjunto de pistas alineadas verticalmente es un **cilindro**.
- **Tiempo de acceso = tiempo de búsqueda + latencia rotacional + tiempo de transferencia**:
  - **Búsqueda** (*seek*): mover el brazo a la pista. Unos 4–10 ms.
  - **Latencia rotacional:** esperar que el sector pase bajo el cabezal. En promedio, media vuelta: a 7.200 RPM, $\frac{60}{7200} \cdot \frac{1}{2} \approx 4{,}2$ ms.
  - **Transferencia:** leer los bytes. Es lo más rápido.

**Consecuencia:** leer **bloques consecutivos** (acceso secuencial) es muchísimo más barato que leer bloques **dispersos** (acceso aleatorio), porque se paga la búsqueda y la latencia una sola vez. Los SSD no tienen partes móviles, pero también leen y escriben por **páginas**, y el acceso secuencial sigue siendo más eficiente.

### Bloques o páginas

> Los SGBD almacenan sus datos en archivos que se encuentran en discos. Las tablas pueden almacenarse en múltiples archivos. Los **bloques** o **páginas** (unidades de I/O del disco) son múltiplos de la capacidad de los sectores físicos del disco. (Cátedra)

- La **página** es la unidad de transferencia entre el disco y la memoria: nunca se lee "un registro", se lee la página que lo contiene.
- Tamaños típicos: 4 KB, 8 KB (PostgreSQL), **16 KB (InnoDB)**.

---

## 11.2 Arquitectura de acceso a los datos

Esquema de recuperación de la cátedra:

```mermaid
sequenceDiagram
    participant Q as SGBD (ejecutor de consultas)
    participant F as File manager
    participant B as Buffer manager
    participant D as Disk manager
    participant DK as Disco
    Q->>F: requiere un registro (RID)
    F->>B: requiere la página que lo contiene
    alt la página ya está en el buffer
        B-->>F: retorna la página (sin I/O)
    else no está
        B->>D: pide leer la página
        D->>DK: I/O sobre disco (MUY COSTOSO)
        DK-->>D: bytes de la página
        D-->>B: página
        B-->>F: retorna la página
    end
    F-->>Q: retorna el registro
```

| Componente | Responsabilidad |
|---|---|
| **Disk manager** (gestor de espacio en disco) | Reservar y liberar páginas en el disco, y leerlas y escribirlas. Oculta los detalles del hardware. |
| **Buffer manager** (gestor del buffer) | Mantener en RAM un conjunto de páginas y decidir cuáles se quedan y cuáles se reemplazan. |
| **File manager** (archivos y métodos de acceso) | Organizar los registros dentro de las páginas y las páginas dentro de los archivos (heap, índices). Ofrece operaciones sobre **registros**. |

---

## 11.3 El buffer (caché de páginas)

> **Buffer** o **caché:** almacenamiento temporal de datos en memoria principal (volátil). (Cátedra)

El buffer (en InnoDB, el *buffer pool*) es un arreglo de **marcos** (*frames*), cada uno del tamaño de una página. Para cada marco, el buffer manager mantiene:

- **`page_id`:** qué página del disco contiene.
- **`pin_count`:** cuántos usuarios (operaciones) la están usando **ahora**. Se usa un contador porque la misma página puede ser requerida varias veces a la vez.
- **`dirty`:** si fue **modificada** desde que se leyó. Si es así, antes de reemplazarla hay que escribirla en el disco.

Además hay una **tabla de páginas**, `page_id → frame`, para saber rápidamente si una página está en memoria.

### Pedir una página (*pin*)

```text
función pin(page_id):
    si page_id está en la tabla de páginas:             -- acierto (hit)
        f ← marco de page_id
    si no:                                              -- fallo (miss)
        f ← elegir_víctima()                            -- un marco con pin_count = 0, según la política
        si no hay ninguno: esperar o abortar             -- todo el buffer está en uso
        si f.dirty:
            escribir f en el disco                       -- (respetando WAL, unidad 14)
        quitar f.page_id de la tabla de páginas
        leer page_id del disco en f
        f.page_id ← page_id;  f.dirty ← falso
        agregar page_id → f a la tabla de páginas
    f.pin_count ← f.pin_count + 1                       -- "pinear" la página
    devolver dirección de f
```

### Liberar una página (*unpin*)

```text
función unpin(page_id, fue_modificada):
    f ← marco de page_id
    si fue_modificada: f.dirty ← verdadero               -- marcarla como modificada
    f.pin_count ← f.pin_count − 1                        -- decrementar el contador de pines
    -- si pin_count llega a 0, la página es CANDIDATA a reemplazo (no se escribe todavía)
```

> **Una página es candidata a reemplazo si su contador de pines está en cero.** (Cátedra.) Mientras alguien la usa, no se puede desalojar.

### Aspectos a considerar (cátedra)

- **Qué quiero hacer:** el patrón de acceso de la consulta (recorrido secuencial, búsqueda puntual, junta).
- **Multiusuario:** muchas transacciones compiten por los mismos marcos.
- **Registros modificados:** las páginas sucias deben escribirse antes de ser reemplazadas.
- **Transacciones:** la recuperación impone reglas sobre **cuándo** se puede escribir una página modificada (WAL, unidad 14).

---

## 11.4 Políticas de reemplazo

¿Qué página desalojar cuando hay que traer una nueva y el buffer está lleno?

| Política | Desaloja | Comentario |
|---|---|---|
| **LRU** (*least recently used*) | La que lleva **más tiempo sin uso** | Buena en general. **No es apropiada para accesos secuenciales** repetidos. |
| **MRU** (*most recently used*) | La **más recientemente** usada | Parece absurda, pero es óptima para recorridos secuenciales repetidos. |
| **FIFO** (*first in, first out*) | La que **entró primero** | Simple, pero ignora el uso. |
| **Clock** (reloj) | La primera con bit de referencia en 0, recorriendo en círculo | **Aproximación eficiente a LRU.** |
| Aleatoria | Cualquiera | Simple. |

### Clock (reloj), con pseudocódigo

> Se piensa a los marcos como organizados en un **círculo**, cada uno asociado con una **bandera** (bit de referencia). Los bloques con bandera 0 pueden ser reemplazados, y los que tienen 1, no. Cuando un bloque es accedido, se marca con 1. (Cátedra)

```text
-- cada marco tiene: ref (bit de referencia), pin_count
-- 'actual' es la "aguja" del reloj
función elegir_víctima_clock():
    repetir (como máximo 2 vueltas completas):
        f ← marcos[actual]
        si f.pin_count = 0:
            si f.ref = 1:
                f.ref ← 0              -- segunda oportunidad: se salva esta vez
            si no:
                devolver f             -- ref = 0 y nadie la usa: es la víctima
        actual ← (actual + 1) mod N    -- avanzar la aguja
    devolver "no hay marcos libres"

-- al usar una página (en pin): f.ref ← 1
```

Una página usada recientemente tiene `ref = 1` y sobrevive a una pasada de la aguja. Si no se vuelve a usar antes de que la aguja dé la vuelta, cae. No hace falta mantener una lista ordenada por tiempo, como en LRU: solo un bit por marco.

### El problema del *sequential flooding*

Supongamos un buffer de **10 marcos** y una consulta que recorre **11 páginas** (P1..P11) **varias veces**, como el ciclo interno de un *nested loop join*:

- **Con LRU:** al leer P11 se desaloja P1 (la menos reciente). En la segunda vuelta se pide P1, que ya no está, y se desaloja P2. Después se pide P2... **Cada pedido es un fallo**: 0 % de aciertos.
- **Con MRU:** al leer P11 se desaloja P10 (la más reciente). En la segunda vuelta P1..P9 **están** en memoria. Casi todo son aciertos.

> ¿Cuál seleccionar? Depende de los patrones de acceso, de la concurrencia, de las transacciones y del plan de trabajo. (Cátedra.) A diferencia del sistema operativo, el SGBD **conoce el plan de la consulta**, así que puede elegir la política adecuada.

InnoDB usa un **LRU modificado** con "inserción en el punto medio": las páginas nuevas entran a la mitad de la lista y solo suben a la zona "joven" si se vuelven a usar. Así un recorrido completo de una tabla grande no expulsa del buffer las páginas que se usan siempre.

---

## 11.5 ¿Por qué el SGBD no usa el caché del sistema operativo?

Razones de la cátedra, explicadas:

| Razón | Explicación |
|---|---|
| El SO no utiliza estrategias de buffer correctas para una BD | El SO no conoce el plan de la consulta. El SGBD puede hacer **pre-fetching** (leer por adelantado las páginas que sabe que va a necesitar) y elegir MRU para un recorrido. |
| El SO no mantiene información sobre pines ni permite **forzar** escrituras | La recuperación (unidad 14) necesita garantizar **cuándo** se escribe cada página: el log antes que los datos (WAL) y el log al confirmar (FLC). El SO escribe cuando quiere. |
| El SO no permite dividir archivos en múltiples discos | El SGBD puede repartir una tabla, sus índices y el log en discos distintos. |
| Independencia del SO | Gestionar el propio buffer hace al SGBD **portable**. |

Por eso InnoDB abre los archivos con `O_DIRECT`: evita el doble caché.

---

## 11.6 Representación de registros

Un **registro** es la representación física de una **tupla**.

### Registros de longitud fija

Todos los campos tienen tamaño fijo, así que la posición de cada campo se **calcula**:

```text
| F1 (L1 bytes) | F2 (L2 bytes) | F3 (L3 bytes) | F4 | F5 |
^
DR (dirección del registro)

Dirección del campo Fi = DR + L1 + L2 + ... + L(i−1)
```

Es rápido y simple, pero desperdicia espacio si los datos son variables (un `CHAR(100)` con un nombre de 5 letras).

### Registros de longitud variable

Hay dos formas:

**a) Con delimitadores** (cátedra): `CF | F1 $ F2 $ F3 $ F4 $`. Se guarda la cantidad de campos (CF) y se separa cada campo con un carácter especial. Para llegar al campo 4 hay que recorrer los anteriores.

**b) Con arreglo de desplazamientos** (*offsets*, lo que usan los motores reales): un encabezado con la posición donde empieza cada campo. Permite acceso directo a cualquier campo y representar `NULL` sin ocupar espacio. Se suma un **bitmap de nulos**.

```text
| off1 | off2 | off3 | off4 | fin | F1 | F2 | F3 | F4 |
```

---

## 11.7 Organización de registros en páginas

Cada registro se identifica por su **RID** (*record id*) = **(id de página, número de slot)**. Es la "dirección" que guardan los índices.

### Páginas con registros de longitud fija

- **Empaquetada:** los registros ocupan los primeros N slots. Al borrar se mueve el último al hueco, pero eso **cambia el RID** del registro movido y rompe los índices que lo apuntaban.
- **Desempaquetada, con bitmap** (cátedra): un **bitmap** indica qué slots están ocupados, más la cantidad de slots. Por ejemplo, `1 0 1 0 1 1 1 0 | 8`: 8 slots, ocupados el 1, 3, 5, 6 y 7. Los RID no cambian al borrar.

### Páginas con registros de longitud variable: página con slots (*slotted page*)

```text
+--------------------------------------------------------------+
| Registro 1 | Registro 3 |       ESPACIO LIBRE      ...         |
|          ... | Registro 2 |                                    |
+--------------------------------------------------------------+
| ... | [slot 3: off, len] [slot 2: off, len] [slot 1: off, len] |
|                         N.º de slots | puntero a espacio libre |
+--------------------------------------------------------------+
```

- Al final de la página hay un **directorio de slots**: para cada uno, el desplazamiento y la longitud de su registro.
- Los registros crecen desde el principio y el directorio crece desde el final. El espacio libre queda en el medio.
- Los registros se pueden **mover dentro de la página** (para compactar) **sin cambiar su RID**: solo se actualiza el desplazamiento en el slot.

---

## 11.8 Archivos de registros

> **Abstracción lógica** donde un archivo de registros es una secuencia de registros (registro equivale a tupla). Debe soportar la **inserción**, **modificación** y **borrado** de un registro, el **acceso** a un registro y el **recorrido** de los registros, con o sin condición. (Cátedra)

### Archivos heap (amontonados)

> Estructura simple de registros almacenados **sin orden específico**. A medida que el archivo crece o decrece, las páginas del disco son reservadas y liberadas. Para soportar las operaciones debe mantener registro de las páginas del archivo, de los espacios libres en las páginas y de los registros de cada página. (Cátedra)

Hay dos implementaciones:

**a) Listas enlazadas:** una página cabecera apunta a dos listas, la de páginas **llenas** y la de páginas **con espacio libre**. Para insertar, se toma una página de la segunda lista.

**b) Directorio de páginas** (el esquema de la cátedra): una página inicial con un **directorio**, que tiene una entrada por página de datos y cuánto espacio libre tiene. Para insertar, se busca en el directorio (que es chico) en lugar de recorrer las páginas.

```mermaid
flowchart LR
    H["Página inicial (cabecera)"] --> DIR["DIRECTORIO: P1 libre=0, P2 libre=300 B, P3 libre=1200 B, ..."]
    DIR --> P1["Página de registros 1"]
    DIR --> P2["Página de registros 2"]
    DIR --> P3["Página de registros 3"]
    DIR --> DIR2["Siguiente página de directorio"]
```

### Otros tipos de archivo

- **Ordenado (secuencial):** los registros están ordenados por un campo (clave de búsqueda). Permite búsqueda binaria y recorridos por rango, pero insertar es caro (hay que mantener el orden).
- **Hash:** la página se calcula con una función de la clave (unidad 12).
- **Agrupado** (*clustered*): el archivo está organizado según un índice, de modo que los registros con claves cercanas están físicamente cerca. Es lo que hace InnoDB con la PK (unidad 12).

---

## 11.9 Comparación de costos

Modelo simplificado de Ramakrishnan: $B$ = cantidad de páginas de datos, y el costo se cuenta en **I/O de páginas**. "Búsqueda" significa encontrar el registro afectado.

| Operación | Heap | Ordenado | Hash (estático, ideal) |
|---|---|---|---|
| Recorrer todo | $B$ | $B$ | $\approx 1{,}25\,B$ (páginas a medio llenar) |
| Igualdad (`WHERE id = 5`, clave única) | $0{,}5\,B$ en promedio | $\log_2 B$ (búsqueda binaria) | **1** |
| Rango (`WHERE id BETWEEN 5 AND 50`) | $B$ (hay que mirar todo) | $\log_2 B$ + páginas del rango | $\approx 1{,}25\,B$ (el hash no sirve para rangos) |
| Insertar | **2** (leer y escribir la última página) | Búsqueda + $B$ (desplazar la mitad del archivo, leer y escribir) | 2 |
| Borrar | Búsqueda + 1 | Búsqueda + $B$ | Búsqueda + 1 |

**Lectura de la tabla:**

- **Heap:** inserción barata, pero toda búsqueda es lineal.
- **Ordenado:** búsquedas y rangos buenos, pero las modificaciones son caras.
- **Hash:** igualdad imbatible, pero inútil para rangos y para ordenar.
- **Ninguna organización es buena para todo.** Por eso existen los **índices** (unidad 12): estructuras adicionales que dan búsquedas rápidas sobre un archivo heap o agrupado.

---

## 11.10 Cómo lo hace InnoDB (MySQL)

- Cada tabla vive en un *tablespace*, normalmente un archivo `.ibd` por tabla.
- Las páginas son de **16 KB** y se agrupan en *extents* de 1 MB (64 páginas).
- **La tabla es un índice:** InnoDB guarda los registros en las hojas del árbol B+ de la **PK** (índice agrupado). No hay heap separado.
- El *buffer pool* (`innodb_buffer_pool_size`) es el parámetro de rendimiento más importante: idealmente debe contener todo el conjunto de datos "caliente".
- La durabilidad se logra con el *redo log* y el *doublewrite buffer* (unidad 14).

---

## Trampas frecuentes

- **El costo se mide en I/O de páginas**, no en comparaciones de CPU.
- **"Una página es candidata a reemplazo cuando está modificada"**: falso. Es candidata cuando su `pin_count` es 0. Si está modificada, además hay que escribirla antes de desalojarla.
- **LRU no es siempre la mejor política:** falla con recorridos secuenciales repetidos (*sequential flooding*).
- **El SGBD no confía en el caché del SO**, porque necesita controlar cuándo se escribe cada página (WAL).

---

## Autoevaluación

<details>
<summary>1. Un archivo heap tiene 10.000 páginas. ¿Cuántas I/O cuesta, en promedio, encontrar un registro por una clave única? ¿Y si el archivo estuviera ordenado por esa clave?</summary>

Heap: en promedio la mitad, 5.000 I/O. Ordenado: búsqueda binaria, $\log_2 10.000 \approx 14$ I/O.
</details>

<details>
<summary>2. ¿Para qué sirve el contador de pines? ¿Y el bit "dirty"?</summary>

El contador de pines indica cuántas operaciones están usando la página: si es mayor que 0, no se puede reemplazar. El bit *dirty* indica que la página fue modificada, así que antes de reemplazarla hay que escribirla en el disco.
</details>

<details>
<summary>3. Con un buffer de 3 marcos, política Clock, y la secuencia de pedidos A, B, C, A, D: ¿qué página se desaloja para traer D?</summary>

Después de A, B y C, los tres marcos tienen `ref = 1` y la aguja está en el marco de A. El pedido de A es un acierto, pero su bit ya estaba en 1, así que no cambia nada. Para traer D, la aguja recorre A, B y C bajando sus bits a 0, vuelve a A (ahora con `ref = 0`) y **desaloja A**.

LRU, en cambio, desalojaría **B**, la menos recientemente usada. La diferencia muestra que Clock es solo una **aproximación** de LRU.
</details>

<details>
<summary>4. ¿Por qué una página con slots permite compactar sin romper los índices?</summary>

Porque los índices guardan el RID (página, slot), y el slot contiene el desplazamiento del registro. Al mover el registro dentro de la página se actualiza el desplazamiento del slot, pero el RID no cambia.
</details>
