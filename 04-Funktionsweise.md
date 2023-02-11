# Eingabe eLectures
Über das Frontend können vom Nutzer die Daten eingegeben werden.
Fachbereich, Studiengang und Module werden über API der eLectures@THB abgefragt und als Dropdown-Liste angezeigt. Dies vermeidet Redundanzen oder Fehler in der Eingabe.

![](https://github.com/cheecko/thb-eLecture/blob/371fa90349f91cb2a055468469d6bbfb2b79f605/images/ui.png)

Der Nutzer kann hier alle relevanten Daten eingeben, die sich auf seine Vorlesung allgemein beziehen wie u.A. Name der eLecture, Sprache (Dropdown), Keywords (getrennt mit einem Komma), Beschreibung der eLecture. Die Lizenz ist vorausgefüllt und nicht änderbar, da die Videos über Vimeo gehostet werden und es zum Zeitpunkt dieser Arbeit keine anderen Hostanbieter gibt, die verwendet werden. 

***
# Eingabe Videoclips
Im Anschluss können die einzelnen Videoclips angelegt werden per Klick auf den Button "Videoclip anlegen". Daraufhin erscheint eine weitere Maske, die weitere Eingaben ermöglicht. Hierbei wird die Clip Nummer automatisch gezählt, beginnend bei 00. 
![](https://github.com/cheecko/thb-eLecture/blob/371fa90349f91cb2a055468469d6bbfb2b79f605/images/create%20videoclip.png)

Das Löschen von Videoclips ist nur möglich für das zuletzt angelegte Videoobjekt, aufgrund der automatischen Zählung der Clipnummer. 

**Typ ergänzen!!**

***

# Behandlung fehlerhafter Eingaben


![](https://github.com/cheecko/thb-eLecture/blob/371fa90349f91cb2a055468469d6bbfb2b79f605/images/error%20message.png)

![](https://github.com/cheecko/thb-eLecture/blob/371fa90349f91cb2a055468469d6bbfb2b79f605/images/validation%20report.png)


***
# Auszug einer erstellten TTL-Datei

![](https://github.com/cheecko/thb-eLecture/blob/371fa90349f91cb2a055468469d6bbfb2b79f605/images/ttl.png)