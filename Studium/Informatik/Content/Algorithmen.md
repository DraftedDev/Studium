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
- **Finitheit:** Der Algorithmus muss in einem *endlichen* Text *eindeutig* beschreibbar sein.
- **Ausführbarkeit:** Jeder Schritt des Algorithmus muss tatsächlich *ausführbar* sein.
- **Dynamische Finitheit:** Der Algorithmus darf zu jedem Zeitpunkt nur *endlich* viel Speicherplatz benötigen.
- **Terminierung:** Der Algorithmus darf nur *endlich* viele Schritte benötigen.
- **Determiniertheit:** Der Algorithmus sollte bei denselben Voraussetzungen das *gleiche* Ergebnis liefern.
- **Determinismus:** Die nächste anzuwendende Regel im Algorithmus sollte zu jedem Zeitpunkt *eindeutig* definiert sein.
# These
- Wenn eine Programmiersprache *genügend ausdrucksstark* ist, besitzt sie Sprachkonstrukte, die zu einer Nicht-Terminierung führen.
- Sobald eine Sprache nicht-terminierende Programme geschrieben werden können, ist sie *genügend ausdrucksstark*-
- Eine Programmiersprache, in der alle Programme terminieren ist kaum nützlich.
# Korrektheit
- *Wichtigste* Eigenschaft eines Algorithmus.
- Schwer zu *beweisen*.
## Probleme
- Wer *beweist*, dass der *Beweis* korrekt ist?
- Sehr aufwendig.
- *Implizite* Annahmen notwendig: