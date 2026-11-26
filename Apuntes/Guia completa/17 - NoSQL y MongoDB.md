# Unidad 17 · Bases de datos NoSQL y MongoDB

> **Clases de la cátedra:** "Diseño no relacional orientado a documentos" y "Consultas MongoDB" (Algorry); "MongoDB" (CRUD) y "Prácticos en MongoDB" (Páez).
> **Lecturas:** Sadalage y Fowler, *NoSQL Distilled* · Bradshaw, Brazil y Chodorow, *MongoDB: The Definitive Guide* · Kleppmann, caps. 2, 5 y 6 · **MongoDB Manual** (<https://www.mongodb.com/docs/manual/>), en especial "Data Modeling" y "Aggregation Pipeline".

**Objetivos de la unidad**

- Entender por qué surgió NoSQL y qué compromisos implica (CAP, BASE).
- Diseñar colecciones de documentos decidiendo qué **embeber** y qué **referenciar**.
- Escribir consultas CRUD y *pipelines* de agregación en MongoDB.
- Comparar el enfoque documental con el relacional.

---

## 17.1 ¿Por qué NoSQL?

A partir de los 2000, las aplicaciones web (Google, Amazon, Facebook) chocaron con límites del modelo relacional clásico:

- **Escala:** millones de usuarios y terabytes de datos. Un servidor más grande (**escalado vertical**) tiene un techo y es caro. Hace falta repartir los datos en **muchos servidores baratos** (**escalado horizontal**), y los joins y las transacciones entre servidores son difíciles.
- **Esquemas cambiantes:** las aplicaciones evolucionan rápido. Un `ALTER TABLE` sobre una tabla gigante es costoso.
- **Desajuste de impedancia:** los objetos de la aplicación (un pedido con sus renglones) se "desarman" en varias tablas y se vuelven a armar con joins.

"NoSQL" (*not only SQL*) agrupa motores que **resignan algo** (joins, esquema fijo, consistencia fuerte inmediata) a cambio de **escalabilidad, flexibilidad y rendimiento**.

### Dos técnicas para distribuir datos

- **Replicación:** copias de los mismos datos en varios nodos. Mejora la disponibilidad y la capacidad de lectura.
- **Particionamiento** (*sharding*): cada nodo guarda **una parte** de los datos, según una clave de partición. Mejora la capacidad de escritura y el volumen.

### El teorema CAP

En un sistema distribuido, ante una **partición de red** (dos grupos de nodos que no se pueden comunicar), hay que elegir entre:

- **C**onsistencia: todos ven el mismo dato, el más reciente.
- **A**vailability (disponibilidad): todos los pedidos reciben respuesta.

No se pueden tener las dos mientras dure la partición (la **P**). Los sistemas CP prefieren rechazar operaciones (por ejemplo, MongoDB con escrituras en el primario); los AP prefieren responder con datos quizás viejos (Cassandra, DynamoDB).

### ACID vs. BASE

| ACID (relacional) | BASE (muchos NoSQL) |
|---|---|
| Atomicidad, consistencia, aislamiento, durabilidad | ***Basically Available***: siempre responde |
| Consistencia **fuerte** e inmediata | ***Soft state***: el estado puede cambiar sin entradas nuevas, mientras se propaga |
| | ***Eventually consistent***: si no hay escrituras nuevas, **eventualmente** todas las réplicas coinciden |

> No es blanco o negro: **MongoDB admite transacciones ACID** (multi-documento desde la versión 4.0), y muchos relacionales se distribuyen.

### Los cuatro tipos (unidad 1)

| Tipo | Unidad de datos | Ejemplos | Ideal para |
|---|---|---|---|
| Clave-valor | Par clave → valor opaco | Redis, DynamoDB | Caché, sesiones, contadores |
| Columnar (*wide-column*) | Fila con familias de columnas variables | Cassandra, HBase | Escrituras masivas, series de tiempo |
| **Documental** | Documento JSON/BSON | **MongoDB**, Couchbase | Objetos de aplicación, catálogos, contenido |
| Grafos | Nodos y aristas | Neo4j | Relaciones complejas, recomendaciones |

Los tres primeros son **orientados a agregados** (Sadalage y Fowler): guardan juntos los datos que se usan juntos (el pedido con sus renglones), en una unidad que se lee y se escribe de una vez y que se puede distribuir entera a un nodo.

---

## 17.2 El modelo de MongoDB

> **BD orientada a documentos:** los datos se almacenan en **colecciones de documentos** que guardan información sobre objetos de una misma entidad o clase. Los documentos se graban en JSON (internamente en **BSON**, JSON binario). Los documentos se pueden **embeber** unos dentro de otros, formando una estructura de tipo **jerárquico**. (Cátedra)

```json
{
  "_id": 123456789,
  "title": "MongoDB: The Definitive Guide",
  "author": ["Kristina Chodorow", "Mike Dirolf"],
  "published_date": ISODate("2010-09-24"),
  "pages": 216,
  "language": "English"
}
```

| Relacional | MongoDB |
|---|---|
| Base de datos | Base de datos |
| Tabla | **Colección** |
| Fila | **Documento** |
| Columna | **Campo** |
| PK | Campo **`_id`** (obligatorio y único; si no se da, se genera un `ObjectId`) |
| Join | **Embeber**, o `$lookup` |
| FK | Referencia manual (guardar el `_id` de otro documento). **Sin integridad referencial** |
| Esquema fijo (DDL) | Esquema **flexible**: cada documento puede tener campos distintos (opcionalmente validado) |

- **BSON** agrega tipos que JSON no tiene: `ObjectId` (12 bytes: timestamp + aleatorio + contador), `ISODate`, `NumberDecimal`, `NumberLong`, binarios.
- Un documento puede pesar como máximo **16 MB**.
- Los campos pueden ser **arreglos** y **subdocumentos**, anidados a cualquier profundidad.

---

## 17.3 Diseño de esquemas documentales

### Objetivos de diseño (cátedra)

- Almacenar los datos.
- Proveer la **mejor performance**.
- Requerir un monto razonable de hardware.
- **No se incluye** controlar la integridad referencial de los datos.

### Diseño relacional vs. NoSQL (cátedra)

| Relacional | NoSQL |
|---|---|
| Diseño orientado a modelar el **dominio del problema** | Diseño orientado a la **aplicación** |
| Foco en el **control de la integridad** | Foco en la **performance** |
| Primero el modelo, después las consultas | **Primero las consultas** (patrones de acceso), después el modelo |
| Normalizado | Desnormalizado a propósito |

### Embeber vs. referenciar

**Embeber:** los datos relacionados van **dentro** del documento.

```json
{
  "first_name": "Paul", "surname": "Miller", "city": "London",
  "rentedBooks": [
    { "title": "The Gap", "year": 2020,
      "rentalDate": ISODate("2023-03-24"), "returnDate": ISODate("2023-03-30"), "rentalCost": 35 }
  ]
}
```

| Ventajas de embeber | Desventajas |
|---|---|
| Se recupera toda la información relevante **en una sola operación** | **Repetición** de datos: el título del libro se copia en cada socio que lo alquiló |
| **Evita los joins** y los accesos múltiples a la base | Documentos **grandes** (límite de 16 MB) |
| Se inserta información nueva en una sola operación, **evitando transacciones** (la escritura de un documento es atómica) | Actualizar un dato repetido obliga a tocar muchos documentos |

**Referenciar:** se guarda el `_id` del otro documento.

```json
// colección books
{ "_id": 123456789, "title": "The Gap", "year": 2020 }
{ "_id": 342454500, "title": "The Black Rose", "year": 2019 }

// colección people
{ "first_name": "Paul", "surname": "Miller", "rentedBooks": [123456789, 342454500] }
```

| Ventajas de referenciar | Desventajas |
|---|---|
| Documentos más pequeños | Se necesita **más de una consulta** para recuperar los datos, o usar `$lookup`, con impacto en la performance |
| Menor duplicación de datos | |

### ¿Qué embeber en qué?

Depende de **cómo se usa**. ¿Los alquileres se embeben en el libro (lista de socios que lo alquilaron) o en el socio (lista de libros que alquiló)? Si la pantalla principal es "mi perfil con mis alquileres", conviene embeberlos en el socio. Si es "ficha del libro con su historial", en el libro.

### Patrones según la cardinalidad

```mermaid
flowchart TB
    Q{"¿Cuántos hijos por padre?"} -->|"pocos (decenas)"| E["Uno a pocos: EMBEBER los hijos en el padre"]
    Q -->|"muchos (cientos o miles)"| R1{"¿Los hijos se acceden por separado?"}
    R1 -->|"sí"| A["Uno a muchos: ARREGLO de referencias en el padre"]
    R1 -->|"no"| E2["Considerar embeber (cuidando el tamaño)"]
    Q -->|"muchísimos (sin límite)"| P["Uno a muchísimos: REFERENCIA AL PADRE en cada hijo"]
    Q -->|"N:M"| M["Arreglos de referencias en uno o ambos lados"]
```

**Uno a pocos: embeber.** Las direcciones de una persona:

```json
{ "_id": ObjectId("AAA"), "name": "Joe Karlsson",
  "addresses": [
    { "street": "123 Sesame St", "city": "Anytown", "cc": "USA" },
    { "street": "123 Avenue Q",  "city": "New York", "cc": "USA" }
  ] }
```

**Uno a muchos: arreglo de referencias en el padre.** Un producto con sus partes, cuando las partes se consultan por separado:

```json
// products
{ "name": "bycicle two wheels", "manufacturer": "Acme Corp", "catalog_number": "1234",
  "parts": [ObjectId("AAAA"), ObjectId("BBBB"), ObjectId("CCCC")] }
// parts
{ "_id": ObjectId("AAAA"), "partno": "123-aff-456", "name": "#4 grommet", "qty": 94, "cost": 0.94 }
```

**Uno a muchísimos: referencia al padre en cada hijo.** Los logs de un host (pueden ser millones):

```json
// hosts
{ "_id": ObjectId("AAAB"), "name": "goofy.example.com", "ipaddr": "127.66.66.66" }
// logs
{ "time": ISODate("2014-03-28T09:42:41.382Z"), "message": "cpu is on fire!", "host": ObjectId("AAAB") }
```

Se "invierte la referencia al estilo relacional, del hijo al padre" (cátedra): es exactamente una FK.

**Muchos a muchos: referencias cruzadas** (o de un solo lado, según la aplicación):

```json
// users
{ "_id": ObjectId("AAF1"), "name": "Kate Monster", "tasks": [ObjectId("ADF9"), ObjectId("AE02")] }
// tasks
{ "_id": ObjectId("ADF9"), "description": "Write blog post", "due_date": ISODate("2014-04-01"),
  "owners": [ObjectId("AAF1"), ObjectId("BB3G")] }
```

### Las cinco reglas de la cátedra

1. **Embeber es la mejor opción** siempre que no haya razones ineludibles para no embeber.
2. **Tener que acceder a los objetos de forma independiente** es una razón ineludible para no embeber.
3. **Evitar joins/lookups si se puede**, pero no temerles si mejoran el diseño.
4. **Los arreglos enormes no son bien manejados:** pueden provocar el desborde de los documentos (16 MB).
5. **El diseño de los esquemas estará supeditado al uso que se prevé por parte de la aplicación**, para hacerla más performante.

---

## 17.4 Instalación y herramientas (cátedra)

- **MongoDB Community Server**: en la clase, sobre Ubuntu 20.04. La consola es `mongosh`.
- **MongoDB Compass**: interfaz gráfica para explorar colecciones, ejecutar consultas y armar *pipelines*.
- **Importar un dump:** `mongorestore --db nombre carpeta_dump/`, o `mongoimport` para JSON y CSV.
- **MongoDB Atlas:** la nube de MongoDB. Los prácticos de Páez usan su base de ejemplo **`sample_mflix`** (películas, comentarios, usuarios, cines).

---

## 17.5 CRUD

### Crear

```javascript
db.Profes.insertOne({ nombre: "Juan Perez", profesion: ["ingeniero", "medico"] });

var profe1 = { nombre: "Aldo Algorry", edad: 40 };
var profe2 = { nombre: "Danilo Paez",  edad: 30 };
db.Profes.insertMany([profe1, profe2]);
```

Las diapositivas usan `db.Profes.insert(...)`, que es la forma vieja: está **obsoleta** y en `mongosh` se reemplaza por `insertOne` / `insertMany`. La colección se crea sola con el primer insert.

### Leer: `find(filtro, proyección)`

```javascript
db.Profes.findOne();                                 // el primero que encuentra
db.Profes.find({ edad: { $gt: 35 } });               // todos los que cumplen el filtro
db.Profes.find({ edad: { $gt: 35 } }, { nombre: 1, _id: 0 });   // solo el nombre
db.Profes.find().sort({ edad: -1 }).skip(10).limit(5);         // ordenar, saltear, limitar
db.Profes.countDocuments({ edad: { $gt: 35 } });     // contar (count() está obsoleto)
```

**Operadores de consulta**

| Clase | Operadores | Ejemplo |
|---|---|---|
| Comparación | `$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte`, `$in`, `$nin` | `{ year: { $gte: 2000 } }` |
| Lógicos | `$and`, `$or`, `$not`, `$nor` | `{ $or: [ { runtime: { $lt: 10 } }, { countries: "USA" } ] }` |
| Elemento | `$exists`, `$type` | `{ awards: { $exists: true } }` |
| Evaluación | `$regex` (o `/patrón/`), `$expr` | `{ title: /^The/ }` |
| Arreglos | `$all`, `$elemMatch`, `$size` | `{ genres: { $all: ["Drama", "Comedy"] } }` |

- **Varias condiciones en el mismo objeto = AND implícito:** `{ year: 2000, countries: "USA" }`.
- **Igualdad sobre un arreglo:** `{ countries: "USA" }` encuentra los documentos cuyo arreglo `countries` **contiene** "USA".
- **Campos anidados:** se usa notación de punto entre comillas, `{ "imdb.rating": { $gt: 8 } }`.

### Prácticos de Páez sobre `sample_mflix`

Las cantidades son las de la versión del dataset de la clase; pueden variar.

```javascript
db.movies.countDocuments({})                                   // 23530 películas y series
db.movies.countDocuments({ year: 2000 })                       // 618
db.movies.countDocuments({ year: 2000, countries: "USA" })     // 347
db.movies.find({ year: { $gte: 2000 } }, { title: 1 })         // 13719 (solo el título)

// Películas de 2 horas o menos producidas en USA o Canadá: 10643
db.movies.find({ runtime: { $lte: 120 }, type: "movie", countries: { $in: ["USA", "Canada"] } })

// Rated R, de EE. UU., posteriores a 2000 (no incluido), de 100 minutos o más: 974
db.movies.find({ countries: "USA", rated: "R", year: { $gt: 2000 }, runtime: { $gte: 100 } })

// Películas francesas de drama o comedia, de 2 horas o menos, rated PG: 98
db.movies.find({ runtime: { $lte: 120 }, type: "movie", rated: "PG",
                 countries: "France", genres: { $in: ["Drama", "Comedy"] } })

db.movies.countDocuments({ countries: { $ne: "USA" } })                  // 23530 − 11846 = 11684
db.movies.countDocuments({ countries: { $nin: ["USA", "France"] } })     // 9044
db.movies.countDocuments({ $or: [ { runtime: { $lt: 10 } }, { countries: "USA" } ] })  // 11920 = 11846 + 74
db.movies.countDocuments({ $and: [ { runtime: { $lt: 10 } }, { countries: "USA" } ] }) // 77
db.movies.countDocuments({ title: /^The/ })                    // 4474 (títulos que empiezan con "The")
db.movies.countDocuments({ fullplot: /romantic?/ })            // 313 (romantic, romantically, romanti...)
```

> Observá la aritmética del `$or`: 11.846 con USA + 74 de menos de 10 minutos **que no son de USA** = 11.920. Es la unión de conjuntos sin contar dos veces la intersección (77).

### Actualizar

```javascript
// ¡Cuidado! En la API vieja, update sin operadores REEMPLAZA el documento completo.
db.Profes.update({ nombre: "Danilo Paez" }, { edad: 38 });
// "¿Qué pasó?" (Páez): el documento quedó como { _id: ..., edad: 38 }. ¡Se perdió el nombre!

// Correcto: modificar solo un campo con $set
db.Profes.updateOne({ nombre: "Julian Perez" }, { $set: { edad: 38 } });
db.Profes.updateMany({ edad: { $lt: 30 } }, { $set: { junior: true } });

// Reemplazo explícito (la API moderna lo separa)
db.Profes.replaceOne({ nombre: "Juan Perez" }, { nombre: "Juan Perez", edad: 50 });

// Upsert: actualiza si existe; si no, inserta
db.Profes.updateOne({ nombre: "Julian Perez" }, { $inc: { edad: 1 } }, { upsert: true });
```

| Modificador | Efecto |
|---|---|
| `$set` / `$unset` | Asigna un campo / lo elimina |
| `$inc` | Suma (o resta) un número |
| `$push` / `$pull` | Agrega / quita un elemento de un arreglo |
| `$addToSet` | Agrega a un arreglo si no está |
| `$rename` | Renombra un campo |

### Borrar

```javascript
db.Profes.deleteMany({ edad: 30 });   // los de 30 (antes: remove)
db.Profes.deleteOne({ nombre: "Juan Perez" });
db.Profes.deleteMany({});             // todos los documentos (la colección sigue existiendo)
db.Profes.drop();                     // elimina toda la colección
```

---

## 17.6 Equivalencias SQL ↔ MongoDB

| SQL | MongoDB |
|---|---|
| `SELECT * FROM movies WHERE year = 2000` | `db.movies.find({ year: 2000 })` |
| `SELECT title FROM movies WHERE year >= 2000` | `db.movies.find({ year: { $gte: 2000 } }, { title: 1, _id: 0 })` |
| `... WHERE a = 1 AND b > 2` | `{ a: 1, b: { $gt: 2 } }` |
| `... WHERE a = 1 OR b > 2` | `{ $or: [ { a: 1 }, { b: { $gt: 2 } } ] }` |
| `... WHERE c IN ('x', 'y')` | `{ c: { $in: ["x", "y"] } }` |
| `... WHERE title LIKE 'The%'` | `{ title: /^The/ }` |
| `ORDER BY year DESC LIMIT 10` | `.sort({ year: -1 }).limit(10)` |
| `SELECT COUNT(*) ...` | `countDocuments({...})` |
| `INSERT` | `insertOne` / `insertMany` |
| `UPDATE ... SET a = 1 WHERE ...` | `updateMany({...}, { $set: { a: 1 } })` |
| `DELETE FROM ... WHERE ...` | `deleteMany({...})` |
| `GROUP BY` + agregaciones | `aggregate([ { $group: ... } ])` |
| `JOIN` | `aggregate([ { $lookup: ... } ])` |

---

## 17.7 *Aggregation pipeline*

Una **agregación** es una secuencia de **etapas** (*stages*): los documentos entran a la primera, cada etapa los transforma, y lo que sale de una entra a la siguiente.

| Etapa | Hace | En SQL |
|---|---|---|
| `$match` | Filtra documentos | `WHERE` (o `HAVING`, si va después de `$group`) |
| `$project` / `$addFields` | Elige, renombra o calcula campos | Lista del `SELECT` |
| `$group` | Agrupa por `_id` y aplica acumuladores: `$sum`, `$avg`, `$min`, `$max`, `$push`, `$first` | `GROUP BY` |
| `$sort` | Ordena | `ORDER BY` |
| `$limit` / `$skip` | Recorta | `LIMIT` / `OFFSET` |
| `$unwind` | "Desarma" un arreglo: un documento por elemento | Similar a juntar con una tabla hija |
| `$lookup` | Trae documentos de otra colección | `LEFT OUTER JOIN` |
| `$count` | Cuenta | `COUNT(*)` |

### Ejemplo de Páez: pedidos de pizza

```javascript
db.orders.aggregate([
  // Etapa 1: filtrar los pedidos por rango de fechas
  { $match: { date: { $gte: new ISODate("2020-01-30"), $lt: new ISODate("2022-01-30") } } },
  // Etapa 2: agrupar por día y calcular
  { $group: {
      _id: { $dateToString: { format: "%Y-%m-%d", date: "$date" } },
      totalOrderValue:      { $sum: { $multiply: ["$price", "$quantity"] } },
      averageOrderQuantity: { $avg: "$quantity" }
  } },
  // Etapa 3: ordenar por valor total descendente
  { $sort: { totalOrderValue: -1 } }
]);
```

`"$campo"` (con `$`) significa "el valor del campo" dentro de una expresión.

Equivalente SQL:

```sql
SELECT DATE(date) AS dia, SUM(price * quantity) AS totalOrderValue, AVG(quantity) AS averageOrderQuantity
FROM orders
WHERE date >= '2020-01-30' AND date < '2022-01-30'
GROUP BY DATE(date)
ORDER BY totalOrderValue DESC;
```

### `$lookup` (el "join") de Páez

```javascript
// Cada película con sus comentarios (de la colección comments)
db.movies.aggregate([
  { $match: { num_mflix_comments: { $ne: 0 } } },        // filtrar ANTES: mucho más eficiente
  { $lookup: {
      from: "comments",           // colección a juntar
      localField: "_id",          // campo de movies
      foreignField: "movie_id",   // campo de comments
      as: "Comentarios"           // arreglo resultante
  } }
]);
```

Es un `LEFT OUTER JOIN`: las películas sin comentarios aparecen con `Comentarios: []`.

### Más ejemplos sobre `sample_mflix`

```javascript
// Cantidad de películas por género, top 5 (genres es un arreglo: hay que hacer $unwind)
db.movies.aggregate([
  { $unwind: "$genres" },
  { $group: { _id: "$genres", cantidad: { $sum: 1 } } },
  { $sort: { cantidad: -1 } },
  { $limit: 5 }
]);

// Rating IMDb promedio por década, solo películas con rating
db.movies.aggregate([
  { $match: { "imdb.rating": { $type: "number" } } },
  { $group: {
      _id: { $multiply: [ { $floor: { $divide: ["$year", 10] } }, 10 ] },
      promedio: { $avg: "$imdb.rating" },
      peliculas: { $sum: 1 }
  } },
  { $sort: { _id: 1 } }
]);
```

---

## 17.8 Índices en MongoDB

Son árboles B, como en los relacionales (unidad 12). Toda colección tiene un índice único sobre `_id`.

```javascript
db.movies.createIndex({ year: 1 });                         // simple, ascendente
db.movies.createIndex({ countries: 1, year: -1 });          // compuesto (regla del prefijo)
db.movies.createIndex({ genres: 1 });                       // multikey: indexa cada elemento del arreglo
db.movies.createIndex({ title: "text", plot: "text" });     // búsqueda de texto: { $text: { $search: "..." } }
db.users.createIndex({ email: 1 }, { unique: true });       // único
db.sessions.createIndex({ creado: 1 }, { expireAfterSeconds: 3600 });  // TTL: borra documentos viejos
db.movies.getIndexes();
db.movies.find({ year: 2000 }).explain("executionStats");   // COLLSCAN (mal) vs IXSCAN (usa el índice)
```

---

## 17.9 Esquemas, transacciones y distribución

### Validación de esquema

MongoDB **permite** imponer un esquema con JSON Schema:

```javascript
db.createCollection("profes", {
  validator: { $jsonSchema: {
      bsonType: "object",
      required: ["nombre", "edad"],
      properties: {
        nombre: { bsonType: "string", maxLength: 40 },
        edad:   { bsonType: "int", minimum: 18 }
      }
  } }
});
```

### Transacciones

- **Una escritura sobre un documento siempre es atómica**, incluidos sus subdocumentos. Por eso embeber "evita transacciones".
- **Transacciones multi-documento ACID:** desde la 4.0 en *replica sets* y desde la 4.2 en clústeres particionados.

```javascript
const s = db.getMongo().startSession();
s.startTransaction();
s.getDatabase("banco").cuentas.updateOne({ _id: "A" }, { $inc: { saldo: -100 } });
s.getDatabase("banco").cuentas.updateOne({ _id: "B" }, { $inc: { saldo:  100 } });
s.commitTransaction();     // o s.abortTransaction()
```

### Replicación y particionamiento

- **Replica set:** un nodo **primario** (recibe las escrituras) y varios **secundarios** que copian su log de operaciones (*oplog*). Si el primario cae, los demás **eligen** uno nuevo. Los parámetros *write concern* y *read concern* regulan cuántas réplicas deben confirmar una escritura y qué datos se pueden leer.
- **Sharding:** la colección se reparte entre varios *shards* según una **clave de partición** (*shard key*). La elección de la clave es crítica: debe distribuir bien la carga y coincidir con las consultas frecuentes.

---

## 17.10 ¿Relacional o documental?

| Conviene relacional | Conviene documental |
|---|---|
| Datos muy relacionados, con muchas consultas ad hoc y joins | Datos con forma de "agregado" (un objeto con sus partes) que se leen y escriben juntos |
| Integridad referencial y transacciones complejas críticas (bancos, stock) | Esquema cambiante o heterogéneo (catálogos con atributos distintos por producto) |
| Reportes y agregaciones flexibles | Gran escala horizontal, alto volumen de escrituras |
| El modelo del dominio es estable | Los patrones de acceso son conocidos y estables |

Muchos sistemas usan **ambos** (persistencia políglota): MySQL para pedidos y pagos, Redis para la caché, MongoDB para el catálogo.

---

## Trampas frecuentes (V/F)

| Afirmación | V/F |
|---|---|
| No se pueden usar schemas en MongoDB. | **F** (`$jsonSchema`, o validación desde la aplicación) |
| MongoDB admite transacciones ACID. | **V** (multi-documento desde la 4.0; un documento, siempre) |
| En MongoDB, con una relación 1:N con N muy grande, conviene modelarla como una colección separada. | **V** (uno a muchísimos: referencia al padre) |
| El diseño NoSQL se orienta a la integridad de los datos. | **F** (a la aplicación y la performance) |
| Embeber evita joins y permite insertar todo en una sola operación atómica. | **V** |
| `update(filtro, { campo: valor })` (sin `$set`, API vieja) modifica solo ese campo. | **F** (reemplaza el documento completo) |

---

## Autoevaluación

<details>
<summary>1. Diseñá en MongoDB un blog: entradas con muchos comentarios (cientos) y etiquetas (pocas). Los comentarios solo se muestran dentro de la entrada.</summary>

Etiquetas: embebidas como arreglo de strings (uno a pocos). Comentarios: si son cientos y solo se ven con la entrada, se pueden embeber, cuidando el límite de 16 MB. Si pueden crecer sin límite, o se paginan, conviene una colección `comments` con `post_id` (referencia al padre).
</details>

<details>
<summary>2. Escribí: películas de 2010 en adelante con rating IMDb mayor a 8, mostrando solo título y año, ordenadas por rating descendente.</summary>

```javascript
db.movies.find(
  { year: { $gte: 2010 }, "imdb.rating": { $gt: 8 } },
  { title: 1, year: 1, _id: 0 }
).sort({ "imdb.rating": -1 });
```
</details>

<details>
<summary>3. Pasá a pipeline: "cantidad de películas por país, solo países con más de 1000, de mayor a menor".</summary>

```javascript
db.movies.aggregate([
  { $unwind: "$countries" },
  { $group: { _id: "$countries", cantidad: { $sum: 1 } } },
  { $match: { cantidad: { $gt: 1000 } } },     // actúa como HAVING
  { $sort: { cantidad: -1 } }
]);
```
</details>

<details>
<summary>4. ¿Por qué en un diseño documental no se puede confiar en la integridad referencial?</summary>

Porque MongoDB no tiene claves foráneas: guardar un `_id` de otra colección es solo un valor. Si se borra el documento referenciado, la referencia queda "colgada". La integridad queda a cargo de la aplicación, lo que es coherente con el objetivo de diseño "no se incluye controlar la integridad referencial".
</details>
