**Ziel dieses Projektes** ist die **Konzeption und Entwicklung eines Prototypens.**
Dieser soll Daten zu neu angelegten Videovorlesungen in der eLectures@THB einlesen und diese Eingaben mittels **SHACL-Shapes validieren** und im Anschluss als **TTL-Datei exportieren**.

Dieser Prototyp wurde im Rahmen des Moduls Enterprise Knowledge Graph Implementation im WiSe 22/23 entwickelt. 

Hierfür gab es verschiedene Use Cases:
1. Anlage eines neuen Videoobjekts
2. Anlage eines neuen Moduls​
3. Anlage einer neuen Person

Für den Prototypen wurde **Use Case 1** umgesetzt: Dozent trägt die Daten für eine neue Videovorlesung ein.

Dabei waren folgende **Restriktionen** zu beachten:
Ein Zugriff auf die Datenbank (fuseki Server) war nicht möglich. Es sollte keine Anlage oder Änderung von bestehenden Daten in dieser Datenbank erfolgen. 
Es war lediglich möglich mittels APIs der Seite eLectures@THB bereits bestehende Daten abzurufen. 