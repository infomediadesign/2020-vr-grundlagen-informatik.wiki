# Informatik- und Algorithmusbegriff
    
Informatik ist die Wissenschaft von der Darstellung und Verarbeitung symbolischer Informationen.
    
* Darstellung der Informationen als **Daten**.
* Verarbeitung der Informationen durch **Algorithmen**.
    

## Beispiele für Algorithmen
    
**historisch (Mathematik):**

Euklidischer Algorithmus
Sieb des Erathostenes
    
**Im Alltag:**
    
Bauanleitung
Kochrezept
    
**Informatik:**
    
Suchverfahren
Sortierverfahren
    

**Informelle Algorithmus Definition**
    
Ein Algorithmus ist eine Verarbeitungsvorschrift mit folgenden Eigenschaften:
    
Liegt in Form einer endlichen Beschreibung vor ("Finitheit").
Ist eindeutig ("Determiniertheit"), d.h. die Wirkung der Operationen und deren Reigenfolge ist eindeutig definiert (ggf. in Abhängigkeit von Eingabedten oder Zwischenergebnissen).
Nach endlich vielen Schritten ist ein Endzustand erreicht ("Terminierung").
    
**Kontrollstrukturen**
    
* Linearer Ablauf (Sequenz)
* Verzweigung (Alternative) und Zweifache Auswahl [Alternative Verzweigung]
* Verschachtelte Auswahl und Fallauswahl
* Wiederholung (Iteration)
* Abweisende (vorprüfende – kopfgesteuerte) Schleife
* Nicht abweisende (nachprüfende – fußgesteuerte) Schleife
* Endlosschleife und Aussprung
    
Zudem (keine Kontrollstruktur in dem verwendeten Sinne)
    
* Aufruf (Unterprogramm-, Prozedur-, Funktionsaufruf)
* Sprung (Goto) --> Explizite Sprünge kein Bestandteil der strukturierten Programmierung.
    
Vgl. auch Nassi-Shneidermann-Diagramme: http://de.wikipedia.org/wiki/Nassi-Shneiderman-Diagramm]
    
Beispiel: Fallauswahl - switch-case in C/C++
```c
switch (day)
  {
   case 1 : cout << "Sunday";
            break;
   case 2 : cout << "Monday";
            break;
   case 3 : cout << "Tuesday";
            break;
   case 4 : cout << "Wednesday";
            break;
   case 5 : cout << "Thursday";
            break;
   case 6 : cout << "Friday";
            break;
   case 7 : cout << "Saturday";
            break;
  default : cout << "Not an allowable day number";
            break;
  }
``` 

## Daten, Deklarationen, Grundtypen
    
### Konstanten und Variablen
    
Daten: Alle Größen, die ein Programm verarbeitet.
    
* Konstanten: Größen, deren Wert unveränderbar ist (Zahlenkonstanten, Zeichenketten)
* Variablen: Elemente, deren Wert sich im Programm verändern kann.
    
**Beispiel: Konstanten des Präprozessors**
```c
#define MAX   1000
#dedine MIN   0
#define TITEL "Hello, world!" 
```

**Beispiel: Konstanten in C**
```c
const int max = 1000;
```
 

**C Grunddatentypen (Auszug)**
    
In den meisten Programmiersprachen übliche skalare Datentypen sind:
    
**Integer**
* Teilbereich der ganzen Zahlen
* in C: int-Typfamilie:
* int, short, long, unsigned int, signed int, ...
    
**Real**
* Teilbereich der reellen Zahlen mit begrenzter Mantissenlänge
* im klassischen C: float, double
* ergänzend in ANSI-C: long double
    
**Boolean**
* Wahrheitswerte (wahr, falsch)
* kein vordefinierter Datentyp in C
* neu im C++ Standard: bool
    
**Char**
* (einzelne) Zeichen
* in C: char
        
Es gilt `char <= short <= int <= long`
    
Die tatsächliche Größe ist der Headerdatei `limits.h` zu entnehmen.
    
Zur Programmlaufzeit, kann die Größe mit "sizeof" ermittelt werden. Die Funktion gibt zurück, um welchen Faktor ein Typ größer als eine byte-Variable ist. Da "byte" meistens ein Byte belegt, stimmen die Werte zumeist überein.
    
An C99 werden auch weitere Ganzzahlentypen mit fest definierter Breite unterstützt, z.B. int_leastN_t für N: 8, 16, 32, 64 oder wchar_t.
    
Fehlt eine "signed", bzw. "unsigned" Angabe, ist die Variable vorzeichenbehaftet. Bei char ist dies allerdings implementierungsabhängig. Der Standard sieht nur vor, dass der Typ alle Zeichen des standart-Zeichensatzes aufnehmen muss (vgl. [1]).
    
(Auf Maschinen mit Darstellung von negativen Zahlen als Zweierkomplement, ist der negative Zahlenbereich um eins höher.)
    
Beispiel:
    
**Typ: char**
* Vorzeichenbehaftet: -128 bis 127
* Vorzeichenlos: 0 bis 255
    
Oder auch Boolsche Werte:
    
Mit dem C99-Standard wurde der boolsche Typ "_Bool" eingeführt, Werte: 0 (false) und 1 (true).
    
Klassischerweise wurden bisher häufig eigene Konstanten für boolsche Werte definiert:

```c
#define BOOL int
#define TRUE  1
#define FALSE 0
```
    
Weitere Informationen zu C Datentypen z.B. hier: http://openbook.galileocomputing.de/c_von_a_bis_z/005_c_basisdatentypen_001.htm#mjeda2957449ddc812dad62b400fe57752
