# Exposé


**Problemszenario:** Sarah geht am Wochenende auf die Hochzeit ihrer besten Freundin und braucht ein perfektes MakeUp. Dafür sucht sie nach Informationen für die besten MakeUp Produkte. Sie möchte gern hierzu die Meinung anderer Benutzer dieser Produkte einholen.

**Lösungsansatz:** In der Applikation findet sie alle notwendigen MakeUp-Rezensionen. Dort kann sie die gewünschten Beauty-Produkte aufrufen und ihre Bewertungen durchlesen.




# SRP-Analyse (Single Responsibility Principle Analyse)


* listet alle Produkte
* erstellt neues Produkt
* listet ein bestimmtes Produkt auf
* listet Rezensionen eines bestimmten Produktes auf
* erstellt die Rezension für ein bestimmtes Produkt
* löscht alle Rezension für ein bestimmtes Produkt
* listet eine Rezension für ein bestimmtes Produkt
* aktualisiert die Rezension für ein bestimmtes Produkt
* löscht eine Rezension eines bestimmten Produktes




# REST-Spezifikation


|Ressource|HTTP-Methode|Semantik|Content-Type (req)|Content-Type (res)|HTTP-Status Code|
|-----|-----|-----|-----|-----|-----|
|/products|GET|listet alle Produkte|application/json|application/json|OK 200 InternalError 500|
|/products|POST|erstellt neues Produkt|application/json|application/json|CREATED 201 Bad request 400|
|/products/:id|GET|listet ein bestimmtes Produkt auf|application/json|application/json|OK 200 Not found 404|
|/products/:id/reviews|GET|listet Rezensionen eines bestimmten Produktes auf|application/json|application/json|OK 200 Not found 404|
|/products/:id/reviews|POST|erstellt die Rezension für ein bestimmtes Produkt|application/json|application/json|CREATED 201 Bad request 400|
|/products/:id/reviews|DELETE|löscht alle Rezension für ein bestimmtes Produkt|application/json|application/json|OK 200 Not found 404|
|/products/:id/reviews/:revid|GET|listet eine Rezension für ein bestimmtes Produkt|application/json|application/json|OK 200 Not found 404|
|/products/:id/reviews/:revid|PUT|aktualisiert die Rezension für ein bestimmtes Produkt|application/json|application/json|OK 200 Bad request 400|
|/products/:id/reviews/:revid|DELETE|löscht eine Rezension eines bestimmten Produktes|application/json|application/json|OK 200; N. f. 404|


# Externer Webservice


Analyse für Makeup API

* **Ziel:** Nach Makeup-Produkten suchen
* **Bereitstellung folgender Daten:** Produktdaten
* **Funktionen:** Produkte filtern, Produkte suchen. Produkte kommentieren
* **Zugrunde liegendes Datenmodell:** Json
* **Sonstige Anmerkungen:** Keine




# Proof of Concept


![](https://picload.org/thumbnail/rpldlclw/poc.jpg)
https://picload.org/view/rpldlclw/poc.png.html




# Topic Modellierung


kommt...




# UseCase Dienstnutzer


**Fall 1:** Rezensionen für Highlighter suchen
kommt...

**Fall 2:** Rezension für einen Lippenstift schreiben
kommt...

**Fall 3:** Rezensionen sortieren nach z.B. Beste Bewertung
kommt...




# Dokumentation des Prozesses:


## Beschreibung des Vorgehens

war im dreier team.. aufgelöst...


## Irrwege

was haben wir alles falsch gemacht, was ist bei mir schief gelaufen..


##kritische Reflexion - Erreichen und Nicht-Erreichen in einem Fazit

das und das haben wir geschafft, das und das haben wir nicht geschafft


## Arbeitsmatrix

meine gruppe nennen mit matrix prozentual und dann bei mir allein wieter machen.




## was fehlt noch:
Überschrift Dienstgeber
* Überlegung zur Definition der Ressourcen (wieso habe ich die Sachen so genannt)
* Alternativen die betrachten worden sind (zb war vorher Bewertung, jetzt Rezension)
* Beschreibung der Funktionalität ggf. Anwendungslogik (funktion ist suche nach make up produkten und bewertungen)
* Datenstruktur (wie sehen meine punkte aus (id, brand, name, price, description) 
* Überlegungen zu Datenstruktur ( vllt. wieso ich brand so genannt habe  oder so?!)
* Beschreibung der Funktionalität die aus Zeitmangel nicht umgesetzt werden konnte

Überschrift Dienstnutzer
* Beschreibung der Funktionalität ggf. Anwendungslogik (vllt. SRP-Analyse)
* Datenstruktur
* Asynchron implementierte Teile und die Begründng dazu (ist die Topic Modellierung)
* Beschreibung der Funktionalität die aus Zeitmangel nicht umgesetzt werden konnte