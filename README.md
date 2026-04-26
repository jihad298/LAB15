
# StudentHub — Android SQLite App

## Description

StudentHub est une application Android simple réalisée dans le cadre du module de programmation mobile. Elle permet de gérer des étudiants via une base de données locale SQLite avec des opérations CRUD de base.

## Objectifs

* Manipuler SQLite sur Android
* Implémenter les opérations : ajout, recherche, suppression
* Structurer une app avec des couches (Model / Service / UI)
* Relier la base de données à l’interface utilisateur

## Architecture

L’application est organisée en 3 niveaux :

* **UI (MainActivity)** : interaction avec l’utilisateur
* **Service** : logique métier
* **Database Helper** : gestion SQLite

## Fonctionnalités

* Ajouter un étudiant
* Rechercher par ID
* Supprimer un étudiant
* Affichage dynamique des résultats

## Technologies

* Java
* Android SDK
* SQLite
* XML

## Structure

* **Model** : classe étudiant
* **Database** : création et gestion de la table
* **Service** : opérations CRUD
* **UI** : interface + événements

## Conclusion

Ce projet montre comment créer une application Android simple avec stockage local et architecture organisée, idéale comme base pour des projets plus avancés.
