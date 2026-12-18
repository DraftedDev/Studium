# Definition
Sei $f(x)$ stetig, $a \leq x \leq b$

$\Delta x = \frac{b - a}{n}; \quad x_{k} = a + k \Delta x, \quad k = 0, \dots, n$

Ist die Fläche:
$$
A = \lim_{ n \to \infty } (f(x) \cdot \Delta x + f(x_{1}) \cdot \Delta x + \dots + f(x_{n-1}) \cdot \Delta x) \\ \\
= \lim_{ n \to \infty } \left( \sum_{k=0}^{n-1}{f(x) \cdot \Delta x} \right)
$$
---
$$
\int^b_{a}f(x)dx = \lim_{ n \to \infty } \left( \sum_{k=0}^{n-1}{f(x) \cdot \Delta x} \right) \\ \\
\Delta x = \frac{b-a}{n}, \quad x_{k} = a + k \cdot \Delta x
$$

Heißt "bestimmtes Integral von $f(x)$ über $[a,b]$".
# Eigenschaften
## Konstanten
$$
\int^b_{a} c \cdot f(x)dx = c \cdot \int^b_{a}f(x)dx, \quad c \in \mathbb{R}
$$
## Umsortieren
$$
\int^b_{a} f(x) + g(x) dx = \int^b_{a} f(dx) + \int^b_{a} g(x) dx
$$
## Über $[a,a]$
$$
\int^a_{a} f(x)dx = 0
$$
## Negieren
$$
\int^b_{a} f(x)dx = -\int^a_{b} f(x)dx
$$
# Stammfunktionen
$$
I_{a}: [a,b] \to R \\ \\
I_{a}(x) = \int^x_{a}f(t)dt
$$
=> "Integralfunktion von $f(x)$".
