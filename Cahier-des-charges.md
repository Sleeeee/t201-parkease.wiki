Cahier des charges pour un système de gestion de parking

M. Antoine Stationneur

Date : 17/10/2024

## 1. Présentation du client 

M. Antoine Stationneur est le propriétaire d'un parking à plusieurs étages situé au cœur de la ville de Stationville. Depuis plusieurs années, il gère seul toutes les opérations, de la surveillance des places disponibles à la gestion des paiements, en passant par le suivi des entrées et sorties des véhicules. Suite à des problèmes logistiques, il commence à réaliser que son système pourrait être optimisé, et souhaiterait adopter une solution logicielle pour améliorer la gestion de son parking.

## 2. Présentation du projet

M. Stationneur souhaite mettre en place un système de gestion de parking simple, efficace et localisé, qui fonctionnerait depuis un ordinateur situé dans sa cabine sans besoin d'internet. Ce système devra gérer l’occupation des places, enregistrer les entrées et sorties des véhicules, permettre une gestion fluide des paiements et offrir un suivi des statistiques de fréquentation et des rentrées d'argent.

## 3. Objectifs du projet

L'objectif principal est de faciliter et automatiser la gestion du parking tout en restant totalement autonome. Cette solution apporterait des avantages en termes de simplicité (accès rapide aux ressources), de centralisation (plus besoin de multiples carnets pour les paiements), de stabilité et rigueur (suppression de l'erreur humaine), ainsi que de sécurité pour les utilisateurs du parking.

## 4. Parties prenantes

- Client : M. Antoine Stationneur
- Prestataires : STAS Justin - VANDERMEULEN Arnaud - YANDO FOTSO Nöel Junior
- Utilisateurs : M. Stationneur (gérant) ainsi que ses deux employés

## 5. Fonctionnalités

### Gestion des places :
Priorité : Très haute

Utilisateurs : Gérant / Employés

Le système doit permettre de visualiser en temps réel les places disponibles dans le parking, ainsi que l'état d'occupation à chaque étage pour permettre aux employés de disposer d'un maximum d'informations pour donner leurs directives aux clients.

### Suivi des entrées et sorties :
Priorité : Très haute

Utilisateurs : Employés

Chaque entrée et sortie de véhicule doit être enregistrée, avec une simple saisie manuelle de la plaque d'immatriculation, de façon à connaître à tout moment le nombre de véhicules présents et les identifier, pour une meilleure gestion de l'occupation en temps réel.

### Gestion des paiements :
Priorité : Très haute

Utilisateurs : Employés / Gérant (vérification en fin de journée)

Un module de gestion des paiements permettant aux employés d’enregistrer les transactions liées aux stationnements de manière fiable, et ainsi d'éviter tout désagrément causé par une perte de ticket par exemple, mais également de pouvoir plus aisément visualiser les rentrées d'argent.

### Alertes et notifications : 
Priorité : Très haute

Utilisateurs : Employés / Gérant (en cas de problème)

Le logiciel devrait alerter les responsables lorsque le parking est presque plein, ou si une anomalie se présente (une voiture qui reste trop longtemps par exemple), afin de détecter automatiquement les problèmes au lieu d'imposer des vérifications manuelles régulières.

### Journal d'activité et validation des données : 
Priorité : Haute

Utilisateurs : Gérant / Employés

Il est important de pouvoir visualiser un historique des commandes et l'employé ayant entré chaque commande, ainsi qu'une demande de confirmation à l'entrée de chaque commande, afin d'ajouter un niveau de monitoring et de sécurité pour assurer la validité des données.

### Consultation de l'historique des déplacements :
Priorité : Haute

Utilisateurs : Gérant / Employés

Chaque véhicule doit être identifiable, avec possibilité de récupérer toutes les informations le concernant. Cela permettra de vérifier des erreurs de paiements, ou encore de tracer certains véhicules en cas d'incident remarquable.

### Rapports financiers et de fréquentation :
Priorité : Haute

Utilisateurs : Gérant (analyse) / Employés (consultation)

Des statistiques du nombre de véhicules / de la somme d'argent perçue doivent être générés de manière quotidienne/mensuelle. Cela permettrait entre autre d'approfondir l'aperçu des heures de pointe, des périodes de haute/basse fréquentation, afin de pouvoir adapter au mieux la gestion du parking.

### Sécurité et gestion des abonnés :
Priorité : Moyenne

Utilisateurs : Gérant (gestion des abonnés) / Employés (consultation)

Le parking a un système d'abonnement, qui offre des avantages aux membres qui y souscrivent. Le logiciel doit stocker toutes les informations nécessaires pour pouvoir gérer ces abonnements, et ainsi annuler le fait de devoir consulter un registre, résultant en un gain de temps et de fiabilité.

### Réductions pour abonnés réguliers : 
Priorité : Moyenne

Utilisateurs : Employés

Le logiciel doit automatiquement se charger d'aller vérifier si les plaques encodées possèdent un abonnement, et y appliquer une réduction de 20%. Cette fonctionnalité a une optique de cohérence pour éviter que le programme ne fasse qu'une partie du travail et qu'il reste des manipulations manuelles.

### Réservation de places pour les abonnés :
Priorité : Moyenne

Utilisateurs : Employés

Les employés doivent pouvoir réserver des places pour des abonnés à leur demande. Le fait de centraliser ces données permet d'éviter les erreurs de communication entre les différents acteurs de la gestion du parking.

## 6. Exigences non fonctionnelles

### Simplicité et facilité d'utilisation :

Exigence : Le logiciel doit être conçu de manière ergonomique afin de permettre aux utilisateurs non-habitués aux outils informatiques, à l'utiliser sans problème. Un système de menu et de formulaires simples serait suffisant. une interface simpliste faciliterait l'organisation du parking lorsque celui ci est très fréquenté.

### Interface réactive : 

Exigence : Le logiciel doit être rapide et réactif. Chaque fonctionnalité, comme un enregistrement ou un calcul de payement doit être quasi instantané car le staff du parking ne peut pas se permettre de perdre du temps avec le logiciel surtout quand des clients attendent.

### Robustesse et fiabilité : 

Exigence : Le logiciel doit être stable et de grande fiabilité pour qu'aucune perte de données ne se produise que ce soit en cas de panne ou d'erreur humaine. Sans logiciel de support, la gestion du parking finirait à l'arrêt et ce serait inacceptable.

###  Fonctionnement hors-ligne : 

Exigence : Le logiciel doit pouvoir fonctionner complètement sans connexion internet, et toutes les données doivent être stockées localement.
Aucun accès internet n'est disponible dans le lieu de déploiement et le gérant ne veut pas dépendre d'un service en ligne pour garantir la gestion du parking.

### Sécurité des données : 

Exigence : Les données (entrées/sorties, paiements, abonnés) doivent être protégées pour éviter toute perte ou utilisation malveillante. L'utilisateur doit pouvoir sauvegarder les données.

### Maintenance et support technique : 

Exigence : 

### Sécurité : 
la protection des données des utilisateurs du parking est essentielle. Les informations liées aux véhicules (plaque d'immatriculation, temps de stationnement, paiement) doivent être sécurisées.
### Ergonomie :
l'interface utilisateur doit être simple à prendre en main, avec un design épuré et facile d'accès pour M. Stationneur qui n'est pas très à l'aise avec les outils informatiques avancés.


## 7. Contraintes

### Un seul ordinateur

Le logiciel doit être effectif avec une et une seule machine. Cela simplifie les questions de gestion étant donné que tout serait centralisé sur l'unique ordinateur de l'entreprise. Tout autre matériel (imprimantes, caméras, ...) n'est pas pertinent dans le cadre de cette solution.

### Complètement hors ligne

En absence de connexion Internet dans la cabine du parking, il est donc nécessaire que le programme fonctionne entièrement en offline.

Cela inclut de ce fait un stockage local de toutes les données utiles au bon fonctionnement de l'application.

### Enregistrements manuels

Chaque entrée ou sortie devra être effectuée manuellement par un employé. L'entreprise est habituée à cette solution manuelle simple et sans panne.

### Simplicité

La prise en main doit être rapide, de manière à être rapidement intégré au rythme de travail des employés qui ne sont pas formés à l'informatique complexe.

## 8. Budget

Le budget est compris entre 15.000 et 20.000€ pour l'intégralité du projet, ce qui comprend le développement, la formation et la maintenance initiale. A raison de 100€/h TVAC, cela équivaut à 150-200 heures de travail.

## 9. Planification

Le projet sera géré en étroite collaboration avec M. Stationneur, avec des phases de validation à chaque étape clé du développement. Des livrables seront fournis toutes les deux semaines, avec des tests sur place pour vérifier la conformité du système avec les besoins réels du parking.

## 10. Minimum Viable Product

La première version du produit permettra simplement de suivre en temps réel l'occupation des places et d'enregistrer les entrées et sorties des véhicules. Ce Minimum Viable Product (MVP) permettra déjà à M. Stationneur de simplifier la gestion quotidienne de son parking.

***
Version actualisée du chatbot d'Antoine : https://chatgpt.com/share/670fd334-b824-8003-be09-198b6667f278