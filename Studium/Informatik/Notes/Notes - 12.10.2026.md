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
## Interpreter
- Erkennen den nächsten Befehl und bringen diesen unmittelbar zur Ausführung.
- Etwas komplizierter bei Verzweigungen.
	- Verändern den nächsten Befehl.
- Bei Schleifen ineffizient.
- Interpreter Software muss zur Laufzeit zur Verfügung stehen.
- Während der Laufzeit kann das Programm überwacht und ggf. geändert werden.
- Vorgehen entspricht grob dem Simultandolmetscher.
