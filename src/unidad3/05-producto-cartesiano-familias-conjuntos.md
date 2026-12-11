# 3.5 Producto Cartesiano y Familias Indexadas de Conjuntos

El **producto cartesiano** es la operación que permite pasar de conjuntos de objetos individuales a conjuntos de pares, ternas y tuplas ordenadas, sirviendo como fundamento estructural de la geometría analítica, el álgebra lineal y la definición rigurosa de relaciones y funciones.

---

## 1. El Concepto de Par Ordenado y Definición de Kuratowski

A diferencia de un conjunto no ordenado de dos elementos \\(\\{a, b\\} = \\{b, a\\}\\), en un **par ordenado** \\((a, b)\\) el orden de los componentes es esencial:

\\[
(a, b) = (c, d) \iff (a = c \land b = d)
\\]

En la teoría axiomática de conjuntos de Zermelo-Fraenkel, para no introducir "par ordenado" como un concepto primitivo adicional, el matemático polaco **Kazimierz Kuratowski (1921)** formuló su célebre codificación conjuntista pura:

> **Definición 3.6 (Par Ordenado de Kuratowski):** 
> Dados dos objetos \\(a\\) y \\(b\\), el **par ordenado** \\((a, b)\\) se define como el conjunto:
>
> \\[
> (a, b) := \\{\\{a\\}, \\{a, b\\}\\}
> \\]

Esta ingeniosa definición distingue inequívocamente al primer componente \\(a\\) (el único elemento que pertenece a ambos conjuntos de la colección) del segundo componente \\(b\\).

---

## 2. El Producto Cartesiano de Dos Conjuntos

> **Definición 3.7 (Producto Cartesiano):** 
> Dados dos conjuntos \\(A\\) y \\(B\\), su **producto cartesiano** \\(A \times B\\) es el conjunto de todos los pares ordenados cuyo primer componente pertenece a \\(A\\) y cuyo segundo componente pertenece a \\(B\\):
>
> \\[
> A \times B = \\{(a, b) \mid a \in A \land b \in B\\}
> \\]

### Propiedades Fundamentales del Producto Cartesiano:
1. **No Conmutatividad:** En general, \\(A \times B \neq B \times A\\) (a menos que \\(A = B\\) o alguno sea vacío).
2. **Propiedad con el Vacío:** \\(A \times \emptyset = \emptyset \times B = \emptyset\\).
3. **Cardinalidad del Producto Finito:** 
 Si \\(A\\) y \\(B\\) son conjuntos finitos, entonces:

\\[
|A \times B| = |A| \cdot |B|
\\]

4. **Distributividad respecto a la Unión e Intersección:**

\\[
A \times (B \cup C) = (A \times B) \cup (A \times C)
\\]

\\[
A \times (B \cap C) = (A \times B) \cap (A \times C)
\\]

\\[
(A \cap B) \times (C \cap D) = (A \times C) \cap (B \times D)
\\]

La Figura 3.3 dibuja \\(A \times B\\) y \\(B \times A\\) para \\(A = \\{1, 2, 3\\}\\) y \\(B = \\{a, b\\}\\) como rejillas de puntos, con el primer componente en el eje horizontal. Las dos tienen \\(3 \cdot 2 = 6\\) elementos, como dice la propiedad 3, pero no son el mismo conjunto: \\((1, a) \in A \times B\\) y \\((1, a) \notin B \times A\\), que es la propiedad 1.

<figure class="figura">
<svg viewBox="0 0 560 255" width="540" role="img" aria-labelledby="f33t f33d" xmlns="http://www.w3.org/2000/svg" style="color: var(--fg); font-family: inherit; max-width: 100%; height: auto;"><title id="f33t">A por B y B por A con A = {1, 2, 3} y B = {a, b}</title><desc id="f33d">Izquierda: rejilla de seis puntos con 1, 2 y 3 en el eje horizontal y a, b en el vertical; los puntos son los pares (1, a) a (3, b). Derecha: rejilla de seis puntos con a, b en el eje horizontal y 1, 2, 3 en el vertical; los pares son (a, 1) a (b, 3).</desc><text x="110" y="20" text-anchor="middle" font-size="15" fill="currentColor">A × B</text><text x="20" y="205" text-anchor="middle" font-size="15" fill="currentColor">a</text><circle cx="70" cy="200" r="6" fill="#3b82f6"/><text x="70" y="188" text-anchor="middle" font-size="12" fill="currentColor">(1, a)</text><circle cx="125" cy="200" r="6" fill="#3b82f6"/><text x="125" y="188" text-anchor="middle" font-size="12" fill="currentColor">(2, a)</text><circle cx="180" cy="200" r="6" fill="#3b82f6"/><text x="180" y="188" text-anchor="middle" font-size="12" fill="currentColor">(3, a)</text><text x="20" y="155" text-anchor="middle" font-size="15" fill="currentColor">b</text><circle cx="70" cy="150" r="6" fill="#3b82f6"/><text x="70" y="138" text-anchor="middle" font-size="12" fill="currentColor">(1, b)</text><circle cx="125" cy="150" r="6" fill="#3b82f6"/><text x="125" y="138" text-anchor="middle" font-size="12" fill="currentColor">(2, b)</text><circle cx="180" cy="150" r="6" fill="#3b82f6"/><text x="180" y="138" text-anchor="middle" font-size="12" fill="currentColor">(3, b)</text><text x="70" y="240" text-anchor="middle" font-size="15" fill="currentColor">1</text><text x="125" y="240" text-anchor="middle" font-size="15" fill="currentColor">2</text><text x="180" y="240" text-anchor="middle" font-size="15" fill="currentColor">3</text><line x1="40" y1="225" x2="225" y2="225" stroke="currentColor" stroke-opacity="0.5"/><line x1="40" y1="225" x2="40" y2="125" stroke="currentColor" stroke-opacity="0.5"/><text x="420" y="20" text-anchor="middle" font-size="15" fill="currentColor">B × A</text><text x="330" y="205" text-anchor="middle" font-size="15" fill="currentColor">1</text><circle cx="380" cy="200" r="6" fill="#3b82f6"/><text x="380" y="188" text-anchor="middle" font-size="12" fill="currentColor">(a, 1)</text><circle cx="435" cy="200" r="6" fill="#3b82f6"/><text x="435" y="188" text-anchor="middle" font-size="12" fill="currentColor">(b, 1)</text><text x="330" y="155" text-anchor="middle" font-size="15" fill="currentColor">2</text><circle cx="380" cy="150" r="6" fill="#3b82f6"/><text x="380" y="138" text-anchor="middle" font-size="12" fill="currentColor">(a, 2)</text><circle cx="435" cy="150" r="6" fill="#3b82f6"/><text x="435" y="138" text-anchor="middle" font-size="12" fill="currentColor">(b, 2)</text><text x="330" y="105" text-anchor="middle" font-size="15" fill="currentColor">3</text><circle cx="380" cy="100" r="6" fill="#3b82f6"/><text x="380" y="88" text-anchor="middle" font-size="12" fill="currentColor">(a, 3)</text><circle cx="435" cy="100" r="6" fill="#3b82f6"/><text x="435" y="88" text-anchor="middle" font-size="12" fill="currentColor">(b, 3)</text><text x="380" y="240" text-anchor="middle" font-size="15" fill="currentColor">a</text><text x="435" y="240" text-anchor="middle" font-size="15" fill="currentColor">b</text><line x1="350" y1="225" x2="480" y2="225" stroke="currentColor" stroke-opacity="0.5"/><line x1="350" y1="225" x2="350" y2="75" stroke="currentColor" stroke-opacity="0.5"/></svg>
<figcaption><strong>Figura 3.3.</strong> Los productos \(A \times B\) y \(B \times A\) con \(A = \{1, 2, 3\}\) y \(B = \{a, b\}\).</figcaption>
</figure>

---

## 3. Generalización a n-Tuplas Ordenadas

El producto cartesiano se extiende a cualquier número finito \\(n\\) de conjuntos \\(A\_1, A\_2, \dots, A\_n\\):

\\[
A\_1 \times A\_2 \times \dots \times A\_n = \\{(a\_1, a\_2, \dots, a\_n) \mid a\_i \in A\_i \text{ para todo } i = 1, \dots, n\\}
\\]

Cuando todos los factores son idénticos a un conjunto \\(A\\), se escribe \\(A^n\\):
* \\(\mathbb{R}^2 = \mathbb{R} \times \mathbb{R}\\) (el plano euclidiano de puntos \\((x, y)\\)).
* \\(\mathbb{R}^3 = \mathbb{R} \times \mathbb{R} \times \mathbb{R}\\) (el espacio tridimensional de puntos \\((x, y, z)\\)).
* \\(\mathbb{R}^n\\) (el espacio vectorial \\(n\\)-dimensional de vectores columna/fila).

---

## 4. Familias Indexadas de Conjuntos y Operaciones Generalizadas

Frecuentemente en matemáticas avanzadas (análisis, topología) se trabaja no con dos o tres conjuntos, sino con colecciones infinitas de conjuntos indexadas por un conjunto de índices \\(I\\):

\\[
\mathcal{A} = \\{A\_i\\}\_{i \in I}
\\]

### A. Unión Generalizada
Reúne los elementos que pertenecen a **al menos uno** de los conjuntos de la familia:

\\[
\bigcup\_{i \in I} A\_i = \\{x \mid (\exists i \in I) (x \in A\_i)\\}
\\]

### B. Intersección Generalizada
Reúne los elementos que pertenecen **simultáneamente a todos** los conjuntos de la familia:

\\[
\bigcap\_{i \in I} A\_i = \\{x \mid (\forall i \in I) (x \in A\_i)\\}
\\]

### C. Leyes de De Morgan para Familias Arbitrarias:
> **Teorema 3.6 (De Morgan Generalizado):** 
> Para cualquier conjunto de índices \\(I\\) (finito o infinito):
>
> \\[
> \left( \bigcup\_{i \in I} A\_i \right)^c = \bigcap\_{i \in I} A\_i^c
> \\]
>
> \\[
> \left( \bigcap\_{i \in I} A\_i \right)^c = \bigcup\_{i \in I} A\_i^c
> \\]