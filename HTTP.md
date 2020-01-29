# Hypertext Transfer Protocol (HTTP)

## Aufbau

Die Kommunikationseinheiten in HTTP zwischen Client und Server werden als Nachrichten bezeichnet, von denen es zwei unterschiedliche Arten gibt: die Anfrage (englisch Request) vom Client an den Server und die Antwort (englisch Response) als Reaktion darauf vom Server zum Client.

Jede Nachricht besteht dabei aus zwei Teilen, dem Nachrichtenkopf (englisch Message Header, kurz: Header oder auch HTTP-Header genannt) und dem Nachrichtenrumpf (englisch Message Body, kurz: Body). Der Nachrichtenkopf enthält Informationen über den Nachrichtenrumpf wie etwa verwendete Kodierungen oder den Inhaltstyp, damit dieser vom Empfänger korrekt interpretiert werden kann (→ Hauptartikel: Liste der HTTP-Headerfelder). Der Nachrichtenrumpf enthält schließlich die Nutzdaten. 

(Quelle: https://de.wikipedia.org/wiki/Hypertext_Transfer_Protocol)

## Beispiel

*Request*

```
GET /anzufragende/ressource.html HTTP/1.1
Host: www.example.com

```

*Response*

```
HTTP/1.1 200 OK
Content-Length: 1234
Content-Type: text/html

(Payload folgt hier, also Inhalt von /anzufragende/ressource.html)
```

## HTTPS

Agiert als zusätzliche Schicht zwischen TCP und HTTP.

1. SSL/TLS Protokoll: Geschützte Identifikation und Authentifizierung zwischen den Kommunikationspartnern.
   - Server und (seltener) Clientzertifikate möglich.
2. Erzeugung und Austausch eines symmetrischen Sitzungsschlüssels.
3. Verschlüsselung der Kommunikation mit Hilfe des Sitzungsschlüssels.


## Weitere Infos 

z.B. auf Wikipedia: https://de.wikipedia.org/wiki/Hypertext_Transfer_Protocol