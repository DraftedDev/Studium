# Definition
=> *Ein **Algorithmus** ist eine Verarbeitungsvorschrift, die von einem Menschen oder einem mechanisch/elektrisch arbeitenden Gerät durchgeführt werden kann.*
## Beispiel: ggT
- **Eingabe**: Zwei natürliche Zahlen $a$ und $b$, mit $a \geq b$.
- **Vorschrift:**
	1. Wiederhole, solange $b \neq 0$:
		- Sei $r$ der Rest der ganzzahligen Division von $\frac{a}{b}$.
		- Setze $a$ auf den Wert von $b$.
		- Setze $b$ auf den Wert von $r$.
	2. Gibt $a$ als Wert des $ggT(a,b)$ zurück.
# Eigenschaften
- Der Algorithmus muss in einem *endlichen* Text *eindeutig* beschreibbar sein ("Finitheit").
- 