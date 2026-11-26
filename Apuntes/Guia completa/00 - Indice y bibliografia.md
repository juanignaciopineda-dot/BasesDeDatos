# Guía completa de Bases de Datos

**Sistemas de Gestión de Bases de Datos, FCEFyN (UNC)**

Esta guía desarrolla punto por punto el programa de la materia. Parte de las clases de la cátedra (Ing. Aldo Algorry, Ing. Danilo Páez, Lic. Martín Bustos Menas) y las completa con la bibliografía clásica de bases de datos. No da nada por sabido: cada concepto se define antes de usarlo, cada algoritmo trae pseudocódigo y cada tema cierra con trampas de examen y preguntas de autoevaluación.

> Es un complemento de tu apunte a mano ([BASES DE DATOS.md](../BASES%20DE%20DATOS.md)), no un reemplazo. Conviene usar el apunte para repasar rápido y esta guía para entender a fondo.

---

## Cómo está organizada

| Unidad | Archivo | Clase de la cátedra | Parcial |
|---|---|---|---|
| 1 | [Introducción a las bases de datos](01%20-%20Introduccion%20a%20las%20bases%20de%20datos.md) | Clase 1 | 1.º |
| 2 | [Modelo relacional](02%20-%20Modelo%20relacional.md) | Clase 1 | 1.º |
| 3 | [Modelo Entidad-Interrelación (DER)](03%20-%20Modelo%20Entidad-Interrelacion.md) | Clase 2 | 1.º |
| 4 | [Dependencias funcionales y claves](04%20-%20Dependencias%20funcionales%20y%20claves.md) | Clases 1 y 3 | 1.º |
| 5 | [Normalización](05%20-%20Normalizacion.md) | Clase 3 | 1.º |
| 6 | [Álgebra y cálculo relacional](06%20-%20Algebra%20y%20calculo%20relacional.md) | Clase 5 | 1.º |
| 7 | [SQL como DDL](07%20-%20SQL%20como%20DDL.md) | Clase 4 | 1.º |
| 8 | [SQL como DML (consultas)](08%20-%20SQL%20como%20DML.md) | Clase 7 | 2.º |
| 9 | [Seguridad](09%20-%20Seguridad.md) | Clase 6 | 2.º |
| 10 | [Programación en SQL: procedimientos y triggers](10%20-%20Programacion%20en%20SQL.md) | Clase 11 | 2.º |
| 11 | [Almacenamiento y estructura física](11%20-%20Almacenamiento%20y%20estructura%20fisica.md) | Clase 9 | 2.º |
| 12 | [Índices](12%20-%20Indices.md) | Clase 9 | 2.º |
| 13 | [Procesamiento y optimización de consultas](13%20-%20Procesamiento%20y%20optimizacion%20de%20consultas.md) | Clase 8 | 2.º |
| 14 | [Transacciones y recuperación](14%20-%20Transacciones%20y%20recuperacion.md) | Clase 10 | 2.º |
| 15 | [Control de concurrencia](15%20-%20Control%20de%20concurrencia.md) | Clase 10 | 2.º |
| 16 | [Documentación de bases de datos](16%20-%20Documentacion%20de%20bases%20de%20datos.md) | Clase de documentación | TP |
| 17 | [NoSQL y MongoDB](17%20-%20NoSQL%20y%20MongoDB.md) | Clases de MongoDB | 2.º / final |

**Apéndices**

| | Archivo | Para qué sirve |
|---|---|---|
| A | [La base de datos Sakila](A%20-%20Base%20de%20datos%20Sakila.md) | Esquema, claves y trampas de la base sobre la que se toman los parciales |
| B | [Consultas tipo parcial resueltas](B%20-%20Consultas%20tipo%20parcial%20resueltas.md) | Método para encarar la consulta del parcial y enunciados reales resueltos |
| C | [Verdadero o falso comentado](C%20-%20Verdadero%20o%20falso%20comentado.md) | Las afirmaciones que más se toman, con la respuesta correcta y el porqué |
| D | [Glosario](D%20-%20Glosario.md) | Definiciones cortas, con el término en inglés |

> La numeración de las unidades sigue el orden lógico de los temas, no el de las clases. SQL DML se ve en la clase 7, de la que no hay diapositivas en el repo. La unidad 8 la reconstruye a partir de los ejercicios y parciales.

---

## Convenciones de notación

| Símbolo | Significado |
|---|---|
| $R(A, B, C)$ | Esquema de relación $R$ con atributos $A$, $B$, $C$ |
| $r$, $r(R)$ | Instancia (los datos concretos) de la relación $R$ |
| $t[X]$ | Valores de la tupla $t$ en los atributos del conjunto $X$ |
| $X \to Y$ | $X$ determina funcionalmente a $Y$ |
| $X \twoheadrightarrow Y$ | $X$ multidetermina a $Y$ (dependencia multivaluada) |
| $F^+$, $X^+$ | Clausura de un conjunto de dependencias, clausura de un conjunto de atributos |
| $\pi$, $\sigma$, $\bowtie$, $\times$ | Proyección, selección, junta, producto cartesiano |
| PK, FK | Clave primaria (*primary key*), clave foránea (*foreign key*) |
| $b_R$, $n_R$ | Cantidad de bloques (páginas) y de tuplas de la relación $R$ |
| `R(A)`, `W(A)` | La transacción lee o escribe el ítem A |
| `S(A)`, `X(A)` | Cierre (*lock*) compartido o exclusivo sobre A. La cátedra los llama RL y WL |

Atributos subrayados = clave primaria. En texto plano se marcan con **negrita**: `Empleado(`**`legajo`**`, nombre)`.

Los diagramas están en [Mermaid](https://mermaid.js.org/), que GitHub, Obsidian y VS Code (con extensión) dibujan solos. Las fórmulas están en LaTeX entre `$...$`.

---

## Bibliografía

### Libros base

Los números de capítulo corresponden a la edición indicada; en otras ediciones cambian, pero los títulos se mantienen parecidos.

1. **Ramakrishnan, R. y Gehrke, J.** *Sistemas de gestión de bases de datos*, 3.ª ed. McGraw-Hill, 2007. Original: *Database Management Systems*, 3rd ed., 2003.
   Es el libro que más se parece al enfoque de la cátedra: el nombre de la materia, la arquitectura del buffer, la notación `R(A), W(A)` de las anomalías y el hashing extensible salen de acá.
2. **Silberschatz, A., Korth, H. F. y Sudarshan, S.** *Fundamentos de bases de datos*, 6.ª ed. McGraw-Hill, 2014. Original: *Database System Concepts*, 6th ed., 2010.
   Muy claro para el modelo relacional, SQL, índices, procesamiento de consultas y transacciones.
3. **Elmasri, R. y Navathe, S. B.** *Fundamentos de sistemas de bases de datos*, 5.ª ed. Pearson / Addison-Wesley, 2007. Original: *Fundamentals of Database Systems*.
   El más completo para el modelo ER, el pasaje a tablas y la normalización con algoritmos.
4. **Date, C. J.** *Introducción a los sistemas de bases de datos*, 7.ª ed. Pearson / Prentice Hall, 2001.
   La referencia para la teoría relacional "pura": dominios, integridad, dependencias y formas normales superiores.
5. **De Miguel, A., Piattini, M. y Marcos, E.** *Diseño de bases de datos relacionales*. Ra-Ma, 1999.
   Escuela española de diseño: de acá vienen términos que usa la cátedra, como "interrelación", "dependencia jerárquica" y "recubrimiento minimal".
6. **De Miguel, A., Martínez, P., Castro, E., Cavero, J. M., Cuadra, D., Iglesias, A. y Nieto, C.** *Diseño de bases de datos: problemas resueltos*. Ra-Ma, 2001.
   Más de 50 problemas de modelado E/R y normalización con la solución comentada. Está en `Bibliografia/04 - Libros/` (solo en tu disco).

### Complementarios

7. **Garcia-Molina, H., Ullman, J. D. y Widom, J.** *Database Systems: The Complete Book*, 2nd ed. Pearson, 2008. Muy bueno para implementación: archivos, índices, ejecución de consultas y recuperación.
8. **Sadalage, P. J. y Fowler, M.** *NoSQL Distilled*. Addison-Wesley, 2012. Introducción corta y clara a NoSQL: modelos de agregados, consistencia, CAP.
9. **Bradshaw, S., Brazil, E. y Chodorow, K.** *MongoDB: The Definitive Guide*, 3rd ed. O'Reilly, 2019.
10. **Kleppmann, M.** *Designing Data-Intensive Applications*. O'Reilly, 2017. Capítulos de modelos de datos, almacenamiento, transacciones y niveles de aislamiento.

### Documentación oficial

- **MySQL 8.0 Reference Manual**: <https://dev.mysql.com/doc/refman/8.0/en/>. Es la única referencia permitida durante los parciales, así que conviene saber navegarla.
- **MongoDB Manual**: <https://www.mongodb.com/docs/manual/>.
- **Base de ejemplo Sakila**: <https://dev.mysql.com/doc/sakila/en/>.

### Artículos originales (para quien quiera ir a la fuente)

- Codd, E. F. (1970). "A Relational Model of Data for Large Shared Data Banks". *Communications of the ACM*, 13(6). El nacimiento del modelo relacional.
- Chen, P. P. (1976). "The Entity-Relationship Model: Toward a Unified View of Data". *ACM TODS*, 1(1).
- Bayer, R. y McCreight, E. (1972). "Organization and Maintenance of Large Ordered Indexes". *Acta Informatica*, 1. Árboles B.
- Fagin, R., Nievergelt, J., Pippenger, N. y Strong, H. R. (1979). "Extendible Hashing: A Fast Access Method for Dynamic Files". *ACM TODS*, 4(3).
- Eswaran, K. P., Gray, J. N., Lorie, R. A. y Traiger, I. L. (1976). "The Notions of Consistency and Predicate Locks in a Database System". *Communications of the ACM*, 19(11). Bloqueo en dos fases.
- Selinger, P. G. et al. (1979). "Access Path Selection in a Relational Database Management System". *SIGMOD*. El optimizador de System R.
- Mohan, C. et al. (1992). "ARIES: A Transaction Recovery Method...". *ACM TODS*, 17(1).
- Berenson, H. et al. (1995). "A Critique of ANSI SQL Isolation Levels". *SIGMOD*.

### Qué leer para cada unidad

| Unidad | Ramakrishnan (3.ª) | Silberschatz (6.ª) | Elmasri (5.ª) |
|---|---|---|---|
| 1. Introducción | cap. 1 | cap. 1 | caps. 1 y 2 |
| 2. Modelo relacional | cap. 3 | cap. 2 | cap. 5 |
| 3. Modelo ER | cap. 2 | cap. 7 | caps. 3, 4 y 7 |
| 4–5. Dependencias y normalización | cap. 19 | cap. 8 | caps. 10 y 11 |
| 6. Álgebra y cálculo | cap. 4 | cap. 6 | cap. 6 |
| 7–8. SQL | cap. 5 | caps. 3 y 4 | caps. 8 y 9 |
| 9. Seguridad | cap. 21 | secc. 4.6 y 9.7 | cap. 23 |
| 10. Programación en SQL | cap. 6 | cap. 5 | cap. 9 |
| 11. Almacenamiento | caps. 8 y 9 | cap. 10 | cap. 13 |
| 12. Índices | caps. 10 y 11 | cap. 11 | caps. 13 y 14 |
| 13. Optimización | caps. 12 a 15 | caps. 12 y 13 | cap. 15 |
| 14. Recuperación | caps. 16 y 18 | caps. 14 y 16 | caps. 17 y 19 |
| 15. Concurrencia | caps. 16 y 17 | cap. 15 | cap. 18 |
| 17. NoSQL | — | — | — (ver Sadalage y Fowler, y el manual de MongoDB) |
