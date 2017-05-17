# Compte-Rendu d’entretien client
Date : Lundi 15 Mai 2017 à 11h00

## Objectif de l’application
La société Akyos souhaite développer une application web destinée à la gestion des copropriétés par les Syndicats de copropriétés.
Cette application est destinée aux Syndic qui sont dans l'obligation d'informer le conseil du syndic ainsi que les copropriétaires, des décisions, événements, travaux pris sur la gestion de leurs Résidences. Il s'agit d'une application de gestion de document de différents types et différents niveaux de confidentialité.

## Généralités
Le nom de domaine n’est pas défini à l’heure actuelle.    
Le nom souhaité, à savoir _macopro.fr_ n’est actuellement plus disponible.    
Il existe des applications similaires actuellement disponibles sur internet, telle que la solution proposée par www.seiitra.com.     
Le but est de vendre cette application aux entreprises qui proposent des services de syndicats de propriétés, ou à des copropriétaires qui forment leur propre syndicat.


## Fonctionnalités Front-Office
Le site en front-office servira de vitrine à l’application. Il permettra de mettre en évidence le fonctionnement et les avantages de celle-ci, et sera donc constitué uniquement de cinq sections :        
  → Section ‘Accueil’ intégrant les liens vers les différentes sections et le système de connexion à l’application ;     
  → Section ‘Fonctionnement’ intégrant les principales fonctionnalités et leurs avantages ;      
  → Section ‘Démo’ intégrant une vidéo de démonstration de l’utilisation de la plateforme ;       
  → Section ‘Tarifs’ intégrant les différents modes d’abonnement à l’application ;       
  → Section ‘Contact’ intégrant les coordonnées de la société ainsi qu’un formulaire de contact.       

Le wireframe présenté correspondant à ces prescriptions servira donc de support visuel pour l’élaboration de la maquette à présenter au prochain entretien.

## Fonctionnalités Back-Office
### Gestion des utilisateurs
Les types d’utilisateurs à prendre en compte, par ordre hiérarchique, sont : 
+ Super-administrateur (AKYOS) :
  - Il détient les droits de création des comptes Syndic.
  - Il gère les abonnements des comptes Syndic.
+ Syndic : 
  - Il détient les droits de création des copropriétés, des lots, et des comptes propriétaires.
  - Il peut ajouter de nouveaux documents et les diffuser. 
+ Copropriétaire / Membre du Conseil Syndical :
  - Il peut ajouter et modifier ses informations.
  - Il peut consulter les documents qui sont lui sont adressés.  
Le membre du Conseil Syndical a un statut particulier par rapport à un copropriétaire normal.

### Gestion des documents
Les documents seront classifiés par catégories et par niveau de confidentialité.
Ils pourront être diffusés          
	- soit à toutes les copropriétés gérées par le syndicat,        
	- soit à une ou plusieurs copropriétés, au choix du syndicat,       
	- soit à tous les copropriétaires d’une copropriété,       
	- soit à un ou plusieurs copropriétaires, au choix du syndicat.        

Les documents qui seront chargés sur la plateforme seront au format .pdf, .doc, .xls.     
Les documents de type .pdf seront directement consultables sur l’application, tandis que les autres seront uniquement téléchargeables.

### Communication interne
Afin de communiquer des informations rapidement, un annuaire des copropriétaires sera disponible pour les comptes Syndic.      
Ceux-ci pourront soit envoyer un message à partir des informations saisies par le copropriétaire dans son profil (email).     

Une fiche récapitulative du syndicat pourra être générée depuis son profil afin de la diffuser hors du cadre de l’application.      
Cette fiche regroupera l’ensemble des informations du syndicat, ainsi que la liste des copropriétés qu’il gère par l’intermédiaire de la plateforme.    

### Moteur de recherche interne
Un moteur de recherche disponible par n’importe quel compte permettra de retrouver facilement un document en particulier.    
Ce moteur de recherche se basera sur le titre du document.    
Il générera une liste de documents qui permettront d'accéder directement à ceux-ci.    
Les résultats seront filtrés selon le niveau de confidentialité auquel l’utilisateur est affecté.     

### Informations relatives aux utilisateurs
Pour chaque type d’utilisateur (hors super-admin), un formulaire de saisie d’informations sera généré à l’inscription. Les champs à saisir différeront en fonction du type d’utilisateur.

_Par exemple : pour les comptes ‘Copropriétaires’, un champ ‘Locataire’ sera disponible en cas de location de la propriétés. Si ce champ est actif, il sera alors possible de saisir les informations pour le locataire._

_Autre exemple : pour les comptes ‘Syndic’, un champ ‘Commentaire interne’, sera modifiable pour ajouter des notes sur un copropriétaire en particulier. Ce champ est alors caché pour les autres types de comptes._

Les différents champs à saisir par type d’utilisateur seront définis pour **le prochain entretien.**

## Prochain entretien
### Date : 
Lundi 22 Mai 2017 à 11h00

### Objectifs :
+ Schématisation de la base de données
+ Propositions des informations à recueillir par type de compte
+ Présentation de la maquette du site front-office

***

## Notre Équipe de développement 
Virginie CAPDEVIELLE  
Stéphane RATSIMBAZAFY LIVA  
Jean-Marie LABESSE  
wcs.coprosyndic@gmail.com  

## Nos Clients
Aubin AMARDEIL  
AKYOS SARL  
aubin.amardeil@akyos.com  