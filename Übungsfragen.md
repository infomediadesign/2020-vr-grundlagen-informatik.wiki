# Übungsfragen

Die Übungsfragen werden ständig erweitert. Wenn Ihnen eine gute Frage einfällt, kann diese gerne hier aufgenommen werden. Für Wissensfragen sollten Sie in einem Satz eine grundlegende Definition des Wissensbereichs geben können.

Für Verständnisfragen benötigen Sie ein prinzipielles Verständnis der Thematik. Sie sollten die Frage in ein bis zwei Sätzen beantworten können. Es geht nicht darum, hier umfangreiches technisches Detailwissen zu präsentieren.

Anwendungsfragen betreffen die praktische Anwendung z.B. eines Werkzeugs. Sie sollten z.B. die notwendigen Befehle inkl. der benötigten Parameter wiedergeben können.

Es besteht kein Anspruch darauf, dass diese Übungsfragen den thematischen Umfang der Prüfung gänzlich erschließen.


Stand: 29. Januar 2020

## Programmausführung und Hardware

* Wozu dient der [Programmzeiger (auch Programmzähler, Befehlszähler, engl. program Counter)](https://de.wikipedia.org/wiki/Befehlszähler) der CPU.
* Wozu dient das [Programmstatuswort (auch Statusregister, Zustandsregister, engl. condition code register (CCR))](https://de.wikipedia.org/wiki/Statusregister) CPU.
* Wozu dient der [Stackpointer (auch Stackregister)] (https://en.wikipedia.org/wiki/Stack_register) CPU.
* Zeichne und beschrifte den prinzipiellen Aufbau eines von [Von Neumann Rechners](https://de.wikipedia.org/wiki/Von-Neumann-Architektur)
* Zeichne und beschrifte eine CPU ink. Leit- und Rechenwerk.
* Was ist der Aufbau des Adressbusses, sowie des Datenbusses in einem Von Neumann Rechner?
* Beschreibe die einzelnen Schritte des [Befehlszyklus (Fetch-Execute Cycle)](https://de.wikipedia.org/wiki/Befehlszyklus) einer CPU. 
* Nenne drei Operationstypen für Maschinenbefehle.
* Was ist eine Adresse in einem Rechner?
* Was ist der Adressraum eines Rechners?

## Wissensfragen

Definiere die folgenden Begriffe:

* ~~OSI-Modell~~
* TCP/IP Stack
* TCP, UDP, IP
* Anwendungsschicht/Anwendungsschichtprotokoll
* Transportschicht
* ~~Netzwerkschicht~~
* IPv4 Adresse
* Loopback-Adresse (Localhost, also 127.0.0.1)
* Statische IP Adresse
* Dynamische IP Adresse
* ~~DHCP, DNS~~
* Portnummer
* Broadcastadresse
* ~~Hostname/Domainname~~
* ~~Nameserver~~
* ~~Netzwerkklassen A-C (Bereiche)~~
* ~~Bereiche für nicht-öffentliche IP Adressen~~
* ~~Hub, Switch, Router, Gateway~~
* Ablauf socketbasierten Client-Server Anwendung
* Ablauf HTTP Request
* HTTP Status Code (200, 404, 500)
* Nenne 3 Anwendungsschichtprotokolle (z.B. HTTP, SSH, FTP, SMTP, ...)

* Assembler, Assemblercode
* Maschinensprache/Maschinencode
* Hochsprache
* ~~Compiler, Cross-Copiler, Transpiler~~
* ~~Interpreter~~
* ~~Bytecode-Interpreter~~
* ~~Bytecode~~
* CPU
* Bussystem
* Arbeitsspeicher
* Datentyp
* int (Integer)
* Byte
* Stacksegment, Heapsegment, Codesegment, Data/BSS-Segment
* Scope einer Variablen
* Lokale/Globale Variable
* Konstante
* Deklaration einer Variablen
* Definition einer Variablen
* Mehrbytezeichen
* Prozedur
* Funktion
* Parameter
* Rückgabewert
* Rekursion
* Reallokation/Reallozieren (Beim Linkvorgang)
* Linker
* Unterprogramm
* Funktion
* Methode
* Parameter
* Rückgabewert
* Aufrufkonvention
* Register
* Stackframe
* ~~Scanner~~
* ~~Parser~~
* ~~Lexikalische, syntaktische u. semantische Analyse~~
* DLL, SO (Shared Object)
* dynamisch nachladbare Bibliothek
* dynamische Bibliothek
* statische Bibliothek
* ~~Plugin~~
* ~~Optimierungsphase~~
* ~~Codeerzeugung~~
* Prozess
* ~~Thread~~
* Multiprozessing, ~~Multithreading~~
* Virtueller Adressraum
* ~~MMU~~
* Umgebungsvariable
* System-Call (Systemaufruf)

## Verständnisfragen

* Wie lässt sich ein multiclient-fähiger Socket-Server implementieren (Bsp. fork/exec)
* ~~Vergleichen Sie pipes und Sockets als Methode zur Interprozesskommunikation~~
* ~~Vergleichen Sie Shared-Memory und Sockets als Methode zur Interpresskommunikation~~
* Gegeben sei das Netzwerk 192.168.7.0/24 - welches ist die erste, welche die letzte IP Adresse im Netz, welches ist die Broadcast-Adresse des Netzwerks? (In der Klausur wird der Host Bereich bekannt gegeben...)
* ~~Wie viel Bit stehen im Host-ID Bereich einer Klasse A IPv4 Adresse zur Verfügung?~~
* ~~Wie viel Bit stehen im Host-ID Bereich einer Klasse B IPv4 Adresse zur Verfügung?~~
* ~~Wie viel Bit stehen im Host-ID Bereich einer Klasse C IPv4 Adresse zur Verfügung?~~
* Gegeben sei die IP Adresse 192.168.0.1 Subnetzmaske 255.255.255.0
  * ~~Handelt es sich um eine private, oder öffentliche IP Adresse?~~
  * Zu welchem Netzwerk gehört die Adresse? 
  * ~~Wie ist der Host-IP Bereich des zugehörigen Netzes?~~
  * Welches ist die erste/letzte Adresse, welches die Broadcast Adresse des Netzes
* Beschriften Sie nachfolgendes Netzdiagramm. Achtung: Router haben 2 IP Adressen. 
  * Für das interne Netzwerk ist ein beliebiges Klasse C Netz zu nehmen, die höchste IP im Netz soll dem Router zugeordnet werden. Geben Sie neben der IP auch die Subnetzmaske an.
  * In der DMZ stehen folgende IP's zur Verfügung: 193.197.74.49 bis 193.197.74.55 Die Netzmaske ist vorgegeben mit 255.255.255.253
* Beschreibe den Ablauf einer HTTP Anfrage (Request-Response Zyklus) (---> [Vgl. Beispiel](https://github.com/infomediadesign/2020-vr-grundlagen-informatik/wiki/HTTP) )
* Ordne den CRUD Operationen die HTTP Äquivalente zu (z.B. Create -> POST, Read -> GET)
* TCP/IP Stack zeichnen/beschriften können


```
              XXXXX XXXXX XX
             XX   XX        XX
          XX X              XX
          X     X            X
          XXXX   XXXX        X
            XX             XXX
            X       X       X
             XX X X +X X X XX
                    |
                    |
                    |
                 +-------+
                 |       |
                 |       |  Externer Router
                 |       |
                 |       |
                 +-------+
                     |
                     |
                     |
                     |
     +--------------------------------------------------+
            |                            |
            |                            |
        +------+                      +-------+
        |      |                      |       |  Web-Server        DMZ
        |      | Interner Router      |       |
        |      |                      |       |
        +------+                      +-------+
            |
            |
            |
       +---------------------------------------------+
                     |                    |
                     |                    |
                  +-------+           +-------+
                  |       |           |       |                    LAN
                  |       |           |       |
                  |       |           |       |
                  +-------+           +-------+
```

* ~~Was ist historisch betrachtet der Hintergrund der Einführung von Hochsprachen, bzw. sogenannter problemorientierter Sprachen?~~
* Wie unterscheiden sich Assemblercode und Hochsprachencode voneinander?
* Was ist der Unterschied zwischen einem Compiler und einem Interpreter?
* ~~Warum lässt sich beim Disassemblieren eines Maschinencodeprogramms nicht eins zu eins der original C Code wieder herstellen?~~
* ~~Warum gibt es in Maschinensprache keine Variablen?~~
* Erläutern Sie den Ablauf der Befehlsausführung einer CPU.
* Welche Segmente gehören zu einem laufenden Programm?
* Erklären Sie: Welche Segmente eines Programms haben eine feste, welche eine dynamische Größe und warum?
* ~~Was passiert, wenn der gesamte Speicher durch Stack und Heap "aufgebraucht" ist?~~
* Was bedeutet "last-in first-out"?
* Wie unterscheiden sich Call-by-Value und Call-by-Reference/Kopie des Zeigers (Adresse) bei der Parameterübergabe
* Wie ist ein Stackframe aufgebaut?
* Erklären Sie den Ablauf eines Funktionsaufrufs aus Maschinensicht (Übergabe der Parameter über den Stack).
* Wozu dient der Framepointer?
* Wozu dient der Stackpointer?
* Wozu dient der Instruktionspointer (Program Counter)?
* Welche Vor- und Nachteile hat die Parameterübergabe über Register?
* Wozu dienen Unterprogramme (Funktionen, bzw. Methoden in OOP) in Hochsprachen vor allem?
* Was ist die Aufgabe des Linkers?
* Wie unterscheidet sich eine Objektdatei zu einem ausführbarem Programm?
* Wie unterscheidet sich eine Objektdatei zu einer statischen Bibliothek (Link-Library)?
* Wie unterscheiden sich statische und dynamische und dynamisch nachladbare Bibliotheken?
* Gibt es auf Maschinenebene "Variablen"? Warum?
* ~~Erklären Sie die prinziepiellen Aufgaben eines Scanners (ggf. an Beispielen).~~
* ~~Erklären Sie die prinziepiellen Aufgaben eines Parsers (ggf. an Beispielen).~~
* ~~Erklären Sie an einem Beispiel: Was macht der Compiler in der Codeoptimierungsphase?~~
* ~~Was macht ein Interpreter anstelle der Codegenerierung?~~
* Welche Vor- und Nachteile haben statische gegenüber dynamische Bibliotheken?
* ~~Wie unterscheiden sich Prozesse und Threads voneinander?~~
* ~~Welche Vorteile haben Threads gegenüber Prozessen? (Und umgekehrt)~~
* ~~Wie unterscheiden sich kernelbasierte gegenüber userspcacebasierten Threads?~~
* ~~Erklären Sie das Lost-Update Problem an einem Beispiel.~~
* ~~Erklären Sie das Inconsistent-Read Problem an einem Beispiel.~~
* Welche Prozess-/~~Threadzustände~~ gibt es?
* Wie unterscheidet sich nicht verdrängendes von verdrängendem Multitasking?
* Erklären Sie Round-Robin Scheduling (Graphik)
* Was gehört alles zu einem Kontext eines Prozesses?
* Welche Eigenschaften übernimmt ein Kindprozess in unixartigen Systemen von seinem Elternprozess?
* Wie funktioniert die Prozesshierarchie unter UNIX/Linux?
* Wozu gibt es virtuelle Adressräume?


## Anwendungsfragen

* Listen Sie in einer gängigen Linux/Unix Kommandozeile den Inhalt des aktuellen Verzeichnisses auf.
  * `ls`
* Kompilieren Sie auf der Kommandozeile mit dem GCC Compiler die Datei `main.c` - der Name der ausführbaren Datei soll `meinprogramm` heißen.
  * gcc main.c -o meinprogramm
* Eine Datei hat die Benutzerrechte `r-xr-x---` - darf der Eigentümer der Datei diese ausführen?
  * Ja, das zeigt das erste `x`an. Die ersten drei Zeichen geben die Berechtigung für den Benutzer an.
* Schreiben Sie ein einfaches C Programm. Erstellen Sie 2 Integer Variablen mit beliebigen Werten.

```C
int main(void) {
  int a = 3;
  int b = 7;
}
```

* Geben Sie ein praktisches Beispiel und **erklären** Sie, wo Sie auf die Bytereihenfolge bei der Softwareentwicklung achten müssen.
  * Die Bytereihenfolge kann zu einem Problem werden, wenn Daten zwischen verschiedenen Architekturen ausgetauscht werden.
  * Z.B. Motorola 68K zu Intel
  * Tritt nur auf, wenn tatsächlich Daten gelesen werden, die aus mehr als einem Byte bestehen. Z.B. Datentyp int, oder auf Mehrbyte Textdarstellung (UTF-8)
  * Beispiel: Lesen einer Datei, in die Werte in Big-Endian vorliegen. Die Bytereihenfolge muss vor der Nutzung der Daten beim Einlesen auf dem Zielrechner geändert werden.
* Eine Funktion in C/C++ soll keinen Rückgabewert haben. Wie lautet hierzu das Schlüsselwort?
  * `void`
* Unter welchen Umständen können Variablennamen (in C/C++) mehrfach vergeben werden?
  * Nur bei lokalen Variablen. Bei globalen Variablen/Konstanten würde es zu einem Namenskonflikt kommen.
* Was führte zu der Einführung von Prozeduren und Funktionen in Programmiersprachen?
  * Die Notwendigkeit komplexe Programm zu strukturieren.
* `goto` kann zu unleserlichen und damit schwer wartbaren und fehleranfälligem Code führen und sollte daher i.d.R. vermieden, bzw. nur sehr bewusst eingesetzt werden. Wieso?
  * Das "Hin- und Herspringen" im Code verhindern die Modularisierung/Strukturierung. Man könnte z.B. auch einfach aus einer Funktion springen ohne korrekt aus dieser zurückzukehren.
  * Ist eher ein Problem alter Basic-Dialekte, bei denen oft ohne Prozeduren und ausschl. mit globalen Variablen programmiert wurde.
* Der Einsatz von globalen Variablen kann zu unleserlichen und damit schwer wartbaren und fehleranfälligem Code führen und sollte daher i.d.R. vermieden, bzw. nur sehr bewusst eingesetzt werden. Wieso?
  * Funktionen (über lokale Parameter) und Objekte (über Eigenschaften) kapseln Werte in einen Scope, d.h. sie sind nur dort existent und zugreifbar.
  * Dies reduziert die Fehleranfälligkeit, bei globalen Variablen (insbes. wenn diese gleichzeitig für mehrere Zwecke verwendet werden besteht die Fehleranfälligkeit durch die Frage, welche Variable zur aktuellen Zeit welchen Wert beinhalten (sollte), wer diese ändert (ggf. auch paralleler Zugriff bei Threads), bzw. nicht ändern darf; Die Fehleranfälligkeit entsteht daher auch durch Erhöhung der Komplexität.
* Nennen Sie Beispiele für den Einsatz von statischen, dynamischen und dynamisch nachladbaren Bibliotheken. Begründen Sie.
  * Statisch: Keine Abhängigkeiten zu anderen Bibliotheken. Es muss daher nur ein Binary weitergegeben werden; Versionskonflikte können damit vermieden werden. Da statisch gelinkt ist die Datei allerdings wesentlich größer.
  * Dynamisch: Kleinere Datei, Bibliotheken müssen beim Start vorhanden sein. Wenn mehrere Programme eine Bibliothek nutzen, muss sie auf den meisten Systemen aber auch nur einmal im Speicher liegen. Patchen einfach möglich; nur eine DLL aktualisieren. 
  * Dynamisch nachladbar: Eine Möglichkeit, einen Plugin-Mechanismus zu realisieren, die Plugin-Schnittstelle kann z.B. auch Drittanbietern zugänglich gemacht werden.
* Wozu dienen Funktionsprototypen in C/C++?
  * Vordeklaration von Symbolen. Ausführliche Antwort z.B. bitte der Definition bei Wikipedia entnehmen.
* Wieso müssen Sie vor der Verwendung einer Bibliotheksfunktion wie `printf` die Header Datei `stdio.h`einbinden?
  * Der Compiler linkt zwar standardmäßig gegen die Stanardbibliothek, die auch `printf` beinhaltet. Der Compiler benötigt allerdings eine Vordeklaration, d.h. die Information, über den Aufbau der Funktion. Die Funktion selber kann dann später compilliert werden.
* Welche Vor- und Nachteile hat statisches gegenüber dynamischem Linken?
  * Siehe oben.
* Warum kann das Kommando `ldd` nicht anzeigen, ob gegen eine Link-Bibliothek gelinkt wurde?
  * Statische Bibliotheken sind eigentlich nur eine Sammlung von Objektdateien. Sie werden direkt in das Executable eingebunden, wie auch bei einzelnen Objektdateien.
  * `ldd` kann somit gar keine "Bibliothekn" mehr sehen.
* Warum kann das Kommando `ldd` nicht anzeigen, ob ein Programm eine dynamisch nachladbare Bibliothek nutzt?
  * `ldd`zeigt nur an, welche dyn. Bibliotheken zum Programmstart benötigt werden. Ob und wann eine Software eine Bibliothek nachlädt ist eine Frage des Codes, nicht des Linkens.
* Warum kann ein Programm nicht starten, wenn es von einer auf dem System nicht vorhandenen dynamischen Bibliothek abhängig ist?
  * Das Executable beinhaltet Informationen, welche Bibliotheken zum Programmstart in den Speicher geladen sein müssen. 
  * Da die Anwendung von Funktionen dieser Bibliothek abhängt muss die Bibliothek demnach auch vorhanden sein/geladen werden.
* Warum bindet der GCC immer gegen die Standardbibliothek?
  * Weil so gut wie jedes Programm Funktionen daraus nutzt. Daher wird sie auch dynamisch gelinkt. D.h. sie muss nur einmal in den Speicher geladen werden.
* Warum bindet der GCC immer dynamisch gegen die Standardbibliothek und nicht statisch?
  * s.o.
* Wenn man statisch gegen eine Datei bindet, was passiert dann genau. (Wird nur die verwendte Funktion eingebunden, oder der gesamte Inhalt der Bibliothek?
  *  Teil der Übung. Bitte ausprobieren.
* Mit welchem GNU Tool können Sie eine Objektdatei, bzw. ein Programm disassemblieren?
  * `objdump`- Achtung unter MacOS u. Windows benötigen Sie i.d.R. andere Tools.
* Mit welchem GNU Tool können Sie aufzeigen, welche dynamischen Bibliotheken ein Programm benötigt?
  * `ldd`unter Linux.
* Wann wird eine dynamische Link-Library in den Speicher geladen?
  * Beim Start der Anwendung, wenn sie nicht bereits im Speicher liegt.
* Können mehrere Anwendungen die selbe Link-Library im Speicher nutzen?
  * Ja, genau dafür ist sie da.
* Ihre Anwendung nutzt dynamisch nachladbare Bibliotheken als Plugin-Mechanismus. Zeigt `ldd` diese an? Begründen Sie.
  * s.o.
* Wie wird (unter UNIX/Linux) prinzipiell eine statische Bibliothek erzeugt? Wie ist ihr Aufbau?
  * Zusammenfügen von Objektdateien in ein Archiv. Die Link-Library beinhaltet die einzelnen reallokierbaren Objektdateien.
* Wie könnten Sie einen Plugin-Mechanismus erstellen? (Gemeint ist, welche Bibliotheksart). Begründen Sie.
  * s.o.
* Wann würden Sie einen Cross-Compiler einsetzen?
  * Kompillieren einer Anwendung für eine andere Achitektur (CPU Typ und Betriebssystem), z.B. Linux für PPC. 
* Wie können Sie beim Erzeugen eines Kindprozesses in unixartigen Systemen zwischen Kind- und Elternprozess unterscheiden?
 * Der Rückgabewert von `fork`unterscheidet sich. Beim Kindprozess enthält er den Wert `0`beim Elternprozess einen Wert größer `0`. Dieser Wert entspricht der PID (Prozess-ID) des Kindprozesses. Bis auf diesen Wert unterscheiden sich sich die beiden Prozesse bez. ihres Codes und ihrer Daten nicht.
* Einem Programm können beim Start Parameter übergeben werden. Wozu? Wie greift man diese als Programmierer ab?
 * Über die Parameter kann z.B. das Verhalten der Anwendung beeinflusst werden.
 * Bsp: `ls` listet den Inhalt eines Verzeichnisses auf. Mit Parametern, z.B. `ls -la` ist die Ausgabe eine andere.
 * In C/C++ werden die Parameter der `main`-Funktion als Zeiger auf die einzelnen Zeihenketten (die Programmparemeter) übergeben.
* in C hat die main-Funktion einen Rückgabewert. Wozu? Wer kann das Ergebnis auswerten?
 * Der Elternprozess. So kann eine prinzipielle Rückmeldung des Statuses gegeben werden, z.B. "hat geklappt", oder "etwas hat nicht geklappt".
* Was ist die Ausgabe des untenstehenden Programms? Eklären Sie das Ergebnis (kann es in verschiedenen Varianten geben, z.B. auch als Referenzübergabe)
```C
void foo(int *i, int *j) {
   int t = *i;
   *i = *j;
   *j = t;
}

void main() {
   int a = 23, b = 47;
   printf("Zuvor -> a: %d, b: %d\n", a, b);

   swap(&a, &b);
   printf("Danach -> a: %d, b: %d\n", a, b);
}
```
