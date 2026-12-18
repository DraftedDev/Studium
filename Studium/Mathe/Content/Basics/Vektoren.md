Eine gerichtete Strecke $\overrightarrow{AB}$ definiert eine Verschiebung $\vec{v}$, diese heißt "Vektor". Dabei ist $\overrightarrow{AB} = \overrightarrow{CD}$, falls Längen und Richtung gleich sind.
# Bezeichnungen
- $\vec{AB}$ "Repräsentant" von $\vec{v}$.
- $|\vec{v}|$ die Länge von $\vec{v}$ (oft auch $||\vec{v}||$).
- Speziell $\vec{v} = \overrightarrow{0V}$: Identifiziere $\vec{v}$ mit $V$.
  
  Für $V(v_{1}|\dots|v_{n})$ schreibe $\vec{v} = \begin{pmatrix}  v_{0} \\ \dots \\ v_{n} \end{pmatrix}$.
# Rechenregeln
## Nullvektor
$$
\vec{0} = \overrightarrow{00} = \begin{pmatrix}
0 \\ \dots \\ 0
\end{pmatrix} \\ \\
|\vec{0}| = 0
$$
## Addition
Auch "Aneinanderhängen".
$$
\vec{a} = \begin{pmatrix}
b_{1} \\ \dots \\ b_{n}
\end{pmatrix}; \vec{b} = \begin{pmatrix}
b_{1} \\ \dots \\ b_{n}
\end{pmatrix} \\ \\

\vec{a} + \vec{b} = \begin{pmatrix}
a_{1} + b_{1} \\ \dots \\ a_{n} + b_{n}
\end{pmatrix}
$$

**Mit:**
- *Kommutativ:* $\vec{a} + \vec{b} = \vec{b} + \vec{a}$
- *Neutrales Element:* $\vec{a} + \vec{0} = \vec{a}$
- *Inverses Element:* $\vec{a} + (- \vec{a}) = \vec{0}$
- *Assoziativ:* $(\vec{a} + \vec{b}) + \vec{c} = \vec{a} + (\vec{b} + \vec{c})$
## Skalar Multiplizieren
Auch "Strecken".
$$
\vec{a} = \begin{pmatrix}
a_{1} \\ \dots \\ a_{n}
\end{pmatrix}; \lambda \in R \implies \lambda \vec{a} = \begin{pmatrix}
\lambda a_{1} \\ \dots \\ \lambda a_{n}
\end{pmatrix}
$$
**Mit:**
- $\lambda \cdot (\mu \cdot \vec{a}) = (\lambda \cdot \mu) \cdot \vec{a}$
- *Distributiv:*
  $(\lambda + \mu) \cdot \vec{a} = \lambda \vec{a} + \mu \cdot \vec{a}$
  $\lambda (\vec{a} + \vec{b}) = \lambda \vec{a} + \lambda \vec{b}$
# Verbindung von 2 Punkten
*Spitze minus Fuß:* $\overrightarrow{AB} = \vec{b} - \vec{a}$
# Parallele Seiten
$\overrightarrow{AB} \parallel \overrightarrow{CD} \implies \overrightarrow{AB} = \lambda \overrightarrow{CD}, \lambda \in \mathbb{R}$
# Streckenmittelpunkt
$$
\vec{m} = \frac{1}{2} (\vec{a} - \vec{b})
$$
# Vierecke
- **Parallelogramm:** 2 Paare parallele Seiten.
- **Trapez:** 2 parallele Seiten.
- **Raute:** 4 gleich lange Seiten.
- **Drachen:** 2 Paare gleich langer Seiten (diagonal senkrecht).
- **Rechteck:** 2 Paare parallele Seiten, 4 rechte Winkel.
# Länge
$|\vec{a}| = \sqrt{ a_{1}^2 + a_{2}^2 + \dots + a_{n}^2 }$
## Abstand
$d(A,B) = |\vec{b} - \vec{a}| = \sqrt{ (b_{1}-a_{1})^2 + \dots + (b_{n} - a_{n})^2 }$
# Skalarprodukt
$\vec{a} \cdot \vec{b} = |\vec{a}| \cdot |\vec{b}| \cdot \cos(\text{Winkel } \vec{a} \text{ zu } \vec{b})$ heißt "Skalarprodukt". Für $\vec{a}, \vec{b} \neq 0$.
Falls $\vec{a}$ oder $\vec{b}$ gleich $0$, setzte $\vec{a} \cdot \vec{b} = 0$.

**Satz:** $\begin{pmatrix} a_{1} \\ \dots \\ a_{n}\end{pmatrix} \cdot \begin{pmatrix}b_{1} \\ \dots \\ b_{n}\end{pmatrix}$ = $a_{1}b_{1} + \dots + a_{n}b_{n} \in \mathbb{R}$.
