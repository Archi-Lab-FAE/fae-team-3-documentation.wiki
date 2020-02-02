## Domain Model (Version 4, 02.02.20)

![Domain Model](domain-model.svg)


> Links zu den jeweiligen Glossarbegriffen:  
> * [Ausnahmesituation](https://fae.archi-lab.io/glossary/2019/11/04/Glossary-Ausnahmesituation.html)
> * [Positionssender](https://fae.archi-lab.io/glossary/2019/11/15/Glossary-Positionssender.html)
> * [demenziell Erkrankter](https://fae.archi-lab.io/glossary/2019/11/15/Glossary-dementiell-Erkrankter.html)
> * [Kontaktperson](https://fae.archi-lab.io/glossary/2019/11/06/Glossary-Kontaktperson.html)
> * [Nachricht](https://fae.archi-lab.io/glossary/2019/11/04/Glossary-Nachricht.html)
> * [Antwort](https://fae.archi-lab.io/glossary/2019/11/04/Glossary-Antwort.html)

## Erläuterungen

Die Ausnahmesituation ist das Element, die am Ende von Außen über Post-Requests angesteuert werden sollen. Diese enthält 
eine Relation zu einem Positionssender, über den der demenziell Erkrankte und seine Kontaktpersonen identifiziert werden können und eine optionale Position mit Längen- und Breitengrad.
Die Entitäten der Registrierung konsumieren wir mit Hilfe von Events.
Die restlichen Entitäten verwalten wir selber. 
