# SQL-Statements
## Get

### Preisverlauf des Spielers heraussuchen
`"SELECT PRICE,DATE from player_price pr, player pl where pr.NAME = pl.NAME AND pr.Name ="+playername`

### Preis zu bestimmten Zeitpunkt
`"SELECT PRICE from player_price pr, player pl where pr.NAME = pl.NAME and pr.NAME="+playername+" AND pr.DATE="+date`

### Spielerdaten ausgeben
`"SELECT NAME,RATING from player`


## Set

### Spieler hinzufügen
`"INSERT INTO player VALUES(NAME,RATING)"`

### Spielerpreis aktualisieren/erweitern
`"INSERT INTO player_price(NAME,PRICE,DATE)"`
