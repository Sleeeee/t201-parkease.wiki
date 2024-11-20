Cette implémentation de MVP a été mise en ligne le 08/11/2024. Le commit correspondant est [122ff54](https://github.com/Sleeeee/t201-parkease/tree/122ff54dee823487a88ccabdf626c07f0213ed1c)

## Description
Le programme se présente sous la forme d'une interface graphique rudimentaire permettant les fonctionnalités de base nécessaires à la gestion du parking : 
- Entrées et sorties de véhicules avec calcul automatique des charges
- Ajout et suppression de places (modulation de l'espace, potentiel de scaling)
- Consultation simplifiée des paiements et de l'historique de passage

Pour poser des bases solides, nous avons mis l'accent sur la structure des fichiers. Cette dernière peut sembler intimidante pour une première version du projet, mais la décision se justifie par la volonté du client de développer davantage d'itérations. Le projet, implémenté intégralement en Python emploie la librairie [tkinter](https://docs.python.org/3/library/tkinter.html#module-tkinter) pour l'interface graphique, et [SQLite](https://docs.python.org/3/library/sqlite3.html) pour une gestion des données structurée et puissante, tout en conservant sa simplicité et son fonctionnement hors ligne.

Des mécanismes de gestion d'erreur ont été implémentés. Ils permettent de limiter l'erreur humaine en effectuant les vérifications suivantes : 
- Lorsqu'une voiture rentre, le logiciel s'assure que l'emplacement existe et qu'il est libre
- Lorsqu'une voiture sort, le logiciel s'assure que l'emplacement existe et qu'il est actuellement occupé par la voiture qui souhaite en sortir
- Lorsqu'on créée un emplacement, le logiciel s'assure qu'il n'existe pas encore
- Lorsqu'on supprime un emplacement, le logiciel s'assure qu'il existe

## Mode d'emploi
Cette version manque le fichier `requirements.txt`. Il sera donc nécessaire d'installer les librairies [tkinter](https://docs.python.org/3/library/tkinter.html#module-tkinter) et [SQLite](https://docs.python.org/3/library/sqlite3.html) pour Python. Le programme a été testé et validé sur Windows et Linux.

### Navigation
La colonne présente sur la gauche de l'interface fait office de barre de navigation. Les onglets fonctionnels pour cette itération sont : la gestion du parking, des paiements et des statistiques. En cliquant sur chacun des titres, on obtient la visualisation demandée dans la zone de travail en bas à droite.

### Gestion du parking
Cet onglet permet une vue globale des emplacements sous forme d'arborescence. Deux formulaires permettent de manipuler l'occupation et la structure du parking : 
- Entrée / sortie de véhicules en indiquant la localisation de l'emplacement et la plaque d'immatriculation du véhicule
- Ajout / suppression d'emplacements en indiquant la localisation souhaitée

NB : des messages d'erreur s'affichent dans le terminal lors de l'envoi de formulaires non valides

### Gestion des paiements et des statistiques
Ces vues affichent respectivement l'ensemble des paiements effectués ou l'historique des passages sous forme de listes à puces. Aucun tri ou manipulation n'est encore implémenté.

### Présentation vidéo
La vidéo ci-dessous démontre et détaille l'utilisation du logiciel.
