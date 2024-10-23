# 1. Introduction
## 1.1 Objet
L'objet de ce document des Spécification des Exigences Logicielles (SEL) est de présenter et définir les exigences fonctionnelles et non-fonctionnelles pour le développement de la solution PADIVAR. Les destinataires attendus du document est l'équipe responsable du développement et de l'implémentation de ce logiciel.

## 1.2 Portée
Le logiciel PADIVAR est sensé permettre, en se connectant par une interface physique avec une voiture, d'afficher toutes les informations disponibles par le protocole OBD afin de diagnostiquer une voiture.
Il sera conçu pour gérer tous les aspects du programme tels que :
- Se connecter à la voiture et assister l'utilisateur lors de la connexion
- Afficher un aperçu de l'état de la voiture
- Afficher des données avancées sur la voiture

Le logiciel pourra enregistrer les données les données récupérées de la voiture et les exporter.
L'application PADIVAR sera implémenté en tant que [application téléchargeable/application web], libre et open-source, téléchargeable par tout utilisateur possédant un ordinateur récent ou semi-récent.

Il pourra être utilisé par toute personne possédant un outil permettant de connecter son ordinateur à une voiture par son port OBD, ou ayant accès à un export de l'application.

## 1.3 Définitions, acronymes et abbreviations
OBD (On-Board Diagnostics, littéralement Diagnostic A Bord) : Un système d'auto-diagnostic d'une voiture, accessible de manière externe par une prise du même nom.

## 1.4 Réferences

## 1.5 Structure du document
Le document SEL est organisé avec les sections principales suivantes :
- 1. Introduction
- 2. Description générale
- 3. Exigences fonctionnelles
- 4. Exigences non-fonctionnelles

L'introduction donne un aperçu du Logiciel et du but du document. La Description générale

# 2. Description générale
## 2.1 Environnement
L'application PADIVAR est une application compatible avec plusieurs OS : Windows, MacOS et Linux. Elle sera programmée en Java et utilisera une base de données XXXX pour stocker et récupérer les informations récupérées du port OBD. PADVIAR sera utilisé en conjonction avec un outil OBD (comme mentionné par la fonctionnalité F001 ci-dessous), ou un export issu de l'application. PADIVAR doit donner une interface pour les utilisateurs afin de voir les informations d'une voiture récupérées par OBD, et proposer des visualisations et explications de ces données.

## 2.2 Fonctionnalités du produit
| ID Fonctionnalité | Fonctionnalité | Description |
| --- | --- | --- |
| F001 | Sélection de l'interface de connexion | Le système permettra à l'utilisateur de choisir manuellement l'interface de connexion : USB, WIFI, Bluetooth, RJ45 ou Port Série (DB9).Une fois l'interface sélectionnée, le système effectuera une détection des périphériques disponibles pour cette connexion  |
| F002 | Connexion à l'outils OBD | Le système permettra à l'utilisateur de se connecter au véhicule via le port OBD avec le matériel choisi. Les types de matériels compatibles incluent : RawCan, ELM327, DS150 (Delphi), et WOW (Wurth Online World)  |
| F003 | Informations courantes | Le système permettra à l'utilisateur de visualiser les informations permises par le Mode 1  |
| F004 | Affichage des anomalies | Le système permettra, une fois connecté à la voiture, d'afficher les anomalies présentes de la voiture |
| F005 | Compatibilité OBD |Le système permettra à l'utilisateur de savoir quelle version du protocole OBD le véhicule utilise ET il lui permettra de sélectionner manuellement la version qu'il souhaite utiliser.  |
| F006 | Journal des défaillances | Le système permettra à l'utilisateur de consulter l'état du véhicule à un instant donné comme prévu par le Mode 2 |
| F007 | Liste des défaillances | Le système permettra à l'utilisateur de lister la liste des codes défauts enregistrés, comme prévu par le Mode 3 |
| F008 | Effacer les erreurs | Le système permettra à l'utilisateur d'effacer les codes d'erreurs et d'éteindre les voyants, comme prévu par le Mode 4 |
| F009 | Autodiagnostics sur les sondes à oxygène | Le système permettra à l'utilisateur de consulter les résultats de tests sur les sondes à oxygène, comme prévu par le Mode 5 |
| F010 | Données de diagnostic occasionnel | Le système permettra à l'utilisateur de consulter les données de diagnostic des système dits occasionnels, comme prévu par le Mode 6 |
| F011 | Liste des défaillances non confirmées | Le système permettra à l'utilisateur de consulter la liste des codes défauts enregistrés non-confirmés, comme prévu par le Mode 7 |
| F012 | Informations constructeur | Le système permettra à l'utilisateur de visualiser les informations concernant le véhicule tel que le numéro de série et les valeurs de calibration de base accessible par le Mode 9. |
| F013 | Défauts permanents | Le système permettra à l'utilisateur de consulter l'historique de ses erreurs avec le Mode 10. |
| F014 | Connectivité | Le système permettra à l'utilisateur de mettre ses données de diagnostique en ligne ET d'y accéder ultérieurement. |
| F015 | Visualisation des données | Le système permettra à l'utilisateur de visualiser d'un seul coup d'œil toutes les informations récoltées par le interrogations OBD. |
| F016 | Autodiagnostique systèmes divers | Le système permettra à l'utilisateur de consulter l'historique de diagnostique des systèmes auxilliaires prévus par le Mode 8 |


## 2.3 Caractéristiques des utilisateurs
PADVIAR sera utilisé par des garagistes indépendants ou solidaires ne pouvant pas se permettre un outil OBD onéreux, qui connaissent plus ou moins les caractéristiques d'une voiture et les moyens de la réparer. Il sera utilisé aussi par des particuliers souhaitant faire leur propre réparations ou diagnostics avec une expérience de base des voitures.

## 2.4 Contraintes

## 2.5 Hypothèses et dépendances

## 2.6 Le reste

# 3. Exigences Fonctionelles
| ID | FR001 |
| --- | --- |
| Demande | Le système permettra à l'utilisateur de connecter le logiciel à son outil OBD, lui-même branché à une voiture avec le contact mis, par Bluetooth OU Wi-Fi OU port série |
| Explication | Une fois le logiciel lancé, l'utilisateur pourra initier une nouvelle connection grâce a un bouton. Celui-ci ouvrira une fenêtre demandant le mode de connection (Bluetooth, Wi-Fi ou port série) et permettant de chercher des appareils OBD correspondant au mode de connection. Une fois l'appareil sélectionné, l'application se connectera sans intervention de l'utilisateur. En cas d'échec de connexion, l'application ré-affiche la fenêtre de connexion avec les derniers paramètres renseignés de l'utilisateur, permettant leur connexion. |
| Méthode de vérification | Une connexion à une appareil OBD correctement connecté sur une voiture avec le contact mis doit réussir. |
| Priorité [1-5] | 1 |
| Source/Origine | F001 |

## 3.1 Dynamique de réalisation des requêtes

# 4. Exigences Non Fonctionnelles

# 5. Captures d'écran