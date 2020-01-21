```
Assembler Tests Linux/32 Bit, Intel
===================================

C Programm:

#include <stdio.h>

int main()
{
	int i;
	for (i=0; i<10; i++)
		printf ("Hello, world!\n");
		
	return 0;
}

--> Compillieren mit gcc testprog.c -o testprog

--> Es wird im Folgenden von 32 Bit Code ausgegangen.
    64 Bit Code würde mit "-m64" erzeugt werden.

=====================================================================

Infos zur Datei anzeigen:
=========================

file filename
ldd filename

=====================================================================

objdump:
=======

objdump -D filename | grep -A20 main.:

--> Disassemblieren
--> Nur die 20 Zeilen anzeigen, die dem regulärem Ausdruck "main" folgen.

080483b4 <main>:
 80483b4:	55                   	push   %ebp
 80483b5:	89 e5                	mov    %esp,%ebp
 80483b7:	83 e4 f0             	and    $0xfffffff0,%esp
 80483ba:	83 ec 20             	sub    $0x20,%esp
 80483bd:	c7 44 24 1c 00 00 00 	movl   $0x0,0x1c(%esp)
 80483c4:	00 
 80483c5:	eb 11                	jmp    80483d8 <main+0x24>
 80483c7:	c7 04 24 b4 84 04 08 	movl   $0x80484b4,(%esp)
 80483ce:	e8 1d ff ff ff       	call   80482f0 <puts@plt>
 80483d3:	83 44 24 1c 01       	addl   $0x1,0x1c(%esp)
 80483d8:	83 7c 24 1c 09       	cmpl   $0x9,0x1c(%esp)
 80483dd:	7e e8                	jle    80483c7 <main+0x13>
 80483df:	b8 00 00 00 00       	mov    $0x0,%eax
 80483e4:	c9                   	leave  
 80483e5:	c3                   	ret    
 80483e6:	90                   	nop
 80483e7:	90                   	nop
 80483e8:	90                   	nop
 80483e9:	90                   	nop
 80483ea:	90                   	nop


--> ganz links:		Speicheradressen, max 32 Bit, also 2^32 Adressen
--> ganz rechts: 	Assemblersprache (einzelne Mnemonics)
--> Mitte: 			Hex Darstellung des Maschinencodes, z.B. 
					Adresse  80483e5:	c3 	für "ret"
					
--> 1-zu-1 Beziehung zwischen Mnemonics und Code.
					
--> Info: Darstellung in GNU Style. Intel Style mann mit 
    "-M intel" gewählt werden:

080483b4 <main>:
 80483b4:	55                   	push   ebp
 80483b5:	89 e5                	mov    ebp,esp
 80483b7:	83 e4 f0             	and    esp,0xfffffff0
 80483ba:	83 ec 20             	sub    esp,0x20
 80483bd:	c7 44 24 1c 00 00 00 	mov    DWORD PTR [esp+0x1c],0x0
 80483c4:	00 
 80483c5:	eb 11                	jmp    80483d8 <main+0x24>
 80483c7:	c7 04 24 b4 84 04 08 	mov    DWORD PTR [esp],0x80484b4
 80483ce:	e8 1d ff ff ff       	call   80482f0 <puts@plt>
 80483d3:	83 44 24 1c 01       	add    DWORD PTR [esp+0x1c],0x1
 80483d8:	83 7c 24 1c 09       	cmp    DWORD PTR [esp+0x1c],0x9
 80483dd:	7e e8                	jle    80483c7 <main+0x13>
 80483df:	b8 00 00 00 00       	mov    eax,0x0
 80483e4:	c9                   	leave  
 80483e5:	c3                   	ret    
 80483e6:	90                   	nop
 80483e7:	90                   	nop
 80483e8:	90                   	nop
 80483e9:	90                   	nop
 80483ea:	90                   	nop
 
 
 --> Wichtiger Unterschied Intel Style zu GNU Style:
 
 	Intel:		operation <ziel>,<quelle>
 	GNU:		operation <quelle>,<ziel>
 	
 	GNU Syntax lässt sich auch immer gut an den "%" und "$" Zeichen erkennen:
 	
	80483df:	b8 00 00 00 00       	mov    $0x0,%eax
	80483df:	b8 00 00 00 00       	mov    eax,0x0
 
=====================================================================
 
 
Register:
=========

Erste 4 Allzweck-Register

EAX		Akkumulator-Register
ECX		Zähler-Register
EDX		Daten-Register
EBX		Basis-Register

Nächste 4 Allzweck-Register  ("Zeiger", Indizes)

ESP		Stack Pointer		--> Zeigt auf 32 Bit Adresse
EBP		Base Pointer		--> Zeigt auf 32 Bit Adresse
ESI		Source Index		--> Für Lese-/Schreibinstruktionen
EDI		Destination Index	--> ""


EIP		Instruction Point Register
		--> Zeigt auf die aktuelle Instruktion
		--> Es wird von einer nicht-linearem Abarbeitung ausgegangen
		
EFLAGS	Mehrere Bit-Flags für Vergleiche und Speichersegmentierung
		(Kann meist ignoriert werden)
	
	
=====================================================================

		
Debuggen:
=========

gcc -g -o testprog testprog.c

gdb -q testprog

--> Intel Syntax aktivieren:
    set disassembly intel
    (Kann auch in die .gdbinit eingetragen werden)

--> Breakpoint setzen

(gdb) break main
Breakpoint 1 at 0x80483bd: file testprog.c, line 6.

--> Starten

(gdb) run

--> Register anzeigen
    ("info registers", oder "i r")

(gdb) info registers
eax            0xbffff444	-1073744828
ecx            0x35db99d2	903584210
edx            0x1	1
ebx            0x8c5ff4	9199604
esp            0xbffff370	0xbffff370
ebp            0xbffff398	0xbffff398
esi            0x0	0
edi            0x0	0
eip            0x80483bd	0x80483bd <main+9>
eflags         0x282	[ SF IF ]
cs             0x73	115
ss             0x7b	123
ds             0x7b	123
es             0x7b	123
fs             0x0	0
gs             0x33	51


--> EIP zeigt derzeit auf: 0x80483bd
	
	Seperat anzeigen: "i r eip":
	
	(gdb) i r eip


eip            0x80483bd	0x80483bd <main+9>


--> Code disassemblen

(gdb) disassemble main
Dump of assembler code for function main:
   0x080483b4 <+0>:	push   %ebp
   0x080483b5 <+1>:	mov    %esp,%ebp
   0x080483b7 <+3>:	and    $0xfffffff0,%esp
   0x080483ba <+6>:	sub    $0x20,%esp
=> 0x080483bd <+9>:	movl   $0x0,0x1c(%esp)
   0x080483c5 <+17>:	jmp    0x80483d8 <main+36>
   0x080483c7 <+19>:	movl   $0x80484b4,(%esp)
   0x080483ce <+26>:	call   0x80482f0 <puts@plt>
   0x080483d3 <+31>:	addl   $0x1,0x1c(%esp)
   0x080483d8 <+36>:	cmpl   $0x9,0x1c(%esp)
   0x080483dd <+41>:	jle    0x80483c7 <main+19>
   0x080483df <+43>:	mov    $0x0,%eax
   0x080483e4 <+48>:	leave  
   0x080483e5 <+49>:	ret    
End of assembler dump.

--> Vor der Adresse, auf die EIP zeigt, steht der Funktionsprolog.
    Vom Compiler generiert, um den Speicher für die lokalen 
    Variablen vorzubereiten.

=====================================================================

Etwas Assembler lesen
======================

Mnemotics sind üblicherweise recht intuitiv, z.B.:

mov		Bewegen von Quelle zu Ziel
sub		Subtrahieren
inc		Inkrementieren
cmp		Compare
jle		Jump if less than or equal to
jump	Unbedingter Sprung

--> Beispiel:

   0x080483d8 <+36>:	cmpl   $0x9,0x1c(%esp)
   0x080483dd <+41>:	jle    0x80483c7 <main+19>
   
   Das Verhalten kann auch schön gezeigt werden, wenn 
   man mit "n" den Code durchläuft und immer den aktuellen
   Code mit "disassemble main" anzeigen lässt.

=====================================================================
   
Examine
=======

Adresse im Speicher anschauen. Gängige Darstellungsarten:

o	Oktal
x	Hex
u	Basis 10
t	binär

Beispiel:

(gdb) i r eip
eip            0x80483bd	0x80483bd <main+9>
(gdb) x/x $eip
0x80483bd <main+9>:	0x1c2444c7
(gdb) x/x 0x80483bd
0x80483bd <main+9>:	0x1c2444c7

Es können auch mehrere Elemente an einer Zieladresse untersucht werden:

x/12x $eip


Achtung: Datenwort
==================

Ein Datenwort (Wort) ist die Grundverarbeitungsgröße eines Computers, d.h. die Größe des Wortes in Bit entspricht der Angabe der Busbreite (Wortbreite/Wortlänge).

Neben der größtmöglichen Zahl, die in einem Rechenschritt verarbeitet werden kann, bestimmt die Wortlänge vor allem die Größe des direkt adressierbaren Speichers.

Aus historischen Gründen (Gewohnheit, aber vor allem Kompatibilität) wird auf x86-Systemen ein Wort mit 16-Bit, wie aus Zeiten des 8086, definiert. Den eigentlich erwarteten 4 Byte Wert definiert man dann als Doppelwort (DWORD, Langwort/LONG). 

Vgl. auch Programmiersprache C, Definition int und long und pointer, sowie deren Größe auf 32-Bit und 64-Bit Maschinen:

#include <stdio.h>
int main() {
		/* Ausgaben auf einem 64-Bit Linux/Mac System, z.B.: 
		    Integer: 4 Byte
		    Integer* 8 Byte
		   
		    Damit kann auf 64-Bit Systemen eine Integer Adresse auch nicht 
		    in einem Integer gespeichert werden...
		    
		    Ausgabe auf einem 64-Bit Windows System
		    Integer: 4 Byte
		    Integer* 4 Byte
		*/
        printf("Size of Integer: %d Byte", sizeof(int));
        printf("Size of Integer*: %d Byte", sizeof(int*));
}


Achtung: Endianess
==================

Beispiel:

x/8xb $eip
und
x/8xh $eip



Speichersegmentierung
=====================

Ein Prozess im Speicher wird in folgende Segmente eingeteilt:

Hohen Adressen
**************
Stack-Segment			--> u.a. lokale Variablen
//
// Freier Speicher
//
Heap-Segment			--> dyn. allokierte Speicher
Daten-Segment			--> initialisierte globale u. statische Variablen
BSS-Segment				--> uninit. Gegenstücke
Text-Segment			--> Programm-"Text" (Code)
**************
	Niedrigen Adressen

Stack und Stackframe
====================


Register ESP		Speichert die Adresse, an der der Stack endet.
					--> Ändert sich ständig, wenn Elemente hinzugefügt
						und entnommen werden.
					--> Daher ist es auch sinnvoll, dass die Größe des 
						Stacks nicht fest ist.
						
Register EBP		Auch Framepointer (FP) oder Local Base (LB) genannt
					--> Dient der Referenzierung der lokalen Variablen 
						im aktuellen Stackframe
						
Stackframe			Der Stack enthält ein bis mehrere Stackframes
					--> Enthält: 
					  - übergebene Variablen
					  - lokalen Variablen
					  - und zwei Zeiger:
					  	---> Rücksprunadresse 
					  	  -> letzte Wert von EIP+1
					  	  -> Sonst wüssten wir ja nicht, wo wir nach dem 
					  	  	Ende des Funktionsaufrufes weiter machen wollen...
					  	---> Enthält den vorherigen Wert von EBP
					  		(also den EBP des Stackframes der aufrufenden
					  		Funktion zu der nun zurückgekehrt werden soll...)
					  		Der Wert wird SFP genannt (Safe Frame Pointer)
					  		
Hier nochmal in der chronologischen Abfolge:

- Parameter werden in umgekehrter Reihenfolge auf den Stack kopiert

- Nun folgt der Funktionsaufruf mit "call"
  -> Rücksprungadresse auf den Stack retten
  -> Sprung an den Anfang der aufzurufenden Funktion
  -> Sicherung des akt. Wertes von EBP auf den Stack (SFP)
  -> Aktuelle Wert von ESP wird nach EBP kopiert um den neuen 
     Framepointer festzulegen
					  		
Es gibt sich dadurch folgender Aufbau eines Stackframes

Niedrigen Adressen

	(Anfang des Stacks)
	...
	buffer
	flag
	Safe Frame Pointer (SFP)		<----- Framepointer (FP) / EBP
	Rücksprung-Adresse
	a
	b
	c
	d
	(Ende des Stacks)
Hohe Adressen

Nützliche Funktionen im GDB:

info frame
info args
info locals

bt




Virtuelle Speicher-Verwaltung
-----------------------------

(Es geht um virtuellen Speicher, nicht um virtuelle Verwaltung (-; ... !!!!! )


Virtueller Speicher ist ein ein vom reellem Speicher getrennter Adressraum.


Das OS stellt dem Prozess (und auch dem Programmierer) einen scheinbar zusammenhängenden lokalen Speicher zur Verfügung.

In Wirklichkeit besteht dieser Speicher aus einzelnen Pages (Seiten, Kacheln, ...) 

Page: Fest definierte Größe innerhalb des virtuellen Adressraums
      Die Pages des virtuellen Adressraums werden auf physikalische Pages abgebildet.
      
      Physikalische Pages können im phys. RAM, oder ausgelagert auf der Festplatte liegen (Swapping)
      
      Das Mappen der Pages geschieht (idR.) mit Hilfe der MMU
      (Memory Management Unit)
      
      
Seiten-Tabelle: Zuordnungstabelle virt. Pages zu phys. Pages

Swapping: Auslagerung von Pages in ein Dateisystem/Swap-Datei
		  Dadurch kann einem Prozess mehr Speicher zugesichert werden, als im RAM physik. vorhanden ist.
		  --> Achtung: Der Zugriff auf die Festplatte ist im Vergleich zum RAM Zugriff quälend langsam!!
		  
		  Je Anwendungszweck gibt es verschiedene Empfehlungen zum Umgang mit Swapping.
		  
		  Und es existieren eben eine Reihe verschiedener Abbildungsstrategien.
		  Die Frage ist: Wann wird eine Page ausgelagert. Prinzipiell gibt eher 
		  pragmatische Ansätze oder solche, die die Priorität eines dazugehörenden Prozesses oder die Frequenz der Änderung auf einer Page mit bewerten.
		  
		  
Verwaltungsstrategie für Pages:

Auch hier gibt es verschiedene Ansätze. Beispiel:

Freie Pages als verkettete Liste Nutzen. D.h. in jeder freien Page steht die Nr. der nächsten Kachel und 0 am Ende der Liste.

In der Regel gibt es im System zwei Funtionen. Eine zum Anfordern, eine zum Freigeben der Pages.

Fragmentierung:

Je größer die Pages, desto eher entstehen nicht nutzbare Lücken.
Je kleiner die Pages, desto mehr Aufwand (häufigeres Mappen)
Die gewählte Page Größe ist damit in Abhängigkeit zu bringen zwischen Anzahl der Wechsel und dem Einsatz des Systems/der Programme

Die Ansätze zur Optimierung reichen (neben der Anpassung der Pagegröße) von "wir lassen Fragmentierung" zu bis zu "wir bauen einen Aufwändigen Defragentierungs-Algorithmus"...
```



