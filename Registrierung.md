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
In der Schul-Cloud werden Berechtigungen neben der eigentlichen Rolle (`teacher`, `student`, `administrator`, `superhero`) über weitere Zugriffsrechte geregelt. Das Datenmodell sieht vor, dass jede `role` über verschiedene `permissions` verfügt. Diese sind momentan:

<pre>
<b>user</b>
* "BASE_VIEW", der Nutzer darf die generelle Anwendung sehen.
* "DASHBOARD_VIEW", der Nutzer darf das Dashboard sehen.
* "TOOL_VIEW", der Nutzer darf Tools sehen.
* "HOMEWORK_CREATE", der Nutzer darf Hausaufgabe erstellen.
* "PASSWORD_EDIT", der Nutzer darf sein Password ändern.
* "FOLDER_DELETE", der Nutzer darf Ordner löschen.
* "FOLDER_CREATE", der Nutzer darf Ordner erstellen.
* "FILE_DELETE", der Nutzer darf Dateien löschen.
* "FILE_CREATE", der Nutzer darf Dateien erstellen.
* "FILE_MOVE", der Nutzer darf Dateien verschieben.
* "CALENDAR_EVENT_CREATE", der Nutzer darf Kalendar Events erstellen.
</pre>

Die Rolle `user` ist eine Oberrolle aller anderen Rollen. Somit hat jeder Schul-Cloud Nutzer diese Basisberechtigungen.

<pre>
<b>teacher</b>
* "LESSONS_VIEW", der Lehrer darf neue Themen erstellen.
* "TOOL_NEW_VIEW", der Lehrer darf neue Tools erstellen.
* "COURSE_EDIT", der Lehrer darf Kurse/Klassen bearbeiten.
* "STUDENT_CREATE", der Lehrer darf Schüler zur Schule hinzufügen.
* "TEACHER_CREATE", der Lehrer darf Lehrer zur Schule hinzufügen.
</pre>

<pre>
<b>administrator</b>
* "ADMIN_VIEW", der Schul-Admin darf den Administrationsbereich der Schule sehen.
</pre>

<pre>
<b>demo</b>
* "BASE_VIEW", der Nutzer darf die generelle Anwendung sehen.
* "DASHBOARD_VIEW", der Nutzer darf das Dashboard sehen.
* "LESSONS_VIEW", der Nutzer darf neue Themen erstellen.
* "TOOL_NEW_VIEW", der Nutzer darf neue Tools erstellen.
* "TOOL_VIEW", der Nutzer darf Tools sehen.
</pre>

<pre>
<b>helpdesk</b>
* "HELPDESK_VIEW", der Nutzer darf den Helpdesk sehen und bearbeiten.
</pre>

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

