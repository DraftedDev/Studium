# Maschinennahe Sprachen
- Eingabe von Code für *CPU-Befehle* in den Hauptspeicher.
	- z.B. `1A 21` für "Addiere Register 1 zu Register 2" (IBM/360: `AR 2,1`).
	- z.B. `21 98 76` für "Lade `0x7698 `in das Register HL".
	- z.B. `2A 98 76` für "Lade 16-bit-Daten an der Speicherstelle `0x7698` in das Register HL".
- Codes lassen sich schlecht merken -> *Kurzbezeichnungen*/*Mnemonics*.
- Assemblersprache repräsentieren CPU-Befehle 1:1.
- Abhängig von CPU. Fehlende Befehle müssen *nachgebildet* werden.
#