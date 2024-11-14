## ParkingLot (ParkingFloor et ParkingRow agissent selon la même logique) - [source](https://github.com/Sleeeee/t201-parkease/blob/main/src/models.py)
### \_\_init\_\_(self, lot_number: int)
```
"""
PRE : lot_number est un entier
POST : l'objet ParkingLot possède un numéro d'identification et un dictionnaire vide contenant les étages (qui contiendront les rangées, qui elles contiendront les emplacements)
"""
```
### add_spot(spot: dict[str: int])
```
"""
PRE : Spot est un dictionnaire dont les clés sont "id", "spot_number", "row_number", "floor_number", chacune correspondant à un entier
POST : Si l'étage demandé n'existe pas, il est créé (à vide). Appelle ensuite la méthode add_spot() de l'objet ParkingFloor, qui va créer un ParkingRow si besoin. À terme, L'objet ParkingSpot est créé dans le ParkingRow correspondant
RAISES : KeyError si l'emplacement existe déjà
"""
```
### remove_spot(spot: dict[str: int])
```
"""
PRE : 
POST : 
"""
```

## ParkingController
### new_entry(floor_number: int, row_number: int, spot_number: int) : str
```
"""
PRE : 
POST : 
"""
```
### new_exit(floor_number: int, row_number: int, spot_number: int) : str
```
"""
PRE : 
POST : 
"""
```