# 4.5 Funciones, Composición, Inversa y Cardinalidad de Cantor

Las **funciones** constituyen el tipo especial de relación matemática más utilizado en todas las disciplinas científicas, representando procesos deterministas de transformación, correspondencia y modelación.

---

## 1. Definición Conjuntista Formal de Función

> **Definición 4.4 (Función o Aplicación):** 
> Sean \\(A\\) y \\(B\\) dos conjuntos. Una **función** \\(f\\) de \\(A\\) en \\(B\\), denotada por \\(f: A \to B\\), es una relación binaria \\(f \subseteq A \times B\\) que satisface dos condiciones de existencia y unicidad:
> 1. **Totalidad (Existencia):** Todo elemento del conjunto de partida \\(A\\) tiene asignada una imagen en \\(B\\):
>
> \\[
> (\forall x \in A)(\exists y \in B) \\, [(x, y) \in f]
> \\]
>
> 2. **Unicidad:** A cada elemento \\(x \in A\\) le corresponde **a lo sumo un único** elemento \\(y \in B\\):
>
> \\[
> (\forall x \in A)(\forall y\_1, y\_2 \in B) \\, [(x, y\_1) \in f \land (x, y\_2) \in f \implies y\_1 = y\_2]
> \\]
>
> Cuando \\((x, y) \in f\\), escribimos la notación funcional habitual: \\(y = f(x)\\).

* **Dominio:** \\(\text{Dom}(f) = A\\).
* **Codominio:** \\(B\\).
* **Imagen o Recorrido (Rango):** \\(\text{Im}(f) = f(A) = \\{f(x) \in B \mid x \in A\\} \subseteq B\\).

---

## 2. Clasificación de Funciones: Inyectividad, Sobreyectividad y Biyectividad

### A. Función Inyectiva (Uno a Uno, 1-1)
Una función \\(f: A \to B\\) es **inyectiva** si elementos distintos del dominio tienen imágenes distintas en el codominio:

\\[
(\forall x\_1, x\_2 \in A) \\, [x\_1 \neq x\_2 \implies f(x\_1) \neq f(x\_2)]
\\]

> **Criterio Operativo de Demostración (por Contraposición):** 
> Para demostrar que \\(f\\) es inyectiva, se asume que \\(f(x\_1) = f(x\_2)\\) y se demuestra algebraicamente que \\(x\_1 = x\_2\\):
>
> \\[
> f(x\_1) = f(x\_2) \implies x\_1 = x\_2
> \\]

### B. Función Sobreyectiva (Sobre o Suprayectiva)
Una función \\(f: A \to B\\) es **sobreyectiva** si todo elemento del codominio \\(B\\) es imagen de al menos un elemento del dominio \\(A\\):

\\[
(\forall y \in B)(\exists x \in A) \\, [f(x) = y] \qquad \text{o equivalentemente} \qquad \text{Im}(f) = B
\\]

### C. Función Biyectiva (Correspondencia Biunívoca)
Una función \\(f: A \to B\\) es **biyectiva** si y sólo si es **simultáneamente inyectiva y sobreyectiva**.

La Figura 4.2 compara las tres propiedades con diagramas de flechas. En una función sale exactamente una flecha de cada elemento de \\(A\\). Es inyectiva si a ningún elemento de \\(B\\) llegan dos flechas, y sobreyectiva si a todos llega al menos una (los puntos vacíos no reciben ninguna). El último diagrama no es función por dos razones: de 1 salen dos flechas y de 3 ninguna.

<figure class="figura">
<svg viewBox="0 0 720 255" width="700" role="img" aria-labelledby="f42t f42d" xmlns="http://www.w3.org/2000/svg" style="color: var(--fg); font-family: inherit; max-width: 100%; height: auto;"><title id="f42t">Diagramas de flechas de cuatro relaciones de A en B</title><desc id="f42d">Primero, inyectiva y no sobreyectiva: 1, 2 y 3 van a a, b y c; d queda sin flecha. Segundo, sobreyectiva y no inyectiva: 1 y 2 van a a, 3 a b y 4 a c. Tercero, biyectiva: 1, 2 y 3 van a a, b y c. Cuarto, no es función: de 1 salen flechas a a y a b, 2 va a c y de 3 no sale ninguna.</desc><defs><marker id="f42a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor"/></marker></defs><text x="85" y="22" text-anchor="middle" font-size="14" fill="currentColor">Inyectiva, no sobre</text><ellipse cx="35" cy="145" rx="28" ry="80" fill="none" stroke="currentColor" stroke-opacity="0.55"/><ellipse cx="135" cy="145" rx="28" ry="80" fill="none" stroke="currentColor" stroke-opacity="0.55"/><text x="35" y="245" text-anchor="middle" font-size="14" fill="currentColor">A</text><text x="135" y="245" text-anchor="middle" font-size="14" fill="currentColor">B</text><line x1="45" y1="113" x2="124" y2="97" stroke="currentColor" stroke-width="1.4" marker-end="url(#f42a)"/><line x1="45" y1="145" x2="124" y2="129" stroke="currentColor" stroke-width="1.4" marker-end="url(#f42a)"/><line x1="45" y1="177" x2="124" y2="161" stroke="currentColor" stroke-width="1.4" marker-end="url(#f42a)"/><circle cx="35" cy="113" r="4.5" fill="currentColor"/><text x="22" y="118" text-anchor="end" font-size="13" fill="currentColor">1</text><circle cx="35" cy="145" r="4.5" fill="currentColor"/><text x="22" y="150" text-anchor="end" font-size="13" fill="currentColor">2</text><circle cx="35" cy="177" r="4.5" fill="currentColor"/><text x="22" y="182" text-anchor="end" font-size="13" fill="currentColor">3</text><circle cx="135" cy="97" r="4.5" fill="currentColor"/><text x="148" y="102" font-size="13" fill="currentColor">a</text><circle cx="135" cy="129" r="4.5" fill="currentColor"/><text x="148" y="134" font-size="13" fill="currentColor">b</text><circle cx="135" cy="161" r="4.5" fill="currentColor"/><text x="148" y="166" font-size="13" fill="currentColor">c</text><circle cx="135" cy="193" r="4.5" fill="none" stroke="currentColor" stroke-width="1.4"/><text x="148" y="198" font-size="13" fill="currentColor">d</text><text x="265" y="22" text-anchor="middle" font-size="14" fill="currentColor">Sobre, no inyectiva</text><ellipse cx="215" cy="145" rx="28" ry="80" fill="none" stroke="currentColor" stroke-opacity="0.55"/><ellipse cx="315" cy="145" rx="28" ry="80" fill="none" stroke="currentColor" stroke-opacity="0.55"/><text x="215" y="245" text-anchor="middle" font-size="14" fill="currentColor">A</text><text x="315" y="245" text-anchor="middle" font-size="14" fill="currentColor">B</text><line x1="225" y1="97" x2="304" y2="113" stroke="currentColor" stroke-width="1.4" marker-end="url(#f42a)"/><line x1="225" y1="129" x2="304" y2="113" stroke="currentColor" stroke-width="1.4" marker-end="url(#f42a)"/><line x1="225" y1="161" x2="304" y2="145" stroke="currentColor" stroke-width="1.4" marker-end="url(#f42a)"/><line x1="225" y1="193" x2="304" y2="177" stroke="currentColor" stroke-width="1.4" marker-end="url(#f42a)"/><circle cx="215" cy="97" r="4.5" fill="currentColor"/><text x="202" y="102" text-anchor="end" font-size="13" fill="currentColor">1</text><circle cx="215" cy="129" r="4.5" fill="currentColor"/><text x="202" y="134" text-anchor="end" font-size="13" fill="currentColor">2</text><circle cx="215" cy="161" r="4.5" fill="currentColor"/><text x="202" y="166" text-anchor="end" font-size="13" fill="currentColor">3</text><circle cx="215" cy="193" r="4.5" fill="currentColor"/><text x="202" y="198" text-anchor="end" font-size="13" fill="currentColor">4</text><circle cx="315" cy="113" r="4.5" fill="currentColor"/><text x="328" y="118" font-size="13" fill="currentColor">a</text><circle cx="315" cy="145" r="4.5" fill="currentColor"/><text x="328" y="150" font-size="13" fill="currentColor">b</text><circle cx="315" cy="177" r="4.5" fill="currentColor"/><text x="328" y="182" font-size="13" fill="currentColor">c</text><text x="445" y="22" text-anchor="middle" font-size="14" fill="currentColor">Biyectiva</text><ellipse cx="395" cy="145" rx="28" ry="80" fill="none" stroke="currentColor" stroke-opacity="0.55"/><ellipse cx="495" cy="145" rx="28" ry="80" fill="none" stroke="currentColor" stroke-opacity="0.55"/><text x="395" y="245" text-anchor="middle" font-size="14" fill="currentColor">A</text><text x="495" y="245" text-anchor="middle" font-size="14" fill="currentColor">B</text><line x1="405" y1="113" x2="484" y2="113" stroke="currentColor" stroke-width="1.4" marker-end="url(#f42a)"/><line x1="405" y1="145" x2="484" y2="145" stroke="currentColor" stroke-width="1.4" marker-end="url(#f42a)"/><line x1="405" y1="177" x2="484" y2="177" stroke="currentColor" stroke-width="1.4" marker-end="url(#f42a)"/><circle cx="395" cy="113" r="4.5" fill="currentColor"/><text x="382" y="118" text-anchor="end" font-size="13" fill="currentColor">1</text><circle cx="395" cy="145" r="4.5" fill="currentColor"/><text x="382" y="150" text-anchor="end" font-size="13" fill="currentColor">2</text><circle cx="395" cy="177" r="4.5" fill="currentColor"/><text x="382" y="182" text-anchor="end" font-size="13" fill="currentColor">3</text><circle cx="495" cy="113" r="4.5" fill="currentColor"/><text x="508" y="118" font-size="13" fill="currentColor">a</text><circle cx="495" cy="145" r="4.5" fill="currentColor"/><text x="508" y="150" font-size="13" fill="currentColor">b</text><circle cx="495" cy="177" r="4.5" fill="currentColor"/><text x="508" y="182" font-size="13" fill="currentColor">c</text><text x="625" y="22" text-anchor="middle" font-size="14" fill="currentColor">No es función</text><ellipse cx="575" cy="145" rx="28" ry="80" fill="none" stroke="currentColor" stroke-opacity="0.55"/><ellipse cx="675" cy="145" rx="28" ry="80" fill="none" stroke="currentColor" stroke-opacity="0.55"/><text x="575" y="245" text-anchor="middle" font-size="14" fill="currentColor">A</text><text x="675" y="245" text-anchor="middle" font-size="14" fill="currentColor">B</text><line x1="585" y1="113" x2="664" y2="113" stroke="currentColor" stroke-width="1.4" marker-end="url(#f42a)"/><line x1="585" y1="113" x2="664" y2="145" stroke="currentColor" stroke-width="1.4" marker-end="url(#f42a)"/><line x1="585" y1="145" x2="664" y2="177" stroke="currentColor" stroke-width="1.4" marker-end="url(#f42a)"/><circle cx="575" cy="113" r="4.5" fill="currentColor"/><text x="562" y="118" text-anchor="end" font-size="13" fill="currentColor">1</text><circle cx="575" cy="145" r="4.5" fill="currentColor"/><text x="562" y="150" text-anchor="end" font-size="13" fill="currentColor">2</text><circle cx="575" cy="177" r="4.5" fill="currentColor"/><text x="562" y="182" text-anchor="end" font-size="13" fill="currentColor">3</text><circle cx="675" cy="113" r="4.5" fill="currentColor"/><text x="688" y="118" font-size="13" fill="currentColor">a</text><circle cx="675" cy="145" r="4.5" fill="currentColor"/><text x="688" y="150" font-size="13" fill="currentColor">b</text><circle cx="675" cy="177" r="4.5" fill="currentColor"/><text x="688" y="182" font-size="13" fill="currentColor">c</text></svg>
<figcaption><strong>Figura 4.2.</strong> Diagramas de flechas de relaciones de \(A\) en \(B\). Los puntos vacíos de \(B\) no son imagen de ningún elemento.</figcaption>
</figure>

---

## 3. Composición de Funciones y Función Inversa

### A. Composición de Funciones (g ∘ f)
Dadas \\(f: A \to B\\) y \\(g: B \to C\\), la **función compuesta** \\(g \circ f: A \to C\\) se define por:

\\[
(g \circ f)(x) = g(f(x)) \quad \text{para todo } x \in A
\\]

* **Propiedades:**
 * Es asociativa: \\(h \circ (g \circ f) = (h \circ g) \circ f\\).
 * **No es conmutativa:** en general, \\(g \circ f \neq f \circ g\\).
 * Si \\(f\\) y \\(g\\) son inyectivas, \\(g \circ f\\) es inyectiva.
 * Si \\(f\\) y \\(g\\) son sobreyectivas, \\(g \circ f\\) es sobreyectiva.
 * Si \\(f\\) y \\(g\\) son biyectivas, \\(g \circ f\\) es biyectiva.

### B. La Función Inversa (f⁻¹)
> **Teorema 4.10 (Existencia de la Función Inversa):** 
> Una función \\(f: A \to B\\) admite función inversa \\(f^{-1}: B \to A\\) si y sólo si \\(f\\) es **Biyectiva**. 
> En tal caso, \\(f^{-1}\\) satisface:
>
> \\[
> f^{-1} \circ f = \text{id}\_A \qquad \text{y} \qquad f \circ f^{-1} = \text{id}\_B
> \\]
>
> Además, para la composición de biyecciones: \\((g \circ f)^{-1} = f^{-1} \circ g^{-1}\\).

---

## 4. Cardinalidad Infinita y la Teoría de Georg Cantor

El concepto de biyección permitió a **Georg Cantor (1874)** extender el concepto de tamaño o cardinalidad a conjuntos infinitos:

> **Definición 4.5 (Equinumerosidad o Coordinabilidad):** 
> Dos conjuntos \\(A\\) y \\(B\\) tienen la **misma cardinalidad** (denotado \\(|A| = |B|\\) o \\(A \approx B\\)) si y sólo si **existe una función biyectiva \\(f: A \to B\\)**.

### A. Conjuntos Numerables (ℵ₀, Álef Cero)
Un conjunto \\(A\\) es **infinito numerable** si tiene la misma cardinalidad que el conjunto de los números naturales: \\(|A| = |\mathbb{N}| = \aleph\_0\\).
* \\(\mathbb{N}\\) es numerable.
* El conjunto de los enteros pares positivos \\(2\mathbb{N}\\) es numerable (biyección \\(f(n) = 2n\\), Paradoja del Hotel de Hilbert).
* \\(\mathbb{Z}\\) es numerable (biyección alternante: \\(0, 1, -1, 2, -2, 3, -3, \dots\\)).
* \\(\mathbb{Q}\\) (los números racionales) es **numerable** (por ejemplo, mediante el recorrido diagonal en zigzag de la cuadrícula \\(\mathbb{N} \times \mathbb{N}\\), una presentación posterior a la prueba original de Cantor de 1874).

### B. Conjuntos No Numerables y el Argumento Diagonal de Cantor
> **Teorema 4.11 (No Numerabilidad de los Reales):** 
> El conjunto de los números reales \\(\mathbb{R}\\) (y el intervalo \\((0, 1)\\)) **NO es numerable**. Su cardinalidad se denota por \\(\mathfrak{c} = 2^{\aleph\_0}\\) (la potencia del continuo). 
>
> \\[
> |\mathbb{N}| < |\mathbb{R}| \qquad (\aleph\_0 < \mathfrak{c})
> \\]

*Idea de la Demostración Diagonal de Cantor:* 
Si \\((0, 1)\\) fuera numerable, podríamos listar todos sus números reales en una sucesión infinita en desarrollo decimal:

\\[
r\_1 = 0.d\_{11}d\_{12}d\_{13}\dots
\\]

\\[
r\_2 = 0.d\_{21}d\_{22}d\_{23}\dots
\\]

\\[
r\_3 = 0.d\_{31}d\_{32}d\_{33}\dots
\\]

Cantor construye un nuevo número real \\(x = 0.c\_1 c\_2 c\_3 \dots \in (0, 1)\\) eligiendo cada dígito \\(c\_k \in \\{1, \dots, 8\\}\\) con \\(c\_k \neq d\_{kk}\\) (alterando la diagonal; por ejemplo, \\(c\_k = 5\\) si \\(d\_{kk} \neq 5\\) y \\(c\_k = 4\\) si \\(d\_{kk} = 5\\)), donde cada \\(r\_n\\) se escribe con su desarrollo decimal que no termina en infinitos nueves. Evitar los dígitos 0 y 9 garantiza que \\(x\\) tenga un único desarrollo decimal, de modo que diferir en un dígito implica ser un número distinto (recuérdese que \\(0.4999\ldots = 0.5\\)). Este número \\(x\\) difiere de \\(r\_1\\) en el primer decimal, de \\(r\_2\\) en el segundo decimal, y en general \\(x \neq r\_n\\) para todo \\(n\\). Por tanto, la lista nunca puede ser completa, lo que prueba que \\(\mathbb{R}\\) es **no numerable**.

La Figura 4.3 aplica la construcción a los primeros cinco renglones de una lista hipotética. La regla del texto cambia cada dígito de la diagonal: el 5 de \\(r\_1\\) se vuelve 4, el 1 de \\(r\_2\\) se vuelve 5, y así. El número \\(x\\) que resulta no puede ser ningún \\(r\_k\\), porque difiere de él en el \\(k\\)-ésimo dígito.

<figure class="figura">
<svg viewBox="0 0 320 310" width="320" role="img" aria-labelledby="f43t f43d" xmlns="http://www.w3.org/2000/svg" style="color: var(--fg); font-family: inherit; max-width: 100%; height: auto;"><title id="f43t">El argumento diagonal de Cantor</title><desc id="f43d">Cinco renglones de una supuesta lista de los reales de (0, 1): r1 = 0.51051…, r2 = 0.41415…, r3 = 0.92653…, r4 = 0.71852…, r5 = 0.33333…. Los dígitos de la diagonal, 5, 1, 6, 5 y 3, están resaltados. Abajo, el número construido x = 0.45545…, cuyo k-ésimo dígito difiere del k-ésimo dígito de r_k.</desc><text x="20" y="58" font-size="15" fill="currentColor">r₁ = 0.</text><rect x="87" y="38" width="26" height="28" rx="5" fill="#3b82f6" fill-opacity="0.35"/><text x="100" y="58" text-anchor="middle" font-size="16" fill="currentColor">5</text><text x="132" y="58" text-anchor="middle" font-size="16" fill="currentColor">1</text><text x="164" y="58" text-anchor="middle" font-size="16" fill="currentColor">0</text><text x="196" y="58" text-anchor="middle" font-size="16" fill="currentColor">5</text><text x="228" y="58" text-anchor="middle" font-size="16" fill="currentColor">1</text><text x="260" y="58" font-size="15" fill="currentColor">…</text><text x="20" y="92" font-size="15" fill="currentColor">r₂ = 0.</text><text x="100" y="92" text-anchor="middle" font-size="16" fill="currentColor">4</text><rect x="119" y="72" width="26" height="28" rx="5" fill="#3b82f6" fill-opacity="0.35"/><text x="132" y="92" text-anchor="middle" font-size="16" fill="currentColor">1</text><text x="164" y="92" text-anchor="middle" font-size="16" fill="currentColor">4</text><text x="196" y="92" text-anchor="middle" font-size="16" fill="currentColor">1</text><text x="228" y="92" text-anchor="middle" font-size="16" fill="currentColor">5</text><text x="260" y="92" font-size="15" fill="currentColor">…</text><text x="20" y="126" font-size="15" fill="currentColor">r₃ = 0.</text><text x="100" y="126" text-anchor="middle" font-size="16" fill="currentColor">9</text><text x="132" y="126" text-anchor="middle" font-size="16" fill="currentColor">2</text><rect x="151" y="106" width="26" height="28" rx="5" fill="#3b82f6" fill-opacity="0.35"/><text x="164" y="126" text-anchor="middle" font-size="16" fill="currentColor">6</text><text x="196" y="126" text-anchor="middle" font-size="16" fill="currentColor">5</text><text x="228" y="126" text-anchor="middle" font-size="16" fill="currentColor">3</text><text x="260" y="126" font-size="15" fill="currentColor">…</text><text x="20" y="160" font-size="15" fill="currentColor">r₄ = 0.</text><text x="100" y="160" text-anchor="middle" font-size="16" fill="currentColor">7</text><text x="132" y="160" text-anchor="middle" font-size="16" fill="currentColor">1</text><text x="164" y="160" text-anchor="middle" font-size="16" fill="currentColor">8</text><rect x="183" y="140" width="26" height="28" rx="5" fill="#3b82f6" fill-opacity="0.35"/><text x="196" y="160" text-anchor="middle" font-size="16" fill="currentColor">5</text><text x="228" y="160" text-anchor="middle" font-size="16" fill="currentColor">2</text><text x="260" y="160" font-size="15" fill="currentColor">…</text><text x="20" y="194" font-size="15" fill="currentColor">r₅ = 0.</text><text x="100" y="194" text-anchor="middle" font-size="16" fill="currentColor">3</text><text x="132" y="194" text-anchor="middle" font-size="16" fill="currentColor">3</text><text x="164" y="194" text-anchor="middle" font-size="16" fill="currentColor">3</text><text x="196" y="194" text-anchor="middle" font-size="16" fill="currentColor">3</text><rect x="215" y="174" width="26" height="28" rx="5" fill="#3b82f6" fill-opacity="0.35"/><text x="228" y="194" text-anchor="middle" font-size="16" fill="currentColor">3</text><text x="260" y="194" font-size="15" fill="currentColor">…</text><text x="20" y="246" font-size="15" fill="currentColor">⋮</text><line x1="14" y1="262" x2="300" y2="262" stroke="currentColor" stroke-opacity="0.5"/><text x="20" y="292" font-size="15" fill="currentColor" font-weight="bold">x = 0.</text><rect x="87" y="272" width="26" height="28" rx="5" fill="none" stroke="currentColor" stroke-width="1.4"/><text x="100" y="292" text-anchor="middle" font-size="16" fill="currentColor" font-weight="bold">4</text><rect x="119" y="272" width="26" height="28" rx="5" fill="none" stroke="currentColor" stroke-width="1.4"/><text x="132" y="292" text-anchor="middle" font-size="16" fill="currentColor" font-weight="bold">5</text><rect x="151" y="272" width="26" height="28" rx="5" fill="none" stroke="currentColor" stroke-width="1.4"/><text x="164" y="292" text-anchor="middle" font-size="16" fill="currentColor" font-weight="bold">5</text><rect x="183" y="272" width="26" height="28" rx="5" fill="none" stroke="currentColor" stroke-width="1.4"/><text x="196" y="292" text-anchor="middle" font-size="16" fill="currentColor" font-weight="bold">4</text><rect x="215" y="272" width="26" height="28" rx="5" fill="none" stroke="currentColor" stroke-width="1.4"/><text x="228" y="292" text-anchor="middle" font-size="16" fill="currentColor" font-weight="bold">5</text><text x="260" y="292" font-size="15" fill="currentColor">…</text></svg>
<figcaption><strong>Figura 4.3.</strong> El argumento diagonal. Los dígitos resaltados forman la diagonal; cada dígito de \(x = 0.45545\ldots\) se obtiene cambiando el dígito diagonal de su columna.</figcaption>
</figure>

### C. El Teorema de Cantor Generalizado
> **Teorema 4.12 (Teorema de Cantor):** 
> Para **cualquier** conjunto \\(A\\) (finito o infinito), la cardinalidad de su conjunto potencia es estrictamente mayor que la del propio conjunto:
>
> \\[
> |A| < |\mathcal{P}(A)|
> \\]
>
> Es decir, existe una inyección \\(A \to \mathcal{P}(A)\\) (\\(x \mapsto \\{x\\}\\)), pero **no existe ninguna función sobreyectiva** \\(f: A \to \mathcal{P}(A)\\).

*Consecuencia Filosófica y Matemática:* 
No existe un "infinito supremo". Existe una **jerarquía infinita de infinitos crecientes**:

\\[
|\mathbb{N}| < |\mathcal{P}(\mathbb{N})| < |\mathcal{P}(\mathcal{P}(\mathbb{N}))| < |\mathcal{P}(\mathcal{P}(\mathcal{P}(\mathbb{N})))| < \dots
\\]

lo que abrió las puertas al fascinante universo de los números transfinitos en la matemática moderna.