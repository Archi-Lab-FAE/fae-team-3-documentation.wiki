## Domain Model (Version 3, 02.12.19)

![Domain Model](domain-model.svg)


> Links zu den jeweiligen Glossarbegriffen:  
> * [Ausnahmesituation](https://fae.archi-lab.io/glossary/2019/11/04/Glossary-Ausnahmesituation.html)
> * [Positionssender](https://fae.archi-lab.io/glossary/2019/11/15/Glossary-Positionssender.html)
> * [Dementiell Erkrankter](https://fae.archi-lab.io/glossary/2019/11/15/Glossary-Dementiell-Erkrankter.html)
> * [Kontaktperson](https://fae.archi-lab.io/glossary/2019/11/06/Glossary-Kontaktperson.html)
> * [Nachricht](https://fae.archi-lab.io/glossary/2019/11/06/Glossary-Kontaktperson.html)
> * [Antwort](https://fae.archi-lab.io/glossary/2019/11/04/Glossary-Antwort.html)

## Erläuterungen

Die Ausnahmesituation ist das Element, die am Ende von Außen über Post-Requests angesteuert werden sollen. Diese enthält 
die ID eines Positionssenders, über den der dementiell erkrankte und seine Kontaktpersonen identifiziert werden können.
Einige andere Entitäten (Dementiell Erkrankter, Kontaktperson) werden wir in Zukunft über Kafka vom Registrierungsteam erhalten.
Die restlichen Entitäten verwalten wir selber. 
