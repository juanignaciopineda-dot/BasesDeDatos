# Unidad 4 · Dependencias funcionales y claves

> **Clases de la cátedra:** Clase 1 (definición, implicación y axiomas) y Clase 3 (clausura y recubrimiento minimal).
> **Lecturas:** Silberschatz cap. 8 · Ramakrishnan cap. 19 · Elmasri caps. 10 y 11 · Date, capítulo de dependencias funcionales · De Miguel, Piattini y Marcos (recubrimiento minimal).

**Objetivos de la unidad**

- Entender la dependencia funcional como restricción del diseño, no como propiedad de los datos cargados.
- Usar los axiomas de Armstrong para derivar dependencias.
- Calcular la clausura de un conjunto de atributos ($X^+$) y usarla para hallar **todas** las claves candidatas.
- Calcular el recubrimiento minimal (DEPm).

Esta unidad es la base matemática de la normalización (unidad 5). Sin dependencias funcionales no se puede decir si una tabla está en 3FN.

---

## 4.1 Definición

Sea $R$ un esquema de relación, y $X$ e $Y$ dos subconjuntos de atributos de $R$. Se dice que **$X$ determina funcionalmente a $Y$**, y se escribe $X \to Y$, si en **ninguna instancia aceptable** de $R$ pueden existir dos tuplas $t_1$ y $t_2$ tales que:

$$
t_1[X] = t_2[X] \quad \text{y} \quad t_1[Y] \neq t_2[Y]
$$

Dicho de otra forma: **si dos tuplas coinciden en $X$, entonces coinciden en $Y$**. Conociendo el valor de $X$ se conoce el valor de $Y$. Se dice que $X$ es el **determinante** (lado izquierdo, implicante) e $Y$ el **determinado** (lado derecho, implicado).

**Ejemplo** de la cátedra: `asignado(PILOTO, VUELO, HORA, FECHA)`.

| DF | Significado (supuesto semántico) |
|---|---|
| VUELO → HORA | Cada número de vuelo sale siempre a la misma hora. |
| PILOTO HORA FECHA → VUELO | Un piloto, en un día y hora dados, está en un solo vuelo. |
| VUELO FECHA → PILOTO | Cada vuelo, en un día dado, tiene un solo piloto. |

Y del ejemplo de tu apunte, `Auto(Patente, Dueño, Marca, Modelo)`: Patente → Marca, Modelo es razonable. Patente → Dueño solo vale si suponemos que el auto nunca cambia de dueño. **Las DF son decisiones de diseño** basadas en supuestos.

---

## 4.2 Las DF son una especificación, no una observación

> "Usualmente no preguntamos qué DF satisface una instancia de relación, sino que indicamos cuáles esperamos que sean satisfechas como parte del esquema de relación." (Cátedra)

- Una instancia **puede refutar** una DF: si encuentro dos tuplas con el mismo VUELO y distinta HORA, VUELO → HORA es falsa.
- Una instancia **no puede probar** una DF. Que en los datos de hoy ningún piloto repita nombre no significa que NOMBRE → PILOTO_ID valga para siempre.

```mermaid
flowchart LR
    subgraph TODAS["Todas las instancias posibles de R"]
        subgraph OK["Instancias que satisfacen X → Y"]
            i1["instancia válida"]
        end
        i2["instancia inválida: dos tuplas con igual X y distinto Y"]
    end
```

---

## 4.3 Tipos de dependencias

- **Trivial:** $X \to Y$ con $Y \subseteq X$. Siempre se cumple, como $AB \to A$, y no aporta información.
- **No trivial:** $Y \not\subseteq X$. La cátedra la define así: "aquella en la que el lado izquierdo no es un superconjunto del derecho".
- **Completamente no trivial:** $X \cap Y = \emptyset$.
- **Elemental:** no trivial, con un solo atributo a la derecha y sin atributos sobrantes a la izquierda. Es la forma que se usa en el recubrimiento minimal.

---

## 4.4 Implicación de dependencias

Si una relación debe satisfacer un conjunto $F$ de DF, puede que deba satisfacer necesariamente otra DF $X \to Y$ que no está en $F$. Se escribe $F \models X \to Y$ ("$F$ implica $X \to Y$").

**Ejemplo de la cátedra.** Dado VUELO → HORA, probemos que PILOTO VUELO → HORA:

1. Tomemos dos tuplas $t$ y $s$ con $t[\text{PILOTO VUELO}] = s[\text{PILOTO VUELO}]$.
2. En particular $t[\text{VUELO}] = s[\text{VUELO}]$.
3. Por VUELO → HORA, $t[\text{HORA}] = s[\text{HORA}]$.
4. Por lo tanto PILOTO VUELO → HORA.

**Moraleja:** agregar atributos a la izquierda de una DF válida da otra DF válida.

---

## 4.5 Axiomas de Armstrong

Son tres reglas de inferencia que permiten derivar todas las DF implicadas sin razonar con tuplas. Sean $X$, $Y$, $W$ y $Z$ conjuntos de atributos:

| Axioma | Regla |
|---|---|
| **1. Reflexividad** | Si $Y \subseteq X$, entonces $X \to Y$ (genera las triviales). |
| **2. Aumento** | Si $X \to Y$, entonces $XW \to YW$. |
| **3. Transitividad** | Si $X \to Y$ e $Y \to Z$, entonces $X \to Z$. |

Son:

- **Correctos** (*sound*): todo lo que derivan es efectivamente implicado por $F$.
- **Completos** (*complete*): toda DF implicada por $F$ se puede derivar con ellos.

### Reglas adicionales (se deducen de los axiomas)

| Regla | Enunciado |
|---|---|
| **Unión** | Si $X \to Y$ y $X \to Z$, entonces $X \to YZ$. |
| **Descomposición** | Si $X \to YZ$, entonces $X \to Y$ y $X \to Z$. |
| **Pseudotransitividad** | Si $X \to Y$ e $YW \to Z$, entonces $XW \to Z$. |

**Prueba de la unión** (de la cátedra):

1. $X \to Y$ (dada).
2. $X \to Z$ (dada).
3. $X \to XY$ (aumento de 1 con $X$: $XX \to XY$, y $XX = X$).
4. $XY \to ZY$ (aumento de 2 con $Y$).
5. $X \to ZY$ (transitividad de 3 y 4). ∎

**Prueba de la descomposición:**

1. $X \to YZ$ (dada).
2. $YZ \to Y$ (reflexividad, porque $Y \subseteq YZ$).
3. $X \to Y$ (transitividad de 1 y 2). Lo mismo para $Z$. ∎

**Prueba de la pseudotransitividad:**

1. $X \to Y$ (dada).
2. $XW \to YW$ (aumento con $W$).
3. $YW \to Z$ (dada).
4. $XW \to Z$ (transitividad de 2 y 3). ∎

> **Cuidado:** **no** vale descomponer el lado **izquierdo**. De $AB \to C$ **no** se deduce $A \to C$.

---

## 4.6 Clausuras

### Clausura de un conjunto de DF: $F^+$

$F^+$ es $F$ más todas las DF que pueden derivarse de $F$. Si $F \models X \to Y$, entonces $X \to Y \in F^+$.

Calcular $F^+$ completo es impracticable: con $n$ atributos hay del orden de $2^n \times 2^n$ DF posibles. Por eso, en la práctica, se usa la clausura de **atributos**.

### Clausura de un conjunto de atributos: $X^+$

$X^+$ es el **mayor** conjunto $Z$ tal que $X \to Z \in F^+$: **todo lo que $X$ determina**.

**Algoritmo** (lineal en el tamaño de $F$):

```text
función clausura(X, F):
    resultado ← X
    repetir
        cambió ← falso
        para cada DF (W → Z) en F:
            si W ⊆ resultado y Z ⊄ resultado:
                resultado ← resultado ∪ Z
                cambió ← verdadero
    hasta que cambió = falso
    devolver resultado
```

**Ejemplo.** $R(A, B, C, D, E)$ y $F = \{A \to BC,\ CD \to E,\ B \to D,\ E \to A\}$. Calculemos $A^+$:

| Paso | DF aplicada | Resultado |
|---|---|---|
| inicio | | {A} |
| 1 | A → BC | {A, B, C} |
| 2 | B → D | {A, B, C, D} |
| 3 | CD → E | {A, B, C, D, E} |
| 4 | E → A (no agrega nada) | {A, B, C, D, E} |

Como $A^+ = R$, **$A$ es superclave** (y, por ser un solo atributo, es clave).

### Para qué sirve $X^+$

| Pregunta | Cómo se responde |
|---|---|
| ¿Vale $X \to Y$? | Calcular $X^+$ y ver si $Y \subseteq X^+$. |
| ¿$X$ es superclave? | Ver si $X^+ = R$. |
| ¿$X$ es clave? | $X^+ = R$, y para todo atributo $A \in X$, $(X - A)^+ \neq R$. |
| ¿Dos conjuntos de DF son equivalentes? | Cada DF de uno se deduce del otro, y viceversa. |

---

## 4.7 Cálculo de todas las claves candidatas

Recordemos la definición de la cátedra: $X$ es clave de $R$ si (1) $X \to R$ y (2) ningún subconjunto propio $Z \subset X$ cumple $Z \to R$.

### Clasificación de atributos (atajo)

Antes de probar combinaciones, se clasifica cada atributo según dónde aparece en $F$, que debe tener los lados derechos de un solo atributo:

| Clase | Aparece | Consecuencia |
|---|---|---|
| **I** (izquierda) | solo a la izquierda | Está en **todas** las claves, porque nada lo determina. |
| **N** (ninguno) | en ninguna DF | Está en **todas** las claves. |
| **D** (derecha) | solo a la derecha | No está en **ninguna** clave, porque siempre lo determina otro. |
| **A** (ambos) | a izquierda y derecha | Puede o no estar; hay que probar. |

### Algoritmo

```text
función claves(R, F):
    núcleo ← atributos de clase I ∪ clase N
    si clausura(núcleo, F) = R:
        devolver { núcleo }                 -- clave única
    candidatos ← atributos de clase A
    claves ← ∅
    para k = 1 hasta |candidatos|:          -- probar de menor a mayor tamaño
        para cada subconjunto S de candidatos con |S| = k:
            X ← núcleo ∪ S
            si ninguna clave ya encontrada está contenida en X
               y clausura(X, F) = R:
                claves ← claves ∪ { X }
    devolver claves
```

Probar de menor a mayor garantiza la **minimalidad**: si un conjunto contiene una clave ya encontrada, es superclave pero no clave.

**Ejemplo 1 (clave única).** $R(A, B, C, D, E, G)$ con $F = \{A \to B,\ BC \to D,\ D \to E\}$.

- Clase I: A, C. Clase N: G. Clase D: E. Clase A: B, D.
- Núcleo = {A, C, G}. $\{A, C, G\}^+$: A → B da {A,C,G,B}; BC → D da +D; D → E da +E. Resultado: $R$.
- **Única clave: {A, C, G}.**

**Ejemplo 2 (varias claves).** $R(A, B, C, D, E)$ con $F = \{A \to BC,\ CD \to E,\ B \to D,\ E \to A\}$.

- Todos los atributos son de clase A, así que el núcleo es vacío y hay que probar.
- Tamaño 1: $A^+ = R$ ✓, $E^+ = \{E, A, B, C, D\} = R$ ✓, $B^+ = \{B, D\}$ ✗, $C^+ = \{C\}$ ✗, $D^+ = \{D\}$ ✗.
- Tamaño 2, sin contener A ni E: $BC^+ = \{B, C, D, E, A\}$ ✓, $CD^+ = \{C, D, E, A, B\}$ ✓, $BD^+ = \{B, D\}$ ✗.
- Tamaño 3: todo conjunto sin A ni E que contenga BC o CD ya es superclave; {B, C, D} contiene a BC, no es mínimo.
- **Claves candidatas: {A}, {E}, {B, C}, {C, D}.** Atributos primos: todos.

---

## 4.8 Recubrimiento minimal (DEPm)

Definición de la cátedra: "es el conjunto mínimo de dependencias funcionales desde el cual se puede implicar cualquier otra dependencia funcional de la relación". Otros nombres: cubrimiento mínimo, cubrimiento canónico.

Un conjunto $F_m$ es **recubrimiento minimal** de $F$ si es equivalente a $F$ ($F_m^+ = F^+$) y cumple:

1. **Todos los implicados son elementales**: un solo atributo a la derecha.
2. **No hay atributos extraños** a la izquierda. $A$ es extraño en $XA \to Y$ si $X \to Y$ se puede implicar del conjunto.
3. **Ninguna DF es redundante**: ninguna se puede implicar del resto.

### Algoritmo (el orden de los pasos importa)

```text
función recubrimiento_minimal(F):
    -- Paso 1: lados derechos elementales (descomposición)
    G ← ∅
    para cada (X → A1 A2 ... Ak) en F:
        agregar X → A1, X → A2, ..., X → Ak a G

    -- Paso 2: eliminar atributos extraños del lado izquierdo
    para cada (X → A) en G con |X| > 1:
        para cada atributo B en X:
            si A ∈ clausura(X − {B}, G):     -- B no hace falta
                reemplazar (X → A) por ((X − {B}) → A) en G
                X ← X − {B}

    -- Paso 3: eliminar DF redundantes
    para cada (X → A) en G:
        si A ∈ clausura(X, G − {X → A}):     -- se deduce de las demás
            quitar (X → A) de G

    devolver G
```

¿Por qué los extraños antes que las redundantes? Porque al achicar un lado izquierdo, una DF puede volverse redundante (o dejar de serlo). Hacerlo al revés puede dejar un conjunto que no es mínimo.

### Ejemplo resuelto

$F = \{A \to BC,\ B \to C,\ A \to B,\ AB \to C\}$

**Paso 1 (descomponer):** $\{A \to B,\ A \to C,\ B \to C,\ A \to B,\ AB \to C\}$. Sin duplicados: $\{A \to B,\ A \to C,\ B \to C,\ AB \to C\}$.

**Paso 2 (extraños en $AB \to C$):**

- ¿$B$ es extraño? $A^+ = \{A, B, C\}$ contiene a C, así que sí: $AB \to C$ se reduce a $A \to C$, que ya está.
- Queda $\{A \to B,\ A \to C,\ B \to C\}$.

**Paso 3 (redundantes):**

- ¿$A \to B$ es redundante? Sin ella, $A^+ = \{A, C\}$, que no contiene B. No es redundante.
- ¿$A \to C$ es redundante? Sin ella, $A^+ = \{A, B, C\}$ (por A → B y B → C). **Sí, se elimina.**
- ¿$B \to C$ es redundante? Sin ella, $B^+ = \{B\}$. No es redundante.

**Resultado:** $F_m = \{A \to B,\ B \to C\}$.

> El recubrimiento minimal **no es único**: según el orden en que se recorren las DF, se pueden obtener resultados distintos, todos válidos y equivalentes.

---

## 4.9 Proyección de dependencias

Al descomponer $R$ en $R_1$ y $R_2$ (unidad 5) hay que saber qué DF valen en cada parte. La **proyección** de $F$ sobre $R_i$ es:

$$
F_{R_i} = \{\, X \to Y \in F^+ \ :\ X \cup Y \subseteq R_i \,\}
$$

**Cuidado:** no alcanza con mirar las DF de $F$ que "entran" en $R_i$; hay que considerar también las **derivadas**. Método práctico: para cada subconjunto $X \subseteq R_i$, calcular $X^+$ con $F$ y quedarse con $X \to (X^+ \cap R_i)$.

**Ejemplo:** $R(A, B, C)$, $F = \{A \to B,\ B \to C\}$, $R_1(A, C)$. Ninguna DF de $F$ entra en $R_1$, pero $A \to C$ es derivada y **sí** vale en $R_1$.

---

## Trampas frecuentes

- **"Una dependencia funcional trivial es aquella que tiene del lado izquierdo una clave foránea"**: **falso**. Trivial significa que el lado derecho está contenido en el izquierdo.
- **Una instancia no prueba una DF.** Solo puede refutarla.
- **Descomponer la izquierda está prohibido:** $AB \to C$ no implica $A \to C$.
- **Superclave ≠ clave:** hay que verificar la minimalidad quitando de a un atributo.
- **"Las dependencias funcionales son un caso especial de las multivaluadas"**: **verdadero** (unidad 5). Toda DF $X \to Y$ implica la DMV $X \twoheadrightarrow Y$.

---

## Autoevaluación

<details>
<summary>1. Con F = {AB → C, C → D, D → A}, ¿vale B C → A?</summary>

$\{B, C\}^+ = \{B, C, D, A\}$ (C → D y D → A). Contiene A, así que **sí** vale.
</details>

<details>
<summary>2. Hallar todas las claves de R(A, B, C, D) con F = {AB → C, C → D, D → A}.</summary>

Clase I: B. Clase A: A, C, D. B está en toda clave, y $B^+ = \{B\}$, que no alcanza.
Con un atributo más: $AB^+ = \{A, B, C, D\}$ ✓, $BC^+ = \{B, C, D, A\}$ ✓, $BD^+ = \{B, D, A, C\}$ ✓.
**Claves: {A, B}, {B, C}, {B, D}.**
</details>

<details>
<summary>3. Recubrimiento minimal de F = {A → BC, B → A, AB → C, C → A}.</summary>

Paso 1: {A → B, A → C, B → A, AB → C, C → A}.
Paso 2: en AB → C, $A^+ = \{A, B, C\}$ contiene C, así que B es extraño y queda A → C, que ya está.
Paso 3: ¿A → C es redundante? Sin ella, $A^+ = \{A, B\}$. No. ¿A → B? Sin ella, $A^+ = \{A, C\}$. No. B → A y C → A tampoco son redundantes.
**$F_m = \{A \to B,\ A \to C,\ B \to A,\ C \to A\}$.**
</details>

<details>
<summary>4. ¿Por qué los atributos que solo aparecen a la derecha no forman parte de ninguna clave?</summary>

Porque siempre son determinados por otros atributos. Si estuvieran en una clave, se podrían quitar y la clave seguiría determinando todo, lo que contradice la minimalidad.
</details>
