Benötigt werden
* ein Administrator-Account bei der einzubindenden IServ-Instanz
* Ein Administrator-Account bei der Schul-Cloud

# Einrichten der IServ-Instanz
_Für diese Anleitung ist IServ Version 3 erforderlich. Das Modul `IServ 3: OAuth- und Open-ID-Connect-Server` muss in der neuesten Version vorliegen._

Melden Sie sich als Administrator beim IServ Ihrer Schule an. Gehen Sie zu IServ3, wenn nicht sowieso schon voreingestellt. Zuerst soll das Modul für OAuth aktiviert werden, wenn nicht schon geschehen. Gehen Sie dafür auf den Menüpunkt "Verwaltung". Geben Sie das "Admin-Passwort" ein, wenn danach gefragt wird. Gehen Sie auf den Menüpunkt "System" und dann auf "Pakete". Suchen Sie das Paket "IServ 3: OAuth- und Open-ID-Connect-Server" und aktivieren Sie es. 

Anschließend muss ein Client angelegt werden, in unserem Falle die Schul-Cloud. Dafür gehen Sie, im Bereich "Verwaltung" bleibend, auf "Module" und dann auf "OAuth-Server". Anschließend fügen Sie einen Client hinzu:
![image](https://user-images.githubusercontent.com/9433996/29352698-0476e77e-8268-11e7-954c-85d4e0bacd1a.png)
Wichtig ist hierbei, dass die Option "Passwort" ausgewählt ist. Der Client muss außerdem als vertrauenswürdig eingestuft werden. Eine Weiterleitungs-URL ist nicht erforderlich.

Anschließend sehen Sie den angelegten Client. Merken Sie sich die Kenndaten "Client-ID" und "Client-Geheimnis".
![image](https://user-images.githubusercontent.com/9433996/29352779-4ba08b5a-8268-11e7-8ede-3a11ae1206e6.png)


# Einrichten der Schul-Cloud
Melden Sie sich als Schul-Administrator bei der Schul-Cloud an. Wählen Sie unter dem Menüpunkt "Administration" den Punkt "Authentifizierung".

[[images/authentication.png]]

Klicken Sie auf "System hinzufügen".

![image](https://user-images.githubusercontent.com/9433996/29352896-b9fbc092-8268-11e7-8b06-aea546c331e8.png)

Tragen Sie nun die Basis-Url des IServ-Systems ein, z.B. `https://hpi.mein-iserv.de`. Als Typ muss "IServ" angegeben werden. Optional kann, falls mehrere Systeme gleichen Typs verwendet werden, ein Name vergeben werden. Speichern Sie die Änderungen. Wichtig sind außerdem die OAuth-Kenndaten. Diese öffnen Sie mit einem Klick auf "Weitere Informationen (OAuth)". Dort geben Sie die Daten ein, die sich aus IServ gemerkt haben. Klicken Sie zum Abschluss auf "Hinzufügen".

# Anmelden mit IServ
Auf der Anmeldeseite muss nun als Nutzer die Option "Mit anderem System anmelden" ausgewählt werden. Im Dropdown-Menü kann nun die Schule und das entsprechende System (das eben eingerichtete IServ) ausgewählt werden. Als Anmeldedaten können nun Nutzername und Passwort aus der IServ-Instanz verwendet werden.

Bei der ersten Anmeldung öffnet sich ein Dialog, in den noch ein paar Daten eingegeben werden müssen.

**Hinweis: Alle IServ-Nutzer erhalten automatisch den Status "Schüler"**