# Unidad 3 · Modelo Entidad-Interrelación (DER)

> **Clase de la cátedra:** Clase 2 (Algorry).
> **Lecturas:** Elmasri caps. 3, 4 y 7 (el mejor para el pasaje a tablas) · Silberschatz cap. 7 · Ramakrishnan cap. 2 · De Miguel, Piattini y Marcos (notación española) · De Miguel, Martínez y otros, *Problemas resueltos*, cap. 1 · Chen (1976).
> **Práctica:** `Ejercicios DER/Enunciados/` y la Parte I de la guía de ejercicios.

**Objetivos de la unidad**

- Leer y dibujar un DER: entidades, atributos, interrelaciones, cardinalidades, entidades débiles y generalizaciones.
- Seguir un método para pasar de un enunciado en lenguaje natural a un DER.
- Transformar cualquier DER en un esquema relacional (tablas con PK y FK).
- Reconocer los errores típicos que se penalizan en el parcial.

---

## 3.1 Para qué sirve

El **modelo Entidad-Interrelación** (Peter Chen, 1976) es, según la cátedra, una "herramienta de alto nivel para el modelado conceptual de los datos. **No formal.** Tiene por objetivo capturar el contenido semántico de un dominio de problema para convertirlo en un diseño relacional".

- **Alto nivel:** habla de cosas del mundo real (clientes, alquileres), no de tablas ni de bytes.
- **No formal:** a diferencia del modelo relacional, no tiene una base matemática estricta. Dos diseñadores pueden hacer DER distintos y ambos correctos, si están bien justificados con **supuestos**.
- **Semántico:** busca capturar el *significado*: qué es cada cosa y cómo se vincula con las demás.

### ¿Por qué no ir directo a las tablas?

Porque diseñar tablas "a ojo" produce **esquemas indeseables**. El ejemplo de la cátedra:

`Univ(ANUMERO, ANOMBRE, APELLIDO, MATERIA, IFECHA, EFECHA, NOTA)`

| Problema | Explicación |
|---|---|
| **Redundancia** | Se unen datos independientes. El nombre del alumno se repite en cada materia, inscripción y examen. |
| **Anomalías de actualización** | Para registrar un examen de Matemática el 15/05/2005 sin alumnos todavía, hay que cargar `NULL` en ANUMERO, que es parte de la clave. **Valor nulo en la clave primaria.** |
| **Descomposición con pérdida** | Si se parte mal, como en `Alumno(ANUMERO, ANOMBRE)`, `Resultado(ANUMERO, MATERIA, NOTA)`, `Examen(MATERIA, EFECHA, NOTA)` e `Inscripcion(ANUMERO, MATERIA, IFECHA)`, al volver a juntar las tablas aparecen combinaciones que no existían: se **perdió** información. |

Modelar primero el DER, y después normalizar (unidad 5), evita estos problemas.

---

## 3.2 Elementos del DER

### Entidad y conjunto de entidades

- **Entidad:** un objeto del mundo real distinguible de los demás: *el* empleado Andrés, *la* película "Academy Dinosaur".
- **Conjunto de entidades (tipo de entidad):** una colección de entidades similares, como EMPLEADOS o PELÍCULAS. Todas tienen el **mismo conjunto de atributos**. En el diagrama se dibuja el conjunto, no cada entidad, y por costumbre se nombra en plural y mayúsculas.

### Atributos

Un **atributo** es una propiedad que describe a la entidad. Cada atributo tiene un **dominio**. Los atributos **no tienen existencia por sí solos**: solo tienen sentido como parte de una entidad o interrelación.

| Tipo de atributo | Descripción | Ejemplo |
|---|---|---|
| **Identificador (clave)** | Identifica unívocamente a cada entidad. | `legajo` |
| **Identificador alternativo** | Otra forma de identificar, no elegida como principal. | `DNI` |
| **Simple** | Indivisible. | `sueldo` |
| **Compuesto** | Formado por otros atributos. | `domicilio = calle + número + ciudad` |
| **Monovaluado** | Un solo valor por entidad. | `fecha_nacimiento` |
| **Multivaluado** | Varios valores por entidad. | `teléfonos` |
| **Opcional** | Puede no tener valor (cardinalidad mínima 0). | `nombre del cónyuge` |
| **Derivado** | Se calcula a partir de otros datos. | `edad` (de la fecha de nacimiento), `cantidad de alquileres` |

### Interrelación y conjunto de interrelaciones

- **Interrelación:** asociación entre dos o más entidades. Por ejemplo, "Andrés **trabaja en** el departamento Ventas".
- **Conjunto de interrelaciones:** colección de interrelaciones similares, como TRABAJAN_EN. Se nombra con un **verbo**.
- Las interrelaciones también pueden tener **atributos propios**: `desde` en "trabaja en desde 2020". Ese atributo no es del empleado ni del departamento, sino del **vínculo** entre ambos.

---

## 3.3 Notación

Hay muchas notaciones. La cátedra usa la de Chen con los agregados de la escuela española (De Miguel):

| Elemento | Notación de Chen | Variante de la cátedra / De Miguel |
|---|---|---|
| Entidad fuerte | Rectángulo | Rectángulo |
| Entidad débil | Rectángulo doble | Rectángulo doble |
| Interrelación | Rombo | Rombo con el verbo |
| Atributo | Óvalo unido a la entidad | Círculo pequeño ("piruleta") unido por una línea |
| Identificador principal | Óvalo con el nombre subrayado | Círculo **relleno** |
| Identificador alternativo | (no tiene) | Círculo **semirrelleno** |
| Atributo opcional | (no tiene) | Línea **punteada** |
| Atributo multivaluado | Óvalo doble | Cardinalidad `(1,n)` junto al atributo |
| Atributo derivado | Óvalo punteado | `(D)` junto al nombre |
| Cardinalidad | `1`, `N`, `M` sobre las líneas | `(mín, máx)` junto a cada entidad, y tipo `1:N` sobre el rombo |
| Dependencia en existencia | | `E` o `Ex` dentro del rombo |
| Dependencia en identificación | Rombo doble | `ID` o `Id` dentro del rombo |

**Convención de esta guía para los diagramas Mermaid**: `[ENTIDAD]` rectángulo, `[[ENTIDAD DÉBIL]]` rectángulo doble, `{verbo}` rombo, `([atributo])` óvalo, `#` delante del nombre = identificador principal, `°` = alternativo, `?` = opcional, `*` = multivaluado.

```mermaid
flowchart LR
    E["EMPLEADOS"]
    a1(["#legajo"]) --- E
    a2(["nombre"]) --- E
    a3(["sueldo"]) --- E
    a4(["°DNI"]) --- E
    a5(["?nombre del cónyuge"]) --- E
    a6(["*teléfonos"]) --- E
```

---

## 3.4 Entidades fuertes y débiles

- **Entidad fuerte (regular):** tiene atributos propios que alcanzan para formar su clave. No depende de ninguna otra entidad.
- **Entidad débil:** **necesita** de una entidad fuerte (llamada *propietaria* o *dueña*), ya sea para **existir** o para **identificarse**.

Hay dos grados de dependencia, y la cátedra los distingue con las marcas `Ex` e `Id`:

| Dependencia | Significado | Ejemplo | Clave de la débil |
|---|---|---|---|
| **En existencia** (`Ex`) | La débil no puede existir sin la fuerte, pero tiene su propio identificador. | EMPRESA → EMPLEADO: si la empresa desaparece, desaparecen sus empleados; pero el empleado tiene CUIL propio. | Su propia clave |
| **En identificación** (`Id`) | La débil, además, no puede identificarse sin la clave de la fuerte. | HOTEL → HABITACIÓN: "habitación 101" no identifica nada; "habitación 101 del Hotel Sheraton", sí. | Clave de la fuerte + **discriminador** (clave parcial) |

Toda dependencia en identificación implica dependencia en existencia, pero no al revés.

```mermaid
flowchart LR
    H["HOTELES"] ---|"(1,1)"| R{"Tienen (Id)"}
    R ---|"(1,n)"| HAB[["HABITACIONES"]]
    h1(["#id_hotel"]) --- H
    h2(["nombre"]) --- H
    x1(["#número (discriminador)"]) --- HAB
    x2(["camas"]) --- HAB
```

Al pasar a tablas: `Habitacion(`**`id_hotel, numero`**`, camas)`, donde `id_hotel` es FK a `Hotel` y la FK suele llevar `ON DELETE CASCADE`.

---

## 3.5 Interrelaciones en detalle

### Grado

Es la cantidad de **conjuntos de entidades** que participan:

- **Binaria** (grado 2): la más común. Ejemplo: EMPLEADOS–TRABAJAN EN–DEPARTAMENTOS.
- **Ternaria** (grado 3) o **n-aria**: VENDEDOR–VENDE–PRODUCTO–CLIENTE.
- **Reflexiva o recursiva** (grado 2, pero la misma entidad dos veces): EMPLEADOS–REPORTA A–EMPLEADOS. Hay que nombrar los **roles**: *Supervisor* y *Subordinado*.

```mermaid
flowchart LR
    E["EMPLEADOS"] ---|"Supervisor (0,1)"| R{"Reporta a"}
    R ---|"Subordinado (0,n)"| E
```

### Tipo de correspondencia (cardinalidad máxima)

| Tipo | Significado | Ejemplo de la cátedra |
|---|---|---|
| **1:1** | Cada A se vincula con a lo sumo un B, y cada B con a lo sumo un A. | Un empleado ocupa una oficina; una oficina es ocupada por un empleado. |
| **1:N** | Cada A con muchos B; cada B con a lo sumo un A. | Un empleado tiene muchos recibos de sueldo; un recibo es de un solo empleado. |
| **N:M** | Cada A con muchos B, y cada B con muchos A. | Un empleado tiene muchas habilidades; una habilidad la poseen muchos empleados. |

### Cardinalidades mínimas y máximas (participación)

Cada entidad lleva un par **(mín, máx)**: cuántas instancias de **esa** entidad pueden vincularse con **una** instancia de la otra.

- **mín = 0:** participación **opcional (parcial)**. Puede haber un departamento sin empleados.
- **mín = 1:** participación **obligatoria (total)**. Todo empleado trabaja en algún departamento.
- **máx = 1** o **máx = n**: si puede vincularse con uno o con muchos.

**Cómo leerlas sin equivocarse:** formular siempre las dos oraciones.

```mermaid
flowchart LR
    D["DEPARTAMENTOS"] ---|"(1,1)"| T{"Trabajan en 1:N"}
    T ---|"(0,n)"| E["EMPLEADOS"]
    t1(["dedicación"]) --- T
```

- "Un **departamento** tiene **(0,n) empleados**": el par `(0,n)` se escribe junto a EMPLEADOS.
- "Un **empleado** trabaja en **(1,1) departamento**": el par `(1,1)` se escribe junto a DEPARTAMENTOS.
- El tipo es **1:N**: se toma el máximo de cada lado.

> **Cuidado:** hay notaciones (Merise y algunas UML) que ponen la cardinalidad del lado opuesto. En el parcial, aclarar siempre la convención o escribir la oración. Lo que se evalúa es que el **significado** sea correcto.

Otro ejemplo de la cátedra, N:M con atributos en la interrelación:

```mermaid
flowchart LR
    S["SOCIOS"] ---|"(0,n)"| R{"Retiran N:M"}
    R ---|"(0,n)"| L["LIBROS"]
    r1(["retiró"]) --- R
    r2(["vence"]) --- R
    r3(["estado"]) --- R
    s1(["#legajo"]) --- S
    s2(["nombre"]) --- S
    l1(["#id"]) --- L
    l2(["nombre"]) --- L
    l3(["autor"]) --- L
```

`retiró` y `vence` son atributos de **cada préstamo**, no del socio ni del libro. Por eso van en la interrelación.

### ¿Dónde va un atributo: en una entidad o en la interrelación?

Se pregunta **de quién depende** el valor:

- Si depende solo del empleado, como el sueldo, es atributo de EMPLEADOS.
- Si depende del par empleado-departamento, como el porcentaje de dedicación cuando un empleado trabaja en varios departamentos, es atributo de la interrelación.
- En una 1:N, un atributo de la interrelación se puede "bajar" a la entidad del lado N sin perder nada. En una N:M, no.

---

## 3.6 Generalización y especialización (jerarquías "es un")

Cuando varias entidades comparten atributos, se agrupan en una **superclase** y las particularidades quedan en las **subclases**:

```mermaid
flowchart TB
    P["PERSONAS"] --- p1(["#dni"])
    P --- p2(["nombre"])
    P --- p3(["apellido"])
    P ---|"es un (total, solapada)"| G{"Tipo"}
    G --- C["CLIENTES"]
    G --- E["EMPLEADOS"]
    C --- c1(["saldo"])
    C --- c2(["habilitado"])
    E --- e1(["ingreso"])
    E --- e2(["cargo"])
```

- **Generalización:** de abajo hacia arriba. Descubro que CLIENTES y EMPLEADOS comparten dni, nombre y apellido, y los generalizo en PERSONAS.
- **Especialización:** de arriba hacia abajo. Las PERSONAS se especializan según su rol.
- Las subclases **heredan** los atributos y las interrelaciones de la superclase.

Dos restricciones caracterizan la jerarquía:

| Restricción | Opciones |
|---|---|
| **Completitud** | **Total:** toda persona es cliente o empleado. **Parcial:** puede haber personas que no son ni lo uno ni lo otro. |
| **Disyunción** | **Disjunta (exclusiva):** se es cliente **o** empleado, nunca ambos. **Solapada (inclusiva):** un empleado puede ser también cliente. |

---

## 3.7 Cuándo algo es entidad y cuándo atributo

Esta es la duda más frecuente al modelar. Reglas prácticas:

| Criterio | Conviene que sea **atributo** | Conviene que sea **entidad** |
|---|---|---|
| Existencia propia | No tiene sentido sin la entidad. | Tiene sentido por sí mismo. |
| Valores posibles | Texto libre, valor único. | Conjunto cerrado o controlado de valores. |
| Reutilización | Solo lo usa esta entidad. | Lo usan varias entidades. |
| Reportes y estadísticas | No se necesitan. | Se necesita filtrar o agrupar por él. |
| Cambios futuros | Rara vez cambia. | Puede crecer o modificarse. |
| Normalización | No genera redundancia. | Evita repetir datos. |
| Datos propios | No tiene. | Tiene sus propios atributos. |
| Ejemplos | Observaciones, fecha de solicitud, nombre | Estado, tipo, categoría, ciudad |

**Regla rápida:**

- Si el dato responde a **"¿qué es?"**, es **entidad**.
- Si el dato responde a **"¿cómo es?"**, es **atributo**.
- Si algo **debe controlarse, reutilizarse o reportarse**, es entidad. Por ejemplo, "estado del pedido" con valores codificados: la cátedra pide que los resultados de una visita "estén codificados para poder generar reportes".

### Historia en el tiempo

> **Regla de oro (de examen):** cuando una interrelación necesita **historia en el tiempo**, se transforma en una **entidad intermedia**. Si la interrelación tiene atributos temporales o descriptivos propios, no va como FK directa: va como entidad intermedia.

Ejemplo: "un vendedor trabaja en una sucursal". Si solo importa la sucursal actual, `Vendedor(legajo, ..., sucursal_id)`. Si hay que saber en qué sucursal estaba en cada momento (para atribuir ventas pasadas), hace falta `SucursalVendedor(legajo, nro_sucursal, fecha_desde, fecha_hasta)`. Es el caso de la pregunta 1 del cuestionario de diseño relacional.

---

## 3.8 Método de modelado (paso a paso)

Es el proceso de la cátedra, desarrollado:

1. **Analizar el enunciado** subrayando los **sustantivos**, que son candidatos a entidades o atributos, y los **verbos**, que son candidatos a interrelaciones.
2. **Formar la matriz de entidades:** una tabla con las entidades candidatas en filas y columnas. En cada celda se marca si existe una interrelación entre ese par y cuál es. Sirve para no olvidar ningún vínculo y para detectar los redundantes.
3. **Construir un primer DER** con entidades, interrelaciones e identificadores.
4. **Analizar las cardinalidades**: (mín, máx) de cada lado, escribiendo las dos oraciones.
5. **Detectar y eliminar redundancias.** Si hay un ciclo de interrelaciones y una se puede deducir de las otras, sobra.
6. **Convertir el DER en relaciones** (tablas), con las reglas de la sección 3.10.
7. **Implementar en el motor usando DDL** (unidad 7).

Durante todo el proceso hay que anotar los **supuestos semánticos**: lo que el enunciado no dice y se decidió asumir. En el parcial se piden explícitamente ("Indicar los supuestos que se asumieron para el diseño") y son lo que justifica las cardinalidades.

---

## 3.9 Ejemplo completo: servicio de taxis (de la cátedra)

> Modelar un servicio de taxis. Se tiene un registro de los taxis, sus choferes, los viajes que realizan, los clientes y el estado de los viajes. De los taxis se registrarán los datos del auto. De los choferes se anotarán sus datos personales y su asignación a los taxis. De los clientes, el teléfono, el domicilio y los viajes que realiza. De los viajes, el origen y el destino, la hora de pedido, la hora de inicio y la hora de fin.

**Paso 1: sustantivos y verbos.** Taxi, chofer, viaje, cliente, estado (sustantivos). Asignación (chofer–taxi), realiza (taxi–viaje y cliente–viaje), tiene estado (viaje–estado).

**Supuestos:**

- S1. Un chofer puede manejar distintos taxis en distintos turnos y un taxi lo manejan varios choferes. Se guarda la **historia** de asignaciones.
- S2. Cada viaje lo pide un único cliente y lo hace un único taxi con un único chofer.
- S3. El estado del viaje es un valor **codificado** (pedido, en curso, finalizado, cancelado), para poder reportar. Por eso es entidad.
- S4. Un cliente se identifica por su teléfono. Se asume una sola dirección habitual.

**Paso 2: matriz de entidades.**

| | TAXI | CHOFER | VIAJE | CLIENTE | ESTADO |
|---|---|---|---|---|---|
| **TAXI** | | asignado (N:M, histórica) | realiza (1:N) | | |
| **CHOFER** | | | conduce (1:N) | | |
| **VIAJE** | | | | pide (N:1) | tiene (N:1) |
| **CLIENTE** | | | | | |
| **ESTADO** | | | | | |

**Paso 3 y 4: DER.**

```mermaid
flowchart LR
    T["TAXIS"] ---|"(0,n)"| AS{"Asignado N:M"}
    AS ---|"(0,n)"| CH["CHOFERES"]
    as1(["#desde"]) --- AS
    as2(["?hasta"]) --- AS
    T ---|"(1,1)"| RE{"Realiza 1:N"}
    RE ---|"(0,n)"| V["VIAJES"]
    CH ---|"(1,1)"| CO{"Conduce 1:N"}
    CO ---|"(0,n)"| V
    CL["CLIENTES"] ---|"(1,1)"| PI{"Pide 1:N"}
    PI ---|"(0,n)"| V
    ES["ESTADOS"] ---|"(1,1)"| TI{"Tiene 1:N"}
    TI ---|"(0,n)"| V
    t1(["#patente"]) --- T
    t2(["marca, modelo, año"]) --- T
    c1(["#dni"]) --- CH
    c2(["nombre, apellido"]) --- CH
    v1(["#id_viaje"]) --- V
    v2(["origen, destino"]) --- V
    v3(["hora pedido, ?inicio, ?fin"]) --- V
    k1(["#teléfono"]) --- CL
    k2(["domicilio"]) --- CL
    e1(["#cod_estado"]) --- ES
    e2(["descripción"]) --- ES
```

**Paso 5: redundancias.** ¿La interrelación TAXI–VIAJE es redundante con CHOFER–VIAJE más la asignación? Podría deducirse el taxi de "qué taxi tenía asignado el chofer a esa hora", pero es frágil (cambios de turno a mitad de viaje). Se decide **mantenerla** y se anota como supuesto.

**Paso 6: esquema relacional.**

```text
Taxi(patente, marca, modelo, anio)
Chofer(dni, nombre, apellido)
Asignacion(patente, dni, desde, hasta)        -- PK (patente, dni, desde); FK patente -> Taxi, FK dni -> Chofer
Cliente(telefono, domicilio)
Estado(cod_estado, descripcion)
Viaje(id_viaje, origen, destino, hora_pedido, hora_inicio, hora_fin,
      patente, dni_chofer, telefono_cliente, cod_estado)
      -- FK patente -> Taxi, dni_chofer -> Chofer, telefono_cliente -> Cliente, cod_estado -> Estado
```

Si además se quisiera la **historia de estados** del viaje (cuándo pasó de "pedido" a "en curso"), `tiene` se convierte en entidad intermedia: `EstadoViaje(id_viaje, cod_estado, fecha_hora)`.

---

## 3.10 Del DER al modelo relacional: reglas de transformación

Es el paso que más se evalúa. Regla general de la cátedra: "Las entidades se convierten en tablas; las 1:N generan FK del lado N; las N:M generan una nueva entidad con FK a ambas; las 1:1 y las *es un* se pueden convertir en una tabla (si no hay muchos nulos) o en dos tablas".

### Regla 1: entidad fuerte → tabla

Cada atributo simple es una columna y el identificador principal es la PK. Los identificadores alternativos llevan `UNIQUE`.

### Regla 2: atributos especiales

| Atributo | Transformación |
|---|---|
| Compuesto | Se **aplana** en sus componentes: `domicilio` pasa a ser `calle`, `numero` y `ciudad`. |
| Multivaluado | **Nueva tabla** con FK a la entidad: `Telefono(dni, telefono)`, con PK compuesta (dni, telefono). **Nunca** `telefono1`, `telefono2`, `telefono3`: viola la 1FN. |
| Derivado | En general **no se guarda** (se calcula con una consulta). Se puede guardar por rendimiento, documentándolo y manteniéndolo con un trigger. |
| Opcional | Columna que admite `NULL`. |

### Regla 3: entidad débil → tabla con la clave de la fuerte

- Dependencia en **identificación**: PK = PK de la fuerte + discriminador. FK a la fuerte, normalmente con `ON DELETE CASCADE`.
- Dependencia en **existencia**: PK propia; FK `NOT NULL` a la fuerte.

### Regla 4: interrelación 1:N → FK en el lado N

```text
Departamento(depid, nombre, presupuesto)
Empleado(legajo, nombre, sueldo, depid, dedicacion)   -- depid FK -> Departamento
```

- Los atributos de la interrelación (`dedicacion`) van a la tabla del lado N.
- Si la participación del lado N es obligatoria (todo empleado tiene departamento), la FK es `NOT NULL`. Si es opcional, admite `NULL`.
- Alternativa, si el lado N tiene participación opcional y muy baja (casi todas serían `NULL`): una tabla intermedia `Trabaja(legajo, depid)` con PK = `legajo`.

### Regla 5: interrelación N:M → nueva tabla

```text
Socio(legajo, nombre)
Libro(id, nombre, autor)
Retira(legajo, id, retiro, vence, estado)
    -- FK legajo -> Socio, FK id -> Libro
    -- PK (legajo, id, retiro): un socio puede retirar el mismo libro varias veces
```

- La PK de la tabla intermedia es, **en principio**, la combinación de las dos FK.
- **Si el mismo par puede repetirse en el tiempo** (préstamos, asignaciones con historia), hay que agregar un atributo temporal a la PK (`retiro`) o usar un identificador propio.
- Pregunta de cuestionario: una N:M, al transformarse, "genera un tercer esquema de relación con claves foráneas apuntando a ambas entidades" (**V**). Y "PUEDE haber muchos registros vinculados de una entidad con un solo registro de la otra, y viceversa" (**V**).

### Regla 6: interrelación 1:1

Tres opciones:

1. **FK en una de las dos tablas**, con `UNIQUE`. Se pone del lado que tiene participación **obligatoria** para evitar nulos: si toda oficina tiene empleado pero no todo empleado tiene oficina, `Oficina(nro, ..., legajo UNIQUE NOT NULL)`.
2. **Fusionar** las dos entidades en una sola tabla, si ambas participaciones son obligatorias y siempre se consultan juntas.
3. **Tabla intermedia**, si ambas participaciones son opcionales y muy esparcidas.

> **Dirección de la FK en una 1:1 o en una "es un" (cátedra):** cuando se usan dos tablas, los registros de la tabla con **menor** cantidad de registros apuntan con una FK a la tabla de **mayor** cantidad. Por ejemplo, `Empleado.dni` apunta a `Persona.dni`, porque hay menos empleados que personas. Por eso es **falso** el V/F del primer parcial que dice "genera un nuevo campo en la tabla que tiene **mayor** cantidad de registros, que es FK a la tabla con **menor** cantidad": está al revés. Además, poner la FK del lado chico evita nulos.

### Regla 7: interrelación recursiva

- **1:N** (jefe-subordinado): FK a la misma tabla. `Empleado(legajo, nombre, legajo_jefe)`, con `legajo_jefe` FK → `Empleado`.
- **N:M** (pieza compuesta por piezas): tabla intermedia con dos FK a la misma tabla. `Composicion(pieza_compuesta, pieza_componente, cantidad, paso)`.

### Regla 8: interrelación ternaria → tabla con las tres FK

`Vende(vendedor, producto, cliente, fecha, cantidad)`. La PK depende de las cardinalidades. Si para un par (vendedor, producto) hay un único cliente, la PK es solo (vendedor, producto).

### Regla 9: generalización

| Estrategia | Tablas | Ventajas | Desventajas |
|---|---|---|---|
| **A. Una tabla por clase** | `Persona(dni, nombre)`, `Cliente(dni, saldo)`, `Empleado(dni, cargo)`, donde `dni` es PK y FK | Sin nulos, sirve para jerarquías solapadas | Joins para leer una persona completa |
| **B. Solo subclases** | `Cliente(dni, nombre, saldo)`, `Empleado(dni, nombre, cargo)` | Sin joins | Solo sirve si la jerarquía es **total** y **disjunta**; si es solapada, duplica datos |
| **C. Una sola tabla** | `Persona(dni, nombre, tipo, saldo, cargo)` | Simple, sin joins | Muchos nulos; las restricciones por tipo requieren `CHECK` |

### Resumen

| Elemento del DER | Resultado |
|---|---|
| Entidad fuerte | Tabla con su PK |
| Entidad débil | Tabla con PK = PK de la fuerte + discriminador |
| Atributo multivaluado | Tabla nueva (FK + valor) |
| 1:N | FK en el lado N |
| N:M | Tabla nueva con FK a ambas |
| 1:1 | FK `UNIQUE` en el lado obligatorio, o fusión |
| Recursiva | FK a la misma tabla, o tabla intermedia |
| Ternaria | Tabla con 3 FK |
| Generalización | 3 estrategias (A, B, C) |

---

## 3.11 Casos de cuestionario resueltos

**Red social: contactos entre usuarios.** Un usuario tiene muchos contactos, y cada contacto es otro usuario. Es una interrelación **recursiva N:M**:

```text
usuario(id, email, nickName, password)
contactos(idContacto1, idContacto2)      -- ambas FK -> usuario.id
```

Las opciones con `idContacto` dentro de `usuario` están mal, porque permiten un solo contacto por usuario (o repiten los datos del usuario).

**Árbol genealógico.** Cada persona tiene padre (y madre). Visto desde el hijo, es una **1:N recursiva**: un padre tiene muchos hijos y cada hijo tiene un padre. La FK va en el lado N, que es el hijo:

```text
personas(DNI, apellido, nombre, fechaNac, DNIPadre)   -- DNIPadre FK -> personas.DNI
```

Una tabla `padreshijos(DNIPadre, DNIHijo)` también funciona, pero es innecesaria para una 1:N y permitiría cargar dos padres. `personas(..., DNIHijo)` está mal, porque un padre con varios hijos no entra.

**Concesionaria: lista de precios por modelo.** Cada modelo pertenece a una marca, y cada lista de precios tiene una fecha de vigencia y un precio para cada modelo:

```text
Modelo(IDModelo, IDMarca, Nombre, Cilindrada, Potencia)   -- IDMarca FK -> Marca
Marca(IDMarca, Nombre)
ListaDePrecio(IDLista, FechaVigencia)
Precios(IDLista, IDModelo, Monto)                          -- PK (IDLista, IDModelo)
```

Poner `IDMarca` en `Precios` es redundante, porque la marca se deduce del modelo. Si `Modelo` no lleva `IDMarca`, se pierde la relación marca-modelo.

---

## 3.12 Errores frecuentes (lo que se penaliza)

1. **Poner FK en el DER.** El DER es **conceptual**: los vínculos se expresan con interrelaciones. Las FK aparecen recién al pasar a tablas.
2. **Modelar el sistema y no el dominio.** "El sistema registra..." no hace que SISTEMA sea una entidad.
3. **Grupos repetitivos:** `telefono1`, `telefono2`, `telefono3`, o `hijo1`, `hijo2`. Van en una tabla aparte.
4. **Perder el histórico** cuando el enunciado lo pide ("se deben guardar las modificaciones históricas", "montos históricos pagados"). Hace falta una entidad intermedia con fechas.
5. **Cardinalidades al revés.** Hay que escribir siempre las dos oraciones.
6. **Interrelaciones redundantes** que forman ciclos y se deducen de otras.
7. **Atributos en el lugar equivocado:** un atributo del vínculo puesto en una de las entidades de una N:M.
8. **Valores codificados como texto libre** cuando el enunciado pide reportar por ellos (estados, tipos, resultados).
9. **No escribir supuestos.** Sin supuestos, una cardinalidad discutible se toma como error.
10. **PK compuesta mal elegida** en tablas intermedias con historia: falta la fecha en la PK.

---

## Autoevaluación

<details>
<summary>1. ¿Cuál es la diferencia entre dependencia en existencia y en identificación? Da un ejemplo de cada una.</summary>

En **existencia**, la entidad débil no puede existir sin la fuerte, pero se identifica sola: un empleado (con CUIL) de una empresa. En **identificación**, además necesita la clave de la fuerte para identificarse: la habitación 101 del hotel X. Su PK es (id_hotel, numero).
</details>

<details>
<summary>2. Un alumno se inscribe en muchas materias y cada materia tiene muchos alumnos. Además se guarda la nota y la fecha de cada intento. ¿Cómo queda la tabla?</summary>

`Inscripcion(legajo, cod_materia, fecha, nota)`, con FK a `Alumno` y a `Materia`, y PK (legajo, cod_materia, fecha). La fecha va en la PK porque un alumno puede rendir la misma materia varias veces.
</details>

<details>
<summary>3. ¿Por qué `telefono1, telefono2, telefono3` es un mal diseño?</summary>

Es un grupo repetitivo, y viola la 1FN. Limita arbitrariamente la cantidad de teléfonos, produce nulos y obliga a buscar en tres columnas. Va en `Telefono(id_cliente, telefono)`.
</details>

<details>
<summary>4. ¿En qué caso una 1:1 conviene fusionarla en una sola tabla?</summary>

Cuando la participación es obligatoria de ambos lados y los datos se usan siempre juntos. Fusionar no genera nulos y ahorra un join.
</details>

<details>
<summary>5. En una jerarquía PERSONAS → CLIENTES / EMPLEADOS solapada, ¿se puede usar la estrategia "solo subclases"?</summary>

No. Si una persona es cliente y empleado a la vez, sus datos comunes quedarían duplicados en dos tablas y podrían volverse inconsistentes. Se usa una tabla por clase, o una sola tabla.
</details>

<details>
<summary>6. "El diario web debe guardar las modificaciones históricas de cada artículo". ¿Qué implica en el modelo?</summary>

Una entidad `VersionArticulo(id_articulo, nro_version, fecha, titulo, bajada, contenido, autor)`, débil por identificación respecto de ARTÍCULO. Sobrescribir los campos de ARTÍCULO pierde la historia.
</details>
