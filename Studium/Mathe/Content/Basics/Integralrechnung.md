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

---
$$
I_{a}: [a,b] \to R \\ \\
I_{a}(x) = \int^x_{a}f(t)dt
$$
=> "Integralfunktion von $f(x)$".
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
## Definition
$F(X)$ heißt "Stammfunktion" von $f(x)$, falls $F'(x) = f(x)$.

**Satz:** $F(x)$ stammt von $f(x)$ => $F(x) + C$ auch, $C \in \mathbb{R}$.

**Hauptsatz der Differential- & Integralrechnung:**
$$
\int^b_{a}f(x)dx = [F(x)]^b_{a} = F(b) - F(a) \\ \\
\text{ F(x) ist Stammfunktion von f(x) } 
$$
## Speziell

| $f(x)$                 | $F(X)$                 |
| ---------------------- | ---------------------- |
| $x^n$, $n \neq -1$     | $\frac{1}{x+1}x^{n+1}$ |
| $x^{-1} = \frac{1}{x}$ | $\ln(x)$               |
| $e^x$                  | $e^x$                  |
| $\sin(x)$              | $-\cos(x)$             |
| $\cos(x)$              | $\sin(x)$              |
## Lineare Substitution
$F(x)$ ist Stammfunktion von $f(x)$ mit $c,d \in \mathbb{R}$.
$$
\int^b_{a} f(cx+d)dx = \left[ \frac{1}{C} F(cx+d) \right]^b_{a}
$$
# Flächeninhalte
## Parabel
![[Integralrechnung-1797598312010.webp|192x144]]
$$
A = \int^1_{0} 1 - x^2 dx = \left[ x - \frac{1}{3}x^3 \right]_{0}^1 = (1 - \frac{1}{3}) - 0 = \frac{2}{3}
$$
## Quadrat
![[Integralrechnung-1797598465567.webp|202]]
$$
A = 1 - \int^1_{0} x^2 dx = 1 - \left[ \frac{1}{3}x^3 \right]_{0}^1 = 1 - \left( \frac{1}{3} - 0 \right) = \frac{2}{3}
$$
## Schneidende Parabeln
![[Integralrechnung-1797598573092.webp|204]]
$$
A = \int_{x_{1}}^{x_{2}} f(x) - g(x) dx
$$

**Verschiebung um $C$ nach oben.**
![[Integralrechnung-1797598768974.webp|209]]
$$
A = \int^{x_{2}}_{x_{1}} (f(x) + C) - (g(x) + C) dx \\ \\
A = \int^{x_{2}}_{x_{1}} f(x) - g(x) dx
$$
---
**Satz:** Fläche zwischen $f(x)$ (oben) und $g(x)$ (unten) über $[x_{1},x_{2}]$ ist:
$$
A = \int^{x_{2}}_{x_{1}} f(x) - g(x) dx
$$
# Uneigentliche Integrale
Integrale mit Grenzen $\pm \infty$ oder Polstellen.
## Beispiel
![[Integralrechnung-1797599085023.webp|247]]
$$
A_{1} = \int^\infty_{1} \frac{1}{x^2}dx = \lim_{ b \to \infty } \int^b_{1} \frac{1}{x^2}dx = \lim_{ b \to \infty } \left[ -\frac{1}{x} \right]^b_{1} = \lim_{ b \to \infty } \left( -\frac{1}{b} + 1 \right) = 1 \\ \\

A_{2} = \int^1_{0} \frac{1}{x^2}dx = \lim_{ a \to 0 } \int^1_{0} \frac{1}{x^2}dx = \lim_{ a \to 0 } \left[ -\frac{1}{x} \right]^1_{a} = \lim_{ a \to 0 } \left( -1 + \frac{1}{a} \right) = \infty
$$
