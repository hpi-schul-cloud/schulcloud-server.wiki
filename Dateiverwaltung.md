# Einführung
Über die Schul-Cloud ist es möglich, in mehreren Kontexten eine eigene Dateiverwaltung einzurichten. So können beispielsweise Lehrer Dateien für ihre Kurse verwalten, Schulleiter schulweite Dateien verbreiten und jeder Schüler seine eigenen Ordner verwalten. Die Schul-Cloud bietet hier Verknüpfungen mit mehreren Diensten, wie zum Beispiel [Amazon S3](https://en.wikipedia.org/wiki/Amazon_S3).

![strategy pattern files](https://cloud.githubusercontent.com/assets/9433996/24956834/cc582b8c-1f89-11e7-9307-f57d462c503b.png)

# Ordnerstruktur
Die Struktur der Schul-Cloud Dateiverwaltung sieht vor, dass jede Schule eine eigene logische Einheit besitzt. Im AWS-S3-Standard wäre dies ein Bucket. Diese Einheit enthält wiederum vier große Subkomponenten als Unterordner:
* `school`, welche Dateien auf Schulebene besitzt und vom Schuladmin verwaltet werden und mit allen Angehörigen einer Schule, d.h. Schüler, Lehrer, AG-Leiter usw. geteilt werden können
* `classes`, welche wieder eine Dateistruktur pro Klasse einer Schule besitzt
* `courses`, welche wieder eine Dateistruktur pro Kurs einer Schule besitzt
* `users`, welche die Dateiverwaltung für jeden Schüler/ Lehrer der Schule besitzt
![dateiverwaltung - ordnerstruktur - page 1](https://cloud.githubusercontent.com/assets/9433996/22286151/7c79f2a8-e2ee-11e6-9b96-46de0baadf0b.png)

Diese Struktur kann beliebig ausgebaut werden auf Landesebene, Bundesebene etc. 

# Kommunikationsablauf

<pre>
<b>Client</b> bezeichnet im folgenden das Schul-Cloud Frontend.
<b>Server</b> bezeichnet im folgenden das Schul-Cloud Backend.
<b>Storage-Provider</b> bezeichnet im folgenden einen File-Storage Provider, z.B. einen S3 Server
</pre>

Im Grunde wird die gesamte Verwaltung der Dateistruktur über den Server vorgenommen. Dieser stellt Schnittstellen bereit, damit der Server Aktionen über bestimmte Dateien vornehmen kann. Der Server wählt zudem für jede Schule den richtigen Storage-Provider über ein [Strategy Pattern](https://de.wikipedia.org/wiki/Strategie_(Entwurfsmuster)) aus. Das Permission-Management wird vom Schul-Cloud-Server betrieben, wobei für jeden Request ein storageContext mitgesendet werden muss. Über den im Client authentifizierten User wird dann geprüft, ob er entsprechende Berechtigungen im vorhandenen Kontext hat (z.B. ist er Lehrer des Kurses, ist er Mitglied des Kurses, handelt es sich tatsächlich um seinen Ordner usw.). Momentan verfügt der Server über folgende Funktionen:
* `create`, erstellt für eine Schule eine logische Dateieinheit auf dem Storage-Provider der Schule
* `getFiles`, erstellt eine Liste der aktuell auf dem Storage befindlichen Dateien und Ordner für einen bestimmten Kontext (z.B. Kurs, Schüler usw.).
* `deleteFile`, löscht eine Datei aus einem gegebenen Kontext.
* `generateSignedUrl`, erstellt eine signierten Zugriffslink, um extern Operationen auszuführen (z.B. Uploaden oder Downloaden von Dateien).
* `createDirectory`, erstellt einen neuen Ordner.

Die API-Funktionalität ist [über Swagger dokumentiert](https://schul.tech:3030/docs/#!/fileStorage)

Im Folgenden wird diese Art der Kommunikation am Beispiel von getFiles beschrieben:

![kommunikation backend - frontend - filestorage provider - client-backend-storage](https://cloud.githubusercontent.com/assets/9433996/22461863/4e2dbd28-e7ab-11e6-97e6-48782d9f6ed7.png)

Bei bestimmten Funktionen wie dem Hochladen einer Datei, wobei größere Datenmengen vom Client gesendet werden müssen, generiert der Server nur eine Berechtigungs-URL, auf die der Client dann zum Uploaden oder Downloaden zugreifen kann. 

Im Folgenden wird diese Art der Kommunikation am Beispiel von downloadFile beschrieben:


![kommunikation backend - frontend - filestorage provider - uploadfile](https://cloud.githubusercontent.com/assets/9433996/22462017/eb2191b8-e7ab-11e6-9af1-b4690b2d3bb4.png)

Bilder Copyright by Amazon, Microsoft