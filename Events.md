# Kafka-Events

## To-Consume Events

Wir wollen folgende Events konsumieren:

- Create, Update, Delete von dementiell Erkrankten
- Create, Update, Delete von Trackern
- Create, Update, Delete von Kontaktpersonen

## To-Emit Events

Folgende Events werden versendet:

| Kafka Topic                    | Beschreibung  |
| ------------------------------ |-------------|
| ausnahmesituationErstellt      | Wird versendet, wenn eine Ausnahmesituation erstellt wird |
| ausnahmesituationAbgeschlossen | Wird versendet, wenn eine Ausnahmesituation abgeschlossen ist |