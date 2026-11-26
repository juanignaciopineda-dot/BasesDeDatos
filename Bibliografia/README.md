# Bibliografía — Sistemas de Gestión de Bases de Datos (FCEFyN · UNC)

Índice del material de la materia, ordenado por tema. Las clases de teoría son del Ing. Aldo Marcelo Algorry; el material de MongoDB, documentación y el complemento de 2021 son del Ing. Danilo Luciano Páez.

> 🔒 = está en `.gitignore`: queda en tu disco pero no se sube al repo público.

## 01 · Teoría (modelo relacional y SGBD)

| Clase | Archivo | Temas |
|---|---|---|
| 1 | [Introducción y modelo relacional](01%20-%20Teoria/Clase%2001%20-%20Introduccion%20y%20modelo%20relacional.ppt) | Definiciones, funciones de un SGBD, JSON/XML, paradigmas (relacional, key-value, documentos), ACID, elementos del modelo relacional |
| 2 | [Modelo Entidad-Relación (DER)](01%20-%20Teoria/Clase%2002%20-%20Modelo%20Entidad-Relacion%20DER.ppt) | Esquemas indeseables, entidades fuertes y débiles, atributos, interrelaciones, notación |
| 3 | [Diseño relacional y normalización](01%20-%20Teoria/Clase%2003%20-%20Diseno%20relacional%20y%20normalizacion.ppt) | Formas normales (FN2, FN3, FNBC), dependencias multivaluadas, jerárquicas y de junta, recubrimiento minimal |
| 4 | [SQL como DDL en MySQL](01%20-%20Teoria/Clase%2004%20-%20SQL%20como%20DDL%20en%20MySQL.ppt) | `CREATE`/`ALTER DATABASE`, charset y collation, tipos de datos |
| 5 | [Álgebra relacional](01%20-%20Teoria/Clase%2005%20-%20Algebra%20relacional.ppt) | Proyección, selección, unión, diferencia, intersección, producto, juntas (natural y outer) |
| 6 | [Seguridad y privilegios](01%20-%20Teoria/Clase%2006%20-%20Seguridad%20y%20privilegios%20GRANT%20REVOKE.ppt) | Sistema de privilegios de MySQL, `GRANT`/`REVOKE`, niveles, `WITH GRANT OPTION` |
| 7 | *(falta)* | — |
| 8 | [Procesamiento y optimización de consultas](01%20-%20Teoria/Clase%2008%20-%20Procesamiento%20y%20optimizacion%20de%20consultas.ppt) | Intérprete, optimizador, expresiones del álgebra, generación de código |
| 9 | [Estructura física e índices](01%20-%20Teoria/Clase%2009%20-%20Estructura%20fisica%20e%20indices.ppt) | Archivos y discos, buffer y estrategias de reemplazo, registros, índices densos y no densos |
| 10 | [Transacciones, concurrencia y recuperación](01%20-%20Teoria/Clase%2010%20-%20Transacciones%20concurrencia%20y%20recuperacion.ppt) | Vida de una transacción, fallas, logs (WAL), checkpoints, undo-redo, anomalías de concurrencia |
| 11 | [Programación en MySQL](01%20-%20Teoria/Clase%2011%20-%20Programacion%20en%20MySQL%20-%20SP%20y%20triggers.ppt) | `CASE`, transacciones, stored procedures, variables, sentencias de control, triggers |
| — | [Complemento 2021 (Páez)](01%20-%20Teoria/Complemento%20-%20Transacciones%20concurrencia%20estructura%20fisica%20y%20seguridad%202021.pdf) | Transacciones, concurrencia, estructura física, índices y seguridad (repaso de las clases 6, 9 y 10) |

## 02 · Documentación de bases de datos

| Archivo | Descripción |
|---|---|
| [Clase de documentación](02%20-%20Documentacion/Clase%20-%20Documentacion%20de%20bases%20de%20datos.ppt) | Por qué y qué documentar: supuestos de diseño, modelo lógico y físico, diccionario de datos |
| [Documentación, versión no relacionales](02%20-%20Documentacion/Documentacion%20-%20version%20no%20relacionales.pdf) | La misma idea aplicada a bases no relacionales (Páez) |
| [Plantilla completa](02%20-%20Documentacion/Plantilla%20documento%20de%20diseno%20-%20Completo.docx) | Documento de diseño de base de datos, con todas las secciones |
| [Plantilla para el ejercicio](02%20-%20Documentacion/Plantilla%20documento%20de%20diseno%20-%20Ejercicio.docx) | Versión para completar en el práctico |

## 03 · NoSQL: MongoDB

En orden de lectura sugerido:

1. [Diseño orientado a documentos](03%20-%20NoSQL%20MongoDB/1%20-%20Diseno%20orientado%20a%20documentos.ppt): relacional vs. NoSQL, embeber vs. referenciar, relaciones 1-a-pocos, 1-a-muchos y N-a-M.
2. [MongoDB CRUD](03%20-%20NoSQL%20MongoDB/2%20-%20MongoDB%20CRUD.pdf): `find`, `findOne`, `insert`, `update`, `upsert`, `remove` (Páez).
3. [Consultas MongoDB e instalación](03%20-%20NoSQL%20MongoDB/3%20-%20Consultas%20MongoDB%20e%20instalacion.ppt): instalación en Ubuntu, Compass, importar el dump.
4. [Prácticos MongoDB](03%20-%20NoSQL%20MongoDB/4%20-%20Practicos%20MongoDB.pdf): consultas simples y complejas, aggregation, `$lookup`, índices (Páez).

## 04 · Libros 🔒

- De Miguel, Martínez, Castro, Cavero, Cuadra, Iglesias y Nieto: *Diseño de bases de datos: problemas resueltos* (Ra-Ma, 2001). Está en `04 - Libros/`. Es la fuente de la Parte I de la guía de ejercicios.

## 05 · Resúmenes y referencia rápida

| Archivo | Descripción |
|---|---|
| [Resumen para el parcial](05%20-%20Resumenes%20y%20referencia/Resumen%20para%20el%20parcial.html) | DDL y DML, DER a tablas, dependencias funcionales, claves, formas normales, transacciones y "trampas del parcial" (abrir en el navegador) |
| [SQL Basics cheat sheet](05%20-%20Resumenes%20y%20referencia/SQL%20Basics%20cheat%20sheet.pdf) | Hoja de referencia de SQL: `SELECT`, filtros, joins, agregaciones, subconsultas (en inglés) |

---

## Ejercicios y evaluaciones (fuera de esta carpeta)

### Guías

- [Guía de ejercicios](../Ejercicios%20SQL/Guias/Guia%20de%20ejercicios,%20base%20de%20datos.md): **Parte I**, 15 problemas de DER resueltos (del libro de De Miguel); **Parte II**, consultas SQL sobre Sakila.
- [Ejercicios Sakila: 70 ejercicios bibliográficos](../Ejercicios%20SQL/Guias/Ejercicios_Sakila.html) (niveles básico, intermedio y avanzado).
- [Ejercicios consolidados Sakila: 25 ejercicios de parciales](../Ejercicios%20SQL/Guias/Ejercicios_Consolidados_Sakila.html).

### Ejercicios DER (enunciados del aula virtual)

Consigna: desarrollar el DER y los esquemas de las relaciones resultantes (normalizadas en el 5 y el 6).

| # | Dominio |
|---|---|
| 1 | [Empresa de transportes](../Ejercicios%20DER/Enunciados/DER%201%20-%20Empresa%20de%20transportes.png) |
| 2 | [Hospital: camas y pacientes](../Ejercicios%20DER/Enunciados/DER%202%20-%20Hospital%20camas%20y%20pacientes.png) |
| 3 | [Inmobiliaria](../Ejercicios%20DER/Enunciados/DER%203%20-%20Inmobiliaria.png) |
| 4 | [Instalación de TV por cable](../Ejercicios%20DER/Enunciados/DER%204%20-%20Instalacion%20de%20TV%20por%20cable.png) |
| 5 | [Venta de rifas (normalizado)](../Ejercicios%20DER/Enunciados/DER%205%20-%20Venta%20de%20rifas%20-%20normalizado.png) |
| 6 | [Diario web (normalizado)](../Ejercicios%20DER/Enunciados/DER%206%20-%20Diario%20web%20-%20normalizado.png) |

Resoluciones: [DER, resoluciones manuscritas de todos los temas](../Ejercicios%20DER/Resoluciones/DER%20-%20Resoluciones%20manuscritas%20de%20todos%20los%20temas.pdf) (esquemas de tablas con PK/FK y reglas para decidir entre atributo y entidad).

### Ejercicios SQL (base Sakila)

| Archivo | Contenido |
|---|---|
| [Consultas simples: enunciado](../Ejercicios%20SQL/Consultas/Consultas%20simples%20-%20Enunciado.txt) / [solución](../Ejercicios%20SQL/Consultas/Consultas%20simples%20-%20Solucion.odt) | 7 consultas incrementales: clientes, direcciones, alquileres y pagos |
| [Consultas jun 2015: enunciado](../Ejercicios%20SQL/Consultas/Consultas%20Sakila%20jun%202015%20-%20Enunciado.png) / [solución](../Ejercicios%20SQL/Consultas/Consultas%20Sakila%20jun%202015%20-%20Solucion.png) | Pagos promedio, actores por categorías, devoluciones atrasadas |
| [Consultas sobre actores](../Ejercicios%20SQL/Consultas/Consultas%20sobre%20actores%20-%20con%20soluciones%20parciales.png) | `ANY`, subconsultas, top 5 (solo algunas resueltas) |
| [Ejemplo de parcial 1](../Ejercicios%20SQL/Consultas/Ejemplo%20parcial%201%20-%20Actores%20y%20recaudacion.sql) | Reporte por actor: films sobre el promedio de recaudación, categorías, alquileres (resuelto paso a paso) |
| [Ejemplo de parcial 2](../Ejercicios%20SQL/Consultas/Ejemplo%20parcial%202%20-%20Performance%20por%20tienda%20empleado%20y%20film.sql) | Performance por tienda, empleado y film con `LEFT JOIN` y ceros en lugar de `NULL` (resuelto) |
| [Subconsultas](../Ejercicios%20SQL/Consultas/Subconsultas%20-%20ejercicios%20con%20soluciones.docx) | 14 ejercicios de subconsultas: como atributo, en el `FROM`, `IN`, `EXISTS`, `ALL`/`SOME`, `GROUP BY` y `HAVING` (con soluciones) |
| [Práctica de stored procedures](../Ejercicios%20SQL/Stored%20Procedures/Practica%20de%20stored%20procedures%20-%20con%20solucion.png) | SP para dar de baja pagos y films, y para alta de alquiler (resuelto) |
| [Ejemplo SP simple](../Ejercicios%20SQL/Stored%20Procedures/Ejemplo%20SP%20simple%20-%20AltaInventory.png) | `AltaInventory` con validación |

### Cuestionarios y parciales

- [Cuestionario de diseño relacional: preguntas 1 y 2](../Cuestionarios/Cuestionario%20diseno%20relacional%20-%20preguntas%201%20y%202.png) y [preguntas 3 a 5](../Cuestionarios/Cuestionario%20diseno%20relacional%20-%20preguntas%203%20a%205.png): históricos, listas de precios, relaciones N-a-M, árboles genealógicos (con correcciones).

**Pregunteros para practicar** (los `.html` son interactivos y se abren en el navegador):

| Archivo | Formato | Temas |
|---|---|---|
| [Cuestionario Clase 11 y concurrencia](../Cuestionarios/Pregunteros/Cuestionario%20Clase%2011%20y%20concurrencia%20-%20186%20preguntas.html) | 186 preguntas de opción múltiple, con filtro por tema | Clase 11 (CASE, SP, cursores, triggers), transacciones, ACID, bloqueos, logs, índices, optimización, seguridad |
| [Quiz V-F mejorado](../Cuestionarios/Pregunteros/Quiz%20V-F%20mejorado%20-%20116%20preguntas.html) | 116 preguntas V/F con explicación | Índices, concurrencia, transacciones, subconsultas y joins (2.º parcial) |
| [Quiz de repaso V-F](../Cuestionarios/Pregunteros/Quiz%20de%20repaso%20V-F%20-%2070%20preguntas.html) | 70 preguntas V/F | DER, modelo relacional, dependencias funcionales, claves, formas normales, DDL y DML (1.er parcial) |
| [Preguntero juego V-F](../Cuestionarios/Pregunteros/Preguntero%20juego%20V-F%20-%2015%20preguntas.html) | 15 preguntas V/F en modo juego | Índices, optimización, joins |
| [Teórico 2.º parcial](../Cuestionarios/Pregunteros/Teorico%202do%20parcial%20-%20V-F%20con%20justificacion.pdf) | PDF, V/F con justificación | Índices hash, predicados, joins, bloqueos, privilegios, `GROUP BY` |
| [Parcial 2 V/F por tema](../Cuestionarios/Pregunteros/Parcial%202%20-%20V-F%20por%20tema.pdf) | PDF, V/F agrupado por tema | Índices, optimización, SQL, transacciones y concurrencia, seguridad, MongoDB |

**Revisiones de exámenes** en `Cuestionarios/Parciales/` 🔒:

| Fecha | Examen |
|---|---|
| 2025-07-25 | Examen final (consulta SQL sobre Sakila) |
| 2026-04-23 | Primer parcial (captura) |
| 2026-06-09 | Segundo parcial, 2 intentos (A y B) |
| 2026-06-11 | Segundo parcial 4.2 (captura y PDF) |
| 2026-06-16 | Segundo parcial recuperatorio, 2 intentos (A y B) |
| 2026-06-18 | Segundo parcial recuperatorio 4.2 (captura) |
