# SQL-Statements
## Get

### Preisverlauf des Spielers heraussuchen
`"SELECT PRICE,DATE from player_price pr, player pl where pr.NAME = pl.NAME AND pr.Name ="+playername`

### Preis zu bestimmten Zeitpunkt
`"SELECT PRICE from player_price pr, player pl where pr.NAME = pl.NAME and pr.NAME="+playername+" AND pr.DATE="+date`

## Set

