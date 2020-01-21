# Geschichte und Grundbegriffe der Programmiersprachen
    
(Sie sollten einige Programmiersprachen nennen können, die genauen Jahreszahlen sind nicht prüfungsrelevant)
    
1943 - Plankalkül (Konrad Zuse, Design - aber damals nicht implementiert)
1955 - Fortran
1958 - Lisp
1959 - Cobol
1972 - C
1985 - C++
1995 - Java
...
    
Paradigmen
    
* Imperativ
* Problemorientiert
* Strukturiert und prozedural
* Modular
* Objektorientiert
* Deklarativ
* Funktional
* Logisch
* Nebenläufig
* Universell
* Domänenspezifisch
...
    
Imperativ: Bei der Programmentwicklung wird im Quellcode festgelegt, was in welcher Reihenfolge und wie zu tun ist. Die Steuerung erfolgt durch Kontrollstrukturen (z. B. Sequenz, Wiederholung, Verzweigung).
    
Deklarativ: Es wird bei der Programmentwicklung festgelegt, Was zu berechnen/zu tun ist - aber nicht Wie. Z.B. funktionale Sprachen, logische- und Abfragesprachen.
    
Paradigmen in der Geschichte der Softwareentwicklung
    
## Erste Rechenmaschinen
    
Kein problemorientierter Ansatz bei der Softwareentwicklung, sondern ein maschinenorientierter Ansatz.
    
Bei der der Softwareentwicklung musste die innere Struktur des Rechners dem Entwickler genau bekannt sein.
    
## Assembler Sprachen
    
Der Einsatz von Assemblersprachen führte eine erste Abstraktion ein, da anstelle von Bitmustern nun mnemotechnische Befehle zum Einsatz kommen.
    
Auch wurden Unterprogrammmechanismen/Subroutinen eingeführt um Code zu kapseln.
    
Nachteile:
    
- Nicht Parameterübergabe
- Keine Rückgabewerte
- Keine lokalen Daten
    
Subroutinen sind daher nicht ohne Anpassung unmittelbar wiederverwendbar.
    
## Problemorientierte höhere Sprachen
    
Vorteile:
    
- Einfache Portierbarkeit, da hohe Unabhängigkeit von der darunter liegenden Maschine.
- Gute Lesbarkeit und damit bessere Wartbarkeit
- Hohe Effizienz bez. der Lösung des zugrunde liegenden Problems
    
## Prozeduren
    
Überführung des Subroutinenprinzips und Erweiterung der Prozeduren zu echten Funktionen mit Rückgabewerten, Parameterübergabe und lokalen Variablen.
    
Probleme:
    
- Nicht gänzlich Nebeneffektfrei. Z.B. kann die Kapselung der Funktion "aufgeweicht" werden, indem von innerhalb der Funktion auf globale Variablen zugegriffen wird. Guter Stil ist damit nur mit Disziplin erreichbar.
- Bei großen Projekten zeigte sich, dass die Erwartungen bez. Wiederverwendbarkeit von Code und Wartbarkeit nicht immer erreicht wurden.
    
## Module
    
Idee: Trennung der Aufgabenstellung in kleinere abgekapselte Teile; Information Hiding
    
Die Konsequente Umsetzung bedeutet, dass man weitgehend voneinander unabhängige Module entwickelt. Es soll keine Kommunikation über globale Variablen mehr möglich sein.
    
Jedes Modul besteht aus einer internen Implementierung, die nach außen nicht sichtbar ist. Nur eine exakt definierte Schnittstelle ist von außen sichtbar.
    
Modularer Entwurf:
    
- Welche Daten und Aufgabenteile gehören zusammen?
- Welche Schnittstellen müssen nach außen hin definiert werden?
- Welche Aufgaben werden ggf. später wieder erwartet?
    
## Objektorientierte Programmierung
    
Idee: Zusammenfügen von Daten und Funktionen. Einführung von Klassen und Objekten durch eine Orientierung am "täglichem Leben".
    
Klasse: Allgemeine Beschreibung, z.B. "Person". Eine Klasse beschreibt und kapselt Eigenschaften (Attribute) und Methoden (Funktionen).
    
Objekt: Eine reale Ausprägung (Instanz/Exemplar) z.B. einer Personen Klasse. D.h. z.B. ausgehend von der allgemeinen Beschreibung in der Personen-Klasse können beliebige Personen-Objekte im Speicher angelegt werden und deren Eigenschaften (beispielsweise Vorname, Nachname) ausgelesen und geändert werden, sowie deren Methoden (beispielsweise laufen, arbeiten, schlafen) aufgerufen werden.
    
Vererbung: Von einer Klassen können weitere Unterklassen abgeleitet werden. Z.B. eine spezielle Klasse "Chef" von der allgemeineren Klasse "Person". Die Klasse "Chef" erbt damit alle Attribute und Mehoden der Ober-/Elternklasse. Die neue Klasse "Chef" kann dann entsprechend neue zusätzliche Eigenschaften besitzen oder neue Methoden ausprägen (z.B. eine Methode "anweisung_geben") oder vorhandene Methoden überschreiben.
    
Datenkapselung: Nur öffentlich gemachte Methoden und Attribute sind von außerhalb eines Objekts ansprechbar.
