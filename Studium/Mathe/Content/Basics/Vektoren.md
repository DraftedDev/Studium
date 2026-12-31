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
$\vec{a} \cdot \vec{b} = |\vec{a}| \cdot |\vec{b}| \cdot \cos(\sphericalangle (\vec{a}, \vec{b})$ heißt "Skalarprodukt". Für $\vec{a}, \vec{b} \neq 0$.
Falls $\vec{a}$ oder $\vec{b}$ gleich $0$, setzte $\vec{a} \cdot \vec{b} = 0$.

**Satz:** $\begin{pmatrix} a_{1} \\ \dots \\ a_{n}\end{pmatrix} \cdot \begin{pmatrix}b_{1} \\ \dots \\ b_{n}\end{pmatrix}$ = $a_{1}b_{1} + \dots + a_{n}b_{n} \in \mathbb{R}$.

**Bemerkung:** $\vec{a} \cdot \vec{b}$ ist eine Zahl, kein Vektor.

**Def:** $\vec{a} \perp \vec{v}$ "steht senkrecht", falls $\sphericalangle(\vec{a}, \vec{b}) = 90\degree$ oder $\vec{a} = \vec{0}$ oder $\vec{b} = \vec{0}$

**Satz:** $\vec{a} \perp \vec{b} \implies \vec{a} \cdot \vec{b} = 0$
## Rechenregeln
- **1)** $\vec{a} \cdot \vec{b} = \vec{b} \cdot \vec{a}$
- **2)** $(\lambda \vec{a}) \cdot \vec{b} = \lambda (\vec{a} \cdot \vec{b}) = \vec{a} \cdot (\lambda \cdot \vec{b}), \lambda \in \mathbb{R}$
- **3)** $\vec{a} \cdot (\vec{b} + \vec{c}) = \vec{a} \cdot \vec{b} + \vec{a} \cdot \vec{c}$
- **4)** $\vec{a} \cdot \vec{a} = |\vec{a}|^2$
# Orthogonale Zerlegung
![[Vektoren-1797604392099.webp|203]]Gegeben $\vec{a}, \vec{s}$; suchen $\vec{a_{s}}, \vec{a_{n}}$.
*Wissen:*
- $\vec{a_{s}} \cdot \vec{a_{n}} = 0$
- $\vec{a} = \vec{a_{s}} + \vec{a_{n}}$
- $\vec{a_{n}} \cdot \vec{s} = 0$
- $\vec{a_{s}} \cdot \vec{s} = 0$
- $\vec{a_{s}} = \lambda \vec{s}, \lambda \in \mathbb{R}$
*Damit:*
$$
\vec{a} = \vec{a_{s}} + \vec{a_{n}} \quad | \cdot \vec{s} \\
\vec{a} \cdot \vec{s} = \vec{a_{s}} \cdot \vec{s} + \vec{a_{n}} \cdot \vec{s} \\ \\
\implies  \vec{a} \cdot \vec{s} = \lambda |\vec{s}|^2 \implies \lambda = \frac{\vec{a} \cdot \vec{s}}{|\vec{s}|^2}
$$
**Satz:** $\vec{s} \neq \vec{0}$; gegeben $\vec{a}$. Dann ist $\vec{a} + \vec{a_{s}} + \vec{a_{n}}, \quad \vec{a_{s}} \parallel \vec{s}, \quad \vec{a_{n}} \perp \vec{s}$ mit:
$$
\vec{a_{s}} = \left( \frac{\vec{a} \cdot \vec{s}}{|\vec{s}|^2} \right) \cdot \vec{s}; \quad \vec{a_{n}} = \vec{a} - \vec{a_{s}}
$$
# Kreuzprodukt / Vektorprodukt
=> **Nur im $\mathbb{R}^3$**
## Definition
$\vec{a},\vec{b} \in \mathbb{R}^3, \quad \vec{a},\vec{b} \neq \vec{0}, \quad \vec{a} \neq \lambda \vec{b} \quad$ für ein $\lambda \in \mathbb{R}$.

Der Vektor $\vec{a} \times \vec{b} \in \mathbb{R}^3$ heißt *"Vektorprodukt"* und es gilt:
1. $\vec{a} \times \vec{b} \perp \vec{a}$ und $\vec{a} \times \vec{b} \perp \vec{b}$.
2. $|\vec{a} \times \vec{b}| =$ Fläche des von $\vec{a}$ und $\vec{b}$ aufgespannten Parallelogramms.
3. $\vec{a}, \vec{b}, \quad \vec{a} \times \vec{b}$  bilden ein "Rechtssystem", d.h. es gilt die "Rechte-Hand-Regel".
	=> $\vec{a} = \text{Daumen}, \quad \vec{b} = \text{Zeigefinger}, \quad \vec{a} \times \vec{b} = \text{Mittelfinger}$
Falls $\vec{a} = \vec{0}$ oder $\vec{b} = \vec{0}$ oder $\vec{a} = \lambda \vec{b}$, setze $\vec{a} \times \vec{b} = \vec{0}$.
## Rechenregeln
1. $\vec{a} \times \vec{b} = -(\vec{b} \times \vec{a})$ - nicht kommutativ.
2. $(\lambda \vec{a}) \times \vec{b} = \lambda (\vec{a} \times \vec{b}) = \vec{a} \times (\lambda \vec{b})$
3. $\vec{a} \times (\vec{b} + \vec{c}) = \vec{a} \times \vec{b} + \vec{a} \times \vec{c}$ - distributiv.
4. $(\vec{a} \times \vec{b}) \times \vec{c} \neq \vec{a} \times (\vec{b} \times \vec{c})$ - nicht assoziativ.
## Berechnung
$$
\begin{pmatrix}
a_{1} \\ a_{2} \\ a_{3}
\end{pmatrix}
\times
\begin{pmatrix}
b_{1} \\ b_{2} \\ b_{3}
\end{pmatrix}
=
\begin{pmatrix}
\begin{pmatrix}
a_{1} \\ 0 \\ 0
\end{pmatrix} + \begin{pmatrix}
0 \\ a_{2} \\ 0
\end{pmatrix} + \begin{pmatrix}
0 \\ 0 \\ a_{3}
\end{pmatrix}
\end{pmatrix}
\times
\begin{pmatrix}
\begin{pmatrix}
b_{1} \\ 0 \\ 0
\end{pmatrix} + \begin{pmatrix}
0 \\ b_{2} \\ 0
\end{pmatrix} + \begin{pmatrix}
0 \\ 0 \\ b_{3}
\end{pmatrix}
\end{pmatrix}
\\ \\
\begin{pmatrix}
a_{1} \\ a_{2} \\ a_{3}
\end{pmatrix}
\times
\begin{pmatrix}
b_{1} \\ b_{2} \\ b_{3}
\end{pmatrix}
=
\begin{pmatrix}
a_{2}b_{3}-a_{3}b_{2} \\
a_{3}b_{1}-a_{1}b_{3} \\
a_{1}b_{2}-a_{2}b_{1}
\end{pmatrix}
$$
