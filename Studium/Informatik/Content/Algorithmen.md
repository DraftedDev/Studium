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
	- `n % 2 == 0` setzt voraus, dass "%" und "=\="  funktionieren.
	- Anwendungsprogramm setzt voraus, dass das Betriebssystem funktioniert.
## Tests
- Prüfen stichprobenartig.
- Zeigen die *Anwesenheit*, aber nicht die *Abwesenheit* von Fehlern.
- Probleme bei *Betriebsblindheit*.
- Automatisierbar; Eigenes Vorgehensmodell: *Test-driven Design*.
# Komplexität
## Forderung
- Lösungen sollen *wenig* Ressourcen verbrauchen:
	- Speicher.
	- Netzwerk.
	- CPU.
	- Strom.
- Ein Algorithmus ist umso *effizienter*, je weniger Ressourcen verbraucht werden.
## Zeitaufwand
- Wie viel (relative) *Zeit* wird für den Algorithmus in Abhängigkeit von seinen Eingabedaten benötigt.
- Bei der Analyse des Zeitaufwands wird von *realer Zeit* abstrahiert.
## O-Notation
- Um mehrfache Abhängigkeiten zu berechnen, muss man abstrahieren:
	- Von der *realen Zeit*.
	- Von nicht relevanten *Formelbestandteilen*.
- Interesse liegt nur in den *Größenordnungen*.
- Nur der *größte* Exponent ist relevant.
- Faktoren und Summanden sind *irrelevant*.
- Abstrakte Formel: $O(n); O(n^2); O(n^3)$.
## Klassifikation

| **O(...)**          | **Name**       | **Beschreibung**                                              | **Beispiel**                                                                                                        |
| ------------------- | -------------- | ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| $O(1)$              | Konstant       | Konstanter Aufwand.                                           | Zugriff auf Element. Einfache Formel oder Fallunterschied.                                                          |
| $O(\log n)$         | Logarithmisch  | Aufwand wächst konstant, wenn sich Problem verdoppelt.        | Zugriff auf Baumelement. Fallunterschied + Rekursiver Aufruf.                                                       |
| $O(\sqrt{ n })$     | Wurzelfunktion | Aufwand verdoppelt sich, wenn Problem verfierfacht.           | -                                                                                                                   |
| $O(n)$              | Linear         | Aufwand wächst direkt proportional.                           | Iteration über Liste.                                                                                               |
| $O(n \cdot \log n)$ | n log n        | Aufwand wächst zwischen linear und quadratisch.               | Liste in Baum umwandeln. Gute Sortieralgorithmen.                                                                   |
| $O(n^2)$            | Quadratisch    | Doppelte Größe -> vierfacher Aufwand.                         | Weniger gute Sortieralgorithmen-                                                                                    |
| $O(n^3)$            | Kubisch        | Doppelte Größe -> achtfacher Aufwand.                         | Soduko-Lösung. (Acht-/N-)-Damen-Problem.                                                                            |
| $O(2^n)$            | Exponentiell   | Aufwand verdoppelt sich, wenn das Problem um 1 größer wird.   | Entschlüsselung eines unbekannten Schlüssels. Reiseroute. Anzahl verschachtelter Schleifen: $n^\text{Schachtelung}$ |
| $O(n!)$             | Faktoriell     | Aufwand wächst um das n-fache, wenn Problem sich um 1 erhöht. | Problem Handlungsreisenden.                                                                                         |
## Speicheraufwand
- Wird auch hier verwendet: $TIME(N)$; $SPACE(N)$.
- **Beispiele:**
	- Speicher für Listenlänge: $SPACE(1)$.
	- Liste aller Kommunikationsverbindungen zwischen $n$ Partnern: $SPACE(n^2)$.
	- Liste aller Sortiermöglichkeiten: $SPACE(n!)$.
	- Liste aller Reiserouten: $SPACE(n!)$.
# Beobachtung
- Durch *Speichereinsatz* kann Zeitaufwand *vermindert* werden.
- Umgekehrt auch: Kleine Geräte berechnen Daten neu, große Geräte können Daten speichern -> *Caches*.
