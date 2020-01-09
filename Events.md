# Kafka-Events

## To-Consume Events

Wir wollen folgende Events konsumieren:

- Create, Update, Delete von dementiell Erkrankten
- Create, Update, Delete von Trackern
- Create, Update, Delete von Kontaktpersonen

## To-Emit Events

Wir wollen folgende Events emitten:

| Kafka Topic                    | Beschreibung  |
| ------------------------------ |-------------|
| ausnahmesituationErstellt      | Wird emitted, wenn eine Ausnahmesituation erstellt wird |
| ausnahmesituationAbgeschlossen | Wird emitted, wenn eine Ausnahmesituation abgeschlossen ist |