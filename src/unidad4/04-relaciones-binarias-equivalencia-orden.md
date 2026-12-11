# 4.4 Relaciones Binarias, Relaciones de Equivalencia y de Orden

Las **relaciones** constituyen la formalización conjuntista de los vínculos, asociaciones y jerarquías entre objetos matemáticos.

---

## 1. Definición Formal de Relación Binaria

> **Definición 4.1 (Relación Binaria):** 
> Sean \\(A\\) y \\(B\\) dos conjuntos. Una **relación binaria** \\(R\\) de \\(A\\) en \\(B\\) es cualquier subconjunto del producto cartesiano:
>
> \\[
> R \subseteq A \times B
> \\]
>
> Si \\(A = B\\), decimos que \\(R\\) es una **relación binaria sobre el conjunto \\(A\\)** (\\(R \subseteq A \times A\\)).
> 
> * Notación: Si \\((a, b) \in R\\), se escribe \\(a \\, R \\, b\\) ("\\(a\\) está relacionado con \\(b\\)").
> * Si \\((a, b) \notin R\\), se escribe \\(a \\, \cancel{R} \\, b\\).

### Conceptos Asociados:
* **Dominio:** \\(\text{Dom}(R) = \\{a \in A \mid (\exists b \in B) [(a, b) \in R]\\}\\).
* **Rango (o Imagen):** \\(\text{Ran}(R) = \\{b \in B \mid (\exists a \in A) [(a, b) \in R]\\}\\).
* **Relación Inversa:** \\(R^{-1} = \\{(b, a) \in B \times A \mid (a, b) \in R\\}\subseteq B \times A\\).

---

## 2. Propiedades de una Relación sobre un Conjunto A

Dada una relación \\(R \subseteq A \times A\\):

1. **Reflexiva:** Todo elemento está relacionado consigo mismo:

\\[
(\forall x \in A) \\, [x \\, R \\, x]
\\]

2. **Simétrica:** Si un elemento se relaciona con otro, el segundo se relaciona con el primero:

\\[
(\forall x, y \in A) \\, [x \\, R \\, y \implies y \\, R \\, x]
\\]

3. **Antisimétrica:** Si dos elementos se relacionan mutuamente en ambos sentidos, son necesariamente idénticos:

\\[
(\forall x, y \in A) \\, [x \\, R \\, y \land y \\, R \\, x \implies x = y]
\\]

4. **Transitiva:** Si \\(x\\) se relaciona con \\(y\\) y este con \\(z\\), entonces \\(x\\) se relaciona con \\(z\\):

\\[
(\forall x, y, z \in A) \\, [x \\, R \\, y \land y \\, R \\, z \implies x \\, R \\, z]
\\]

---

## 3. Relaciones de Equivalencia, Clases y Conjunto Cociente

> **Definición 4.2 (Relación de Equivalencia):** 
> Una relación binaria \\(R\\) (usualmente denotada por \\(\sim\\) o \\(\equiv\\)) sobre un conjunto \\(A\\) es una **relación de equivalencia** si y sólo si es **Reflexiva**, **Simétrica** y **Transitiva** (Propiedades RST).

### A. Clases de Equivalencia
Dada una relación de equivalencia \\(\sim\\) sobre \\(A\\) y un elemento \\(a \in A\\), la **clase de equivalencia** de \\(a\\), denotada por \\([a]\\) o \\(\overline{a}\\), es el conjunto de todos los elementos de \\(A\\) que están relacionados con \\(a\\):

\\[
[a] = \\{x \in A \mid x \sim a\\}
\\]

El elemento \\(a\\) se denomina un **representante** de la clase \\([a]\\).

### B. El Conjunto Cociente (A/∼)
Es el conjunto cuyos elementos son todas las clases de equivalencia inducidas sobre \\(A\\):

\\[
A/\sim = \\{[a] \mid a \in A\\}
\\]

> **Teorema 4.9 (Teorema Fundamental de las Relaciones de Equivalencia):** 
> Sea \\(\sim\\) una relación de equivalencia sobre un conjunto no vacío \\(A\\). Entonces:
> 1. Para todo \\(a \in A\\), \\(a \in [a]\\) (luego ninguna clase es vacía).
> 2. \\(a \sim b \iff [a] = [b]\\).
> 3. \\(a \not\sim b \iff [a] \cap [b] = \emptyset\\).
> 4. El conjunto cociente \\(A/\sim\\) constituye una **partición de \\(A\\)**.
> 
> *Recíprocamente*, toda partición \\(\mathcal{P}\\) de \\(A\\) define de manera única una relación de equivalencia sobre \\(A\\) mediante: \\(x \sim y \iff x \text{ e } y \text{ pertenecen al mismo bloque de } \mathcal{P}\\).

### Ejemplo Clásico: Congruencia Módulo n en ℤ
Para un entero fijo \\(n \ge 2\\), definimos sobre \\(\mathbb{Z}\\):

\\[
a \equiv b \pmod{n} \iff n \mid (a - b)
\\]

Esta relación es de equivalencia y particiona a \\(\mathbb{Z}\\) en exactamente \\(n\\) clases disjuntas:

\\[
\mathbb{Z}/n\mathbb{Z} = \\{[0], [1], [2], \dots, [n-1]\\}
\\]

lo que da origen a la **Aritmética Modular** y al anillo de clases residuales \\(\mathbb{Z}\_n\\).

---

## 4. Relaciones de Orden (Posets y Diagramas de Hasse)

> **Definición 4.3 (Orden Parcial):** 
> Una relación binaria \\(R\\) (denotada por \\(\le\\) o \\(\preceq\\)) sobre \\(A\\) es un **orden parcial** si es **Reflexiva**, **Antisimétrica** y **Transitiva**. 
> El par \\((A, \le)\\) se denomina **conjunto parcialmente ordenado** (o *poset*, del inglés *partially ordered set*).

* **Orden Total (o Lineal):** Si además todo par de elementos es comparable:

\\[
(\forall x, y \in A) \\, [x \le y \lor y \le x]
\\]

* **Diagrama de Hasse:** Es la representación gráfica minimal de un poset finito, donde se disponen los elementos en niveles verticales y se dibujan aristas orientadas hacia arriba sólo para las relaciones de **cobertura directa**, suprimiendo los lazos reflexivos y las aristas transitivas redundantes.

La Figura 4.1 muestra dos diagramas de Hasse para la relación de divisibilidad. El de los divisores de 30 tiene la misma forma que el de \\(\mathcal{P}(\\{1, 2, 3\\})\\) de la sección 3.2: cada divisor de \\(30 = 2 \cdot 3 \cdot 5\\) corresponde al conjunto de primos que lo dividen. El de la derecha muestra que un orden parcial puede tener varios elementos minimales sin tener mínimo: 2 y 3 son minimales, ninguno divide al otro, y 9 y 12 son maximales.

<figure class="figura">
<svg viewBox="0 0 720 300" width="680" role="img" aria-labelledby="f41t f41d" xmlns="http://www.w3.org/2000/svg" style="color: var(--fg); font-family: inherit; max-width: 100%; height: auto;"><title id="f41t">Dos diagramas de Hasse para la divisibilidad</title><desc id="f41d">Izquierda: divisores de 30. Abajo 1; luego 2, 3 y 5; luego 6, 10 y 15; arriba 30; las aristas forman un cubo. Derecha: el conjunto {2, 3, 4, 6, 9, 12}. Abajo 2 y 3, resaltados como minimales; en medio 4, 6 y 9; arriba 12. Aristas de 2 a 4 y a 6, de 3 a 6 y a 9, y de 4 y 6 a 12. El 9 y el 12 están resaltados como maximales.</desc><line x1="130" y1="250" x2="50" y2="175" stroke="currentColor" stroke-width="1.4"/><line x1="130" y1="250" x2="130" y2="175" stroke="currentColor" stroke-width="1.4"/><line x1="130" y1="250" x2="210" y2="175" stroke="currentColor" stroke-width="1.4"/><line x1="50" y1="175" x2="50" y2="100" stroke="currentColor" stroke-width="1.4"/><line x1="50" y1="175" x2="130" y2="100" stroke="currentColor" stroke-width="1.4"/><line x1="130" y1="175" x2="50" y2="100" stroke="currentColor" stroke-width="1.4"/><line x1="130" y1="175" x2="210" y2="100" stroke="currentColor" stroke-width="1.4"/><line x1="210" y1="175" x2="130" y2="100" stroke="currentColor" stroke-width="1.4"/><line x1="210" y1="175" x2="210" y2="100" stroke="currentColor" stroke-width="1.4"/><line x1="50" y1="100" x2="130" y2="25" stroke="currentColor" stroke-width="1.4"/><line x1="130" y1="100" x2="130" y2="25" stroke="currentColor" stroke-width="1.4"/><line x1="210" y1="100" x2="130" y2="25" stroke="currentColor" stroke-width="1.4"/><rect x="113" y="236" width="34" height="28" rx="7" style="fill: var(--bg)" stroke="currentColor" stroke-width="1.4"/><text x="130" y="255" text-anchor="middle" font-size="15" fill="currentColor">1</text><rect x="33" y="161" width="34" height="28" rx="7" style="fill: var(--bg)" stroke="currentColor" stroke-width="1.4"/><text x="50" y="180" text-anchor="middle" font-size="15" fill="currentColor">2</text><rect x="113" y="161" width="34" height="28" rx="7" style="fill: var(--bg)" stroke="currentColor" stroke-width="1.4"/><text x="130" y="180" text-anchor="middle" font-size="15" fill="currentColor">3</text><rect x="193" y="161" width="34" height="28" rx="7" style="fill: var(--bg)" stroke="currentColor" stroke-width="1.4"/><text x="210" y="180" text-anchor="middle" font-size="15" fill="currentColor">5</text><rect x="33" y="86" width="34" height="28" rx="7" style="fill: var(--bg)" stroke="currentColor" stroke-width="1.4"/><text x="50" y="105" text-anchor="middle" font-size="15" fill="currentColor">6</text><rect x="111" y="86" width="38" height="28" rx="7" style="fill: var(--bg)" stroke="currentColor" stroke-width="1.4"/><text x="130" y="105" text-anchor="middle" font-size="15" fill="currentColor">10</text><rect x="191" y="86" width="38" height="28" rx="7" style="fill: var(--bg)" stroke="currentColor" stroke-width="1.4"/><text x="210" y="105" text-anchor="middle" font-size="15" fill="currentColor">15</text><rect x="111" y="11" width="38" height="28" rx="7" style="fill: var(--bg)" stroke="currentColor" stroke-width="1.4"/><text x="130" y="30" text-anchor="middle" font-size="15" fill="currentColor">30</text><line x1="470" y1="250" x2="420" y2="150" stroke="currentColor" stroke-width="1.4"/><line x1="470" y1="250" x2="540" y2="150" stroke="currentColor" stroke-width="1.4"/><line x1="610" y1="250" x2="540" y2="150" stroke="currentColor" stroke-width="1.4"/><line x1="610" y1="250" x2="660" y2="150" stroke="currentColor" stroke-width="1.4"/><line x1="420" y1="150" x2="480" y2="50" stroke="currentColor" stroke-width="1.4"/><line x1="540" y1="150" x2="480" y2="50" stroke="currentColor" stroke-width="1.4"/><rect x="453" y="236" width="34" height="28" rx="7" style="fill: var(--bg)"/><rect x="453" y="236" width="34" height="28" rx="7" fill="#3b82f6" fill-opacity="0.3" stroke="currentColor" stroke-width="1.4"/><text x="470" y="255" text-anchor="middle" font-size="15" fill="currentColor">2</text><rect x="593" y="236" width="34" height="28" rx="7" style="fill: var(--bg)"/><rect x="593" y="236" width="34" height="28" rx="7" fill="#3b82f6" fill-opacity="0.3" stroke="currentColor" stroke-width="1.4"/><text x="610" y="255" text-anchor="middle" font-size="15" fill="currentColor">3</text><rect x="403" y="136" width="34" height="28" rx="7" style="fill: var(--bg)" stroke="currentColor" stroke-width="1.4"/><text x="420" y="155" text-anchor="middle" font-size="15" fill="currentColor">4</text><rect x="523" y="136" width="34" height="28" rx="7" style="fill: var(--bg)" stroke="currentColor" stroke-width="1.4"/><text x="540" y="155" text-anchor="middle" font-size="15" fill="currentColor">6</text><rect x="643" y="136" width="34" height="28" rx="7" style="fill: var(--bg)"/><rect x="643" y="136" width="34" height="28" rx="7" fill="#3b82f6" fill-opacity="0.3" stroke="currentColor" stroke-width="1.4"/><text x="660" y="155" text-anchor="middle" font-size="15" fill="currentColor">9</text><rect x="461" y="36" width="38" height="28" rx="7" style="fill: var(--bg)"/><rect x="461" y="36" width="38" height="28" rx="7" fill="#3b82f6" fill-opacity="0.3" stroke="currentColor" stroke-width="1.4"/><text x="480" y="55" text-anchor="middle" font-size="15" fill="currentColor">12</text><text x="130" y="292" text-anchor="middle" font-size="14" fill="currentColor">Divisores de 30</text><text x="510" y="292" text-anchor="middle" font-size="14" fill="currentColor">{2, 3, 4, 6, 9, 12}</text></svg>
<figcaption><strong>Figura 4.1.</strong> Diagramas de Hasse de la divisibilidad. Izquierda: divisores de 30. Derecha: \(\{2, 3, 4, 6, 9, 12\}\), con sus elementos minimales y maximales resaltados.</figcaption>
</figure>