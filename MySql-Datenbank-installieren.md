# 1. PHP5 Installation
## 1.1.  PHP5 installieren
`sudo apt-get install php5`

## 1.2.  Installation testen
- In Verzeichnis `cd /var/ww` wechseln
- Datei phpinfo.php erstellen `sudo nano phpinfo.php`
- Mit Nano Editor folgenden Text in die Datei schreiben:
`<?php`
`phpinfo();`
`?>`

Zum Schließen und speichern der Datei **Strg + X** drücken.
Speichern ohne Verlassen: **Strg + O**   

Im Browser nun die IP-Adresse des Pi mit /phpinfo.php angeben.

# 2. MySql installieren
## 2.1. Root-Rechte holen
`sudo bash`

## 2.2. MySql installieren
`apt-get install mysql-server mysql-client php5-mysql` 

## 2.3. Passwort festlegen
Root-Passwort festlegen

## 2.4. Neustart
System neustarten: `sudo reboot`

Falls bei statischer IP-Adresse nicht funktioniert:
`nano etc/mysql/my.cnf`

bind-adress = 127.0.0.0
überschreiben mit
bind-adress = 192.168.xxx.xxx

# 3. phpMyAdmin installieren
## 3.1. Root-Rechte holen
`sudo bash`

## 3.2. phpMyAdmin installieren
`apt-get install libapache2-mod-auth-mysql php5-mysql phpmyadmin`

## 3.3. phpMyAdmin auf Apache konfigurieren
apache2 auswählen

## 3.4. Datenbanken automatisch erstellen
Das System benötigt ein paar Datenbanken für die korrekte Funktion. Mit YES bestätigen

## 3.5. Passwort für phpMyAdmin und Datenbankenserver
Passwort, welches für die Installation von MySql verwendet wurde, angeben
Als nächstes ein Passwort für den phpMyAdmin Zugang festlegen und bestätigen

## 3.6. Apache mit phpMyAdmin verbinden
Nun müssen wir die php.ini Datei ändern damit phpMyAdmin auch mit Apache verknüpft werden kann
Dazu benutzten wir den Nano Editor:
`sudo nano /etc/php5/apache2/php.ini`
Folgenden Coden in die php.ini eintragen:
extension=mysql.so

## 3.7. Installation testen
Wir rufen die Adresse http://ip-adresse-deines-pis/phpmyadmin/  auf und prüfen ob die Installation erfolgreich war



