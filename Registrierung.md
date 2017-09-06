## Inhalte

1. [Schulen](#Schulen)
1. [Lehrkräfte](#)
1. [Schüler](#)


<pre>
<b>Admin</b> bezeichnet im folgenden den Administratoren einer Schule.
<b>Team</b> bezeichnet die Nutzerbetreuung des Schul-Cloud Projekts.
<b>Lehrkraft</b> bezeichnet sowohl Lehrer als auch Betreuer, Kursleiter, Referenten... 
<b>Schüler</b> selbsterklärend.
<b>System</b> bezeichnet die Schul-Cloud.
</pre>

## Rollen
In der Schul-Cloud werden Berechtigungen neben der eigentlichen Rolle (`teacher`, `student`, `administrator`, `superhero`) über weitere Zugriffsrechte geregelt. Das Datenmodell sieht vor, dass jede `role` über verschiedene `permissions` verfügt.
Permissions werden in einem weiteren Eintrag behandelt, diesen finden Sie [hier](https://github.com/schul-cloud/schulcloud-server/wiki/Permissions).

Folgende Rollen gibt es zurzeit:
<pre>
<b>user</b>
<b>teacher</b>
<b>student</b>
<b>administrator</b>
<b>helpdesk</b>
<b>superhero</b>
<b>demo</b>
<b>demoStudent</b>
<b>demoTeacher</b>
</pre>

Die Rolle `user` ist eine Oberrolle aller anderen Rollen, außer Demo. Somit hat jeder Schul-Cloud Nutzer eine gewisse Anzahl an Basisberechtigungen.

Die Rolle `demo` ist eine Oberrolle aller demo spezifischen Rollen.


&nbsp;

## Schulen

### Einladung
1. **Admin** erhält Einladungs-Link von **Team**

### Registrierung
1. **Admin** registriert sich (Name, Email, Telefon, Passwort)

### Administration
1. **Admin** trägt Schul-Informationen ein
1. **Admin** legt Lehrer an<br>
  → **Lehrer** erhält Email mit Registrierungs-Link
1. (optional) **Admin** legt Klassen/Kurse an und fügt **Lehrkraft** hinzu

&nbsp;

## Lehrkräfte

### Registrierung
1. **Lehrkraft** erhält Registrierungs-Link von **Admin** (automatisch)
1. **Lehrkraft** aktualisiert ihre Daten (Name, Email, ...)

### Administration
1. (optional) **Lehrkraft** legt *eigene* Klassen/Kurse an
1. **Lehrkraft** übermittelt speziellen Einladungs-Link (schulspezifisch) an **Schüler**
1. **Lehrkraft** fügt registrierte Schüler (bzw. Schüleranfragen (s.u.)) zu Kurs/Klasse hinzu

&nbsp;

## Schüler

### Registrierung

#### Schule ohne SSO (Moodle, ITSlearning, LernSax)

![](https://github.com/schulcloud/schulcloud-server/wiki/images/login-regular.png)

1. **Admin**/**Lehrkraft** erstellt Einladungs-Link
1. **Lehrkraft** verteilt diesen via E-Mail oder an der Tafel
1. **Schüler** registriert sich mit seinen Daten

#### Schule mit SSO (Moodle, ITSlearning, LernSax)

![](https://github.com/schulcloud/schulcloud-server/wiki/images/login-sso.png)

1. **Schüler** wählt seine Schule beim Login aus und meldet sich mit seinen Moodle-Daten an
1. **System** registriert neuen Nutzer und leitet auf Registrierungsseite weiter
1. **Schüler** registriert sich mit seinen Daten (Vorname, Nachname, E-Mail-Adresse)

