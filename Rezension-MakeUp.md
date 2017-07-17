# Das Projekt

### Projektumfeld
Im Modul "Web-basierte Anwendung 2: Verteilte Systeme" bestand zu Beginn eine Gruppenarbeit mit Baris Kabacali, Sebastian Kind und mir, Elif Zehra Kilic. Diese löste sich auf und ich, Elif, führe dieses Projekt weiter. Die Bearbeitungen des Projektes finden statt in den Räumlichkeiten der TH Köln in Gummersbach und in der Uni Bremen in Bremen. Protokolliert wird alles im GitHub und benutzt werden unterstützende Programme, wie Atom und Postman.



### Exposé

**Problemszenario:** Sarah geht am Wochenende auf die Hochzeit ihrer Freundin und braucht dafür ein perfektes MakeUp. Da es so viele verschiedene Marken und Versionen von allen Produkten gibt, weiß sie nicht, welche sie kaufen soll und welche am besten sind. Ihre Freundin kann sie nicht um Rat frage, da sie sich sehr selten und sehr wenig schminkt. Sie braucht also Informationen zu den Produkten, die sie in Erwägung zieht und hofft auf Hilfe im Internet.

**Lösungsansatz:** In der Applikation findet sie Rezensionen zu allen Beauty-Produkten. Dort kann sie die gewünschten Beauty-Produkte aufrufen und ihre Rezensionen durchlesen. Frauen und Männer schreiben dort ihre Erfahrungen zu den jeweiligen Artikeln. Durch diese Stellungnahmen kann Sarah sich ein Bild verschaffen und danach entscheiden.


### Projektbegründung

MAC, Beverly Hills, NAKED, NYX Cosmetics, red Cherry und und und. Bei so vielen verschiedenen Marken, Concealern, Foundations und Lippenstiften verliert man den Überblick. Welche sind ihren Preis wert? Welche sind am beliebtesten und vor allem wieso? Diese Frage stellen sich so viele Beauty-User. Um nicht einen zu starken/leichten Highlighter zu benutzen gibt es die "Rezension MakeUp". Die Vorteile der Erfahrungen von anderen User ziehen und so viel Zeit, Geld, Geduld und peinliche Auftritte sparen. 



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

### Ressourcen-Modellierung

|Ressource|HTTP-Methode|Semantik|Content-Type (req)|Content-Type (res)|HTTP-Status Code|
|-----|-----|-----|-----|-----|-----|
|/products|GET|listet alle Produkte|application/json|application/json|OK 200 InternalError 500|
|/products|POST|erstellt neues Produkt|application/json|application/json|CREATED 201 Bad request 400|
|/products/:id|GET|listet ein bestimmtes Produkt auf|application/json|application/json|OK 200 Not found 404|
|/reviews|GET|listet Rezensionen eines bestimmten Produktes auf|application/json|application/json|OK 200 Not found 404|
|/reviews|POST|erstellt die Rezension für ein bestimmtes Produkt|application/json|application/json|CREATED 201 Bad request 400|
|/reviews|DELETE|löscht alle Rezension für ein bestimmtes Produkt|application/json|application/json|OK 200 Not found 404|
|/reviews/:revid|GET|listet eine Rezension für ein bestimmtes Produkt|application/json|application/json|OK 200 Not found 404|
|/reviews/:revid|PUT|aktualisiert die Rezension für ein bestimmtes Produkt|application/json|application/json|OK 200 Bad request 400|
|/reviews/:revid|DELETE|löscht eine Rezension eines bestimmten Produktes|application/json|application/json|OK 200; N. f. 404|

### HTTP Statuscodes

|Statuscode|Bedingung|
|-----|-----|
|200 OK|Anfrage wurde erfolgreich bearbeitet|
|201 Created|Anfrage wurde erfolgreich bearbeitet, die angeforderte Ressource wurde erstellt|
|400 Bad request|Die Anfrage-Nachricht war fehlerhaft aufgebaut|
|404 Not found|Die angeforderte Ressource wurde nicht gefunden|
|500 Internal Server Error| Dies ist ein "Sammel-Statuscode" für unerwartete Serverfehler|



# Externer Webservice


### Analyse für Makeup API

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

|Fall 1|Rezensionen suchen|
|-----|-----|
|actor|Benutzer|
|main flow|1. Der Benutzer klickt hierfür auf das dafür vorgesehene Suchfeld 2. Der Benutzer gibt den Namen oder falls vorhanden die ID des gesuchten Artikels ein 3. Der Benutzer findet, falls Rezensionen geschrieben wurden, alle Rezensionen zum Artikel|
|End|Rezensionen suchen|

|Fall 2|Rezension schreiben|
|-----|-----|
|actor|Benutzer|
|main flow|1. Der Benutzer hat den Artikel geöffnet, für den er eine Rezension schreiben will 2. Der Benutzer klickt auf das dafür vorgesehene Feld, um eine Rezension zu schreiben 3. Der Benutzer schreibt eine Rezension 4. Der Benutzer klickt auf "Rezension veröffentlichen" auf dem dafür vorgesehenen Feld|
|postcondition|Rezension wurde veröffentlicht|
|End|Rezension schreiben|


|Fall 3|Rezension löschen|
|-----|-----|
|actor|keine Vorbedingung|
|main flow|1. Der Artikel und die Rezensionen sind geöffnet 2. Ein Klick vom Benutzer auf die Rezension, die er selbst veröffentlicht hat 3. Beim Klick auf die Rezension erscheint ein Feld mit "Rezension löschen?" 4. Der Benutzer klickt auf "Rezension löschen" auf dem dafür vorgesehenen Feld|
|alternative flow| Der Artikel und die Rezensionen sind geöffnet 2. Ein Klick vom Inhaber der Applikation auf eine beliebige Rezension 3. Beim Klick auf die beliebige Rezension erscheint ein Feld mit "Rezension löschen?" 4. Der Benutzer klickt auf "Rezension löschen" auf dem dafür vorgesehenen Feld
|deletecondition|Rezension wurde gelöscht|
|End|Rezension löschen|





# Dienstgeber

### Überlegung zur Definition der Ressourcen
* **products:** Da es sich bei mir um Beauty-Produkte handelt, habe ich die Produkte "products" genannt
* **review:** Da es sich bei mir um Beauty-Produkt Rezensionen handelt, habe ich die Bewertungen "review" genannt.
* **id:** Da es bei mir verschiedene Produkte gibt, bekommt jedes Artikel eine Kennzeichnung durch "id"
* **revid:** Da es bei mir verschiedene Produkte gibt mit verschiedenen Rezensionen, bekommt jede Rezension eine Kennzeichnung durch "revid"

### Alternativen die betrachten worden sind
* **products:** alternativ wurde hier "beauproducts" in Betracht gezogen, es entstanden aber immer wieder Rechtschreibfehler und Sprachfehler. Die Bedeutung war für eine Zweite Person zu Beginn nicht klar. Zeitsparender war es daher statt "beauproducts" nur "products" zu nehmen
* **review:** alternativ wurde hier "rating" in Betracht gezogen, doch dies passt nicht in die Beauty-Branche.
* **Rezensionen:** alternativ wurde "Bewertungen" in Betracht gezogen, "Rezensionen" klingt aber förmlicher und passt besser in die Beauty-Branche
* **revid:** alternativ wurde wurde "reviewid" in Betracht gezogen, "revid" ist aber zeitsparender.

### Beschreibung der Funktionalität ggf. Anwendungslogik

Die Funktionalität ist die Suche Nach MakeUp-Produkten, die bereits genutzt und bewertet wurden. Viele Frauen wissen nicht, welches z.B. MakeUp denn wirklich gut ist bei so vielen verschiedenen Marken. Da vertrauen sie auf die Erfahrungen und Rezensionen anderer Frauen.
Die Anwendungslogik ist, dass die Dienstnutzer die Produkte von 1 bis 5 bewerten können, wobei 5 als beste Bewertung gilt. Der Server kann dann anhand der Produkt-ID alle Bewertungen summieren und die durchschnittliche Bewertung ausgeben. Diese werden in einer Liste als best-bewertet aufgelistet.
Der Dienstgeber, kann neue Produkte erstellen und löschen. Er kann auch eine oder alle Rezensionen von einem oder allen Produkten löschen.

### Beschreibung der Funktionalität, die aus Zeitmangel nicht umgesetzt werden konnte

Alle gewollten Funktionen, die in kurzer Zeit von einer einzelnen Person umgesetzt werden wollten, wurden auch umgesetzt.

### Beschreibung der Funktionalität ggf. Anwendungslogik
Der Dienstnutzer kann MakeUp-Produkte aufrufen und deren Rezensionen lesen, falls vorhanden. Desweiteren kann er Rezensionen schreiben und die selbst geschriebenen auch löschen. Er kann sich auch eine Liste anzeigen lassen, die die best-bewerteten MakeUp-Produkte auflistet. 


# Dienstnutzer

### Beschreibung der Funktionalität, die aus Zeitmangel nicht umgesetzt werden konnte

Alle gewollten Funktionen, die in kurzer Zeit von einer einzelnen Person umgesetzt werden wollten, wurden auch umgesetzt.






# Dokumentation des Prozesses:


### Beschreibung des Vorgehens

Zu Beginn des Moduls war ich auf der Suche nach einem Team, da meine bisherigen Kommilitoninnen für Gruppenarbeiten dieses Modul erst nächstes Jahr machen möchten. Nach Absprache mit Herrn Fischer wurde ich einem bestehendem Zweier-Team zugeteilt. Demnach war ich in einem Dreier-Team mit Baris Kabacali und Sebastian Kind. Ich kontaktierte die beiden per Mail und wir gründeten eine Whatsapp-Gruppe für WBA II. Die Kommunikation lief nicht so gut. Ich musste den beiden immer wieder schreiben bis eine Antwort kam. Für die ersten beiden Aufgaben hat die Motivation noch gereicht, doch dann kamen immer wenigere Antworten von den beiden. Für den zweiten Termin war Baris und ich verabredet per Skype. Abgemacht war Meeting 14 Uhr, um 15 Uhr ca. teilte er mir erst mit, dass er doch keine Zeit hätte und es einfach selber machen würde. Ich wurde wieer nicht mit einbezogen. Nach einiger Zeit fragte ich, ob und wann wir uns denn treffen könnten für die weiteren Aufgaben und Abgaben. Sie hatten keine Zeit, wenn überhaupt denn eine Antwort kam. Nachdem wir es versäumt hatten zwei Abgaben zu machen und ich mehrmals fragte, wann und wie wir die nächste Aufgabe machen (ohne Antwort) fragte ich sie, ob sie denn dieses Modul wirklich abschließen wollen würden. Es kam ein "ja natürlich will ich das" aber keine Antwort auf die vorherigen Texte, wie wir denn weiter vorgehen sollen. Als ich dann keine Lust mehr hatte denen hinterher zu schreiben, bat ich die beiden um eine ehrliche Aussage drüber, ob sie dieses Modul wirklich abschließen wollen würden. Ich sagte, dass ich es nicht schlimm finden würde, ich wollte nämlich nur eine ganz klare Antwort. Die Antwort war wieder mal nicht klar ausgedrückt aber sie meinten, dass der Code wohl sehr schwierig wäre und wir seit langem nichts mehr hochgeladen hätten. Da war für mich klar: ich muss mit Herrn Fischer reden und allein weiter machen. Nach dem Gespräch mit dem Professor und meiner Mentorin habe ich beschlossen, deren Grundidee eine Logisik-App zu entwerfen fallen zu lassen und mich für eine Rezension für MakeUp-Produkte entschieden. Keine Zeit zu verlieren, daher direkt an die Arbeit gemacht. Durch Kommilitonen der TH und einen Freund in Bremen habe ich in 1 Woche sehr viel nachgeholt und alles nachträglich abgearbeitet. Angefangen mit der Grundidee, dem Schreiben der Dokumente hier und dem Programmieren für meine Rezension.


### Irrwege

Angefangen mit der fehlgeschlagenen Kommunikation in der Gruppe, kamen die ganzen anderen Probleme. Zeitdruck, Nicht-erledigen-können der Aufgaben und Anforderungen. Vieles lief leider schief. 
Nachdem ich alleine weiter gemacht habe, ist das größte Problem natürlich die Zeit und das Maß an Umfang. Schwierig war es für mich alles allein noch einmal durchzugehen und nachzuarbeiten, alles wieder ermitteln zu müssen.
Weitere Irrwege in meinem Projekt waren unter Anderem die Anwendungslogik und die asynchrone Kommunikation.


### kritische Reflexion - Erreichen und Nicht-Erreichen in einem Fazit

Meine Gruppe hat es leider nicht geschafft mitzuhalten und mit mir zu kommunizieren. Wir haben die Anforderungen unterschätzt und kamen nicht mehr hinterher.
Meiner Meinung nach habe ich innerhalb kürzester Zeit sehr vieles gut umsetzen können. Erreicht habe ich weit mehr als ich mir erhofft habe.


###  Arbeitsmatrix

|Aufgabe|Elif Zehra Kilic|Baris Kabacali|Sebastian Kind|
|-----|-----|-----|-----|
|Projekt-Idee Logistik|0%|50%|50%|
|Exposé|0%|50%|50%|
|API-Analyse|0%|50%|50%|
|Ressourcen-Modellierung|33,33%|33,33%|33,33%|
|Alles was mit "Rezension MakeUp" zu tun hat|100%|0%|0%|




### was fehlt noch:
**Überschrift Dienstgeber**
* Datenstruktur (wie sehen meine punkte aus (id, brand, name, price, description) 
* Überlegungen zu Datenstruktur ( vllt. wieso ich brand so genannt habe  oder so?!)

**Überschrift Dienstnutzer**
* Beschreibung der Funktionalität ggf. Anwendungslogik (vllt. SRP-Analyse)
* Datenstruktur
* Asynchron implementierte Teile und die Begründng dazu (ist die Topic Modellierung)