## ParkingLot (ParkingFloor et ParkingRow agissent selon la même logique) - [source](https://github.com/Sleeeee/t201-parkease/blob/main/src/models.py)
### \_\_init\_\_(self, lot_number: int)
- PRE : lot_number est un entier
- POST : l'objet ParkingLot possède un numéro d'identification et un dictionnaire vide contenant les étages (qui contiendront les rangées, qui elles contiendront les emplacements)
- RAISES : ValueError si lot_number n'est pas strictement positif

### add_spot(spot: dict[str: int])
- PRE : Spot est un dictionnaire dont les clés sont "id", "spot_number", "row_number", "floor_number", chacune correspondant à un entier
- POST : Si l'étage demandé n'existe pas, il est créé (à vide). Appelle ensuite la méthode add_spot() de l'objet ParkingFloor, qui va créer un ParkingRow si besoin. À terme, L'objet ParkingSpot est créé dans le ParkingRow correspondant
- RAISES : ValueError si l'emplacement existe déjà / TypeError si spot n'est pas un dictionnaire ou ne correspond pas à la description indiquée

### remove_spot(spot: dict[str: int])
- PRE : Spot est un dictionnaire dont les clés sont "id", "spot_number", "row_number", "floor_number", chacune correspondant à un entier
- POST : Supprime l'emplacement spécifié. Supprime également la rangée/l'étage si vide après l'opération
- RAISES : ValueError si l'emplacement n'existe pas / TypeError si spot n'est pas un dictionnaire ou ne correspond pas à la description indiquée

## ParkingController
### new_entry(floor_number: int, row_number: int, spot_number: int, registration_plate: str) : str
- PRE : floor_number, row_number et spot_number sont des entiers désignant la place de parking, registration_plate est la plaque d'immatriculation du véhicule entrant
- POST : Le statut de l'emplacement est occupé, la voiture liée à l'emplacement correspond à la plaque d'immatriculation, et la base de données contient une nouvelle entrée.
- RETURNS : Un str contenant un message d'erreur si l'emplacement est déjà occupé où s'il n'existe pas. Un str vide si tout se passe comme prévu

NB : [ParkingSpot.enter()](https://github.com/Sleeeee/t201-parkease/wiki/Sp%C3%A9cifications-des-m%C3%A9thodes-%E2%80%90-Arnaud) renvoie une AssertionError si l'emplacement est occupé

### new_exit(floor_number: int, row_number: int, spot_number: int) : str
- PRE : floor_number, row_number et spot_number sont des entiers désignant la place de parking, registration_plate est la plaque d'immatriculation du véhicule sortant
- POST : Le statut de l'emplacement est libre, aucune voiture n'est liée à l'emplacement, l'entrée de la base de donnée est marquée comme cloturée
- RETURNS : Un str contenant un message d'erreur  si l'emplacement n'est pas occupé, si la plaque d'immatriculation ne correspond pas avec celle enregistrée dans ParkingSpot.linked_car.registration_plate, ou si l'emplacement n'existe pas. Un str vide si tout se passe comme prévu

NB : [ParkingSpot.exit()](https://github.com/Sleeeee/t201-parkease/wiki/Sp%C3%A9cifications-des-m%C3%A9thodes-%E2%80%90-Arnaud) renvoie une AssertionError si l'emplacement est libre