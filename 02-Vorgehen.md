Die Zusammenarbeit wurde mittels eines [Miroboards](https://miro.com/welcomeonboard/Y0F4SnhXZHZCZnE2UDU1VUJCV0RyYTBENE54emxnSG8waTRzVjJuVTRZWU9MZkx6R2FOYWNTUWJKTHEzMHVQdHwzNDU4NzY0NTI1MTA3MDU5NTg0fDI=?share_link_id=166082931412) gestaltet. Dieses steht abrufbar zur Verfügung. 

Bei der Konzeption und Entwicklung des Prototypen wurde wie folgt vorgegangen: 

# 1. Sammeln potenzieller Use Cases

Die Entwicklung des Prototyps begann mit der Erfassung möglicher Use Cases. Dies geschah mithilfe von Miro, einer kollaborativen Internetanwendung. Das Team diskutierte und dokumentierte alle denkbaren Anwendungsfälle für den Prototyp, was bei der Festlegung des Projektumfangs hilfreich war.

# 2. Überlegungen zur Struktur des Prototyps

# 3. Materialbewertung

Anschließend wurde das zur Verfügung gestellte Material gesichtet und analysiert, um die Daten zu ermitteln, die für die Entwicklung der Randbedingungen und der Eingabemaske des Prototyps erforderlich waren. 

Beim verfügbaren Material handelte es sich neben der [eLectures@THB](https://electures.th-brandenburg.de) Website um Folgende:

* BoK4ITGov_LSWT.ttl - Data-Insert-Dokument für einen Single-Video-Vortrag, bestehend aus einem Teil ohne Neudaten zu Studiengängen, Modulen, Lektoren und Thumbnails
* eLecture_DataTemplate.xlsx - aktuell genutztes Excel-Sheet mit Konkatenierungsfunktionen zur Generierung eines Data-Insert-Dokuments
* module_SVKE.ttl - Data-Insert-Dokument für eine Double-Video-Vorlesung, bestehend aus zehn Teilen (Clips) ohne Neudaten zu Studiengängen, Modulen, Lektoren und Thumbnails
* singleVideoPrototype.ttl - Data-Insert-Dokument für eine Single-Video-Vorlesung, bestehend aus vier Teilen (Clips) mit Neudaten zu Studiengängen, Modulen, Lektoren und Thumbnails
* VideoPlattformSchema_v0.7.pdf - Graph-Abbild des Wissensschemas der Plattform
* vidp_06.ttl - technische Serialisierung (in RDF-TTL) des Wissensschemas 

Diese Daten wurden verwendet, um das Design des Prototyps zu gestalten.

# 4. Bestimmen der Datenquelle

Im Anschluss wurde festgelegt, woher die Daten für den Prototyp stammen sollten. Dabei wurde überlegt, ob es neben der manuellen Eingabe noch weitere Daten geben könnte wie z.B. die Meta-Daten der Videodatei. Da die Datei selbst nicht in diesem Prototypen hochgeladen wird, wurde diese Idee verworfen. 
Als weitere Datenquelle wurde dafür allerdings die APIs der eLectures@THB Website identifiziert, über die bestehende Daten zu Fachbereichen, Studiengängen und Modulen abgerufen werden konnten.

Damit stammen die Daten hauptsächlich aus **manueller Eingabe des Nutzers** sowie Daten der **eLectures@THB Website via API**.

# 5. Definieren von SHACL-Formen

Basierend auf der zur Verfügung stehenden TTL-Daten, die das gewünschte Endprodukt darstellten, wurden SHACL Shapes erstellt. Diese sind im Miroboard dokumentiert. 

Beispielhaft wurde für die Anlage eines Videoobjektes definiert: Jedes Videoobjekt muss **genau einen Maintainer** mit **einer IRI** haben und muss **mind. 1 bzw. max. 2 additionalProperties** besitzen.



Das Team definierte die entsprechenden SHACL Shapes, um die in den Prototyp eingegebenen Daten zu validieren. Diese Shapes wurden verwendet, um zu bestätigen, dass die eingegebenen Daten mit den Constraints übereinstimmten.

# 6. Feedbackschleifen

Das Team nahm an internen Feedback-Schleifen teil und sprach mit den Beteiligten, um zu überprüfen, ob der Prototyp auf dem richtigen Weg war. Diese Feedback-Schleifen halfen dabei, eventuelle Fehler zu erkennen und sicherzustellen, dass der Prototyp die Kriterien erfüllte.

# 7. Erstellen eines ersten Mock-Ups
Das Team erstellte ein erstes Mock-up des Prototyps auf der Grundlage des Feedbacks und der in früheren Phasen getroffenen Entscheidungen. Dieses Mock-up dient als Grundlage für die weitere Entwicklung und Prüfung.

# 8. Gemeinsame Überprüfungen

Anschließend wurden gemeinsame Tests des Prototyps durchgeführt, bei denen der SHACL Playground Zazukos Shapes Graph, Data Graph und Validation Report verwendet wurde. Diese Tests wurden durchgeführt, um sicherzustellen, dass der Prototyp die Kriterien erfüllte und die erstellten SHACL Shapes funktionierten.

