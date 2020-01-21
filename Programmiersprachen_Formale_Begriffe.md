### Formale Sprachen

Mit Hilfe von Grammatiken kann der Umgang mit Zeichenketten formal präzise beschreiben können.

Zusammen mit einer formalen Semantik kann diesen Zeichenketten eine inhaltliche Bedeutung zugewiesen werden.

Bei Programmiersprachen ergibt sich daraus, dass jeder Programmanweisung ein eindeutiges Maschinenverhalten zugeordnet werden kann.

### Grammatiken

Formale Sprachen können durch Grammatiken beschrieben werden. 

Eine Grammatik $G = (N, T, P, S)$ besteht aus...

* der endlichen Menge $N$ aller Nichtterminalsymbole,
* der Menge der Terminalsymbole $T$,
* der Menge der Produktionsregeln $P$,
* der Startsymbol $S$, von dem aus alle Wörter abgeleitet werden, wobei $S \in N$

### Alphabete von Programmiersprachen

Das Alphabet einer Programmiersprache ist die Menge aller Zeichen, die in einem Quellprogramm zulässig sind.

Z.B. lateinische Groß- und Kleinbuchstaben, die Ziffern $0...9$ und Sonderzeichen wie <, =, {, } etc.

### Wörter einer Programmiersprache

Aus dem Alphabet einer Programmiersprache werden zu dieser Sprache gehörende Wörter definiert. 

Für gängige Programmiersprachen sind dies:

* Schlüsselwörter, wie *for*, *while*, *if*
* Sonderzeichen, wie +, -, *, <, >
* Benutzerdefinierte Bezeichner, z.B. *zaehler*, *i*, *n*
* Konstanten, z.B. *365* (Integer), *'a'* (Zeichen), "Hallo, Welt!" (String)

### Assembler, Compiler und Interpreter

Ein Assembler übersetzt ein in einer maschinennahen Assemblersprache geschriebenes Computerprogramm in Maschinensprache (auch Maschinencode oder nativer Code).

Compiler sind Übersetzer, die in problemorientierten Programmiersprachen ("Hochsprachen") geschriebenen Code in eine Assemblersprache, in maschinell ausführbaren Maschinencode, Bytecode oder auch in eine andere Programmiersprache (Transcompiler/Transpiler) überführt. (Ahead-of-time-Compiler)

Native Compiler erzeugen Zielcode für die Plattform, auf der er selbst läuft. Degegen erzeugen Cross-Compiler Code für eine andere Zielplattform (Prozessorarchitektur und Betriebssystem).

Compiler-Compiler und Compilergeneratoren dienen der Erstellung von Compilerteilen oder kompletten Compilern.

Ein Interpreter übersetzt einen Programmquelltext im Gegensatz zum Compiler und Assembler nicht in eine auf dem Zielsystem direkt ausführbare Datei, sondern liest den Quellcode ein, analysiert ihn und führt ihn direkt aus. Die Folge ist eine langsamere Ausführungsgeschwindigkeit im Vergleich zu Maschinencode.

Bei einem Bytecode-Interpreter wird der Quelltext vorab durch einen Compiler (z.B. Java, C#), oder auch zur Laufzeit (Compreter), in einen (idR. maschinenunabhängigen) kompakten Zwischencode ("Bytecode") übersetzt. Dieser Bytecode wird dann von einem Interpreter ("virtuelle Maschine") ausgeführt.

Ein Just-in-time-Compiler (JIT-Compiler) übersetzt ein Programm (bzw. oft auch nur Programmteile) zur Laufzeit direkt in Maschinencode. Durch Zwischenspeicherung des Maschinencodes müssen mehrfach ausgeführte Programmteile nur einmal übersetzt werden. Häufig wird JIT zusammen mit Bytecode als Ausgangscode verwendet.

### Betriebssysteme

Aufgaben:

* Kommunikation mit dem Benutzer
* Laden, Ausführen, Unterbrechen und Beenden von Programmen
* Verwaltung und Zuteilung der Prozessorzeit
* Verwaltung des Arbeitspeichers für Anwendungen
* Verwaltung und Betrieb der externer Geräte
* Schutzfunktionen (Z.B. Zugriffsbeschränkungen, Virtueller Speicher)