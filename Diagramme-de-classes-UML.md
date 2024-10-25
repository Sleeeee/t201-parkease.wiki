## Diagramme

![Capture d’écran 2024-10-25 103413](https://github.com/user-attachments/assets/d8c6c62b-3a23-4cdb-9bb0-f013592baaf4)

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
- hourly_rate : tarif horaire

### Subscriber / NonSubscriber
 Les classes Subscriber et NonSubscriber héritent de Car, et les objets sont instanciés en Subsciber ou NonSubscriber selon la présence ou non de la plaque d'immatriculation dans la liste des abonnements. Un non-abonné dispose de la méthode additionnelle subscribe() afin de s'abonner, et l'abonné a un tarif horaire 20% inférieur à celui d'un non-abonné. Il peut également se désabonner et réserver des places.

### Payment
Un objet Payment est caractérisé par son montant, la date et heure à laquelle il est effectué, la plaque d'immatriculation ayant passé la transaction, et l'identifiant de la place correspondante. Elle possède une méthode permettant de la stocker afin de disposer d'un historique.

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
        + enter(Car) void
        + exit() void
        + book(Car) void
        + pay() void
        + update_status() void
    }

    class Car {
        + registration_plate : str
        + hourly_rate : float
    }

    class NonSubscriber {
        + subscribe() void
    }

    class Subscriber {
        + unsubscribe() void
        + book(spot_id) int
    }

    class Payment {
        + amount : float
        + datetime : datetime
        + registration_plate : str
        + spot_id : int
        + upload_status() void
    }

    ParkingLot "1" *-- "0..n" ParkingFloor : constitue
    ParkingFloor "1" *-- "0..n" ParkingRow : constitue
    ParkingRow "1" *-- "0..n" ParkingSpot : constitue
    ParkingSpot "1" --> "1" Car : est occupée par
    Car <|-- NonSubscriber
    Car <|-- Subscriber
    ParkingSpot "1" --> "0..n" Payment : génère / enregistre
```