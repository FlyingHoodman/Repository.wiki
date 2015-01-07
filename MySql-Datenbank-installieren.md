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