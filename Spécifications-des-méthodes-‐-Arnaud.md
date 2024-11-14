## ParkingSpot - [source](https://github.com/Sleeeee/t201-parkease/blob/main/src/models.py)
### \_\_init\_\_(id : int, spot_number : int, status : str)
```
"""
PRE : id est un int identifiant le spot de parking, spot_number est un int correspondant au numéro du spot dans sa rangée et status est une string décrivant si le spot est occupé, libre ou booké
POST : Initialise les variables d'instances
"""
``` 
### enter(registration_plate: str) : void
``` 
"""
PRE : registration_plate est une string identifiant la plaque du véhicule qui rentre dans le spot
POST : change le status
"""
``` 
### exit(registration_plate: str) : void
``` 
``` 
### book(registration_plate: str) : void
``` 
``` 
### pay(registration_plate: str, time_spent : float)