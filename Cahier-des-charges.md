Cahier des charges pour un système de gestion de parking

M. Antoine Stationneur

Date : 17/10/2024

## 1. Présentation du client 

M. Antoine Stationneur est le propriétaire d'un parking à plusieurs étages situé au cœur de la ville de Stationville. Depuis plusieurs années, il gère seul toutes les opérations, de la surveillance des places disponibles à la gestion des paiements, en passant par le suivi des entrées et sorties des véhicules. Suite à des problèmes logistiques, il commence à réaliser que son système pourrait être optimisé, et souhaiterait adopter une solution logicielle pour améliorer la gestion de son parking.

## 2. Présentation du projet

M. Stationneur souhaite mettre en place un système de gestion de parking simple, efficace et localisé, qui fonctionnerait depuis un ordinateur situé dans sa cabine sans besoin d'internet. Ce système devra gérer l’occupation des places, enregistrer les entrées et sorties des véhicules, permettre une gestion fluide des paiements et offrir un suivi des statistiques de fréquentation et des rentrées d'argent.

## 3. Objectifs du projet

L'objectif principal est de faciliter et réduire la charge manuelle de la gestion du parking grâce à une solution logicielle, tout en laissant un niveau de contrôle élevé aux utilisateurs. Cette solution apporterait des avantages en termes de simplicité (accès rapide aux ressources), de centralisation (plus besoin de multiples carnets pour les paiements), de stabilité et rigueur (suppression de l'erreur humaine), ainsi que de sécurité pour les utilisateurs du parking.

## 4. Parties prenantes

- Client : M. Antoine Stationneur
- Prestataires : STAS Justin - VANDERMEULEN Arnaud - YANDO FOTSO Nöel Junior (Groupe 2TM1-9)
- Utilisateurs : M. Stationneur (gérant) ainsi que ses deux employés. Ces derniers possèdent des compétences de bureautique de base.

## 5. Fonctionnalités

### Gestion des places :
Priorité : Très haute

Utilisateurs : Gérant / Employés

**En tant que gérant/employé, je veux un aperçu global de l'état actuel du parking afin de pouvoir adapter mes directives aux clients.**

_Le système doit permettre de visualiser en temps réel les places disponibles dans le parking, ainsi que l'état d'occupation à chaque étage_ pour permettre aux employés de disposer d'un maximum d'informations pour donner leurs directives aux clients.
> Le logiciel permet de visualiser le statut des emplacements

### Suivi des entrées et sorties :
Priorité : Très haute

Utilisateurs : Employés

**En tant qu'employé, je veux pouvoir encoder facilement les entrées et sorties afin de garder un aperçu précis et à jour du parking.**

Chaque entrée et sortie de véhicule doit être enregistrée, avec une simple saisie manuelle de la plaque d'immatriculation, de façon à connaître à tout moment le nombre de véhicules présents et les identifier, pour une meilleure gestion de l'occupation en temps réel.
> Enregistrer les entrées et sorties de véhicules avec mise à jour de la base de données

### Gestion des paiements :
Priorité : Très haute

Utilisateurs : Employés / Gérant (vérification en fin de journée)

**En tant qu'employé, je veux savoir de manière exacte le montant à charger lorsqu'une voiture quitte le parking afin de m'éviter des calculs et donc des potentielles erreurs.**

**En tant que gérant, je veux pouvoir consulter les entrées d'argent de la journée afin de faciliter ma gestion des finances.**

Un module de gestion des paiements permettant aux employés d’enregistrer les transactions liées aux stationnements de manière fiable, et ainsi d'éviter tout désagrément causé par une perte de ticket par exemple, mais également de pouvoir plus aisément visualiser les rentrées d'argent. Ce module a pour objectif que, lorsqu'un véhicule souhaite quitter le parking, le temps de séjour et le montant correspondant soient affichés.

Remarque : Le logiciel n'est pas destiné à effectuer les transactions, mais bien à encoder manuellement les paiements une fois effectués et validés par les employés.
> Le système calcule le prix correspondant et conserve un historique des paiements.

### Alertes et notifications : 
Priorité : Très haute

Utilisateurs : Employés

**En tant qu'employé, je veux être notifié lorsqu'un étage est rempli, lorsque le parking est presque rempli, ... afin de faciliter ma prise de décisions.**

Le logiciel doit alerter les responsables lorsque le parking est presque plein. Ces notifications prennent la forme d'une bannière (de couleur variable selon l'importance de l'anomalie) visible sur l'interface, de manière à capter l'attention.
> Chaque entrée ou sortie de voiture mettra à jour une barre de remplissage du parking

### Journal d'activité et validation des données : 
Priorité : Haute

Utilisateurs : Gérant / Employés

**En tant que gérant/employé, je veux disposer de mécanismes de vérification et de gestion d'historique afin de pouvoir minimiser l'impact causé par une potentielle erreur humaine.**

Il est important de pouvoir visualiser un historique des commandes et l'employé ayant entré chaque commande, sous la forme d'un fichier de logs par exemple. De plus, une confirmation est demandé à l'utilisateur lors de chaque enregistrement (entrées/sorties/paiements).
Ces mesures permettent d'ajouter un niveau de monitoring et de sécurité pour assurer la validité des données.
> Le système stocke les logs des évènements (entrées, sorties, paiements)

### Consultation de l'historique des déplacements :
Priorité : Haute

Utilisateurs : Gérant / Employés

**En tant que gérant/employé, je veux pouvoir disposer de manière détaillée d'un historique d'occupation du parking afin d'être capable d'analyser les évènements antérieurs à posteriori.**

Chaque véhicule doit être identifiable, avec possibilité de récupérer toutes les informations le concernant. Cela permettra de vérifier des erreurs de paiements, ou encore de tracer certains véhicules en cas d'incident remarquable.
> Chaque véhicule est unique et caractérisé par sa plaque d'immatriculation

### Rapports financiers et de fréquentation :
Priorité : Haute

Utilisateurs : Gérant

**En tant que gérant, je veux recevoir des rapports statistiques afin d'adapter la gestion du parking à moyen/long terme.**

Des statistiques du nombre de véhicules / de la somme d'argent perçue doivent être générées de manière quotidienne/mensuelle. Cela permettrait entre autre d'approfondir l'aperçu des heures de pointe, des périodes de haute/basse fréquentation, afin de pouvoir adapter au mieux la gestion du parking.
> Le logiciel permet de générer des statistiques à partir des données stockées

### Sécurité et gestion des abonnés :
Priorité : Moyenne

Utilisateurs : Gérant (gestion des abonnés) / Employés (consultation)

**En tant que gérant, je veux pouvoir ajouter et supprimer simplement des abonnés afin d'assurer les avantages abonnés de manière plus fiable.**

**En tant qu'employé, je veux pouvoir consulter une liste des abonnés afin de valider si une personne dispose effectivement des privilèges abonnés.**

Le parking a un système d'abonnement, qui offre des avantages aux membres qui y souscrivent. Le logiciel doit stocker toutes les informations nécessaires pour pouvoir gérer ces abonnements, et ainsi annuler le fait de devoir consulter un registre, résultant en un gain de temps et de fiabilité. Le gérant dispose d'une interface permettant de modifier la liste des abonnés (une personne : une voiture).
> Le gérant peut encoder un véhicule pour lui accorder/ôter le statut d'abonné

### Réductions pour abonnés réguliers : 
Priorité : Moyenne

Utilisateurs : Employés

**En tant qu'employé, je veux que le tarif abonné soit appliqué automatiquement afin de m'éviter des vérifications manuelles et donc de potentielles erreurs.**

Lorsqu'une voiture sort du parking, le logiciel doit automatiquement se charger d'aller vérifier si la plaque encodée possède un abonnement, et appliquer une réduction de 20% si c'est le cas. Cette fonctionnalité a une optique de cohérence pour éviter que le programme ne fasse qu'une partie du travail et qu'il reste des manipulations manuelles.
> Une réduction est automatiquement appliquée si la plaque d'immatriculation correspond à un abonné

### Réservation de places pour les abonnés :
Priorité : Moyenne

Utilisateurs : Employés

**En tant qu'employé, je veux pouvoir réserver manuellement une place pour un abonné et que celle-ci soit correctement indiquée afin d'assurer qu'une place réservée ne puisse pas être occupée par quelqu'un d'autre.**

Les employés doivent pouvoir réserver des places pour des abonnés à leur demande. Les places réservées sont distinguées des places occupées sur l'interface. Le fait de centraliser ces données permet d'éviter les erreurs de communication entre les différents acteurs de la gestion du parking.
> Un employé peut reserver une place pour un client abonné afin qu'elle ne soit pas attribuée à un autre client

## 6. Exigences non fonctionnelles

### Performances sur un seul ordinateur

Le logiciel doit être effectif avec une et une seule machine. Cela simplifie les questions de gestion étant donné que tout serait centralisé sur l'unique ordinateur de l'entreprise. Tout autre matériel (imprimantes, caméras, ...) n'est pas pertinent dans le cadre de cette solution.

L'ordinateur ayant des performances standard, il est nécessaire que le logiciel soit optimisé et ne soit pas trop gourmand en ressources.

###  Fonctionnement hors-ligne : 

Le logiciel doit pouvoir fonctionner complètement sans connexion internet, et toutes les données doivent être stockées localement.
Aucun accès internet n'est disponible dans le lieu de déploiement et le gérant ne veut pas dépendre d'un service en ligne pour garantir la gestion du parking.

### Enregistrements manuels

Chaque entrée ou sortie devra être effectuée manuellement par un employé. L'entreprise est habituée à cette solution manuelle simple et sans panne.

### Ergonomie :

L'ergonomie de la solution est primordiale afin de permettre aux utilisateurs non-habitués aux outils informatiques, à l'utiliser sans problème. Un système de menu et de formulaires simples serait suffisant. Une interface épurée faciliterait l'organisation du parking lorsque celui ci est très fréquenté.

Il est également important de garder en tête que la formation du personnel doit être de courte durée afin de rendre cette solution efficace en peu de temps.

### Interface réactive : 

Le logiciel doit être rapide et réactif. Chaque fonctionnalité, comme un enregistrement ou un calcul de payement doit être quasi instantané car le staff du parking ne peut pas se permettre de perdre du temps avec le logiciel surtout quand des clients attendent.

### Robustesse et fiabilité : 

Le logiciel doit être stable et de grande fiabilité pour qu'aucune perte de données ne se produise que ce soit en cas de panne ou d'erreur humaine. Sans logiciel de support, la gestion du parking finirait à l'arrêt et ce serait inacceptable.

### Sécurité des données : 

Les données (entrées/sorties, paiements, abonnés) doivent être protégées pour éviter toute perte ou utilisation malveillante. L'utilisateur doit pouvoir sauvegarder les données.

### Maintenance et support technique : 

Le logiciel doit être simple à maintenir et ne pas nécessiter d'aide extérieure pour les mises à jour. Un support technique doit être disponible en cas de problème. Cela offrira une indépendance accrue au gestionnaire du parking.

### Evolutivité

Il doit être possible de rajouter des fonctionnalités ou d'adapter le logiciel sur la durée. Il est nécessaire que le programme puisse se développer plutôt que de repartir à zéro au fur et à mesure que le parking du client évolue.

## 7. Contraintes

### Charte graphique
Voici les critères qui régissent les aspects visuels de l'interface
- **Ergonomie primordiale** : tableau de bord centralisé, disposition claire, zones bien définies
- **Simplicité et lisibilité** : fond clair, texte noir, police simple, couleurs vives pour les informations importantes
- **Couleurs selon l'état des places** : vert pour les places libres, rouge pour les places occupées, orange pour les réservations
- **Icones** : simples et intuitives, assez larges pour faciliter l'utilisation
- **Graphiques simples** : pour les statistiques, privilégier les graphiques en bâtonnets plutôt que des visualisations complexes
- **Interactions et animations minimalistes** : garder en tête que l'objectif est d'être rapide et fonctionnel
- **Responsive** : adapté à un écran de PC standard

### Stockage de données
Les données stockées doivent être conformes au RGPD, et doivent donc être sécurisées, consultables et effaçables à la demande du client. Une procédure de backup doit également être implémentée.

### Langage de programmation
M. Stationneur a spécifié qu'il n'avait aucune demande particulière en termes de langages de programmation.

## 8. Budget

Le budget est compris entre 15.000 et 20.000€ pour l'intégralité du projet, ce qui comprend le développement, la formation et la maintenance initiale. A raison de 100€/h TVAC, cela équivaut à 150-200 heures de travail.

## 9. Planification

Voici la temporalité idéale précisée par M. Stationneur :
- Conception (1 mois)
- Développement (2 à 3 mois)
- Test et ajustements (1 mois)
- Maintenance initiale (6 mois)

Ce planning permettra au logiciel de répondre directement aux besoins des utilisateurs.

## 10. Minimum Viable Product

Le MVP du projet de gestion de parking consiste en une interface graphique simple permettant de suivre et gérer l'occupation des emplacements en temps réel. Les places sont représentées sous la forme d'une liste à puces (par exemple, Place 32 : occupée par 1-ABC-234). À chaque entrée ou sortie, un employé encode l'emplacement concerné et la plaque d'immatriculation du véhicule (vide si la place se libère). Le logiciel se charge de mettre à jour une base de données qui conserve un historique complet des entrées, sorties, de la configuration du parking et des paiements. Il est possible de consulter l'historique des déplacements sous forme de liste à puce (par exemple, Place 32 - 1-ABC-234 - heure d'arrivée : 12:00 - heure de départ : 22:00)

Lors des sorties, le logiciel calcule automatiquement les frais de stationnement en fonction de la durée (stockée sous forme de relation entre l'emplacement et l'heure d'arrivée du véhicule). L'employé a alors la responsabilité de procéder manuellement au paiement et de confirmer la transaction directement sur l'interface. Il est possible de visualiser les paiements effectués sous forme d'une liste à puces (par exemple, 1-ABC-234 a payé 12.00€).

Une barre de remplissage indique visuellement l'état d'occupation du parking, permettant de voir rapidement le nombre de places disponibles.

Les abonnements, considérés comme une fonctionnalité de priorité moyenne, ne sont pas encore implémentés et seront pris en charge dans l'itération suivante.

L'interface primitive du MVP est conçue pour être simpliste et intuitive, offrant une gestion efficace du parking avec une visibilité en temps réel sur les événements et l'occupation.

***
## Remarques du client
Voici une transcription des retours de notre client : 
- Besoin de plus de détail sur le MVP. **DONE : description plus exhaustive ne prêtant pas à interprétation**
- Exprimer les fonctionnalités selon les objectifs SMART. **DONE : chaque fonctionnalité dispose d'un récapitulatif SMART**

## URL de la conversation avec le client
Version actualisée du chatbot d'Antoine : https://chatgpt.com/share/670fd334-b824-8003-be09-198b6667f278