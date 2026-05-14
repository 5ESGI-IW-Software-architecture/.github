# EcoEats - Plateforme de Livraison 
> Projet de Clean Code & Clean Architecture - 5ESGI IW (2026)

##  Objectif du Projet:
L'enjeu principal est de réaliser: 
- **Clean Architecture**: Séparation stricte en 4 couches (Domain, Application, Interface, Infrastructure) avec une règle de dépendance inviolable
- **Indépendance technologique**:   Le cœur métier ne dépend d'aucun framework ni d'aucun type d'infrastructure. Pour le prouver:
	- 2 adaptateurs BDD : PostgreSQL (TypeORM) et MongoDB (Mongoose)
	-  frameworks HTTP : Express et Fastify
	- Le changement d'un adaptateur à l'autre se fait sans toucher au domaine et sans impacter le comportement de l'application 
- **Clean Code**:  Principes SOLID, nommage explicite, fonctions courtes à responsabilité unique, gestion d'erreurs typées (pattern Result)

## Repositories:
 
| Repository | Description |
|---|---|
| [**ecoeats-backend**](https://github.com/clean_architecture-5ESGI/ecoeats-backend) | backend,  Clean Architecture, CQRS, double adaptateur BDD, double framework HTTP 
| [**ecoeats-frontend**](https://github.com/clean_architecture-5ESGI/ecoeats-frontend) | Interface web  Clients & Restaurateurs (Angular) | 
| [**ecoeats-mobile**](https://github.com/clean_architecture-5ESGI/ecoeats-frontend-react-native) | Application mobile  Livreurs uniquement (React native)

## Fonctionnalités Implémentées: 
### Client
- [x] Parcourir les menus des restaurants disponibles
- [x] Constituer un panier (règle : un seul restaurant à la fois, avec gestion du conflit)
- [x] Valider une commande avec calcul du prix total (plats + frais de livraison par distance + frais de service)
- [x] Simulation de paiement
- [x] Génération d'une facture détaillée

### Restaurateur et préparation
- [x] Ajouter, modifier, supprimer des plats (nom, description, prix, allergènes)
- [x] Définir un stock journalier par plat (plat indisponible si stock = 0)
- [x] Réception des commandes en temps réel
- [x] Accepter ou refuser une commande
- [x] Indiquer un temps de préparation estimé
- [x] Passer la commande en statut « Prête pour collecte »

### Livreur
- [x] Se déclarer disponible ou indisponible
- [x] Recevoir des propositions de livraison
- [x] Règle métier : 1 livraison à la fois (2 pour les livreurs « Expert », même restaurant)
- [x] Suivi de livraison (collecte → en cours → livrée)
- [x] Portefeuille virtuel crédité à chaque livraison
- [x] Calcul des revenus : prise en charge + prix/km + pourboire intégral (0% commission plateforme)

### Bonus
- [x] **CQRS**:  Séparation Commands / Queries sur l'ensemble des use cases
- [x] **Multi-Frontend**:  Angular (web) + React Native (mobile livreur)
- [ ] Event Sourcing *(non implémenté)*

--- 
### Note: 
> Chaque repository contient ses propres instructions de lancement détaillées. Voici un aperçu :
> Consultez le README de chaque repository pour les variables d'environnement, la configuration des bases de données et les instructions complètes.

## 👤 Auteur:
Mohammed Mazene ZERGUINE 5IW-ESGI 2026  

