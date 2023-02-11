# Aktuelle Herausforderungen

## API

**Thumbnail**
Über die bereitgestellte API ist momentan der Google Drive Link abrufbar. Allerdings besitzt in der Zieldatei jedes Thumbnail eine eigene IRI, die so nicht generierter ist aus der Links. Hierbei wurde überlegt, den Link abzuschneiden ab "*id=", um somit eine andere IRI zu generieren.
Dies würde allerdings nicht zu den bereits in die Datenbank eingelesenen Vorlesungen passen. 

Daher ist das Thumbnail momentan ohne IRI und wird als Literal gespeichert.

**Vortragende**

Das gleiche Problem besteht beim Abruf des Vortragenden über die API. Die IRI (z.B. thb-fbim:rolf-socher) ist nicht abrufbar, sondern muss händisch nachgetragen werden. 

## Kürzel

Das Kürzel des Moduls (z.B. SVKE) muss eindeutig sein. Daher wird über die API der eLectures@THB die bestehenden Kürzel abgerufen, um Dopplungen zu vermeiden und eine Einmaligkeit zu gewährleisten. 


***


# Weitere Ideen & mögliche Weiterentwicklung