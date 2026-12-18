# Definition
Ist $a_{0}, \dots, a_{n} \in \mathbb{R}$, dann heißt:
	$p_{n}(x)=a_{0}+a_{1}x+\dots+a_{n}x^n$ =>"Polynom"
	=> $a_{k} = \frac{f^{(k)}(0)}{k!}$

Das Polynom 
$$
T_{n}(x) = f(0) + f'(0)x + \frac{f''(0)}{2}x^2 + \frac{f'''(0)}{3!}x^3 + \dots + \frac{f^{(n)}(0)}{n!}x^n \\ \\
= \sum_{k=0}^{n}{\frac{f^{(k)}(0)}{k!}}x^k
$$
heißt n-tes Taylorpolynom von $f(x)$ zum Entwicklungspunkt $x_{0}=0$.

**Bemerkung:** Für $x_{0} \in \mathbb{R}: \quad T_{n,x_{0}}(x) = \sum_{k=0}^{n}{\frac{f^{(k)}}{k!} \cdot (x - x_{0})^k}$
