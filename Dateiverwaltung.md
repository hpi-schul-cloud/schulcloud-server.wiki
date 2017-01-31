# Einführung
Über die Schul-Cloud ist es möglich, in mehreren Kontexten eine eigene Dateiverwaltung einzurichten. So können beispielsweise Lehrer Dateien für ihre Kurse verwalten, Schulleiter schulweite Dateien verbreiten und jeder Schüler seine eigenen Ordner verwalten. Die Schul-Cloud bietet hier Verknüpfungen mit mehreren Diensten, wie zum Beispiel [Amazon S3](https://en.wikipedia.org/wiki/Amazon_S3).

# Ordnerstruktur
Die Struktur der Schul-Cloud Dateiverwaltung sieht vor, dass jede Schule eine eigene logische Einheit besitzt. Im AWS-S3-Standard wäre dies ein Bucket. Diese Einheit enthält wiederum vier große Subkomponenten als Unterordner:
* school, welche Dateien auf Schulebene besitzt und vom Schuladmin verwaltet werden und mit allen Angehörigen einer Schule, d.h. Schüler, Lehrer, AG-Leiter usw. geteilt werden können
* classes, welche wieder eine Dateistruktur pro Klasse einer Schule besitzt
* courses, welche wieder eine Dateistruktur pro Kurs einer Schule besitzt
* users, welche die Dateiverwaltung für jeden Schüler/ Lehrer der Schule besitzt
![dateiverwaltung - ordnerstruktur - page 1](https://cloud.githubusercontent.com/assets/9433996/22286151/7c79f2a8-e2ee-11e6-9b96-46de0baadf0b.png)

Diese Struktur kann beliebig ausgebaut werden auf Landesebene, Bundesebene etc.

# Kommunikation Frontend - Backend - AWS

