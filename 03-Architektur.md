Der entwickelte Prototyp teilt sich in seiner Architektur auf in Front- und Backend:

![](https://github.com/cheecko/thb-eLecture/blob/371fa90349f91cb2a055468469d6bbfb2b79f605/images/architektur.png)

Über das Frontend erfolgt die Dateneingabe durch z.B. den Vortragenden, der die Vorlesung aufgenommen hat. Gleichzeitig werden über verschiedene API der eLectures@THB bereits bestehende Informationen zu Fachbereich, Studiengang, Module und Dozenten abgerufen. 

Die eingegeben Daten werden mittels javascript zu einer TTL-Datei verarbeitet, die im Anschluss anhand von definierten SHACL-Shapes validiert werden. Entsprechen alle Eingaben den Vorgaben, so wird eine TTL-Datei generiert, die direkt heruntergeladen werden kann. Ist dies nicht der Fall, erscheint im Frontend der Validation Report, der auf die Fehler in der Eingabe hinweist. Eine TTL-Datei wird nicht generiert.