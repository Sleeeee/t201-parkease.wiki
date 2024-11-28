## User Stories
Cet incrément reprend l'ensemble des fonctionnalités implémentées lors du sprint de la semaine du 25/11/2024 a été mis en ligne le `28/11/2024`. Le commit correspondant est le [8f1800b](https://github.com/Sleeeee/t201-parkease/commit/8f1800bbefd1e80feba9b31db1bcc0dcffe9ab78).

Chaque fonctionnalité ajoutée par cette itération a été rédigée du point de vue d'un utilisateur sous forme de User Stories, comme le veulent les pratiques Agile. Pour chacune d'entre elles, les modifications apportées sont spécifiées.

### Abonnements
**En tant que gérant, je veux pouvoir ajouter et supprimer simplement des abonnés afin d'assurer les avantages abonnés de manière plus fiable**

**En tant qu'employé, je veux pouvoir consulter une liste des abonnés afin de valider si une personne dispose effectivement des privilèges abonnés**

- Une table `PremiumCars` a été ajoutée à la base de données lors de son initialisation, et des méthodes permettant une gestion de base sont présentes dans le fichier [controllers/database_controller.py](https://github.com/Sleeeee/t201-parkease/blob/main/src/controllers/database_controller.py)
- Le fichier [controllers/parking_controller.py](https://github.com/Sleeeee/t201-parkease/blob/main/src/controllers/parking_controller.py) dispose des méthodes pour créer des instances des classes `PremiumCar` ou `StandardCar` et d'appliquer le tarif correspondant à la sortie du véhicule.
- Les méthodes de [controllers/premium_cars_controller.py](https://github.com/Sleeeee/t201-parkease/blob/main/src/controllers/premium_cars_controller.py) ont été implémentées pour relier [controllers/database_controller.py](https://github.com/Sleeeee/t201-parkease/blob/main/src/controllers/database_controller.py) et l'interface ainsi qu'effectuer des validations de données.
- [interface/frames.py](https://github.com/Sleeeee/t201-parkease/blob/main/src/interface/frames.py) possède une liste permettant de consulter les membres abonnés, ainsi qu'un formulaire pour ajouter/supprimer des membres de cette liste via les méthodes implémentées dans [controllers/premium_car_controller.py](https://github.com/Sleeeee/t201-parkease/blob/main/src/controllers/premium_cars_controller.py).

NB : Pour l'instant, la fonctionnalité est à sa première itération, et nous avons remarqué qu'une souscription/résiliation d'abonnement peut créer des ambigüités si la manipulation a lieu lorsque la voiture concernée occupe un emplacement

### Synchronisation de l'interface
**En tant que gérant/employé, je veux un aperçu global de l'état actuel du parking afin de pouvoir adapter mes directives aux clients.**

Dans le MVP, l'interface ne s'actualisait pas après avoir effectué une action, et il fallait changer d'onglet avant de revenir sur l'onglet Parking pour observer les modifications. Voici un résumé du processus de l'ajout de cette fonctionnalité : 
- [interface/frames.py](https://github.com/Sleeeee/t201-parkease/blob/main/src/interface/frames.py) : ajout de la réévaluation de l'objet `ParkingLot` à chaque envoi de formulaire
- [controllers/parking_controller.py](https://github.com/Sleeeee/t201-parkease/blob/main/src/controllers/parking_controller.py) : modification du comportement en adéquation avec la classe `ParkingLot`
- [models.py](https://github.com/Sleeeee/t201-parkease/blob/main/src/models.py) : implémentation des méthodes de suppression de spots, permettant de libérer les ensembles qui deviennent vides après suppression (et ne plus les afficher)

### Notifications
**En tant que gérant/employé, je veux disposer de mécanismes de vérification et de gestion d'historique afin de pouvoir minimiser l'impact causé par une potentielle erreur humaine.**

À chaque envoi de formulaire (entrée / sortie / nouvelle place / suppression de place), un message de confirmation s'affiche dans le haut de l'écran. Les erreurs causées par des formulaires interdits sont également affichées à cet endroit, plutôt qu'imprimées dans le terminal (MVP). Voici les modifications correspondantes : 
- [interface/frames.py](https://github.com/Sleeeee/t201-parkease/blob/main/src/interface/frames.py) : modification du comportement des méthodes d'envoi de formulaire
- [controllers/parking_controller.py](https://github.com/Sleeeee/t201-parkease/blob/main/src/controllers/parking_controller.py) : modification des valeurs de retour des méthodes correspondantes, elles retournent désormais un message de confirmation plutôt qu'une chaine vide si l'action s'effectue correctement

### Exécutable
**En tant qu'utilisateur, je veux un programme ergonomique adapté aux personnes peu aisées avec l'informatique afin de minimiser le temps de formation nécessaire pour l'adoption du logiciel**

Nous avons mis en place la création d'un exécutable afin de simplifier le processus d'utilisation du logiciel. Les modifications suivantes ont été mises en place : 
- [setup.py](https://github.com/Sleeeee/t201-parkease/blob/main/setup.py) : Création du fichier employant la librairie `setuptools`
- [main.py](https://github.com/Sleeeee/t201-parkease/blob/main/src/main.py) : Modification du point d'entrée de l'application

### Ajustements graphiques
**En tant qu'utilisateur, je veux une interface simple, ergonomique et lisible afin de maximiser ma productivité en utilisant le logiciel.**

Depuis le MVP qui comportait déjà une interface graphique rudimentaire, nous avons ajouté un logo, ainsi qu'un titre dynamique adapté à l'onglet de la zone de travail. Les fichiers suivant ont été modifiés : 
- [interface/gui.py](https://github.com/Sleeeee/t201-parkease/blob/main/src/interface/gui.py) : modification de la méthode `switch_mainframe()` qui place maintenant le titre sur l'interface
- [interface/frames.py](https://github.com/Sleeeee/t201-parkease/blob/main/src/interface/frames.py) : ajout du logo, modification des boutons pour indiquer le titre demandé à la méthode `switch_mainframe()`

### Clarté du code
**En tant que client, je veux un logiciel propre, clair et performant afin d'optimiser le temps passé devant l'ordinateur et simplifier la maintenance du logiciel**

Certaines modifications mineures ont été effectuées afin de maintenir un code stucturé et lisible : 
- Beaucoup de spécifications ont été ajoutées/modifiées, certaines signatures de méthodes ont été adaptées
- Le mot "subscriber" initialement adopté, a été refactoré au profit du mot "premium". Bien que cette modification était déjà effectuée, il restait encore quelques références au mot "subscriber"

## Acquis d'apprentissage visés
### PY1.2-OO - Orienté objet
Le fichier [models.py](https://github.com/Sleeeee/t201-parkease/blob/main/src/models.py) reprend les classes permettant de modéliser un parking. Cette implémentation démontre une bonne utilisation des principes du paradigme orienté objet.

### PY1.3-clean-code - Respect de la PEP8
Chaque participant du projet utilise l'IDE PyCharm qui dispose d'un linter et d'autres fonctionnalités permettant de respecter au maximum la PEP8. Nous prenons également soin d'écrire un code propre, en tentant d'optimiser la lisibilité, l'efficacité du programme en termes de performances, mais également faciliter la maintenance.

### PY1.7-GUI - Interface graphique
L'utilisateur dispose d'une interface graphique pour effectuer l'intégralité des interactions avec le programme. Cette dernière utilise la librairie `tkinter`, et le code relatif peut être trouvé dans le répertoire [interface/](https://github.com/Sleeeee/t201-parkease/tree/main/src/interface).

Cette dernière est rudimentaire mais ergonomique, et correspond entièrement aux [demandes du client](https://github.com/Sleeeee/t201-parkease/wiki/Cahier-des-charges), par exemple en termes de simplicité d'utilisation et de charte graphique.

### PROJ2-team - Implication collective
Depuis le lancement du projet, chaque membre de l'équipe s'est impliqué dans le projet. Chacun a la possibilité de faire valoir ses idées et d'apporter son expertise technique sur des points spécifiques. Une [analyse réflexive](https://github.com/Sleeeee/t201-parkease/wiki/Analyse-r%C3%A9flexive-sur-le-travail-de-groupe) réalisée antérieurement traite plus amplement les qualités/défauts de notre collaboration ansi que des propositions de pistes d'améliorations.

### PROJ3-git - Utilisation de Git pour le contrôle de versions
Cela peut paraitre évident en lisant cette page wiki, mais l'intégralité du code source est effectivement trackée par le logiciel Git et stockée sur GitHub. Pour une relecture/maintenance facilitée, nous nous assurons de documenter nos commits avec des messages clairs exprimant les modifications effectuées. Notre utilisation de Git est pour l'instant assez simpliste (peu d'utilisation de branches secondaires), mais nous avons l'intention de mettre en place de meilleures pratiques pour les itérations à venir.

### IMPLEM1-OO - Implémentation en adéquation avec les spécifications
Les méthodes antérieurement spécifiées ont été implémentées. Ci-dessous se trouvent quelques exemples d'implémentations dont les spécifications sont disponibles [ici](https://github.com/Sleeeee/t201-parkease/wiki/Sp%C3%A9cifications-des-m%C3%A9thodes-%E2%80%90-Arnaud). L'implémentation se situe dans le fichier [models.py](https://github.com/Sleeeee/t201-parkease/blob/main/src/models.py).
```python
def enter(self, registration_plate: str):
    """
    PRE : registration_plate est une string identifiant la plaque du véhicule qui rentre dans le spot
    POST : Change le statut du spot en "occupé" si le spot était libre et attribue une voiture avec sa plaque au spot.
    RAISES : AssertionError si le spot n'était pas "libre", TypeError si la Registration_plate n'est pas une string.
    """
    assert self.status == "free" # Raises an error if someone is occupying the spot
    if not isinstance(registration_plate, str):
        raise TypeError("The enter() method parameter can only be of type str")
    self.status = "occupied"
    self.linked_car = StandardCar(registration_plate)

def exit(self, registration_plate: str):
    """
    PRE : registration_plate est une string identifiant la plaque du véhicule qui sort du spot
    POST : Change le statut du spot en "libre" si le spot était occupé et désattribue la voiture désignée de ce spot
    RAISES : AssertionError si le spot n'était pas "occupé" et si la plaque entrée dans les paramètres ne correspond pas à la plaque du véhicule sur le spot, TypeError si la Registration_plate n'est pas une string
    """
    assert (self.status == "occupied") and (self.linked_car.registration_plate == registration_plate) # Raises an error if the spot isn't occupied or if the plates don't match
    if not isinstance(registration_plate, str):
        raise TypeError("The enter() method parameter can only be of type str")
    self.status = "free"
    self.linked_car = None
```
Par ailleurs, l'utilisation du paradigme orienté objet peut être justifié par différentes mises en pratiques de concepts théoriques, comme l'héritage de la classe `Car` dans des classes enfants, ou la surcharge de l'opérateur `__str__` dans les modèles (cette méthode appliquée sur `ParkingLot` applique récursivement les méthodes `__str__` des objets contenus dans sa variable d'instance `floors`) : 
```python
class Car:
    def __init__(self, registration_plate):
        self.registration_plate = registration_plate

class StandardCar(Car):
    HOURLY_RATE = 3.00

class PremiumCar(Car):
    HOURLY_RATE = 2.0



class ParkingLot:
    def __str__(self):
        output = [f"Parking {self.lot_number}"]
        for floor in sorted(self.floors):
            output.append(f"    {str(self.floors[floor])}")
        return "\n".join(output)

class ParkingFloor:
    def __str__(self):
        output = [f"Floor {self.floor_number}"]
        for row in sorted(self.rows):
            output.append(f"        {str(self.rows[row])}")
        return "\n".join(output)

class ParkingRow:
    def __str__(self):
        output = [f"Row {self.row_number}"]
        for spot in sorted(self.spots):
            output.append(f"            {str(self.spots[spot])}")
        return "\n".join(output)

class ParkingSpot:
    def __str__(self):
        string = f"Spot {self.spot_number} : {self.status}"
        if self.status != "free":
            string += f" by {self.linked_car.registration_plate}" # Adds the registration plate if the spot is occupied or booked
        return string
```

### IMPLEM2-excep - Lancement et gestion d'exceptions
Le paragraphe précédent met déjà en valeur le lancement de quelques exceptions. Les controllers, [controllers/parking_controller.py](https://github.com/Sleeeee/t201-parkease/blob/main/src/controllers/parking_controller.py) par exemple, démontrent la détection et le traitement de ces exceptions afin de les transmettre à l'interface graphique.
```python
def new_entry(self, floor_number: int, row_number: int, spot_number: int, registration_plate: str) -> str:
    """
    PRE : floor_number, row_number et spot_number sont des entiers désignant la place de parking, registration_plate est la plaque d'immatriculation du véhicule entrant
    POST : Le statut de l'emplacement est occupé, la voiture liée à l'emplacement correspond à la plaque d'immatriculation, et la base de données contient une nouvelle entrée
    RETURNS : Un str contenant un message d'erreur si l'emplacement est déjà occupé où s'il n'existe pas. Un str vide si tout se passe comme prévu
    """
    db = DatabaseController()
    try:
        spot = self.parking_lot.floors[floor_number].rows[row_number].spots[spot_number]
        spot.enter(registration_plate) # Uses ParkingSpot's method to update linked_car and status IF POSSIBLE
        db.new_entry_visitor(spot.id, registration_plate) # Creates an entry inside the database
        return f"[NEW ENTRY] Car {registration_plate} was successfully parked at floor {floor_number} - row {row_number} - spot {spot_number}"
    except AssertionError as e:
        # Error raised by spot.enter()
        return f"[Error] This spot is already occupied : {e}"
    except KeyError as e:
        # Error raised by trying to access a spot that isn't contained inside self.parking_lot
        return f"[Error] This spot does not exit : {e}"
```
Ici, l'`AssertionError` lancée par `ParkingSpot.enter()` et la `KeyError` lancée lorsqu'un dictionnaire ne contient pas la clé demandée, nous permettent de déterminer l'état du parking, et d'en tirer profit en renvoyant une chaine de caractères à l'interface plutôt que d'encaisser l'erreur.

### PY2.1 - Décorateurs
Nos classes utiles à la modélisation d'un parking possèdent toutes un/plusieurs décorateur.s `@property`, retournant un attribut caché, ce qui permet une gestion plus restrictive (~ read-only) des variables d'instance. De plus, dans le cas de la classe `ParkingSpot`, la modification de l'attribut `status` est gérée par un setter, qui permet de s'assurer que la valeur assignée corresponde bien à une chaine de caractères autorisée.
```python
class ParkingSpot:
    ALLOWED_STATUSES = ["free", "occupied", "booked"] 

    def __init__(self, id: int, spot_number: int, status: str = "free", booking_id: int = None):
        self._id = id
        self._spot_number = spot_number
        self.status = status # Forces usage of @status.setter
        self.linked_car = None

    @property
    def id(self):
        return self._id

    @property
    def spot_number(self):
        return self._spot_number

    @property
    def status(self):
        return self._status

    @status.setter
    def status(self, status: str):
        if status not in self.ALLOWED_STATUSES:
            raise ValueError(f"Invalid status '{status}'. Must be one the following : {self.ALLOWED_STATUSES}")
        self._status = status
```
### PY2.3 - Fonctions lambda
L'emploi des fonctions lambda est illustré dans les fonctions onclick assignées aux boutons de la barre de navigation de notre interface, dans le fichier [interface/frames.py](https://github.com/Sleeeee/t201-parkease/blob/main/src/interface/frames.py) : 
```python
class SidebarFrame(ttk.Frame):
    """Frame containing the buttons to switch the current overview"""
    def __init__(self, parent, app):
        super().__init__(parent, style="Default.TFrame")

        ttk.Button(self, text="Manage parkings", style="Default.TButton", command=lambda: app.switch_mainframe(ParkingOverviewFrame, ParkingController, "Parking Management")).pack(pady=(4,0))
        ttk.Button(self, text="Manage payments", style="Default.TButton", command=lambda: app.switch_mainframe(PaymentsOverviewFrame, PaymentsController, "Payments Management")).pack(pady=(4,0))
        ttk.Button(self, text="Manage subscribers", style="Default.TButton", command=lambda: app.switch_mainframe(PremiumCarsOverviewFrame, PremiumCarsController, "Premium Cars Management")).pack(pady=(4,0))
        ttk.Button(self, text="View analytics", style="Default.TButton", command=lambda: app.switch_mainframe(AnalyticsOverviewFrame, AnalyticsController, "Analytics Visualization")).pack(pady=(4,0))
```
Ici, la fonction lambda permet de désigner les paramètres correspondants de la méthode `switch_mainframe()` ([interface/gui.py](https://github.com/Sleeeee/t201-parkease/blob/main/src/interface/gui.py)), ayant pour fonction d'adapter la zone de travail à l'onglet désiré.

### DEVOPS-4 - CI/CD
Afin d'implémenter un workflow DevOps, et plus particulièrement le pipeline CI (Continuous Integration), nous avons tiré profit de GitHub Actions pour exécuter nos tests unitaires à chaque modification de la branche `main`. Les actions à réaliser sont spécifiées dans le fichier [.github/workflows/unittest.yml](https://github.com/Sleeeee/t201-parkease/blob/main/.github/workflows/unittests.yml) : 
```yml
name: Run unit tests

on:
  push:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: 3.12

      - name: Install dependancies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run unit tests
        run: |
          python -m unittest discover -s unit_tests -p "test_*.py"
```
On peut observer ici que le fichier donne des instructions permettant d'initialiser un environnement conteneurisé, d'installer nos dépendances et de lancer tous les scripts du dossier `unit_tests` correspondant à la wildcard `test_*.py` (dans notre cas, tous les scripts).

NB : Les tests unitaires n'ont pas encore été implémentés. Les scripts de test sont bien exécutés, mais les tests effectués sont triviaux et ne représentent pas une bonne validation du code mais plutôt une bonne implémentation de la pipeline (ex: `assertTrue(True)`).

### AGILE-2 - User Stories
Les fonctionnalités implémentées dans cette itération sont bien exprimées sous le format de User Stories. Cela nous permet notamment de nous mettre à la place de l'utilisateur afin de prendre des décisions plus pertinentes en début de sprint.

Les fonctionnalités du [cahier des charges](https://github.com/Sleeeee/t201-parkease/wiki/Cahier-des-charges) ont également été traduites en User Stories.

### AGILE-4 - Intégration des remarques du client
Depuis le début du projet, les retours du client ont été écoutés attentivement et des rectifications ont été appliquées au projet, notamment : 
- Une description plus complète du MVP dans le [cahier des charges](https://github.com/Sleeeee/t201-parkease/wiki/Cahier-des-charges)
- Le refactoring du mot `Subscriber` vers `Premium` pour ne pas apporter de confusion avec le pattern publish-subscribe
- Quelques modifications au niveau du [diagramme de classes UML](https://github.com/Sleeeee/t201-parkease/wiki/Diagramme-de-classes-UML)

Des descriptions plus précises sont disponibles sur les pages wiki correspondantes.

### INTEG-2 - Base de données
Le logiciel interagit avec une base de données `SQLite` nous permettant une approche de gestion du parking plus efficace et structurée. Cette implémentation trouve sa justification dans la volonté du client de disposer d'un programme rapide et disposant d'un potentiel d'adaptation à grande échelle. Le code faisant appel à la base de données est situé exclusivement dans le fichier [controllers/database_controller.py](https://github.com/Sleeeee/t201-parkease/blob/main/src/controllers/database_controller.py).

La base de données est structurée de manière simple et comporte peu de tables. En voici les caractéristiques : 
- ParkingSpots
    * id INTEGER PRIMARY KEY
    * spot_number INTEGER NOT NULL
    * row_number INTEGER NOT NULL
    * floor_number INTEGER NOT NULL
- ParkingUsage
    * id INTEGER PRIMARY KEY
    * spot_id INTEGER NOT NULL
    * registration_plate VARCHAR(10) NOT NULL
    * entry_time TIMESTAMP
    * exit_time TIMESTAMP
    * FOREIGN KEY(spot_id) REFERENCES ParkingSpots(id)
- Payments
    * usage_id INTEGER PRIMARY KEY
    * registration_plate VARCHAR(10) NOT NULL
    * amount DECIMAL(5, 2) NOT NULL
    * FOREIGN KEY(usage_id) REFERENCES ParkingUsage(id)
- PremiumCars
    * premium_id INTEGER PRIMARY KEY
    * registration_plate VARCHAR(20) UNIQUE

### PROD-1 - Déploiement / PROD-2 - Génération d'un exécutable
L'utilisation de la librairie `setuptools` dans le fichier [setup.py](https://github.com/Sleeeee/t201-parkease/blob/main/setup.py) permet de déployer l'application en production et de disposer d'un exécutable. Le code contenu dans ce script définit le point d'entrée, c'est-à-dire la fonction appelée lors du lancement de l'exécutable : `"park-ease = main:main"`. Cela spécifie que lorsque l'on entre la commande `park-ease`, elle exécute la fonction `main()` du script `main.py`.

Dans le répertoire local, il suffit d'activer le venv (dans notre cas, car le développement de l'application est toujours en cours), et d'exécuter la commande `pip install .`. L'option `-e` peut nous être utile, car elle permet de recompiler l'exécutable lors d'une modification du code source. Dorénavant, l'exécution du programme passera exclusivement par la commande `park-ease`.