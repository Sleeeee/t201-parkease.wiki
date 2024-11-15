## ParkingController - [source](https://github.com/Sleeeee/t201-parkease/blob/main/src/controllers/parking_controller.py)

### 1. def check_spot_status(spot_id: int) -> tuple:

    Vérifie l'état d'une place de parking spécifique.

    PRE:
        - spot_id doit être un nombre entier supérieur à 0
        - La place avec ce spot_id doit exister dans la base de données

    POST:
        - Renvoie un tuple avec les informations de la place dans cet ordre:
          (spot_id, floor_number, row_number, spot_number, status, registration_plate)
          Exemple: (1, 2, 3, 4, 'occupied', 'AB-123-CD') pour une place occupée
          Exemple: (1, 2, 3, 4, 'free', None) pour une place libre

    RAISES:
        - ValueError: 
            * si spot_id est négatif (exemple: -1)
            * si spot_id est zéro
        - SpotNotFoundException: 
            * si aucune place avec ce spot_id n'existe dans la base
            * Exemple: essayer d'accéder au spot_id 999 alors qu'il n'existe que 100 places
        - DatabaseError:
            * si la connexion à la base échoue
            * si la requête SQL échoue

### 2. def create_new_spot(floor_number: int, row_number: int, spot_number: int) -> str:

    Crée une nouvelle place de parking.

    PRE:
        - floor_number doit être un entier entre 1 et le nombre max d'étages
        - row_number doit être un entier entre 1 et le nombre max de rangées par étage
        - spot_number doit être un entier entre 1 et le nombre max de places par rangée
        - Cette combinaison de numéros ne doit pas déjà exister

    POST:
        - Retourne le message "Spot created successfully with ID: {nouveau_spot_id}"
        - Crée une nouvelle entrée dans la table des places avec:
          * Un nouveau spot_id auto-généré
          * Les numéros d'étage, rangée et place fournis
          * Le statut initial 'free'
          * Aucune plaque d'immatriculation associée (NULL)

    RAISES:
        - ValueError:
            * si floor_number est <= 0 ou > MAX_FLOORS
            * si row_number est <= 0 ou > MAX_ROWS
            * si spot_number est <= 0 ou > MAX_SPOTS_PER_ROW
            Exemple: créer une place (-1, 1, 1) ou (999, 1, 1)
        - SpotAlreadyExistsError:
            * si une place existe déjà avec cette combinaison
            Exemple: essayer de créer la place (1, 1, 1) alors qu'elle existe déjà
        - DatabaseError:
            * si l'insertion en base échoue
            * si la connexion est perdue

### 3. def delete_spot(floor_number: int, row_number: int, spot_number: int) -> str:

    Supprime une place de parking.

    PRE:
        - floor_number doit être un entier entre 1 et le nombre max d'étages
        - row_number doit être un entier entre 1 et le nombre max de rangées
        - spot_number doit être un entier entre 1 et le nombre max de places
        - La place doit exister
        - La place doit être libre (non occupée)

    POST:
        - Retourne le message "Spot deleted successfully"
        - La place est complètement supprimée de la base
        - Tout l'historique lié à cette place est archivé

    RAISES:
        - ValueError:
            * si floor_number est <= 0 ou > MAX_FLOORS
            * si row_number est <= 0 ou > MAX_ROWS
            * si spot_number est <= 0 ou > MAX_SPOTS_PER_ROW
            Exemple: tenter de supprimer la place (0, 1, 1)
        - SpotNotFoundException:
            * si aucune place ne correspond à ces numéros
            Exemple: tenter de supprimer la place (1, 1, 999)
        - SpotOccupiedError:
            * si la place est actuellement occupée par un véhicule
            Exemple: tenter de supprimer une place où une voiture est garée
        - DatabaseError:
            * si la suppression en base échoue
            * si la connexion est perdue

### 4. def reserve_spot(spot_id: int, registration_plate: str) -> None:

    Réserve une place de parking pour un véhicule.

    PRE:
        - spot_id doit être un entier positif existant
        - registration_plate doit être une chaîne au format XX-123-XX ou XX-XXX-123
          (où X = lettre et 1 = chiffre)
        - La place doit être libre
        - Le véhicule ne doit pas déjà occuper une autre place

    POST:
        - La place passe en statut 'occupied'
        - La plaque est associée à la place
        - La date/heure de début d'occupation est enregistrée

    RAISES:
        - ValueError:
            * si spot_id est <= 0
            * si registration_plate est vide ou None
            Exemple: reserve_spot(1, "")
        - SpotNotFoundException:
            * si le spot_id n'existe pas en base
            Exemple: réserver la place 999 inexistante
        - SpotAlreadyOccupiedError:
            * si la place est déjà occupée par un véhicule
            Exemple: tenter de réserver la place 1 déjà occupée
        - InvalidRegistrationPlateError:
            * si la plaque ne respecte pas le format attendu
            Exemple: "ABC123" ou "123-ABC" au lieu de "AB-123-CD"
        - VehicleAlreadyParkedError:
            * si cette plaque est déjà enregistrée sur une autre place
            Exemple: tenter de réserver une 2ème place pour "AB-123-CD"
        - DatabaseError:
            * si la mise à jour en base échoue
            * si la connexion est perdue

### 5. def cancel_reservation(spot_id: int, registration_plate: str) -> None:

    Annule la réservation d'une place de parking.

    PRE:
        - spot_id doit être un entier positif existant
        - registration_plate doit correspondre au format valide
        - La place doit être occupée par le véhicule avec cette plaque

    POST:
        - La place repasse en statut 'free'
        - La plaque est dissociée de la place
        - La durée d'occupation est calculée et enregistrée dans l'historique

    RAISES:
        - ValueError:
            * si spot_id est <= 0
            * si registration_plate est vide ou None
            Exemple: cancel_reservation(1, "")
        - SpotNotFoundException:
            * si le spot_id n'existe pas en base
            Exemple: libérer la place 999 inexistante
        - SpotNotOccupiedError:
            * si la place est déjà libre
            Exemple: tenter de libérer la place 1 qui est déjà libre
        - WrongVehicleError:
            * si la place est occupée par un autre véhicule
            Exemple: tenter de libérer avec "AB-123-CD" alors que "EF-456-GH" occupe la place
        - InvalidRegistrationPlateError:
            * si la plaque ne respecte pas le format attendu
            Exemple: "ABC123" au lieu de "AB-123-CD"
        - DatabaseError:
            * si la mise à jour en base échoue
            * si l'enregistrement de l'historique échoue
            * si la connexion est perdue