# Elementare Datenstrukturen
## Skalare Daten
- *"skalar"* -> Angabe einer Zahl.
- Einzelner Zahlenwert, nicht weiter unterteilbar -> *atomar*.
- *Boolean Type:* "falsch" = 0; "wahr" != 0.
- Meist als 1-16 Byte im CPU/Speicher.
## Felder (Arrays)
- **Ziel:** Mehr als ein Exemplar einer Datenstruktur hintereinander im Speicher ablegen.
- Ein Feld ist eine *homogene* zusammengesetzte Datenstruktur, deren Elemente über eine *Position* angesprochen werden.
- Elemente eines Feldes werden konsekutiv im *Speicher* abgelegt.
- Nur kleine Felder können von der CPU als Ganzes verarbeitet werden (-> *SIMD*).
- Position ist meist eine Zahl $\geq 0$.
## Verbundene (Records, Strukturen)
- **Ziel:** Unterschiedliche Datenstrukturen, unter einem Dach, zusammenfassen.
- Zugriff auf Elemente meist mittels *Namen*.
- Werden seltenst von der CPU als Ganzes verarbeitet.
## Referenzen (Zeiger)
- **Ziel:** Speicheradresse einer Struktur verarbeiten.
- Vermeidung von *Kopien*, Aufbau *komplexerer* Strukturen.
- **Operationen:** Adresse einer Datenstruktur, Datenstruktur unter einer Adresse.
## Speicherplatzzuweisung
### Anforderung
- *Funktion* oder *Sprachelement*, um zur Laufzeit Speicher einer definierten Größe anzufordern.
- Speicher wird durch *interne Mechanismen* verwaltet.
- Speicher kann wieder *zurückgegeben* werden.
- `void* malloc(size_t size)`; `new`; `make`.
### Freigabe von Speicher
- Wenn das Programm Speicher nicht mehr benötigt, wird er *freigegeben*.
- Wiederverwendung von freiem Speicher.
- `void free(void* ptr)`.
# Sequentielle Datenstrukturen
## Lineare Listen (Linked List)
- *Homogene* Datenstrukturen.
- Das erste Element hat *keinen* Vorgänger, alle anderen haben genau *einen* Vorgänger.
- Das letzte Element hat *keinen* Nachfolger, alle anderen haben genau *einen* Nachfolger.
- Jedes Element besitzt einen *Zeiger* auf seinen Nachfolger. Der vom letzten Element zeigt auf *nichts*.
- Die Liste ist ein *Zeiger* auf das *erste* Element.
- **Alternative*:* Doppelt-Verlinkte-Liste
- **Operationen:** Einfügen, Löschen, Suchen, Traversieren.
## Ringlisten
- *Endliche* Anzahl von Elementen.
- Jedes Element besitzt genau *einen* Nachfolger & *einen* Vorgänger.
- Einfach oder doppelt verkettet.
## Stapel (Stack)
- Häufiger Anwendungsfall: Aufgaben zurückstellen.
	- Daten bisheriger Aufgaben müssen *zwischengespeichert* werden.
- Auf zuletzt *zurückgestellte* Daten muss nach Beendigung der neuen Aufgaben zugegriffen werden.
- **LIFO:** Last-In-First-Out.
- **Operationen:** `push`, `pop`, `empty`, `top`.
## Warteschlange (Queue)
- *Anwendungsfall:* Aufgaben einplanen.
- Auf *zuerst* eingeplante Daten muss nach Beendigung der aktuellen zugegriffen werden.
- **FIFO:** First-In-First-Out.
- **Operationen:** `enqueue`, `dequeue`, `empty`.
## Zeichenketten
- In fast allen Programmiersprachen *spezielle* Datenstruktur.
- Fast immer Teil der Sprache.
- Viele Operationen *nicht* Teil der Sprache.
- Für Menschen lesbar.
- **Ein- & Ausgabe:** Textanalyse, Textsynthese.
- **Technische Grundlagen:** Listen, Felder, Arrays.
- *Fest* Länge oder *variable* Länge.
## Bäume
- Ein *Baum* ist eine nicht-leere Menge von *Knoten* & eine Menge von *Kanten*, die gewisse Bedingungen erfüllen.
- *Knoten:* Objekt, das eine Identität besitzt & dem weitere Informationen zugeordnet werden können.
- *Kante:* Eine Verbindung zwischen zwei (unterschiedlichen) Knoten.
- *Pfad:* Eine Folge von unterschiedlichen Knoten, die durch Kanten verbunden sind.
- *Wurzel:* Startknoten des Baums ohne Vorgänger.
- *Blattknoten:* Ein Knoten ungleich der Wurzel, der mit genau einem anderen Knoten verbunden ist.
- *Innerer Knoten:* Ein Knoten, der kein Blattknoten ist.
- *Ebene:* Länge des Pfades zur Wurzel.
- *Pfadlänge:* Summe der Ebenen aller Knoten.
- Sei $X$ die Ebene eines Knoten $K$ ungleich der Wurzel:
	- Dann gibt es genau einen Knoten der Ebene $X-1$ der mit $K$ verbunden ist. Dieser Knoten heißt *direkter Knoten von $K$* (auch: *parent*).
	- Knoten der Ebene $X+1$, die mit $K$ verbunden sind, heißen *direkte Nachfolger von $K$* (auch: *children*).
	- Knoten der Ebene $X$, die den gleichen direkten Vorgänger wie $K$ besitzen, heißen *Geschwisterknoten* von $K$.
	- Sei $0 < N \leq X$ eine ganze Zahl. Jeder Knoten der Ebene $X-N$ mit einem Pfad zum Knoten $K$ heißt *Vorgänger von $K$*. Diese Menge enthält genau $X$ Knoten.
	- Sei $N > 0$ eine ganze Zahl. Jeder Knoten der Ebene $X+1$ mit einem Pfad zum Knoten $K$ heißt *Nachfolger von $K$*.
- Der *Verzweigungsfaktor eines Knoten* ist die Anzahl seiner direkten Nachfolger.
- Der *Verzweigungsfaktor eines Baumes* ist das maximale Verzweigungsfaktor seiner Knoten.
- Jeder Knoten ist Wurzel eines *Unterbaumes*, der aus ihm & seinen Nachfolgern besteht.
- Ein *Wald* ist eine disjunkte Menge von Bäumen.
- Ein *geordneter Baum* ist ein Baum, bei dem die Reihenfolge der direkten Nachfolger festgelegt ist.
- Ein *N-ärer Baum* ist ein geordneter Baum, bei dem jeder Knoten nur eine bestimmte maximale $N$ von direkten Nachfolgern haben darf.
### Vorteile
- Schneller Zugriff auch bei großen Datenmengen.
- Beispiel: 1.000.000 Daten:
	- *Listen:* 500.000 Zugriffe (Mittelwert).
	- *Baum (Verzweigungsfaktor = 2):* 30 Zugriffe.
- Automatische Sortierung möglich.
- Unveränderbare Unterbäume können gemeinsam genutzt werden.
### Operationen
- Wert hinzufügen, ggf. Knoten aufteilen.
- Wert löschen, ggf. Knoten zusammenfassen.
- Alle Werte traversieren.
- Wert suchen -> Werte sollten geordnet sein.
### Binärbäume
- Geordneter, 2-ärer Baum.
- Hauptspeicherdatenstruktur.
- Vereint Vorteile von Feldern & Listen.
- Wahl zwischen "linkem" & "rechtem" Unterbaum.
=> *Ein binärer Baum ist entweder die Wurzel eines anderen binären Baumes oder ein äußerer Knoten.*
#### Traversieren von Binärbäumen
- *Pre-order:* Erst die Wurzel, dann den vollständigen linken Baum, dann den vollständigen rechten Baum.
- *In-order:* Erst den vollständigen linken Baum, dann die Wurzel, dann den vollständigen rechten Baum.
- *Post-order:* Erst den vollständigen linken Baum, dann den vollständigen rechten Baum, dann die Wurzel.
- *Pro Ebene*.
## Probleme
- Bäume können zu Listen *degenerieren*.
- Unausgeglichene, "schiefe" Bäume.
- N-äre Bäume im Hauptspeicher nur für kleine $N$.
## Graphen
- Menge $K$ von Knoten, Menge $E$ von Kanten.
	- $E \subseteq (K \times K)$, d.h. $e \in E \implies e = (u, v) \land (v, u), \in K$.
- *Ungerichtet:* $(u,v) \in E \implies (u,v) \in E$.
- *Gerichtet:* Es gibt $u, v \in K$ mit: $(u,v) \in E \land (v,u) \notin E$.
- *Azyklisch:* Keine Schleifen.
- *Gerichteter*, *azyklischer* Graph entspricht *Baum*, bei dem jeder Knoten mehr als einen direkten Vorgänger besitzen kann.
# Abstrakte Datenstrukturen
## Menge
- Sammlung von Werten, bei der es nicht auf die Reihenfolge ankommt & jeder Wert *einmal* vorkommt.
- **Operationen:**
	- Wert *hinzufügen*.
	- Anfrage, ob Wert für Menge enthalten ist.
	- Wert aus Menge *entfernen*.
	- Vereinigungs-, Durchschnitts-, Differenz-, ..., Menge.
### Realisierung
- Feld, Liste, Baum, bei der jeder Wert *einmal* vorkommt.
- *Set* mit Hashing.
## Abbildung
- Aus Werten einer Ausgangsmenge möchte man eindeutig Werte einer "Bildmenge" ermitteln.
- **Operationen:**
	- Wert aus Ausgangsmenge einem Wert aus Bildmenge *zuordnen* (gleicher Ausgangswert überschreibt frühere Zuweisung).
	- Gibt es Zuweisung für einen bestimmten Ausgangswert?
	- Menge aller Ausgangswerte ermitteln.
### Realisierung
- Feld, Liste oder Baum von *Paarwerten*, bei denen das erste Element des Paars nicht doppelt vorkommen darf.
- Paar von Felder/Listen, wobei das erste Element als Menge genutzt wird.
- *Funktion* in einer Programmiersprache.
## Multi-Menge
- *Sammlung* von Werten, bei der es nicht auf die Reihenfolge ankommt & jeder Wert *mehrmals* vorkommen kann.
- **Operationen:**
	- Wert *hinzufügen*.
	- *Abfrage*, wie oft Wert in Menge enthalten.
	- Wert aus Menge *entfernen*.
	- Über Werte einer Menge *iterieren*.
### Realisierung
- Abbildung von Werten auf *ganze*, *positive* Zahlen.
- Feld oder Liste von Werten.
- Feld oder Liste von Paaren, wobei Wert nur *einmal* vorkommt.
- *Baum* von Paaren, wobei nur nach Wert gesucht wird.
## Relation
- Beliebige Beziehungen zwischen *zwei* oder *mehr* Werten aus unterschiedlichen Mengen.
- Allgemeiner als Abbildung; Grundlagen von *SQL*.
- Mathematisch eine Menge von *Tupeln*.
- **Operationen:**
	- Tupel *hinzufügen*, Tupel *löschen* (wie Menge).
	- Neue Relation, bei der mind. eine Tupelposition entfernt wurde -> *Projektion*.
	- (Teil-)Relation, bei der mind. ein Tupelelement einen bestimmten Wert besitzt -> *Selektion*.
	- Indirekte Beziehungen ermitteln.
### Realisierung
- Menge von Tupeln.
- Feld oder Liste von Tupeln.
- Graphen.
## Graph
- Definition siehe **Graph**.
- **Operationen:**
	- Knoten *hinzufügen*, *abfragen*, *löschen*.
	- Menge der Kanten eines Knoten.
	- Alle Knote aufzählen.
### Realisierung
- Menge von Kanten.
- Menge von Knoten & Kanten.
- Verknüpfte Tupel, verkette Speicherung.
# Zusammengesetzte Datenstrukturen
## Summentypen
- Datenstrukturen, deren Anzahl sich aus der Summe der möglichen Einselzahlen zusammensetzt.
- Vereinigungsmenge der einzelnen Datenstrukturen.
## Aufzählen (Werte)
- Die möglichen Werte werden explizit *aufgezählt* & bilden eine eigene Datenstruktur.
- *Beispiel:* Enums.
## Aufzählungen (Datenstrukturen)
- Anstelle der möglichen Werte werden die alternativen Datenstrukturen aufgezählt.
- *Beispiel:* Ein Baum ist entweder leer oder ein Verbund aus Wert, linkem & rechtem Knoten.
- Ist eine Verallgemeinerung der Aufzählung von Werten.
- *Beispiel:* Unions.
