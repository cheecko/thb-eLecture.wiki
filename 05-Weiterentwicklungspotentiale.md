# Aktuelle Herausforderungen

## API

**Thumbnail**
Über die bereitgestellte API ist momentan der Google Drive Link abrufbar. Allerdings besitzt in der Zieldatei jedes Thumbnail eine eigene IRI, die so nicht generierter ist aus der Links. Hierbei wurde überlegt, den Link abzuschneiden ab "*id=", um somit eine andere IRI zu generieren.
Dies würde allerdings nicht zu den bereits in die Datenbank eingelesenen Vorlesungen passen. 

Daher ist das Thumbnail momentan ohne IRI und wird als Literal gespeichert.

**Vortragende**

Das gleiche Problem besteht beim Abruf des Vortragenden über die API. Die IRI (z.B. thb-fbim:rolf-socher) ist nicht abrufbar, sondern muss händisch nachgetragen werden. 


## Zeitangaben der Clips
In der Eingabemaske für die einzelnen Videoclips ist es möglich Stunde, Minute und Sekunde einzugeben. Dies war zunächst unbegrenzt möglich, d.h. der Nutzer konnte auch 90 Sekunden eintragen, ohne das dies in 1 Minute und 30 Sekunden umgewandelt wurde. Dies wurde mittels javascript behoben. 

***

# Mögliche Weiterentwicklung

Eine Möglichkeit der Weiterentwicklung ist das Umsetzen weiterer Use Cases wie die Anlage von Studiengängen (z.B. Master Digitalisierung und Management), die Anlage einer neuen Person oder eines neuen Moduls. 

Weiter wäre es möglich, dass die IRI des Vortragenden in der Datenbank hinterlegt werden könnte.

Bezüglich der Thumbnails wäre es denkbar, die Auswahl aus der Bilder direkt über die Eingabeplattform zu ermöglichen, ohne dass der Nutzer auf Google Drive zugreifen muss. Dafür müssten die Bilder einzeln im Backend des Prototypen hinterlegt werden und könnten als z.B. Dropdown mit eindeutiger Bezeichnung aufgelistet werden. Hierbei könnten die einzelnen Bilder dem User auch direkt angezeigt werden. Dabei wäre es gleichzeitig möglich jedes Thumbnail mit einer IRI zu versehen.
