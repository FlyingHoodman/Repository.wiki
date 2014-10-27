http://www.danielgrunwald.de/coding/svn/


### Installation Subversion

### Lokales Repository erstellen
Leeren Ordner im Windows-Exlorer erstellen.  
Rechtsklick -> TortoiseSVN -> create repository here...  

### Working Copy erstellen und an Repository anbinden
Leeren Ordner erstellen und Rechtsklick darauf: 
SVN checkout:   
In dem geöffneten Menü nun in "URL of repository" die URL zum Repository-Ordner angeben:   
file:///c:/.../Repository    [beachten: file///  ||  und  / anstatt \]   
Sonst stimmt alles, somit mit "OK" bestätigen.


### Lokales Repository in Eclipse anbinden
http://www.jayway.com/2009/04/03/setting-up-a-local-subversion-repository-to-use-with-your-eclipse/  
In Eclipse (subclipse muss installiert sein):  Window -> Show View ->Other->SVN -> SVN Repositories  
Rechtsklick in View: New -> Repository Location  
Pfad zu angelegtem SVN-Ordner angeben: file:///c:/.../Repository  
Rechtsklick auf den nun erstellten Ordner:  Erstellen eines neuen Ordners mit Namen "trunk".   
Rechtsklick auf den trunk-Ordner: Import -> gewünschter Projekt-Ordner mit der .project-Datei wählen.  

Anlegen einer lokalen Kopie:  
Package Explorer: Import -> SVN -> Checkout Projects from SVN.  
Repository auswählen und Import beenden. Das Projekt kann hierbei überschrieben werden.



