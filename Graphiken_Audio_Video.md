# Darstellung von Graphiken, Audio und Video

## Bitweise Darstellung, monochrome Bilddarstellung

Beispiel:

`0 0 0 0 1 0
0 0 0 0 1 0
0 0 0 0 1 0
0 0 0 0 1 0
0 0 0 0 1 0
0 0 0 0 1 0
1 0 0 0 1 0
0 1 1 1 0 0
0 0 0 0 0 0
0 0 0 0 0 0`

Da die Informationen linear im Speicher liegen, benötigt man die Information über die Länge einer Zeile zur korrekten Interpretation und Darstellung der Daten.

Gängige Bilddateiformate enthalten daher Meta-Informationen (Dateiheader) die den Nutzdaten vorangestellt sind.

Nun könnte man Werte mit 0 und 1 mit beliebigen Farbwerten belegen, bzw. Die Farbwerte könnten im Dateiheader spezifiziert werden.

## Farbpaletten

Farbpaletten kommen bei Bildern mit wenigen Farben zum Einsatz. Die Paletten überschreiten dabei üblicherweise 256 Farben nicht. Bei Bildern mit vielen Farben (Fotographien) wäre die Verwaltung der Palette zu aufwändig.

Gängige Betriebssysteme definieren Standardpaletten, die ggf. Systemweit, oder je Anwendung geändert werden können. (Historisch betrachtet kommt dies aus der Homecomputerzeit, in der Systeme fest definierte, oder nur systemweit länderbare Paletten hatten um farbliche Informationen darzustellen)

Palettenbasierte Bilddateiformate könnten jedoch auch eigene Farbpaletten speichern. Beispiele hierfür sind PNG8 und GIF.

**Beispiel:** Berechnung der hypothetischen Größe eines palettenbasierten Bildes im Speicher (oder auf einem Massenspeicher, exklusive weiterer Headerinformationen)

Bildgröße: 640x480 Pixel. Farbpalette mit 256 Werten, mit je 8 Bit für R, G und B (3 Byte je Farbe)

Größe der Palette: 256 x 3 Byte

Größe des Bildes: 640 x 480 x 1 Byte

(-> 1 Byte, da je Pixel der 8 Bit große Index des Farbwertes gespeichert wird. Bei 256 Farben ist jeder Indexwert 8 Bit breit).

## Pixelweise Speicherung von Farbinformationen

Üblich für z.B. Photographien. In Bilddateiformaten sind diese Bilder üblicherweise verlustbehaftet komprimiert (vgl. JPEG, hier wird eine verlustbehaftete Quantisierung durchgeführt, die die Grundlage für die verlustfreie Entropiekodierung bildet.

## Rechenbeispiele

* Wie hoch ist der Speicherbedarf bei einem Bild mit der Größe 640x480 Pixel, bei einer palettenbasierten Speicherung. Die Palette umfasst 256 Werte und ist in den Metaangaben des Bildes gespeichert.
* Wie hoch ist der Speicherbedarf bei einem Bild mit der Größe 640x480 Pixel, bei pixelweiser Speicherung der Bildinformationen. Es werden je Farbwert R, G , B 8 Bit benötigt.
* Wie ändert sich obige Rechnung, wenn zusätzlich je Pixel ein Transparentwert (8 Bit) gespeichert werden soll.
* Wie hoch wäre der Speicherbedarf bei einem unkomprimiertem Video 640x480 Pixel bei einer Framerate von 25fps pro Sekunde?
* Wie hoch ist der Speicherbedarf bei unkomprimiertem Audio (PCM, Pulse Code Modulation) bei einer Abtastrate von 44.1 kHz, bei 16 Bit je Kanal (Stereo).

# Sonstiges

* Zum Nyquist-Shannon-Abtasttheorem siehe:

https://de.wikipedia.org/wiki/Nyquist-Shannon-Abtasttheorem

* Zum Alpha Kanal

https://de.wikipedia.org/wiki/Alphakanal

Im Gegensatz zu "unechter" Transparenz durch die Bestimmung eines als transparent geltenden Farbwertes (z.B. Magenta).
