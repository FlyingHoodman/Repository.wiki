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
