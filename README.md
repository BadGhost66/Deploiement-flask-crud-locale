# Déploiement d'une application Flask + MySQL
## Ubuntu Server — Lab de déploiement

## 1. Présentation

Ce projet porte sur le déploiement d'une application
Web de gestion d'utilisateurs développée avec Flask
et MySQL sur une machine virtuelle Ubuntu Server.

Il a pour objectif de mettre en pratique les bases
du déploiement d'applications Web sous Linux,
de la configuration d'une base de données et
de la validation du fonctionnement d'un service.

## 2. Objectifs pédagogiques

- Déployer une application Python sous Linux.
- Installer et configurer les dépendances.
- Configurer une base de données MySQL.
- Établir la connexion entre Flask et MySQL.
- Configurer le chiffrement avec TLS la communication Web
- Tester les fonctionnalités de l'application.
- Documenter une procédure de déploiement.

## 3. Technologies et ressources utilisées

- Ubuntu Server
- Python
- Flask
- MySQL
- HTML
- TLSS
- Virtualisation

## 4. Architecture

L'application Flask traite les requêtes Web
et communique avec MySQL pour gérer les données.

Voir [la documentation de l'architecture](architecture.md).

## 5. Fonctionnalités

- Affichage des utilisateurs
- Ajout d'utilisateurs
- Modification des informations
- Suppression d'utilisateurs

## 6. Documentation

- [Architecture](architecture.md)
- [Procédure de déploiement](deploiement.md)
- [Tests et validation](test_validation.md)
- [Problèmes rencontrés](difficulte.md)


## 9. Limites et améliorations

l'application provient de github et a été eproduite localement pour 
servir de support au déploiement, ce laboratoire est réalisé dans un **environnement local et pédagogique**. 
Plusieurs aspects d'un déploiement en production ont été volontairement 
simplifiés ou laissés de côté

Les prochaines évolutions pourront porter sur
la sécurisation du déploiement, l'utilisation
d'un serveur WSGI de production et la migration
de l'architecture vers AWS.

## 10. Auteur

Projet personnel d'apprentissage du déploiement
d'applications.