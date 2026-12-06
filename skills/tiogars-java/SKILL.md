---
name: tiogars-java
version: 1.0.0
description: Java skills for the tiogars collection
---

# tiogars-java Skill

This skill provides Java-related capabilities for the tiogars collection.

## Style

Check style in the project before building a java project.

## Sécurité

Alerter si une donnée utilisateur n'est pas isolé à l'utilisateur.
Vérifier que les données sensibles sont correctement protégées et que les accès sont correctement restreints.
S'assurer que les mots de passe et autres informations sensibles sont stockés de manière sécurisée (par exemple, hachage et salage des mots de passe).
Vérifier que les communications entre le client et le serveur sont sécurisées (par exemple, utilisation de HTTPS).
S'assurer que les bibliothèques et dépendances utilisées sont à jour et ne contiennent pas de vulnérabilités connues.

## Structure

Les projets Java doivent être structuré pour être lisible lorsqu'on prend connaisssance du code.

Pour cela, il faut organiser les dossiers par domaines de données afin de faciliter la compréhension et la maintenance du code.

Utiliser les bonnes pratiques de structure en utilisant de préférence "Spring Modulith" pour organiser les modules et les domaines de manière claire et maintenable.

## Dépendances

Voici quelques dépendances à utiliser de préférence en fonction des cas d'utilisation rencontrés :

- Spring Boot : pour faciliter la création d'applications Java robustes et maintenables.
- Spring Modulith : pour organiser les modules et les domaines de manière claire.
- JUnit : pour les tests unitaires.
- Mockito : pour les tests avec des objets simulés.
- Spring Data JPA : pour l'accès aux bases de données relationnelles.
- H2 : pour une base de données en mémoire lors des tests.
- Spring Boot DevTools : pour faciliter le développement avec le rechargement automatique des applications.
- Spring Actuator : pour surveiller et gérer l'application en production.
- PdfBox : pour la manipulation des fichiers PDF.
- Spring Security : pour gérer la sécurité de l'application.
- Flyway : pour la gestion des migrations de base de données.
- Apache Commons : pour des utilitaires Java couramment utilisés.
- PostgreSQL : pour l'utilisation de la base de données PostgreSQL.
- Spring AI : pour intégrer des fonctionnalités d'intelligence artificielle dans l'application.
- springdoc-openapi : pour générer automatiquement la documentation OpenAPI (Swagger) pour les API REST Spring Boot.

## Outils

Utiliser les outils suivants pour faciliter le développement et la maintenance des projets Java :

- Maven : pour la gestion des dépendances et la construction des projets Java.
- Git : pour le contrôle de version et la collaboration sur le code.
- Docker : pour la containerisation des applications Java.

## Maven reports

Utiliser les rapports Maven suivant pour obtenir des informations sur la qualité et la structure du projet :

- site : pour générer un rapport global du projet incluant la documentation et les autres rapports Maven.
- project-info-reports : pour générer des rapports d'information sur le projet.
- checkstyle : pour vérifier la conformité du code aux règles de style définies.
- pmd : pour détecter les problèmes potentiels dans le code.
- surefire : pour exécuter les tests unitaires et générer des rapports sur leur succès ou échec.
- jacoco : pour générer des rapports de couverture de code lors des tests unitaires.
- dependency-check : pour analyser les dépendances et détecter les vulnérabilités de sécurité.
- javadoc : pour générer la documentation Java à partir des commentaires dans le code.
- jxr : pour générer des rapports sur l'historique des sources et les changements dans le code.

## Spring boot

### @Autowired

Au lieu d'utiliser l'annotation `@Autowired` pour injecter les dépendances, il est recommandé d'utiliser l'injection par constructeur. Cela permet de rendre les dépendances explicites et facilite les tests unitaires.

### @RestController

Si toutes les méthodes d'un contrôleur partage le même chemin de base, il est recommandé d'utiliser l'annotation `@RequestMapping` au niveau de la classe pour définir ce chemin commun. Cela permet de centraliser la configuration des routes et de rendre le code plus lisible.
