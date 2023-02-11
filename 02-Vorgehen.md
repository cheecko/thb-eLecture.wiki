Die Zusammenarbeit wurde mittels eines [Miroboards](https://miro.com/welcomeonboard/Y0F4SnhXZHZCZnE2UDU1VUJCV0RyYTBENE54emxnSG8waTRzVjJuVTRZWU9MZkx6R2FOYWNTUWJKTHEzMHVQdHwzNDU4NzY0NTI1MTA3MDU5NTg0fDI=?share_link_id=166082931412) gestaltet. Dieses steht abrufbar zur Verfügung. 

Bei der Konzeption und Entwicklung des Prototypen wurde wie folgt vorgegangen: 

# 1. Sammeln potenzieller Use Cases

Die Entwicklung des Prototyps begann mit der Erfassung möglicher Use Cases. Dies geschah mithilfe von Miro, einer kollaborativen Internetanwendung. Das Team diskutierte und dokumentierte alle denkbaren Anwendungsfälle für den Prototyp, was bei der Festlegung des Projektumfangs hilfreich war.

# 2. Überlegungen zur Struktur des Prototyps
Auf Basis der potentiellen Use Cases wurden ersten Überlegung hinsichtlich des Aufbaus angestellt und welche technische Umsetzung möglich sei. 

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

# 5. Definieren von SHACL-Shapes

Basierend auf der zur Verfügung stehenden TTL-Daten, die das gewünschte Endprodukt darstellten, wurden SHACL Shapes erstellt. Diese sind im Miroboard dokumentiert. 

Beispielhaft wurde für die Anlage eines Videoobjektes definiert: Jedes Videoobjekt muss **genau einen Maintainer** mit **einer IRI** haben und muss **mind. 1 bzw. max. 2 additionalProperties** besitzen:

![](https://github.com/cheecko/thb-eLecture/blob/83bd3b05b0813aa6eba7bc7954b3d4015cc400b6/images/auszug%20shacl%20shape.png)


# 6. Feedbackschleifen

Durch Konsultationen als auch interne Treffen wurden Funktionsweisen überprüft als auch aufkommende Fragen geklärt.
Hierüber wurden u.A. die technische Umsetzung entschieden sowie der behandelte Use Case: Anlegen einer Videovorlesung.

# 7. Erstellen eines ersten Mock-Ups
Basierend auf dem ersten Konzept und Feedbacks wurde ein erstes Mock-up des Prototyps erstellt. Dieser diente als Grundlage für die weitere Entwicklung. 

Hierbei wurde überlegt, wo welche Eingaben über den User erfolgen können sowie welche Felder Dropdown-Listen enthalten und welche Freitext ermöglichen: 

![](https://github.com/cheecko/thb-eLecture/blob/9ac943f956a5581f655f4c361d95290b8bb4752e/images/mockup.png)

Hierbei wurde ebenfalls entschieden, die Erstellung der Videoobjekte in einer weiteren Eingabemaske zu ermöglichen.

# 8. Gemeinsame Überprüfungen

Anschließend wurden gemeinsame Tests des Prototyps durchgeführt, bei denen der SHACL Playground Zazukos Shapes Graph, Data Graph und Validation Report verwendet wurden. Diese Tests wurden durchgeführt, um sicherzustellen, dass der Prototyp die Kriterien erfüllte und die erstellten SHACL Shapes funktionierten.

