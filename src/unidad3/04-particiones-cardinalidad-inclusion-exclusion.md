# 3.4 Particiones, Cardinalidad y Principio de Inclusión-Exclusión

El análisis cuantitativo de conjuntos finitos y la descomposición estructural de colecciones arbitrarias son fundamentales para la combinatoria, la teoría de la probabilidad y el álgebra moderna.

---

## 1. Particiones de un Conjunto

> **Definición 3.4 (Partición):** 
> Sea \\(A\\) un conjunto no vacío. Una **partición** de \\(A\\) es una colección \\(\mathcal{P} = \\{A\_i\\}\_{i \in I}\\) de subconjuntos de \\(A\\) (llamados *bloques*, *clases* o *celdas*) que satisfacen simultáneamente tres condiciones axiomáticas:
> 1. **No vacuidad:** Ningún bloque es vacío:
>
> \\[
> (\forall i \in I) \\, [A\_i \neq \emptyset]
> \\]
>
> 2. **Disjunción dos a dos (Mutuamente Excluyentes):** Cualesquiera dos bloques distintos no comparten elementos:
>
> \\[
> (\forall i, j \in I) \\, [i \neq j \implies A\_i \cap A\_j = \emptyset]
> \\]
>
> 3. **Cobertura Total (Exhaustividad):** La unión de todos los bloques reconstruye exactamente el conjunto original \\(A\\):
>
> \\[
> \bigcup\_{i \in I} A\_i = A
> \\]

### Ejemplo en un Conjunto Finito:
Sea \\(A = \\{1, 2, 3\\}\\). Las siguientes son particiones válidas de \\(A\\):
* \\(\mathcal{P}\_1 = \\{\\{1\\}, \\{2\\}, \\{3\\}\\}\\) (partición discreta).
* \\(\mathcal{P}\_2 = \\{\\{1, 2\\}, \\{3\\}\\}\\).
* \\(\mathcal{P}\_3 = \\{\\{1, 3\\}, \\{2\\}\\}\\).
* \\(\mathcal{P}\_4 = \\{\\{2, 3\\}, \\{1\\}\\}\\).
* \\(\mathcal{P}\_5 = \\{\\{1, 2, 3\\}\\}\\) (partición trivial).

El número total de particiones posibles de un conjunto de \\(n\\) elementos viene dado por el **\\(n\\)-ésimo Número de Bell** \\(B\_n\\) (para \\(n=3\\), \\(B\_3 = 5\\); para \\(n=4\\), \\(B\_4 = 15\\)).

---

## 2. Cardinalidad de Conjuntos Finitos

> **Definición 3.5 (Cardinalidad):** 
> La **cardinalidad** de un conjunto finito \\(A\\), denotada por \\(|A|\\) o \\(\\#(A)\\), es el número exacto de elementos distintos que contiene.
> * \\(|\emptyset| = 0\\).
> * Si \\(A = \\{x\_1, x\_2, \dots, x\_n\\}\\) con \\(x\_i \neq x\_j\\) para todo \\(i \neq j\\), entonces \\(|A| = n\\).

### Propiedades Fundamentales del Cardinal:
1. Si \\(A \subseteq B\\), entonces \\(|A| \le |B|\\).
2. Si \\(A \subseteq B\\), entonces \\(|B \setminus A| = |B| - |A|\\).
3. Si \\(A \cap B = \emptyset\\) (conjuntos disjuntos), entonces:

\\[
|A \cup B| = |A| + |B|
\\]

---

## 3. El Principio de Inclusión-Exclusión (P.I.E.)

Cuando dos o más conjuntos no son disjuntos, sumar sus cardinalidades individuales contaría los elementos compartidos más de una vez. El **Principio de Inclusión-Exclusión** corrige este exceso de manera alternante.

### A. Para Dos Conjuntos:
> **Teorema 3.3 (P.I.E. para 2 Conjuntos):** 
> Para cualesquiera conjuntos finitos \\(A\\) y \\(B\\):
>
> \\[
> |A \cup B| = |A| + |B| - |A \cap B|
> \\]

*Demostración:* 
Podemos descomponer \\(A \cup B\\) en tres bloques disjuntos: \\(A \setminus B\\), \\(B \setminus A\\) y \\(A \cap B\\). 
Entonces:

\\[
|A \cup B| = |A \setminus B| + |B \setminus A| + |A \cap B|
\\]

Por otra parte, \\(|A| = |A \setminus B| + |A \cap B|\\) y \\(|B| = |B \setminus A| + |A \cap B|\\). 
Sumando ambas ecuaciones:

\\[
|A| + |B| = |A \setminus B| + |B \setminus A| + 2|A \cap B| = |A \cup B| + |A \cap B|
\\]

Restando \\(|A \cap B|\\) en ambos miembros se obtiene la fórmula. \\(\blacksquare\\)

### B. Para Tres Conjuntos:
> **Teorema 3.4 (P.I.E. para 3 Conjuntos):** 
> Para cualesquiera conjuntos finitos \\(A, B, C\\):
>
> \\[
> |A \cup B \cup C| = |A| + |B| + |C| - |A \cap B| - |A \cap C| - |B \cap C| + |A \cap B \cap C|
> \\]

### C. Forma General para n Conjuntos
> **Teorema 3.5 (P.I.E. General):** 
> Para una familia finita \\(A\_1, A\_2, \dots, A\_n\\):
>
> \\[
> \left|\bigcup\_{i=1}^n A\_i\right| = \sum\_{i=1}^n |A\_i| - \sum\_{1 \le i < j \le n} |A\_i \cap A\_j| + \sum\_{1 \le i < j < k \le n} |A\_i \cap A\_j \cap A\_k| - \dots + (-1)^{n-1} |A\_1 \cap \dots \cap A\_n|
> \\]

---

## 4. Ejemplo de Aplicación en Conteo

> **Problema:** 
> En una muestra de 100 estudiantes de la Licenciatura en Matemáticas de la UAN:
> * 60 cursan Álgebra Lineal (\\(A\\)).
> * 50 cursan Cálculo Diferencial (\\(B\\)).
> * 40 cursan Lógica y Conjuntos (\\(C\\)).
> * 30 cursan Álgebra y Cálculo (\\(A \cap B\\)).
> * 25 cursan Álgebra y Lógica (\\(A \cap C\\)).
> * 20 cursan Cálculo y Lógica (\\(B \cap C\\)).
> * 10 cursan las tres asignaturas simultáneamente (\\(A \cap B \cap C\\)).
> 
> ¿Cuántos estudiantes cursan **al menos una** de estas tres materias?

*Solución:* 
Aplicando el Teorema 3.4:

\\[
|A \cup B \cup C| = (60 + 50 + 40) - (30 + 25 + 20) + 10 = 150 - 75 + 10 = 85
\\]

Por tanto, 85 estudiantes cursan al menos una materia, y \\(100 - 85 = 15\\) no cursan ninguna de las tres.

La Figura 3.2 reparte a los 100 estudiantes en las siete regiones del diagrama, empezando por el centro: 10 cursan las tres materias; 20, 15 y 10 cursan exactamente dos; 15, 10 y 5 solo una. La suma de las siete regiones es 85, como da el teorema 3.4, y quedan 15 fuera de los tres círculos. Contar región por región explica los signos de la fórmula: al sumar \\(|A| + |B| + |C|\\), la región central se cuenta tres veces; al restar las tres intersecciones dobles se descuenta tres veces, y el último término la recupera.

<figure class="figura">
<svg viewBox="0 0 440 320" width="420" role="img" aria-labelledby="f32t f32d" xmlns="http://www.w3.org/2000/svg" style="color: var(--fg); font-family: inherit; max-width: 100%; height: auto;"><title id="f32t">Las siete regiones de tres conjuntos con los datos del ejemplo</title><desc id="f32d">Tres círculos A, B y C que se cortan dentro de un rectángulo de 100 estudiantes. Solo A: 15. Solo B: 10. Solo C: 5. A y B sin C: 20. A y C sin B: 15. B y C sin A: 10. Las tres: 10. Fuera de los tres: 15.</desc><rect x="8" y="8" width="424" height="304" rx="8" fill="none" stroke="currentColor" stroke-opacity="0.55" stroke-width="1.5"/><text x="22" y="32" font-size="15" fill="currentColor">U (100)</text><g fill="#3b82f6" fill-opacity="0.16" stroke="currentColor" stroke-width="1.6"><circle cx="170" cy="130" r="85"/><circle cx="270" cy="130" r="85"/><circle cx="220" cy="215" r="85"/></g><g fill="currentColor" font-size="17" font-weight="bold"><text x="92" y="62">A</text><text x="335" y="62">B</text><text x="300" y="296">C</text></g><g fill="currentColor" font-size="16" text-anchor="middle"><text x="125" y="125">15</text><text x="315" y="125">10</text><text x="220" y="275">5</text><text x="220" y="95">20</text><text x="160" y="198">15</text><text x="280" y="198">10</text><text x="220" y="165" font-weight="bold">10</text><text x="395" y="290">15</text></g></svg>
<figcaption><strong>Figura 3.2.</strong> Diagrama de Venn de tres conjuntos con el número de estudiantes de cada región en el ejemplo de esta sección.</figcaption>
</figure>