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

## 3.8. Test nicht erfolgreich?
Falls der Browser nichts anzeigt versuche das Problem mit Folgendem Code zu beheben.
`ln -s /etc/phpmyadmin/apache.conf /etc/apache2/conf.d/phpmyadmin.conf`

Nun noch die Änderungen neu laden und wie in Schritt 3.7 testen
`/etc/init.d/apache2 reload`

Falls es jetzt immer noch nicht funktioniert bitte neu starten mit und danach wie in Schritt 7 testen.
`sudo reboot`

# 4. phpMyAdmin nur aus dem lokalen Netzwerk erreichbar machen
## 4.1. Anmelden per SSH am Pi
## 4.2. Symlink auf /etc/phpmyadmin/apache.conf
`sudo nano /etc/apache2/conf.d/phpmyadmin.conf`
## 4.3. Datei folgendermaßen anpassen:
`<Directory /usr/share/phpmyadmin>`

`        Options FollowSymLinks`

`        DirectoryIndex index.php`

`        Order Deny,Allow`

`        Deny from all`

`        Allow from 192.168.2.0/24  <- Hier natürlich euer Netzwerk rein`

`        <IfModule mod_php5.c>`
## 4.4. Datei speichern
## 4.5. Apache restarten
`/etc/init.d/apache2 restart` 

# 5. FTP-Server installieren
## 5.1. ProFTPD installieren
`sudo apt-get install proftpd`

## 5.2. Konfiguration bearbeiten
Wir begeben uns in den Ordner** /etc/proftpd/** und bearbeiten die **proftpd.conf**
`sudo nano /etc/proftpd/proftpd.conf`

## 5.3. Virtuellen User erstellen
Da wir virtuelle User vorziehen fügen wir folgenden Code ein:
`DefaultRoot ~`
`AuthOrder              mod_auth_file.c  mod_auth_unix.c`
`AuthUserFile /etc/proftpd/ftpd.passwd`
`AuthPAM off`
`RequireValidShell off`

Wir erstellen nun einen virtuellen User mit dem namen piforum für das Verzeichnis /var/www. Für die nötigen Lese/-Schreibrechte geben wir dem virtuellen User mit dem Parameter --uid und --gid die Rechte des Users "www-data". Mit dem Befehl "id www-data" erfahrt ihr die User/-Ggruppen ID.
Ihr werdet aufgefordert ein Passwort zu vergeben.
`sudo ftpasswd --passwd --name piforum --uid 33 --gid 33 --home /var/www/ --shell /bin/false`

## 5.4. Server neustarten
`sudo /etc/init.d/proftpd restart`

ggf. Lese/ - Schreibrechte setzen
`chmod g+s /var/www`
`chmod 775 /var/www`
`chown -R www-data:www-data /var/www`