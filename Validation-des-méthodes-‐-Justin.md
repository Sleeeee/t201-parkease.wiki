Ici se trouvent les tests exécutés pour valider les méthodes spécifiées [ici](https://github.com/Sleeeee/t201-parkease/wiki/Sp%C3%A9cifications-des-m%C3%A9thodes-%E2%80%90-Justin).
Voici les deux classes concernées : 
- `ParkingLot` ([source](https://github.com/Sleeeee/t201-parkease/blob/main/src/models.py) - [tests](https://github.com/Sleeeee/t201-parkease/blob/main/unit_tests/test_models.py))
- `ParkingController` ([source](https://github.com/Sleeeee/t201-parkease/blob/main/src/controllers/parking_controller.py) - [tests](https://github.com/Sleeeee/t201-parkease/blob/main/unit_tests/test_parking_controller.py))

## `ParkingLot.__init()__`
| Cas de figure | Paramètres | Valeur retour | Etat final                              |
|---------------|------------|---------------|-----------------------------------------|
| init_positive | 2          | None          | self.lot_number = 2<br>self.floors = {} |
|               | 5          | None          | self.lot_number = 5<br>self.floors = {} |
| init_negative | -1         | ValueError    |                                         |
|               | -3         | ValueError    |                                         |
| init_zero     | 0          | ValueError    |                                         |

## `ParkingLot.add_spot()`
| Cas de figure    | Etat initial     | Paramètres                                                                             | Valeur retour | Etat final                                                                                                                            |
|------------------|------------------|----------------------------------------------------------------------------------------|---------------|---------------------------------------------------------------------------------------------------------------------------------------|
| add_non_existing | self.floors = {} | {<br>  "id":12,<br>  "spot_number":1,<br>  "row_number":2,<br>  "floor_number": 3<br>} | None          | self.floors = {3: ParkingFloor(3)}<br>self.floors[3].rows = {2: ParkingRow(2)}<br>self.floors[3].rows[2].spots = {1: ParkingSpot(12)} |
|                  |                  |                                                                                        |               |                                                                                                                                       |
|                  |                  |                                                                                        |               |                                                                                                                                       |
| add_existing     |                  |                                                                                        |               |                                                                                                                                       |
| add_wrong_format |                  |                                                                                        |               |                                                                                                                                       |
| add_negative     |                  |                                                                                        |               |                                                                                                                                       |
## `ParkingLot.remove_spot()`

## `ParkingController.new_entry()`

## `ParkingController.new_exit()`