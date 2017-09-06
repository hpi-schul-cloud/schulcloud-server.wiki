### Permissions in der Schul-Cloud
derzeit gibt es Frontend und Backend Permissions.

Dabei sind die Backend Permissions wie folgt aufgebaut:
Pro Service gibt es die Permissions: `_VIEW, _CREATE, _EDIT`.

Dabei ist 

`_VIEW` für `FIND/GET`

`_CREATE` für `DELETE/POST`

`_EDIT` für `PATCH/PUT`

Diese Permissions gelten für jeden Service und müssen entsprechend eingerichtet werden. Des Weiteren können nicht JWT-Routen nicht geschützt werden durch Permissions.

---

Frontend Permissions sind derzeit noch nicht ganz so gegliedert und werden in der Zukunft an ein ähnliches System angepasst.

Dabei gibt es zurzeit folgende Permissions im Frontend:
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
* "TOOL_VIEW", der Nutzer darf Tools sehen.
</pre>

<pre>
<b>demoStudent</b>
* keine Extra Permissions
</pre>

<pre>
<b>demoTeacher</b>
* "LESSONS_VIEW", der Nutzer darf neue Themen erstellen.
* "TOOL_NEW_VIEW", der Nutzer darf neue Tools erstellen.
</pre>

<pre>
<b>helpdesk</b>
* "HELPDESK_VIEW", der Nutzer darf den Helpdesk sehen.
* "HELPDESK_EDIT", der Nutzer darf den Helpdesk bearbeiten.
</pre>