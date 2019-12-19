Benötigt werden
* ein Administrator-Account bei der einzubindenden Moodle-Instanz
* Ein Administrator-Account bei der Schul-Cloud

# Einrichten der Moodle-Instanz
_Versionshinweis:_ Diese Anleitung wurde mit Moodle-Version 3.3 erstellt. Einzelne Schritte können bei neueren/älteren Versionen abweichen. Desweiteren ist der Moodle-unterstützte Login aktuell bis zur Version 3.8 funktionsfähig getestet. Wir aktualisieren hier, sobald wir neuere Versionen getestet haben.

In neueren Versionen muss die neue "Mobile Webservices" Einstellung aktiviert werden, siehe Dokumentation:

[https://docs.moodle.org/38/de/Mobile_Webservices](https://docs.moodle.org/38/de/Mobile_Webservices) (deutsch)
[https://docs.moodle.org/38/en/Mobile_web_services](https://docs.moodle.org/38/en/Mobile_web_services) (englisch)

Melden Sie sich als Administrator beim Moodle Ihrer Schule an. Öffnen Sie die Einstellungen.
[[images/settings.png]]

Öffnen Sie in die Kategorie "Website-Administration".
[[images/administration.png]]

Öffnen Sie den Einstellungspunkt "Mobile App", in der Regel ganz am Ende der Liste.
Setzen Sie ein Häkchen bei "Webservice für mobile Endgeräte aktivieren" und bestätigen Sie durch Klicken auf "Änderungen sichern".

_Bei älteren Moodle-Versionen befindet sich dieser Menüpunkt unter Umständen unter Website-Administration - Plugins - Webservices - Mobile_
[[images/mobile_app.png]]

# Einrichten der Schul-Cloud
Melden Sie sich als Schul-Administrator bei der Schul-Cloud an. Wählen Sie unter dem Menüpunkt "Administration" den Punkt "Authentifizierung".

[[images/authentication.png]]

Klicken Sie auf "System hinzufügen".

[[images/add_system.png]]

Tragen Sie nun die Url des Moodles ein, z.B. `http://testmoodle.beispielschule.de/`. Als Typ muss "Moodle" angegeben werden. Optional kann, falls mehrere Systeme gleichen Typs verwendet werden, ein Name vergeben werden. Speichern Sie die Änderungen.

# Anmelden mit Moodle
Auf der Anmeldeseite muss nun als Nutzer die Option "Mit anderem System anmelden" ausgewählt werden. Im Dropdown-Menü kann nun die Schule und das entsprechende System (das eben eingerichtete Moodle) ausgewählt werden. Als Anmeldedaten können nun Nutzername und Passwort aus der Moodle-Instanz verwendet werden.

Bei der ersten Anmeldung öffnet sich ein Dialog, in den noch ein paar Daten eingegeben werden müssen.

**Hinweis: Alle Moodle-Nutzer erhalten automatisch den Status "Schüler"**