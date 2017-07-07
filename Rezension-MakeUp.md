# Exposé

**Problemszenario:** Sarah geht am Wochenende auf die Hochzeit ihrer besten Freundin und braucht ein perfektes MakeUp. Dafür sucht sie nach Informationen für die besten MakeUp Produkte. Sie möchte gern hierzu die Meinung anderer Benutzer dieser Produkte einholen.

**Lösungsansatz:** In der Applikation findet sie alle notwendigen MakeUp-Rezensionen. Dort kann sie die gewünschten Beauty-Produkte aufrufen und ihre Bewertungen durchlesen.



# SRP-Analyse (Single Responsibility Principle Analyse)

* listet alle Produkte
* erstellt neues Produkt
* listet ein bestimmtes Produkt auf
* listet Rezensionen eines bestimmten Produktes auf
* erstellt die Rezenson für ein bestimmtes Produkt
* löscht alle Rezension für ein bestimmtes Produkt
* listet eine Rezension für ein bestimmtes Produkt
* aktualisiert die Rezension für ein bestimmtes Produkt
* löscht eine Rezension eines bestimmten Produktes



# REST-Spezifikation

|Ressource|HTTP-Methode|Semantik|Content-Type (req)|Content-Type (res)|HTTP-Status Code|
|-----|-----|-----|-----|-----|-----|
|/products|GET|listet alle Produkte|app