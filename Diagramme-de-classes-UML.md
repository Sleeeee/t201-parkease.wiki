## Diagramme

![Capture d’écran 2024-11-14 115422](https://github.com/user-attachments/assets/cacfff97-d2b9-47d9-a59b-6931589316f2)

### ParkingLot / ParkingFloor / ParkingRow
Le logiciel de gestion de parking implémente une série de classes pour ajouter un niveau d'abstraction et simplifier la logique.
Lors de l'initialisation du programme, un objet ParkingLot est créé. C'est cet objet qui contiendra l'intégralité des places de parking de manière structurée. 
- parking_lot_object.floors : dictionnaire reliant des int (le numéro d'étage : 0, 3, -2, ...) à des objets ParkingFloor.
- parking_floor_object.rows : dictionnaire reliant des int à des ParkingRow
- parking_row_object.spots : dictionnaire reliant des int à des ParkingSpot
- [lot/floor/row/spot]_number : numéro permettant d'identifier l'objet au sein de son contenant
- [add/remove]_spot() : permettent par le biais du dictionnaire passé en argument, de créer un ParkingSpot à l'emplacement indiqué. Cela permettra de créer l'objet ParkingLot dynamiquement en fonction des données stockées sur disque, mais également de moduler le parking virtuel selon l'évolution du parking réel. Il est possible, en ajoutant un emplacement à un étage non existant par exemple, de créer l'étage, la rangée spécifiée, et y insérer la place de parking.

### ParkingSpot
- id : unique dans l'intégralité du parking, 
- spot_number : numéro d'ordre dans leur rangée, un statut (qui définit si la place est libre/occupée/réservée)
- linked_car : si elles sont réservées ou occupées, un objet Car est placé dans cette variable d'instance
- enter()/exit()/book() : entrée, sortie et réservation, permettant les va-et-vient sur l'emplacement, le paiement qui sera effectué à la sortie, et la mise à jour de l'état au niveau de l'interface et du stockage (enregistrement du passage de la voiture). Lorsqu'une voiture se gare sur l'emplacement, la date et l'heure sont relevées et stockées. Lorsque cette voiture libère la place, l'instant d'entrée est réupéré afin de permettre le calcul du prix, et de stocker la transaction par l'utilisation d'un objet Payment.

### Car
- registration_plate : plaque d'immatriculation unique

### PremiumCar / StandardCar
 Les classes PremiumCar et StandardCar héritent de Car, et les objets sont instanciés en PremiumCar ou StandardCar selon la présence ou non de la plaque d'immatriculation dans la liste des abonnements. Ces deux classes possèdent un tarif horaire, réduit pour les abonnés. Un non-abonné dispose de la méthode additionnelle subscribe() afin de s'abonner, et l'abonné a un tarif horaire 20% inférieur à celui d'un non-abonné. Il peut également se désabonner et réserver des places.

### Payment
Un objet Payment est caractérisé par son montant, la date et heure à laquelle il est effectué, la plaque d'immatriculation ayant passé la transaction, et l'identifiant de la place correspondante. Elle possède une méthode permettant de la stocker afin de disposer d'un historique.

### Controllers
Les controllers sont la connexion entre l'interface graphique et la base de données. Ils donnent une meilleure structure au code, et permettent de faire des vérifications avant d'altérer la database. Ils emploient les autres classes et leurs méthodes afin d'assurer une lisibilité maximale de leurs fonctions.

## Remarques du client
Voici une transcription des retours de notre client : 
- Le nom Subscriber est ambigü avec le pattern publish-subscribe et il serait judicieux de changer son nom. **DONE : refactoré en PremiumCar**
- L'attribut HOURLY_RATE devrait plutôt être placé dans les classes enfants. **DONE**
- Cardinalité incorrecte entre `ParkingSpot` et `Car`. **DONE : modifié en 1 : 0..1**
- Trop peu de détail expliquant comment les différents acteurs agissent (méthodes). **DONE : ajout des classes `Controller` ainsi que leurs méthodes**

## Code MermaidJS
```
classDiagram
    class ParkingLot {
        + lot_number : int
        + floors : dict[int : ParkingFloor]
        + add_spot(spot : dict[str : int]) void
        + remove_spot(spot : dict[str : int]) void
    }
    
    class ParkingFloor {
        + floor_number : int
        + rows : dict[int : ParkingRow]
        + add_spot(spot : dict[str : int]) void
        + remove_spot(spot : dict[str : int]) void
    }

    class ParkingRow {
        + row_number : int
        + spots : dict[int : ParkingSpot]
        + add_spot(spot : dict[str : int]) void
        + remove_spot(spot : dict[str : int]) void
    }

    class ParkingSpot {
        + id : int
        + spot_number : int
        + status : string
        + linked_car : Car
        + enter(registration_plate: str) void
        + exit() void
        + book(registration_plate: str) void
        + pay() void
    }

    class Car {
        + registration_plate : str
    }

    class PremiumCar {
        + hourly_rate : float
    }

    class StandardCar {
        + hourly_rate : float
    }

    class Payment {
        + amount : float
        + datetime : datetime
        + registration_plate : str
        + spot_id : int
    }

    class ParkingController {
        + parking_lot : ParkingLot
        + fetch_parking_data() void
        + create_new_spot(floor_number: int, row_number : int, spot_number : int) str
        + delete_spot(floor_number: int, row_number : int, spot_number : int) str
        + new_entry (floor_number: int, row_number : int, spot_number : int, registration_plate : str) str
        + new_exit(floor_number: int, row_number : int, spot_number : int, registration_plate : str) str
        + reserve_spot(spot_id: int, registration_plate: str) void
        + cancel_reservation(spot_id: int, registration_plate: str) void
    }

    class PaymentsController {
        + fetch_payments_data() list
    }

    class AnalyticsController {
        + fetch_usage_data() list
    }

    class DatabaseController {
        + directory : path
        + path : path
        + init_database() void
        + fetch_all_parking_spots() list
        + fetch_last_spot_usage(spot_id : int) list
        + fetch_last_usage_time(spot_id : int) list
        + create_parking_spot(floor_number : int, row_number : int, spot_number : int) void
        + delete_parking_spot(floor_number: int, row_number : int, spot_number : int)
        + new_entry(spot_id : int, registration_plate : str) void
        + new_exit(spot_id : int, registration_plate : str) void
        + fetch_all_payments() list
        + new_payment(usage_id : int, registration_plate : str, amount : float) void
        + fetch_all_usages() list
    }

    ParkingLot "1" *-- "0..n" ParkingFloor : constitue
    ParkingFloor "1" *-- "0..n" ParkingRow : constitue
    ParkingRow "1" *-- "0..n" ParkingSpot : constitue
    ParkingSpot "1" --> "0..1" Car : est occupée par
    Car <|-- PremiumCar
    Car <|-- StandardCar
    ParkingSpot "1" --> "0..n" Payment : génère / enregistre
    ParkingController "1" *-- "1" ParkingLot : contient / est géré par
    ParkingController --> DatabaseController : emploie les méthodes de
    PaymentsController --> Payment : récupère l'historique
    PaymentsController --> DatabaseController : emploie les méthodes de
    AnalyticsController --> DatabaseController : emploie les méthodes de
```