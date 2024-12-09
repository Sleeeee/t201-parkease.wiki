Ici se trouvent les tests exécutés pour valider les méthodes spécifiées [ici](https://github.com/Sleeeee/t201-parkease/wiki/Validation-des-m%C3%A9thodes-%E2%80%90-Arnaud).

- ParkingSpot ([source](https://github.com/Sleeeee/t201-parkease/blob/main/src/models.py) - [test](https://github.com/Sleeeee/t201-parkease/blob/main/unit_tests/test_models.py))

| **Méthodes**     | **État initial**             | **Paramètres**                        | **Retour**       | **État final**                                                                                                                                   |
|-------------------|------------------------------|---------------------------------------|------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| `test_init()`     |                              | `ParkingSpot(1, 2, "test")`           | `ValueError`     |                                                                                                                                                  |
|                   |                              | `ParkingSpot(1, 2, "free")`           | `None`           | `id=1, spot_number=2, status="free", linked_car=None`                                                                                           |
|                   |                              | `ParkingSpot(2, 3, "occupied")`       | `None`           | `id=2, spot_number=3, status="occupied", linked_car=None`                                                                                       |
|                   |                              | `ParkingSpot(0, 1, "booked")`         | `None`           | `id=0, spot_number=1, status="booked", linked_car=None`                                                                                         |
| `test_enter()`    | `ParkingSpot(2, 3, "occupied")` | `enter("abc", True)`               | `AssertionError` | Pas de changement                                                                                       |
|                   | `ParkingSpot(3, 4, "free")`   | `enter("acd", True)`                | `None`           | `id=3, spot_number=4, status="occupied", linked_car.registration_plate="acd", linked_car=PremiumCar`                                           |
|                   | `ParkingSpot(1, 2, "free")`   | `enter("bcd", False)`               | `None`           | `id=1, spot_number=2, status="occupied", linked_car.registration_plate="bcd", linked_car=StandardCar`                                          |
|                   | `ParkingSpot(4, 4, "booked")` | `enter("acd", True)`                | `AssertionError` | Pas de changement                                                                                                                              |
|                   |                              | `enter("prem", False)`               | `AssertionError` | Pas de changement                                                                                                                              |
|                   |                              | `enter("prem", True)`                | `None`           | `id=4, spot_number=4, status="occupied", linked_car.registration_plate="prem", linked_car=PremiumCar`                                          |
| `test_exit()`     | `ParkingSpot(1, 1, "free")`   | `exit("abc")`                       | `AssertionError` | Pas de changement                                                                                                                              |
|                   | `ParkingSpot(2, 2, "occupied")` | `exit("flckqzdmqd")`             | `AssertionError` | Pas de changement                                                                                                                              |
|                   | `ParkingSpot(3, 3, "occupied")` | `exit("cde")`                    | `None`           | `id=3, spot_number=3, status="free", linked_car=None`                                                                                          |
| `test_booking()`  | `ParkingSpot(1, 1, "occupied")` | `book("abc", True)`              | `AssertionError` | Pas de changement                                                                                                                              |
|                   | `ParkingSpot(2, 2, "free")`   | `book("abc", False)`               | `AssertionError` | Pas de changement                                                                                                                              |
|                   |                              | `book("prem", True)`                | `None`           | `id=2, spot_number=2, status="booked", linked_car.registration_plate="prem", linked_car=PremiumCar`                                            |
| `test_pay()`      | `ParkingSpot(1, 1, "free")`   | `pay("abc", 6.0)`                  | `AssertionError` | Pas de changement                                                                                                                              |
|                   | `ParkingSpot(2, 2, "occupied")` | `pay("abc", 6.0)`               | `AssertionError` | Pas de changement                                                                                                                              |
|                   |                              | `pay("prem", 5.0)`                  | `10.0`           | Pas de changement                                                                                                                              |
|                   | `ParkingSpot(3, 3, "occupied")` | `pay("stand", 5.0)`             | `15.0`           | Pas de changement                                                                                                                              |

## Feedback

Grâce à ces tests, j'ai pu finir d'implémenter l'option de booking au niveau du booking et dans toutes les autres méthodes liées (pay, enter, init, etc...)
Les tests unitaires nous ont été d'une grande aide pour patcher les oublis et autres tests inutiles.

Au final, tous les tests sont ok 👍 

![Capture d’écran 2024-12-06 180008](https://github.com/user-attachments/assets/2dcbaee8-301c-4df1-bde6-2d208678ff7c)

et voici le taux de coverage (représentant les tests de tout le monde)

![Capture d’écran 2024-12-06 175955](https://github.com/user-attachments/assets/34c40a63-9b1b-4065-8bb6-c538031ebbde)

Evidemment, les tests des méthodes que j'ai spécifiées ont couvert à 100% les lignes de codes visées.

### [Lien de la vidéo explicative](https://youtu.be/MwxE7_YOcP0)



### Le tableau des données de test à été généré en partie avec **chatGpt**


