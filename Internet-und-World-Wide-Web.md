# Grundlagen des Internet und des Word Wide Web (Nicht technische Einführung)

Bei der Kommunikation zweier Rechner („Hosts“), wird der Prozess (d.h. das laufende Programm), welcher Dienste anbietet „Server“ genannt. Der Prozess, der diese Dienste in Anspruch nimmt wird „Client“ genannt.

Eine Serveranwendung ist z.B. ein Webserver, der eine Webseite anbietet, die durch einen Client, dem Webbrowser aufgerufen werden kann.

Jeder Rechner im Internet benötig eine eindeutige (nur einmal vorkommende) Nummer unter der er für andere Rechner erreichbar ist, die IP Adresse.

Beispiel für eine IPv4 Adresse: `193.197.74.53`

## Routing

Auch in lokalen Netzwerken, z.B. in Heimnetzwerken kommen IP Adressen zum Einsatz. Diese werden i.d.R. durch den „Router“ automatisch vergeben und dienen nur der internen Kommunikation im lokalen Netz. Bei den in Heimnetzwerken üblichen NAT-Routern sind die lokalen Rechner und Geräte nicht von „außen“ aus dem Internet erreichbar. 

Der Router stellt die Verbindung mit dem Netzwerk des Providers um damit den „Internetzugang“ her. Dafür bekommt der Router eine IP Adresse des Internetproviders zugeteilt. Der Router hat also zwei IP Adressen. Eine für die Kommunikation mit den Hosts im lokalen Netz und eine für die Kommunikation ins Internet.

## TCP Protokoll und Portnummern

Die Verbindung zweier Hosts findet über das IP Protokoll statt. Auf dem IP Protokoll aufbauend kommen Transportschichtprotokolle zum Einsatz, z.B. das „Transmission Control Protocol“ (TCP), welches eine zuverlässige Übertragung (alle gesendeten Daten kommen vollständig und in der richtigen Reihenfolge an und es gibt keine Duplikate) von Daten in beiden Richtungen zwischen Client- und Server ermöglicht.

Eine Serveranwendung ist auf einer IP Adresse unter einem bestimmten „Port“ ansprechbar. Das Port System ermöglicht es, unterschiedliche Serveranwendungen auf einer IP Adresse erreichen zu können. (Analogie: Mehrere Klingeln an einem Mehrfamilienhaus, ermöglichen den Zugang zu unterschiedlichen Wohnungen)

Der Port auf dem üblicherweise Webserver auf eingehende Verbindungen warten ist der TCP Port 80, bzw. der TCP Port 443 für verschlüsselte Verbindungen (HTTPS, siehe unten).

## Domainnamen

Für den Menschen einprägsamer als IP Adressen sind Host- und Domainnamen. 

Client- und Server kommunizieren aber immer über IP Adressen, d.h. es muss eine Namensauflösung durch einen Namensserver Domain Name System (DNS) erfolgen um die IP Adresse des anzusprechenden Hosts zu ermitteln.

Beispiel für einen Domainnamen:

`amazon.de`

Der letzte Abschnitt der Domain (z.B. „`de`“) ist die „Top-Level-Domain“ (TLD). Der zweite Abschnitt ist die „Second-Level-Domain“. Im Beispiel ist „`amazon`“ eine Subdomain der TLD „`de`“. Im gängigen Sprachgebrauch wird der Begriff Subdomain allerdings meistens in Verbindung mit einer dritten Ebene gebraucht, z.B.:

`heidelberg.example.org`

Der Vollständige Name einer Domain ist der sogenannte „Fully Qualified Domain Name“ (FQDN). Beim FQDN ist der linke Abschnitt keine Subdomain, sondern ein Hostname, z.B.

rechner1.heidelberg.example.org

Häufig haben bestimmte Dienste, wie beispielsweise ein Webserver per Konvention gebräuchliche Namen. Bei Webservern ist dies „`www`“, z.B.

www.example.org

Üblicherweise kann heutzutage „`www`“ bei der Eingabe in der Adresszeile des Webbrowsers weggelassen werden. D.h. wird kein FQDN eingegeben, wird durch das DNS System dennoch die IP des Webservers aufgelöst.

## Uniform Resource Locator (URL)

Ein URL identifiziert eindeutig auf eine bestimmte Ressource, z.B. eine Webseite auf einem Webserver.

Ein URL besteht aus zwei Teilen, einem Schema und einem Schema-spezifischen Teil. Für eine URL im WWW ist das Schema http, oder https (für verschlüsselte Verbindungen). (HTTP ist das Anwendungsschichtprotokoll, über das Webserver und Webclient über eine TCP Verbindung kommunizieren.)

Ein URL für eine Ressource auf einem Webserver kann z.B. sein:

`https://www.example.org:443/pfad/index.html`

"`:443`" gibt des Port des Webservers an. Der Nutzer muss diesen jedoch im Webbrowser nicht eingeben, ebenso, wie auch "`https://`" einfach ausgelassen werden kann.

„`/pfad/index.html`“ gibt den Pfad zu einer Ressource an. Dieser kann sich mit einer realen Verzeichnishierarchie und einer Datei „`index.html`“ decken, muss es aber nicht.
Ein URL im WWW sieht nach dem Pfad auch noch „Queries“ und „Fragmente“ zur genaueren Spezifizierung der Ressource an, auf die hier nicht weiter eingegangen wird. Auch könnte die URL noch einen Benutzernamen und Kennwort beinhalten, was aber aus Sicherheitsgründen i.d.R. nicht zu empfehlen ist.

## Das Hyptertext Transfer Protocol (HTTP)

Webserver und Webclient kommunizieren über das Das Hyptertext Transfer Protocol (HTTP), welches auf TCP aufbaut. Die Kommunikation folgt dabei folgendem Aufbau:

1. Aufbau einer TCP Verbindung vom Client zum Webserver
2. Anforderung der gewünschten Ressource über die bestehende Verbindung
3. Antwort des Servers mit einer Statusmeldung und ggf. Rücksendung der angeforderten Informationen.
4. Beenden der Verbindung.

Auch wenn mittlerweile mehrere Ressourcen über eine bestehende Verbindung angefragt werden können (z.B. Bilder, die auf einer Webseite angezeigt werden sollen können über diese Verbindung nachgeladen werden) ist HTTP nicht für dauerhafte Verbindungen entworfen worden. Es gibt keine „Sitzung“ auf HTTP Ebene. Jede Anfrage stellt eine von der vorherigen Anfrage unabhängige, neue Verbindung da.

Um eine Verbindung über mehrere Anfragen hinweg simulieren zu können, wurden „HTTP Cookies“ eingeführt. Hierbei schickt der Webbrowser dem Server mit jeder neuen Anfrage eine Cookie-Information, i.d.R. eine lange, eindeutige Nummer zu, mit der der Server den spezifischen Client wiedererkennen kann. Diese sogenannte Session-ID wird dem Client durch den Webserver bei der ersten Verbindung (bei der dem Server noch keine Session-ID zugeschickt wurde) zugeteilt. 

Auch wenn die Verwendung von Cookies Optional ist, sind sie eine zwingende Voraussetzung für die Nutzung vieler moderner Webanwendungen. Beispiel: Warenkorbfunktion in Shopsystemen.
