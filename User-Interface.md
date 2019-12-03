# User Interface für das Antworten auf Nachrichten in Ausnahmesituationen

Damit das System praxisnah simuliert werden kann, wird als Nachricht eine E-Mail an Kontaktpersonen versandt. 
Diese E-Mails werden zu Testzwecken von `fae.nachrichtensystem@gmail.com` versandt.

Die Weboberfläche ist recht simpel gehalten und das Repository ist [hier](https://github.com/aletutto/fae-antwort-webinterface)  
zu finden. Eine Live-Version befindet sich unter [fae.aletutto.de](https://fae.aletutto.de).

## Ablauf
Eine Mail wird in dem Moment verschickt, in dem eine Ausnahmesituation erstellt wird. Diese Mail enthält einen Link zur 
Weboberfläche, wobei der Link als URL-Parameter die ID der Nachricht enthält. Über die Buttons auf der Weboberfläche
wird dann ein POST-Request durchgeführt, welcher eine Antwort auf eine Nachricht erzeugt.

# Screenshot

![User-Interface](user-interface.png)  
Stand 03.12.2019
