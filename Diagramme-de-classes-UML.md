## Diagramme

![Capture d’écran 2024-10-25 103413](https://github.com/user-attachments/assets/d8c6c62b-3a23-4cdb-9bb0-f013592baaf4)

## Explication

Le logiciel de gestion de parking implémente une série de classes pour ajouter un niveau d'abstraction et simplifier la logique.
Lors de l'initialisation du programme, un objet ParkingLot est créé. C'est cet objet qui contiendra l'intégralité des places de parking de manière structurée. Il possède une variable d'instance floors, qui est un dictionnaire reliant des int (le numéro d'étage : 0, 3, -2, ...) à des objets ParkingFloor. Le ParkingFloor à son tour possède un attribut rows, un dictionnaire mappant un int à des ParkingRow, qui eux-même possèdent un attribut spots contenant l'ensemble des objets ParkingSpot, toujours sous forme de dictionnaire.

Chaque classe composant cette structure de parking dispose d'un numéro permettant de l'identifier, et également de méthodes add_spot() et remove_spot(), permettant par le biais du dictionnaire passé en argument, de créer un ParkingSpot à l'emplacement indiqué. Cela permettra de créer l'objet ParkingLot dynamiquement en fonction des données stockées sur disque, mais également de moduler le parking virtuel selon l'évolution du parking réel.
Ces méthodes permettent également, par le biais d'ajouter un emplacement à un étage non existant par exemple, de créer l'étage, la rangée spécifiée, et y insérer la place de parking.

Les objets ParkingSpot poossèdent plusieurs attributs : un id, unique dans l'intégralité du parking, un numéro d'ordre dans leur rangée, un statut (qui définit si la place est libre/occupée/réservée). Si elles sont réservées ou occupées, un objet Car est placé dans la variable d'instance linked_car.
Les méthodes appliquées sur un ParkingSpot sont l'entrée, la sortie et la réservation d'une voiture, qui permettent les va-et-vient sur l'emplacement, le paiement qui sera effectué à la sortie, et la mise à jour de l'état au niveau de l'interface et du stockage.
Lorsqu'une voiture se gare sur l'emplacement, la date et l'heure sont relevées et stockées. Lorsque cette voiture libère la place, l'instant d'entrée est réupéré afin de permettre le calcul du prix, et de stocker la transaction par l'utilisation d'un objet Payment.

La classe Car dispose d'une plaque d'immatriculation et d'un tarif horaire. Les classes Subscriber et NonSubscriber héritent de Car. Un non-abonné dispose de la méthode additionnelle subscribe() afin de s'abonner, et l'abonné peut se désabonner et réserver une place.

Un objet Payment est caractérisé par son montant, la date et heure à laquelle il est effectué, et la plaque d'immatriculation ayant passé la transaction. Elle possède une méthode permettant de l'encoder dans la base de données.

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