Cet incrément reprend l'ensemble des fonctionnalités implémentées lors du sprint de la semaine du 25/11/2024 a été mis en ligne le ?.
## User Stories et fonctionnalités
## Acquis d'apprentissage visés
### PY1.2-OO - Orienté objet
Le fichier [models.py](https://github.com/Sleeeee/t201-parkease/blob/main/src/models.py) reprend les classes permettant de modéliser un parking. Cette implémentation démontre une bonne utilisation des principes du paradigme orienté objet.

### PY1.3-clean-code - Respect de la PEP8
Chaque participant du projet utilise l'IDE PyCharm qui dispose d'un linter et d'autres fonctionnalités permettant de respecter au maximum la PEP8. Nous prenons également soin d'écrire un code propre, en tentant d'optimiser la lisibilité, l'efficacité du programme en termes de performances, mais également faciliter la maintenance.

### PY1.7-GUI - Interface graphique
L'utilisateur dispose d'une interface graphique pour effectuer l'intégralité des interactions avec le programme. Cette dernière utilise la librairie `tkinter`, et le code relatif peut être trouvé dans le répertoire [interface/](https://github.com/Sleeeee/t201-parkease/tree/main/src/interface).

Cette dernière est rudimentaire mais ergonomique, et correspond entièrement aux [demandes du client](https://github.com/Sleeeee/t201-parkease/wiki/Cahier-des-charges), par exemple en termes de simplicité d'utilisation et de charte graphique

### PROJ2-team - Implication collective
### PROJ3-git - Utilisation de Git pour le contrôle de versions
### IMPLEM1-OO - Implémentation en adéquation avec les spécifications
### IMPLEM2-excep - Lancement et gestion d'exceptions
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
### AGILE-2 - User Stories
### AGILE-4 - Intégration des remarques du client
### INTEG-2 - Base de données