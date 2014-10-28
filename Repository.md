### Projekt anlegen

Zuerst muss ein Projekt-Ordner unterhalb des Repositories angelegt werden.  
In diesem Ordner werden 3 weitere Ordner eingefügt: "trunk", "branches" und "tags".  
Dieser Vorgang kann durch ein SVN client, z.B. tortoiseSVN Repository Browser, vorgenommen werden.  
Beim Start des Tools muss zuerst die URL des Repositories angegeben werden und danach die User-Daten (Benutzer, PW).  

### Projekt importieren

Im zweiten Schritt wird das Projekt ins Repository importiert. Wurde das Subclipse-PlugIn in Eclipse bereits installiert, so kann man dies von dort aus vornehmen:   
In Eclipse: Window -> Show View ->Other->SVN -> SVN Repositories
Rechtsklick in View: New -> Repository Location
URL zu angelegtem SVN-Ordner angeben.  
Rechtsklick auf den "trunk"-Ordner -> SVN Import.  
Im erscheinenden Menü den Pfad zum zu importierenden Projekt angeben und starten.  
Danach sollte das Projekt im trunk-Ordner vorhanden sein.  

### Lokale Work Copy in Eclipse einbinden

Um das Projekt in Eclipse als Work Copy anzulegen, müssen folgende Schritte durchgeführt werden:  
1. in Eclipse: Rechtsklick auf Project Explorer: Import -> SVN -> Checkout Projects from SVN.  
2. Darin muss das Repository ausgewählt und darin der trunk-Ordner ausgewählt werden.  
3. Im weiteren Schritt wird noch der Zielordner angegeben, in dem die Work Copy liegen soll.  
4. Eclipse importiert nun das Projekt.


### Subclipse Benutzung  

Um Änderungen an das Repository zu übermitteln, muss man auf mit rechtsklick auf des Repository klicken.
Dann Team -> Commit..  
Im neu erscheinenden Fenster kann nun noch ein Kommentar zu den Änderungen verfasst werden und dann die Changes abschickt werden.  

