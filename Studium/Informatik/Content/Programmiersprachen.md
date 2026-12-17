# Maschinennahe Sprachen
- Eingabe von Code für *CPU-Befehle* in den Hauptspeicher.
	- z.B. `1A 21` für "Addiere Register 1 zu Register 2" (IBM/360: `AR 2,1`).
	- z.B. `21 98 76` für "Lade `0x7698 `in das Register HL".
	- z.B. `2A 98 76` für "Lade 16-bit-Daten an der Speicherstelle `0x7698` in das Register HL".
- Codes lassen sich schlecht merken -> *Kurzbezeichnungen*/*Mnemonics*.
- Assemblersprache repräsentieren CPU-Befehle 1:1.
- Abhängig von CPU. Fehlende Befehle müssen *nachgebildet* werden.
# Problemorientierte Sprachen
- *Unabhängig* von der CPU.
- An menschlichen Denk- & Ausdrucksweise angepasst.
- Bsp: Mathematische Formeln.; Formulierung von Datenstrukturen.
- Müssen in maschinennahe Sprache *übertragen* werden.
- Siehe *Automaten* und *formale Sprachen*.
- Zwei Arten der Übersetzung: *Interpreter* & *Compiler*.
## Interpreter
- Erkennen den nächsten Befehl & führen diesen *unmittelbar* aus.
- Komplizierter bei *Verzweigung*.
- Ineffizient bei *Schleifen*.
- Interpreter muss zur *Laufzeit* zur Verfügung stehen.
- Während der *Laufzeit* kann das Programm *überwachst* & ggf. *geändert* werden.
- Vorgehen entspricht grob dem *Simultandolmetscher*.
## Compiler
- *Analysieren* das ganze Programm & *übertragen* es vor Ausführung in Gänze in *Maschinensprache*.
- Ergebnis ist ein *ausführbares Programm*.
- Kann beliebig oft *ohne Neuübersetzung* ausgeführt werden.
- Compiler-Software muss nur zur *Übersetzungszeit* verfügbar sein, nicht zur Laufzeit.
- Aufwand *bis zum Start* höher.
- *Keine Änderung* nach Übersetzung möglich.
	- CPU muss vor Ausführung *bekannt* sein.
## Mischformen
- Sprache wird durch einen *Compiler* in eine *fiktive Maschinensprache* übersetzt, die dann *interpretiert* wird.
	- z.B. Java -> Byte Code der JVM.
- Aus dem zu interpretierendem Programm wird ein spezieller Interpreter abgeleitet: z.B. *PyPy*.
# Sprachen
## Imperative/Prozedurale Sprachen
- Programm ist *Sequenz* von einzeln ausführbaren Befehlen -> *Von Neumann Architektur*.
- Verzweigung zunächst nur `goto`, später `if`, `while`, etc.
- Zusammenfassung von Befehlen: *Prozedur*.
	- Parametrisierung -> *Funktionsprozeduren*.
- Fokus auf Änderung des expliziten Zustands: *"Side Effects"*.
- **Beispiele:**
	- *FORTRAN* für numerische Anwendungen.
	- *COBOL* für kaufmännische Anwendungen.
	- *ALGOL* für (rekursive) Algorithmen.
	- *PL/1* als Vereinigung von FORTRAN, COBOL & ALGOL.
	- *C* für portable systemnahe Software.
	- *Pascal* als Lehrsprache.
## Objektorientierte Sprachen
- Ursprüngliches Ziel: *Realisierung* von *Simulationen*.
- *Idee:* Objekte, die sich gegenseitig *Nachrichten* senden & die bei Empfang einer Nachricht reagieren.
- *Frage:* Ist das Verhalten der Objekte *objekt-spezifisch* oder gibt es *Gemeinsamkeiten* mehrerer Objekte.
	- *Objekt-spezifisch:* Verhalten muss repliziert werden können.
	- *Gemeinsamkeiten:* Systematik mittels Klassen.
- Verhaltensbeschreibung ist häufig *prozedural*.
- **Beispiele:**
	- *C++* als Hybrid für systemnahe und anwendungsorientierte Programmierung.
	- *Java* als eigene Plattform.
	- *Python* als Erweiterung um Klassen und Objekten.
## Deklarative Sprachen
- Beschreibung was der Zustand sein *soll*, statt *wie* man dort hin kommt.
- System entscheidet über Reihenfolge selbst:
	- Automatische *Nebenläufigkeit*.
	- *Lazy Evaluation*.
- *Varianten:*
	- Funktionale/applikative Sprachen.
	- Prädikative (Logik-)Sprachen.
- **Beispiele:** HTML; SQL.
## Funktionale Sprachen
- Alles ist eine *Funktion*. Basierend auf *Lambda-Kalkül* von Alonzo Church.
- Funktionen besitzen *Parameter* mit *Rückgabewerten*.
- *Konstanten* sind Funktionen *ohne* Parameter.
- Eine Funktion liefert reproduzierbar den gleichen Wert.
	- Keine Seiteneffekte: *Imperative Sprachen*.
- **Beispiele:**
	- *Haskell:* Möglichst rein funktionale Sprache.
	- *LISP:* Alles ist eine List, die als Funktionsaufruf interpretiert werden kann.
	- *ML (Meta Language):* Beweisparkeit.
		- *O'Caml:* Modularisierung, Objekte.
	- *Scala:* Java mit Funktionen als normale Werte.
