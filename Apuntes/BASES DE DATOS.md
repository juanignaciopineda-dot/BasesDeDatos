### **Bases de datos relacionales** 
Modelo formal que representa los datos mediante el uso de “Tablas” y prescribe una forma de administrarlos.  Decimos que es un modelo formal porque tiene el lenguaje apropiado para diseñar una base de datos.
Las bases de datos relacionales, principalmente garantizan el ACID. 

**Estas siglas representan**

- Atomicidad: Asegura que las transacciones se ejecuten por completo, o que no se ejecuten para nada. “o todo, o nada”
- Consistencia: Asegura que se verifican las reglas de consistencia indicadas en el diseño y que todos los usuarios recuperan al mismo tiempo la misma información.
- Aislamiento: Asegura que cada transacción se ejecuta de manera aislada e independiente de otras transacciones. (garantiza que la concurrencia no pise los datos, serializa las llamadas)
- Durabilidad : Asegura que una vez que la transacción se completa, los datos se registran de manera permanente. 

##### **Transacción** 
Conjunto de una o más operaciones sobre los datos almacenados en un SGBD que para garantizar la consistencia de los datos deben ejecutarse todas, o ninguna de las operaciones que la forman.

#### **Aspectos del modelo relacional**

#### **Estructura del modelo relacional**
- Relaciones
- Dominios
- Tuplas 
- Atributos
- Cardinalidad
- Grado 
- Claves

#### **Características del modelo relacional**

- Los valores son atómicos: La idea principal es que en una misma celda de la tabla el valor sea indivisible, a criterio del diseño.
- Cada tupla es única: Cuando hablamos de tuplas, hablamos de una fila de la tabla. Al garantizar que cada tupla sea única, evitamos tener valores duplicados ya sea por error o por coincidencia. 
- Los valores de un atributo son todos del mismo dominio: Generalmente, del mismo tipo de dato, pero dependiendo del diseño. Por ejemplo: Un nombre no puede ser un número. Una edad no puede ser menor que 0. 
- El orden de las tuplas no es significativo 
- Cada atributo tiene un nombre único.


#### **Dependencias Funcionales**
Es una restricción sobre el conjunto de tuplas que puede aparecer en una instancia de relación

**Definición formal:**  
Si X→Y (X determina a Y) se verifica en R si en ninguna instancia aceptable de R pueden existir dos tuplas t1 y t2 tales que: 

$$ t1[X] \ = \ t2[X] $$
$$  t1[Y] \ != \ t2[Y] $$
  
Cuando hablamos de que X → Y son relaciones (determinadas por el diseñador y las suposiciones tomadas) que indican que el valor de Y puede conocerse dado el valor de X.

> [Ejemplo: Supongamos un vehículo tal que:]
> 
> Si: Patente → Dueño.
> No pueden existir dos tuplas tales que 
> $$
> Patente \ t1 = Patente \ t2
> $$
> $$
> Dueño \ t1  != Dueño \ t2 
> $$
> Es inconsistente.
> Notar que en este caso, el diseño toma la suposición de que el auto no cambia de dueño nunca. Ya que Patente → Dueño
> Un caso mas real seria que: Patente → Marca y Modelo

#### **Implicación De Dependencias Funcionales**
Si una instancia R debe satisfacer un conjunto de dependencias funcionales F, puede que deba necesariamente satisfacer otra dependencia funcional X → Y no incluida en F. 
En ese caso se dice que: 
$$
F => X→Y 
$$
F implica que X determina a Y


#### **CLAVES**
Dado un esquema R y un conjunto de Dependencias Funcionales F, asociado se dice que X R  es una clave para el conjunto R si: 
$$
- X→R
    
- No \ existe \ ningún \ Z,X \ tal \ que \ F => Z → R $$
**En criollo:** 
Una clave es el valor que determina a todo un conjunto, pero además, es el conjunto mínimo que determina a este conjunto.

Por ejemplo:

| Patente | Nro de chasis | Nro de motor | Nro Lote |
| ------- | ------------- | ------------ | -------- |

Notar que: 
Patente → (Nro de chasis, Nro de motor, Nro Lote)
Pero además: (Patente, Nro de chasis) → (Nro de motor, Nro Lote)
Sin embargo, la clave es la patente y no el par. Ya que es el conjunto mínimo que determina a todo lo demás.

#### **Clave Foránea**
Sea un conjunto de atributos  Y S  e  Y R, con Y clave de R y con S y R relacionadas, se dice que Y es clave foránea de S en R si toda instancia de S tiene todas sus tuplas con valores Y que existen en R.

En Criollo: 
Si un atributo (o muchos) es clave de una tupla y además, pertenece a otra tupla que está relacionada con la primera. Se dice que este atributo es clave foránea.

Por ejemplo:
Si tomamos la tupla AUTO:

| Patente | Nro de chasis | Nro de motor | Nro Lote |
| ------- | ------------- | ------------ | -------- |

Con clave patente y además tomamos una segunda tupla MULTA:

| Fecha | Velocidad | Ubicación | Patente |
| ----- | --------- | --------- | ------- |

Notar que con el simple hecho de tener la patente del vehículo, podremos tener todos los datos de la tupla auto. 
Por tanto, el atributo Patente es clave foránea de AUTO en MULTA.
Patente es clave de auto, y en multa es clave foránea.

Notar que la definición también agrega  “si toda instancia de S tiene todas sus tuplas con valores Y que existen en R” . Quiere decir que TODAS las patentes que pertenezcan a la tupla MULTA, deben pertenecer a la tupla AUTOS. 

De no ser así, sería una Inconsistencia.

#### **DIAGRAMA ENTIDAD - INTERRELACIÓN**
Es una herramienta no formal de alto nivel para el modelado conceptual de los datos, tiene por objetivo principal capturar el contenido semántico de un dominio de problema para convertirlo en un diseño relacional.

##### **Elementos del DER**
- Entidad: Objeto del mundo real. Una entidad se describe usando un conjunto de atributos
- Conjunto de entidades: una colección de entidades similares
- Cada entidad tiene una clave única 
- Cada atributo tiene un dominio  
- Interrelaciones: Son vínculos semánticos entre un conjunto de entidades, las interrelaciones también pueden tener atributos.

Para modelar identificamos un conjunto de entidades, los atributos comunes de interés a los fines del problema y las interrelaciones entre los conjuntos de entidades.

##### **Tipos de entidades** 
- Entidades fuertes: Poseen atributos propios que definen una clave.
- Entidades débiles: Necesitan de atributos de una entidad fuerte para formar su propia clave.

##### **Interrelaciones:** 
Es una asociación entre dos o más entidades, por otra parte un conjunto de interrelaciones es la colección de interrelaciones similares.

Tipos de Interrelaciones (cardinalidad)

- Relaciones 1 a 1
- Relaciones 1 a Muchos
- Relaciones Muchos a Muchos

Una forma cómoda de definir los tipos de interrelaciones es: tomar una tupla de una entidad y estudiar cuantas posibilidades de repetirse tiene.

Por ejemplo:
Si se tiene la entidad Hotel y la entidad habitación relacionadas, la pregunta es: ¿Cuántas habitaciones tiene UN hotel? ¿Cuántos hoteles tiene una habitación?

Proceso de desarrollo de un diagrama de entidad - interrelación
- Analizar el enunciado detectando los sustantivos y sus interrelaciones, los sustantivos son candidatos a entidades
- Formar la matriz de entidades 
- Construir un primer DER 
- Análisis de cardinalidades
- Detectar y eliminar redundancias
- Convertir el DER en entidades relacionales

##### **Matriz de entidades**
Suponiendo que nuestros sustantivos son: País, domicilio y provincia.

| -         | País    | Domicilio | Provincia |
| --------- | ------- | --------- | --------- |
| País      | X       | Contiene  | Contiene  |
| Domicilio | Está en | X         | Está en   |
| Provincia | Está en | Contiene  | X         |

#### Formas Normales
Se utilizan para determinar inconsistencias. Son como la “regla” que determina si el modelo DER es correcto o incorrecto.

##### **Forma Normal 1** 
La relación no debe tener grupos repetitivos, es decir debe tener atributos atómicos.

##### **Forma Normal 2**
Además de cumplirse FN1, se debe cumplir que:
Ningún atributo no clave es funcionalmente dependiente de solo una parte de la clave.

Es decir, una parte de la clave no puede determinar a algún atributo no clave.
Además, si en una tabla hay atributos distintos de la clave, que dependen funcionalmente de la clave. No cumple con FN2. 
Como dependen funcionalmente de la clave, cada vez que la clave se repita este valor también se va a repetir lo cual es inconsistente o puede generar inconsistencias.
La idea es que una clave foránea en una tabla pueda repetirse, mas no así los demás atributos con la misma clave.
Gráficamente:

| Atributo (Clave) 1 | Atributo (Clave) 2 | Atributo 1 | Atributo 2 |
| ------------------ | ------------------ | ---------- | ---------- |
| A                  | B                  | F          | G          |
| A                  | C                  | J          | K          |
| C                  | B                  | L          | G          |

como Clave 2 → Atributo 2 pero la clave es el conjunto de los atributos clave, no cumple con FN2

##### **Forma Normal 3**
Además de cumplirse la FN3, se debe cumplir que:
Ningún atributo no clave, es funcionalmente dependiente de otro atributo no clave. 

##### **Forma Normal De Boyce Codd** 
Un esquema de relación está en FNBC si y sólo si toda dependencia funcional no trivial, tiene como lado izquierdo una clave candidata.

###### **Dependencias Multivaluadas** 
Formalmente: 
Si R es un esquema de relación y X, Y están incluidos en R podemos definir entonces una dependencia multivaluada  X →→ Y (X multidetermina a Y),  como una descripción de cualquier instancia r de R, según para cada valor de X existe un conjunto bien definido de Y, y ese conjunto es independiente del resto de atributos R- (XY).

En criollo: Un atributo  X de una tabla, puede definir un conjunto finito de otro atributo Y de la tabla, pero además este atributo Y, no puede ser definido por ningún atributo de la tabla. (que no sea X)

##### **Forma Normal 4**
Un esquema de relación está en forma normal 4 con respecto a una dependencia jerárquica si para toda dependencia multivaluada de la dependencia jerárquica no trivial de la forma 

X →→ Y,  X es una clave candidata de R.
###### **Dependencia jerárquica** 
Una dependencia jerárquica (también conocida como relación recursiva o de auto-referencia) ocurre cuando los elementos de una misma entidad están relacionados entre sí siguiendo una estructura de niveles, como un árbol. 


##### **Dependencia de junta** 
Decimos que un esquema de relación tiene dependencia de junta con respecto a otros esquemas de relación, cuando se puede realizar una descomposición de junta sin pérdida.
##### **Forma Normal 5** 
Una tabla está en FN5 si no existe una dependencia de junta en la que los $R_i$ no son triviales o claves de $R$. 
 
### **Bases de datos NO relacionales** 
No SQL significa Not Only SQL
Es un diseño de bases de datos orientada a documentos

- Los datos se almacenan en colecciones de documentos que guardan información sobre objetos de una misma entidad/clase.    
- Los documentos se graban en JSON o en BJSON
- Los documentos se pueden embeber unos dentro de otros, formando una estructura de tipo jerárquica.
- En los documentos los valores de los datos se almacenan dentro de conjuntos clave-valor.
- Los valores pueden ser de diferentes tipos: números, cadenas de caracteres, decimales, arreglos de valores, otros documentos, fechas, etc.
- Los documentos de una colección deberían almacenar documentos de datos de objetos de un mismo tipo.
- Los documentos de una misma colección no necesariamente deben tener los mismos esquemas JSON.
- Por diseño se deberían identificar qué datos son obligatorios y cuáles opcionales.

##### **Objetivos de diseño**
- Almacenar los datos
- Proveer la mejor performance 
- Requerir un monto razonable de hardware

Notar que en los objetivos de diseño, no está contemplado mantener la integridad referencial de los datos.

##### **SQL Vs NOSQL**

| SQL                                                                                                   | NOSQL                                                                                    |
| ----------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Diseño orientado a modelar el dominio del problema y con foco en el control de integridad referencial | Diseño orientado al almacenamiento de grandes bancos de datos priorizando la performance |

##### **Embeber**
Embeber es la práctica de guardar datos relacionados dentro de un mismo documento, en lugar de separarlos en tablas distintas como se haría en una base de datos SQL 

Ventajas 
- Se puede recuperar toda la información relevante en una sola operación.
- Evita joins (juntar todos los datos una vez encontrado las relaciones) y accesos múltiples a las bases de datos.

Desventajas
- Repeticiones de los datos 
- Recuperación de información que no es relevante.

##### **Referenciar**

Es la técnica en NoSQL que más se parece a lo que se hace en las bases de datos relacionales, en lugar de meter todo el contenido dentro de un solo documento, se guarda un identificador (un ID) que apunta a otro documento. 
Una referencia es análoga a las foreign key de SQL

Ventajas 
- Documentos más pequeños.
- Menor duplicación de los datos.

Desventajas
- Se necesita más de una consulta para recuperar los datos o bien usar $lookup (que veremos más adelante) con impacto en la performance.

##### **Criterios de diseño**

Embeber es la mejor opción siempre que no haya razones ineludibles para no embeber. (Siempre que se pueda, es mejor embeber)

- Tener que acceder a objetos independientemente, es una razón ineludible para referenciar.
- Evitar los joins / lookups si se puede pero no temerles si mejoran el diseño.
- Los arrays enormes no son bien manejados, pueden provocar overflow de los documentos.
- El diseño de los esquemas estará supeditado (dependerá) al uso que se prevé por parte de la aplicación para hacerla más performante.

### **Algebra Relacional**
Es un lenguaje de consulta teórico que describe cómo manipular conjuntos de datos (llamados "relaciones") para obtener resultados. 
Los DML SQL basan su estructura en el álgebra relacional o en el cálculo relacional. 

Formalmente: 
##### **Algebra Relacional**
Es un conjunto de operaciones de alto nivel que operan sobre relaciones, indica los procedimientos para obtener un conjunto de datos.

##### **Cálculo Relacional**
Notación que permite definir de manera declarativa un conjunto de datos a ser recuperado.

##### **Operaciones del Álgebra Relacional**

###### **Proyección**
Permite obtener un subconjunto de las columnas de una relación. Es una operación unaria, es decir, se opera sobre una sola relación. Si visualizamos la relación como una cuadrícula, la proyección es un corte vertical.

La proyección selecciona columnas específicas de una relación y descarta las demás. Su objetivo es reducir el grado de la tabla (el número de atributos) para quedarse solo con la información pertinente. 
Además, esta operación, siempre elimina los repetidos.

###### **Selección**   
Es una operación unaria que permite obtener un subconjunto de las tuplas de una relación según un criterio.

La selección examina cada fila de la tabla y verifica si cumple un "predicado" (una condición lógica). Si la cumple, la fila pasa al resultado; si no, se descarta .

Si dijimos que la proyección era un corte vertical, entonces la selección es un corte horizontal.

###### **Unión**
La unión, es un operador binario que se aplica sobre dos instancias de relaciones que tienen los mismos atributos y da como resultado una instancia de relación que tiene la tuplas de ambas, las duplicaciones son eliminadas.

###### **Diferencia** 
La diferencia es un operador binario que se aplica a dos instancias de un mismo esquema y da como resultado otra instancia del esquema de relación que tiene las tuplas del primer esquema de relación que no se encuentran en el segundo.

Nos permite encontrar qué elementos son exclusivos de una tabla 
###### **Intersección**
La Intersección se aplica a dos instancias de relación de un mismo esquema de relación y da como resultado una instancia de relación que tiene las tuplas que son idénticas en ambas. 

Curiosamente, la intersección es una operación "derivable". En matemáticas de bases de datos, se dice que se puede obtener el mismo resultado usando la Diferencia:
$$A B = A - (A - B) $$
###### **Producto Cartesiano**
El producto cartesiano es un operador binario que dadas dos instancias de relación r y s de rangos A y B, el producto cartesiano R S  será una relación de rango a + b, conteniendo todas las tuplas que surjan de combinar las tuplas de r con las tuplas de s. donde las primeras  “a” columnas corresponden a “r” las segundas “b” columnas corresponden a ”s”.

A diferencia de las operaciones anteriores (unión, intersección, diferencia), el producto cartesiano no requiere que las tablas sean iguales. Su objetivo es combinar todas las filas de una tabla con todas las filas de la otra 

Aunque parezca una operación que genera datos "basura" porque no hay un filtro, es extremadamente útil para:

- Generar combinaciones: Para crear todas las variantes posibles de un producto.
- Reportes complejos: Cuando se necesita una cuadrícula base (por ejemplo, todos los meses del año contra todos los departamentos de una empresa) para luego llenarla con ceros si no hubo ventas.
- Cimientos del JOIN: Matemáticamente, un INNER JOIN es simplemente un Producto Cartesiano seguido de una Selección (). Primero se junta todo con todo, y luego se filtra donde los IDs coincidan.

El caso donde los ID coinciden, se da gracias a las claves foráneas y a las claves primarias del modelo relacional.

###### **Junta Natural**
La Junta Natural es la versión más "inteligente" y automática de las operaciones de unión de tablas.

Sus dos reglas de oro:

- Igualdad implícita: Une las filas solo donde los valores de las columnas con nombres idénticos coinciden.
- Eliminación de duplicados: A diferencia del Producto Cartesiano o el Join común, la Junta Natural elimina la columna repetida en el resultado final. Si ambas tablas tienen la columna ID, en el resultado solo aparecerá una vez.
Formalmente : 
$$ rs = WYZ ( r(W) = s (W) (rs)) $$

Donde: 
W = $rs$
r(W) = valores de r para los atributos de w
s(w) = valores de s para los  atributos de w
Y = R - W
Z = S - W 

###### **Otros tipos de juntas**
- Right outher join 
El Right Join devuelve todas las filas de la tabla de la derecha y las combina con las filas de la tabla de la izquierda donde haya coincidencia. 

- Left outher join
El Left Join garantiza que todas las filas de la tabla de la izquierda aparecerán en el resultado, sin importar si encontraron una pareja en la tabla de la derecha o no. 

- Full outher join
Combina los resultados de un Left Join y un Right Join en una sola tabla.
	 - Si hay coincidencia entre las tablas, une las filas.
	 - Si hay filas en la izquierda que no tienen pareja en la derecha, las muestra con NULL en las columnas de la derecha.
	- Si hay filas en la derecha que no tienen pareja en la izquierda, las muestra con NULL en las columnas de la izquierda.

###### **División ()**
Dadas dos instancias de relación r y s con 
 $r \in R = {a1, ... ,an , b1, ... , bn}$  y $s \in R = {b1, ... , bn}$

Decimos que $rs$ será la relación $t \in T = {a1, ... , an}$ con el mayor conjunto posible de tuplas con $ts$ incluido en r y cada tupla de t verifica que concatenada con toda tupla de s da alguna tupla de r.

Si el Producto Cartesiano servía para multiplicar y crear todas las combinaciones posibles, la División sirve para filtrar basándose en la totalidad. 

Al igual que otras operaciones teóricas, no existe un comando DIVIDE en SQL. Para lograr este efecto, tenemos que usar una lógica de "doble negación" (lo cual suena raro, pero es muy efectivo).
La lógica es: "Dame los empleados para los cuales no existe ninguna habilidad en los requisitos que ellos no tengan".

### **SQL Como DDL (Data definition language)**

###### **Comando CREATE**
Es el primer comando que deberíamos crear si queremos implementar una base de datos.
Básicamente crea un schema o una base de datos.

Sintaxis:
```
CREATE {DATABASE | SCHEMA} [IF NOT EXISTS] db_name 
[create_specification .. [create_specification] .. ] create_specification :
[DEFAULT] COLLATE collation_name
```

###### **Comando ALTER**
Modifica algo que ya existe, es como redefinir algo definido con el create.

Sintaxis:
```
ALTER {DATABASE | SCHEMA} {db_name} alter_specification [alter_specification]...   alter_specification: [DEFAULT] CHARACTER SET charset_name | [DEFAULT] COLLATE collation_name
```

###### **Conjunto de caracteres**
Es un conjunto de símbolos y codificaciones.

###### **Colación**
Es un conjunto de reglas para comparar caracteres en un conjunto de caracteres.


**Estas últimas dos definiciones se aplican por capas, es decir, una colación o un conjunto de caracteres, puede definirse en distintos niveles** 

- Servidor
- Base de datos
- Tabla
- Conexión

###### **Tipos de datos**

Tipos de datos enteros:
- TINYINT (1 byte)
- SMALLINT (2 bytes)
- MEDIUMINT (3 bytes)
- INT (4 bytes)
- BIGINT (8 bytes)

Tipos de datos DATE:
- DATE TIME (YYYY-MM-DD-HH-MM-SS)
- DATE (YYYY-MM-DD)
- TIMESTAMP (YYYYMMDDHHMMSS)
- TIME (HH:MM:SS)
- YEAR (YYYY)

Otros tipos de datos
- CHAR
- VARCHAR
- BINARY
- VARBINARY (Variable binary (análogo a varchar))
- BLOB(Big Long binary)
- TEXT (archivos de texto MUY grandes)
- ENUM
- SET (Es como un enum, pero con muchos valores por atributo)

###### **Crear tablas** 

Sintaxis básica:
```
CREATE [TEMPORARY] TABLE [IF NOT EXISTS] table_name [(create_def, ....)]
[table_options] [select_statement]
```
con:
```
// create_def: 

column_definition 


| [CONSTRAINT [Symbol] PRIMARY KEY [index_type] (index_col_name,....) ]
| KEY [index_name] [index_type] (index_col_name,....) 
| INDEX [index_name] [index_type] (index_col_name,....) 
| [CONSTRAINT [Symbol]] UNIQUE [index] [index_name] [index_type] (index_col_name,....) 
|[FULLTEXT|SPATIAL] [INDEX] [index_name] (index_col_name,....) 
| [CONSTRAINT [Symbol]] FOREIGN KEY [index_name] (index_col_name,....) [reference_definition]
| CHECK (expr)
```

  luego: 
  ```
  column_definition:
  col_name_type [NOT NULL | NULL] {DEFAULT default_value} [AUTO_INCREMENT] [UNIQUE KEY]
  
  
  reference_definition:
  REFERENCES tbl_name [(index_col_name, ..)] [ON DELETE reference_option] [ON UPDATE reference_option]
  
  reference_option:
  RESTRICT|CASCADE|SET NULL| NO ACTION
  
  table_options: 
  table_option [table_option] ...
  ```
 

### **Consultas SQL DML - Data Manipulation Language**

El DML (Lenguaje de Manipulación de Datos) se utiliza para gestionar la información contenida en las tablas. Tiene 4 instrucciones básicas:

- INSERT: Permite insertar una nueva fila en una tabla.
- UPDATE: Permite actualizar o modificar valores existentes de una tabla.
- DELETE: Permite eliminar un registro (fila).
- SELECT: Permite recuperar y visualizar datos.

##### **Comando SELECT**
Antes de presentar el comando SELECT, debemos aclarar dos definiciones fundamentales de paradigmas de programación:

###### **Lenguaje Procedural**
En programación, un lenguaje procedural es aquel que se basa en procedimientos o instrucciones consecutivas. El programador debe indicar el "paso a paso" (el cómo) para llegar a un resultado.

###### **Lenguaje Declarativo**
El lenguaje declarativo es un paradigma de programación que se basa en describir el resultado deseado. El programador indica qué quiere obtener y el sistema decide la mejor manera de procesarlo.

¿Por qué estas dos definiciones?
El comando SELECT es netamente declarativo. Este comando devuelve siempre una tabla con los valores deseados. Al ser declarativo, el comando requiere que la forma de pensar la llamada esté orientada a lo que quiero y no a cómo buscar lo que quiero.

Estrategia recomendada (Algorry): Pensar el SELECT como una herramienta de conjuntos. La lógica debe ser generar un conjunto de datos a partir de otro, unirlo con otro generado, filtrar elementos, etc.

Sintaxis básica
Recordando que este comando devuelve siempre una tabla:

- Todo comando SELECT comienza con la palabra SELECT.
- Lo más básico es devolver una tabla con constantes (literales):

```
SELECT 12 //Devuelve una tabla con una fila y una columna que contiene el valor 12 
```

- Podemos asignar un nombre (Alias) a la columna de la tabla que vamos a devolver:
```
SELECT 12 AS Numeros // Devuelve: 
```

| Numeros |
| ------- |
| 12      |
- Se pueden incluir expresiones aritméticas dentro de un select:

```
SELECT (10 + 2) AS Números //Devuelve:
```

| Numeros |
| ------- |
| 12      |
- Al separar los elementos por comas, definimos nuevas columnas:
```
SELECT 12 AS numeros, "Numero doce" AS palabras //Devuelve:
```

| Números | Palabras    |
| ------- | ----------- |
| 12      | Número doce |
 
Nota: Las cadenas de caracteres son detectadas como constantes al igual que los números. Esto aplica para todos los tipos de datos (fechas, booleanos, etc.).


- Selección desde Tablas
Para seleccionar columnas específicas de tablas específicas de la base de datos:
```
SELECT First_Name, Last_Name FROM Actor;
```

Resultado (Proyección):
Tabla : ACTOR

| First_Name | Last_Name |
| ---------- | --------- |
| ….         | ….        |
En el caso de querer obtener todos los atributos (columnas) de una tabla, utilizamos el asterisco 

```
SELECT * FROM ACTOR;
```

| First_Name | Last_Name | ….  |
| ---------- | --------- | --- |
| ….         | ….        | ….  |

- Filtrado de Datos
Estos comandos son útiles para definir constantes y filtrar columnas. Para filtrar filas, utilizamos el comando WHERE:
```
SELECT * FROM ACTOR WHERE First_Name = 'JENNIFER'
```
Resultado (Selección):

| First_Name |
| ---------- |
| JENNIFER   |

Orden de ejecución lógico: Aunque el SELECT se escribe primero, el motor de la base de datos ejecuta primero el FROM para ubicar la tabla, luego el WHERE para filtrar las filas y, finalmente, el SELECT para mostrar las columnas.

En términos de Álgebra Relacional: Primero se ejecuta la selección () y luego la proyección ().

###### **Predicados y Operadores Útiles**
Dentro de la cláusula WHERE (o en cualquier predicado de filtro), podemos usar:
- AND / OR: Operadores lógicos para combinar condiciones.
- <> o != : Operador de "distinto de".
- >= , <= : Comparadores de mayor/menor o igual.
- IN (x, y, z): Define una lista de valores específicos que queremos traer.
- LIKE: Operador para trabajar con strings. Ejemplo: "x%" selecciona valores que empiezan con "x". El símbolo % representa cualquier cantidad de caracteres. 
	Además, encerrar palabras con ‘%Palabra%’, filtra los strings según si contienen la cadena de caracteres encerrada.
- ORDER BY: Cláusula que ordena la tabla final. Puede ser ASC (Ascendente) o DESC (Descendente). Se pueden usar comas para definir múltiples criterios de ordenación.
- GROUP BY: Agrupa los resultados bajo un criterio específico (usualmente para realizar cálculos)
- Funciones de agregación: Realizan cálculos sobre un conjunto de valores y devuelven un solo resultado:
	- COUNT(): Cuenta registros.
	- MAX(): Valor máximo.
	- MIN(): Valor mínimo.
	- AVG(): Promedio.
	- SUM(): Suma total.
    

###### **Operador Between**
El operador BETWEEN es, esencialmente, un atajo de conveniencia. Se utiliza en la cláusula WHERE para filtrar datos dentro de un rango inclusivo. 

Sintaxis: 
```
SELECT columnas FROM tabla WHERE columna BETWEEN valor1 AND valor2
```


###### **Cláusula HAVING** 
La cláusula HAVING es un filtro especializado que se aplica sobre los resultados de las Funciones de agregación.

A menudo se confunde con el WHERE, pero su diferencia radica en el momento de ejecución:

- WHERE: Filtra filas individuales antes de que se realice el agrupamiento.
- HAVING: Filtra grupos después de que se ha ejecutado el GROUP BY.

###### **JION**
El JOIN (o Reunión) es la operación que nos permite combinar filas de dos o más tablas basándose en una columna relacionada entre ellas. 

En las bases de datos relacionales, la información está normalizada (dividida en varias tablas para evitar repeticiones). El JOIN es la herramienta que "pega" esas piezas para que el usuario final pueda ver la información completa. 

Teóricamente, el join ejecuta un producto cartesiano y luego hace una selección tal que Fk=Pk, sin embargo, en SQL podemos ejecutar un join tal que la selección se a gusto del programador, siempre y cuando ambas tablas tengan algún atributo para comparar (del mismo tipo)

Sintaxis de un join:
```
SELECT * From Persona JOIN Habilidad on Persona.Dni = Habilidad.Dni
```


Selecciona todo de persona junto a habilidad y muestra todas las tuplas que cumplan el on (Hab.dni = Pers.dni)

###### **Left Join**
Así como en el álgebra relacional, el Left join trae el producto cartesiano de las tuplas de la izquierda con las de la derecha y luego aplica selección a todos los valores que matchean con el predicado o que pertenezcan a la tabla de la izquierda.

Es decir, el Left join garantiza que todos los registros de la izquierda están en el resultado aunque no matchean con el predicado.

######**Right Join** 
Así como en el Left, el Left join trae el producto cartesiano de las tuplas de la izquierda con las de la derecha y luego aplica selección a todos los valores que matchean con el predicado o que pertenezcan a la tabla de la derecha.

Es decir, el Right join garantiza que todos los registros de la derecha están en el resultado aunque no matchean con el predicado.

###### **Full Join** 
El full join sirve para traer todo el conjunto de tablas unidas por un predicado, pero, también las tuplas que no cumplan con el predicado. 

Es decir, se hace el producto cartesiano entre dos tablas, se selecciona las tuplas que cumplen el predicado, luego, todas las tuplas que tengan el atributo de predicado en null (tanto de la derecha como de la izquierda) se agregan a la tabla en el orden que existen.


La sintaxis básica de este join es una unión de el left con el right.
```
SELECT * FROM persona LEFT JOIN ON Persona.IdHabilidad = Habilidad.IdHabilidad 

UNION

SELECT * FROM persona RIGHT JOIN ON Persona.IdHabilidad = Habilidad.IdHabilidad 

WHERE persona.IdHabilidad IS null

// El Where, es para evitar duplicados.

```

###### **Subconsultas**
Las subconsultas (o consultas anidadas) son, básicamente, una consulta dentro de otra. Si seguimos la estrategia de "pensar en conjuntos", una subconsulta es un conjunto auxiliar que se genera para que la consulta principal lo use como filtro o como fuente de datos.

  
### **Programación con SQL**
Existen funcionalidades de los motores SQL que permiten poder automatizar funciones SQL mediante programación.

Tipos de Programas

- Stored Procedures
- Triggers
- Funciones de usuario

###### **Store Procedures:**
Un procedimiento almacenado es un conjunto de instrucciones SQL que se guardan en el servidor de la base de datos bajo un nombre. En lugar de enviar una consulta larga desde una aplicación, solo se llama al procedimiento por su nombre y este se ejecuta en el servidor. 

Los SP son muy similares a una función común y corriente, tanto que la única razón por la que no tienen el mismo nombre es porque no retornan valores.

Estructura común: 
```
// DELIMITER
CREATE PROCEDURE DoSomething(IN p1 INT, OUT p2 nvarchar(25))
BEGIN
.
.
.

END
//
DELIMITER;
```


###### **Declaración de variables**
```
// Declaracion normal
DECLARE var_name [....] type [DEFAULT value]

// Asignacion de valores a una variable
SET var_name = expr  [, var_name = expr] ..

// Guadar el valor de una columna en una lista de variables
SELECT col_name [...] INTO var_name [...] FROM table_expr ..

// Otra forma de hacer el comando de arriba
SET var_name = SELECT col_name[...] FROM table_expr
```

###### **Sentencias de control**
Estructura condicional IF
```
IF Search_condition
	THEN statement_list
	[
	ELSEIF search_condition 
	THEN statement_list
	]...
	[ELSE statement_list]
END IF
```

Estructura condicional CASE
```
CASE case_value
WHEN when_value THEN 
	statement_list
[
	WHEN when_value THEN statement_list
]
[
	ELSE statement_list
]	
```
 
 El uso de estos condicionales puede ser utilizado en un select

```
SELECT
	CASE num_heads
		WHEN 0 THEN 'ZOMBIE'
		WHEN 0 THEN 'HUMAN'
		
		ELSE 'ALIEN'
	END AS race
FROM USER
```


###### **Bucles en SQL**

El Loop:
```
LOOP
	statement_list
END LOOP label 


LEAVE label 

ITERATE label
```

El While 
```
WHILE search_condition DO
	statement_list 
END WHILE
```

El repeat (repetir hasta)
```
REPEAT 
	statement_list
UNTIL search_condition 
```

###### **Cursores**
La idea de un cursor, es recorrer los valores que el select devuelve
```
DECLARE cursor_name CURSOR FOR select_statement 
OPEN cursor_name
FETCH cursor_name INTO var_name [,var_name] ...
CLOSE cursor_name
```

###### **Desencadenadores**
Un desencadenador o trigger, es un disparo de una instrucción dada una condición.
Sintaxis:
```
CREATE TRIGGER 
trigger_name trigger_time trigger_event ON tbl_name 
FOR EACH ROW
	BEGIN 
		trigger_body
	END

// Con:
trigger_time {
BEFORE, 
AFTER
}

trigger_event {
INSERT
DELETE
UPDATE
}
```

**Tablas OLD**
Old es un alias para una tabla que contiene los campos con los valores antes de ser modificados o eliminados.
Una columna OLD es solo lectura, no puede ser escrita.

**Tablas NEW**
NEW es un alias para una tabla que contiene los campos con los valores DESPUES  de ser modificados o insertados.


### **Procesamiento y optimización de consultas**
El objetivo es lograr responder a una consulta de la manera mas eficiente posible 
Si bien, no hay una única forma de formular una consulta, ni hay una única forma en la que el motor realiza la búsqueda, existen formas en las que se puede ser mas optimo.

**¿Qué se necesita?**
- Modos declarativos para especificar consultas SQL
- Habilidad para derivar automáticamente un programa eficiente desde una especificación declarativa.
- Habilidad para generar automáticamente un programa.

El interprete
Las implementaciones reales de los SGBD no usan operadores del algebra relacional sino algo muy parecido.

###### **Actividades de interpretación**
- Distinguir predicados de junta con predicados de no-junta (locales)
- Formar operadores de recuperación sobre cada relación usando predicados locales
- Juntar las relaciones de a pares en cualquier orden usando predicados de junta

###### **Salida del interprete SQL**
Es una expresión relacional que puede ser optimizada. 

###### **El optimizador**
Debe generar las alternativas posibles de resolución de la expresión del algebra y tomar la de menor costo. Para eso utiliza una optimizacion basada en reglas, las reglas definen operaciones algebraicas equivalentes llamadas transformaciones.

El interprete convierte las sentencias SQL al algebra relacional (o equivalente) usando productos cartesianos.

El optimizador aplica las transformaciones para reescribir la expresión. Reglas Generales: 
- Empujar los predicados de selección dentro de la expresión tan lejos como sea posible.
- Eliminar los atributos innecesarios tan pronto como sea posible.
- Intercambiar el orden de las juntas para encontrar el mas eficiente.

Existen reglas de reescritura que son operaciones algebraicas (usando propiedades) que optimizan el motor rediseñando la consulta de manera que las operaciones que son de computo mas complejo se remplazan por operaciones de computo mas eficiente. Las mas comunes: 
- Mapear productos cartesianos a juntas.
- Mover selecciones dentro de juntas.
- Aplicar asociatividad y conmutatividad
	Motivo: 
	- Los algoritmos de junta no son simétricos (el costo de hacer un join no es conmutativo, puede disminuir según la operación)

##### **Algoritmos de resolución de juntas**
- Iteración ingenua
	Consiste en examinar todos los pares posible de tuplas 
- Iteración por bloques (paginas)
	Consiste en tomar un bloque e iterar en la otra relación buscando los que se igualan (Si se pueden tener todos los bloques de una relación siempre en memoria, mejor)
- Método Hash
	Armar en memoria una tabla hash de los valores de los atributos de junta de la relación mas pequeña, recorrer la otra relación aplicando la función hash y buscando las tuplas en la tabla hash.
- Uso de índices 
	Estructuras de ordenación mantenidas por el SGBD que permiten el acceso directo (Muy útil si solo una fracción de la segunda relación participa de la junta)
- Sort merge 
	Ordenar las relaciones y luego recorrerlas secuencialmente. 

**Conclusiones**
- Si podemos enumerar todos los planes, podremos evaluar los costos de todos los planes. Seleccionando el plan mas económico identificamos el programa mas eficiente que implementa la consulta y lo programamos para automatizarlo.

### Transacciones
Recordando un poco el principio de la materia, definimos transacción.

###### **Transacción**
Es una sucesión de operaciones que forman una unidad de trabajo sobre la BD.

El proceso de una transacción se caracteriza por tener un punto de partida definido (llamado begin) del cual se desprende un paquete de operaciones que deben ejecutarse de manera discreta, es decir, o todas o ninguna. Luego de finalizadas las operaciones existe una "bandera" que indica el estado de la transacción llamada commit.

Ciclo de vida de una transacción 

$$ BEGIN --> Op_1 --> Op_2 \ ...  --> Op_n --> COMMIT $$
Las transacciones son fundamentales para garantizar el ACID 

###### **Logs**
Los logs son como una bitácora que va escribiendo el motor sobre todas las operaciones que hace la base de datos. Notar que esto es muy útil a la hora de hacer transacciones, sin embargo, por mas unitaria que sea la transacción (una sola instrucción que modifique el disco ) siempre la podemos considerar una transacción sin mas, por tanto, todo instrucción que modifique el disco (todas menos el select) pasan por la bitácora.

Datos del LOG
- Log Secuence Number (LSN)
- LSN anterior 
- Timestamp
- Transaction ID
- Accion (insert, delete, …. )
- Old team
- New team

Reglas del LOG
- WAL (primero escribe el log - write ahead log)
- FLC (fuerza el logueo al commit  - force log at commit)

###### **CheckPoints**
Son instantáneas de registro, que indican sobre que punto de la transacción se encuentra el motor. Estos también pasan por los logs.

###### **Algoritmo Undo-Redo** 
Cuando la base de datos se vuelve a encender después de una caída, el motor lee el Log desde el último CheckPoint y clasifica las transacciones que encuentra en dos grupos:
- **REDO (Rehacer):** Se aplica a las transacciones que llegaron a hacer commit antes del choque, pero cuyos datos modificados físicamente aún estaban en la memoria RAM y no se habían escrito en el disco duro. El algoritmo lee el Log y vuelve a ejecutar esos cambios para que no se pierdan
- **UNDO (Deshacer):** Se aplica a las transacciones que estaban activas o a medias cuando el servidor se apagó (es decir, no llegaron a hacer commit). Como la transacción quedó incompleta, el algoritmo lee los valores originales que guardó en el Log y revierte los cambios para dejar la base de datos exactamente como estaba antes de que esa transacción empezara.


### **Concurrencia**
Definimos concurrencia cuando dos o mas acciones compiten por acceder a un recurso R.
Los problemas mas comunes de la concurrencia son: 
- Actualización perdida. 
- Lectura sucia
- Suma incorrecta
Las solución mas practica a estos problemas de concurrencia son ejecutar lo que se llama bloqueos, básicamente se trata de bloquear el recurso hasta ser trabajado por una tarea y luego liberarlo para las siguientes.

Tipos de bloqueos
- Bloqueo de lectura
- Bloqueo de escritura
Al momento de la concurrencia, habiendo bloqueos sobre el recurso pueden pasar dos casos: 
- Concurrencia tipo S (Shared): Es cuando ambos hilos solo leen el archivo y no hay conflicto
- Concurrencia tipo X (eXclusive): Es cuando un hilo necesita escribir el dato, por lo que este hilo tiene uso exclusivo y hay conflicto.
- Concurrencia Deadlock: Es cuando una tarea a bloquea exclusivamente un recurso R1, una tarea B bloquea exclusivamente un recurso R2 y finalmente ambas tareas requieren de los recursos bloqueados para seguir, lo que genera que ninguna de las dos pueda continuar.  

###### **Serialización**
Un plan es serializable si produce igual resultado que una ejecución serial.

###### **Bloqueo de dos fases**
Es un protocolo que garantiza la serialización, es decir, gracias a este método todas las tareas son seriales, además, la mayoría de las bases de datos manejan la concurrencia con este método. 

**Fase de crecimiento**
En esta fase, el protocolo adquiere todos los bloqueos necesarios de manera creciente que la tarea necesita para ser ejecutada 

**Fase de reducción**
En esta fase, una vez realizada la tarea sobre los registros va liberando los bloqueos de manera decreciente

### **Índices**
Los índices son estructuras de datos para acelerar las consultas y/o actualizaciones a costa de una pequeña sobrecarga.

Formas de crear un índice:
```
// forma mas simple
CREATE indice ON tabla (columna)

// Forma mas completa
CREATE <type_index> INDEX indice ON tabla (col1,col2) USINF <type_use>

// con:
<type_index> = {
UNIQUE
FULLTEXT
SPATIAL
}

<type_use> = {
BTREE // son usados en: =, <, <=, >, >=, BETWEEN, LIKE(-%)
HASH // son buenisimos para: = y !=
}
```


### **Seguridad**

**SQL injection**
La inyección en SQL surge a partir de las subconsultas, supongamos una consulta donde necesito comparar atributos de la base de datos traídas desde un backend o desde un usuario foráneo al motor, puede ocurrir el caso donde este usuario en lugar de enviar como parámetro un dato, envía una consulta que va a ser ejecutada como sub consulta. Esto puede ser peligroso ya que se le esta dando a cualquier tipo de usuario el acceso libre a la base de datos. 

Formas de prevención: 
- Sanidad de variables (recomendado)
- Eliminar el Query String (No recomendado)


### **Comandos en MongoDB**

###### **Colecciones** 
Una colección es una agrupación de documentos de MongoDB. Así como en SQL una tabla contiene filas, en MongoDB una colección contiene documentos (que son básicamente objetos JSON/BSON). 

Para crear colecciones simplemente es necesario hacer una inserción, esto ya crea directamente una colección.

- Primero, nos posicionamos en una base de datos usando USE

Sintaxis:
```
Use NombreDeLaBD 
```
- Luego hacemos la inserción

Sintaxis:
```
db.NombreDeLaColeccion.Insert({})  
```

- Para eliminar una colección, utilizamos drop
Sintaxis: 
```
db.NombreDeLaColeccion.Drop()
```

- Para eliminar una base de datos, utilizamos drop 
Sintaxis
```
db.NombreDeLaBaseDeDatos.Drop()
```

- La opción más estándar para insertar en la actualidad es insertOne
Sintaxis 
```
NombreDeLaBaseDeDatos.InsertOne(“Nombre”: “Juan Perez”)
```

- También podemos insertar de varios valores con un insert many
Sintaxis

```
Var Chofer1 = {
nombre: “Aldo Algorry”
Edad  = 40
}

Var Chofer2 = {
nombre: “Danilo paez”
edad  = 30
}

NombreDeLaBaseDeDatos.InsertMany(Chofer1, Chofer2)
```


###### **Buscar Datos en MongoDB** 
Si en MySQL usábamos un SELECT, en MongoDB utilizamos FIND.

- Para buscar un solo dato, utilizamos Find One.
Sintaxis:
```
Db.NombreDeLaColeccion.FindOne()
```
Al no especificar en el argumento que queremos que traiga, el motor trae un valor al azar.

- Si quisiéramos traer todos los atributos de una colección, pondremos el argumento como llaves vacías.

Sintaxis:
```
Db.NombreDeLaColeccion.Find({})
```
- En el caso de necesitar un filtro, el argumento del find, generalmente tiene la forma:
```
db.coleccion.find(query, projection) 
```

Donde: 

- Query: Es la consulta, define qué documento se quiere (equivale al where en SQL) 
- Projection: Es el filtro, decide qué atributo de los datos quiero (Equivale al select columna1 columna2 en SQL)

Para el caso de los filtros, se puede usar predicados para expresar la condición:
- $eq: Igual a (`=`) 
- $ne: Distinto de (`<>`) 
- $gt: Mayor que (`>`) 
- $lt: Menor que (`<`) 
- $in: Está en la lista (`IN`) 

- En el caso de necesitar ordenar la lista final, utilizamos modificadores.
Sintaxis:
```
Db.NombreDeLaColeccion.FindOne({}).Modificador()
```

Tipos de modificadores:
- sort(): 1 para ascendente, -1 para descendente.
- limit(): Cantidad de documentos.
- skip(): Saltear documentos (útil para paginación).

  
Modificar datos existentes en MongoDB

Para modificar datos existentes en MongoDB, utilizamos la función Update(). Existen tres casos principales.

- UpdateOne()
- UpdateMany()
- ReplaceOne()

###### **UpdateOne()**
Modifica el primer documento que coincida con el filtro. 
###### **UpdateMany()**
Modifica todos los documentos que coincidan.
###### **ReplaceOne()**
Borra el documento viejo y pone uno nuevo en su lugar (mantiene solo el id)

Sintaxis:
El método update recibe dos objetos principales: El Filtro y La Acción.
```
Db.NombreDeLaColeccion.UpdateOne(filter, action)
```

Para el caso del filtro, es igual que en el find.
Acciones útiles:
- $set: Agrega o actualiza un campo específico (es el más común).
- $unset: Elimina un campo del documento.
- $inc: Incrementa un valor numérico (útil para contadores o edades).
- $push: Agrega un elemento a un arreglo (lista) dentro del documento.
- $rename: Cambia el nombre de un campo.

###### **Comando UpSert** 
Esta es una característica de MongoDB que no es tan directa en SQL. El UpSert es una mezcla de Update y de el Insert.
Si pasamos la opción { upsert: true }, MongoDB hará lo siguiente:

1. Buscará el documento.
2. Si lo encuentra, lo actualiza.
3. Si no lo encuentra, crea un documento nuevo con los datos del filtro y del update.

Permite modificar el contenido de los documentos de forma flexible.

- Métodos: updateOne() y updateMany() .
- Operadores Atómicos: A diferencia de SQL, se usan instrucciones específicas como $set para modificar valores e $inc para cálculos matemáticos.
- Evolución de Datos: Como no hay esquema fijo, un update puede agregar campos que no existían originalmente en el documento.
- Upsert: Opción que permite crear el documento si el filtro no encuentra ninguna coincidencia.
















Ejercicios Utiles con sakila 

  

Qué ratings de películas (film) tienen un costo de reemplazo (replacement_cost) promedio superior a $20,

  

Todas las películas de la tabla 'film' cuya duración (length) sea mayor a 100 minutos y su clasificación (rating) sea 'G'

  

Obtener los 'customer_id' que han gastado más de $150 en total en la tabla 'payment'.

  

En la tabla 'film', cuántas películas hay de cada clasificación (rating), pero solo te interesan aquellas clasificaciones con más de 200 películas

  
  

Devuelva el ID del inventario (inventory_id) de la tabla 'rental' para los alquileres realizados en mayo de 2005

  
  

Identifica a los IDs de clientes (customer_id) en la tabla rental que han realizado más de 35 alquileres en total





### Ejercicios de parcial 

Listado de clientes con su país, el mes que más gastó, el monto de ese mes y cantidad de meses con pagos.

Razonamiento: tabla con gastos por mes de todos los clientes, 
- selecciono filtrando por mes con mas gastos y los agrupo por id de cliente
- selecciono contando los meses y agrupo por id de cliente
- junto con la tabla de gastos por mes para sacar el monto del mes mas alto (monto mas alto = monto mas alto)

```
-- gastos por mes
with gpm as ( 
Select
	cu.customer_id as id_cliente,
    sum(pa.amount) as pagos,
    month(re.rental_date) as meses
From customer cu
join payment pa on pa.customer_id = cu.customer_id
join rental re on re.rental_id = pa.rental_id

group by meses, cu.customer_id
)



select
	a.id_cliente,
    customer.first_name as nombre,
    customer.last_name as apellido,
	country.country as pais,
    max(gpm.meses) as mes_que_mas_gasto,
	a.maxPagos as monto,
    b.cant_mPagos as meses_pagos
from
(
	Select 
		max(gpm.pagos) as maxPagos,
		gpm.id_cliente
	From gpm 
	group by gpm.id_cliente
	order by gpm.id_cliente
) as a
join gpm on a.maxPagos = gpm.pagos
join (
	Select
		count(gpm.meses) as cant_mPagos,
        gpm.id_cliente
	from gpm
    group by (gpm.id_cliente)
) as b 
on b.id_cliente = a.id_cliente

join customer on customer.customer_id = a.id_cliente
join address on customer.address_id = address.address_id
join city on address.city_id = city.city_id
join country on city.country_id = country.country_id

group by a.id_cliente

```


