# Programmiersprachen
## Maschinennahe Sprachen
- Eingabe von Code für CPU-Befehle in den Hauptspeicher.
![[Notes - 12.10.2026-1796887382643.webp]]
- Codes lassen sich schlecht merken => Kurzbezeichnungen/Mnemonics.
- Assemblersprache repräsentieren CPU-Befehle 1:1.
	- Ergänzung: Makros aka parameterisierte Zusammenfassung von Befehlen.
### Beispiel: M68000-Assembler
![[Notes - 12.10.2026-1796887446412.webp]]
### Maschinennahe Sprachen
- Assembler.
- Abhängig von der jeweiligen CPU.
- An den Möglichkeiten der CPU orientiert.
- Kann CPU voll ausnutzen.
- Übertragbarkeit auf andere CPU-Familien frag-würdig.
- Fehlende Befehle müssen nachgebildet werden, z.B. fehlende Multiplikation.
### Problemorientierte Sprachen
- Unabhängig von der CPU.
- An menschlichen Denk- und Ausdrucksweise angepasst.
- Zum Beispiel: mathematische Formeln.
- Zum Beispiel: Formulierung von Datenstrukturen/Aufbau von Daten.
- Müssen in maschinennahe Sprache übertragen werden.
	- Beispiel: Auflösung der Reihenfolge `a = b + c * d`.
- Siehe Automaten und formale Sprachen.
- Zwei Arten der Übersetzung:
	- Interpreter.
	- Compiler.
### Interpreter
- Erkennen den nächsten Befehl und bringen diesen unmittelbar zur Ausführung.
- Etwas komplizierter bei Verzweigungen.
	- Verändern den nächsten Befehl.
- Bei Schleifen ineffizient.
- Interpreter Software muss zur Laufzeit zur Verfügung stehen.
- Während der Laufzeit kann das Programm überwacht und ggf. geändert werden.
- Vorgehen entspricht grob dem Simultandolmetscher.
### Compiler
- Analysieren das ganze Programm und übertragen es vor Ausführung in Gänze in Maschinensprache.
- Ergebnis ist ein ausführbares Programm.
- Kann beliebig oft ohne Neuübersetzung ausgeführt werden.
- Compiler-Software muss nur zu Übersetzungszeit verfügbar sein, nicht nur Laufzeit.
- Aufwand bis zum Start höher.
- Keine Änderung nach Übersetzung möglich.
	- CPU muss vor der Ausführung bekannt sein.
- Grob: Übersetzer, z.B. für Bücher.
### Mischformen
- Sprache wird durch einen Compiler in eine fiktive Maschinensprache übersetzt, die dann interpretiert wird.
	- z.B. Java -> Byte Code der JVM.
	- z.B. Python -> Byte Code.
- JVM kann interpretiert und/oder compiliert werden.
	- Häufig benutzter Byte-Code wird compiliert.
- Aus dem zu interpretierendem Programm wird ein spezieller abgeleitet.
	- z.B. PyPy.
## Sprachen
### Imperative/Prozedurale Sprachen
- Programm ist Sequenz von einzeln ausführbaren Befehlen.
- Orientiert sich an von Neumann Architektur.
- Speicher -> Variablen.
- Verzweigung zunächst wie bei der CPU. goto.
	- Später: strukturierte, problemorientierte Verzweigungen: if, while.
- Zusammenfassung von Befehlen: Prozedur.
	- -> prozedurale Sprachen.
	- Parametrisierung.
	- Funktionsprozeduren.
- Fokus auf Änderungen des expliziten Zustands / "Side-Effects".
- Beispiele:
	- FORTRAN für numerische Anwendungen.
	- COBOL für kaufmännische Anwendungen.
	- ALGOL für (rekursive) Algorithmen.
	- PL/1 als Vereinigung von FORTRAN, COBOL (und ALGOL).
	- C für portable systemnahe Software, ursprünglich Unix.
	- Pascal als Lehrsprache.
### Objektorientierte Sprachen
- Ursprüngliches Ziel: Realisierung von Simulationen.
- Idee: Objekte, die sich gegenseitig Nachrichten senden und die bei Empfang einer Nachricht "reagieren".
- Frage: Ist das Verhalten der Objekte objektspezifisch oder gibt es Gemeinsamkeiten mehrerer Objekte.
	- Objektspezifisch -> Verhalten muss repliziert werden können.
	- Gemeinsamkeiten -> Systematik mittels Klassen.
- Verhaltensbeschreibung ist häufig prozedural.
	- Es gibt Sprachen, die durchgehend auf Objekte und Nachrichten setzen.
	- (Nachricht ist das wichtigere Konzept).
- Beispiele:
	- C++: Hybrid für systemnahe und anwendungsorientierte Programmierung.
	- Java: eigene Plattform, ursprünglich für Set-Top-Boxen.
	- Python: Erweiterung um Klassen und Objekte.
### Deklarative Sprachen
- Es wird nicht mehr spezifiziert, welche Befehle ausführen sind ("wie").
- Es wird spezifiziert, die das Ergebnis aussehen soll.
- System entscheidet über Reihenfolgen selbst:
	- automatische Nebenläufigkeit, Parallelität.
	- Lazy Evaluation möglich.
- Varianten:
	- Funktionale/applikative Sprachen.
	- Prädikative (Logik-)Sprachen.
- Auch wenn es keine vollwertigen Programmiersprachen sind: HTML und SQL.
### Funktionale Sprachen
- Alles ist eine Funktion:
	- Basieren auf dem Lambda-Kalkül von Alonzo Curch.
- Funktionen besitzen Parameter und liefern Rückgabewerte.
	- ...die selbst wieder Funktionen sein können/sind.
- Eine Funktion liefert bei Aufruf reproduzierbar den gleichen Wert.
	- Keine Seiteneffekte (-> imperative Sprachen).
- Funktionen können sich selbst (ggf. indirekt) aufrufen: Rekursion.
- Eine reine funktionale Sprache kann es nicht geben: I/O ist Seiteneffekt.
- Beispiele: 
	- Haskell: möglichst rein funktionale Sprache.
	- LISP: alles ist eine Liste, die auch als Funktionsaufruf intepretiert werden kann.
	- ML (Meta Language): Beweisbarkeit.
		- O'Caml (Objective Categorical Abstract Machine + ML): Modularisierung, Objekte.
	- Scala: Java mit Funktionen als normale Werte.
