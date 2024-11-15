## ParkingSpot - [source](https://github.com/Sleeeee/t201-parkease/blob/main/src/models.py)
### \_\_init\_\_(id : int, spot_number : int, status : str)
- PRE : id est un int identifiant le spot de parking, spot_number est un int correspondant au numéro du spot dans sa rangée et status est une string décrivant si le spot est occupé, libre ou booké
- POST : Initialise les variables d'instances et une variable linked_car qui est définie à vide.
### enter(registration_plate: str)
- PRE : registration_plate est une string identifiant la plaque du véhicule qui rentre dans le spot
- POST : Change le statut du spot en "occupé" si le spot était libre et attribue une voiture avec sa plaque au spot.
- RAISES : AssertionError si le spot n'était pas "libre", TypeError si la Registration_plate n'est pas une string,
### exit(registration_plate: str)
- PRE : registration_plate est une string identifiant la plaque du véhicule qui sort du spot
- POST : Change le statut du spot en "libre" si le spot était occupé et désattribue la voiture désignée de ce spot
- RAISES : AssertionError si le spot n'était pas "occupé" et si la plaque entrée dans les paramètres ne correspond pas à la plaque du véhicule sur le spot, TypeError si la Registration_plate n'est pas une string
### book(registration_plate: str)
- PRE : registration_plate est une string identifiant la plaque du véhicule qui veut booker un spot
- POST : change le statut du spot en "booké", lui attribue un identifiant de booking, tout ça si le client est premium
- RAISES : AssertionError si le client n'est pas premium et/ou que la place était occupée, TypeError si la Registration_plate n'est pas une string 
### pay(registration_plate : str, time_spent : float)
- PRE : reistration_plate est une string identifiant la plaque du véhicule sortant dont le payement n'a pas été effectué, time_spent est un float correspondant au temps passé de la voiture sur la place de parking.
- POST : Retourne une multiplication entre le tarif horaire lié à la voiture et son temps passé, ce qui correspond à la somme due.
- RAISE : AssertionError si le statut du spot est toujours "occupé" et/ou si la plaque d'immatriculation entrée en paramètre ne match pas avec celle liée à la voiture qui doit payer, TypeError si registration_plate n'est pas une string et/ou que time_spent n'est pas de type float, enfin une ValueError si le time_spent est négatif. 